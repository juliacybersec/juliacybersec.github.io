---
title: "Commands Explained: Lab 26 Deploying and Troubleshooting Apps with Intune"
date: 2026-12-17
---

Commands Explained: Lab 26 Deploying and Troubleshooting Apps with Intune

I used four commands and one log folder in Lab 26. The install command wasn't typed in a terminal. Intune filled it in from the MSI and runs it on the PC, but it's worth knowing exactly what it does.

Every entry starts with what the whole command does, then explains every part in order.


PACKAGING AN APP (Terminal on the admin PC, inside the folder holding the tool)

```
.\IntuneWinAppUtil.exe -c C:\IntuneLab\Source -s 7z2606-x64.msi -o C:\IntuneLab\Output -q
```
What it does: wraps an installer into an .intunewin package that Intune can upload as a Win32 app. (Lab 26)
- .\: run the program from the folder I'm in. PowerShell won't run a program from the current folder without it.
- IntuneWinAppUtil.exe: Microsoft's Win32 Content Prep Tool
- -c: the source folder holding the installer
- C:\IntuneLab\Source: the folder itself. Keep only the installer and its own files in it, because everything in the folder is packaged.
- -s: the setup file to package
- 7z2606-x64.msi: the 7-Zip installer
- -o: the output folder for the finished package
- C:\IntuneLab\Output: the folder itself
- -q: quiet mode, so it doesn't stop to ask questions

On the job: double-clicking the tool can open and close a window without making anything. Running it from Terminal shows you any error.


THE INSTALL COMMAND (Intune runs this on the PC)

```
msiexec /i "7z2606-x64.msi" /qn
```
What it does: installs an MSI silently. (Lab 26)
- msiexec: the Windows program that runs .msi installers
- /i: install
- "7z2606-x64.msi": the installer file, in quotes to keep the name together
- /qn: quiet, with no windows or questions for the user

On the job: Intune needs a silent install, because nobody is there to click Next. With install behaviour set to System, it runs with full rights even when the user is a standard user.


TROUBLESHOOTING ON THE MANAGED PC (Terminal, no admin needed)

```
Get-Service IntuneManagementExtension
```
What it does: shows whether the Intune Management Extension service is running. (Lab 26)
- Get-Service: the PowerShell command that shows Windows services and their status
- IntuneManagementExtension: the service that downloads and installs Win32 apps and runs scripts for Intune

What to look for: Status : Running. A standard user can check it but can't restart it. A full restart of the PC restarts it too.

```
tzutil /g
```
What it does: shows the PC's current time zone. (Lab 26)
- tzutil: the Windows Time Zone Utility
- /g: get, meaning show the current time zone and change nothing

What to look for: AUS Eastern Standard Time for Melbourne and Sydney. Windows handles daylight saving by itself.


WHERE THE APP LOGS LIVE

```
C:\ProgramData\Microsoft\IntuneManagementExtension\Logs
```
What it is: the folder where the Intune Management Extension writes its logs on the PC. (Lab 26)
- C:\ProgramData: a hidden folder for program data shared by all users. Paste the path into File Explorer's address bar to get there.
- \Microsoft\IntuneManagementExtension: the extension's own folder
- \Logs: its log files

What to look for: AppWorkload.log covers app downloads, installs and detection. Open it in Notepad and use Ctrl + F to search for the app name or a file name from your detection rule.
