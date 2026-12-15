---
title: "Commands Explained: Lab 23 Windows LAPS with Intune"
date: 2026-12-15
---

Commands Explained: Lab 23 Windows LAPS with Intune

These are the commands from Lab 23. Most of this lab happened in the Intune and Entra admin centers, so there are only two. Both run on the Intune-managed Windows 11 VM and neither needs admin rights.

Every entry starts with what the whole command does, then explains every part in order.


WINDOWS VERSION (Win + R on the managed device)

```
winver
```
What it does: opens the About Windows box, which shows the Windows version and build number. (Lab 23)
- winver: short for "Windows version". It is a built-in program and takes no other parts.

What to look for: the version (like 24H2) and the OS build number. Build 26100 or higher means 24H2 or later.

On the job: some policies only work on newer builds. LAPS can create and manage its own local admin account only on Windows 11 24H2 or later, so I checked this before building the policy.


LOCAL ACCOUNTS (Command Prompt on the managed device)

```
net user <laps-account>
```
What it does: shows the details of one local account on this PC. (Lab 23)
- net: the built-in Windows networking and accounts tool
- user: the part of net that works with local user accounts
- `<laps-account>`: a placeholder for the account to look up. Use the name set in the LAPS policy and leave out the brackets.

What to look for: Account active should say Yes, and Local Group Memberships should include Administrators. The Comment line says the account is being managed automatically. "The user name could not be found" means the policy hasn't reached the device yet, so sync and wait.

On the job: the Password expires date comes from the normal local password policy on the PC, not from LAPS. Check the real rotation dates in Intune, on the device's Local admin password page.
