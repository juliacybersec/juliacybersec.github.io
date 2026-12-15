---
title: "Lab 23: Windows LAPS with Intune"
date: 2026-12-15
---

Lab 23: Windows LAPS with Intune

Lab date: 13 December 2026
Environment: my Win11-Intune VM (Windows 11 Enterprise, Entra joined and enrolled in Intune with the test user Sandy), my main Windows 11 laptop for the admin centers, and my Microsoft 365 Business Premium trial tenant.


What I Built

Every Windows PC needs a local administrator account for the day something breaks. In this lab I set up Windows LAPS (Local Administrator Password Solution) so that account has its own random password, the password changes by itself, and there is a record every time someone looks at it.

- Turned on LAPS for the tenant in Entra ID
- Built an Intune policy that creates a new local admin account and manages its password
- Set the password to 15 characters, changing every 7 days and again 1 hour after it is used
- Checked on the device that the account existed and was an administrator
- Read the password as an admin, then found my own read in the Entra audit log
- Forced a rotation and confirmed it from the dates in Intune

![The local admin password page after a forced rotation, with identifying details covered](/assets/images/windows-labs/lab23/Lab23-06-laps-rotated.png)


Why It Matters

Picture a company where every laptop was built from the same image with the same local admin password. Alan the Fool leaves his laptop on the train. Whoever finds it pulls the local admin password hash off the drive. That hash now works on every other laptop in the company. The attacker doesn't even need to crack it. This is called pass-the-hash, and moving from machine to machine like that is called lateral movement.

LAPS fixes this by giving every device a different password. Mutley keeps a key safe. Every kennel has its own key, Mutley changes the keys on a schedule, and he writes down who asked for one. Steal one key and you get into one kennel.

It also lines up with the Essential Eight strategy to restrict administrative privileges. A business owner won't ask for LAPS by name. They will ask "who can get admin on our laptops, and how would we know?" This is how I would answer them with evidence.


Lab Setup

- My laptop (host): Windows 11, running VirtualBox, used for the Entra and Intune admin centers
- Win11-Intune: Windows 11 Enterprise VM, build 26xxx. I checked the build first with winver because LAPS can only create and manage its own account automatically on Windows 11 24H2 or later.
- Microsoft 365 Business Premium trial tenant with a tenant admin account and the test user Sandy

Note: I've left out my tenant name, device name, security IDs, passwords and the name of the LAPS account on purpose. Anything in angle brackets like `<laps-account>` is a placeholder.


Steps (summary)


Part A: Turning LAPS on

1. [Win11-Intune – Sandy] Checked the Windows version.

```
winver
```

   What it does: opens the About Windows box, which shows the Windows version and build number.
   - winver: short for "Windows version". It is a built-in program and takes no other parts.

2. [My laptop – Entra admin center – tenant admin] Went to Devices, then Device settings, and set "Enable Microsoft Entra Local Administrator Password Solution (LAPS)" to Yes. Without this, Entra won't accept the passwords that devices try to back up.

![LAPS set to Yes in the Entra device settings](/assets/images/windows-labs/lab23/Lab23-01-entra-laps-enabled.png)


Part B: Building the policy

3. [My laptop – Intune admin center – tenant admin] Went to Endpoint security, then Account protection, and created a Local admin password solution (Windows LAPS) policy called Lab-LAPS-Win11.
   - Backup directory: Entra ID only
   - Password age: 7 days
   - Password complexity: large letters, small letters, numbers and special characters
   - Password length: 15
   - Post authentication actions: reset the password and log off the managed account
   - Post authentication reset delay: 1 hour
   - Automatic account management: on, creating a new custom administrator account that is enabled

   I let LAPS create its own account so the built-in Administrator account could stay disabled. It also left my existing local admin account alone.

![The LAPS policy settings in Intune](/assets/images/windows-labs/lab23/Lab23-02-laps-policy-settings.png)

4. [My laptop – Intune admin center – tenant admin] Assigned the policy to all devices. I only have one managed device. In a real business I'd start with a small pilot group.

5. [Win11-Intune – Sandy] Synced from Settings, Accounts, Access work or school, the work account, Info, then Sync.


Part C: Proving it works

