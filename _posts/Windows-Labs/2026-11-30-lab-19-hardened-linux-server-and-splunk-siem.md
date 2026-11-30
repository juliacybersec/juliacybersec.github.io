---
title: "Lab 19: Hardened Linux Server and Splunk SIEM"
date: 2026-11-30
---

Lab 19: Hardened Linux Server and Splunk SIEM

Lab dates: 25 to 29 November 2026
Environment: an old laptop running Ubuntu Server 24.04 on my home network, plus a new Ubuntu Server VM (Splunk01) in VirtualBox on my main Windows 11 laptop. Splunk01 sits on my isolated LabNet NAT network next to my domain controller (DC01) from Lab 16.


What I Built

I built a small, hardened Linux log server and a working Splunk Enterprise SIEM, then fed it real security events and investigated them.

- Brought an old headless laptop back to life as an Ubuntu server and managed it over SSH
- Hardened SSH with ed25519 key login, password and root login turned off, and the settings kept in their own drop-in config file
- Put a default-deny ufw firewall on the server that only allows SSH from my home network
- Segmented my home Wi-Fi with an isolated guest network, and tested the isolation from the guest side
- Found that the old laptop's CPU has no AVX, so current Splunk can't run on it, and re-planned before installing anything
- Built a Splunk01 VM, diagnosed why it couldn't see AVX either (the Windows hypervisor), and fixed it as a documented security trade-off
- Opened SSH and the Splunk web page from my laptop into the lab with VirtualBox port forwarding, and hardened Splunk01 the same way as the first server
- Installed Splunk Enterprise running as its own low-privilege service account, and fed it the Linux login log and the firewall log
- Found and fixed a missing log source, then used SPL searches to investigate blocked connections from DC01, a sudo failure and log source health

![Splunk stats table of blocked connections by source and port](/assets/images/windows-labs/lab19/Lab19-C13-ufw-block-stats.png)


Why It Matters

Every SOC analyst job I have looked at asks for Splunk by name. I wanted to understand it from the ground up, so I built the server myself instead of only using someone else's.

A SIEM is only as good as the logs going into it and the server it runs on. This lab covers the whole chain: a hardened host, a service running with least privilege, log sources that are actually being collected, and searches that turn raw log lines into answers. Drawing on my earlier server support work, I know how often the boring parts (patching, access, logging) are where things go wrong.

It also gave me real GRC decisions to make and document. Turning off a Windows security feature to make the lab work is the kind of risk exception I would expect to write up for a client, with the reason, the risk and the compensating controls.


Lab Setup

- Ubuntu server laptop: Ubuntu Server 24.04 LTS, no desktop, plugged in next to my router. About 3.7 GB RAM and a 98 GB disk.
- My laptop (host): Windows 11, 16 GB RAM, running VirtualBox. Its drive is BitLocker encrypted and I have the recovery key saved offline.
- Splunk01: new Ubuntu Server 24.04 VM, 4 GB RAM, 2 CPUs, 40 GB disk, on the LabNet NAT network
- DC01: my Windows Server 2025 domain controller from Lab 16, also on LabNet. I used it to create test traffic.
- Router: my ISP's Huawei modem, swapped in during this lab, with an isolated guest Wi-Fi

Note: I've left out IP addresses, usernames, passwords, keys and my home network details on purpose. In the commands, text in angle brackets like `<username>` is a placeholder.


Steps (summary)

Every command is also on my Command Cheat Sheet and Commands Explained pages.


Part A: Getting the old Ubuntu server online

The old laptop had a fresh Ubuntu Server install that I had never logged into. I got back in through GRUB recovery mode, connected it to the network with a cable next to the router, and connected to it over SSH from my study.

The first time you SSH to a server it shows the server's host key fingerprint and asks if you trust it. The right move is to compare it with the fingerprint shown on the server's own console before saying yes. That check is what stops someone in the middle pretending to be your server.

![First SSH session to the Ubuntu server](/assets/images/windows-labs/lab19/Lab19-01-ssh-connected.png)


Part B: Hardening the Ubuntu server

