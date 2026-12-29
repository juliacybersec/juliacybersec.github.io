---
title: "Linux Commands: Full List"
date: 2026-12-29 12:00:00 +1100
---

Linux Commands: Full List

This is my list of Linux commands, kept in one place so that I can look them up. It goes from moving around the folders through to logs, services, networking, SSH, the firewall and simple Bash scripts. I use Ubuntu Server, so a few of these, such as apt, adduser and ufw, are for Ubuntu and Debian.

Every entry starts with what the whole command does, then explains every part in order.

Text in angle brackets, like `<name>`, is a placeholder. Swap in your own value and leave out the brackets.

Anything starting with sudo runs as admin. It asks for your own password and nothing shows on the screen while you type it.


QUICK LOOKUP

| I want to | Command |
|---|---|
| See which folder I'm in | `pwd` |
| List everything, with details | `ls -la` |
| Move to a folder | `cd /var/log` |
| Go up one folder | `cd ..` |
| Go back to my home folder | `cd ~` |
| Make a file | `touch <name>` |
| Make a folder | `mkdir <name>` |
| Copy a file | `cp <file> <copy>` |
| Move or rename a file | `mv <old> <new>` |
| Delete a file, asking first | `rm -i <file>` |
| Edit a file | `nano <file>` |
| Read a short file | `cat <file>` |
| Read a long file | `less <file>` |
| See the end of a file | `tail <file>` |
| Watch a log live | `sudo tail -f /var/log/auth.log` |
| Search inside a file | `grep "<text>" <file>` |
| See the last 10 matches in the login log | `sudo grep "<text>" /var/log/auth.log`, then a pipe, then `tail -n 10` |
| Find a file by name | `sudo find /etc -type f -name <name>` |
| See who I'm logged in as | `whoami` |
| See who has logged in | `last` |
| Change permissions | `chmod 640 <file>` |
| Change the owner | `sudo chown <name>:<group> <file>` |
| See what's running | `ps aux` |
| Check a service | `systemctl status ssh` |
| Restart a service | `sudo systemctl restart ssh` |
| Read a service's log | `sudo journalctl -u ssh` |
| See my IP address | `ip -br a` |
| See my default gateway | `ip route` |
| See my DNS servers | `resolvectl status` |
| See which ports are open | `sudo ss -tulpn` |
| Look up a name in DNS | `dig +short google.com` |
| Log in to another machine | `ssh <name>@<address>` |
| Check the firewall | `sudo ufw status verbose` |
| Install updates | `sudo apt update` then `sudo apt upgrade` |
| Check disk space | `df -h` |
| Check memory | `free -h` |
| Get help | `man <command>` |


WHERE THINGS LIVE

Linux has no C: drive. Everything starts from one place at the top, which is written as a single slash.

| Folder | What's in it |
|---|---|
| `/` | The top of everything |
| `/home` | Each user's own folder |
| `/root` | The admin account's own folder. This is not the same as `/`. |
| `/etc` | Settings files |
| `/var/log` | Logs |
| `/tmp` | Temporary files, usually cleared at restart |
| `/usr/bin` | Programs everyone can run |
| `/usr/sbin` | Programs mostly for admins |
| `/opt` | Extra software you add yourself |
| `/dev` | Hardware, such as disks |
| `/proc` | Live information about what's running |
| `/mnt` and `/media` | Where extra drives show up |

A path that starts with / works from anywhere. A name on its own only works from the folder you're in.


HOW TO READ A LINE FROM LS -L

```
-rw-r----- 1 syslog adm 48211 Dec 28 01:23 auth.log
```

| Part | What it means |
|---|---|
| `-` | An ordinary file. A d means a folder and an l means a shortcut. |
| `rw-` | The owner can read and write |
| `r--` | The group can only read |
| `---` | Everyone else gets nothing |
| `1` | How many names point to this file |
| `syslog` | The owner |
| `adm` | The group |
| `48211` | The size in bytes |
| `Dec 28 01:23` | When it last changed |
| `auth.log` | The name |


KEYBOARD SHORTCUTS

| Press | What it does |
|---|---|
| Tab | Finishes the name for you. Press it twice to see the choices. |
| Up arrow | Brings back the last command |
| Ctrl+C | Stops what's running |
| Ctrl+R | Searches the commands you have typed before |
| Ctrl+L | Clears the screen |
| Ctrl+A | Jumps to the start of the line |
| Ctrl+E | Jumps to the end of the line |
| Ctrl+D | Logs you out |
| q | Gets you out of man, less and systemctl status |


GETTING AROUND

```
pwd
```
What it does: shows the folder you're in right now.
- `pwd`: short for print working directory

```
ls
```
What it does: lists what's in the folder you're in.
- `ls`: short for list

```
ls -a
```
What it does: lists everything in the folder, including hidden files.
- `ls`: list
- `-a`: all, including names that start with a dot

```
ls -l
```
What it does: lists what's in the folder with the details, one item per line.
- `ls`: list
- `-l`: long format, which shows permissions, owner, group, size and date

```
ls -lah
```
What it does: lists everything, with details, hidden files and easy to read sizes.
- `ls`: list
- `-l`: long format
- `a`: all, including hidden files
- `h`: human readable sizes such as 4K or 2M

