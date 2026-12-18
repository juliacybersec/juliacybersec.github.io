---
title: "Lab 25: Windows Autopilot Remote Wipe and Rebuild"
date: 2026-12-15
---

Lab 25: Windows Autopilot Remote Wipe and Rebuild

Lab date: 15 December 2026
Environment: my Win11-Intune VM (Windows 11 Enterprise, Entra joined and enrolled in Intune with the test user Sandy), my main Windows 11 laptop for the Intune admin center, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I wiped a managed PC from Intune and let Windows Autopilot rebuild it by itself. Nobody imaged it and there was no USB stick. The PC came back with its company name, joined to my tenant, with Sandy as a standard user.

- Registered the PC with Autopilot by importing its hardware hash
- Built a dynamic group that picks up every Autopilot device automatically
- Created a user-driven deployment profile that names each PC SILKY- plus four random digits
- Created an Enrollment Status Page so the user can't start working until setup has finished
- Wiped the PC remotely from Intune
- Signed in as Sandy and confirmed the rebuild with hostname, dsregcmd and net localgroup

![The rebuilt device in Intune](/assets/images/windows-labs/lab25/Lab25-12-rebuilt-device-in-intune.png)


Why It Matters

When I worked desktop and server support at a major bank, rebuilding a PC meant being in the office. We went into the BIOS, ran a build from the network, then put the apps, drive letters and printers back on by hand. Every PC needed someone from IT to touch it.

Autopilot turns that around. The PC keeps the Windows it came with. As soon as it gets online, Microsoft recognises its hardware, hands it the company's profile, and Intune does the rest. A laptop can go from the supplier straight to someone's house 400 km away and still end up as a company PC.

Alan the Fool has filled his office with jam and USB sticks from the car park. Miss Silky presses one button and Mutley eats the lot, desk and all. A new PC walks in. Mutley sniffs its serial number, growls "you're one of ours", and bites SILKY into its ear tag.

It is also a security and governance story. The wipe gets rid of whatever the user left on the PC. The device stays registered to the company, so if someone resets it they get the company sign-in page and not a home setup. And because Sandy is built as a standard user, she doesn't have local admin rights, which closes the gap I wrote about in Lab 23.


Lab Setup

- My laptop (host): Windows 11, running VirtualBox, used for the Intune and Entra admin centers
- Win11-Intune: Windows 11 Enterprise VM, managed by Intune, with Sandy as the primary user
- Lab-Autopilot-Devices: a dynamic device group for Autopilot devices

Note: I've left out my tenant name, device serial numbers and the hardware hash on purpose.


Steps (summary)


Part A: Registering the PC and building the profile

1. [Win11-Intune – Sandy] Exported the PC's hardware hash from Settings, Accounts, Access work or school, Export management logs. The export comes out as a zip file. I had to extract it before Intune would accept the CSV inside.

2. [Win11-Intune – Edge InPrivate – tenant admin] Imported the CSV in the Intune admin center under Devices, Windows, Enrollment, Devices (under Windows Autopilot), then clicked Sync and Refresh until the device was listed.

3. [My laptop – Entra admin center – tenant admin] Created a dynamic device group called Lab-Autopilot-Devices with this membership rule.

```
(device.devicePhysicalIDs -any (_ -startsWith "[ZTDId]"))
```

   What it does: adds any device that Autopilot has registered to the group, with nobody adding it by hand.
   - ( ): the outer brackets wrap the whole rule
   - device.: the rule looks at devices, not users
   - devicePhysicalIDs: the list of ID tags stored on each device
   - -any: at least one tag in the list has to match
   - ( ): the inner brackets hold the test for each tag
   - _: stands for the tag being tested
   - -startsWith: checks how the tag begins
   - "[ZTDId]": the tag Autopilot adds to a device it has registered (Zero Touch Deployment ID). The quotes mark it as text.

![Dynamic group membership rule](/assets/images/windows-labs/lab25/Lab25-01-dynamic-group-rule.png)

