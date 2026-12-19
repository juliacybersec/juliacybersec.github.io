---
title: "Lab 29: Protecting Work Data on Personal Phones with Intune App Protection"
date: 2026-12-19
---

Lab 29: Protecting Work Data on Personal Phones with Intune App Protection

Lab date: 19 December 2026
Environment: my main Windows 11 laptop for the Intune and Entra admin centers, my own Android phone as the personal (BYOD) device, and my Microsoft 365 Business Premium trial tenant with the test user Sandy.


What I Built

In this lab I let a user read work email on her own phone without the company taking over the phone. The company data is protected inside the work apps only, and the rest of the phone stays private.

- Built app protection policies (MAM) for iOS and Android covering the core Microsoft apps such as Outlook, Teams and OneDrive
- Changed my existing Conditional Access setup so phones no longer need to be enrolled, but must use an app covered by an app protection policy
- Signed in to Outlook on my Android phone as Sandy, with Company Portal installed but not signed in
- Found that Chrome on the phone was still getting in, traced the cause in the sign-in log and fixed it
- Tested copying work email into a personal app
- Sent a selective wipe to remove Sandy's work data from the phone

![Chrome blocked from Outlook on the web](/assets/images/windows-labs/lab29/Lab29-10a-web-outlook-logon-blocked.png)


Why It Matters

Most staff already carry a phone and many would rather not carry two. When a business lets them use their own, it has two jobs that pull against each other. It has to protect company data, and it has to stay out of people's personal lives. Full device management (MDM) would let IT see and wipe the whole phone, which most people won't agree to on a phone they paid for.

App protection is the middle ground. Intune never enrols the phone. It only controls the work data inside apps like Outlook. If someone leaves, IT removes the work data and their photos and messages are never touched.

Mutley doesn't move into Sandy's house and guard her whole life. He sits inside her work handbag. If she tries to pull a company document out and stuff it in her personal bag, he takes her fingers off. When she leaves the company he eats the work handbag and nothing else. Alan tries to walk in through Chrome carrying the company email loose in his arms, and Mutley sends him away.

This is also the kind of control I'd expect to put in front of a mid-size client. Most of them have staff on their own phones already, whether there's a policy for it or not.


Lab Setup

- My laptop: Windows 11, used for the Intune admin center and the Entra admin center
- My own Android phone: not enrolled in Intune, with the Intune Company Portal and Outlook apps installed
- Sandy: standard test user, member of Lab-Intune-Users
- Lab-CA-Require-Compliant-Device: the Conditional Access policy from Lab 21 that only lets compliant, managed devices in

Note: I've left out my tenant name and device details on purpose.


Steps (summary)


Part A: The app protection policies

1. [My laptop – Intune admin center – tenant admin] Under Apps, Protection, I created an iOS/iPadOS app protection policy called Lab-APP-BYOD-Phones and targeted the core Microsoft apps.

![Apps targeted by the policy](/assets/images/windows-labs/lab29/Lab29-01-app-protection-apps.png)

2. [My laptop – Intune admin center – tenant admin] On Data protection I limited cut, copy and paste to policy managed apps, with paste in still allowed, and blocked third-party keyboards. Work data can move between work apps but not out to personal ones, and a third-party keyboard can't quietly collect what Sandy types.

![Data protection settings](/assets/images/windows-labs/lab29/Lab29-02-data-protection.png)

3. [My laptop – Intune admin center – tenant admin] On Access requirements I set a PIN for the work apps, so someone who picks up an unlocked phone still can't open Sandy's work email. I kept the conditional launch checks, such as blocking jailbroken or rooted phones.

![Access requirements](/assets/images/windows-labs/lab29/Lab29-03-access-requirements.png)

4. [My laptop – Intune admin center – tenant admin] Assigned the policy to Lab-Intune-Users and created it.

![The iOS policy created](/assets/images/windows-labs/lab29/Lab29-04-policy-created.png)

5. A real BYOD rollout needs a policy for each kind of phone, because staff bring both. My own test phone is Android, so I built a matching Android policy, Lab-APP-BYOD-Android, with the same settings and the same assignment. One thing that tripped me up is that you can't copy a policy from inside it. New policies are made from the list page under Apps, Protection, Create, then the platform.