```
ls -lt
```
What it does: lists files with the newest at the top. Handy for seeing which log changed last.
- `ls`: list
- `-l`: long format
- `t`: sort by time, newest first

```
cd /var/log
```
What it does: moves you into the log folder.
- `cd`: change directory
- `/var/log`: the full path to the folder, starting from the top

cd prints nothing when it works. In Linux no message usually means success.

```
cd ..
```
What it does: moves you up one folder.
- `cd`: change directory
- `..`: two dots, meaning the folder one level above

```
cd ~
```
What it does: takes you back to your own home folder.
- `cd`: change directory
- `~`: your home folder, for example /home/yourname

```
cd -
```
What it does: takes you back to the last folder you were in.
- `cd`: change directory
- `-`: the previous folder


FILES AND FOLDERS

Linux has no recycle bin on the command line. Once rm deletes something it's gone, so I check the name twice before I press Enter.

```
touch notes.txt
```
What it does: makes an empty file called notes.txt. If the file is already there it only updates its date.
- `touch`: create the file or update its date
- `notes.txt`: the name of the file

```
mkdir practice
```
What it does: makes a new folder called practice.
- `mkdir`: make directory
- `practice`: the name of the folder

```
mkdir -p labs/lab01/images
```
What it does: makes a folder and any missing folders above it in one go.
- `mkdir`: make directory
- `-p`: make the parent folders too, and don't complain if they already exist
- `labs/lab01/images`: the folders to make, one inside the other

```
cp notes.txt backup.txt
```
What it does: copies a file.
- `cp`: copy
- `notes.txt`: the file to copy
- `backup.txt`: the name of the new copy

```
cp -r practice practice-backup
```
What it does: copies a folder and everything in it.
- `cp`: copy
- `-r`: recursive, meaning everything inside as well
- `practice`: the folder to copy
- `practice-backup`: the name of the new copy

```
mv notes.txt practice/
```
What it does: moves a file into a folder.
- `mv`: move
- `notes.txt`: the file to move
- `practice/`: the folder it goes into

```
mv old.txt new.txt
```
What it does: renames a file. Linux uses the same command to move and to rename.
- `mv`: move
- `old.txt`: the name it has now
- `new.txt`: the name you want

```
rm -i notes.txt
```
What it does: deletes a file, but asks you first.
- `rm`: remove
- `-i`: interactive, so it asks before deleting
- `notes.txt`: the file to delete

```
rm -ri practice
```
What it does: deletes a folder and everything in it, asking about each item.
- `rm`: remove
- `-r`: recursive, meaning the folder and everything inside
- `i`: ask before each one
- `practice`: the folder to delete

Be careful with `rm -rf`. The f means force, so it deletes without asking. Never run it with sudo unless you're certain of the path.

```
nano notes.txt
```
What it does: opens a file in a simple text editor.
- `nano`: the text editor
- `notes.txt`: the file to open. If it doesn't exist, nano makes it when you save.

Ctrl+O then Enter saves. Ctrl+X exits. Ctrl+W searches.

```
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```
What it does: makes a backup of a settings file before you change it.
- `sudo`: run as admin, because system files need it
- `cp`: copy
- `/etc/ssh/sshd_config`: the original file
- `/etc/ssh/sshd_config.bak`: the backup. The .bak on the end is just a naming habit.

```
file mystery.bin
```
What it does: tells you what kind of file something really is, whatever its name says.
- `file`: check the type by looking at the contents
- `mystery.bin`: the file to check

```
stat notes.txt
```
What it does: shows full details of a file, including when it was last read, changed and created.
- `stat`: show the file's status
- `notes.txt`: the file to look at

```
ln -s /var/log logs
```
What it does: makes a shortcut called logs that points to the log folder.
- `ln`: link
- `-s`: symbolic, which is the shortcut kind of link
- `/var/log`: what the shortcut points to
- `logs`: the name of the shortcut


READING FILES

```
cat notes.txt
```
What it does: prints the whole file on the screen. Best for short files.
- `cat`: short for concatenate, but mostly used to read a file out
- `notes.txt`: the file to read

```
less /var/log/syslog
```
What it does: opens a long file one page at a time.
- `less`: a page by page viewer
- `/var/log/syslog`: the main system log

Space goes down a page, b goes back, / searches, G jumps to the end and q quits.

```
head -n 20 /etc/passwd
```
What it does: shows the first 20 lines of a file.
- `head`: show the start of a file
- `-n`: the next number is how many lines to show
- `20`: the number of lines
- `/etc/passwd`: the file that lists the user accounts. It doesn't hold the passwords.

```
tail -n 20 /var/log/syslog
```
What it does: shows the last 20 lines of a file. Without -n 20 it shows 10.
- `tail`: show the end of a file
- `-n`: the next number is how many lines to show
- `20`: the number of lines
- `/var/log/syslog`: the file to read

```
sudo tail -f /var/log/auth.log
```
What it does: watches the login log live, showing new lines as they arrive.
- `sudo`: run as admin
- `tail`: show the end of a file
- `-f`: follow, meaning keep watching
- `/var/log/auth.log`: the login and sudo log

Press Ctrl+C to stop watching.

```
wc -l notes.txt
```
What it does: counts the lines in a file.
- `wc`: word count
- `-l`: count lines instead of words
- `notes.txt`: the file to count

