# Day 1: Linux Fundamentals

**Environment:** Kali Linux, working directory `~/module02/lab/day01`

## Objectives
Understand the Linux file system, permissions, users and groups, processes, and basic security habits.

## Key concepts
- **File system:** everything sits under `/`. Important locations are `/etc` (configuration), `/var/log` (logs), `/home` (user files), `/tmp` (temporary files).
- **Permissions:** read (r=4), write (w=2) and execute (x=1) for the owner, the group and others. `755` gives the owner full access and others read and execute. `600` gives only the owner read and write.
- **Users and groups:** every account has a UID. Root is UID 0. Account details are in `/etc/passwd` (readable by everyone). Password hashes are in `/etc/shadow` (restricted).
- **Processes:** every running program has a PID. Services are managed with `systemctl`.
- **Security basics:** least privilege, using `sudo` only when needed, and reading logs to see what happened.

## Task 1: Files and directories
Commands: `pwd`, `ls -la`, `ls /`, `ls /var/log`, `mkdir -p docs`, `echo "Day 1 test" > notes.txt`, `cat notes.txt`, `cp notes.txt docs/`, `mv notes.txt old.txt`, `ls -R`.

I created a folder and a text file, copied it into the folder, renamed it, and listed everything recursively. Listing `/var/log` showed the log files and folders for services installed on the machine.

![Files and directories](../screenshots/d01-1-files.png)

## Task 2: Permissions
Commands: `echo 'echo hello' > hello.sh`, `ls -l hello.sh`, `./hello.sh`, `chmod u+x hello.sh`, `chmod 600 old.txt`.

| Step | Permission shown | Result |
|---|---|---|
| New `hello.sh` | `-rw-rw-r--` | Running it failed with "permission denied" |
| After `chmod u+x` | `-rwxrw-r--` | It ran and printed "hello" |
| `old.txt` after `chmod 600` | `-rw-------` | Only the owner can read or write it |

A file cannot be run until it has the execute permission, and `chmod` controls exactly who can read, write or run a file.

![Permissions](../screenshots/d01-2-permissions.png)

## Task 3: Users and groups
Commands: `whoami`, `id`, `groups`, `tail -n 5 /etc/passwd`, `ls -l /etc/passwd /etc/shadow`, `cat /etc/shadow`, then `sudo adduser testuser`, `sudo groupadd labteam`, `sudo usermod -aG labteam testuser`, `id testuser`.

- My account is UID 1000 and belongs to groups including `sudo` and `wireshark`.
- `/etc/passwd` is `-rw-r--r--` (readable by everyone). `/etc/shadow` is `-rw-r-----`, owned by root with group shadow, so `cat /etc/shadow` returned "Permission denied". This is least privilege protecting password hashes.
- I created `testuser` (UID 1001) and the group `labteam` (GID 1002). `id testuser` showed it in `testuser`, `users` and `labteam`.

![Users and groups](../screenshots/d01-3-users-groups.png)

## Task 4: Processes
Commands: `ps aux | head`, `sleep 300 &`, `pgrep -a sleep`, `kill %1`, `pgrep -a sleep`, `top`, `systemctl status ssh`.

- `ps aux` listed processes with their owner, PID, CPU and memory use. PID 1 is `/sbin/init`.
- `sleep 300 &` started a background process (PID 60661). `pgrep -a sleep` found it, `kill %1` terminated it, and the second `pgrep` returned nothing.
- `top` showed 278 tasks (1 running, 277 sleeping) with Xorg using the most CPU at the time.
- `systemctl status ssh` showed the SSH service as inactive and disabled, so nothing was listening for remote logins. That is the safe state for a lab machine.

![Processes](../screenshots/d01-4-processes.png)

## Task 5: Logs and security basics
Commands: `sudo journalctl -n 20 --no-pager`, `last | head`, `sudo -l`, `history | tail -n 10`.

- The journal records system events. It logged my `sudo` commands, including the user, terminal, working directory and exact command, which gives accountability for privileged actions.
- `last` was not installed, so I installed `wtmpdb`. It then listed my login sessions.
- `sudo -l` showed my account may run all commands as any user, `(ALL : ALL) ALL`. This is convenient in a lab, but on a real system the principle of least privilege says to give only the access that is needed.
- `history` shows the commands I ran, which is useful for documenting work.

![Journal](../screenshots/d01-5a-journal.png)
![Last, sudo and history](../screenshots/d01-5b-last-sudo-history.png)

## Cleanup
- [ ] Removed the test account: `sudo deluser testuser`
- [ ] Removed the test group: `sudo delgroup labteam`

## Problems and fixes
| Problem | Cause | Fix |
|---|---|---|
| `parse error near '\n'` | Pasted a placeholder `<PID>`; zsh treats `<` as a redirect | Used `kill %1`, one command at a time |
| `last: command not found` | Not installed on this Kali version | `sudo apt install wtmpdb` |
| `journalctl` blocked the terminal | Output opened in a pager | Added `--no-pager` |

## What I learned
Permissions decide who can read, write and run files, and `/etc/shadow` shows why they matter. Every privileged action can be logged, so logs are the first place to look to understand what happened on a system.