![The Android policy](/assets/images/windows-labs/lab29/Lab29-06b-android-app-protection-policy.png)


Part B: Letting phones in the right way

6. [My laptop – Entra admin center – tenant admin] My Lab 21 policy blocks any device that isn't compliant, and a personal phone that isn't enrolled can never be compliant. I opened Lab-CA-Require-Compliant-Device, set Device platforms to include any device and excluded Android and iOS. Laptops and PCs still need to be compliant.

![Phones excluded from the compliant device policy](/assets/images/windows-labs/lab29/Lab29-05-compliant-policy-exclude-phones.png)

7. [My laptop – Entra admin center – tenant admin] I created a new policy, Lab-CA-Require-APP-Phones, for Lab-Intune-Users with the admin account excluded. It covers Office 365, Android and iOS, and the grant is Require app protection policy. Phones now get in only through an app that my app protection policy covers.

![The Conditional Access policy list](/assets/images/windows-labs/lab29/Lab29-06-ca-policy-list-app-phones.png)

8. [Android phone – Outlook] I installed Outlook and tried to add Sandy's account. Outlook said the Intune Company Portal was required. On Android, Company Portal is the broker app that hands the app protection policy to Outlook. It has to be installed and up to date, but Sandy never signs in to it and the phone is never enrolled. I went to the store from the prompt, made sure Company Portal was current, then reopened Outlook.

9. [Android phone – Outlook – Sandy] Sandy signed in and Outlook said her organisation was now protecting its data in the app. Her inbox opened inside the protected app.

![Outlook protected on the phone](/assets/images/windows-labs/lab29/Lab29-07-outlook-inbox.png)


Troubleshooting: Chrome got straight in

10. [Android phone – Chrome – Sandy] To prove the block worked, I signed in to Outlook on the web in Chrome on the phone. I expected to be stopped. Instead I went straight into Sandy's mailbox.

11. [My laptop – Entra admin center – tenant admin] I went to the Sign-in logs, filtered to Sandy and opened the Outlook web sign-in. The Device info tab showed Android and Chrome, so Entra knew it was a phone. On the Conditional Access tab the compliant device policy showed Not applied, which was correct because I had excluded Android.

12. The Report-only tab told the real story. Lab-CA-Require-APP-Phones showed "Report-only: Failure". The policy would have blocked Chrome, but it was still in Report-only mode, so it only wrote the result down. New Conditional Access policies start in Report-only, and a certificate warning pops up when you change it. My switch to On hadn't saved.

![The Report-only failure in the sign-in log](/assets/images/windows-labs/lab29/Lab29-08-report-only-failure-app-phones.png)

13. [My laptop – Entra admin center – tenant admin] My first try at changing it failed because everything was greyed out. I had opened the policy from inside the sign-in log, which only gives a read-only view. Opening it from the Conditional Access Policies list let me set it to On and save. This time I checked the State column on the list to make sure.

14. [Android phone – Chrome – Sandy] I signed Sandy out of Outlook on the web, opened an incognito tab and signed in again. This time Chrome was blocked with "You can't get there from here". The page said she had to use Microsoft Edge, which is the browser that app protection can cover, and offered a Launch in Edge button.

![Chrome blocked from Outlook on the web](/assets/images/windows-labs/lab29/Lab29-10a-web-outlook-logon-blocked.png)

15. [My laptop – Entra admin center – tenant admin] The new sign-in in the log showed a real Failure for Lab-CA-Require-APP-Phones, not a Report-only one.

![The real block in the sign-in log](/assets/images/windows-labs/lab29/Lab29-10-signinlog-outlook-web-fail.png)


Part C: Trying to leak data, then a selective wipe

16. [Android phone – Outlook – Sandy] I wrote a test line in a new email, copied it, and tried to paste it into a personal notes app. It wouldn't paste. The notes app showed "Your organization's data cannot be pasted here."

![Paste blocked in a personal app](/assets/images/windows-labs/lab29/Lab29-11-outlook-paste-blocked.png)

