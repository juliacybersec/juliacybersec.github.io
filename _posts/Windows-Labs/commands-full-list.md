Command Cheat Sheet: CMD, PowerShell, Linux and Splunk

My quick-lookup list of every command I've used in my home labs, so I don't have to remember the full syntax. Each entry gives the exact command, what it does in one line, and what each flag does. For the longer explanations and on-the-job notes, see my Commands Explained page.

Shell key: CMD = Command Prompt. PS = PowerShell. CMD/PS = works in both. Linux = the Ubuntu terminal. SPL = the Splunk search bar.
Admin = needs an elevated window (right-click Start > Terminal (Admin)).
Text in angle brackets, like <username>, is a placeholder: swap in your own value and leave out the brackets.

From Lab 18 onwards, each entry starts with "What it does" and then explains every part of the command, in order.

Last updated: Labs 27 and 28 (20 Dec 2026). Labs 29 and 30 were done in the portals, with no commands.

---

QUICK LAUNCH (Win + R, type it, press Enter)

ncpa.cpl – Network Connections (adapter settings, static IP, DNS servers) – Labs 03, 16
services.msc – Services (start, stop, restart a service) – Labs 08, 09
eventvwr.msc – Event Viewer – Labs 05, 10, 11
perfmon /rel – Reliability Monitor (crash and error history by day) – Lab 10
cleanmgr – Disk Cleanup – Lab 12
regedit – Registry Editor (look, don't touch unless you know why) – Lab 02
winver – shows the exact Windows edition and version – Labs 14, 23
resmon – Resource Monitor (disk and network use per process) – Lab 07
control – Control Panel – Labs 11, 16
sysdm.cpl – System Properties (rename the PC, join a domain) – Lab 16
dsa.msc – Active Directory Users and Computers – Lab 16
gpmc.msc – Group Policy Management – Labs 16, 17, 18

Keyboard shortcuts
Ctrl + Shift + Esc – Task Manager – Labs 07, 09
Ctrl + Alt + Del – security screen; often still works when the desktop is frozen – Lab 07
Win + I – Settings – Lab 16
Win + Ctrl + Q – Quick Assist – Lab 15

---

NETWORKING AND DNS

ipconfig   (CMD/PS)   Labs 03, 06, 16
```
ipconfig /all
```
Full IP settings for every adapter: IP, gateway, DNS servers, DHCP on/off, MAC.
- /all: show everything, not just the short summary

```
ipconfig /flushdns
```
Clears the cached DNS answers, so the next lookup asks the DNS server fresh.
- /flushdns: empty the DNS cache

ping   (CMD/PS)   Labs 03, 06, 16
```
ping 127.0.0.1
ping <gateway-IP>
ping 8.8.8.8
ping google.com
```
Tests whether you can reach something. Work bottom up: yourself (127.0.0.1), the gateway, the internet by IP, then by name. If the IP works but the name fails, it's DNS.

nslookup   (CMD/PS)   Labs 03, 06, 16
```
nslookup google.com
```
Asks your DNS server to look up a name.

```
nslookup google.com 8.8.8.8
```
Asks a specific DNS server instead of your default one. Handy to prove whether your DNS server is the problem.
- 8.8.8.8: the DNS server to ask

```
nslookup -type=SRV _ldap._tcp.dc._msdcs.<domain>
```
Finds the domain controllers for a domain. If this fails, PCs can't join or log in.
- -type=SRV: look up a service record instead of an address record

Get-NetAdapter   (PS)   Lab 22
```
Get-NetAdapter
```
What it does: lists every network adapter Windows can see, with its name, description and status. (Lab 22)
- Get-NetAdapter: reads the network adapters. With nothing after it, it lists them all.

netsh wlan   (CMD/PS)   Lab 22
```
netsh wlan show profiles
```
What it does: lists the Wi-Fi profiles saved on this PC. (Lab 22)
- netsh: Network Shell, Windows' command-line network tool
- wlan: the Wi-Fi part of netsh
- show: display only, changes nothing
- profiles: the saved Wi-Fi networks
"Wireless AutoConfig Service is not running" usually means there's no Wi-Fi adapter.

```
netsh wlan show interfaces
```
What it does: shows which Wi-Fi network (SSID) the adapter is connected to right now, and the signal strength. (Lab 22, reference)
- netsh: Network Shell
- wlan: the Wi-Fi part of netsh
- show: display only
- interfaces: the wireless adapters and their live connection

---

PROCESSES, SERVICES AND PERFORMANCE

tasklist   (CMD/PS)   Lab 09
```
tasklist /svc /fi "imagename eq svchost.exe"
```
Lists every svchost.exe with the services running inside it.
- /svc: show the services hosted in each process
- /fi "imagename eq svchost.exe": filter, only processes named svchost.exe (eq = equals)

```
tasklist /svc /fi "PID eq <PID>"
```
Shows which service is inside one process ID, e.g. the busy one from Task Manager.
- /fi "PID eq <PID>": filter by process ID

Get-Process   (PS)   Lab 09
```
Get-Process svchost | Select Id, Path
```
Shows each svchost's ID and where it runs from. Genuine ones are in C:\Windows\System32.
- svchost: the process name (no .exe)
- | Select Id, Path: show only the ID and file path

```
(Get-Process services).Id
```
Gives the process ID of services.exe, the parent of every genuine svchost.

```
Get-Process -Id <PID>
```
Looks up one process by its ID, e.g. to find out what a parent process is.
- -Id: the process ID to look up

Get-CimInstance   (PS)   Lab 09
```
Get-CimInstance Win32_Process -Filter "name='svchost.exe'" | Select ProcessId, ParentProcessId, ExecutablePath
```
Shows each svchost with its parent ID and full path. Get-Process can't show the parent, which is why this one is needed.
- Win32_Process: the class of Windows information to read (running processes)
- -Filter "name='svchost.exe'": only processes with this name
- | Select ...: show only these three columns

```
Get-CimInstance Win32_Process -Filter "name='svchost.exe'" | Where-Object { $_.ExecutablePath -notlike "C:\Windows\System32\*" } | Format-Table ProcessId, ParentProcessId, ExecutablePath -AutoSize
```
Hunts for fake svchosts: shows only ones not running from System32. No results = good.
- Where-Object { ... }: keep only the items that match the test in the braces
- $_.ExecutablePath: the path of the current item
- -notlike "C:\Windows\System32\*": does not start with that folder (the star is a wildcard)
- Format-Table ... -AutoSize: show as a neat table with columns sized to fit

Read it as a sentence: "Get every svchost, keep the ones not in System32, show me their ID, parent and path."

Get-Service   (PS)   Lab 18
```
Get-Service AppIDSvc | Select Status, StartType
```
What it does: checks the Application Identity service, which AppLocker needs before any rule will work.
- Get-Service: the cmdlet that reads Windows services
- AppIDSvc: the short name of the Application Identity service
- |: the pipe, which hands the result to the next command
- Select: short for Select-Object, keeps only the columns you name
- Status: whether the service is running or stopped right now
- ,: separates the two column names
- StartType: Automatic, Manual or Disabled. For AppLocker it should be Automatic

Restart-Service   (PS, Admin)   Lab 16
```
Restart-Service <service-name>
```
Stops and starts a service, e.g. Restart-Service w32time or Restart-Service Spooler (Print Spooler, Lab 08). The GUI version is services.msc > right-click > Restart.

CPU stress test (lab use only)   (PS)   Lab 07
```
while ($true) {}
```
An endless loop that keeps one CPU core busy, to practise finding a CPU hog. Stop it with Ctrl + C or by ending the process in Task Manager.
- while ($true): repeat for as long as true is true, which is forever
- {}: the work to repeat (nothing), so it just spins

---

USERS, GROUPS AND PASSWORDS (local accounts)

net user   (CMD/PS, Admin)   Labs 02, 04, 13
```
net user
```
Lists all local accounts.

```
net user <username>
```
Shows one account's details: active, locked, last logon, password dates, groups.

```
net user <laps-account>
```
What it does: checks that the local admin account managed by Windows LAPS exists on this PC. No admin rights needed. (Lab 23)
- net: the built-in Windows networking and accounts tool
- user: the part of net that works with local user accounts
- `<laps-account>`: the account name set in the LAPS policy
Look for Account active: Yes and Administrators under Local Group Memberships. LAPS rotation dates are in Intune, not here.

```
net user <username> <password> /add
```
Creates a local account.
- /add: create it

```
net user <username> *
```
Resets the password and prompts you to type it, so it isn't shown on screen.
- *: prompt for the password instead of typing it in the command

```
net user <username> /logonpasswordchg:yes
```
Forces a password change at next logon.
- /logonpasswordchg:yes: must change the password at next sign-in

```
net user <username> /delete
```
Deletes the account.

net accounts   (CMD/PS, Admin)   Lab 04
```
net accounts
```
Shows the password and lockout policy.

```
net accounts /lockoutthreshold:3
net accounts /lockoutwindow:5
net accounts /lockoutduration:10
```
Sets the lockout policy.
- /lockoutthreshold:3: lock the account after 3 wrong passwords
- /lockoutwindow:5: count wrong attempts within 5 minutes
- /lockoutduration:10: stay locked for 10 minutes

net localgroup   (CMD/PS, Admin)   Labs 04, 13
```
net localgroup <group>
```
Lists the members of a local group, e.g. Administrators.

```
net localgroup <group> /add
```
Creates a new local group (no username = create the group).

```
net localgroup <group> <username> /add
net localgroup <group> <username> /delete
```
Adds a user to, or removes a user from, a group.

whoami   (CMD/PS)   Labs 13, 16
```
whoami
```
Shows who you're logged in as (domain\user or computer\user).

```
whoami /groups
```
Lists every group in your current logon. A newly added group won't show until you log off and on.
- /groups: include group memberships

```
whoami /groups | findstr Share
```
Shows only the lines containing "Share".
- | findstr Share: filter the output for a word (CMD's version of a search)

runas   (CMD)   Lab 13
```
runas /user:<username> cmd
```
Opens a Command Prompt as a different user, to test what they can and can't do.
- /user:<username>: the account to run as
- cmd: the program to open

---

FILES, SHARES AND PERMISSIONS

Basic file commands   (CMD)   Lab 13
```
cd C:\LabShare
mkdir C:\LabShare
dir /b C:\LabShare
echo This is a test file > test.txt
echo More text >> test.txt
type test.txt
exit
```
- cd: change folder
- mkdir: make a folder
- dir /b: list files, bare format (names only)
- echo text > file: write text to a file (replaces what's there)
- echo text >> file: add text to the end of a file
- type: show a file's contents
- exit: close the window

Copy-Item   (PS)   Lab 09
```
Copy-Item <source> <destination>
```
Copies a file, e.g. Copy-Item C:\Windows\System32\cmd.exe "$env:USERPROFILE\Desktop\svchost.exe"
- $env:USERPROFILE: your user folder (C:\Users\yourname) without typing your name

```
Copy-Item C:\Windows\System32\cmd.exe C:\Users\Public\test-app.exe
```
What it does: copies Command Prompt into the Public folder under a new name, to stand in for an unapproved downloaded program. (Lab 18)
- Copy-Item: the cmdlet that copies a file (source first, then destination)
- C:\Windows\System32\cmd.exe: the source, the real Command Prompt program
- C:\Users\Public\test-app.exe: the destination, the shared Public folder with the new name

Remove-Item   (PS)   Lab 18
```
Remove-Item C:\Users\Public\test-app.exe
```
What it does: deletes a file, here the test copy, so no stray programs are left behind.
- Remove-Item: the cmdlet that deletes a file or folder
- C:\Users\Public\test-app.exe: the file to delete

Get-ChildItem   (PS, Admin)   Lab 18
```
Get-ChildItem C:\Users -Recurse -Filter <filename> -ErrorAction SilentlyContinue | Select-Object FullName
```
What it does: searches every user profile for a file by name and shows its full path, so you don't have to guess folder names like tuser or tuser.SILKYLAB.
- Get-ChildItem: the cmdlet that lists files and folders (PowerShell's dir)
- C:\Users: the folder to start searching in
- -Recurse: also search every folder inside it, all the way down
- -Filter: only return items matching this name
- <filename>: the file to look for, e.g. test-app.exe
- -ErrorAction: what to do when an error happens
- SilentlyContinue: hide the error and keep going (skips folders you can't open)
- |: hands the results to the next command
- Select-Object: keeps only the property you name
- FullName: the file's complete path

net share   (CMD, Admin)   Lab 13
```
net share LabShare=C:\LabShare /grant:Everyone,FULL
```
Shares a folder on the network.
- LabShare=C:\LabShare: share name = local folder
- /grant:Everyone,FULL: share permission. Real security is set with NTFS permissions (icacls).

net use   (CMD)   Lab 13
```
net use S: \\<computer>\<share> /persistent:yes
```
Maps a network drive.
- S:: the drive letter
- \\<computer>\<share>: the UNC path to the share (%COMPUTERNAME% = this PC)
- /persistent:yes: reconnect it at every logon

```
net use
```
Lists mapped drives and their status. System error 67 = the share name or path is wrong (often a typo).

icacls   (CMD, Admin)   Lab 13
```
icacls C:\LabShare
```
Shows who has which NTFS permissions on a folder.

```
icacls C:\LabShare /grant <group>:(OI)(CI)M
```
Gives a group permission on the folder and everything inside it.
- (OI): object inherit, applies to files inside
- (CI): container inherit, applies to subfolders
- F = Full control, M = Modify, RX = Read and execute

```
icacls C:\LabShare /inheritance:r
```
Removes permissions inherited from the parent folder, so only the ones you set apply. Grant your own permissions first, or you can lock yourself out.
- /inheritance:r: remove inherited permissions

---

DISK AND STORAGE

fsutil   (CMD, Admin)   Lab 12
```
fsutil file createnew C:\Users\<username>\Downloads\old_backup.zip 5368709120
```
Creates a dummy file of an exact size (5 GB here) to practise a full drive.
- file createnew: make a new empty file
- 5368709120: size in bytes (5 x 1024 x 1024 x 1024)

---

BITLOCKER AND TPM

Get-Tpm   (PS, Admin)   Labs 14, 20
```
Get-Tpm
```
Checks the TPM chip is present and ready. Look for TpmPresent and TpmReady: True.

manage-bde   (CMD/PS, Admin)   Labs 05, 14, 21
```
manage-bde -status C:
```
Shows encryption status, percentage encrypted, and whether protection is on.

```
manage-bde -protectors -get C:
```
Lists the drive's protectors (TPM, recovery password) and shows the 48-digit recovery key. Check this before relying on a key.
- -protectors -get: show the protectors

```
manage-bde -protectors -add C: -RecoveryPassword
manage-bde -protectors -add C: -TPM
```
Adds a recovery password, or adds the TPM back.
- -RecoveryPassword: generate a 48-digit recovery key
- -TPM: use the TPM chip to unlock the drive automatically at boot

```
manage-bde -protectors -enable C:
```
Turns protection on (resumes BitLocker).

```
manage-bde -forcerecovery C:
```
Forces the recovery screen at next boot (lab use: practise entering the key). It removes the TPM protector, so add it back afterwards.

Confirm-SecureBootUEFI   (PS, Admin)   Lab 21
```
Confirm-SecureBootUEFI
```
What it does: asks the firmware whether Secure Boot is switched on and returns True or False. (Lab 21)
- Confirm: the PowerShell verb for "check and return True or False"
- SecureBootUEFI: the noun. Secure Boot is a UEFI firmware feature that only lets signed, trusted boot code start.
An error saying "not supported on this platform" means the PC is booting in legacy BIOS mode, not UEFI.

---

ENTRA ID AND INTUNE

dsregcmd   (CMD/PS)   Labs 20, 25
```
dsregcmd /status
```
What it does: shows how this device is registered: to Entra ID (the cloud), to an on-premises domain, or to neither. (Lab 20)
- dsregcmd: Windows' Device Registration tool, the main tool for troubleshooting Entra join and Intune enrolment
- /status: a switch that only reports the current join state and changes nothing
Look for AzureAdJoined : YES, DomainJoined, and an Intune address in MdmUrl (proves it enrolled in Intune, not just Entra).

hostname   (CMD/PS)   Lab 25
```
hostname
```
What it does: shows this PC's name. (Lab 25)
- hostname: the whole command, with no extra parts. It changes nothing.
After an Autopilot build, a name matching the profile's template (e.g. SILKY- plus four digits) proves the profile applied.

net localgroup administrators   (CMD/PS)   Lab 25
```
net localgroup administrators
```
What it does: lists who has admin rights on this PC. (Lab 25)
- net: the Windows networking and accounts tool
- localgroup: the part that works with local groups
- administrators: the group to list
A standard user shouldn't be listed. The LAPS account and codes starting S-1-12-1 (Entra admin roles) are normal. Listing a group doesn't need admin.

reagentc   (CMD/PS, Admin)   Lab 25
```
reagentc /info
```
What it does: shows whether the Windows Recovery Environment is switched on. (Lab 25)
- reagentc: the Windows Recovery Environment configuration tool
- /info: only displays the status and changes nothing
Look for Windows RE status : Enabled before a remote wipe or reset.

Dynamic group rule for Autopilot devices   (Entra admin center)   Lab 25
```
(device.devicePhysicalIDs -any (_ -startsWith "[ZTDId]"))
```
What it does: adds every device Autopilot has registered to the group automatically. (Lab 25)
- ( ): the outer brackets wrap the whole rule
- device.: the rule looks at devices, not users
- devicePhysicalIDs: the list of ID tags on each device
- -any: at least one tag has to match
- ( ): the inner brackets hold the test for each tag
- _: the tag being tested
- -startsWith: checks how the tag begins
- "[ZTDId]": the tag Autopilot adds (Zero Touch Deployment ID), in quotes because it's text

Get-NetFirewallProfile   (PS)   Lab 22
```
Get-NetFirewallProfile -PolicyStore ActiveStore | Format-Table Name, Enabled, DefaultInboundAction
```
What it does: shows the firewall settings Windows is really using right now, after local and Intune settings are combined. (Lab 22)
- Get-NetFirewallProfile: reads the Domain, Private and Public firewall profiles
- -PolicyStore: which set of settings to read
- ActiveStore: the settings in force right now, from any source
- |: passes the results to the next command
- Format-Table: shows them as a table
- Name, Enabled, DefaultInboundAction: the three columns to show
Look for Enabled True and DefaultInboundAction Block on all three profiles.

IntuneWinAppUtil   (Terminal, inside the tool's folder)   Lab 26
```
.\IntuneWinAppUtil.exe -c C:\IntuneLab\Source -s 7z2606-x64.msi -o C:\IntuneLab\Output -q
```
What it does: wraps an installer into an .intunewin package for a Win32 app in Intune. (Lab 26)
- .\: run the program from the current folder
- IntuneWinAppUtil.exe: Microsoft's Win32 Content Prep Tool
- -c C:\IntuneLab\Source: the source folder holding the installer (everything in it gets packaged)
- -s 7z2606-x64.msi: the setup file to package
- -o C:\IntuneLab\Output: where the .intunewin file goes
- -q: quiet mode, no questions
If double-clicking it closes with nothing made, run it from Terminal to see the error.

msiexec   (Intune install command)   Lab 26
```
msiexec /i "<installer>.msi" /qn
```
What it does: installs an MSI silently. (Lab 26)
- msiexec: the Windows program that runs .msi installers
- /i: install
- "<installer>.msi": the installer file, in quotes
- /qn: quiet, no windows or questions

Get-Service IntuneManagementExtension   (PS)   Lab 26
```
Get-Service IntuneManagementExtension
```
What it does: shows whether the Intune Management Extension (the app installer helper) is running. (Lab 26)
- Get-Service: shows a Windows service and its status
- IntuneManagementExtension: the service name
Look for Status : Running. Its logs are in C:\ProgramData\Microsoft\IntuneManagementExtension\Logs (AppWorkload.log for apps).

Get-Service Sense   (PS)   Lab 28
```
Get-Service Sense
```
What it does: shows whether the Defender for Endpoint sensor service is running. (Lab 28)
- Get-Service: the PowerShell command that shows Windows services and their status
- Sense: the name of the Defender for Endpoint sensor service. Its display name is Windows Defender Advanced Threat Protection.
Look for Status : Running. If it's stopped or missing, the PC isn't onboarded properly and won't send alerts or a timeline to the Defender portal. No admin rights needed.

tzutil   (CMD/PS)   Lab 26
```
tzutil /g
```
What it does: shows the PC's current time zone. (Lab 26)
- tzutil: the Windows Time Zone Utility
- /g: get the current time zone, change nothing
Melbourne and Sydney show as AUS Eastern Standard Time.

Get-ItemProperty   (PS)   Lab 24
```
Get-ItemProperty HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device\Update
```
What it does: lists the Windows Update policy values that Intune has put on this device. (Lab 24)
- Get-ItemProperty: reads the values stored in a registry key
- HKLM: the HKEY_LOCAL_MACHINE part of the registry (settings for the whole computer). The colon lets PowerShell treat it like a drive.
- \SOFTWARE\Microsoft\PolicyManager: where Windows keeps policies from a management service like Intune
- \current\device: the policies in force right now for the whole device
- \Update: the Windows Update policies
Look for the Defer and ConfigureDeadline values, and SetDisablePauseUXAccess : 1 (the user can't pause updates).

wusa   (CMD/PS, Admin)   Lab 24 (reference only, not run)
```
wusa /uninstall /kb:<KB-number>
```
What it does: removes one Windows update from this PC.
- wusa: the Windows Update Standalone Installer
- /uninstall: remove an update instead of installing one
- /kb: the update to remove, by its Knowledge Base number
- `<KB-number>`: the digits from Update history, without the letters KB

---

ACTIVE DIRECTORY (PowerShell on the DC, or a PC with RSAT)

```
Get-ADDomain
```
Shows the domain's name, NetBIOS name, forest and key DC roles. (Lab 16)

```
Get-ADComputer -Filter *
```
Lists every computer account. Confirms a PC joined the domain. (Lab 16)
- -Filter *: return everything (* = all)

```
Get-ADGroupMember -Identity "<group>"
```
Lists who is in a group. (Lab 16)
- -Identity: which group

```
Get-ADUser <username> | Select DistinguishedName
```
Shows which OU a user lives in. First check when a GPO applies to one person but not another. (Lab 16)
- | Select DistinguishedName: show only the full AD path

```
Get-ADComputer -Filter * | Select Name
```
What it does: lists every computer account in AD and shows only their names. Use it to find a PC's real name (it may not match the VM name). (Lab 18)
- Get-ADComputer: the cmdlet that reads computer accounts from Active Directory
- -Filter: which computers to return
- `*`: a wildcard meaning all of them
- |: hands the results to the next command
- Select: keeps only the columns you name
- Name: the computer's name

```
New-ADOrganizationalUnit -Name "Lab-Workstations" -Path "DC=silkylab,DC=local"
```
What it does: creates a new OU at the top level of the domain. GPOs can't be linked to the default Computers container, so workstations need their own OU. (Lab 18)
- New-ADOrganizationalUnit: the cmdlet that creates an Organizational Unit (OU)
- -Name: the new OU's name
- "Lab-Workstations": the name itself, in quotes so it's read as one piece of text
- -Path: where in AD to create it
- "DC=silkylab,DC=local": the domain root as a distinguished name. DC = Domain Component, so silkylab.local is split into its two parts, with a comma between them

```
$pc = Get-ADComputer "<computer-name>"
```
What it does: finds a computer account and saves it in a variable, so the next command stays short. (Lab 18)
- $pc: a variable named pc. The $ marks it as a variable (a labelled box that holds a result)
- =: puts the result on the right into the variable on the left
- Get-ADComputer: reads a computer account from AD
- "<computer-name>": the PC's name, in quotes

```
Move-ADObject $pc -TargetPath "OU=Lab-Workstations,DC=silkylab,DC=local"
```
What it does: moves the computer into the Lab-Workstations OU, so GPOs linked there apply to it. (Lab 18)
- Move-ADObject: the cmdlet that moves any AD object (user, computer, group)
- $pc: the computer saved by the previous command
- -TargetPath: where to move it to
- "OU=Lab-Workstations,DC=silkylab,DC=local": the destination as a distinguished name. OU= is the Organizational Unit, the DC= parts are the domain. Commas separate each part

```
(Get-ADComputer "<computer-name>").DistinguishedName
```
What it does: shows a computer's full AD location, to confirm a move worked. (Lab 18)
- ( ): run the command inside first, then use its result
- Get-ADComputer: reads the computer account
- "<computer-name>": the PC's name
- .: reaches into the result to pick out one property
- DistinguishedName: the object's full path in AD. It should now include OU=Lab-Workstations

---

EXCHANGE ONLINE (PowerShell, on the admin laptop)

Set-ExecutionPolicy   (PS)   Lab 27
```
Set-ExecutionPolicy RemoteSigned -Scope Process
```
What it does: lets signed scripts and modules run in this PowerShell window only, until it's closed. (Lab 27)
- Set-ExecutionPolicy: the PowerShell command that changes which scripts are allowed to run
- RemoteSigned: scripts made on this PC can run, and scripts downloaded from the internet must be signed by a trusted publisher
- -Scope: where the change applies
- Process: only this PowerShell window. The rest of the PC isn't changed and the setting disappears when the window closes.
Needed when a fresh window won't load the Exchange Online module.

Connect-ExchangeOnline   (PS)   Lab 27
```
Connect-ExchangeOnline
```
What it does: signs in to Exchange Online so the Exchange commands work in this window. (Lab 27)
- Connect-ExchangeOnline: the command from the Exchange Online PowerShell module that opens the connection. It opens a Microsoft sign-in window for the admin account and MFA.

Get-HostedOutboundSpamFilterPolicy   (PS, Exchange Online)   Lab 27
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
Off = blocked. Automatic = Microsoft decides. On = allowed.

Set-HostedOutboundSpamFilterPolicy   (PS, Exchange Online)   Lab 27
```
Set-HostedOutboundSpamFilterPolicy -Identity Default -AutoForwardingMode Off
```
What it does: blocks automatic forwarding to addresses outside the organisation for everyone covered by the default policy. (Lab 27)
- Set-HostedOutboundSpamFilterPolicy: changes the outbound anti-spam policy
- -Identity: which policy to change
- Default: the built-in policy that covers everyone in the tenant
- -AutoForwardingMode: the automatic forwarding setting
- Off: block it
No message means it worked. Prove it with the Get command above.

Enable-OrganizationCustomization   (PS, Exchange Online)   Lab 27
```
Enable-OrganizationCustomization
```
What it does: switches on the ability to customise some Exchange Online settings in a new tenant. Only needed once per tenant. (Lab 27)
- Enable-OrganizationCustomization: the whole command, with no extra settings needed
A red "already enabled" message means there's nothing left to do. In a new tenant other commands may still refuse for a few hours until the change reaches everywhere.

---

GROUP POLICY

```
gpupdate /force
```
Applies Group Policy now instead of waiting about 90 minutes. (CMD/PS, Labs 16, 17, 18)
- /force: reapply every policy, not just changed ones

```
gpresult /r /scope:user
```
Shows which user policies applied. Run it in the affected user's own session. (CMD/PS, Lab 16)
- /r: summary report
- /scope:user: user policies only (/scope:computer for the computer half, needs Admin)

```
gpresult /r /scope:computer
```
What it does: shows which computer policies applied to this PC, e.g. to confirm an AppLocker GPO arrived. (CMD/PS, Admin, Lab 18)
- gpresult: the tool that reports which Group Policy settings applied
- /r: give the short summary report
- /scope:computer: computer policies only. The colon joins the switch to its value

---

TIME (Kerberos fails if clocks are more than 5 minutes apart)

```
Get-TimeZone
Set-TimeZone -Id "AUS Eastern Standard Time"
```
Shows, then sets, the time zone (Canberra, Melbourne, Sydney). (PS, Lab 16)
- -Id: Windows' internal name for the zone. Get-TimeZone -ListAvailable lists them all.

```
w32tm /query /status
w32tm /query /source
```
Shows where the clock gets its time, and when it last synced. On a domain PC the source should be the DC. (CMD/PS, Lab 16)

```
w32tm /resync /force
```
Syncs the clock now. (Admin, Lab 16)
- /force: sync even if the time gap is large

```
w32tm /config /manualpeerlist:"time.windows.com,0x8" /syncfromflags:manual /reliable:yes /update
```
Makes the first DC sync with an internet time server and act as the domain's trusted clock. Run Restart-Service w32time afterwards. (Admin, on the DC only, Lab 16)
- /manualpeerlist: the time server to use (0x8 = ask as a normal client)
- /syncfromflags:manual: use that list
- /reliable:yes: advertise this DC as a trusted time source
- /update: load the new settings now

---

AUDIT POLICY AND SECURITY LOG (on the DC, Admin)

```
auditpol /get /category:*
```
Shows the audit policy the machine is actually using, every subcategory. The source of truth, not the GPO. (CMD/PS, Lab 17)
- /get: display current settings
- /category:*: all categories

```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768} -MaxEvents 5
```
Newest events of one ID from the Security log. Swap the Id for any event. (PS, Lab 17)
- -FilterHashtable: filter at the source (fast)
- LogName / Id: which log, which event
- -MaxEvents: how many, newest first

```
(Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 1).Message
```
Full text of the newest event, with every field. (PS, Lab 17)
- .Message: full text instead of the summary

```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4672} -MaxEvents 5 | Format-List TimeCreated, Message
```
Newest privileged (admin) logons. (PS, Lab 17)
- Format-List: show chosen properties one per line

```
$events = Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20
$events | Select-Object TimeCreated, @{n='Account';e={$_.Properties[5].Value}}, @{n='LogonType';e={$_.Properties[8].Value}}, @{n='SourceIP';e={$_.Properties[18].Value}} | Format-Table -AutoSize
```
Logon events as a table: when, who, how, from where. (PS, Lab 17)
- $events =: store results in a variable to reuse
- @{n='name';e={...}}: calculated column (n = name, e = expression)
- 4624 data positions: [5] account, [8] logon type, [10] Kerberos or NTLM, [18] source IP

Key event IDs: 4624 logon OK, 4625 logon failed, 4672 admin logon, 4720 user created, 4724 password reset, 4728/4732 added to group, 4740 locked out, 4768 Kerberos TGT, 4771 Kerberos pre-auth failed, 4776 NTLM check
Logon types: 2 keyboard, 3 network, 5 service, 10 RDP

---

APPLICATION CONTROL: APPLOCKER (on the workstation, Admin)

Run these on the PC the AppLocker GPO applies to, not the DC. The DC has no AppLocker rules, so results there mean nothing.

```
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-AppLocker/EXE and DLL';Id=8003} | Format-List TimeCreated,Message
```
What it does: finds audit-mode events: a program was allowed, but would have been blocked if AppLocker were enforced. (PS, Lab 18)
- Get-WinEvent: the cmdlet that reads Windows event logs (the command-line Event Viewer)
- -FilterHashtable: filters with a set of conditions inside the log itself, so it's fast
- @{ }: a hashtable, a list of name = value conditions. @ marks the start, the curly braces hold the conditions
- LogName=: which log to search
- 'Microsoft-Windows-AppLocker/EXE and DLL': the AppLocker log for programs and DLLs. Single quotes because the name has spaces. Event Viewer path: Applications and Services Logs > Microsoft > Windows > AppLocker
- ;: separates the two conditions
- Id=8003: "allowed, but would have been blocked" for programs
- |: hands the events to the next command
- Format-List: shows each event as a vertical list, so the message isn't cut off
- TimeCreated: when the event happened
- ,: separates the two property names
- Message: the full event text, including the file path

```
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-AppLocker/MSI and Script';Id=8006} | Format-List TimeCreated,Message
```
What it does: the same check for scripts and installers. (PS, Lab 18)
- Same parts as above, except:
- 'Microsoft-Windows-AppLocker/MSI and Script': the AppLocker log for installers (.msi) and scripts (.bat, .cmd, .ps1, .vbs, .js)
- Id=8006: "allowed, but would have been blocked" for scripts and installers

Swap the Id to see blocked events in enforce mode: 8004 in the EXE and DLL log, 8007 in the MSI and Script log.

```
Get-AppLockerPolicy -Effective | Test-AppLockerPolicy -Path <file-path> -User <DOMAIN\user>
```
What it does: asks the AppLocker rules in force on this PC whether a user would be allowed to run a file, and which rule decides, without running it. (PS, Lab 18)
- Get-AppLockerPolicy: the cmdlet that reads AppLocker rules
- -Effective: the merged policy actually in force on this PC (GPO plus local rules)
- |: hands that policy to the next cmdlet
- Test-AppLockerPolicy: checks a file against the policy and gives the verdict
- -Path: which file to test
- <file-path>: the full path, e.g. C:\Users\Public\test-app.exe
- -User: which user to test as (rules can differ by user or group)
- <DOMAIN\user>: the domain, a backslash, then the username, e.g. SILKYLAB\tuser
- Results: Allowed (MatchingRule names the rule), Denied (an explicit deny rule), DeniedByDefault (no rule allows it, so it's blocked: implicit deny)

AppLocker event IDs
| Result | Programs (EXE and DLL log) | Scripts and installers (MSI and Script log) |
|---|---|---|
| Allowed | 8002 | 8005 |
| Would have been blocked (audit mode) | 8003 | 8006 |
| Blocked (enforce mode) | 8004 | 8007 |

---

VIRTUALBOX (host laptop, CMD)

```
VBoxManage natnetwork add --netname LabNet --network "<lab-subnet>/24" --enable --dhcp on
VBoxManage natnetwork list
```
Creates a NAT Network for lab VMs, then lists NAT networks to check it worked. (Lab 16)
- --netname: the network's name
- --network: the address range
- --enable: switch it on
- --dhcp on: hand out addresses automatically

---

OUTLOOK (classic Outlook only)

```
outlook.exe /safe
```
Starts classic Outlook without add-ins. If it works in safe mode, an add-in is the problem. Not supported in new Outlook. (Lab 11)

---

LAB 19: LINUX, SSH, VIRTUALBOX AND SPLUNK

Linux commands run on Ubuntu Server over SSH. SPL searches go in Splunk's Search and Reporting app. Windows commands run in Terminal on my laptop (the VirtualBox host), except Test-NetConnection, which runs on DC01.

SSH KEYS (Windows Terminal on my laptop)

```
ssh-keygen -t ed25519 -C "omen-lab"
```
What it does: creates a new SSH key pair. The private key stays on the laptop and the public key goes to the server. (Lab 19)
- ssh-keygen: the key-making tool built into Windows 11
- -t: the type of key
- ed25519: a modern, fast and strong key type, current best practice over older RSA keys
- -C: adds a comment (a label) inside the key
- "omen-lab": the label. The quotes keep it as one piece of text.

```
cd $env:USERPROFILE\.ssh
```
What it does: moves into the hidden folder where SSH keys are stored. (Lab 19)
- cd: change directory
- `$env:`: tells PowerShell to read an environment variable
- USERPROFILE: the variable that holds your user folder
- \.ssh: the hidden SSH folder inside it

```
scp id_ed25519.pub <username>@<server-ip>:omen.pub
```
What it does: securely copies the public key to the server. (Lab 19)
- scp: secure copy, which sends files over SSH
- id_ed25519.pub: the public key file. Only the .pub file ever leaves the laptop.
- `<username>`: the account on the server
- `@`: "at this machine"
- `<server-ip>`: the server's address
- `:`: separates the machine from where the file goes
- omen.pub: the name the file gets in your home folder on the server

```
ssh <username>@<server-ip>
```
What it does: opens an SSH session to the server. (Lab 19)
- ssh: the Secure Shell program
- `<username>@<server-ip>`: which account, on which machine

```
ssh -p 2222 <username>@127.0.0.1
```
What it does: SSHes to your own laptop on port 2222, which VirtualBox port forwarding passes through to the VM. (Lab 19)
- ssh: the Secure Shell program
- -p 2222: use port 2222 instead of the default 22
- `<username>`: the account on the VM
- `@`: "at this machine"
- 127.0.0.1: the loopback address, which always means "this machine"


SSH KEYS (Ubuntu server)

```
mkdir -p ~/.ssh
```
What it does: makes sure your SSH folder exists. (Lab 19)
- mkdir: make directory
- -p: don't complain if it already exists
- `~`: your home folder
- /.ssh: the hidden SSH folder inside it

```
cat omen.pub >> ~/.ssh/authorized_keys
```
What it does: adds your public key to the list of keys allowed to log in. (Lab 19)
- cat: prints the contents of a file
- omen.pub: the public key you copied across
- `>>`: adds to the end of a file without wiping it. A single `>` would overwrite the file.
- ~/.ssh/authorized_keys: the file sshd checks for allowed keys

```
chmod 600 ~/.ssh/authorized_keys
```
What it does: makes the key list readable and writable by you only. sshd refuses keys in a file other people can change. (Lab 19)
- chmod: change file permissions
- 600: the owner can read and write, nobody else can do anything
- ~/.ssh/authorized_keys: the file to change


SSH HARDENING (Ubuntu server)

```
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```
What it does: creates and opens your own SSH settings file in a text editor. (Lab 19)
- sudo: run as root
- nano: a simple text editor that runs in the terminal
- /etc/ssh/sshd_config.d/: the folder for extra SSH server settings
- 10-hardening.conf: your file. The 10- makes it load before Ubuntu's 50-cloud-init.conf, and sshd keeps the first value it reads for each setting.

Lines in the file:
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
- PasswordAuthentication no: no logging in with a password
- KbdInteractiveAuthentication no: closes the other "type a password" route
- PermitRootLogin no: nobody can log in directly as root

In nano: Ctrl + O then Enter saves, Ctrl + X exits.

```
sudo sshd -t
```
What it does: checks the SSH config for mistakes without changing anything. No output means no errors. (Lab 19)
- sudo: run as root
- sshd: the SSH server program
- -t: test mode

```
sudo systemctl restart ssh
```
What it does: restarts the SSH service so it reads the new settings. (Lab 19)
- sudo: run as root
- systemctl: the tool that controls Linux services
- restart: stop and start again
- ssh: the SSH service's name on Ubuntu

```
sudo sshd -T | grep -i passwordauth
```
What it does: shows the password login setting sshd is actually using after reading every config file. (Lab 19)
- sudo: run as root
- sshd: the SSH server program
- -T: print the effective settings
- `|`: the pipe, which sends the output into the next command
- grep: shows only lines that match
- -i: ignore upper and lower case
- passwordauth: the text to look for

```
sudo sshd -T | grep -Ei "passwordauth|permitroot|kbdinter"
```
What it does: shows all three hardening settings at once. (Lab 19)
- sudo sshd -T: print the effective SSH settings, as root
- `|`: send them into grep
- grep: show only matching lines
- -E: extended patterns, which lets `|` inside the quotes mean "or"
- -i: ignore case
- "passwordauth|permitroot|kbdinter": match any of the three settings


FIREWALL WITH UFW (Ubuntu server)

```
sudo ufw default deny incoming
```
What it does: blocks every incoming connection unless a rule allows it. (Lab 19)
- sudo: run as root
- ufw: Uncomplicated Firewall, Ubuntu's firewall tool
- default: change the default policy
- deny: block
- incoming: traffic coming in to the server

```
sudo ufw default allow outgoing
```
What it does: lets the server start its own connections out, for updates. (Lab 19)
- default: change the default policy
- allow: let it through
- outgoing: traffic leaving the server

```
sudo ufw allow from <subnet>/24 to any port 22 proto tcp
```
What it does: allows SSH, but only from one network. (Lab 19)
- allow: add an allow rule
- from `<subnet>/24`: only from addresses in that network. /24 means the first three numbers must match.
- to any: to any address on this server
- port 22: the SSH port. On Splunk01 I added the same rule for port 8000 (Splunk web).
- proto tcp: TCP only

```
sudo ufw enable
```
What it does: turns the firewall on now and at every boot. (Lab 19)
- enable: switch ufw on

```
sudo ufw status verbose
```
What it does: shows whether ufw is on, the default policies, the logging level and every rule. (Lab 19)
- status: show the current state
- verbose: include the defaults and logging level

```
sudo tail -n 5 /var/log/ufw.log
```
What it does: shows the last five lines of the firewall log, where blocked connections appear as UFW BLOCK. (Lab 19)
- sudo: run as root (the log isn't readable by everyone)
- tail: shows the end of a file
- -n 5: the last five lines
- /var/log/ufw.log: the firewall log


HARDWARE CHECK (Ubuntu server)

```
grep -c avx /proc/cpuinfo
```
What it does: counts how many lines of CPU information mention AVX. 0 means no AVX, so current Splunk can't run. (Lab 19)
- grep: searches for text
- -c: count matching lines instead of printing them
- avx: the CPU feature to look for
- /proc/cpuinfo: a special file where Linux lists the CPU's details and features


WINDOWS HOST: BITLOCKER AND HYPERVISOR (Terminal as Administrator on my laptop)

```
manage-bde -protectors -get C:
```
What it does: lists the BitLocker protectors on the C: drive, including the recovery key. Save the key offline before changing boot settings, and never put it in a screenshot. (Lab 19)
- manage-bde: Windows' BitLocker command-line tool
- -protectors: work with the drive's key protectors
- -get: show them
- C:: the drive to check

```
bcdedit /set hypervisorlaunchtype off
```
What it does: stops the Windows hypervisor from starting at boot, so VirtualBox can use the CPU directly and pass AVX to VMs. This weakens Memory Integrity protection. (Lab 19)
- bcdedit: edits the Windows boot configuration
- /set: change a setting
- hypervisorlaunchtype: the setting that decides whether the hypervisor starts
- off: don't start it. Use auto to turn it back on.


VIRTUALBOX PORT FORWARDING (Terminal on my laptop)

```
cd "C:\Program Files\Oracle\VirtualBox"
```
What it does: moves into the VirtualBox install folder, where VBoxManage lives. (Lab 19)
- cd: change directory
- "C:\Program Files\Oracle\VirtualBox": the folder. The quotes are needed because the path has a space in it.

```
.\VBoxManage natnetwork modify --netname LabNet --port-forward-4 "splunk01-ssh:tcp:[127.0.0.1]:2222:[<vm-ip>]:22"
```
What it does: adds a rule so connections to port 2222 on the laptop go through to SSH on the VM. (Lab 19)
- `.\`: run the program from this folder
- VBoxManage: VirtualBox's command-line tool
- natnetwork modify: change an existing NAT Network
- --netname LabNet: which network to change
- --port-forward-4: add an IPv4 port forwarding rule
- "splunk01-ssh:tcp:[127.0.0.1]:2222:[`<vm-ip>`]:22": the rule, in parts separated by colons
- splunk01-ssh: the rule's name
- tcp: the protocol
- [127.0.0.1]: only listen on the laptop itself
- 2222: the port on the laptop
- [`<vm-ip>`]: the VM's address on LabNet
- 22: the port on the VM

```
.\VBoxManage natnetwork list
```
What it does: lists the NAT Networks with their settings and port forwarding rules, to check a change worked. (Lab 19)
- natnetwork list: show every NAT Network


TEST TRAFFIC (PowerShell on DC01)

```
Test-NetConnection <splunk01-ip> -Port 3389
```
What it does: tries to connect to a machine on a port. I used it to make ufw block and log a connection. (Lab 19)
- Test-NetConnection: a PowerShell cmdlet that tests a connection to an address and port
- `<splunk01-ip>`: the address to test
- -Port 3389: the port to try (Remote Desktop)


INSTALLING AND RUNNING SPLUNK (Ubuntu, Splunk01)

```
sudo dpkg -i <splunk-package>.deb
```
What it does: installs the Splunk package and creates the splunk user. (Lab 19)
- sudo: run as root
- dpkg: Ubuntu's package installer
- -i: install
- `<splunk-package>`.deb: the downloaded installer file

```
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```
What it does: starts Splunk for the first time as the splunk user and accepts the licence. It asks you to create the Splunk web admin account. (Lab 19)
- sudo -u splunk: run as the splunk user instead of root
- /opt/splunk/bin/splunk: Splunk's own control program
- start: start Splunk
- --accept-license: accept the licence agreement

```
sudo -u splunk /opt/splunk/bin/splunk stop
```
What it does: stops Splunk cleanly so it can finish writing data. (Lab 19)
- stop: shut Splunk down

```
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
```
What it does: makes Splunk a Linux service that starts at every boot. (Lab 19)
- sudo: run as root, which is needed to create a service
- enable boot-start: start Splunk at boot
- -systemd-managed 1: use systemd, Linux's service manager (1 means yes)
- -user splunk: the service runs as the splunk user
- -group splunk: in the splunk group

```
sudo systemctl start Splunkd
```
What it does: starts the Splunk service. (Lab 19)
- systemctl: the tool that controls Linux services
- start: start the service
- Splunkd: Splunk's service name. The capital S matters.

```
sudo systemctl status Splunkd --no-pager
```
What it does: shows whether the Splunk service is running. (Lab 19)
- status: show the service's state and recent log lines
- Splunkd: Splunk's service
- --no-pager: print it all at once instead of in a scrolling viewer

```
sudo systemctl restart Splunkd
```
What it does: restarts Splunk, for example after changing its group membership. (Lab 19)
- restart: stop and start again

```
sudo usermod -aG adm splunk
```
What it does: lets the splunk user read system logs. On Ubuntu, files like auth.log and ufw.log are readable by the adm group. (Lab 19)
- sudo: run as root
- usermod: change a user account
- -a: append, which adds a group without removing the user's other groups
- -G adm: the group to add
- splunk: the user to change

```
sudo -u splunk /opt/splunk/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure
```
What it does: tells Splunk to watch the login log and keep reading new lines as they're written. (Lab 19)
- sudo -u splunk: run as the splunk user
- /opt/splunk/bin/splunk: Splunk's control program
- add monitor: start watching a file
- /var/log/auth.log: Ubuntu's authentication log (SSH logins and sudo use)
- -sourcetype linux_secure: label it as Linux security logs

```
sudo -u splunk /opt/splunk/bin/splunk add monitor /var/log/ufw.log -sourcetype syslog
```
What it does: tells Splunk to watch the firewall log. (Lab 19)
- /var/log/ufw.log: where ufw writes its allow and block entries
- -sourcetype syslog: label it as standard Linux system log format

```
sudo -u splunk /opt/splunk/bin/splunk list monitor
```
What it does: lists every file and folder Splunk is monitoring. This is how I found ufw.log was missing. (Lab 19)
- list monitor: show the monitored inputs

```
sudo shutdown -h now
```
What it does: shuts the server down cleanly straight away. Services, including Splunk, stop properly first. (Lab 19)
- sudo: run as root
- shutdown: the program that runs shutdowns
- -h: halt, which powers off instead of rebooting (-r would reboot)
- now: do it immediately


SPLUNK SEARCHES (SPL, in Search and Reporting)

Every search follows the same pattern: where to look, then `|`, then what to do with it. Set the time picker (right of the search bar) before searching. An empty result can just mean the time range is too short.

```
index=main | stats count by source
```
What it does: shows which log files have reached Splunk and how many events each has. (Lab 19)
- index=main: search the main index
- `|`: send the results into the next command
- stats count: count the events
- by source: one row per log file

```
index=main sourcetype=linux_secure "Accepted publickey"
```
What it does: finds every successful SSH key login. (Lab 19)
- sourcetype=linux_secure: only the login log
- "Accepted publickey": the phrase sshd writes when a key login works

```
index=main source="/var/log/ufw.log" "UFW BLOCK"
```
What it does: finds every connection the firewall blocked. (Lab 19)
- source="/var/log/ufw.log": only events from the firewall log
- "UFW BLOCK": only the blocked entries

```
index=main source="/var/log/ufw.log" "UFW BLOCK" | stats count by SRC, DPT
```
What it does: a table of who was blocked, on which port, and how many times. (Lab 19)
- index=main source="/var/log/ufw.log" "UFW BLOCK": the blocked events
- `|`: send them into the next command
- stats count: count them
- by SRC, DPT: one row per source address and destination port. Splunk pulls these fields out because ufw writes NAME=value.
- `,`: separates the two field names

```
index=main sourcetype=linux_secure "incorrect password"
```
What it does: finds failed sudo password attempts. The event also shows the command the person was trying to run. (Lab 19)
- "incorrect password": the phrase sudo writes when a password is wrong

```
index=main source="/var/log/auth.log" (sudo OR sshd) | sort _time | table _time _raw
```
What it does: lists every sudo and SSH line in time order, to read what happened before and after a sudo failure. (Lab 19)
- source="/var/log/auth.log": only the login log
- ( ): groups the two words
- sudo: lines mentioning sudo
- OR: match either word. It must be in capitals.
- sshd: lines from the SSH service
- `|`: send the results on
- sort _time: oldest first (-_time would put newest first)
- `|`: send them on again
- table _time _raw: show only the time and the full original log line

```
| tstats latest(_time) as last_seen where index=main by source | convert ctime(last_seen)
```
What it does: shows the last time each log file sent anything to Splunk, so a source that has gone quiet stands out. (Lab 19)
- `|` at the start: tstats builds its own results, so the search starts with a pipe
- tstats: a fast stats command that reads index summaries instead of every raw event
- latest(_time): the newest event's timestamp
- as last_seen: name that column last_seen
- where index=main: only the main index
- by source: one row per log file
- `|`: send the results on
- convert ctime(last_seen): turn the raw number timestamp into a readable date and time


THE FIVE SPL COMMANDS TO KNOW

These cover most basic SOC searches. They always go after a `|`.

- stats: counts or adds things up. Example: `| stats count by user`
- table: shows only the columns you pick. Example: `| table _time user src`
- sort: puts results in order. A minus sign means biggest first. Example: `| sort -count`
- timechart: counts over time, for a chart. Example: `| timechart count by source`
- where: keeps only rows that pass a test. Example: `| where count > 5`

---

PowerShell tips for not memorising
- Tab completion: type Get-Pro and press Tab. It works for parameters too.
- Get-Help <command> -Examples shows example commands.
- | Select <columns> keeps output short. | Format-Table -AutoSize makes it readable.
