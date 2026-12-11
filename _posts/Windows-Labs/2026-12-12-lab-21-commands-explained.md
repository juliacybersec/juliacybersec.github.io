Commands Explained: Lab 21 Intune Compliance Policies and Conditional Access

These are the commands from Lab 21. Most of this lab happened in the Intune and Entra admin centers, so there are only two. Both run on the Intune-managed Windows 11 VM in Terminal (Admin).

Every entry starts with what the whole command does, then explains every part in order.


BITLOCKER AND SECURE BOOT (Terminal (Admin) on the managed device)

```
manage-bde -status C:
```
What it does: reports whether BitLocker is encrypting the C: drive, how far it has got, and whether protection is on. (Lab 21)
- manage-bde: Windows' command-line BitLocker tool. The name stands for "manage BitLocker Drive Encryption".
- -status: a switch that only reports the encryption state and changes nothing
- C: the drive to check, which here is the Windows system drive

What to look for: Conversion Status (Fully Encrypted, or Encryption in Progress), Percentage Encrypted, Protection Status (On or Off) and Key Protectors (TPM, Numerical Password).

On the job: this is the device-side check when Intune and the device disagree. In my lab Intune said the device was compliant while this command showed encryption at about 91% with Protection Off.

```
Confirm-SecureBootUEFI
```
What it does: asks the firmware whether Secure Boot is switched on and returns True or False. (Lab 21)
- Confirm: the PowerShell verb for "check and return True or False"
- SecureBootUEFI: the noun. Secure Boot is a feature of UEFI firmware that only lets signed, trusted boot code start.

What to look for: True means Secure Boot is on. False means it is off. An error saying the cmdlet is not supported on this platform means the machine is booting in old legacy BIOS mode instead of UEFI.

On the job: Secure Boot is one of the Device Health checks in a Windows compliance policy. If a device fails that check, this is the quickest way to confirm it on the device itself.