Key login

1. [My laptop – Windows Terminal] Made a key pair:

```
ssh-keygen -t ed25519 -C "omen-lab"
```

   What it does: creates a new SSH key pair (a private key that stays on my laptop and a public key for the server).
   - ssh-keygen: the key-making tool built into Windows 11
   - -t: the type of key
   - ed25519: a modern, fast and strong key type, current best practice over older RSA keys
   - -C: adds a comment (a label) inside the key
   - "omen-lab": the label, so I can tell later which machine the key belongs to. The quotes keep it as one piece of text.

   I gave it a passphrase, so a stolen key file is useless on its own.

2. [My laptop – Windows Terminal] Moved into the folder where the keys live:

```
cd $env:USERPROFILE\.ssh
```

   What it does: moves into my hidden .ssh folder.
   - cd: change directory
   - `$env:`: tells PowerShell to read an environment variable
   - USERPROFILE: the variable that holds my user folder
   - \.ssh: the hidden SSH folder inside it

3. [My laptop – Windows Terminal] Copied the public key to the server:

```
scp id_ed25519.pub <username>@<server-ip>:omen.pub
```

   What it does: securely copies the public key (never the private one) to the server.
   - scp: secure copy, which sends files over SSH
   - id_ed25519.pub: the public key file. Only the .pub file ever leaves my laptop.
   - `<username>`: my account on the server
   - `@`: "at this machine"
   - `<server-ip>`: the server's address
   - `:`: separates the machine from where the file goes
   - omen.pub: the name the file gets in my home folder on the server

4. [Ubuntu server – SSH – my user] Added the key to the allowed list:

```
mkdir -p ~/.ssh
```

   What it does: makes sure my SSH folder exists.
   - mkdir: make directory
   - -p: don't complain if it already exists
   - `~`: my home folder
   - /.ssh: the hidden SSH folder inside it

```
cat omen.pub >> ~/.ssh/authorized_keys
```

   What it does: adds my public key to the list of keys allowed to log in.
   - cat: prints the contents of a file
   - omen.pub: the public key I copied across
   - `>>`: adds the output to the end of a file without wiping what's already there (a single `>` would overwrite it)
   - ~/.ssh/authorized_keys: the file sshd checks for allowed keys

```
chmod 600 ~/.ssh/authorized_keys
```

   What it does: makes the key list readable and writable by me only. sshd refuses keys in a file other people can change.
   - chmod: change file permissions
   - 600: owner can read and write, nobody else can do anything
   - ~/.ssh/authorized_keys: the file to change

5. [My laptop – Windows Terminal] Logged in with the key:

```
ssh <username>@<server-ip>
```

   What it does: opens an SSH session to the server.
   - ssh: the Secure Shell program
   - `<username>@<server-ip>`: which account, on which machine

   It asked for my key passphrase instead of my server password, which proved the key was being used.

![SSH login using the key passphrase](/assets/images/windows-labs/lab19/Lab19-02-ssh-key-login.png)

Turning off password and root login

6. [Ubuntu server – SSH – my user] Created a drop-in config file:

```
sudo nano /etc/ssh/sshd_config.d/10-hardening.conf
```

   What it does: creates and opens my own SSH settings file in the nano text editor.
   - sudo: run as root, because SSH settings belong to the system
   - nano: a simple text editor that runs in the terminal
   - /etc/ssh/sshd_config.d/: the folder for extra SSH server settings
   - 10-hardening.conf: my file. The 10- makes it load before Ubuntu's own 50-cloud-init.conf, and for each setting sshd keeps the first value it reads.

   I put these three lines in it:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

   - PasswordAuthentication no: no logging in with a password
   - KbdInteractiveAuthentication no: closes the other "type a password" route
   - PermitRootLogin no: nobody can log in directly as root

   I used a separate file instead of editing the main sshd_config. Package updates can replace the main file, and anyone auditing the server can see all my changes in one small file.

7. [Ubuntu server – SSH – my user] Tested the config, then restarted SSH:

```
sudo sshd -t
```

   What it does: checks the SSH config for mistakes without changing anything. No output means no errors.
   - sudo: run as root
   - sshd: the SSH server program
   - -t: test mode

```
sudo systemctl restart ssh
```

   What it does: restarts the SSH service so it reads the new settings.
   - sudo: run as root
   - systemctl: the tool that controls Linux services
   - restart: stop and start again
   - ssh: the SSH service's name on Ubuntu

8. [Ubuntu server – SSH – my user] Checked the setting sshd is actually using:

```
sudo sshd -T | grep -i passwordauth
```

   What it does: prints every setting sshd is really using, then shows only the password one.
   - sudo: run as root
   - sshd: the SSH server program
   - -T: print the effective settings after reading every config file
   - `|`: the pipe, which sends the output into the next command
   - grep: shows only lines that match
   - -i: ignore upper and lower case
   - passwordauth: the text to look for

   Result: passwordauthentication no.

![sshd effective config showing password authentication is off](/assets/images/windows-labs/lab19/Lab19-03-sshd-effective-config.png)

Firewall

9. [Ubuntu server – SSH – my user] Set up ufw with default deny:

```
sudo ufw default deny incoming
```

   What it does: blocks every incoming connection unless a rule allows it.
   - sudo: run as root
   - ufw: Uncomplicated Firewall, Ubuntu's firewall tool
   - default: change the default policy
   - deny: block
   - incoming: traffic coming in to the server

```
sudo ufw default allow outgoing
```

   What it does: lets the server start its own connections out, for updates.
   - default allow: allow by default
   - outgoing: traffic leaving the server

```
sudo ufw allow from <home-subnet>/24 to any port 22 proto tcp
```

   What it does: allows SSH, but only from devices on my home network.
   - allow: add an allow rule
   - from `<home-subnet>/24`: only from addresses on my home network. /24 means the first three numbers of the address must match.
   - to any: to any address on this server
   - port 22: the SSH port
   - proto tcp: TCP only (SSH uses TCP)

```
sudo ufw enable
```

   What it does: turns the firewall on now and at every boot. It warns that SSH might drop, which it won't because of the rule above.

```
sudo ufw status verbose
```

   What it does: shows whether ufw is on, the default policies, logging and every rule.
   - status: show the current state
   - verbose: include the defaults and logging level

![ufw default deny with SSH allowed from the home network only](/assets/images/windows-labs/lab19/Lab19-04-ufw-status.png)

Segmenting my home Wi-Fi

While I was setting up the router I turned on its guest Wi-Fi. Guests and less trusted devices now use it, so they get internet but can't reach my lab or my own devices. The router had no "isolation" tick box, so I didn't assume. I joined the guest Wi-Fi and tried to reach the Ubuntu server from it, and every ping timed out. The guest network has its own address range and can't see the main one.

![Ping from the guest Wi-Fi to the server timing out](/assets/images/windows-labs/lab19/Lab19-B06-guest-isolation-test.png)


Part C: Splunk Enterprise on a new VM

C1. Checking the hardware before installing

Current Splunk needs a CPU with AVX instructions for its KV store. I checked the old server first:

```
grep -c avx /proc/cpuinfo
```

   What it does: counts how many lines of the CPU information mention AVX.
   - grep: searches for text
   - -c: count matching lines instead of printing them
   - avx: the CPU feature to look for
   - /proc/cpuinfo: a special file where Linux lists the CPU's details and features

It came back 0. The old laptop's CPU has no AVX, so Splunk can't run properly on it. I found that before installing anything and changed the plan. The old server will become a log source with a forwarder later, which doesn't need AVX.

C2. Building Splunk01

I built a new Ubuntu Server VM on my main laptop: 4 GB RAM, 2 CPUs, a 40 GB disk, audio off, and Adapter 1 on the LabNet NAT network so it can talk to DC01.

![Splunk01 VM settings on the LabNet NAT network](/assets/images/windows-labs/lab19/Lab19-C01-splunk01-vm-settings.png)

C3. The missing AVX

