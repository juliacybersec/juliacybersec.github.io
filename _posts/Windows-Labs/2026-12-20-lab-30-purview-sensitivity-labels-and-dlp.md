---
title: "Lab 30: Microsoft Purview Sensitivity Labels and Data Loss Prevention"
date: 2026-12-20
---

Lab 30: Microsoft Purview Sensitivity Labels and Data Loss Prevention

Lab dates: 19 and 20 December 2026
Environment: my main Windows 11 laptop for the Microsoft Purview portal, my Intune-managed Windows 11 lab PC signed in as Sandy for testing, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I used Microsoft Purview to classify documents and to stop Australian financial information being emailed outside the business.

- Created two sensitivity labels, General and Confidential, with Confidential adding a header to the document
- Published them to my lab users with a label policy
- Built a data loss prevention (DLP) policy using the Australia Financial Data template, blocking that data from being emailed outside the organisation
- Turned on sensitivity labels for Office files stored in SharePoint and OneDrive, after the labels didn't show up in Word for the web
- Tested both as Sandy. The label added its header and asked for a reason when it was changed, and Outlook blocked an email with a test tax file number and card number
- Looked for the evidence an admin would use and found a lot less than I expected

![Send blocked in Outlook](/assets/images/windows-labs/lab30/Lab30-06-outlook-dlp-send-blocked.png)


Why It Matters

Most of my earlier labs were about controlling devices and sign-ins. This one is about the data itself. A compliant device and a strong sign-in don't help much if someone emails a spreadsheet of tax file numbers to the wrong address.

Mutley has been checking who comes in the door. Now he sniffs what people carry out. Labels are like coloured stickers on the boxes, so everyone knows which ones are confidential. DLP is Mutley sniffing every parcel at the door, and if he smells tax file numbers heading for the street he grabs the parcel and won't let go. Sandy only wanted to send a quick email, and she gets a polite message instead of a bite.

For Australian businesses this links straight to the Privacy Act and the Notifiable Data Breaches scheme. Accountants, bookkeepers, medical practices and payroll providers handle tax file numbers and bank details every day. Being able to show a client that this data is classified and can't simply be emailed outside is the kind of thing I'd expect to deliver in a privacy or compliance review.


Lab Setup

- My laptop: Windows 11, used for the Microsoft Purview portal as the tenant admin
- Lab PC: Windows 11 Enterprise VM, Entra joined and managed by Intune, used as Sandy, a standard user. I tested there because my Conditional Access policy from Lab 21 blocks Sandy on unmanaged PCs like my laptop.
- Lab-Intune-Users: the security group from Lab 20, with Sandy as its member

Note: I've left out my tenant name, usernames and email addresses on purpose. The tax file number and card number in the test are well known test values, not real ones.


Steps (summary)


Part A: Sensitivity labels

1. [My laptop – Microsoft Purview – tenant admin] Under Information Protection, Sensitivity labels, I created a General label with no protection settings. It's there so people can mark everyday content and so there's always a sensible default.

2. [My laptop – Microsoft Purview – tenant admin] I created a Confidential label that adds a header saying CONFIDENTIAL with the lab name. I deliberately left encryption and access control off. Encryption is a big step for a business, because if it's set up wrong people can lose access to their own files, so I wanted to see what a label does on its own first. I also left the settings for Teams, SharePoint sites and groups off.

![The two labels](/assets/images/windows-labs/lab30/Lab30-01-sensitivity-labels-list.png)

3. [My laptop – Microsoft Purview – tenant admin] Creating a label doesn't make it appear for anyone. I published both labels with a label policy called Lab-Label-Policy, scoped to Lab-Intune-Users. Labels can take up to a day to reach users, so I did this in the evening and tested the next morning.

![The label publishing policy](/assets/images/windows-labs/lab30/Lab30-02-label-publishing-policy.png)


Part B: The DLP policy

4. [My laptop – Microsoft Purview – tenant admin] Under Data loss prevention I created a policy called Lab-DLP-AU-Financial from the Australia Financial Data template. It looks for things like tax file numbers, bank account details and credit card numbers.

5. [My laptop – Microsoft Purview – tenant admin] I applied it to Exchange email only, so it was easy to test and wouldn't touch anything else. I set it to act on a single match and to block the email for everyone when it's going outside the organisation. I turned it on straight away instead of running it in simulation mode first. In a real business I'd run it in simulation first to see how much normal work it would catch, the same lesson as Report-only mode in Conditional Access.

![The DLP policy created](/assets/images/windows-labs/lab30/Lab30-03-dlp-policy-on.png)


Part C: Testing as Sandy

6. [Lab PC – Outlook on the web – Sandy] I wrote an email with a test tax file number and a test Visa card number in it. A yellow policy tip appeared as soon as the numbers were in the email. When I added an outside address it turned red, and when I clicked Send it was blocked outright with a message saying some recipients weren't authorised to receive sensitive information.

