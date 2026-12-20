---
title: "Lab 27: Locking Down Exchange, SharePoint and Teams"
date: 2026-12-20
---

Lab 27: Locking Down Exchange, SharePoint and Teams

Lab dates: 17 and 18 December 2026
Environment: my main Windows 11 laptop for the Microsoft 365 admin portals and Exchange Online PowerShell, my Microsoft 365 Business Premium trial tenant, and Sandy, my standard test user.


What I Built

In this lab I worked through three of the most common ways company data leaves a Microsoft 365 tenant without anyone noticing. Email forwarding, file sharing links and Teams contact from outside the business.

- Blocked automatic forwarding of email to outside addresses for the whole tenant, using Exchange Online PowerShell
- Tested it with a forwarding rule on Sandy's mailbox and confirmed nothing reached the outside address
- Turned off Anyone links in SharePoint and OneDrive, made guest access expire and set the safest default link
- Turned off Teams chat and meetings with unmanaged personal Microsoft accounts
- Set the Teams meeting lobby so only people in the organisation go straight in

![Automatic forwarding set to Off](/assets/images/windows-labs/lab27/Lab27-01-auto-forwarding-off.png)


Why It Matters

None of these settings are glamorous, but they are where a lot of real incidents start. An attacker who gets one person's password quietly adds a forwarding rule and reads every email from then on. A staff member shares a folder with an Anyone link and it ends up in a search engine. Someone gets a Teams chat from "Microsoft Support" on a free personal account and hands over their PC.

Mutley guards the front door well, but a house has more ways out than the front door. Alan has a secret pipe from his letterbox to a van down the street, a key under the mat with a note saying "anyone welcome", and a habit of letting strangers in through the back gate because they said they were the plumber. This lab was about blocking the pipe, picking up the key and putting a lock on the gate.

These are also the settings I'd expect to check first in a review for a small or mid-size business. They don't need extra licences, they cost nothing to change and the default values aren't always what a business would choose if they knew about them.


Lab Setup

- My laptop: Windows 11, used for the Microsoft 365, Exchange, SharePoint and Teams admin centers and for Exchange Online PowerShell
- Tenant admin account, protected by MFA
- Sandy: a standard licensed user, used as the test mailbox

Note: I've left out my tenant name, usernames and email addresses on purpose.


Steps (summary)


Part A: Blocking automatic external forwarding

1. [My laptop – PowerShell – tenant admin] I connected to Exchange Online PowerShell. In a fresh window the connection wouldn't load at first. Windows was blocking the downloaded Exchange module from running, so I allowed scripts for that one PowerShell window only.

```
Set-ExecutionPolicy RemoteSigned -Scope Process
```

   What it does: lets signed scripts and modules run in this PowerShell window only, until it's closed.
   - Set-ExecutionPolicy: the PowerShell command that changes which scripts are allowed to run
   - RemoteSigned: scripts made on this PC can run, and scripts downloaded from the internet must be signed by a trusted publisher
   - -Scope: where the change applies
   - Process: only this PowerShell window. Nothing is changed for the whole PC, and the setting disappears when the window closes.

```
Connect-ExchangeOnline
```

   What it does: signs in to Exchange Online so the Exchange commands work in this window.
   - Connect-ExchangeOnline: the command from the Exchange Online PowerShell module that opens the connection. It opens a Microsoft sign-in window, where I signed in as the tenant admin and approved MFA.

2. [My laptop – PowerShell – tenant admin] I checked the current forwarding setting on the outbound anti-spam policy. It said Automatic.

```
Get-HostedOutboundSpamFilterPolicy | Format-List Name,AutoForwardingMode
```

   What it does: shows the outbound anti-spam policy's name and its automatic forwarding setting, without changing anything.
   - Get-HostedOutboundSpamFilterPolicy: reads the outbound anti-spam policy
   - |: the pipe, which passes the result to the next command
   - Format-List: shows the result as a simple list, one setting per line
   - Name: the policy's name
   - ,: separates the two settings I want to see
   - AutoForwardingMode: the setting that controls automatic forwarding to outside addresses

   Automatic means Microsoft decides. Right now that behaves like Off, but it can change if Microsoft changes its defaults. For a business I'd rather set Off on purpose, because then it's a decision someone made and can point to, not a default nobody looked at.

