---
title: "Lab 26: Deploying and Troubleshooting Apps with Intune"
date: 2026-12-17
---

Lab 26: Deploying and Troubleshooting Apps with Intune

Lab dates: 16 and 17 December 2026
Environment: my Win11-Intune VM (Windows 11 Enterprise, Entra joined and enrolled in Intune with the test user Sandy), my main Windows 11 laptop for the Intune admin center and packaging, and my Microsoft 365 Business Premium trial tenant.


What I Built

In this lab I sent apps out to a managed PC with Intune, packaged a normal Windows installer myself, then broke the deployment on purpose and fixed it from the logs.

- Deployed Company Portal from the Microsoft Store as a Required app
- Made PowerShell an Available app that Sandy could install herself without admin rights
- Troubleshot an install stuck on "Download pending"
- Set the PC's time zone with an Intune policy after the wrong time zone made a log hard to read
- Packaged the 7-Zip installer into an .intunewin file and deployed it as a Win32 app
- Added a wrong detection rule so Intune reported a failure, found the cause in AppWorkload.log and fixed it

![7-Zip installed after the fix](/assets/images/windows-labs/lab26/Lab26-15-install-fixed.png)


Why It Matters

When I worked desktop support at a major bank, apps went on PCs either in the build or by someone visiting the desk. With Intune, apps arrive over the internet, whether the PC is in the office or at someone's kitchen table.

Most business apps aren't in the Microsoft Store. Someone has to take the installer, wrap it up and tell Intune how to install it and how to check it worked. That second part is where a lot of things go wrong. If the check is wrong, Intune can report a failed install on a PC where the app is sitting there working perfectly.

Alan wants a sausage. "Available" is the sausage left on the counter so Alan can help himself when he wants it. "Required" is Mutley carrying it straight to Alan's desk whether he's hungry or not. The detection rule is Mutley checking Alan's mouth afterwards to make sure he ate it. If Mutley is told to look for a green sausage, he will never find it, no matter how many times Alan eats the brown one.

There is a security side too. A Win32 app set to install as System has full control of the PC. Sending a bad app to every PC as Required is a very quick way to deliver malware to the whole company yourself.


Lab Setup

- My laptop (host): Windows 11, running VirtualBox, used for the Intune admin center and for packaging
- Win11-Intune: Windows 11 Enterprise VM, managed by Intune, with Sandy as the primary user and a standard user
- Lab-Autopilot-Devices: the device group from Lab 25, used for Required apps and the time zone policy

Note: I've left out my tenant name and device details on purpose.


Steps (summary)


Part A: Store apps and the stuck download

1. [My laptop – Intune admin center – tenant admin] Added Company Portal under Apps, All Apps, Create, Microsoft Store app (new), set the install behaviour to System, and assigned it as Required to Lab-Autopilot-Devices.

![Company Portal app in Intune](/assets/images/windows-labs/lab26/Lab26-01-company-portal-app.png)

2. [My laptop – Intune admin center – tenant admin] Added PowerShell from the Microsoft Store the same way, but assigned it as Available to Sandy, so it shows in Company Portal for her to choose.

![PowerShell as an Available app](/assets/images/windows-labs/lab26/Lab26-02-powershell-available.png)

3. [Win11-Intune – Sandy] Company Portal turned up in the Start menu by itself. Nobody installed it on the PC.

![Company Portal installed on the PC](/assets/images/windows-labs/lab26/Lab26-03-company-portal-installed.png)

4. [Win11-Intune – Company Portal – Sandy] Clicked Install on PowerShell. It sat on "Download pending" for a long time, still there after lunch and another sync.

![The install stuck on Download pending](/assets/images/windows-labs/lab26/Lab26-04-download-pending.png)

   Company Portal only takes the order. The download is done by a separate helper on the PC called the Intune Management Extension. I checked it was running.

```
Get-Service IntuneManagementExtension
```

   What it does: shows whether the Intune Management Extension service is running.
   - Get-Service: the PowerShell command that shows Windows services and their status
   - IntuneManagementExtension: the name of the service to look up

   It was running, so I looked in AppWorkload.log, the log the extension writes when it handles apps. I found a NullReferenceException, which is a program error inside the extension, not something Sandy had done. Sandy isn't an admin and can't restart the service herself, so I restarted the whole PC, synced from Company Portal and clicked Install once. PowerShell installed.

