# OverTheWire: Bandit Lvl 21 (Linux): Bandit (2026)

| Field      | Value |
|------------|-------|
| Platform   | OverTheWire |
| Event      | Bandit |
| Date       | 2026-11 |
| Category   | Linux |
| Difficulty | Medium |
| Points     | N/A |
| Solves     | 0 |
| Author     | OverTheWire |
| Solved by  | leeadrian841 |
| Status     | Solved |
| Tags       | Linux, cron, Scheduled Tasks |

## TL;DR
Secrets leaked by a scheduled job: a cron job running as bandit22 copies its password into a world-readable file in `/tmp` every minute. Reading the job's config in `/etc/cron.d/` and then its script shows exactly where that file is.

## Challenge
> A program is running automatically at regular intervals from `cron`, the time-based job scheduler. Look in `/etc/cron.d/` for the configuration and see what command is being executed.

- Files: `/etc/cron.d/cronjob_bandit22`, `/usr/bin/cronjob_bandit22.sh`
- Service: `bandit21@bandit.labs.overthewire.org:2220` (online)

## First look
The challenge points straight to `/etc/cron.d/`, the folder where system-wide scheduled jobs are configured. Listing it showed one config file per job, including one for each upcoming Bandit level. Since I need bandit22's password, `cronjob_bandit22` was the file to read.

```bash
ssh bandit21@bandit.labs.overthewire.org -p 2220
Password: {Password for bandit21}

bandit21@bandit:~$ cd /etc/cron.d/
bandit21@bandit:/etc/cron.d$ ls
behemoth4_cleanup  cronjob_bandit22  cronjob_bandit24  leviathan5_cleanup    otw-tmp-dir
clean_tmp          cronjob_bandit23  e2scrub_all       manpage3_resetpw_job
```

### Theory
- **cron:** a background service that runs commands on a schedule. Each line in a file under `/etc/cron.d/` is one job: *when* to run, *which user* to run as, and *what command* to run.
- **Schedule format:** five fields for minute, hour, day of month, month and day of week. `* * * * *` means every minute. `@reboot` means once, when the machine starts.
- **`&> /dev/null`:** sends all of the command's output and errors to `/dev/null`, which throws them away, so the job runs silently.
- **`chmod 644`:** the owner can read and write, and **everyone else can read**. A secret saved with these permissions is readable by any user on the machine.

## Dead ends
- Running the `cron` command to see what it could do: it didn't lead to the password -> `cron` is the background service that *runs* the jobs, not a tool for inspecting them. The jobs are plain text files in `/etc/cron.d/`, so ordinary commands like `ls`, `file`, `head` and `cat` were all I needed to read them and follow the script.

## Solution
### Step 1: Read the cron config to find the script
The config file has two lines, and both run the same script as user `bandit22`: once at boot (`@reboot`) and then every minute (`* * * * *`). Because the job runs as bandit22, the script can read bandit22's password, so the next thing to check was what the script does with it.

```bash
# Read the cron job's config
bandit21@bandit:/etc/cron.d$ file cronjob_bandit22
cronjob_bandit22: ASCII text
bandit21@bandit:/etc/cron.d$ head cronjob_bandit22
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
```

### Step 2: Read the script and follow where it writes the password
The script does two things every minute:
1. `chmod 644` on a file in `/tmp` with a random-looking name, which makes it readable by everyone.
2. `cat /etc/bandit_pass/bandit22 > /tmp/...`, which copies bandit22's password into that file.

The random file name only hides the file. It doesn't protect it: anyone who reads the script learns the name, and the permissions let anyone read the contents. Reading that file gave the password.

```bash
# Read the script the cron job runs
bandit21@bandit:~$ cd /usr/bin/
bandit21@bandit:/usr/bin$ file cronjob_bandit22.sh
cronjob_bandit22.sh: Bourne-Again shell script, ASCII text executable
bandit21@bandit:/usr/bin$ head cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
bandit21@bandit:/usr/bin$ cat cronjob_bandit22.sh
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

# Read the file the script writes the password to
bandit21@bandit:/usr/bin$ cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
{Password for bandit22}
```

## Flag
`Password for bandit22`

## Lessons learned
- When something runs automatically, find its config, then the script it runs, then follow where its output goes.
- Check which user a cron job runs as: it can do anything that user can, including reading their password.
- A random file name is not access control. `chmod 644` made the secret readable by every user, and the name was in a script anyone could read.
- In the real world, readable cron jobs and scripts are a common way to find secrets or a route to privilege escalation (MITRE ATT&CK T1053.003, Scheduled Task/Job: Cron).

## References
- [cron](https://man7.org/linux/man-pages/man8/cron.8.html)
- [crontab file format](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [crontab.guru (cron schedule explainer)](https://crontab.guru/)
- [chmod](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [MITRE ATT&CK T1053.003: Cron](https://attack.mitre.org/techniques/T1053/003/)