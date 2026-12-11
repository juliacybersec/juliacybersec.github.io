---
title: "Lab 21: Intune Compliance Policies and Conditional Access"
date: 2026-12-12
---

Lab 21: Intune Compliance Policies and Conditional Access

Lab dates: 6 to 9 December 2026
Environment: my Win11-Intune VM (Entra joined and enrolled in Intune as the test user Sandy in Lab 20), my main Windows 11 laptop as an unmanaged "home PC", and my Microsoft 365 Business Premium trial tenant.


What I Built

In Lab 20 I got a device into Intune. In this lab I made that matter. A device now has to prove it is healthy, and if it can't, the user doesn't get into Microsoft 365, even with the right password.

- Changed the tenant setting so a device with no compliance policy counts as Not compliant instead of compliant
- Built a Windows 11 compliance baseline (BitLocker, Secure Boot, code integrity, firewall, antivirus, antispyware and Defender real-time protection) and assigned it to my pilot group
- Found a gap where Intune said the device was compliant while BitLocker protection on the drive was still off, and checked it from both sides
- Confirmed the BitLocker evidence from the admin side with the encryption report and the recovery key stored in Entra ID
- Turned off security defaults and replaced them with two Conditional Access policies: MFA for admins, and a compliant device for Office 365
- Rolled the compliant device policy out in Report-only first, then switched it on
- Tested three cases: an unmanaged laptop (blocked), a managed compliant device (allowed) and a managed device I broke on purpose by turning the firewall off (blocked, then fixed)
- Used the Entra sign-in logs to tell those cases apart, the way I would on a real ticket

![Sandy blocked on her own work device after its firewall was turned off](/assets/images/windows-labs/lab21/Lab21-16-noncompliant-device-blocked.png)


Why It Matters

When I worked in IT before, the password was the key to everything. If you had the right username and password you were in, from anywhere. Drawing on my earlier server support work at a major bank, most of the security effort went into protecting the network around the computers.

That has changed. Staff now work from kitchen tables and cafes, and passwords get phished every day. Conditional Access adds a second check after the password. It asks whether the person is coming in on a device the business trusts and whether that device is healthy. A stolen password on its own is no longer enough.

This is also exactly the kind of setup a small business asks for. "Staff can use Outlook and Teams, but only on company laptops that are encrypted and patched" is a simple sentence for a business owner. Turning it into policy, testing it without locking anyone out, and being able to prove it works is the part they need help with.


Lab Setup

- My laptop (host): Windows 11, 16 GB RAM, running VirtualBox. Not enrolled in Intune, so it plays the part of a staff member's home PC.
- Win11-Intune: Windows 11 Enterprise VM with EFI, Secure Boot and a virtual TPM 2.0. Entra joined and enrolled in Intune with Sandy User as the primary user.
- Microsoft 365 Business Premium trial tenant with a tenant admin account (protected with Authenticator MFA), Sandy User, and the Lab-Intune-Users pilot group with Sandy as the only member
- DC01 and Splunk01 were switched off. This lab is cloud only.

Note: I've left out my tenant name, usernames, passwords, device names, IDs, IP addresses and the BitLocker recovery key on purpose. Anything in angle brackets like `<tenant>` is a placeholder.


Steps (summary)


Part A: Building a compliance policy

1. [My laptop – Intune admin center – tenant admin] Went to Devices, then Compliance, then the Compliance settings tab. Changed "Mark devices with no compliance policy assigned as" from Compliant to Not compliant.

   The default surprised me. Out of the box, a device with no policy at all is treated as compliant. That is Mutley waving through anyone who turns up without a ticket. It doesn't matter much until Conditional Access starts relying on compliance, and then it matters a lot.

![Tenant compliance settings with devices that have no policy marked Not compliant](/assets/images/windows-labs/lab21/Lab21-01-compliance-settings-not-compliant.png)

