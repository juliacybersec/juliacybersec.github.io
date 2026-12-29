---
title: "PowerShell Commands: Full List"
date: 2026-12-29 12:00:00 +1100
---

PowerShell Commands: Full List

These are the PowerShell commands I use the most in my home lab. I find the long ones hard to remember, so I keep them here where I can look them up. The last section has commands I'm still learning.

Every entry starts with what the whole command does, then explains every part in order. Most of these only show information and don't change anything. Where a command needs an Administrator window, I have said so.

Text in angle brackets, like `<name>`, is a placeholder. Swap in your own value and leave out the brackets.

The older Command Prompt tools such as ping, ipconfig and net user also work in PowerShell, so I have included the ones I still use.


QUICK LOOKUP

| I want to | Command |
|---|---|
| See which folder I'm in | `Get-Location` |
| See what's in the folder | `Get-ChildItem` |
| Move to another folder | `Set-Location <folder>` |
| Go up one folder | `Set-Location ..` |
| Make a folder | `New-Item -ItemType Directory -Name <name>` |
| Make a file | `New-Item -ItemType File -Name <name>` |
| Delete a file or folder | `Remove-Item <name>` |
| Check I can reach a site | `Test-Connection google.com` |
| Check a port is open | `Test-NetConnection <address> -Port 443` |
| See my IP and DNS server | `Get-NetIPConfiguration` |
| See my network adapters | `Get-NetAdapter` |
| Look up a name in DNS | `Resolve-DnsName google.com` |
| See saved DNS lookups | `Get-DnsClientCache` |
| See running programs | `Get-Process` |
| Check one service | `Get-Service -Name Spooler` |
| Restart a service (Admin) | `Restart-Service -Name Spooler` |
| Check the Windows Time service | `Get-Service -Name W32Time` |
| Check the clock is syncing (Admin) | `w32tm /query /status` |
| Sync the clock now (Admin) | `w32tm /resync` |
| List local accounts | `Get-LocalUser` |
| List local accounts, older way | `net user` |
| See one account's details | `net user <name>` |
| See who is a local admin | `net localgroup Administrators` |
| See who is a local admin, PowerShell way | `Get-LocalGroupMember -Group Administrators` |
| List local groups | `Get-LocalGroup` |
| Make a local account (Admin) | `New-LocalUser -Name <name>` |
| Turn an account off (Admin) | `Disable-LocalUser -Name <name>` |
| Delete an account (Admin) | `Remove-LocalUser -Name <name>` |
| Close a stuck program | `Stop-Process -Name <name>` |
| Check free disk space | `Get-Volume` |
| See which updates are installed | `Get-HotFix` |
| Apply Group Policy now | `gpupdate /force` |
| Test a command without running it | add `-WhatIf` to the end |
| Find a command | `Get-Command -Noun Service` |
| Get help on a command | `Get-Help Get-LocalUser` |


HOW POWERSHELL COMMANDS ARE NAMED

Every PowerShell command is a verb and a noun joined by a dash. Once I understood this I could guess a lot of commands.

- Get: show me something
- Set: change something
- New: create something
- Test: check something
- Start, Stop and Restart: control something that runs
- Resolve: turn a name into an address
- Add and Remove: put something in or take it out
- Enable and Disable: switch something on or off


GETTING AROUND

```
Get-Location
```
What it does: shows the folder you're in right now.
- Get: show me
- `-`: joins the verb and the noun
- Location: the folder you're in

Short version: pwd

```
Get-ChildItem
```
What it does: lists everything inside the folder you're in, both files and folders.
- Get: show me
- `-`: joins the verb and the noun
- ChildItem: the items inside the folder

Short versions: dir or ls

```
Set-Location -Path Documents
```
What it does: moves you into the Documents folder.
- Set: change it
- `-`: joins the verb and the noun
- Location: the folder you're in
- -Path: says the next word is the folder to go to. You can leave this out.
- Documents: the folder to move into

Short version: cd Documents

```
Set-Location ..
```
What it does: moves you up one folder.
- Set: change it
- `-`: joins the verb and the noun
- Location: the folder you're in
- `..`: two dots, meaning the folder one level above

Short version: cd ..