After installing Ubuntu I ran the same AVX check inside Splunk01 and it also came back 0. My laptop's CPU definitely has AVX, so something was hiding it from the VM. VirtualBox showed a green turtle icon, which means it was running on top of Windows' own hypervisor in "native API" mode. Memory Integrity (part of Virtualization-Based Security) starts the Windows hypervisor at boot, and in that mode VirtualBox doesn't pass AVX through.

Before changing anything I made sure I had the BitLocker recovery key, because boot changes can trigger a recovery prompt:

```
manage-bde -protectors -get C:
```

   What it does: lists the BitLocker protectors on the C: drive, including the recovery key, so it can be saved before boot changes.
   - manage-bde: Windows' BitLocker command-line tool
   - -protectors: work with the drive's key protectors
   - -get: show them
   - C:: the drive to check

   I saved the key offline. It never goes in a screenshot.

Then I turned off Memory Integrity (Windows Security, Device security, Core isolation), turned off the Windows hypervisor features in Windows Features, and ran:

```
bcdedit /set hypervisorlaunchtype off
```

   What it does: stops the Windows hypervisor from starting at boot.
   - bcdedit: edits the Windows boot configuration
   - /set: change a setting
   - hypervisorlaunchtype: the setting that decides whether the hypervisor starts
   - off: don't start it

After a restart VirtualBox showed the V chip icon instead of the turtle, meaning it had the CPU's virtualisation hardware to itself, and the AVX check in Splunk01 came back above 0.

![AVX check run in the Splunk01 console after the fix](/assets/images/windows-labs/lab19/Lab19-C02-avx-check-pass.png)

This was a trade-off, and I treated it as one. Memory Integrity checks every kernel driver before it loads, which blocks rootkits and "bring your own vulnerable driver" attacks. It also supports Credential Guard. On a work laptop I wouldn't do this. I'd say no, raise it, and ask for a dedicated, isolated lab machine. On my own lab laptop I accepted the risk knowingly, with BitLocker on and the recovery key saved. A Windows update could also turn Memory Integrity back on, so the turtle and the missing AVX could come back.

C4. Reaching Splunk01 and hardening it

My laptop can't reach a VM on a NAT Network directly, so I added port forwarding rules on LabNet. The VirtualBox Network Manager screen wasn't available in my version, so I used the command line.

```
cd "C:\Program Files\Oracle\VirtualBox"
```

   What it does: moves into the VirtualBox install folder, where VBoxManage lives.
   - cd: change directory
   - "C:\Program Files\Oracle\VirtualBox": the folder. The quotes are needed because the path has a space in it.