2. [My laptop – Intune admin center – tenant admin] Created a Windows 10/11 compliance policy called Lab-Win11-Compliance-Baseline and assigned it to Lab-Intune-Users.
   - Device Health: Require BitLocker, Require Secure Boot, Require code integrity
   - System Security: Firewall, Antivirus, Antispyware, Microsoft Defender Antimalware and Real-time protection
   - Actions for noncompliance: left at the default, mark the device noncompliant immediately

![Review page for the Lab-Win11-Compliance-Baseline policy](/assets/images/windows-labs/lab21/Lab21-02-compliance-policy-summary.png)

3. [Win11-Intune – Terminal (Admin)] Before syncing, I checked the device myself so I could predict whether it would pass.

```
manage-bde -status C:
```

   What it does: reports whether BitLocker is encrypting the C: drive and whether protection is on.
   - manage-bde: Windows' command-line BitLocker tool. The name stands for "manage BitLocker Drive Encryption".
   - -status: a switch that only reports the encryption state and changes nothing
   - C: the drive to check, which here is the Windows system drive

```
Confirm-SecureBootUEFI
```

   What it does: asks the firmware whether Secure Boot is switched on and returns True or False.
   - Confirm: the PowerShell verb for "check and return True or False"
   - SecureBootUEFI: the noun. Secure Boot is a feature of UEFI firmware that only lets signed, trusted boot code start.

   Secure Boot came back True. BitLocker was a surprise. It showed encryption in progress with Protection Off. Intune had started encrypting the drive on its own, but it wasn't finished.

4. [Win11-Intune – Sandy] Synced from Settings, Accounts, Access work or school, the work account, Info, then Sync. The policy report showed a total of 0 at first, because the device hadn't reported back yet. The Device Health checks (BitLocker and Secure Boot) are measured when the device starts, so I restarted the VM, signed back in as Sandy and synced again.

5. [My laptop – Intune admin center – tenant admin] Opened the device, then Device compliance, then the baseline policy, to see each setting.

   Every setting showed Compliant, including Require BitLocker. At the same time, manage-bde on the VM still showed encryption in progress at about 91% with Protection Off. Intune was showing a green tick for something that wasn't true on the device yet.

![Per-setting compliance for the device, with every setting showing Compliant](/assets/images/windows-labs/lab21/Lab21-03-device-compliance-per-setting.png)

   The dashboard is a report from the device's last check-in. It is not a live view of the drive. I left the encryption to finish, which took over an hour.

6. [Win11-Intune – Terminal (Admin)] Checked again once it was done.

```
manage-bde -status C:
```

   What it does: reports whether BitLocker is encrypting the C: drive and whether protection is on.
   - manage-bde: Windows' command-line BitLocker tool
   - -status: only reports the state and changes nothing
   - C: the Windows system drive

   This time it showed Fully Encrypted, Protection On, with the TPM listed as a key protector. Now the device and the dashboard agreed.

![manage-bde showing the drive fully encrypted with protection on](/assets/images/windows-labs/lab21/Lab21-04-bitlocker-protection-on.png)

7. [My laptop – Intune admin center – tenant admin] Checked the same thing from the admin side, the way you would for a whole fleet. The encryption report (Devices, then Monitor, then Encryption report) showed the device as encrypted.

![Intune encryption report showing the device as encrypted](/assets/images/windows-labs/lab21/Lab21-05-encryption-report.png)

8. [My laptop – Entra admin center – tenant admin] Opened the device in Entra ID and checked its BitLocker keys. The recovery key had been backed up to Entra automatically. If a user is stuck on the recovery screen, this is where help desk would find the key. I covered the key in the screenshot because a recovery key unlocks the drive.

