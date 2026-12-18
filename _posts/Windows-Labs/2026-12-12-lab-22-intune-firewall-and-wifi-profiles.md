---
title: "Lab 22: Intune Firewall Policy and Wi-Fi Profile"
date: 2026-12-12
---

Lab 22: Intune Firewall Policy and Wi-Fi Profile

Lab dates: 10 to 12 December 2026
Environment: my Win11-Intune VM (Windows 11 Enterprise, Entra joined and enrolled in Intune with the test user Sandy), my main Windows 11 laptop for the Intune admin center, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I used Intune to push two settings to a managed PC from the cloud. The first was a firewall policy that the user can't switch off. The second was a Wi-Fi profile for an approved company network.

- Created an Endpoint security firewall policy called Lab-Firewall-Enforce-On
- Turned the firewall on for the Domain, Private and Public profiles and blocked unrequested incoming traffic
- Proved on the PC that the firewall was locked by the organisation and really on
- Created a Wi-Fi configuration profile called Lab-WiFi-Corp-Profile for a made-up network, SILKYLAB-CORP
- Worked out why the Wi-Fi profile failed on my VM and read the error code

![Firewall policy succeeded in Intune](/assets/images/windows-labs/lab22/Lab22-02-firewall-policy-succeeded.png)


Why It Matters

In my earlier IT roles, settings like these were set with Group Policy on PCs joined to the company domain. Win11-Intune is joined to Entra ID, not a domain, so Group Policy doesn't reach it. Intune does the same job over the internet, whether the PC is in the office or at home.

A firewall that the user can turn off isn't much of a control. If Alan from finance can switch it off himself to get a supplier's app working, every door on his PC is open for as long as he forgets to switch it back on. Wi-Fi is similar. If staff set up Wi-Fi by hand, sooner or later a laptop joins the wrong network.

Miss Silky gives Mutley a laminated card listing the approved watering holes. Mutley only drinks where the card says, and he goes there by himself. Alan has no card, so he laps up any puddle he finds, including the guest Wi-Fi swamp out the back. He wakes up somewhere nobody can reach him, still looking for the shared drive. The card comes from head office, so Alan can't scribble on it.


Lab Setup

- My laptop (host): Windows 11, running VirtualBox, used for the Intune admin center
- Win11-Intune: Windows 11 Enterprise VM, managed by Intune, with Sandy as the primary user
- Lab-Intune-Users: my pilot group, with Sandy as the only member

Note: I've left out my tenant name, device name and the pre-shared key on purpose. The Wi-Fi network in this lab is made up.


Steps (summary)


Part A: Firewall policy

1. [My laptop – Intune admin center – tenant admin] Went to Endpoint security, then Firewall, and created a Windows Firewall policy called Lab-Firewall-Enforce-On.

   - Domain, Private and Public profiles: firewall enabled
   - Default inbound action for each profile: Block

![Firewall policy summary](/assets/images/windows-labs/lab22/Lab22-01-firewall-policy-summary.png)

2. [My laptop – Intune admin center – tenant admin] Assigned it to Lab-Intune-Users, synced the VM, and waited until the policy showed 1 Succeeded.

3. [Win11-Intune – Sandy] Windows froze partway through this part. My laptop's C: drive was down to about 10 GB free. A VM's virtual disk grows as Windows writes to it, and the host also needs room for its own page file. I moved one of my other lab VMs, a domain controller, to an external drive, which gave me about 40 GB free, and the VM ran properly again. Disk space on the host is now something I check before every lab.

4. [Win11-Intune – Windows Security – Sandy] Opened Firewall and network protection and the active network. The firewall switch was greyed out with a message saying some settings are managed by your organisation. Sandy can't turn it off any more, and neither can Alan.

![Firewall managed by the organisation](/assets/images/windows-labs/lab22/Lab22-03-firewall-managed-by-org.png)

5. [Win11-Intune – Terminal – Sandy] Checked what Windows was actually enforcing.

```
Get-NetFirewallProfile -PolicyStore ActiveStore | Format-Table Name, Enabled, DefaultInboundAction
```

   What it does: shows the firewall settings Windows is using right now, after the local settings and the Intune policy have been combined.
   - Get-NetFirewallProfile: the PowerShell command that reads the firewall profiles (Domain, Private and Public)
   - -PolicyStore: chooses which set of settings to read
   - ActiveStore: the settings in force right now, whatever they came from. Without it you only see the local settings, which can hide what Intune has set.
   - |: the pipe, which passes the results on to the next command
   - Format-Table: shows the results as a table
   - Name, Enabled, DefaultInboundAction: the three columns to show, separated by commas. They are the profile name, whether the firewall is on, and what it does with incoming traffic nobody asked for.

   All three profiles showed Enabled True and DefaultInboundAction Block.

![ActiveStore showing the firewall enabled](/assets/images/windows-labs/lab22/Lab22-04-activestore-firewall-enabled.png)


Part B: Wi-Fi profile

6. [My laptop – Intune admin center – tenant admin] Went to Devices, Configuration, Create, New policy, chose Windows 10 and later, Templates, then Wi-Fi.

   - Name: Lab-WiFi-Corp-Profile
   - Wi-Fi type: Basic
   - SSID and connection name: SILKYLAB-CORP
   - Connect automatically when in range: Yes
   - Connect when the network isn't broadcasting its name: No
   - Wireless security type: WPA/WPA2-Personal
   - Pre-shared key: a made-up lab key. I'd never put a real Wi-Fi password into a lab, and I kept it out of the screenshot.

![Wi-Fi profile settings](/assets/images/windows-labs/lab22/Lab22-05-wifi-profile-settings.png)