4. [My laptop – Intune admin center – tenant admin] Created a deployment profile under Devices, Windows, Enrollment, Deployment profiles. The portal wouldn't accept dashes in the profile name, so it went in without them.

   - Deployment mode: User-driven
   - Join to Microsoft Entra ID as: Microsoft Entra joined
   - Licence terms, privacy settings and change account options: Hide
   - User account type: Standard
   - Allow pre-provisioned deployment: No
   - Apply device name template: Yes, SILKY-%RAND:4%

   The name template gives every new PC a name like SILKY-4827. SILKY- stays the same and %RAND:4% is swapped for four random digits when the PC is built. That new name was going to be my proof in Part B that Autopilot did the build.

![Deployment profile settings](/assets/images/windows-labs/lab25/Lab25-03-autopilot-profile-oobe.png)

5. [My laptop – Intune admin center – tenant admin] Assigned the profile to Lab-Autopilot-Devices and waited until the device's profile status said Assigned. You don't wipe anything before that.

![Profile assigned to the device](/assets/images/windows-labs/lab25/Lab25-04-profile-assigned.png)

6. [Win11-Intune – Sandy] Deleted the exported zip and the extracted folder and emptied the Recycle Bin. They contain the hardware hash, which isn't something to leave lying around.


Part B: Wiping and rebuilding

7. [My laptop – Intune admin center – tenant admin] Created an Enrollment Status Page called Lab ESP Autopilot and assigned it to Lab-Autopilot-Devices. It shows the user the setup progress and blocks the desktop until the apps and policies have installed. I set a 60 minute time limit and allowed the user to carry on if there is an error, so one stuck app can't lock someone out of their PC all day.

![Enrollment Status Page settings](/assets/images/windows-labs/lab25/Lab25-05-enrollment-status-page.png)

8. [Win11-Intune – Terminal (Admin) – local admin] Checked that the Windows Recovery Environment was switched on, because a remote wipe relies on it.

```
reagentc /info
```

   What it does: shows whether the Windows recovery system is switched on.
   - reagentc: the Windows Recovery Environment configuration tool
   - /info: only displays the current status and changes nothing

   Windows RE status said Enabled. I also copied my screenshots off the VM first, because the wipe erases everything on it.

9. [My laptop – Intune admin center – tenant admin] Opened the device from Devices, All devices, and chose Remove data, then Wipe. Microsoft has redesigned this screen. There are now three choices instead of two tick boxes. I picked Reset device and remove all data, which is a full rebuild. Keep user data wouldn't be a clean build, and the secure erase option can leave some PCs unable to start.

![Wipe options in Intune](/assets/images/windows-labs/lab25/Lab25-06-wipe-options.png)

10. [Win11-Intune – Sandy] Synced from Access work or school so the PC picked up the wipe straight away. It restarted and reset itself.

11. [Win11-Intune – setup screen] After the reset, Windows went straight to a company sign-in page. There was no question about a personal or home setup. I signed in as Sandy, and the Enrollment Status Page showed the setup progress.

![Company sign-in during setup](/assets/images/windows-labs/lab25/Lab25-07-autopilot-sign-in.png)

![Enrollment Status Page progress](/assets/images/windows-labs/lab25/Lab25-08-enrollment-status-progress.png)

12. [Win11-Intune – setup screen] Partway through I came back to a "Something went wrong" screen with the code OOBESETTINGSSELECTOR. OOBE is the out-of-box experience, the Windows first-time setup. I couldn't find that exact code documented, and errors like this are common with Windows 11 in VirtualBox. I clicked Try again and setup carried on by itself. I didn't power off or reset the VM, because that could have left it half built.

![Setup error during the rebuild](/assets/images/windows-labs/lab25/Lab25-09-oobe-error.png)


Part C: Proving the rebuild

13. [Win11-Intune – Terminal – Sandy] Checked the PC's new name.

```
hostname
```

   What it does: shows this PC's name.
   - hostname: the whole command, with no extra parts

   It came back as SILKY- followed by four digits. The old name was gone. That name could only have come from my Autopilot profile.

![The new device name](/assets/images/windows-labs/lab25/Lab25-10-new-device-name.png)

14. [Win11-Intune – Terminal – Sandy] Checked the join state.

```
dsregcmd /status
```

   What it does: shows whether this PC is joined to Entra ID, a local domain, or neither.
   - dsregcmd: Windows' device registration tool
   - /status: only reports the state and changes nothing

   AzureAdJoined said YES, so the PC belonged to my tenant again.

