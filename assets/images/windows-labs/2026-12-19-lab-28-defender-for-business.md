---
title: "Lab 28: Onboarding Microsoft Defender for Business and Investigating an Alert"
date: 2026-12-19
---

Lab 28: Onboarding Microsoft Defender for Business and Investigating an Alert

Lab dates: 18 and 19 December 2026
Environment: my Intune-managed Windows 11 lab PC (Entra joined, built by Autopilot in Lab 25, with Sandy as the primary user), my main Windows 11 laptop for the Defender and Intune portals, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I turned on Microsoft Defender for Business, connected it to Intune, onboarded my lab PC, then set off a harmless test detection and worked the alert the way an analyst would.

- Ran the Defender for Business setup wizard with a pilot rollout to one device
- Kept endpoint security managed in Intune, so the firewall and antivirus policies from earlier labs stay in one place
- Checked the Intune and Defender connector and confirmed the device was onboarded
- Triggered the EICAR test file and saw it blocked on the PC
- Found the incident in the Defender portal, read the process tree and classified it
- Worked through what I'd do if the alert was real

![The EICAR alert in the Defender portal](/assets/images/windows-labs/lab28/Lab28-10-incident-details.png)


Why It Matters

Up to now my lab PCs had antivirus, which blocks known bad files at the door. Defender for Business adds endpoint detection and response (EDR). It records what happens on the PC and sends it to one portal, so someone can see what ran, where it came from and what it touched.

So far Mutley has been a bouncer who bites known burglars at the door. Now he has a body camera and a notebook. If someone gets in, he follows them room to room and writes down everything they touched. Alan still clicks on everything, but now there's a record of exactly what he clicked and what happened next.

For a small or mid-size business this is often the first time anyone can actually see what's happening on their PCs. It's also the sort of thing I'd expect a client to ask about when they want to know if they're "covered".


Lab Setup

- My laptop: Windows 11, used for the Defender portal and the Intune admin center
- Lab PC: Windows 11 Enterprise VM, Entra joined and managed by Intune, signed in as Sandy, a standard user
- Lab-Firewall-Enforce-On: the Intune endpoint security firewall policy from Lab 22

Note: I've left out my tenant name and device names on purpose.


Steps (summary)


Part A: The setup wizard

1. [My laptop – Defender portal – tenant admin] The first time I opened Defender for Business it started a one-time setup wizard. I didn't assign any extra roles, because in a lab the tenant admin is the only person who needs access. In a real business this is where you'd give the security team their own roles instead of sharing a global admin.

![The setup wizard](/assets/images/windows-labs/lab28/Lab28-01-setup-wizard-start.png)

2. [My laptop – Defender portal – tenant admin] I sent email notifications to the admin account and chose to onboard only the devices I select, starting with my one lab PC. A pilot like this is how you'd roll it out in a real business, a few PCs first, then everyone.

3. [My laptop – Defender portal – tenant admin] The wizard asked where to manage endpoint security. I chose to keep it in Intune. My firewall and antivirus settings already live there from earlier labs, and having two places setting the same policy is how you end up with conflicts nobody can explain.

![Keeping endpoint security in Intune](/assets/images/windows-labs/lab28/Lab28-02-wizard-intune-choice.png)

![The wizard summary](/assets/images/windows-labs/lab28/Lab28-02b-wizard-summary.png)

4. [My laptop – Defender portal – tenant admin] One step in my guide said to look under Settings, Endpoints, Advanced features for the Intune connection. My portal didn't have that page. Instead the Endpoints page showed the device was managed by Intune, with my Lab-Firewall-Enforce-On policy listed. Portals change often, so I went with what the screen showed and moved on.

![Managed by Intune](/assets/images/windows-labs/lab28/Lab28-03-managed-by-intune.png)


Part B: Onboarding the PC

5. [My laptop – Intune admin center – tenant admin] Under Endpoint security, Microsoft Defender for Endpoint, I checked the connection between Intune and Defender showed as Enabled. This connector is what lets Intune onboard devices to Defender and share their risk level.

![The Intune and Defender connector](/assets/images/windows-labs/lab28/Lab28-04-intune-defender-connector.png)

6. [Lab PC – PowerShell – Sandy] On the PC I checked the Defender for Endpoint sensor was running. Sense is the service that sends the PC's activity to the Defender portal.

```
Get-Service Sense
```

   What it does: shows whether the Defender for Endpoint sensor service is running.
   - Get-Service: the PowerShell command that shows Windows services and their status
   - Sense: the name of the service, shown as Windows Defender Advanced Threat Protection

   It came back as Running. Sandy is a standard user and could still check this, because looking at a service doesn't need admin rights.

![The Sense service running](/assets/images/windows-labs/lab28/Lab28-05-sense-service-running.png)

7. [My laptop – Defender portal – tenant admin] In the device inventory the PC showed as Onboarded and active.

![The device inventory](/assets/images/windows-labs/lab28/Lab28-06-defender-device-inventory.png)


Part C: A test detection and the investigation

