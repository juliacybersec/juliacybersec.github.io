---
title: "Commands Explained: Lab 28 Onboarding Microsoft Defender for Business"
date: 2026-12-19
---

Commands Explained: Lab 28 Onboarding Microsoft Defender for Business

Lab 28 was mostly done in the Defender and Intune portals. I used one command on the PC to check the Defender sensor was running.

Every entry starts with what the whole command does, then explains every part in order.


CHECKING DEFENDER ONBOARDING ON THE PC (PowerShell, no admin needed)

```
Get-Service Sense
```
What it does: shows whether the Defender for Endpoint sensor service is running. (Lab 28)
- Get-Service: the PowerShell command that shows Windows services and their status
- Sense: the name of the Defender for Endpoint sensor service. Its display name is Windows Defender Advanced Threat Protection.

What to look for: Status Running. Sense is what sends the PC's activity to the Defender portal. If it's stopped or missing, the PC isn't onboarded properly and won't show up with alerts or a timeline, even if antivirus is still blocking files.