6. [Win11-Intune – Command Prompt – Sandy] Checked that the account was really on the device.

```
net user <laps-account>
```

   What it does: shows the details of one local account on this PC.
   - net: the built-in Windows networking and accounts tool
   - user: the part of net that works with local user accounts
   - `<laps-account>`: the account to look up. Use the name set in the LAPS policy.

   The account was active, it was in the local Administrators group, and its comment said it was being managed automatically by the corporate administrator. It also showed a password expiry date 42 days away. That didn't match my 7 days at first glance. The 42 days is the normal local password policy on the PC. LAPS runs its own 7 day clock, which shows in Intune.

![The managed local admin account on the device](/assets/images/windows-labs/lab23/Lab23-03-net-user-laps-account.png)

7. [My laptop – Intune admin center – tenant admin] Opened the device, then Local admin password, then Show local administrator password. It showed the last rotation at 6:12 pm on 13 December and the next one exactly 7 days later.

![The local admin password page showing the first rotation](/assets/images/windows-labs/lab23/Lab23-04-intune-laps-password.png)

8. [My laptop – Entra admin center – tenant admin] Went to the audit logs and filtered the activity to "Recover device local administrator password". There was my own read, logged at 6:47 pm. Mutley had written me in his logbook.

![The Entra audit log entry for reading the local admin password](/assets/images/windows-labs/lab23/Lab23-05-entra-audit-laps-read.png)

9. [My laptop – Intune admin center – tenant admin] Forced a rotation. This took me a while to find. The Local admin password page only shows the password and the dates. The "Rotate local admin password" action is on the device's Overview page, hidden under the three dots menu.

10. [Win11-Intune – Sandy] Restarted the VM and synced, because the warning on the rotate action said it finishes after a restart.

11. [My laptop – Intune admin center – tenant admin] Refreshed the Local admin password page. The last rotation had moved from 6:12 pm to 9:17 pm, and the next one had moved with it.


Questions I Worked Through

Someone steals the local admin hash from Alan's laptop. What can they do with it?
Without LAPS they can log in as admin on every machine that shares the password. With LAPS the hash only fits Alan's laptop. I first thought rotation was the main protection, but it isn't in this case. A stolen laptop is offline, so it never checks in and never rotates. The different password on every device is what protects everyone else. You would still wipe or retire the stolen one from Intune.

Why change the password after someone has used it, when it changes every 7 days anyway?
Once it has been used you have to treat it as exposed. It has been on a screen, maybe read out over the phone, and Alan was probably looking over the technician's shoulder. Logging on can also leave the hash in memory on that PC. Resetting it an hour later makes it close to a single-use password. Logging the account off closes any admin session someone forgot about.

An auditor asks how you prove only authorised people can see these passwords. What do you show them?
Access is controlled by Entra roles, so Sandy and Alan can't open it. Every read is written to the Entra audit log. I'd show the LAPS policy, the list of people in the roles that can read it, the audit log entries and the rotation dates. I'd also be honest that no system can tell you if someone looked over a shoulder on the train. That is why the password doesn't stay useful for long.


Key Learnings

Different passwords matter more than changing passwords
Rotation is useful, but a unique password on every device is what stops one stolen laptop becoming a whole company problem.

Reading a password is an event
I could see my own read in the log. That changes the conversation with an auditor from "trust us" to "here is the record".

LAPS is only part of controlling local admin
While I was in the Entra device settings I noticed that the user who joins a device to Entra is added as a local administrator by default. My tenant is set to All. So LAPS can look after one admin account perfectly while Sandy is still an admin on her own laptop. In a client review I would raise that as a finding and look at changing it to None or to selected people.

Portals move
Two buttons weren't where I expected them. Knowing what I'm looking for matters more than remembering the clicks.


Skills Demonstrated

- Enabling Windows LAPS in Entra ID
- Building and assigning a LAPS policy in Intune with automatic account management
- Checking a managed local account on the device with net user
- Retrieving and rotating a local admin password from Intune
- Using Entra audit logs as evidence of privileged password access
- Explaining pass-the-hash and lateral movement in plain language
- Relating a technical control to the Essential Eight and spotting a gap next to it