```
.\VBoxManage natnetwork modify --netname LabNet --port-forward-4 "splunk01-ssh:tcp:[127.0.0.1]:2222:[<splunk01-ip>]:22"
```

   What it does: adds a rule so connections to port 2222 on my laptop go through to SSH on Splunk01.
   - `.\`: run the program from this folder
   - VBoxManage: VirtualBox's command-line tool
   - natnetwork modify: change an existing NAT Network
   - --netname LabNet: which network to change
   - --port-forward-4: add an IPv4 port forwarding rule
   - "splunk01-ssh:tcp:[127.0.0.1]:2222:[`<splunk01-ip>`]:22": the rule, in parts separated by colons
   - splunk01-ssh: the rule's name
   - tcp: the protocol
   - [127.0.0.1]: only listen on my laptop itself, so nothing else on my home network can use the door
   - 2222: the port on my laptop
   - [`<splunk01-ip>`]: Splunk01's address on LabNet
   - 22: the SSH port on Splunk01

   I added a second rule the same way for the Splunk web page, with port 8000 on both sides.

```
.\VBoxManage natnetwork list
```

   What it does: lists the NAT Networks and their settings, to check the rules are there.

![LabNet port forwarding rule for SSH](/assets/images/windows-labs/lab19/Lab19-C03-labnet-port-forwarding.png)

I then copied my public key across and logged in through the forward:

```
ssh -p 2222 <username>@127.0.0.1
```

   What it does: SSHes to my own laptop on port 2222, which VirtualBox passes through to Splunk01.
   - ssh: the Secure Shell program
   - -p 2222: use port 2222 instead of the default 22
   - `<username>@127.0.0.1`: my Splunk01 account, at my own laptop (127.0.0.1 always means "this machine")

I hardened Splunk01 the same way as Part B: the same 10-hardening.conf drop-in, checked with sshd -T, and ufw with default deny.

```
sudo sshd -T | grep -Ei "passwordauth|permitroot|kbdinter"
```

   What it does: shows the three hardening settings sshd is actually using, in one go.
   - sudo sshd -T: print the effective SSH settings, as root
   - `|`: send them into grep
   - grep: show only matching lines
   - -E: extended patterns, which lets `|` inside the quotes mean "or"
   - -i: ignore case
   - "passwordauth|permitroot|kbdinter": match any of the three settings

   Result: permitrootlogin no, passwordauthentication no, kbdinteractiveauthentication no.

![Splunk01 SSH hardening verified](/assets/images/windows-labs/lab19/Lab19-C04-sshd-hardening-verified.png)

On Splunk01 the ufw rules allow SSH (22) and the Splunk web page (8000) from the LabNet range only, and everything else is denied.

![ufw on Splunk01 with default deny](/assets/images/windows-labs/lab19/Lab19-C05-ufw-status.png)

C5. Installing Splunk

I downloaded the Splunk Enterprise .deb package (version 10.6.1) with my Splunk account and installed it on Splunk01:

```
sudo dpkg -i <splunk-package>.deb
```

   What it does: installs the Splunk package. It also creates the splunk user that Splunk runs as.
   - sudo: run as root
   - dpkg: Ubuntu's package installer
   - -i: install
   - `<splunk-package>`.deb: the downloaded installer file

```
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

   What it does: starts Splunk for the first time as the splunk user, accepts the licence, and asks me to create the Splunk web admin account.
   - sudo -u splunk: run as the splunk user instead of root
   - /opt/splunk/bin/splunk: Splunk's own control program
   - start: start Splunk
   - --accept-license: accept the licence agreement

```
sudo -u splunk /opt/splunk/bin/splunk stop
```

   What it does: stops Splunk, so it can be handed over to systemd in the next step.

```
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk -group splunk
```

   What it does: makes Splunk a proper Linux service that starts at every boot.
   - sudo: run as root, which is needed to create a service
   - enable boot-start: start Splunk at boot
   - -systemd-managed 1: use systemd, Linux's service manager (1 means yes)
   - -user splunk: the service runs as the splunk user
   - -group splunk: in the splunk group

```
sudo systemctl start Splunkd
```

   What it does: starts Splunk as a service. The service name has a capital S.

```
sudo systemctl status Splunkd --no-pager
```

   What it does: shows whether the Splunk service is running.
   - status: show the service's state and recent log lines
   - Splunkd: Splunk's service
   - --no-pager: print it all at once instead of in a scrolling viewer

![Splunkd service running](/assets/images/windows-labs/lab19/Lab19-C06-splunkd-active.png)

I opened the web page from my laptop through the port 8000 forward, at http://127.0.0.1:8000, and logged in with the Splunk admin account.

![Splunk Enterprise home page](/assets/images/windows-labs/lab19/Lab19-C07-splunk-web-login.png)

C5d. Giving Splunk real data

Splunk only held its own internal logs at this point. I gave it Splunk01's login log and firewall log, then made some real blocked traffic.

```
sudo usermod -aG adm splunk
```

   What it does: lets the splunk user read system logs. On Ubuntu, files like auth.log are readable by the adm group.
   - sudo: run as root
   - usermod: change a user account
   - -a: append, which adds a group without removing the user's other groups
   - -G adm: the group to add
   - splunk: the user to change

```
sudo systemctl restart Splunkd
```

   What it does: restarts Splunk so it picks up its new group.