```
diff old.conf new.conf
```
What it does: shows which lines are different between two files. Good for checking what changed in a settings file.
- `diff`: compare two files
- `old.conf`: the first file
- `new.conf`: the second file


SEARCHING

```
grep "error" notes.txt
```
What it does: shows every line in a file that contains the word error.
- `grep`: search for text
- `"error"`: the text to look for. The quotes keep it together if it has spaces.
- `notes.txt`: the file to search

```
grep -i "error" notes.txt
```
What it does: does the same search but ignores capitals.
- `grep`: search for text
- `-i`: ignore case, so it finds Error and ERROR too
- `"error"`: the text to look for
- `notes.txt`: the file to search

```
sudo grep -rn "PasswordAuthentication" /etc/ssh
```
What it does: searches every file in a folder and tells you which file and line it's on.
- `sudo`: run as admin
- `grep`: search for text
- `-r`: recursive, so it checks the folders inside too
- `n`: show the line number
- `"PasswordAuthentication"`: the text to look for
- `/etc/ssh`: the folder to search

```
grep -v "^#" /etc/ssh/sshd_config
```
What it does: shows a settings file without the comment lines.
- `grep`: search for text
- `-v`: invert, meaning show the lines that don't match
- `"^#"`: lines that start with #. The ^ means start of the line.
- `/etc/ssh/sshd_config`: the SSH server settings file

```
grep -C 3 "failed" notes.txt
```
What it does: shows each match with the 3 lines before and after it.
- `grep`: search for text
- `-C`: context, meaning show the lines around the match
- `3`: how many lines either side
- `"failed"`: the text to look for
- `notes.txt`: the file to search

```
find /home -name "*.txt"
```
What it does: finds files by name.
- `find`: search for files and folders
- `/home`: where to start looking
- `-name`: match on the file name
- `"*.txt"`: any name ending in .txt. The * means anything.

```
sudo find /etc -type f -name sshd_config
```
What it does: searches /etc and every folder inside it for a file with that exact name.
- `sudo`: run as admin, so it can look in the locked folders
- `find`: search for files and folders
- `/etc`: where to start looking
- `-type`: match on the kind of item
- `f`: ordinary files only
- `-name`: match on the file name
- `sshd_config`: the name to find

I remember the order as where, what kind, what name. It works from any folder because /etc starts with a slash. If you get permission denied, sudo is missing from the front.

It lists every match. Searching /etc for passwd finds both /etc/passwd and /etc/pam.d/passwd, which are two different files with the same name.

```
sudo find /etc -name "host*"
```
What it does: finds everything in /etc with a name that starts with host. Use this when you only know part of the name.
- `sudo`: run as admin
- `find`: search for files and folders
- `/etc`: where to start looking
- `-name`: match on the name
- `"host*"`: host, then anything after it. The quotes make sure find gets the * exactly as you typed it.

The * goes in the name and not in front of the folder. In front of the folder it means everything in the folder you're in, so the same file can come up twice.

```
sudo find /etc -mtime -1 -type f
```
What it does: finds files in /etc that changed in the last day. Useful after a suspicious login.
- `sudo`: run as admin, so it can look in every folder
- `find`: search for files and folders
- `/etc`: where to look
- `-mtime`: match on when the contents were last modified
- `-1`: less than 1 day ago
- `-type`: match on the kind of item
- `f`: ordinary files only

```
which python3
```
What it does: shows where a program lives.
- `which`: find the program that would run
- `python3`: the program to look for


JOINING COMMANDS TOGETHER

This is where Linux gets powerful. Each command does one small job and the pipe passes the result to the next one.

```
ls /etc | less
```
What it does: lists a big folder one page at a time.
- `ls`: list
- `/etc`: the folder to list
- `|`: the pipe, which sends the result to the next command
- `less`: the page by page viewer

```
ls -l > list.txt
```
What it does: saves the result into a file instead of showing it.
- `ls`: list
- `-l`: long format
- `>`: send the result to a file. This overwrites the file if it exists.
- `list.txt`: the file to save into

```
date >> list.txt
```
What it does: adds the result to the end of a file.
- `date`: show the date and time
- `>>`: add to the end of the file, keeping what's there
- `list.txt`: the file to add to

```
df -h | tee disk.txt
```
What it does: shows the result on the screen and saves it at the same time.
- `df`: show disk space
- `-h`: human readable sizes
- `|`: send the result to the next command
- `tee`: show it and save it
- `disk.txt`: the file to save into

```
sort names.txt | uniq -c | sort -rn
```
What it does: counts how many times each line appears, with the most common at the top.
- `sort`: put the lines in order
- `names.txt`: the file to read
- `|`: send the result to the next command
- `uniq`: join repeated lines together
- `-c`: count them
- `sort`: sort again, this time by the count
- `-r`: reverse, so the biggest is first
- `n`: sort as numbers

```
cut -d ":" -f 1 /etc/passwd
```
What it does: lists just the user names on the machine.
- `cut`: cut a piece out of each line
- `-d`: the next character is what separates the pieces
- `":"`: a colon, which is what this file uses
- `-f`: which piece (field) to keep
- `1`: the first one
- `/etc/passwd`: the file that lists the accounts