```
New-Item -ItemType Directory -Name Practice
```
What it does: makes a new folder called Practice inside the folder you're in.
- New: create
- `-`: joins the verb and the noun
- Item: a file or a folder
- -ItemType: says which kind of item to make
- Directory: a folder
- -Name: says the next word is the name
- Practice: the name of the folder. If the name has a space, put quotes around it.

Short version: mkdir Practice

```
New-Item -ItemType File -Name notes.txt
```
What it does: makes a new empty file called notes.txt in the folder you're in.
- New: create
- `-`: joins the verb and the noun
- Item: a file or a folder
- -ItemType: says which kind of item to make
- File: a file. This is the only word that changes from making a folder.
- -Name: says the next word is the name
- notes.txt: the name of the file, with its ending

```
Remove-Item notes.txt
```
What it does: deletes the file called notes.txt.
- Remove: delete it
- `-`: joins the verb and the noun
- Item: a file or a folder
- notes.txt: the file to delete

Be careful with this one. It doesn't go to the Recycle Bin, so you can't get it back from there.


NETWORK

```
Test-Connection google.com
```
What it does: sends four pings to google.com and shows how long each reply took.
- Test: check it
- `-`: joins the verb and the noun
- Connection: the link to the other computer
- google.com: the site to reach

```
ping google.com
```
What it does: the same check using the older Command Prompt tool.
- ping: the program that sends the test messages
- google.com: the site to reach

```
Test-NetConnection google.com
```
What it does: pings once, and also shows the IP address it reached and which network adapter was used.
- Test: check it
- `-`: joins the verb and the noun
- NetConnection: a network connection
- google.com: the site to reach

```
Test-NetConnection google.com -Port 443
```
What it does: checks whether one port is open on the other end. Ping can't do this.
- Test-NetConnection: tests a network connection
- google.com: the address to test
- -Port: says the next number is the port to try
- 443: the port for secure websites (HTTPS)

What to look for: TcpTestSucceeded should say True.

```
Get-NetIPConfiguration
```
What it does: shows your IP address, default gateway and DNS server for each connected adapter.
- Get: show me
- `-`: joins the verb and the noun
- NetIPConfiguration: the network settings

```
ipconfig
```
What it does: shows your IP address, subnet mask and gateway using the older tool.
- ipconfig: short for IP configuration

```
ipconfig /all
```
What it does: shows the same, plus DNS servers, MAC address and DHCP details.
- ipconfig: the program
- /all: show every detail

```
ipconfig /flushdns
```
What it does: clears the website addresses the PC has saved, so it looks them up fresh.
- ipconfig: the program
- /flushdns: empty the saved DNS lookups

I use this when one website won't load on one PC but works on another.

```
Get-NetAdapter
```
What it does: lists your network adapters with their name, status, MAC address and speed.
- Get: show me
- `-`: joins the verb and the noun
- NetAdapter: the network adapters, such as Wi-Fi and Ethernet

What to look for: Status should say Up on the adapter you're using.

```
Get-DnsClientServerAddress
```
What it does: lists the DNS servers each adapter is set to use.
- Get: show me
- `-`: joins the verb and the noun
- DnsClient: the part of Windows that does DNS lookups
- ServerAddress: the addresses of the DNS servers it asks

```
Resolve-DnsName google.com
```
What it does: looks up the IP addresses for google.com.
- Resolve: turn a name into an address
- `-`: joins the verb and the noun
- DnsName: the DNS name to look up
- google.com: the name you're asking about

```
Get-DnsClientCache
```
What it does: lists the website addresses the PC has looked up and saved.
- Get: show me
- `-`: joins the verb and the noun
- DnsClientCache: the saved DNS lookups

It can come back empty. That doesn't always mean something is wrong.

```
ipconfig /displaydns
```
What it does: shows the saved DNS lookups using the older tool. If it says it needs elevation, use an Administrator window.
- ipconfig: the program
- /displaydns: show the saved DNS lookups

```
nslookup google.com
```
What it does: the same kind of lookup using the older tool. It also shows which DNS server answered.
- nslookup: short for name server lookup
- google.com: the name to look up


PROCESSES (RUNNING PROGRAMS)

```
Get-Process
```
What it does: lists every running program, like Task Manager.
- Get: show me
- `-`: joins the verb and the noun
- Process: running programs

