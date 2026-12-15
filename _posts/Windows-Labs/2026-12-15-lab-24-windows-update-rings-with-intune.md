---
title: "Lab 24: Windows Update Rings with Intune"
date: 2026-12-15
---

Lab 24: Windows Update Rings with Intune

Lab dates: 13 and 14 December 2026
Environment: my Win11-Intune VM (Windows 11 Enterprise, Entra joined and enrolled in Intune with the test user Sandy), my main Windows 11 laptop for the Intune admin center, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I took control of when Windows updates install, using an update ring in Intune. A ring is a group of devices that all get updates on the same timetable. You send updates to a small ring first, and if nothing breaks they go to everyone else.

- Created a pilot update ring called Lab-Ring-Pilot
- Set security updates to install with no delay and the big yearly feature updates to wait 30 days
- Set deadlines so updates can't be put off forever, and removed the user's option to pause them
- Worked out why the device didn't look managed, when Intune said the ring had been applied
- Proved the policy was on the device from the registry

![Lab-Ring-Pilot showing one device succeeded](/assets/images/windows-labs/lab24/Lab24-04-ring-device-status.png)


Why It Matters

There are two ways to get patching wrong. You can send a bad patch to every PC on the same morning, or you can be so worried about bad patches that nobody gets patched at all. Update rings are the middle ground.

Mutley's vet has new worming tablets. Mutley doesn't give them to the whole kennel at once. He gives them to Miss Silky's tough IT pups first and watches them for a day. If nobody's tail falls off, the rest of the pack gets theirs. Alan the Fool goes last because he is nervous, but he still gets his tablet, because nobody wants Alan's worms.

Patching operating systems is one of the Essential Eight strategies, so this is also a compliance question. A client needs a patching timetable they can keep to, and a way to prove they kept to it.


Lab Setup

- My laptop (host): Windows 11, running VirtualBox, used for the Intune admin center
- Win11-Intune: Windows 11 Enterprise VM, managed by Intune, with Sandy as the primary user
- Lab-Intune-Users: my pilot group, with Sandy as the only member

Note: I've left out my tenant name, device name and the provider IDs shown in the registry on purpose.


Steps (summary)


Part A: Building the ring

1. [My laptop – Intune admin center – tenant admin] Went to Devices, then Windows updates, then Update rings, and created Lab-Ring-Pilot.

   Update settings
   - Microsoft product updates: Allow
   - Windows drivers: Allow
   - Quality update deferral: 0 days. These are the monthly security updates.
   - Feature update deferral: 30 days. These are the big new versions of Windows.

   User experience settings
   - Automatic update behaviour: auto install at maintenance time
   - Active hours: 8 am to 5 pm
   - Option to pause Windows updates: Disable
   - Deadline for feature updates: 7 days
   - Deadline for quality updates: 2 days
   - Grace period: 1 day
   - Auto reboot before deadline: Yes

![Update ring settings in Intune](/assets/images/windows-labs/lab24/Lab24-01-update-ring-settings.png)

2. [My laptop – Intune admin center – tenant admin] Assigned the ring to Lab-Intune-Users.

3. [Win11-Intune – Sandy] Synced from Settings, Accounts, Access work or school, the work account, Info, then Sync. I left the VM running overnight.


Part B: Proving it applied

4. [Win11-Intune – Sandy] The next day I opened Windows Update, expecting a line saying some settings were managed by my organisation. It wasn't there.

5. [My laptop – Intune admin center – tenant admin] Opened the device, then Device configuration. Lab-Ring-Pilot showed Succeeded. Intune said yes and the PC seemed to say no, so I needed something better than either screen.

6. [Win11-Intune – PowerShell – Sandy] Looked at what Intune had written onto the device.

```
Get-ItemProperty HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device\Update
```

   What it does: lists the Windows Update policy values that Intune has put on this device.
   - Get-ItemProperty: the PowerShell command that reads the values stored in a registry key
   - HKLM: the HKEY_LOCAL_MACHINE part of the registry, which holds settings for the whole computer. The colon lets PowerShell treat it like a drive.
   - \SOFTWARE\Microsoft\PolicyManager: where Windows keeps policies that arrive from a management service like Intune
   - \current\device: the policies in force right now for the whole device
   - \Update: the Windows Update policies

   Feature updates were deferred 30 days and quality updates 0 days. The deadlines were 7 and 2 days with a 1 day grace period. SetDisablePauseUXAccess was 1, which means the pause option is switched off. It all matched what I set. (The quality deferral line is just above what fits in the screenshot.)