15. [Win11-Intune – Terminal – Sandy] Checked who has admin rights.

```
net localgroup administrators
```

   What it does: lists who has admin rights on this PC.
   - net: the Windows networking and accounts tool
   - localgroup: the part that works with local groups
   - administrators: the group to list

   Sandy wasn't in the list. Autopilot built her as a standard user, which is exactly what the profile asked for. The long codes starting with S-1-12-1 are Entra admin roles and are normal.

![Local administrators on the rebuilt PC](/assets/images/windows-labs/lab25/Lab25-11-local-admins.png)

16. [My laptop – Intune admin center – tenant admin] Refreshed Devices, All devices. The rebuilt PC was listed as corporate owned with Sandy as the primary user. It showed Not compliant at first, which is normal on a fresh build while BitLocker encrypts the drive again. It showed as compliant a couple of days later.


Questions I Worked Through

Alan starts a new job working from home 400 km from the office. The supplier posts a brand new laptop straight to his house. What has to be set up before he turns it on?
I started with the account, not the laptop. The manager's request goes through ticketing and Alan's account is created with the right licence and groups. When I did onboarding and offboarding full time at a mining and chemicals company, that was the part everything else depended on. The supplier registers the laptop to the company's tenant before posting it, and IT checks the Autopilot profile says Assigned. Alan connects to the internet and signs in with his work account, and Intune sets up the PC.

The biggest difference from the bank is that nobody images the laptop. It keeps the Windows it came with, it doesn't need the office network, and nobody from IT touches it. I'd still get Alan to ring the help desk before he turns it on, and give him his first password over the phone once we've checked who he is, never by personal email.

Alan rings. His laptop is asking him to make a personal Microsoft account, with nothing about the company. He wants to use his Hotmail. What do you tell him?
Stop, and don't sign in with Hotmail. A personal sign-in page means the Autopilot profile never loaded, which usually means the laptop was never registered to the company. I'd get the serial number off the bottom of the laptop and look for it in the Autopilot devices list, not All devices. A PC that hasn't enrolled won't be under All devices yet. If it isn't registered, or the profile isn't assigned, I'd fix that, then have him restart setup and stay on the phone until he sees the company sign-in page. If he has already finished setup with his Hotmail, it needs a reset.

Alan is fired. He keeps the laptop, wipes it himself and sells it at the pub. What does the buyer see, and what should the company have done on the day he left?
The buyer gets the company's sign-in page. Alan wiped Windows, but the hardware is still registered to the company, so as soon as setup goes online Microsoft asks for a work account. It isn't a perfect lock. Someone skilled could set it up offline or put Linux on it. BitLocker is what really protects the data, because a remote wipe only works once the laptop is online.

On the day he left, the company should have blocked his sign-in and ended his open sessions in time with the exit meeting. I'd disable the account rather than delete it, so his email and files are kept. Then get the laptop back, keep anything the business needs, and wipe it. It stays registered in Autopilot until it's properly sold or disposed of. Every step goes in the ticket, because that is the proof an auditor will ask for.


Key Learnings

Registration is what makes it a company PC
The wipe only cleared the PC. It came back as a company PC because its hardware hash was registered in my tenant and the profile was assigned before I wiped it.

The name is the proof
Setting a name template made it easy to prove Autopilot did the build. A new name like SILKY- plus four digits can only come from the profile.

Standard user by default
Building Sandy as a standard user closed a local admin gap without me having to remove any rights afterwards.

Don't panic at a setup error
The OOBE error looked bad, but Try again was enough. Powering off a PC halfway through a build is how you end up with a much bigger problem.

Microsoft moves things
The Wipe button had moved under Remove data, and the options had been redesigned. I checked what each new option did before clicking anything.


Skills Demonstrated

- Registering a device with Windows Autopilot from its hardware hash
- Building a dynamic device group with a membership rule
- Creating a user-driven Autopilot deployment profile with a device name template
- Creating and assigning an Enrollment Status Page
- Checking the Windows Recovery Environment with reagentc before a wipe
- Remotely wiping a Windows device from Intune
- Confirming a rebuild with hostname, dsregcmd and net localgroup
- Troubleshooting an OOBE error during setup
- Planning onboarding and offboarding steps for remote staff, including audit evidence