```
Get-Process -Name chrome
```
What it does: shows only the processes for one app.
- Get-Process: lists running programs
- -Name: only the ones with this name
- chrome: the program's name, without .exe on the end

```
Get-Process | Where-Object MainWindowTitle
```
What it does: lists only the programs that have a window open.
- Get-Process: gets every running program
- `|`: the pipe, which passes the list to the next command
- Where-Object: keeps only the ones that match
- MainWindowTitle: the text in the app's title bar. Background programs don't have one, so they drop out.

```
Get-Process | Where-Object {$_.MainWindowTitle -ne ""} | Select-Object Name,MainWindowTitle,Id
```
What it does: finds the same open programs, but shows only three columns.
- Get-Process: gets every running program
- `|`: the pipe, which passes the list to the next command
- Where-Object: keeps only the ones that match
- `{ }`: curly brackets around the test
- `$_`: the program being checked right now
- .MainWindowTitle: its title bar text
- -ne: not equal to
- `""`: empty quotes, meaning nothing
- `|`: passes the matches on
- Select-Object: picks which columns to show
- Name,MainWindowTitle,Id: the three columns, separated by commas


SERVICES

Anyone can look at a service, but you need an Administrator window to change one. I found this out when Start-Service and Restart-Service both came back red in a normal window.

```
Get-Service
```
What it does: lists every Windows service and whether it's running or stopped.
- Get: show me
- `-`: joins the verb and the noun
- Service: background Windows services

```
Get-Service -Name Spooler
```
What it does: shows whether the print spooler is running.
- Get-Service: reads Windows services
- -Name: only the one with this name
- Spooler: the print spooler

```
Start-Service -Name Spooler
```
What it does: starts the print spooler if it's stopped. Needs Administrator.
- Start: start it running
- `-`: joins the verb and the noun
- Service: background Windows services
- -Name: only the one with this name
- Spooler: the print spooler

```
Restart-Service -Name Spooler
```
What it does: stops the print spooler, then starts it again. This is a common fix for a stuck print queue. Needs Administrator.
- Restart: stop it, then start it
- `-`: joins the verb and the noun
- Service: background Windows services
- -Name: only the one with this name
- Spooler: the print spooler

```
Restart-Service -Name Spooler -Force
```
What it does: restarts the spooler even when other running services depend on it. Needs Administrator. Try it without -Force first.
- Restart-Service: stops a service, then starts it again
- -Name: only the one with this name
- Spooler: the print spooler
- -Force: go ahead even though other services rely on it

```
Get-Service | Where-Object { $_.StartType -eq 'Automatic' -and $_.Status -ne 'Running' }
```
What it does: lists services that are set to start on their own but aren't running right now.
- Get-Service: gets every service
- `|`: the pipe, which passes the list to the next command
- Where-Object: keeps only the ones that match
- `{ }`: curly brackets around the test
- `$_`: the service being checked right now
- .StartType: how the service is set to start
- -eq: equals
- 'Automatic': the text to match, in quotes
- -and: both tests must be true
- .Status: whether it's running or stopped
- -ne: not equal to
- 'Running': the text it must not match

What to look for: a short list is normal. Update services often start, do their job and stop again.


WINDOWS TIME AND GROUP POLICY SERVICES

Two service names I want to remember:
- gpsvc: Group Policy Client. It applies Group Policy settings to the PC, such as mapped drives.
- W32Time: Windows Time. It keeps the PC's clock in sync.

These two are linked on a domain PC. If the clock is more than 5 minutes out, Kerberos sign-in fails, and then Group Policy can't be applied. A missing mapped drive and a sign-in error about the time can be the same problem.

I have put these in the order I would run them. Use an Administrator window for all of them.

```
Get-Service -Name gpsvc,W32Time
```
What it does: shows whether both services are running.
- Get-Service: reads Windows services
- -Name: only the ones with these names
- gpsvc,W32Time: the two services, separated by a comma

What to look for: on a domain PC, W32Time should be Running. On a home PC it's normal to see it Stopped, because it only runs when it's needed.

```
Get-CimInstance Win32_Service -Filter "Name='W32Time'" | Select-Object StartMode, State
```
What it does: shows how the Windows Time service is set to start, and whether it's running now.
- Get-CimInstance: reads detailed information about Windows
- Win32_Service: the type of information to read, which is services
- -Filter: only the ones that match the test
- `"Name='W32Time'"`: the test. The name must be W32Time. The double quotes go around the whole test and the single quotes go around the name.
- `|`: the pipe, which passes the result to the next command
- Select-Object: picks which columns to show
- StartMode, State: the two columns, separated by a comma