```
sudo -u splunk /opt/splunk/bin/splunk add monitor /var/log/auth.log -sourcetype linux_secure
```

   What it does: tells Splunk to watch the login log and keep reading new lines as they're written.
   - sudo -u splunk: run as the splunk user
   - /opt/splunk/bin/splunk: Splunk's control program
   - add monitor: start watching a file
   - /var/log/auth.log: Ubuntu's authentication log (SSH logins and sudo use)
   - -sourcetype linux_secure: label it as Linux security logs so Splunk knows how to read them

```
sudo -u splunk /opt/splunk/bin/splunk add monitor /var/log/ufw.log -sourcetype syslog
```

   What it does: tells Splunk to watch the firewall log.
   - /var/log/ufw.log: where ufw writes its allow and block entries
   - -sourcetype syslog: label it as standard Linux system log format

Then, from DC01, I deliberately tried a port that Splunk01 doesn't allow:

[DC01 – SILKYLAB\Administrator]

```
Test-NetConnection <splunk01-ip> -Port 3389
```

   What it does: tries to connect to Splunk01 on the Remote Desktop port, so ufw blocks it and logs it.
   - Test-NetConnection: a PowerShell cmdlet that tests a connection to an address and port
   - `<splunk01-ip>`: Splunk01's address
   - -Port 3389: Remote Desktop, a favourite target for attackers

   Result: TcpTestSucceeded False. The block was in the log on Splunk01:

```
sudo tail -n 5 /var/log/ufw.log
```

   What it does: shows the last five lines of the firewall log.
   - tail: shows the end of a file
   - -n 5: the last five lines
   - /var/log/ufw.log: the firewall log

![UFW BLOCK entries for port 3389 in ufw.log](/assets/images/windows-labs/lab19/Lab19-C09-ufw-log-tail.png)

Troubleshooting a missing log source

The block was in ufw.log, but Splunk showed no firewall events at all. I checked what Splunk was actually watching:

```
sudo -u splunk /opt/splunk/bin/splunk list monitor
```

   What it does: lists every file and folder Splunk is monitoring.
   - list monitor: show the monitored inputs

auth.log was there but ufw.log wasn't, so that monitor had never been added. I added it again and the firewall events came in. My first empty searches were also partly my own time range. The time picker was on "Last 60 minutes" and the events were older, so I switched it to All time.

![Splunk list monitor output](/assets/images/windows-labs/lab19/Lab19-C10-list-monitor.png)

C5e. Searching with SPL

Every search follows the same pattern: where to look, then a pipe, then what to do with it.

```
index=main source="/var/log/ufw.log" "UFW BLOCK" SRC="<dc01-ip>"
```

   What it does: finds every connection the firewall blocked from DC01.
   - index=main: search the main index, where my logs go
   - source="/var/log/ufw.log": only events from the firewall log
   - "UFW BLOCK": only lines with this exact phrase
   - SRC="`<dc01-ip>`": only where the source address is DC01. Splunk pulls SRC out automatically because ufw writes fields as NAME=value.

![Splunk events for UFW BLOCK from DC01](/assets/images/windows-labs/lab19/Lab19-C11-splunk-ufw-block-events.png)

```
index=main source="/var/log/ufw.log" "UFW BLOCK" | stats count by SRC, DPT
```

   What it does: turns the blocked entries into a table of who knocked, which port they tried, and how many times.
   - index=main source="/var/log/ufw.log" "UFW BLOCK": the same blocked events
   - `|`: sends the results into the next command
   - stats count: count the events
   - by SRC, DPT: one row per source address and destination port
   - `,`: separates the two field names

   Result: one row, DC01, port 3389, 15 attempts.

```
index=main sourcetype=linux_secure "incorrect password"
```

   What it does: finds failed sudo password attempts in the login log.
   - sourcetype=linux_secure: only the login log
   - "incorrect password": the phrase sudo writes when a password is wrong

   It found three incorrect sudo password attempts. That was me, mistyping my password while installing the Splunk package. The log line even recorded the command I was trying to run (dpkg installing the Splunk .deb), which is exactly what I'd want to see as an analyst.

![Splunk search showing incorrect sudo password attempts](/assets/images/windows-labs/lab19/Lab19-C12-sudo-auth.png)