![PowerShell installed by Sandy](/assets/images/windows-labs/lab26/Lab26-05-available-app-installed.png)


Setting the time zone with Intune

5. Reading AppWorkload.log was harder than it should have been. The VM was still on US time from the Autopilot rebuild, so every time in the log was out by many hours. I couldn't match anything to what I'd done that day.

   Instead of fixing the clock by hand, I made it a policy. [My laptop – Intune admin center – tenant admin] I created a Settings catalog policy called Lab-TimeZone-Melbourne, set to AUS Eastern Standard Time, and assigned it to Lab-Autopilot-Devices. Every PC built from now on gets the right time zone, and the logs make sense from day one.

![Time zone policy in Intune](/assets/images/windows-labs/lab26/Lab26-06-time-zone-policy.png)

6. [Win11-Intune – Terminal – Sandy] After a sync I checked the time zone.

```
tzutil /g
```

   What it does: shows the PC's current time zone.
   - tzutil: the Windows Time Zone Utility
   - /g: get, meaning show the current time zone and change nothing

   It came back as AUS Eastern Standard Time. That name covers Melbourne and Sydney, and Windows adds the extra hour for daylight saving by itself.

![Time zone applied on the PC](/assets/images/windows-labs/lab26/Lab26-07-time-zone-applied.png)


Part B: Packaging 7-Zip as a Win32 app

7. [My laptop – File Explorer] Made three folders, C:\IntuneLab\Source, C:\IntuneLab\Tool and C:\IntuneLab\Output. I put the 7-Zip MSI installer from the official 7-Zip website in Source on its own, and Microsoft's Win32 Content Prep Tool in Tool.

8. [My laptop – Terminal] Double-clicking IntuneWinAppUtil.exe opened a window that closed again and made nothing. Running it from Terminal inside the Tool folder worked.

```
.\IntuneWinAppUtil.exe -c C:\IntuneLab\Source -s 7z2606-x64.msi -o C:\IntuneLab\Output -q
```

   What it does: wraps the 7-Zip installer into an .intunewin package that Intune can upload.
   - .\: run the program from the folder I'm in
   - IntuneWinAppUtil.exe: Microsoft's Win32 Content Prep Tool
   - -c: the source folder holding the installer
   - C:\IntuneLab\Source: the folder itself
   - -s: the setup file to package
   - 7z2606-x64.msi: the 7-Zip installer
   - -o: the output folder for the finished package
   - C:\IntuneLab\Output: the folder itself
   - -q: quiet mode, so it doesn't stop to ask questions

![The .intunewin package](/assets/images/windows-labs/lab26/Lab26-08-intunewin-package.png)

9. [My laptop – Intune admin center – tenant admin] Uploaded it under Apps, All Apps, Create, Windows app (Win32), and set the publisher. Intune filled in the install command from the MSI.

```
msiexec /i "7z2606-x64.msi" /qn
```

   What it does: installs 7-Zip silently.
   - msiexec: the Windows program that runs .msi installers
   - /i: install
   - "7z2606-x64.msi": the installer file, in quotes to keep the name together
   - /qn: quiet, with no windows or questions for the user

   I set the install behaviour to System, the requirements to x64 and Windows 11, and added an MSI detection rule. The MSI product code filled in by itself. After the install, Intune looks for that code to decide whether the app is really there.

![MSI detection rule](/assets/images/windows-labs/lab26/Lab26-09-detection-rule.png)

10. [My laptop – Intune admin center – tenant admin] Assigned 7-Zip as Required to Lab-Autopilot-Devices.

11. [Win11-Intune – Sandy] Synced from Company Portal. 7-Zip File Manager appeared in the Start menu without Sandy doing anything, even though she's a standard user.

![7-Zip installed on the PC](/assets/images/windows-labs/lab26/Lab26-10-7zip-installed.png)


Part C: Breaking it and fixing it

12. [My laptop – Intune admin center – tenant admin] Added a second detection rule to 7-Zip. It was a File rule looking for alan.exe in C:\Program Files\7-Zip. That file doesn't exist. Both rules have to be true, so Intune would decide 7-Zip was missing even though it was installed. Then I restarted the VM so it would check again.