What to look for: if StartMode is Disabled, something or someone turned it off. If it's Auto but State is Stopped, it has crashed or been stopped.

```
Set-Service -Name W32Time -StartupType Automatic
```
What it does: sets the Windows Time service to start on its own when Windows starts. It doesn't start it right now.
- Set: change it
- `-`: joins the verb and the noun
- Service: background Windows services
- -Name: only the one with this name
- W32Time: the Windows Time service
- -StartupType: how the service should start
- Automatic: on its own when Windows starts

```
Start-Service W32Time
```
What it does: starts the Windows Time service now.
- Start: start it running
- `-`: joins the verb and the noun
- Service: background Windows services
- W32Time: the Windows Time service. You can leave out -Name here.

```
w32tm /query /status
```
What it does: shows where the PC gets its time from and when it last synced.
- w32tm: the Windows Time tool. It's an older tool that also works in PowerShell.
- /query: ask for information, without changing anything
- /status: show the current sync status

What to look for: Source should be the domain controller on a domain PC. If it says Local CMOS Clock, the PC isn't syncing with anything.

```
w32tm /resync
```
What it does: tells the PC to sync its clock now. The Windows Time service has to be running first.
- w32tm: the Windows Time tool
- /resync: sync the clock again


LOCAL USER ACCOUNTS

```
Get-LocalUser
```
What it does: lists the accounts on this PC and whether each one is enabled.
- Get: show me
- `-`: joins the verb and the noun
- LocalUser: accounts that live on this PC only

```
Get-LocalUser -Name Administrator
```
What it does: shows just the Administrator account.
- Get-LocalUser: lists the local accounts
- -Name: only the one with this name
- Administrator: the account to show. A star works as a wildcard, so `*min*` finds any name with min in it.

```
Get-LocalUser | Where-Object Enabled -eq $true
```
What it does: shows only the accounts that are switched on.
- Get-LocalUser: gets the local accounts
- `|`: the pipe, which passes the list to the next command
- Where-Object: keeps only the ones that match
- Enabled: the property to check
- -eq: equals
- `$true`: PowerShell's built-in value for True

```
Get-LocalUser | Select-Object Name,Enabled,LastLogon
```
What it does: lists every local account with only its name, whether it's enabled and its last sign-in.
- Get-LocalUser: gets the local accounts
- `|`: the pipe, which passes the list to the next command
- Select-Object: picks which columns to show
- Name,Enabled,LastLogon: the three columns, separated by commas

What to look for: LastLogon can be blank even for an account you use every day. Mine was, most likely because I sign in with a Microsoft account.


NET USER AND NET LOCALGROUP

These are older tools, but they work on any edition of Windows and they show details that Get-LocalUser leaves out. Looking is fine in a normal window. Making a change needs Administrator.

```
net user
```
What it does: lists every account on this PC. There is no star on the end.
- net: an older Windows tool for accounts and network settings
- user: the part that deals with user accounts

```
net user Administrator
```
What it does: shows the details of one account, such as when the password was last set, the logon hours and which workstations are allowed.
- net: an older Windows tool for accounts and network settings
- user: the part that deals with user accounts
- Administrator: the account to show

```
net user <name> *
```
What it does: lets you type a new password for the account. Needs Administrator.
- net: an older Windows tool for accounts and network settings
- user: the part that deals with user accounts
- `<name>`: the account to change
- `*`: ask me for the password. It stays hidden while you type.

The star means something different here. In a PowerShell command it means everything. After an account name in net user it means a new password.

```
net user <name> * /add
```
What it does: makes a new account and asks you for its password. Needs Administrator.
- net: an older Windows tool for accounts and network settings
- user: the part that deals with user accounts
- `<name>`: the name for the new account
- `*`: ask me for the password, so it isn't left on the screen
- /add: create it

```
net user <name> /logonpasswordchg:yes
```
What it does: makes the person choose their own password the next time they sign in. Needs Administrator.
- net: an older Windows tool for accounts and network settings
- user: the part that deals with user accounts
- `<name>`: the account to change
- /logonpasswordchg: change the password at next sign-in
- :yes: turn that on