![The device's BitLocker recovery key stored in Entra ID, with the key covered](/assets/images/windows-labs/lab21/Lab21-06-bitlocker-key-in-entra.png)


Part B: Conditional Access

9. [My laptop – Entra admin center – tenant admin] Turned off security defaults (Entra ID, then Overview, then Properties, then Manage security defaults). Conditional Access policies can't be switched on while security defaults are on. I created the admin MFA policy straight after, so the tenant wasn't left without MFA for longer than a few minutes.

![Security defaults set to Disabled](/assets/images/windows-labs/lab21/Lab21-07-security-defaults-disabled.png)

10. [My laptop – Entra admin center – tenant admin] Created Lab-CA-Require-MFA-Admins.
    - Users: the Global Administrator role
    - Target resources: all resources
    - Grant: require multifactor authentication
    - Enable policy: On

11. [My laptop – Entra admin center – tenant admin] Created Lab-CA-Require-Compliant-Device.
    - Users: Lab-Intune-Users, with my tenant admin account excluded
    - Target resources: Office 365
    - Grant: require device to be marked as compliant
    - Enable policy: Report-only

    I excluded the admin so a mistake in this policy couldn't lock me out of my own tenant. In a real business this would be a dedicated emergency "break-glass" account, kept out of policies like this and closely monitored.

![The two Conditional Access policies in the policy list](/assets/images/windows-labs/lab21/Lab21-08-ca-policies-list.png)

![Settings for the compliant device policy](/assets/images/windows-labs/lab21/Lab21-09-ca-compliant-device-settings.png)

12. [My laptop – private browser window – Sandy] Tested the "home PC" case. I signed in to office.com as `sandy@<tenant>.onmicrosoft.com` from my laptop, which isn't enrolled in anything. I expected to be blocked. Instead Sandy went straight in and landed on Microsoft 365 Copilot.

    This turned into a good troubleshooting exercise. The policy was still in Report-only, which means it only records what it would have done and doesn't block anyone. The sign-in log proved it. The Report-only result for that sign-in was Failure, so the policy would have blocked her if it had been on. That is exactly what Report-only is for. You can see who a policy would block before it blocks anyone.

13. [My laptop – Entra admin center – tenant admin] Switched Lab-CA-Require-Compliant-Device from Report-only to On.

![The compliant device policy switched On](/assets/images/windows-labs/lab21/Lab21-11-compliant-device-policy-on.png)

14. [My laptop – new private browser window – Sandy] Tried again. This time her password was accepted, but she was blocked with a message that her device didn't meet the organisation's requirements. This is Alan's situation, with the right password on an unmanaged laptop.

![Sandy blocked from an unmanaged laptop](/assets/images/windows-labs/lab21/Lab21-12-unmanaged-device-blocked.png)

15. [My laptop – Entra admin center – tenant admin] Found the blocked sign-in in the sign-in logs and opened its Conditional Access tab. Lab-CA-Require-Compliant-Device showed Failure with "Require device to be marked as compliant". Lab-CA-Require-MFA-Admins showed Not applied, which is correct because Sandy isn't an admin. The sign-in logs show times in UTC, so I had to convert to find the right row.

![Sign-in log Conditional Access tab showing the compliant device policy as Failure](/assets/images/windows-labs/lab21/Lab21-13-signin-log-ca-failure.png)


Part C: Breaking compliance on purpose

16. [Win11-Intune – Sandy] Opened office.com on the managed, compliant VM. Sandy got straight in. Same user, same password, same policy, but a trusted device.

![Sandy allowed in on her compliant work device](/assets/images/windows-labs/lab21/Lab21-14-compliant-device-allowed.png)

17. [Win11-Intune – Sandy] Turned the firewall off in Windows Security, then synced. After the check-in, Intune marked the device Not compliant on the Firewall setting.

![The device marked Not compliant because the firewall is off](/assets/images/windows-labs/lab21/Lab21-15-device-not-compliant-firewall.png)

18. [Win11-Intune – Sandy] Closed Edge and opened office.com again. Sandy was blocked on her own work device. The device was managed and joined, but it was no longer healthy, so Mutley wouldn't let it in.

![Sandy blocked on her own work device after its firewall was turned off](/assets/images/windows-labs/lab21/Lab21-16-noncompliant-device-blocked.png)

19. [My laptop – Entra admin center – tenant admin] Opened the newest Failure row in the sign-in logs. The Device info tab showed Microsoft Entra joined, Managed: Yes, Compliant: No. The Conditional Access tab showed the compliant device policy as Failure.

![Sign-in log showing a managed but non-compliant device](/assets/images/windows-labs/lab21/Lab21-17-signin-log-managed-noncompliant.png)

20. [Win11-Intune – Sandy] Turned the firewall back on and synced. Within about half an hour the device was back to Compliant, and Sandy could open office.com again.


Questions I Worked Through

Intune says the device is compliant, but BitLocker protection on the drive is off. Would you sign off on it?
No. I wouldn't sign off on the dashboard alone. The dashboard tells you what was reported at the last check-in, not what is true right now. I'd check the device itself and record the gap. Across a whole business you can't check every laptop by hand, so you'd use the Intune encryption report to see every device at once, then check a random sample directly on the devices. If the sample doesn't match the dashboard, you widen the check. The other part is that "Require BitLocker" in a compliance policy only checks. It doesn't turn encryption on. To make it happen you'd add a disk encryption policy as well. If a business decided to live with a gap for a while, that should be written down as a risk acceptance, not just left.

Sandy says "I can get into Outlook on my work laptop, but on my home PC it takes my password and then says my device doesn't meet requirements. My password must be broken." What's happening?
Her password is fine. Entra accepted it. Conditional Access runs after a successful sign-in, so it isn't about who she is, it is about what she is using. Her home PC was never enrolled in Intune, so Intune has no compliance record for it, and Conditional Access treats that as not compliant. Resetting her password would be Alan's fix. She would get a new password and be blocked on the same PC again. I'd tell her to use her work laptop, and if she needs access from home, raise a request. Whether to allow personal devices, for example browser only with app protection, is a business risk decision, not a help desk fix.

Both a home PC and a work laptop show Failure for the same policy. How do you tell them apart?
In the sign-in log, open the Failure row and look at the Device info tab. The home PC isn't registered or managed at all, so the fix is to use a company device or go through an access request. The work laptop shows Entra joined and Managed: Yes, but Compliant: No. That means it is a company device failing one of the checks, so the fix is to find which setting failed in Intune (the firewall, in my case), fix it on the device and sync.

Why put a new Conditional Access policy in Report-only first?
Because a wrong setting can block a whole company, or the admin, in one click. Report-only lets you watch the sign-in logs and see exactly who would be blocked before anyone actually is. My own test showed why. Sandy got in while the policy was in Report-only, and the log showed she would have been blocked.


Key Learnings

The dashboard is a report, not the truth
Intune showed Compliant while the drive wasn't actually protected yet. Compliance is checked at check-in, so there is always a delay. I'll always back up a green tick with evidence from the device or from a second report.

Check the defaults
Devices with no policy being treated as compliant is the kind of default that quietly undoes the rest of your work. It is one setting, and it is easy to miss.

Authentication and access are two different gates
The password gate proves who you are. Conditional Access decides whether you get in from where you are and what you are using. Reading which gate failed is the quickest way to the right fix.

Roll out safely
Report-only first, exclude an emergency admin, and test with one pilot user. That is how I'd introduce this for a client without a single angry phone call on Monday morning.

The sign-in log tells the story
Status, Conditional Access tab and Device info together explain almost every "it won't let me in" ticket in this area.


Skills Demonstrated

- Configuring tenant-wide Intune compliance settings
- Building and assigning a Windows 11 compliance policy in Intune
- Checking BitLocker and Secure Boot on the device with manage-bde and Confirm-SecureBootUEFI
- Investigating a mismatch between Intune compliance reporting and the real device state
- Using the Intune encryption report and finding BitLocker recovery keys in Entra ID
- Moving a tenant from security defaults to Conditional Access without leaving an MFA gap
- Creating Conditional Access policies for admin MFA and compliant devices, including an admin exclusion
- Rolling out a policy in Report-only and reading the Report-only result
- Testing access from unmanaged, compliant and non-compliant devices
- Troubleshooting access failures with the Entra sign-in logs (Conditional Access and Device info tabs)
- Explaining compliance evidence and risk acceptance from an audit point of view