3. [My laptop – PowerShell – tenant admin] I tried to set forwarding to Off and hit an error I didn't expect.

```
Set-HostedOutboundSpamFilterPolicy -Identity Default -AutoForwardingMode Off
```

   What it does: blocks automatic forwarding to addresses outside the organisation for everyone covered by the default policy.
   - Set-HostedOutboundSpamFilterPolicy: changes the outbound anti-spam policy
   - -Identity: which policy to change
   - Default: the built-in policy that covers everyone in the tenant
   - -AutoForwardingMode: the automatic forwarding setting
   - Off: block it

   The command said I first had to run Enable-OrganizationCustomization. So I ran that.

```
Enable-OrganizationCustomization
```

   What it does: switches on the ability to customise some Exchange Online settings in a new tenant. It only needs running once per tenant.
   - Enable-OrganizationCustomization: the whole command, with no extra settings needed

   That came back in red saying the organisation was already enabled for customisation. Then I ran the Set command again and it still said I needed to run Enable-OrganizationCustomization. Two messages that disagreed with each other.

![The two error messages](/assets/images/windows-labs/lab27/Lab27-06-set-policy-error.png)

4. [My laptop – PowerShell – tenant admin] I didn't keep hammering the command. Trying to set it in the portal earlier had also failed, so the most likely cause was that the change had been made in one part of Microsoft's system and hadn't reached the rest yet. I left it and came back later that evening. The same Set command then worked with no error, and the Get command showed AutoForwardingMode as Off. That's the screenshot at the top of this post.

   In a new tenant a lot of changes take time to apply. Knowing when to stop and wait, instead of changing more things and making it harder to tell what fixed it, is part of troubleshooting.

5. [My laptop – Microsoft 365 admin center – tenant admin] To test the block I set up forwarding on Sandy's mailbox to an outside address of my own, keeping a copy in her mailbox. The page itself warned that Microsoft's default outbound policy doesn't allow automatic forwarding to outside addresses.