8. [Lab PC – Edge – Sandy] I downloaded the EICAR test file from the official EICAR website. EICAR isn't malware. It's a harmless text string that every antivirus agrees to treat as if it were, so you can test detection safely. Defender blocked the download and Edge cancelled the save.

9. [Lab PC – Windows Security – Sandy] Protection history showed two Threat blocked entries rated Severe. It also showed a warning that blocking potentially unwanted apps was turned off. That's a finding I'd note for a client, because unwanted apps like adware and bundled toolbars are a common way junk gets onto PCs.

![Protection history on the PC](/assets/images/windows-labs/lab28/Lab28-08-protection-history.png)

10. [My laptop – Defender portal – tenant admin] Under Incidents & alerts the incident "EICAR_Test_File malware was prevented" was waiting for me.

![The incident list](/assets/images/windows-labs/lab28/Lab28-09-incident-list.png)

11. [My laptop – Defender portal – tenant admin] I opened the alert and read the process tree. It showed msedge.exe moving the file eicar.com.txt, Defender flagging it as malware and preventing it. It also showed the user, the device and the time. This is the part plain antivirus doesn't give you. You can see which program brought the file in and what it did with it, not just that a file was blocked.

12. [My laptop – Defender portal – tenant admin] I classified the alert as Benign positive, Security testing, and resolved the incident with a note that it was a planned test.

![The incident resolved](/assets/images/windows-labs/lab28/Lab28-11-incident-resolved.png)


Questions I Worked Through

A finance user gets an email from a supplier with an attachment called Invoice_Dec.pdf.exe. Defender says the malware was prevented. The user says it's fine and asks you to close the ticket. Is "prevented" enough?
No. Prevented only means one copy was stopped on one PC. I wouldn't let the user decide when an incident is closed. I'd check whether the file actually ran by looking at the process tree and the device timeline before deciding whether the PC needs isolating, because cutting finance off mid-payroll is a business impact in itself. Then I'd look for spread. Defender can show whether the same file, by its hash, turned up on any other PCs, and the email can be searched for and deleted from every mailbox, not just blocked. I'd check the sender and block it upstream, because it's better to stop it at the front door than in the bathroom. I'd also check the user's sign-in logs, since phishing emails often come with a fake sign-in link too. The double extension is a red flag on its own, and a lot of staff don't even see the .exe at the end, so I'd let the finance team know what to look for. This would be a true positive, with a ticket, documentation and a playbook for next time.

A client's manager says they now have Defender for Business, so they're covered for the Essential Eight application control strategy. What do you tell them?
Not on its own. Defender works mainly from what it knows is bad, like a bouncer who bites anyone with a criminal record. Application control is a guest list. Only programs, scripts and installers the business has approved are allowed to run, and everything else is blocked, including the stranger nobody has seen before. In a Microsoft business that means App Control for Business or AppLocker, deployed through Intune or Group Policy. I set up AppLocker in an earlier lab and the right way is audit mode first, to find out what people really use, then enforce, with an approval process for anything new. Defender supports it, but it doesn't replace it.

You classified the EICAR alert as Benign positive, Security testing. Why not False positive, and why does it matter?
A true positive is a real threat that was caught. A false positive is when the detection is wrong, like a normal file being flagged as malware. A benign positive is when the detection is right and the activity really happened, but it wasn't malicious, like our own planned test. EICAR is meant to be detected, so Defender did exactly the right thing. Calling it a false positive would tell everyone the detection is broken, and someone tuning the alerts later might switch off or exclude a detection that actually works. It also matters for reports. Every number tells a story, and if our testing shows up as false positives it looks like the tools are noisy and unreliable. If it shows up as real threats it looks like we're under attack. That could lead to hiring people, buying new tools or blaming staff for no reason. Everything has to be in context, and the testing should show up as testing, so it's clear the business is checking its own defences.


Key Learnings

Antivirus blocks, EDR explains
The process tree showed which program brought the file in, who was signed in and what happened next. That's what lets an analyst decide whether an incident is really over.

Prevented isn't the same as closed
One blocked copy on one PC doesn't tell you whether it ran, whether it's on other PCs or how it got in.

Pick one place to manage endpoint security
Keeping it in Intune avoids two portals fighting over the same settings.

Go with what the portal shows
The page in my guide didn't exist anymore. The Endpoints page gave me the same answer another way.

Classification feeds the reports and the tuning
True, false and benign positive each mean something different, and getting them wrong can change detections and business decisions.

Look at everything the PC tells you
Protection history also showed protection against potentially unwanted apps was turned off. A small finding like that is worth raising even when it isn't what you were testing.


Skills Demonstrated

- Setting up Microsoft Defender for Business with a pilot rollout
- Connecting Defender to Intune and confirming onboarding with Get-Service and the device inventory
- Running a safe detection test with the EICAR file
- Investigating an alert with the process tree and device details
- Classifying and resolving incidents as true, false or benign positives
- Triage of a phishing attachment, including scoping, containment and prevention
- Explaining the difference between EDR and Essential Eight application control to a client