```
net localgroup Administrators
```
What it does: lists everyone who is an administrator on this PC.
- net: an older Windows tool for accounts and network settings
- localgroup: the part that deals with groups on this PC
- Administrators: the group to show

What to look for: every name on this list should be there for a reason.

```
net localgroup Administrators <name> /add
```
What it does: makes an account an administrator on this PC. Needs Administrator.
- net: an older Windows tool for accounts and network settings
- localgroup: the part that deals with groups on this PC
- Administrators: the group to add them to
- `<name>`: the account to add
- /add: put them in the group. Use /delete to take them out again.


WHO AND WHERE AM I

I have a lot of machines and accounts in my lab, so I use these to check where I am before I change anything.

```
whoami
```
What it does: shows which account you're signed in as.
- whoami: who am I, written as one word

```
hostname
```
What it does: shows the name of the PC you're on.
- hostname: the name of this computer

```
dsregcmd /status
```
What it does: shows whether the PC is joined to Microsoft Entra ID or a domain.
- dsregcmd: the Windows device registration tool
- /status: show the current state and change nothing

What to look for: AzureAdJoined should say YES on a cloud managed PC. DomainJoined should say YES on a domain PC.


GROUP POLICY

```
gpupdate /force
```
What it does: applies Group Policy again now, without waiting.
- gpupdate: the Group Policy update tool
- /force: apply every setting again, even if it hasn't changed

```
gpresult /r
```
What it does: shows which Group Policies have been applied to you and the PC.
- gpresult: the Group Policy results tool
- /r: show a summary

In a normal window it only shows the user policies. Use an Administrator window to see the computer ones too.


FINDING A COMMAND WHEN I'VE FORGOTTEN IT

```
Get-Verb
```
What it does: lists the approved verbs that PowerShell commands start with.
- Get: show me
- `-`: joins the verb and the noun
- Verb: the first half of a command's name

```
Get-Command -Noun Service
```
What it does: lists every command that works with services.
- Get-Command: searches the installed commands
- -Noun: search by the second half of the name
- Service: the noun to look for

```
Get-Command *tpm*
```
What it does: finds every command with tpm anywhere in its name.
- Get-Command: searches the installed commands
- `*tpm*`: the stars mean anything before and anything after

```
Get-Command *LocalGroup*
```
What it does: finds every command that works with local groups. I use this when I know the topic but not the command.
- Get-Command: searches the installed commands
- `*LocalGroup*`: LocalGroup, with anything before it and anything after it

```
Get-Help Get-LocalUser
```
What it does: shows what a command does and how to type it.
- Get-Help: PowerShell's built-in manual
- Get-LocalUser: the command to look up

```
Get-Help Get-LocalUser -Online
```
What it does: opens Microsoft's web page for that command.
- Get-Help: PowerShell's built-in manual
- Get-LocalUser: the command to look up
- -Online: open the web version in the browser

I also press Ctrl + R and start typing. It searches the commands I have already run.


CHOOSING WHAT TO SHOW

These go after a pipe and work with most Get commands.

```
Get-LocalUser | Get-Member
```
What it does: shows every property you can filter on or show as a column.
- Get-LocalUser: gets the local accounts
- `|`: the pipe, which passes them to the next command
- Get-Member: lists what each item contains

```
Get-LocalUser -Name Administrator | Format-List *
```
What it does: shows every detail about one account, one per line.
- Get-LocalUser: gets the local accounts
- -Name: only the one with this name
- Administrator: the account to show
- `|`: the pipe, which passes it to the next command
- Format-List: shows it as a list
- `*`: every property, not just the usual few

```
Get-LocalUser | Export-Csv -Path users.csv -NoTypeInformation
```
What it does: saves the list to a file you can open as a spreadsheet.
- Get-LocalUser: gets the local accounts
- `|`: the pipe, which passes them to the next command
- Export-Csv: saves the results as a CSV file
- -Path: says the next word is the file to create
- users.csv: the file name. It saves in the folder you're in.
- -NoTypeInformation: leaves out an extra line that PowerShell 5.1 puts at the top


SECURITY CHECKS