![Windows Update policy values in the registry](/assets/images/windows-labs/lab24/Lab24-03-policymanager-update-registry.png)

7. [Win11-Intune – Sandy] Found the same settings in Windows itself. On this build they are under Settings, Windows Update, Advanced options, Configured update policies. Each one is marked "Mobile Device Management", which tells you it came from Intune and not from Group Policy. The ring had been working all along. I was looking in the wrong place.

![Configured update policies on the device](/assets/images/windows-labs/lab24/Lab24-02-configured-update-policies.png)

8. [My laptop – Intune admin center – tenant admin] Opened the ring and clicked View report. One device, Succeeded, with no errors or conflicts.

9. [Win11-Intune – Sandy] Checked Update history. Two updates had installed on 14 December, including the security update. One item had failed. It was only a Microsoft Defender security intelligence update, blocked because the other updates were still finishing. I clicked Retry all and the PC came back as up to date.


Questions I Worked Through

Alan is now the office manager. An update broke his printer once, so he wants every update delayed by 30 days. What do you tell him?
Thirty days is too long to leave everyone without security updates. I'd do it in stages. Two or three IT people go first, then 15 or 20 staff, then 50, then everyone else. If a patch is bad, it hits a few people who know how to roll it back. Alan can go in the last ring if he is worried, but he still gets patched, and he can't keep hitting pause.

The Essential Eight backs this up. ASD's guidance for workstation operating systems is to patch within one month at Maturity Levels One and Two. At Level Three it drops to 48 hours for a critical vulnerability or a working exploit. A 30 day delay uses up the whole month before the update is even offered. Add the deadline, the restart and the laptops that are switched off, and you have missed it. Feature updates are different. Waiting 30 days for a new version of Windows is reasonable, and that is how I set up my ring.

Sandy says her PC doesn't mention being managed. How do you prove the ring applied?
1. Check the device in Intune. Look at the ring's status and when the device last checked in.
2. If it is pending or missing, check that Sandy is in the group the ring is assigned to, then sync.
3. On her PC, open Configured update policies under Advanced options.
4. Check the registry values.
5. Check Update history to see whether updates are really installing.
A missing message isn't proof that something failed.

Three people in the pilot ring say the finance app crashes after an update. The next ring is 200 people. What do you do?
Stop it reaching the 200 first. In Intune I'd pause quality updates on the broad ring. Changing the pilot ring wouldn't help, because those three already have the update. My first thought was to set the 200 people to a 30 day delay, but pausing is better. It is quick, the whole team can see it, and you resume it when the problem is fixed. Then I'd uninstall the update for the three users, log it, and contact the app vendor. I wouldn't send it to anyone else until there was a fix.

Holding back a security patch is also a risk decision. It needs a sign-off from the business, an end date, and something extra in place while people are exposed, like closer monitoring. That is the paperwork an auditor will ask for.


Key Learnings

A missing message isn't a failed policy
Intune, the registry and the settings page each told me something different about the same policy. The registry settled it.

Security updates and feature updates are different risks
Security updates need to go out fast. Feature updates can wait while you test. Treating them the same is how Alan ends up with worms.

A deferral needs a deadline
A delay only says when an update is offered. The deadline is what makes it install.

Pausing is for IT, not for users
I took the pause button away from Sandy, but IT can still pause a ring for one bad patch. It is the same idea, done by the right person for a reason that is written down.


Skills Demonstrated

- Designing and assigning a Windows Update ring in Intune
- Setting deferrals, deadlines, grace periods and active hours
- Checking policy delivery in Intune, in Windows settings and in the registry
- Reading Intune's policy values with Get-ItemProperty
- Troubleshooting a mismatch between Intune and what the user sees
- Planning a staged rollout and a response to a faulty patch
- Relating patch timeframes to the Essential Eight, including risk exceptions
