---
title: "Commands Explained: Lab 24 Windows Update Rings with Intune"
date: 2026-12-15
---

Commands Explained: Lab 24 Windows Update Rings with Intune

I ran one command in Lab 24. The second one came up in a question about rolling back a bad patch. I haven't run it in this lab, and it is here so I have it when I need it.

Every entry starts with what the whole command does, then explains every part in order.


CHECKING UPDATE POLICY (PowerShell on the managed device, no admin needed)

```
Get-ItemProperty HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device\Update
```
What it does: lists the Windows Update policy values that Intune has put on this device. (Lab 24)
- Get-ItemProperty: the PowerShell command that reads the values stored in a registry key
- HKLM: the HKEY_LOCAL_MACHINE part of the registry, which holds settings for the whole computer. The colon lets PowerShell treat it like a drive.
- \SOFTWARE\Microsoft\PolicyManager: where Windows keeps policies that arrive from a management service like Intune
- \current\device: the policies in force right now for the whole device
- \Update: the Windows Update policies

What to look for:
- DeferQualityUpdatesPeriodInDays: how many days security updates are delayed
- DeferFeatureUpdatesPeriodInDays: how many days new Windows versions are delayed
- ConfigureDeadlineForQualityUpdates and ConfigureDeadlineForFeatureUpdates: the deadlines in days
- ConfigureDeadlineGracePeriod: the grace period in days
- SetDisablePauseUXAccess: 1 means the user can't pause updates

On the job: use this when Intune says a policy succeeded and the user's PC doesn't look managed. It only reads the registry and changes nothing.


REMOVING A BAD UPDATE (Terminal (Admin), not run in this lab)

```
wusa /uninstall /kb:<KB-number>
```
What it does: removes one Windows update from this PC.
- wusa: the Windows Update Standalone Installer, the built-in tool that installs and removes update packages
- /uninstall: remove an update instead of installing one
- /kb: the update to remove, by its Knowledge Base number
- `<KB-number>`: a placeholder. Use the digits from Update history and leave out the letters KB and the brackets.

On the job: this fixes one PC. For a whole ring, use Uninstall on the update ring in Intune, and pause the next ring so the update doesn't spread.