```
Get-NetFirewallProfile -PolicyStore ActiveStore | Format-Table Name, Enabled, DefaultInboundAction
```
What it does: shows whether the firewall is really on for each network type, after all policies are applied.
- Get-NetFirewallProfile: reads the Domain, Private and Public firewall settings
- -PolicyStore: which set of settings to read
- ActiveStore: the settings in force right now
- `|`: the pipe, which passes the results to the next command
- Format-Table: shows them as a table
- Name, Enabled, DefaultInboundAction: the three columns, separated by commas

```
Get-Tpm
```
What it does: shows whether the PC has a TPM security chip and whether it's ready. Needs Administrator.
- Get: show me
- `-`: joins the verb and the noun
- Tpm: the Trusted Platform Module, which BitLocker uses

```
Confirm-SecureBootUEFI
```
What it does: checks whether Secure Boot is on. True means it is. Needs Administrator.
- Confirm: check it's true
- `-`: joins the verb and the noun
- SecureBootUEFI: the Secure Boot setting in the PC's firmware

```
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5
```
What it does: shows the five most recent successful sign-ins from the Security log. Needs Administrator.
- Get-WinEvent: reads Windows event logs
- -FilterHashtable: says a set of filters comes next
- `@{ }`: the brackets that hold the filters
- LogName='Security': only the Security log
- `;`: separates one filter from the next
- Id=4624: only event 4624, a successful sign-in
- -MaxEvents: the most results to show
- 5: stop after five


ACTIVE DIRECTORY (on the domain controller)

```
Get-ADComputer -Filter *
```
What it does: lists every computer in the domain.
- Get: show me
- `-`: joins the verb and the noun
- ADComputer: computer accounts in Active Directory
- -Filter: which ones to show
- `*`: all of them

```
Get-ADUser <username>
```
What it does: shows one domain user's account.
- Get: show me
- `-`: joins the verb and the noun
- ADUser: user accounts in Active Directory
- `<username>`: the person's sign-in name

```
Get-ADGroupMember -Identity "<group>"
```
What it does: lists who is in a group.
- Get: show me
- `-`: joins the verb and the noun
- ADGroupMember: the members of an Active Directory group
- -Identity: says the next part is the group to look at
- `"<group>"`: the group's name. The quotes are needed if it has a space.


COMMANDS I'M STILL LEARNING

I haven't used these enough to know them from memory. I have put them here so I can practise them and look them up. Anything that makes a change should be tried on a test PC first.


Test it first

```
Remove-Item Practice -Recurse -WhatIf
```
What it does: shows what would be deleted, without deleting anything.
- Remove-Item: deletes a file or folder
- Practice: the folder to delete
- -Recurse: include everything inside it
- -WhatIf: only tell me what would happen

You can put -WhatIf on the end of most PowerShell commands that change something. Take it off when you're happy with what it says.


Files

```
Get-Content notes.txt
```
What it does: shows what is written inside a file.
- Get: show me
- `-`: joins the verb and the noun
- Content: what's inside
- notes.txt: the file to read

This is handy for reading log files.

```
Copy-Item notes.txt -Destination C:\Backup
```
What it does: copies a file to another folder. The folder has to be there already.
- Copy: make a second one
- `-`: joins the verb and the noun
- Item: a file or a folder
- notes.txt: the file to copy
- -Destination: says the next part is where to put it
- C:\Backup: the folder it goes to

```
Move-Item notes.txt -Destination C:\Backup
```
What it does: moves a file to another folder.
- Move: take it from here and put it there
- `-`: joins the verb and the noun
- Item: a file or a folder
- notes.txt: the file to move
- -Destination: says the next part is where to put it
- C:\Backup: the folder it goes to


Making and managing local accounts

These do the same jobs as net user. The ones that change something need Administrator. The ones that only list groups and members work in a normal window.

```
New-LocalUser -Name <name>
```
What it does: makes a new account on this PC. It asks you to type a password.
- New: create
- `-`: joins the verb and the noun
- LocalUser: an account that lives on this PC only
- -Name: says the next part is the name
- `<name>`: the name for the account, up to 20 characters

If this fails with access denied, check the window. It has to be PowerShell opened as Administrator.

A new account made this way still needs to be put in a group, so I would run the next command straight after.