```
ps aux | awk '{print $1}'
```
What it does: shows only the first column of a result.
- `ps`: show running processes
- `aux`: all users, with details, including background ones
- `|`: send the result to the next command
- `awk`: a tool for working with columns
- `'{print $1}'`: print column 1. The single quotes keep it as one piece.

```
sudo apt update && sudo apt upgrade
```
What it does: runs the second command only if the first one worked.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `update`: refresh the list of available software
- `&&`: and then, but only if that worked
- `upgrade`: install the newer versions


USERS AND GROUPS

```
whoami
```
What it does: shows which account you're using.
- `whoami`: who am I

```
id
```
What it does: shows your account, its number and every group you're in.
- `id`: show the identity

```
w
```
What it does: shows who is logged in and what they're running.
- `w`: who is on and what they're doing

```
last -n 10
```
What it does: shows the last 10 logins and where they came from.
- `last`: show login history
- `-n`: the next number is how many to show
- `10`: the number of logins

```
getent passwd <name>
```
What it does: shows one account's details, including its home folder and shell.
- `getent`: get an entry from the system's lists
- `passwd`: the list of accounts
- `<name>`: the account to look up

```
sudo adduser <name>
```
What it does: makes a new user, asks for a password and creates the home folder.
- `sudo`: run as admin
- `adduser`: Ubuntu's friendly way to add a user
- `<name>`: the new account name

```
sudo usermod -aG <group> <name>
```
What it does: adds a user to a group.
- `sudo`: run as admin
- `usermod`: modify a user
- `-a`: append, so they keep the groups they already have
- `G`: the next word is the group to add
- `<group>`: the group, for example adm to read logs
- `<name>`: the account to change

Don't leave out the a. With only -G the user is removed from their other added groups. They need to log out and in again to see the change.

```
sudo passwd <name>
```
What it does: sets a new password for a user.
- `sudo`: run as admin
- `passwd`: change a password
- `<name>`: the account. Leave out the name and the sudo to change your own.

```
sudo usermod -L -e 1 <name>
```
What it does: locks an account so that it can't log in, including with an SSH key.
- `sudo`: run as admin
- `usermod`: modify a user
- `-L`: lock the password
- `-e`: the next value is when the account expires
- `1`: one day after 1 January 1970, so it's already expired
- `<name>`: the account to lock

To undo it, use `sudo usermod -U -e ""` followed by the name.

```
sudo deluser <name>
```
What it does: deletes a user but keeps their home folder.
- `sudo`: run as admin
- `deluser`: Ubuntu's way to remove a user
- `<name>`: the account to delete

```
getent group sudo
```
What it does: shows who has admin rights on an Ubuntu machine.
- `getent`: get an entry from the system's lists
- `group`: the list of groups
- `sudo`: here it's the name of the admin group, not the command

```
sudo -l
```
What it does: lists what your account is allowed to run as admin.
- `sudo`: the run as admin tool
- `-l`: list what's allowed


PERMISSIONS

Permissions come in three sets, which are owner, group and others. Each set has r for read, w for write and x for execute. As numbers, read is 4, write is 2 and execute is 1, and you add them up. So 6 is read and write, and 7 is all three.

```
chmod 640 notes.txt
```
What it does: lets the owner read and write, the group read, and nobody else do anything.
- `chmod`: change mode, which means change the permissions
- `640`: 6 for the owner, 4 for the group and 0 for others
- `notes.txt`: the file to change

```
chmod +x script.sh
```
What it does: makes a script able to run.
- `chmod`: change the permissions
- `+x`: add execute
- `script.sh`: the script

```
chmod 700 ~/.ssh
```
What it does: makes your SSH folder private.
- `chmod`: change the permissions
- `700`: full access for the owner and nothing for anyone else
- `~/.ssh`: the hidden SSH folder in your home folder

```
chmod 600 ~/.ssh/authorized_keys
```
What it does: makes your list of allowed SSH keys private.
- `chmod`: change the permissions
- `600`: the owner can read and write, nobody else gets anything
- `~/.ssh/authorized_keys`: the file that lists the keys allowed to log in

```
sudo chown <name>:<group> notes.txt
```
What it does: changes who owns a file.
- `sudo`: run as admin
- `chown`: change owner
- `<name>`: the new owner
- `:`: separates the owner from the group
- `<group>`: the new group
- `notes.txt`: the file to change

```
sudo find / -perm -4000 -type f 2>/dev/null
```
What it does: finds programs that run with their owner's rights, often root. Attackers look for these, so it's worth knowing what's normal.
- `sudo`: run as admin
- `find`: search for files
- `/`: start from the very top
- `-perm`: match on permissions
- `-4000`: the special SUID permission is set
- `-type`: match on the kind of item
- `f`: ordinary files only
- `2>/dev/null`: throw away the error messages. 2 means errors and /dev/null is a bin that keeps nothing.


PROCESSES

```
ps aux
```
What it does: lists everything that is running.
- `ps`: process status
- `aux`: all users, with details, including background ones

```
ps aux | grep ssh
```
What it does: finds one program in the list.
- `ps`: process status
- `aux`: all users, with details, including background ones
- `|`: send the result to the next command
- `grep`: search for text
- `ssh`: the text to look for

The grep command usually shows up in its own results. That's normal.

```
ps aux --sort=-%cpu | head
```
What it does: shows what is using the most CPU.
- `ps`: process status
- `aux`: all users, with details, including background ones
- `--sort=-%cpu`: sort by CPU. The minus puts the biggest first. Use -%mem for memory.
- `|`: send the result to the next command
- `head`: show the first 10 lines

