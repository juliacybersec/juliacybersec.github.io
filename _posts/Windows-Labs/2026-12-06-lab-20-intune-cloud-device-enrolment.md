---
title: "Lab 20: Microsoft 365 Tenant Setup and Intune Device Enrolment"
date: 2026-12-06
---

Lab 20: Microsoft 365 Tenant Setup and Intune Device Enrolment

Lab dates: 2 to 5 December 2026
Environment: a new Windows 11 Enterprise VM (Win11-Intune) in VirtualBox on my main Windows 11 laptop, and a Microsoft 365 Business Premium trial tenant set up just for my labs.


What I Built

I built a cloud-only Windows 11 device and brought it under Microsoft Intune management, starting from an empty Microsoft 365 tenant.

- Built a fresh Windows 11 Enterprise VM with a virtual TPM and a local admin account only, then took a clean snapshot before touching the cloud
- Started a Microsoft 365 Business Premium trial and turned recurring billing off on day one so it can't convert to a paid plan
- Protected the tenant admin account with Microsoft Authenticator MFA
- Created a licensed test user (Sandy User) and a security group (Lab-Intune-Users) to act as a pilot group
- Checked the tenant's security defaults and worked out what changes when you move to Conditional Access
- Set Intune automatic enrolment (MDM user scope) to the pilot group only
- Joined the VM to Microsoft Entra ID as Sandy, so it enrolled into Intune automatically as a corporate device
- Confirmed the join from both sides, on the device with dsregcmd and in the Intune admin center

![The device in Intune as a corporate managed device with Sandy as primary user](/assets/images/windows-labs/lab20/Lab20-07-intune-device.png)


Why It Matters

Nearly every IT support and endpoint job ad I have read in the last month asks for Intune. When I worked in IT before, everything was on-premises. Devices were joined to the domain, and you had to be in the office or on the VPN to manage them. Drawing on my earlier server support work at a major bank, I can see how much has moved to the cloud since then.

Intune manages devices over the internet, so a laptop at someone's kitchen table can get the same policies as one in the office. That only works if the identity side is set up properly first. So this lab covers the whole chain: the tenant, the admin account, MFA, users, groups and enrolment scope, before any device is touched.

It is also the kind of setup I would expect to deliver for a small client. Rolling out to a pilot group first, protecting the admin account, and making sure a trial can't quietly start billing are all things a business owner would want to know someone has thought about.


Lab Setup

- My laptop (host): Windows 11, 16 GB RAM, running VirtualBox
- Win11-Intune: new Windows 11 Enterprise VM with 4 GB RAM, EFI, Secure Boot, a virtual TPM 2.0 and a local admin account. Not joined to my lab domain.
- Microsoft 365 Business Premium trial tenant, with a tenant admin account and one test user
- DC01 and Splunk01 from earlier labs were switched off for this lab. Intune doesn't need them.

Note: I've left out my tenant name, usernames, passwords, device names, IDs and IP addresses on purpose. In the commands and text, anything in angle brackets like `<tenant>` is a placeholder.


Steps (summary)


Part A: Building the Win11-Intune VM

I built a new VM instead of reusing my domain-joined Win11 VM. A device joined to my on-premises domain would need a hybrid setup, and I wanted to learn cloud-only first.

The first install didn't go to plan. I picked up the wrong ISO at first and had to start again with the Windows 11 Enterprise one. During setup Windows pushed hard for a Microsoft account, so I made sure I set it up with a local admin account instead. A lab device shouldn't be tied to a personal account.

Before installing, I set the VM up the way a modern Windows 11 business device should be. That meant EFI, Secure Boot and a virtual TPM 2.0. These matter later, because Intune compliance checks for BitLocker and Secure Boot, and both depend on them.

![VirtualBox settings for Win11-Intune showing TPM 2.0, EFI and Secure Boot enabled](/assets/images/windows-labs/lab20/Lab20-01-get-tpm.png)

The first boot was very slow. Windows does a lot in the background on its first start (updates, a Defender scan, indexing), so I gave it time and installed the VirtualBox Guest Additions, which made a big difference.

1. [Win11-Intune – local admin] Checked the virtual TPM was there and ready, because BitLocker and Windows Hello both rely on it:

```
Get-Tpm
```

   What it does: shows whether Windows can see a TPM chip and whether it is ready to use.
   - Get-Tpm: a PowerShell cmdlet. Get is the verb (read information) and Tpm is the noun (Trusted Platform Module, the security chip that stores keys like BitLocker's).

   Both TpmPresent and TpmReady came back True.

2. [Win11-Intune – local admin] Took a "before" picture of how the device was joined:

```
dsregcmd /status
```

   What it does: shows how this device is registered, to the cloud (Entra ID), to an on-premises domain, or to neither.
   - dsregcmd: Windows' Device Registration tool. It's the main tool for troubleshooting Entra join and Intune enrolment.
   - /status: a switch that only reports the current join state and changes nothing.

   Under Device State it showed AzureAdJoined : NO and DomainJoined : NO. A clean, unjoined device.

![dsregcmd before joining, showing the device is not joined to anything](/assets/images/windows-labs/lab20/Lab20-02-dsregcmd-before.png)

3. [My laptop – VirtualBox] Shut the VM down and took a snapshot called Clean-before-Intune. You only get one trial, so I wanted a way to roll the device back in seconds if an enrolment went wrong.


Part B: Setting up the Microsoft 365 tenant

4. Started the Microsoft 365 Business Premium trial. It needs a card, so the first thing I did after signing in was go to Billing, open the trial and turn recurring billing off. It now shows an expiry date instead of a renewal date.

![Recurring billing turned off on the trial](/assets/images/windows-labs/lab20/Lab20-03-recurring-billing-off.png)

5. Set up Microsoft Authenticator MFA on the tenant admin account. My phone struggles with QR codes, so I used the "Can't scan image?" option and entered the code and URL by hand. It does the same job as the QR code.

6. Created a test user, Sandy User, with a temporary password that has to be changed at first sign-in, and gave her a Business Premium licence.

7. In the Entra admin center, created a security group called Lab-Intune-Users with Sandy as the only member. When I first checked the group it was empty, so I added Sandy from the Members page. I also learned that the "Group memberships" page shows which groups the group belongs to, not who is in it, so it is normally empty.

![The Lab-Intune-Users security group with Sandy as its only member](/assets/images/windows-labs/lab20/Lab20-04-entra-group.png)

8. Checked the tenant's security defaults in Entra ID, under Overview and then Properties. They were Enabled. I left them on for now. Turning them off is a job for when Conditional Access policies are ready to replace them.


Part C: Enrolling the device as Sandy

9. In the Intune admin center, went to Devices, then Enrollment, then Windows, then Automatic Enrollment. Set MDM user scope to Some and picked Lab-Intune-Users, and left the MAM scope as None. Microsoft keeps moving this setting, so it took a few tries to find it.

![MDM user scope set to the pilot group only](/assets/images/windows-labs/lab20/Lab20-05-mdm-user-scope.png)

10. [Win11-Intune – local admin] Went to Settings, Accounts, Access work or school, and clicked Connect. I didn't type in the email box, because that only registers the device. Instead I clicked "Join this device to Microsoft Entra ID" at the bottom.

11. [Win11-Intune – sign-in window] Signed in as `sandy@<tenant>.onmicrosoft.com`, changed her temporary password, and set up Authenticator for her because security defaults make every user register MFA. Windows then showed the organisation name to confirm, and I clicked Join.

12. [Win11-Intune – Sandy] Signed out of the local account and signed in to Windows as Sandy. Windows asked her to set up a Windows Hello PIN.

13. [Win11-Intune – Sandy] Checked the join again:

```
dsregcmd /status
```

   What it does: shows how this device is registered, to the cloud (Entra ID), to an on-premises domain, or to neither.
   - dsregcmd: Windows' Device Registration tool
   - /status: only reports the current join state and changes nothing

   This time it showed AzureAdJoined : YES, the tenant name, and an Intune address in MdmUrl. That last one proves it enrolled into Intune and not just Entra ID.

![dsregcmd after joining, showing AzureAdJoined YES and the Intune MDM URL](/assets/images/windows-labs/lab20/Lab20-06-dsregcmd-after.png)

14. [My laptop – Intune admin center] Waited about 10 minutes and refreshed the Windows devices list until the VM appeared. It showed as Managed by Intune, Ownership Corporate, with Sandy User as the primary user. Device compliance showed no policy yet, which is expected on a brand-new tenant.


Questions I Worked Through

Why join this VM to Entra ID and not to my lab domain?
Intune is a cloud service, so a cloud-only device doesn't need a domain controller at all. You would only join a device to both in a hybrid setup. That is common in big organisations that started on-premises and then needed to manage people working from home.

Why would a business turn security defaults off?
Security defaults are Microsoft's free, fixed MFA baseline. Everyone must register MFA, admins always get MFA, and old sign-in methods that can't do MFA are blocked. It is all or nothing. Business Premium includes Conditional Access, which lets you write your own rules, like requiring a compliant device or excluding an emergency break-glass account. You can't run both at once. The risk is the gap. If a business turns security defaults off and forgets to set up Conditional Access, there is no MFA at all, and one leaked password is enough to get in.

What is the difference between Entra registered and Entra joined?
Joined is for company-owned devices. You sign in to Windows itself with your work account, Intune fully manages it, and IT can wipe the whole device. Registered is for personal devices. The person keeps their own account and the work account is added alongside it. The company usually only manages the work apps and data, and when someone leaves it does a selective wipe that removes Outlook and Teams data but leaves the personal photos alone. That is a privacy issue as well as a technical one. Fully managing staff members' personal phones can run into trouble under the Privacy Act and with staff trust.


Key Learnings

Identity comes before devices
I didn't touch the VM until the admin account had MFA, the user and group existed, and enrolment was scoped. If the identity side is wrong, every device you enrol inherits the mistake.

Pilot first
Setting MDM user scope to Some, with one small group, is how you'd roll Intune out to a real business. You test with a few people before it hits every laptop in the company. Alan the fool, who isn't in the group, can join his laptop all he likes and Mutley won't put a collar on it.

Check the join from both sides
dsregcmd on the device and the device list in Intune tell you different things. The device can be joined to Entra ID and still not be enrolled in Intune. The MdmUrl line is the quickest way to tell.

Protect the trial as well as the tenant
Turning recurring billing off on day one is a small thing, but it is exactly the kind of cost control a small business owner would thank you for.

Snapshots before big changes
Taking a clean snapshot before joining meant a failed enrolment would have cost me minutes instead of a rebuild.


Skills Demonstrated

- Building a Windows 11 Enterprise VM with UEFI and a virtual TPM, set up with a local admin account
- Checking TPM readiness with Get-Tpm and device join state with dsregcmd /status
- Setting up a Microsoft 365 Business Premium tenant, including licensing and billing controls
- Protecting a privileged admin account with Microsoft Authenticator MFA
- Creating Entra ID users and security groups
- Explaining Entra security defaults versus Conditional Access and the risk of the gap between them
- Configuring Intune automatic enrolment scoped to a pilot group
- Entra joining a Windows 11 device and confirming Intune enrolment from the device and the admin center
- Explaining Entra joined versus registered devices, including the privacy side of BYOD