```
Add-LocalGroupMember -Group Users -Member <name>
```
What it does: puts the account in the Users group, so it's a standard user.
- Add: put it in
- `-`: joins the verb and the noun
- LocalGroupMember: someone in a group on this PC
- -Group: says the next word is the group
- Users: the group for standard users
- -Member: says the next part is who to add
- `<name>`: the account to add

```
Get-LocalGroup
```
What it does: lists every group on this PC.
- Get: show me
- `-`: joins the verb and the noun
- LocalGroup: the groups that live on this PC

```
Get-LocalGroupMember -Group Administrators
```
What it does: lists who is an administrator on this PC.
- Get: show me
- `-`: joins the verb and the noun
- LocalGroupMember: the people in a group on this PC
- -Group: says the next word is the group
- Administrators: the group to show

```
Disable-LocalUser -Name <name>
```
What it does: switches an account off so nobody can sign in with it. Nothing is deleted.
- Disable: switch it off
- `-`: joins the verb and the noun
- LocalUser: an account on this PC
- -Name: says the next part is the name
- `<name>`: the account to switch off

When someone leaves I would disable the account first and only delete it later. Deleting can't be undone.

```
Enable-LocalUser -Name <name>
```
What it does: switches the account back on.
- Enable: switch it on
- `-`: joins the verb and the noun
- LocalUser: an account on this PC
- -Name: says the next part is the name
- `<name>`: the account to switch on

```
Remove-LocalUser -Name <name> -WhatIf
```
What it does: shows which account would be deleted without deleting it. I run this first to make sure I have the right one.
- Remove: delete it
- `-`: joins the verb and the noun
- LocalUser: an account on this PC
- -Name: says the next part is the name
- `<name>`: the account to check
- -WhatIf: only tell me what would happen

```
Remove-LocalUser -Name <name>
```
What it does: deletes the account from this PC. Their folder in C:\Users stays behind.
- Remove: delete it
- `-`: joins the verb and the noun
- LocalUser: an account on this PC
- -Name: says the next part is the name
- `<name>`: the account to delete


Programs

```
Stop-Process -Name notepad
```
What it does: closes a program straight away, the same as End task in Task Manager. Anything not saved is lost.
- Stop: end it
- `-`: joins the verb and the noun
- Process: a running program
- -Name: says the next word is the program
- notepad: the program's name, without .exe on the end

```
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5
```
What it does: shows the five programs that have used the most processor time.
- Get-Process: gets every running program
- `|`: the pipe, which passes the results to the next command
- Sort-Object: puts the list in order
- CPU: the column to sort by
- -Descending: biggest first
- `|`: the pipe, which passes the results to the next command
- Select-Object: picks what to show
- -First: only from the top of the list
- 5: how many to show

To sort by memory instead, change CPU to WorkingSet.


Checking a PC's health

```
Get-Volume
```
What it does: shows each drive with its size and how much space is left.
- Get: show me
- `-`: joins the verb and the noun
- Volume: the drives

```
Get-HotFix
```
What it does: lists Windows updates that have been installed. It doesn't show every kind of update.
- Get: show me
- `-`: joins the verb and the noun
- HotFix: installed Windows updates

```
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, LastBootUpTime
```
What it does: shows which Windows the PC runs and when it last started.
- Get-CimInstance: reads detailed information about Windows
- Win32_OperatingSystem: the type of information to read, which is Windows itself
- `|`: the pipe, which passes the results to the next command
- Select-Object: picks which columns to show
- Caption, LastBootUpTime: the Windows name and the last start time, separated by a comma

This is useful when someone says they have already restarted.

```
Get-MpComputerStatus
```
What it does: shows whether Microsoft Defender is on and up to date.
- Get: show me
- `-`: joins the verb and the noun
- MpComputerStatus: Microsoft Defender's status on this PC

What to look for: RealTimeProtectionEnabled should say True.

```
Get-WinEvent -LogName System -MaxEvents 20
```
What it does: shows the 20 most recent events in the System log.
- Get-WinEvent: reads Windows event logs
- -LogName: says the next word is the log
- System: the log for Windows and driver events
- -MaxEvents: the most results to show
- 20: stop after twenty

```
sfc /scannow
```
What it does: checks the Windows system files and repairs damaged ones. Needs Administrator. It can take 15 minutes or more.
- sfc: System File Checker
- /scannow: scan and repair now

