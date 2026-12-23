---
title: "PowerShell Commands: Full List"
date: 2026-12-24 00:00:00 +1100
---

PowerShell Commands: Full List

These are the PowerShell commands I use the most in my home lab. I find the long ones hard to remember, so I keep them here where I can look them up.

Every entry starts with what the whole command does, then explains every part in order. Most of these only show information and don't change anything. Where a command needs an Administrator window, I have said so.

Text in angle brackets, like `<name>`, is a placeholder. Swap in your own value and leave out the brackets.

The older Command Prompt tools such as ping and ipconfig also work in PowerShell, so I have included the ones I still use.


QUICK LOOKUP

| I want to | Command |
|---|---|
| See which folder I'm in | `Get-Location` |
| See what's in the folder | `Get-ChildItem` |
| Move to another folder | `Set-Location <folder>` |
| Go up one folder | `Set-Location ..` |
| Make a folder | `New-Item -ItemType Directory -Name <name>` |
| Check I can reach a site | `Test-Connection google.com` |
| Check a port is open | `Test-NetConnection <address> -Port 443` |
| See my IP and DNS server | `Get-NetIPConfiguration` |
| See my network adapters | `Get-NetAdapter` |
| Look up a name in DNS | `Resolve-DnsName google.com` |
| See running programs | `Get-Process` |
| Check one service | `Get-Service -Name Spooler` |
| Restart a service (Admin) | `Restart-Service -Name Spooler` |
| Check the Windows Time service | `Get-Service -Name W32Time` |
| Check the clock is syncing (Admin) | `w32tm /query /status` |
| Sync the clock now (Admin) | `w32tm /resync` |
| List local accounts | `Get-LocalUser` |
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