```
| tstats latest(_time) as last_seen where index=main by source | convert ctime(last_seen)
```

   What it does: shows the last time each log file sent anything to Splunk, so a source that has gone quiet stands out.
   - `|` at the start: tstats builds its own results, so the search starts with a pipe
   - tstats: a fast stats command that reads Splunk's index summaries instead of every raw event
   - latest(_time): the newest event's timestamp
   - as last_seen: name that column last_seen
   - where index=main: only the main index
   - by source: one row per log file
   - `|`: send the results on
   - convert ctime(last_seen): turn Splunk's raw number timestamp into a readable date and time

![Log source health search with last seen times](/assets/images/windows-labs/lab19/Lab19-C14-log-source-health.png)


Key Learnings

Check the requirements before you install
The AVX check took ten seconds and saved me from building Splunk on hardware that couldn't run it. Then it caught the same problem a second time, for a completely different reason.

Security features can conflict with each other
Memory Integrity and VirtualBox both want the CPU's virtualisation hardware. Fixing the lab meant giving up kernel protection on my laptop. I made that call on purpose, wrote down the reason and the risk, and know an update could undo it. In a workplace the right answer is to say no and ask for a dedicated lab machine.

Least privilege for services
Splunk runs as its own splunk user, not root. If Splunk is ever compromised, the attacker gets that user's rights, not the whole server. The adm group gives it read-only access to logs, so it can read them but can't change or delete them. That protects log integrity, which matters because attackers love to wipe their tracks.

Default deny
DC01 is inside the allowed network, but port 3389 isn't on Splunk01's allow list, so ufw blocked it. A rule only matches when the source and the port both match. Default deny blocks everything not explicitly allowed, including things nobody has thought of yet.

A missing log source is a false negative
Splunk showing "no firewall blocks" didn't mean nobody was trying. It meant Splunk couldn't see. Silence can mean nothing happened or it can mean you're blind, and an analyst has to know which. The fix in a real SOC is log source health monitoring: a list of expected sources, a normal daily volume for each, and an alert when one goes quiet. Firing harmless test events on purpose (detection validation) proves the alerts still work.

NAT hides the real source
Connections from my laptop through the port forward reached Splunk01 from LabNet's gateway address, not my laptop's real address. VM-to-VM traffic kept its real address. In a real network, proxies, load balancers and NAT do the same thing. To work out who really did something, an analyst lines up the NAT or proxy logs with the server logs using timestamps and port numbers.

Investigating a sudo failure
A failed sudo is different from a failed login, because the person is already logged in and is trying to get root. So I'd check what command they tried, how their session started (key or password, and from where), whether sudo worked after the failures, and what they did next. Many failures fast, a new source, sudo on something sensitive like the sudoers file, or log clearing afterwards would all make me escalate.

SPL is a pipeline
I won't remember long searches, and I don't need to. Every search is where to look, then `|`, then what to do with it. A handful of commands (stats, table, sort, timechart, where) cover most of the basic work.


Skills Demonstrated

- Ubuntu Server administration over SSH, including recovering access to an unused install
- SSH hardening with ed25519 key authentication, password and root login disabled, using a drop-in config file and checking the effective settings with sshd -T
- Host firewalling with ufw default deny and source-restricted rules
- Home network segmentation with an isolated guest Wi-Fi, tested rather than assumed
- Checking vendor hardware requirements before deployment and re-planning when they weren't met
- Diagnosing a hypervisor conflict (Windows hypervisor and Memory Integrity vs VirtualBox) and documenting the security trade-off
- VirtualBox NAT Network port forwarding with VBoxManage
- Installing Splunk Enterprise as a systemd service under a dedicated low-privilege account
- Configuring Splunk file monitoring for Linux authentication and firewall logs
- Troubleshooting a missing log source with splunk list monitor
- Writing SPL searches with stats and tstats to investigate blocked traffic, failed sudo attempts and log source health
- Explaining NAT attribution problems, false negatives and least privilege in SOC and GRC terms