```
top
```
What it does: shows running programs live, like Task Manager.
- `top`: the live view

Press M to sort by memory, P to sort by CPU and q to quit.

```
kill <pid>
```
What it does: asks a program to close.
- `kill`: send a signal, which by default is a polite request to stop
- `<pid>`: the process ID number, from ps or top

```
kill -9 <pid>
```
What it does: forces a program to close. Try the ordinary kill first, as this gives it no chance to save.
- `kill`: send a signal
- `-9`: signal 9, which means stop right now
- `<pid>`: the process ID number


SERVICES

```
systemctl status ssh
```
What it does: shows whether a service is running and its latest log lines.
- `systemctl`: the tool that controls services
- `status`: show how it's going
- `ssh`: the service, which is called ssh on Ubuntu

Press q to get out.

```
sudo systemctl restart ssh
```
What it does: stops a service and starts it again, which loads new settings.
- `sudo`: run as admin
- `systemctl`: the tool that controls services
- `restart`: stop it, then start it. You can also use start or stop.
- `ssh`: the service

```
sudo systemctl enable --now <service>
```
What it does: starts a service now and every time the machine boots.
- `sudo`: run as admin
- `systemctl`: the tool that controls services
- `enable`: start it at every boot
- `--now`: start it right now as well
- `<service>`: the service name

```
sudo systemctl disable --now <service>
```
What it does: stops a service now and keeps it from starting at boot. Turning off what you don't need is basic hardening.
- `sudo`: run as admin
- `systemctl`: the tool that controls services
- `disable`: don't start it at boot
- `--now`: stop it right now as well
- `<service>`: the service name

```
systemctl list-units --type=service --state=running
```
What it does: lists every service that is running.
- `systemctl`: the tool that controls services
- `list-units`: list the things it manages
- `--type=service`: only services
- `--state=running`: only the ones running now

```
systemctl --failed
```
What it does: lists anything that tried to start and couldn't. A good first check on a sick server.
- `systemctl`: the tool that controls services
- `--failed`: only the ones that failed


LOGS

Ubuntu keeps logs in two places. Some are text files in /var/log, and the rest are in the journal, which you read with journalctl.

```
sudo tail /var/log/auth.log
```
What it does: shows the last 10 lines of the login log.
- `sudo`: run as admin
- `tail`: show the end of a file
- `/var/log/auth.log`: logins, SSH and every use of sudo

Lines saying session opened or session closed for root are normal. You get them when sudo or a scheduled job runs.

```
sudo grep "Accepted" /var/log/auth.log
```
What it does: shows successful SSH logins.
- `sudo`: run as admin
- `grep`: search for text
- `"Accepted"`: the word SSH writes when it lets someone in
- `/var/log/auth.log`: the login log

```
sudo grep sudo /var/log/auth.log | tail -n 10
```
What it does: finds every line in the login log with the word sudo, then shows only the last 10.
- `sudo`: run as admin
- `grep`: search for text
- `sudo`: the second one is the word to look for
- `/var/log/auth.log`: the login log
- `|`: the pipe, which sends the result to the next command
- `tail`: show the end
- `-n`: the next number is how many lines to show
- `10`: the number of lines

Finish the whole search first, including the path, and then add the pipe. Without the pipe the -n goes to grep, where it means show the line numbers.

```
sudo grep "Failed password" /var/log/auth.log
```
What it does: shows failed password attempts.
- `sudo`: run as admin
- `grep`: search for text
- `"Failed password"`: the words SSH writes when a password is wrong
- `/var/log/auth.log`: the login log

```
sudo grep "COMMAND=" /var/log/auth.log
```
What it does: shows the commands people have run with sudo.
- `sudo`: run as admin
- `grep`: search for text
- `"COMMAND="`: the text sudo writes before each command
- `/var/log/auth.log`: the login log

```
sudo journalctl -u ssh -n 50
```
What it does: shows the last 50 journal lines for one service.
- `sudo`: run as admin
- `journalctl`: read the journal
- `-u`: unit, meaning which service
- `ssh`: the service
- `-n`: the next number is how many lines to show
- `50`: the number of lines

```
sudo journalctl --since "1 hour ago"
```
What it does: shows everything from the last hour.
- `sudo`: run as admin
- `journalctl`: read the journal
- `--since`: start from this time
- `"1 hour ago"`: the time. You can also use "today" or a date such as "2026-12-28 09:00".

```
sudo journalctl -p err -b
```
What it does: shows only errors since the machine last started.
- `sudo`: run as admin
- `journalctl`: read the journal
- `-p`: priority, meaning how serious
- `err`: errors and anything worse
- `-b`: since the last boot

```
sudo journalctl -f
```
What it does: watches the journal live.
- `sudo`: run as admin
- `journalctl`: read the journal
- `-f`: follow, meaning keep watching

Press Ctrl+C to stop.

```
sudo dmesg -T | tail
```
What it does: shows the latest hardware and kernel messages. Useful when a USB drive or network cable plays up.
- `sudo`: run as admin
- `dmesg`: show the kernel's messages
- `-T`: show normal dates and times
- `|`: send the result to the next command
- `tail`: show the last 10 lines