7. [My laptop – Intune admin center – tenant admin] Assigned it to Lab-Intune-Users and synced the VM.

8. [Win11-Intune – PowerShell – Sandy] I already expected this profile to fail. VirtualBox gives the VM a wired connection and no Wi-Fi card. I checked that first.

```
Get-NetAdapter
```

   What it does: lists every network adapter Windows can see, with its name, description and status.
   - Get-NetAdapter: the PowerShell command that reads the network adapters. With nothing after it, it lists them all.

```
netsh wlan show profiles
```

   What it does: lists the Wi-Fi profiles saved on this PC.
   - netsh: Network Shell, Windows' built-in command-line tool for network settings
   - wlan: the Wi-Fi part of netsh
   - show: display only, it changes nothing
   - profiles: the saved Wi-Fi network profiles

   There was only an Ethernet adapter, and netsh said the Wireless AutoConfig Service wasn't running. The PC had nowhere to put a Wi-Fi profile.

![No Wi-Fi adapter on the VM](/assets/images/windows-labs/lab22/Lab22-06-no-wifi-adapter-netsh.png)

9. [My laptop – Intune admin center – tenant admin] Opened Lab-WiFi-Corp-Profile and looked at the device status. It showed an error.

![Wi-Fi profile status](/assets/images/windows-labs/lab22/Lab22-07-wifi-profile-status.png)

10. [My laptop – Intune admin center – tenant admin] Opened the per-device report. The Wi-Fi setting showed an error with the code -2016281112. Intune showed it as a decimal number. In hex it's 0x87D1FDE8, which means remediation failed. Intune sent the setting and the device couldn't apply it, because there's no wireless adapter. Admins search for this code in both forms, so I've written down both.

![Per-device Wi-Fi error](/assets/images/windows-labs/lab22/Lab22-08-wifi-per-device-error.png)


Questions I Worked Through

Alan from finance wants the firewall off for an hour so a supplier's invoicing app can connect. He's a local admin, so he says he'll just switch it off himself. What do you tell him?
Turning off the whole firewall, even for an hour, opens every port on the PC, and it isn't the right fix anyway. The proper fix is one inbound rule that only allows the port the app needs, ideally only from the supplier's address. It should go through a change request with the supplier's name, the port, any IP addresses and a time window, and be approved by whoever looks after the network. With Intune enforcing the firewall he can't switch it off anyway, and if he did, my compliance policy from Lab 21 would mark his PC as not compliant.

The bigger finding is that a finance user has local admin rights at all. That's least privilege, and the Essential Eight strategy for restricting administrative privileges. Compliance also isn't instant. Intune only checks again when the device checks in, so there's a window where the PC is exposed but still shows as compliant. That's why changes should be logged and alerted on as well.

An auditor asks how you know the firewall is on across all your Windows devices. What do you show them, and why isn't "1 Succeeded" enough?
Succeeded means Intune delivered the policy and it applied without an error at the last check-in. It doesn't prove the firewall is on right now. ActiveStore on the device is the ground truth. In Lab 21 I saw the dashboard say Compliant while BitLocker protection was still off. "All devices" is a trap too. Intune can only report on devices it knows about. A PC that was never enrolled doesn't show as failing. It doesn't show at all.

I'd give the auditor the policy and its assignment, the Intune device count matched against the asset register, the firewall and compliance reports, ActiveStore output from a sample of devices, and evidence that firewall changes are logged and alerted on in the SIEM. Event 2003 in the Windows Firewall log records a profile setting being changed, and event 4950 in the Security log records a firewall setting changing when auditing is on.

A user says their work laptop keeps connecting to the guest Wi-Fi and they can't open the shared drive. What do you check, and how does Intune stop this across the whole fleet?
This happened to me at home. After a cable was knocked, my laptop quietly joined my isolated guest Wi-Fi, which I'd saved during a test. Because the guest network is isolated, it couldn't reach my server. Same problem as this ticket.

I wouldn't trust what the user says they're connected to. I'd run netsh wlan show interfaces to see the real network. Then I'd work out why. Usually they joined the guest Wi-Fi once and Windows saved it with auto-connect on, or the company profile is missing or failed to install, or the guest signal is just stronger where they sit.

Intune fixes it two ways. Push the company Wi-Fi profile to everyone, so every device already has the right network saved. Then use the Settings catalog setting Allow Manual Wi-Fi Configuration set to Block, so devices can only join networks Intune gave them. A company laptop shouldn't be able to join the guest network at all.


Key Learnings

Succeeded isn't the same as on
The portal tells you the policy was delivered. ActiveStore tells you what the PC is doing right now. I want both.

A failed profile can still be the right result
The Wi-Fi profile was meant to fail on a VM with no Wi-Fi card. Proving why with Get-NetAdapter and netsh was the real exercise.

Error codes come in two forms
Intune showed the code as a decimal number. Converting it to hex made it something I could look up.

Watch the host's disk space
A VM freezing turned out to be my laptop running out of space, not a problem inside Windows.

Intune does Group Policy's job for cloud PCs
Entra joined devices don't get Group Policy. Endpoint security policies and configuration profiles fill that gap.


Skills Demonstrated

- Creating and assigning an Intune Endpoint security firewall policy
- Checking the firewall's real state with Get-NetFirewallProfile and ActiveStore
- Creating a Wi-Fi configuration profile with auto-connect and WPA2 security
- Checking adapters and Wi-Fi profiles with Get-NetAdapter and netsh
- Reading per-device policy errors and converting a decimal error code to hex
- Troubleshooting a frozen VM caused by low host disk space
- Explaining firewall change requests, least privilege and audit evidence