17. [My laptop – Intune admin center – tenant admin] Under Apps, App selective wipe, I created a wipe request for Sandy's account on the Android phone. It sat on Pending. A selective wipe only runs when the app next opens and checks in with Intune, so it isn't instant.

![The selective wipe request](/assets/images/windows-labs/lab29/Lab29-12-selective-wipe-request.png)


Questions I Worked Through

Alan from Finance has resigned. He used his own Android phone for work email, set up like Sandy's. His manager emails and says to wipe Alan's phone today because he's had access to payroll emails. What do you do?
First I'd ask for a proper request through the ticketing system. I might not know the person is who they say they are, and even if I do, nothing gets removed without it being approved and written down. I learned that the hard way years ago by doing what I was told with nothing in writing. I'd also check whether Alan was ever meant to have payroll access. Finance doesn't always mean payroll, and at a mining and chemicals company I worked for, every starter's access came through on a request, so you can check what was approved. If he had access he shouldn't have, that's a separate access issue to raise. On the technical side, we don't wipe a personal phone. We remove the company data from the work apps with a selective wipe and leave his photos alone. Because the wipe waits until the app checks in, the urgent part is blocking Alan's sign-in and revoking his sessions in Entra. That cuts him off straight away, and the wipe cleans up what's left on the phone.

Why do admins use Report-only, and what would you check before telling a manager a policy is live?
Report-only lets you see who a policy would affect and how they connect, such as the Outlook app or a browser, before it blocks anyone. It blocks nothing, so it isn't a protection on its own. It's a safe test so you don't lock out executives, shared mailboxes, service accounts or the admins themselves. Tonight showed me why you measure twice and cut once, like in sewing. Before saying a policy is live, I'd check the State column on the policy list says On, then sign in as a test user and confirm the sign-in log shows a real Failure, not "Report-only: Failure". I'd also keep an emergency admin account excluded so a bad policy can't lock everyone out. And I'd tell staff before it goes live which app they need and that copy and paste into personal apps is blocked, which saves a lot of help desk calls.

A mid-size client asks whether to fully enrol staff's personal phones in Intune or just use app protection. Most staff use their own phones. What would you recommend?
For personal phones I'd recommend app protection. Taking over someone's personal phone isn't fair on their privacy and most staff won't agree to it. App protection keeps work and personal separate. My own personal email stays away from work Outlook, and a work email can't easily end up with Uncle Fred who works for a competitor across the road. Full enrolment makes sense for company-owned phones, where the business owns the device and can manage the whole thing. For high-risk roles like payroll or executives, app protection can't see what else is on the phone, so I'd suggest a company phone for those people rather than forcing enrolment on a personal one. For everyone else I'd pair app protection with conditional launch checks such as blocking rooted phones, and a written BYOD policy that staff sign so they know what IT can and can't see.


Key Learnings

Report-only is not on
"Report-only: Failure" means the policy works but nobody is being blocked. Always check the State column after saving, because the warning that pops up can stop the change from sticking.

The sign-in log is the source of truth
The settings page told me the policy existed. The sign-in log told me what it actually did on that sign-in, including the platform, the browser and the result for every policy.

Open policies from the Policies list
A policy opened from inside the sign-in log is read-only. Everything greyed out doesn't mean you lack permissions.

Android needs Company Portal without enrolment
Outlook on Android uses Company Portal as a broker for app protection. It has to be installed and current, but the user never signs in to it and the phone stays unmanaged.

A selective wipe isn't instant
The wipe waits for the app to check in. For a leaver, blocking sign-in and revoking sessions is what cuts access straight away.

MAM for personal phones, MDM for company phones
App protection protects the data and leaves the person's phone alone. Full management belongs on devices the business owns.


Skills Demonstrated

- Designing app protection (MAM) policies for iOS and Android BYOD phones
- Scoping Conditional Access by device platform and requiring app protection for phones
- Troubleshooting Conditional Access with the Entra sign-in logs, Device info and Report-only results
- Setting up Outlook on an unmanaged Android phone with Company Portal as the broker
- Testing data leakage controls on a mobile device
- Running a selective wipe of company data from a personal phone
- Advising on BYOD offboarding, change control and MAM versus MDM for a client
