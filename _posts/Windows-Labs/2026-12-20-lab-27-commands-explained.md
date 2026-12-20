---
title: "Commands Explained: Lab 27 Locking Down Exchange, SharePoint and Teams"
date: 2026-12-20
---

Commands Explained: Lab 27 Locking Down Exchange, SharePoint and Teams

Lab 27 used Exchange Online PowerShell to block automatic forwarding to outside addresses. The SharePoint and Teams parts were done in the admin portals.

Every entry starts with what the whole command does, then explains every part in order.


CONNECTING TO EXCHANGE ONLINE (PowerShell, on my admin laptop)

```
Set-ExecutionPolicy RemoteSigned -Scope Process
```
What it does: lets signed scripts and modules run in this PowerShell window only, until it's closed. (Lab 27)
- Set-ExecutionPolicy: the PowerShell command that changes which scripts are allowed to run
- RemoteSigned: scripts made on this PC can run, and scripts downloaded from the internet must be signed by a trusted publisher
- -Scope: where the change applies
- Process: only this PowerShell window. The rest of the PC isn't changed and the setting disappears when the window closes.

What to look for: no message. I needed this because a fresh window wouldn't load the Exchange Online module until scripts were allowed.

```
Connect-ExchangeOnline
```
What it does: signs in to Exchange Online so the Exchange commands work in this window. (Lab 27)
- Connect-ExchangeOnline: the command from the Exchange Online PowerShell module that opens the connection. It opens a Microsoft sign-in window for the admin account and MFA.

What to look for: a yellow banner about the Exchange Online module and then a normal prompt with no red text.


BLOCKING AUTOMATIC EXTERNAL FORWARDING (Exchange Online PowerShell, admin)

```
Get-HostedOutboundSpamFilterPolicy | Format-List Name,AutoForwardingMode
```
What it does: shows the outbound anti-spam policy's name and its automatic forwarding setting, without changing anything. (Lab 27)
- Get-HostedOutboundSpamFilterPolicy: reads the outbound anti-spam policy
- |: the pipe, which passes the result to the next command
- Format-List: shows the result as a simple list, one setting per line
- Name: the policy's name
- ,: separates the two settings to show
- AutoForwardingMode: the setting that controls automatic forwarding to outside addresses

What to look for: Off means forwarding outside the organisation is blocked. Automatic means Microsoft decides, and On means it's allowed.

```
Set-HostedOutboundSpamFilterPolicy -Identity Default -AutoForwardingMode Off
```
What it does: blocks automatic forwarding to addresses outside the organisation for everyone covered by the default policy. (Lab 27)
- Set-HostedOutboundSpamFilterPolicy: changes the outbound anti-spam policy
- -Identity: which policy to change
- Default: the built-in policy that covers everyone in the tenant
- -AutoForwardingMode: the automatic forwarding setting
- Off: block it

What to look for: no message means it worked. Run the Get command above to prove it. If it says to run Enable-OrganizationCustomization first, see below.

```
Enable-OrganizationCustomization
```
What it does: switches on the ability to customise some Exchange Online settings in a new tenant. It only needs running once per tenant. (Lab 27)
- Enable-OrganizationCustomization: the whole command, with no extra settings needed

What to look for: a red message saying the organisation is already enabled means there's nothing left to do. In my tenant the Set command still refused for a few hours after this, then worked. The change just hadn't reached everywhere yet.