NETWORK

```
ip -br a
```
What it does: shows your network adapters and IP addresses, one line each.
- `ip`: the network tool
- `-br`: brief
- `a`: short for address

```
ip route
```
What it does: shows your default gateway, which is usually the router.
- `ip`: the network tool
- `route`: show where traffic goes. The line starting with default is the gateway.

The address after src is this machine's own address. Between them, ip -br a, ip route and resolvectl status cover most of what ipconfig /all shows on Windows.

```
ping -c 4 <address>
```
What it does: checks you can reach another machine.
- `ping`: send a small message and wait for the reply
- `-c`: count, meaning how many to send. Without it Linux keeps going until you press Ctrl+C.
- `4`: send four
- `<address>`: a name or an IP address

```
sudo ss -tulpn
```
What it does: shows which ports are open for connections and which program is using them.
- `sudo`: run as admin, so you see the program names
- `ss`: socket statistics. It replaced the older netstat.
- `-t`: TCP
- `u`: UDP
- `l`: listening, meaning waiting for a connection
- `p`: show the program
- `n`: show port numbers instead of names

```
nc -zv <address> 22
```
What it does: checks whether a port on another machine is open.
- `nc`: netcat, a small network tool
- `-z`: only check the port, don't send anything
- `v`: verbose, so it tells you the result
- `<address>`: the machine to check
- `22`: the port, which here is SSH

```
dig +short google.com
```
What it does: looks up the IP address for a name.
- `dig`: the DNS lookup tool
- `+short`: only show the answer
- `google.com`: the name to look up

```
resolvectl status
```
What it does: shows which DNS servers the machine is using.
- `resolvectl`: the tool for the system's name lookups
- `status`: show the current settings

```
curl -I https://example.com
```
What it does: shows a website's response headers without downloading the page. I look at these when I check security headers.
- `curl`: fetch something from a web address
- `-I`: headers only
- `https://example.com`: the site to check

```
wget <link>
```
What it does: downloads a file.
- `wget`: web get
- `<link>`: the web address of the file

```
tracepath <address>
```
What it does: shows the path your traffic takes to another machine.
- `tracepath`: show each hop along the way
- `<address>`: where you're trying to get to

```
ip neigh
```
What it does: shows other machines on your network that this one has talked to.
- `ip`: the network tool
- `neigh`: neighbours, which matches IP addresses to MAC addresses

```
sudo tcpdump -i any -c 20 port 53
```
What it does: captures 20 DNS packets. It's like a small Wireshark on the command line.
- `sudo`: run as admin
- `tcpdump`: capture network traffic
- `-i`: interface, meaning which adapter
- `any`: all of them
- `-c`: count
- `20`: stop after 20 packets
- `port`: only traffic on this port
- `53`: the DNS port

Only capture traffic on networks you own or have permission to test.


SSH

```
ssh <name>@<address>
```
What it does: logs in to another machine securely.
- `ssh`: secure shell
- `<name>`: your account on the other machine
- `@`: separates the account from the address
- `<address>`: the other machine's name or IP address

```
ssh -p 2222 <name>@<address>
```
What it does: logs in using a different port.
- `ssh`: secure shell
- `-p`: the next number is the port
- `2222`: the port to use instead of the usual 22
- `<name>`: your account on the other machine
- `@`: separates the account from the address
- `<address>`: the other machine

```
exit
```
What it does: logs you out and takes you back to your own machine.
- `exit`: close the session

```
ssh-keygen -t ed25519
```
What it does: makes a new pair of SSH keys. Give it a passphrase when it asks.
- `ssh-keygen`: the key making tool
- `-t`: the next word is the type of key
- `ed25519`: a modern, strong type

The file ending in .pub is the public half and is safe to copy to a server. Never share the other one.

```
ssh-copy-id <name>@<address>
```
What it does: copies your public key to a server so that you can log in with it. Run this from a Linux machine or Git Bash, as Windows PowerShell doesn't have it.
- `ssh-copy-id`: the key copying tool
- `<name>`: your account on the server
- `@`: separates the account from the address
- `<address>`: the server

```
scp notes.txt <name>@<address>:
```
What it does: copies a file to another machine over SSH.
- `scp`: secure copy
- `notes.txt`: the file to send
- `<name>`: your account on the other machine
- `@`: separates the account from the address
- `<address>`: the other machine
- `:`: marks the end of the address. With nothing after it, the file goes to your home folder.

```
sudo sshd -t
```
What it does: checks the SSH server settings for mistakes. Always run it before restarting SSH. No message means it's fine.
- `sudo`: run as admin
- `sshd`: the SSH server
- `-t`: test the settings only

```
sudo sshd -T | grep -i "passwordauth"
```
What it does: shows the setting SSH is really using, whichever file it came from.
- `sudo`: run as admin
- `sshd`: the SSH server
- `-T`: test and print every setting in use
- `|`: send the result to the next command
- `grep`: search for text
- `-i`: ignore capitals
- `"passwordauth"`: the start of the setting's name

