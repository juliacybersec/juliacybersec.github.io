Commands Explained: Lab 19 Hardened Linux Server and Splunk SIEM

These are the commands from Lab 19. Linux commands run on Ubuntu Server over SSH. Windows commands run in Terminal on my laptop (the VirtualBox host), except Test-NetConnection, which runs on DC01. Text in angle brackets, like `<username>`, is a placeholder. Swap in your own value and leave out the brackets.

Every entry starts with what the whole command does, then explains every part in order.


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