![The wrong detection rule](/assets/images/windows-labs/lab26/Lab26-11-wrong-detection-rule.png)

13. [My laptop – Intune admin center – tenant admin] Under 7-Zip, Device install status, the PC showed Failed with a red cross.

![The install reported as failed](/assets/images/windows-labs/lab26/Lab26-12-install-failed.png)

14. [My laptop – Intune admin center – tenant admin] The status details said the app was not detected after installation completed. In plain words, the installer worked but the check couldn't find the app.

![Error details in Intune](/assets/images/windows-labs/lab26/Lab26-13-error-details.png)

15. [Win11-Intune – Notepad – Sandy] Opened AppWorkload.log from C:\ProgramData\Microsoft\IntuneManagementExtension\Logs and searched for alan.exe. The log showed Intune looking for it in C:\Program Files\7-Zip several times and not finding it. It checks before installing, after installing, and again when it retries. It will never find a file that isn't there.

![alan.exe in AppWorkload.log](/assets/images/windows-labs/lab26/Lab26-14-log-alan-exe.png)

16. [My laptop – Intune admin center – tenant admin] Deleted only the alan.exe rule and left the original MSI rule alone. After a restart of the VM, the device install status changed back to Installed. I didn't reinstall anything. The app had been fine the whole time.


Questions I Worked Through

Sandy says an app in Company Portal has said "Download pending" for two hours. What do you check and what do you tell her?
I'd tell Sandy it's stuck and she hasn't done anything wrong, and to save her work because I'll need her to restart. Then I'd check whether it's only her by looking at the app's install status in Intune. If ten people have it, the problem is the app or Intune, not her PC. On her PC I'd check the Intune Management Extension is running, restart, sync from Company Portal and click Install once. I wouldn't keep hammering sync or reinstall things. If it's still stuck, I'd read AppWorkload.log before changing anything else so I don't lose the clues, then reset Company Portal. The cause and fix go in the ticket.

Your manager rings. Intune says 7-Zip failed on 200 PCs and he wants it pushed out again to all of them now. You check two of those PCs and 7-Zip is installed and working. What's wrong and what do you tell him?
I wouldn't take anyone's word for it. I'd confirm the failures in Intune and read the error, check a few PCs, then read the log to see what Intune was looking for and where. If the app is there and Intune can't see it, the install worked and the check is broken. That means the detection rule. Pushing it again would just give us 200 more failures. I'd fix the rule, test it on a small group, then tell the manager with screenshots, politely, that the PCs are fine and it was a reporting fault.

Alan finds a free PDF program online and wants it on every PC as Required. What do you check, and who gets it first?
No ticket, no deployment. I'd want an approved request from a manager, and I'd question whether every PC really needs it. I'd never use Alan's copy. I'd download it from the maker's own website, check its digital signature and test it in a sandbox, knowing some malware behaves itself when it's being watched. I'd also check the licence, because free often means free for home use, and 200 work PCs could mean a bill. Then it goes to a small pilot group first, and only wider once that's fine.


Key Learnings

Intune's report isn't the PC
Failed in Intune didn't mean 7-Zip was missing. It meant the detection rule couldn't find it. Check a real PC before you believe the dashboard.

The detection rule is part of the package
Getting the install command right is only half the job. A wrong rule turns a working install into a failure report, and redeploying won't fix it.

Read the log before you change things
AppWorkload.log showed exactly what Intune was looking for and where. It also showed me the NullReferenceException behind the stuck download.

Time zones matter for troubleshooting
A log in the wrong time zone is very hard to follow. Setting the time zone by policy fixes it for every PC, including ones that haven't been built yet.

Available apps keep users as standard users
Sandy installed PowerShell herself from Company Portal without admin rights. Users get what they need without anyone handing out local admin.


Skills Demonstrated

- Deploying Microsoft Store apps as Required and Available
- Packaging a Windows installer with the Win32 Content Prep Tool (IntuneWinAppUtil)
- Configuring install commands, install behaviour, requirements and MSI detection rules
- Troubleshooting a stuck Company Portal install with Get-Service and AppWorkload.log
- Diagnosing a false failure caused by a bad detection rule
- Setting the time zone across devices with a Settings catalog policy
- Explaining app approval, source checks, licensing and pilot rollout