![Forwarding set up on Sandy's mailbox](/assets/images/windows-labs/lab27/Lab27-02-sandy-forwarding-set.png)

6. [My laptop – Outlook on the web – tenant admin] I sent test emails to Sandy. They arrived in her mailbox, but nothing ever arrived at the outside address. I also expected a bounce message with code 5.7.520 saying forwarding wasn't allowed, and none came back. I've noted that honestly, because it matters (see the questions below). Once I'd finished testing I removed Sandy's forward.


Part B: SharePoint and OneDrive sharing

7. [My laptop – SharePoint admin center – tenant admin] Under Policies, Sharing, both SharePoint and OneDrive were set to Anyone, the most open setting. That means a file can be shared with a link that works for whoever has it, with no sign-in at all.

![Sharing before, set to Anyone](/assets/images/windows-labs/lab27/Lab27-07-sharing-before.png)

8. [My laptop – SharePoint admin center – tenant admin] I moved both sliders down to New and existing guests, so outside people have to sign in or use a verification code. Then under More external sharing settings I set guest access to expire after 30 days and people using a verification code to sign in again after 15 days. Under File and folder links I made Specific people the default, so the easiest link to create is also the safest one. The numbers are lab values, not an official standard. A real business would pick them based on how it works with clients and suppliers.

![Sharing after the changes](/assets/images/windows-labs/lab27/Lab27-08-sharing-after.png)


Part C: Teams external access and the meeting lobby

9. [My laptop – Teams admin center – tenant admin] Under external access, people in my organisation could chat and have meetings with unmanaged Microsoft accounts. Those are free personal Teams accounts that anyone can create in a couple of minutes. Fake "IT support" chats from accounts like these are a known way attackers talk staff into installing remote access tools.

![External access before](/assets/images/windows-labs/lab27/Lab27-09-external-access-before.png)

10. [My laptop – Teams admin center – tenant admin] I turned that setting Off. Chat with other organisations' managed Teams accounts is still allowed, because blocking every outside business would stop normal work with clients and suppliers.

![External access after](/assets/images/windows-labs/lab27/Lab27-11-lobby-setting.png)

11. [My laptop – Teams admin center – tenant admin] In the Global meeting policy I set Who can bypass the lobby to People in my org. Staff join meetings straight away and everyone else waits in the lobby until the organiser lets them in.

12. [My laptop – Teams admin center – tenant admin] I checked the anonymous join settings but didn't change them. Anonymous users can join a meeting was On, and so was letting them use apps in meetings. I left those on deliberately, for the reason in the questions below.


Questions I Worked Through

Alan logs a ticket before three weeks of holiday asking for his work email to be auto-forwarded to his personal Gmail. He says his manager is fine with it. What do you do?
I wouldn't do it. "My manager says it's fine" isn't approval. In the places I've worked a request like this had to come from the manager themselves through the proper process, not from the user. But even with the manager's approval I'd say no to the Gmail part, because business email shouldn't end up in a personal account the company has no control over. The tenant blocks external forwarding on purpose, so an exception would need sign-off from whoever owns security and risk, not just a line manager. What I'd offer Alan instead is Outlook on his phone, protected with app protection like the policy I built in Lab 29. He can keep up with his email on holiday, but the company data stays inside the managed app.

Why do attackers love automatic forwarding?
My first thought was about Alan's Gmail. Once business email is going there, if his Gmail is compromised the attacker gets the company's email too, and Gmail is outside the company's logging and controls. That's true, but the bigger reason is what happens after a phishing attack. If Alan types his work password into a fake sign-in page, the attacker signs in as him and quietly adds a rule forwarding everything to their own address. Even after IT resets Alan's password, the rule keeps running and the attacker keeps getting every email. That's how business email compromise often works. They read the invoice conversations and then send a "we've changed our bank details" email at just the right time. Blocking external forwarding cuts that off for the whole tenant.

No bounce came back when the forward was blocked. Why does that matter?
For Alan it means he might think his forwarding is working when it isn't, and he could miss everything for three weeks without knowing. You can't rely on users to notice a silent failure. For an admin it means a user's screenshot isn't the evidence. The proof is on the admin side: the policy setting showing Off, a message trace in the Exchange admin center showing what happened to the message, and alerts on suspicious forwarding rules. I found the same kind of thing in Lab 30, where a block in Outlook left a lot less evidence for an admin than I expected.

Alan posts the link to the monthly finance meeting in a public Facebook group. With these settings, what happens when a stranger clicks it, and should anonymous join be turned off?
My first answer was that outsiders couldn't get in at all, but that wasn't quite right. Anonymous join is still On, so a stranger can click the link and join. They land in the lobby and wait, and they only get in if the organiser or a presenter admits them. So Mutley isn't at the front gate, he's at the door of the meeting room, and the risk is someone clicking Admit all in a busy meeting without checking who's waiting. Turning anonymous join off would keep strangers out completely, but clients, suppliers and job candidates often join from a browser without a Teams account, so the business would complain quickly. The balanced answer is to keep anonymous join and the lobby for most people, teach staff not to admit people they don't know, and give high-risk teams like finance and HR a stricter meeting policy.


Key Learnings

Set it on purpose, don't rely on Automatic
Automatic forwarding was already blocked in practice, but setting Off makes it a deliberate decision with evidence behind it.

When two errors disagree, wait
The portal and PowerShell both refused the change for a while, with messages that contradicted each other. The fix was time, not more changes.

A silent block needs admin-side evidence
No bounce came back. The setting itself and the message trace are the proof, not what a user sees.

Make the safe option the easy option
Setting Specific people as the default link means people share safely without having to think about it.

Controls have to fit how the business works
Blocking all outside Teams contact or all anonymous meeting joins would break normal work. Turning off unmanaged personal accounts and using the lobby removes most of the risk while keeping clients and suppliers working.


Skills Demonstrated

- Connecting to Exchange Online PowerShell and changing tenant mail flow settings
- Blocking automatic external forwarding with the outbound anti-spam policy
- Troubleshooting contradictory errors in a new Microsoft 365 tenant
- Testing a control and recognising when the evidence is incomplete
- Hardening SharePoint and OneDrive external sharing, guest expiry and default links
- Configuring Teams external access and meeting lobby settings
- Explaining business email compromise and balancing security against business needs
