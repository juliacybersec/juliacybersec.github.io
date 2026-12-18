---
title: "Commands Explained: Lab 25 Windows Autopilot Remote Wipe and Rebuild"
date: 2026-12-15
---

Commands Explained: Lab 25 Windows Autopilot Remote Wipe and Rebuild

I used four commands and one group rule in Lab 25. The rule isn't a command you type in a terminal, but it has its own syntax and I'll need it again, so it's here too.

Every entry starts with what the whole command does, then explains every part in order.


DYNAMIC GROUP RULE (Entra admin center, not a terminal)

```
(device.devicePhysicalIDs -any (_ -startsWith "[ZTDId]"))
```
What it does: puts every device that Autopilot has registered into the group automatically. (Lab 25)
- ( ): the outer brackets wrap the whole rule
- device.: the rule looks at devices, not users
- devicePhysicalIDs: the list of ID tags stored on each device
- -any: at least one tag in the list has to match
- ( ): the inner brackets hold the test for each tag
- _: stands for the tag being tested
- -startsWith: checks how the tag begins
- "[ZTDId]": the tag Autopilot adds to a device it has registered (Zero Touch Deployment ID). The quotes mark it as text.

On the job: assign Autopilot profiles to a group like this, so new laptops from the supplier pick up the profile with nobody adding them by hand. Membership can take a while to update.


BEFORE A WIPE (Terminal (Admin))

```
reagentc /info
```
What it does: shows whether the Windows Recovery Environment is switched on. (Lab 25)
- reagentc: the Windows Recovery Environment configuration tool
- /info: only displays the current status and changes nothing

What to look for: Windows RE status : Enabled. A remote wipe or reset relies on it.

On the job: check this before wiping a PC you can't get your hands on. If it says Disabled, the wipe may fail and leave the PC stuck.


CHECKING A REBUILT PC (Terminal, no admin needed)

```
hostname
```
What it does: shows this PC's name. (Lab 25)
- hostname: the whole command, with no extra parts. It changes nothing.

On the job: the quickest way to confirm which PC you're on before you change anything. After an Autopilot build, a name that matches the profile's template proves the profile was applied.

```
dsregcmd /status
```
What it does: shows whether this PC is joined to Entra ID, a local domain, or neither. (Labs 20, 25)
- dsregcmd: Windows' device registration tool
- /status: only reports the state and changes nothing

What to look for: AzureAdJoined : YES and DomainJoined : NO for a cloud-only company PC.

On the job: the first thing to run when a user can't reach company apps from a new PC. It tells you whether the PC really joined.

```
net localgroup administrators
```
What it does: lists who has admin rights on this PC. (Lab 25)
- net: the Windows networking and accounts tool
- localgroup: the part that works with local groups
- administrators: the group to list

What to look for: the user shouldn't be listed if they're meant to be a standard user. The local LAPS account and long codes starting with S-1-12-1 are normal. The codes are Entra admin roles.

On the job: a quick least privilege check after a build, or when someone says they can install anything they like.