```
DISM /Online /Cleanup-Image /RestoreHealth
```
What it does: repairs the copy of Windows that sfc uses for its repairs. Needs Administrator. It can take a while.
- DISM: the Windows image repair tool
- /Online: work on the Windows that is running now. It doesn't mean the internet.
- /Cleanup-Image: do a repair job on the image
- /RestoreHealth: find the damage and fix it

If sfc says it couldn't fix something, run this and then run sfc again.


Working on another PC

The other PC has to allow PowerShell remoting, and you need admin rights on it.

```
Enter-PSSession -ComputerName <PC name>
```
What it does: connects you to another PC. After this, every command runs over there and not on your own PC.
- Enter: go in
- `-`: joins the verb and the noun
- PSSession: a PowerShell connection to another PC
- -ComputerName: says the next part is the PC
- `<PC name>`: the PC to connect to

What to look for: the other PC's name shows in square brackets at the start of the line.

```
Exit-PSSession
```
What it does: brings you back to your own PC.
- Exit: leave
- `-`: joins the verb and the noun
- PSSession: the PowerShell connection

```
Invoke-Command -ComputerName <PC name> -ScriptBlock { Get-Service -Name Spooler }
```
What it does: runs one command on another PC and shows you the answer.
- Invoke: run it
- `-`: joins the verb and the noun
- Command: a command
- -ComputerName: says the next part is the PC
- `<PC name>`: the PC to run it on
- -ScriptBlock: says the command to run comes next
- `{ }`: curly brackets around that command
- Get-Service: reads Windows services
- -Name: only the one with this name
- Spooler: the print spooler


Active Directory accounts (on the domain controller)

```
New-ADUser -Name "Sandy User" -SamAccountName sandy
```
What it does: makes a new domain account. It has no password yet, so it starts switched off.
- New: create
- `-`: joins the verb and the noun
- ADUser: a user account in Active Directory
- -Name: says the next part is the full name
- `"Sandy User"`: the full name, in quotes because of the space
- -SamAccountName: says the next word is the sign-in name
- sandy: what the person types to sign in

```
Set-ADAccountPassword -Identity sandy -Reset -NewPassword (Read-Host -AsSecureString)
```
What it does: sets a new password for a domain account. It waits for you to type one.
- Set: change it
- `-`: joins the verb and the noun
- ADAccountPassword: the password on a domain account
- -Identity: says the next part is the account
- sandy: the account to change
- -Reset: set a new one without knowing the old one
- -NewPassword: says the new password comes next
- `( )`: do the part inside the brackets first
- Read-Host: wait for me to type something
- -AsSecureString: hide what I type

```
Enable-ADAccount -Identity sandy
```
What it does: switches the domain account on. Do this after the password is set.
- Enable: switch it on
- `-`: joins the verb and the noun
- ADAccount: an account in Active Directory
- -Identity: says the next part is the account
- sandy: the account to switch on

```
Disable-ADAccount -Identity sandy
```
What it does: switches the domain account off, for example when someone leaves.
- Disable: switch it off
- `-`: joins the verb and the noun
- ADAccount: an account in Active Directory
- -Identity: says the next part is the account
- sandy: the account to switch off

```
Add-ADGroupMember -Identity <group> -Members sandy
```
What it does: puts a person in a domain group.
- Add: put them in
- `-`: joins the verb and the noun
- ADGroupMember: the people in an Active Directory group
- -Identity: says the next part is the group
- `<group>`: the group's name
- -Members: says who to add
- sandy: the account to add

```
Get-ADUser sandy -Properties *
```
What it does: shows everything about one domain account.
- Get: show me
- `-`: joins the verb and the noun
- ADUser: user accounts in Active Directory
- sandy: the person's sign-in name
- -Properties: which extra details to include
- `*`: all of them

```
Search-ADAccount -LockedOut
```
What it does: lists every account that is locked right now.
- Search: go and find
- `-`: joins the verb and the noun
- ADAccount: accounts in Active Directory
- -LockedOut: only the locked ones

```
Unlock-ADAccount -Identity sandy
```
What it does: unlocks a locked domain account.
- Unlock: take the lock off
- `-`: joins the verb and the noun
- ADAccount: an account in Active Directory
- -Identity: says the next part is the account
- sandy: the account to unlock