```
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
What it does: shows the server's fingerprint, so you can check it matches the one you see when you first connect.
- `ssh-keygen`: the key tool
- `-l`: list the fingerprint
- `f`: the next word is the file to read
- `/etc/ssh/ssh_host_ed25519_key.pub`: the server's public host key


FIREWALL

ufw is Ubuntu's firewall. If you're connected over SSH, allow SSH before you turn it on, otherwise you lock yourself out.

```
sudo ufw status verbose
```
What it does: shows whether the firewall is on, its default rules and what is allowed.
- `sudo`: run as admin
- `ufw`: uncomplicated firewall
- `status`: show the current state
- `verbose`: include the extra details

```
sudo ufw default deny incoming
```
What it does: blocks everything coming in unless a rule allows it.
- `sudo`: run as admin
- `ufw`: the firewall
- `default`: what to do when no rule matches
- `deny`: block it
- `incoming`: traffic coming in to this machine

```
sudo ufw allow OpenSSH
```
What it does: allows SSH in from anywhere.
- `sudo`: run as admin
- `ufw`: the firewall
- `allow`: let it in
- `OpenSSH`: a ready made rule for port 22

```
sudo ufw allow from <network> to any port 22 proto tcp
```
What it does: allows SSH in from your own network only, which is safer.
- `sudo`: run as admin
- `ufw`: the firewall
- `allow`: let it in
- `from`: the next part is where it comes from
- `<network>`: your network, for example 192.0.2.0/24
- `to`: the next part is where it's going
- `any`: any address on this machine
- `port`: the next number is the port
- `22`: SSH
- `proto`: the next word is the protocol
- `tcp`: TCP, which is what SSH uses

```
sudo ufw enable
```
What it does: turns the firewall on, now and at every boot.
- `sudo`: run as admin
- `ufw`: the firewall
- `enable`: turn it on

```
sudo ufw status numbered
```
What it does: shows the rules with numbers, so that you can delete one.
- `sudo`: run as admin
- `ufw`: the firewall
- `status`: show the current state
- `numbered`: put a number next to each rule

```
sudo ufw delete 2
```
What it does: deletes a rule by its number. It asks you to confirm.
- `sudo`: run as admin
- `ufw`: the firewall
- `delete`: remove a rule
- `2`: the rule's number. The numbers change after each delete, so check them again.


SOFTWARE AND UPDATES

```
sudo apt update
```
What it does: refreshes the list of available software. It doesn't install anything.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `update`: refresh the list

```
apt list --upgradable
```
What it does: shows which updates are waiting.
- `apt`: Ubuntu's software tool
- `list`: list packages
- `--upgradable`: only the ones with a newer version

```
sudo apt upgrade
```
What it does: installs the waiting updates.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `upgrade`: install newer versions of what you have

```
sudo apt install <package>
```
What it does: installs a program.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `install`: download and install
- `<package>`: the name of the program

```
sudo apt remove <package>
```
What it does: removes a program but keeps its settings files.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `remove`: uninstall. Use purge instead to remove the settings too.
- `<package>`: the name of the program

```
sudo apt autoremove
```
What it does: removes leftovers that nothing needs any more.
- `sudo`: run as admin
- `apt`: Ubuntu's software tool
- `autoremove`: clean up unused packages

```
apt search <word>
```
What it does: searches for a program you can install.
- `apt`: Ubuntu's software tool
- `search`: look through names and descriptions
- `<word>`: what to look for

```
dpkg -l | grep <word>
```
What it does: checks whether a program is installed and which version.
- `dpkg`: the package tool underneath apt
- `-l`: list what's installed
- `|`: send the result to the next command
- `grep`: search for text
- `<word>`: the program to look for


DISK, MEMORY AND SYSTEM

```
df -h
```
What it does: shows how much disk space is free.
- `df`: disk free
- `-h`: human readable sizes. The line that ends in / is the main disk.

This is the one to run when someone gets a message saying there is no space left.

```
sudo du -sh /var/*
```
What it does: shows how big each folder is, for finding what filled the disk.
- `sudo`: run as admin
- `du`: disk usage
- `-s`: summary, meaning one total for each
- `h`: human readable sizes
- `/var/*`: everything directly inside /var

```
lsblk
```
What it does: shows the disks and partitions.
- `lsblk`: list block devices, which means disks

```
free -h
```
What it does: shows how much memory is used and free.
- `free`: show memory
- `-h`: human readable sizes. The available column is the one to look at.

This is the one to run when a machine is slow. I remember it as d in df for disk, and free for memory.

```
uptime
```
What it does: shows how long the machine has been on and how busy it is.
- `uptime`: time since it started

```
hostnamectl
```
What it does: shows the machine's name, Linux version and kernel.
- `hostnamectl`: the tool for the machine's name and details

```
uname -r
```
What it does: shows the kernel version, which you need when checking for vulnerabilities.
- `uname`: show system information
- `-r`: the kernel release only

```
timedatectl
```
What it does: shows the time, time zone and whether the clock is syncing. Logs are hard to match up if the clocks are wrong.
- `timedatectl`: the tool for the time and date

```
sudo timedatectl set-timezone Australia/Melbourne
```
What it does: sets the time zone.
- `sudo`: run as admin
- `timedatectl`: the tool for the time and date
- `set-timezone`: change the time zone
- `Australia/Melbourne`: the zone to use

```
sudo reboot
```
What it does: restarts the machine.
- `sudo`: run as admin
- `reboot`: restart

```
sudo shutdown now
```
What it does: turns the machine off.
- `sudo`: run as admin
- `shutdown`: turn off
- `now`: straight away


ZIPPED FILES AND CHECKSUMS

```
tar -czf backup.tar.gz practice
```
What it does: packs a folder into one compressed file.
- `tar`: the archive tool
- `-c`: create
- `z`: compress it with gzip
- `f`: the next word is the file name
- `backup.tar.gz`: the file to make
- `practice`: the folder to pack

```
tar -xzf backup.tar.gz
```
What it does: unpacks it again.
- `tar`: the archive tool
- `-x`: extract
- `z`: it's compressed with gzip
- `f`: the next word is the file name
- `backup.tar.gz`: the file to unpack

```
tar -tzf backup.tar.gz
```
What it does: shows what's inside without unpacking it. A good habit with files you don't trust.
- `tar`: the archive tool
- `-t`: list the contents
- `z`: it's compressed with gzip
- `f`: the next word is the file name
- `backup.tar.gz`: the file to look in

```
sha256sum download.iso
```
What it does: works out a file's fingerprint, so you can compare it with the one on the official website.
- `sha256sum`: calculate the SHA-256 hash
- `download.iso`: the file to check


SCHEDULED JOBS

```
crontab -l
```
What it does: lists your scheduled jobs.
- `crontab`: the table of scheduled jobs
- `-l`: list

```
sudo crontab -l -u <name>
```
What it does: lists another user's scheduled jobs. Attackers use these to stay on a machine, so they're worth checking.
- `sudo`: run as admin
- `crontab`: the table of scheduled jobs
- `-l`: list
- `-u`: the next word is the user
- `<name>`: the account to check

```
crontab -e
```
What it does: opens your scheduled jobs so that you can change them.
- `crontab`: the table of scheduled jobs
- `-e`: edit

Each line has five times and then the command. They are minute, hour, day of the month, month and day of the week. So `30 2 * * *` means 2:30 every morning.

```
systemctl list-timers
```
What it does: lists the newer kind of scheduled job, called timers.
- `systemctl`: the tool that controls services
- `list-timers`: show each timer and when it runs next


GETTING HELP

```
man ls
```
What it does: opens the manual for a command.
- `man`: short for manual
- `ls`: the command to read about

Press / to search and q to quit.

```
ls --help
```
What it does: shows the short version of the help.
- `ls`: the command you're asking about
- `--help`: show how to use it

```
apropos password
```
What it does: finds commands by what they do, for when you can't remember the name.
- `apropos`: search the manual descriptions
- `password`: the word to look for

```
history | grep ssh
```
What it does: finds a command you typed earlier.
- `history`: list the commands you have typed
- `|`: send the result to the next command
- `grep`: search for text
- `ssh`: the text to look for

```
sudo !!
```
What it does: runs your last command again as admin. Handy when you get permission denied.
- `sudo`: run as admin
- `!!`: the last command you typed

```
clear
```
What it does: clears the screen.
- `clear`: wipe the screen. Ctrl+L does the same.


BASH SCRIPTS

A script is a list of commands saved in a file, so that you can run them all at once. This one warns you when the disk is getting full. Save it as disk-check.sh.

```
#!/bin/bash
limit=80
used=$(df --output=pcent / | tail -n 1 | tr -dc '0-9')
if [ "$used" -gt "$limit" ]; then
  echo "Warning: disk is $used% full"
else
  echo "Disk is fine at $used%"
fi
```
What it does: checks how full the main disk is and prints a warning if it's over 80 percent.
- `#!/bin/bash`: tells Linux to run this file with Bash. It has to be the first line.
- `limit=80`: makes a variable called limit. There are no spaces around the equals sign.
- `used=$( )`: runs what's inside the brackets and keeps the answer in a variable called used
- `df --output=pcent /`: shows only the percentage used on the main disk
- `| tail -n 1`: keeps only the last line, which drops the heading
- `| tr -dc '0-9'`: deletes everything except the digits. The d means delete and the c means everything not in the list.
- `if [ "$used" -gt "$limit" ]`: checks whether used is greater than limit. The spaces inside the square brackets are needed.
- `$used` and `$limit`: the dollar sign means use the value of the variable
- `-gt`: greater than. Others are -lt for less than and -eq for equal to.
- `then`: what to do if it's true. A semicolon separates it from the test on the same line.
- `echo`: print text on the screen
- `else`: what to do if it's not true
- `fi`: the end of the if. It's the word if backwards.

```
chmod +x disk-check.sh
```
What it does: makes the script able to run. You only do this once.
- `chmod`: change the permissions
- `+x`: add execute
- `disk-check.sh`: the script

```
./disk-check.sh
```
What it does: runs the script.
- `./`: in this folder. Linux doesn't look in the folder you're in unless you tell it to.
- `disk-check.sh`: the script

```
bash -n disk-check.sh
```
What it does: checks a script for typing mistakes without running it.
- `bash`: the Bash program
- `-n`: read it only, don't run it
- `disk-check.sh`: the script

A loop does the same thing for each item in a list.

```
for name in web01 db01 mail01
do
  echo "Checking $name"
done
```
What it does: prints a line for each machine name in the list.
- `for name in`: go through the list one at a time, calling each one name
- `web01 db01 mail01`: the list
- `do`: the start of what to repeat
- `echo "Checking $name"`: print the text with the current name in it
- `done`: the end of the loop
