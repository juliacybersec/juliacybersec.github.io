---
title: "Commands Explained: Lab 22 Intune Firewall Policy and Wi-Fi Profile"
date: 2026-12-12
---

Commands Explained: Lab 22 Intune Firewall Policy and Wi-Fi Profile

I ran three commands in Lab 22. The fourth came up in a question about a laptop joining the guest Wi-Fi. I couldn't run it on my VM because it has no Wi-Fi card, and it's here so I have it when I need it.

Every entry starts with what the whole command does, then explains every part in order.


CHECKING THE FIREWALL (PowerShell on the managed device, no admin needed)

```
Get-NetFirewallProfile -PolicyStore ActiveStore | Format-Table Name, Enabled, DefaultInboundAction
```
What it does: shows the firewall settings Windows is really using right now, after the local settings and any Intune or Group Policy settings have been combined. (Lab 22)
- Get-NetFirewallProfile: the PowerShell command that reads the firewall profiles (Domain, Private and Public)
- -PolicyStore: chooses which set of settings to read
- ActiveStore: the settings in force right now, from any source. Without it you only see the local settings, which can hide what Intune has set.
- |: the pipe, which passes the results on to the next command
- Format-Table: shows the results as a table
- Name, Enabled, DefaultInboundAction: the three columns to show, separated by commas. The profile name, whether the firewall is on, and what it does with incoming traffic nobody asked for.

What to look for: Enabled True and DefaultInboundAction Block on all three profiles.

On the job: use this as proof the firewall is really on. Intune's "Succeeded" only means the policy was delivered at the last check-in.


CHECKING NETWORK ADAPTERS AND WI-FI (PowerShell, no admin needed)

```
Get-NetAdapter
```
What it does: lists every network adapter Windows can see, with its name, description and status. (Lab 22)
- Get-NetAdapter: the PowerShell command that reads the network adapters. Get means read only. With nothing after it, it lists them all.

On the job: the first check when a Wi-Fi profile won't install. No wireless adapter means nowhere to put it.

```
netsh wlan show profiles
```
What it does: lists the Wi-Fi profiles saved on this PC. (Lab 22)
- netsh: Network Shell, Windows' built-in command-line tool for network settings
- wlan: the Wi-Fi part of netsh
- show: display only, it changes nothing
- profiles: the saved Wi-Fi network profiles

On the job: shows whether the company profile arrived, and whether old networks like a guest Wi-Fi are saved and could auto-connect. A message saying the Wireless AutoConfig Service isn't running usually means there's no Wi-Fi adapter.

```
netsh wlan show interfaces
```
What it does: shows the Wi-Fi adapter's live connection, including which network (SSID) it's on and the signal strength. (Lab 22, not run because my VM has no Wi-Fi card)
- netsh: Network Shell
- wlan: the Wi-Fi part of netsh
- show: display only
- interfaces: the wireless adapters and their current connection

On the job: when a user says they can't reach the shared drive, this tells you which network the laptop is really on, instead of trusting what the user thinks.


ERROR CODE NOTE

Intune sometimes shows error codes as decimal numbers. -2016281112 is the same code as 0x87D1FDE8 in hex, which means remediation failed. The device received the setting but couldn't apply it. Search for both forms.