7. [My laptop – Microsoft Purview – tenant admin] I went looking for the evidence. There was no alert under DLP Alerts and nothing in Activity explorer. My first thought was that Outlook had stopped the email before it was ever sent, so nothing went through the mail system to be recorded. Then I noticed a message in Activity explorer saying the audit log was still being prepared and could take up to 24 hours to fully record activity. So I can't say for certain which of the two explains the missing evidence, and I've left it as an open finding rather than guess.

![Activity explorer still preparing the audit log](/assets/images/windows-labs/lab30/Lab30-07-purview-dlp-activity.png)

8. [Lab PC – Word for the web – Sandy] The labels didn't show up in Word for the web at first. The Sensitivity button did nothing when I clicked it. The fix was in Purview, where sensitivity labels have to be turned on for Office files stored in SharePoint and OneDrive. In the portal this was a toggle, not the "Turn on now" message I expected. Afterwards the banner about it had gone from the labels page.

![The labels page after the change](/assets/images/windows-labs/lab30/Lab30-04a-enable-labels-sharepoint-onedrive.png)

9. [Lab PC – Word for the web – Sandy] After that the labels appeared next to the file name at the top of the document, General in purple and Confidential in red. I also learned the shield inside Copilot isn't the label button at all. It's an Enterprise Data Protection badge, which is an easy mix-up. When I applied Confidential the header appeared in the document straight away.

![The Confidential header in Word](/assets/images/windows-labs/lab30/Lab30-04-word-confidential-label.png)

10. [Lab PC – Word for the web – Sandy] When I changed the label, Word asked for a reason. It asks for justification when a label is lowered or removed, so there's a record of who downgraded a document and why.

![The justification prompt](/assets/images/windows-labs/lab30/Lab30-04b-label-justification-prompt.png)


Questions I Worked Through

The finance manager asks you to turn the DLP policy off, because it's stopping the monthly email of bank details to the external accountant for the BAS. What do you do?
I wouldn't turn it off. The first thing I'd want to know is how this policy was put in place and whether the business was consulted, because a control that blocks a normal monthly job wasn't planned with the people it affects. Then it goes through a ticket or change request, not a quick favour. The fix is a narrow exception, for example allowing that data to go to the accountant's domain, or moving to a secure way of sharing it, not switching off protection for the whole business. I'd document who approved it and why, keep monitoring it and have a way to roll it back.

Sandy labels a restructure plan as Confidential and emails it to her personal Gmail. Does this lab stop her, and what would?
I first thought it would, but it doesn't. My DLP policy only looks for Australian financial data like tax file numbers and card numbers, and a restructure plan doesn't contain any. My Confidential label only adds a header. It doesn't encrypt the file or block anything. So the email goes. That showed me the gap between content-based and label-based protection. To stop it you'd add a DLP rule that uses the Confidential label itself as the condition and blocks it going outside the organisation, or add encryption to the label so only people inside the business can open the file wherever it ends up. A label without a policy behind it is just a sticker.

An accounting firm accidentally emails 50 clients' tax file numbers to the wrong outside address. What are their obligations, and what happens in the first 24 hours?
Tax file numbers are treated very seriously in Australia. Anyone who holds them has to follow the TFN rules and is covered by the Notifiable Data Breaches scheme, whatever the size of the business. In the first 24 hours the focus is containment. Try to recall the email, contact the person who received it and ask them to delete it and confirm in writing, and record everything that's done and when. Then assess whether the breach is likely to cause serious harm, and that assessment needs to be finished within 30 days. With tax file numbers serious harm is likely, because they can be used for identity theft and tax fraud. If it is likely, the firm has to notify the Office of the Australian Information Commissioner and the affected clients, telling them what happened and what they should do. Afterwards they'd look at why it happened, which is exactly the kind of mistake a DLP policy like the one in this lab is there to stop.


Key Learnings

Creating a label doesn't publish it
Labels only reach people through a label policy, and it can take up to a day.

Labels in Word for the web need a tenant setting
Sensitivity labels have to be turned on for Office files in SharePoint and OneDrive before the label button works.

A label on its own doesn't protect anything
Without encryption or a policy that uses the label, Confidential is just a header.

DLP blocks what it's built to find
My policy stopped tax file numbers and card numbers, and nothing else. Knowing the edges of a control matters as much as knowing it works.

Check the audit log before relying on it
The block worked, but the admin evidence wasn't there. Before telling anyone a control is working I'd make sure auditing is fully on and test that the evidence actually shows up.

Simulation first in a real business
I turned the policy on straight away in my lab, but for a client I'd run it in simulation first to see how much normal work it would catch.


Skills Demonstrated

- Creating and publishing sensitivity labels in Microsoft Purview
- Building a DLP policy for Australian financial data in Exchange Online
- Testing labels and DLP from the user's side in Word and Outlook on the web
- Troubleshooting missing labels in Word for the web
- Recognising gaps between content-based and label-based protection
- Handling a business request to weaken a control through change management
- Applying the Notifiable Data Breaches scheme to a real-world data breach scenario
