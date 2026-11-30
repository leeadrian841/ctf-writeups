# OverTheWire: Bandit Lvl 22 (Linux): Bandit (2026)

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
| Tags       | Linux, cron, Bash Scripting, md5sum |

## TL;DR
Predictable file names from a cron script: the job runs as bandit23 and saves its password to `/tmp/<md5 of "I am user bandit23">`. Running the script's own naming line with `bandit23` in place of `$(whoami)` gives the file name, so the password can be read directly.

## Challenge
> A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

> NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.

- Files: `/etc/cron.d/cronjob_bandit23`, `/usr/bin/cronjob_bandit23.sh`
- Service: `bandit22@bandit.labs.overthewire.org:2220` (online)

## First look
Like Level 21, the starting point is the cron config. `cronjob_bandit23` runs `/usr/bin/cronjob_bandit23.sh` as user **bandit23**, at boot and then every minute. So the script runs with bandit23's permissions and can read bandit23's password.

```bash
ssh bandit22@bandit.labs.overthewire.org -p 2220
Password: {Password for bandit22}

bandit22@bandit:~$ cd /etc/cron.d/
bandit22@bandit:/etc/cron.d$ ls
behemoth4_cleanup  cronjob_bandit22  cronjob_bandit24  leviathan5_cleanup    otw-tmp-dir
clean_tmp          cronjob_bandit23  e2scrub_all       manpage3_resetpw_job
bandit22@bandit:/etc/cron.d$ file cronjob_bandit23
cronjob_bandit23: ASCII text
bandit22@bandit:/etc/cron.d$ head cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
bandit22@bandit:/etc/cron.d$ cd /usr/bin/
```

### Theory
- **`$(command)`:** command substitution. Bash runs the command and puts its output in that place, for example `myname=$(whoami)`.
- **`whoami`:** prints the name of the user running the command. In the cron job that is `bandit23`; when I run something myself, it is `bandit22`.
- **`md5sum`:** calculates an MD5 hash, a 32-character fingerprint of its input. The same input always gives the same hash, so anyone can recreate it.
- **`cut -d ' ' -f 1`:** `md5sum` prints the hash followed by ` -`. This keeps only the first field, the hash itself.

## Dead ends
- Creating my own folder with `mktemp -d` and expecting the password to appear there: the folder stayed empty -> `mktemp` just makes a new, empty folder with a random name. The script never writes there; it writes to a file whose name comes from its own calculation.
- `cat cronjob_bandit23.sh | echo "Copying passwordfile ..."`: it only printed back the text I typed -> `echo` ignores piped input, so this doesn't run the script. It just prints its own arguments.
- Looking around inside the `mktemp` folder with `ls`, `file` and `head`: nothing there, and `head ..` was refused -> `..` is `/tmp` itself, a shared folder that users can't list or read as a file. The file name has to be known, not discovered.

```bash
bandit22@bandit:/usr/bin$ mktemp -d
/tmp/tmp.OnMyfqXiLO
bandit22@bandit:/usr/bin$ cat cronjob_bandit23.sh | echo "Copying passwordfile /etc/bandit_pass/bandit22 to /tmp/tmp.OnMyfqXiLO"
Copying passwordfile /etc/bandit_pass/bandit22 to /tmp/tmp.OnMyfqXiLO
bandit22@bandit:/usr/bin$ cd /tmp/tmp.OnMyfqXiLO
bandit22@bandit:/tmp/tmp.OnMyfqXiLO$ ls -a
.  ..
bandit22@bandit:/tmp/tmp.OnMyfqXiLO$ file .
.: directory
bandit22@bandit:/tmp/tmp.OnMyfqXiLO$ file ..
..: sticky, directory
bandit22@bandit:/tmp/tmp.OnMyfqXiLO$ head .
head: error reading '.': Is a directory
bandit22@bandit:/tmp/tmp.OnMyfqXiLO$ head ..
head: cannot open '..' for reading: Permission denied
```

## Solution
### Step 1: Read the script and work out what it does
The script is short. Line by line:
1. `myname=$(whoami)`: stores the user running the script. Under cron that is **bandit23**.
2. `mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)`: turns the sentence `I am user bandit23` into an MD5 hash and uses it as a file name.
3. `cat /etc/bandit_pass/$myname > /tmp/$mytarget`: copies bandit23's password into `/tmp/<that hash>`.

The file name looks random, but it isn't: it depends only on the user name. I can't run the script *as* bandit23, but I can run line 2 myself with `bandit23` written in place of `$myname`.

```bash
bandit22@bandit:/usr/bin$ file cronjob_bandit23.sh
cronjob_bandit23.sh: Bourne-Again shell script, ASCII text executable
bandit22@bandit:/usr/bin$ head cronjob_bandit23.sh
#!/bin/bash

myname=$(whoami)
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget
```

### Step 2: Recreate the file name for bandit23
Running the script myself would use my own name, bandit22, and point to my own password file. Instead, I ran the naming line with `bandit23` hard-coded:

```bash
# Same calculation as the script, but for bandit23 instead of $(whoami)
bandit22@bandit:~$ echo I am user bandit23 | md5sum | cut -d ' ' -f 1
8ca319486bfbbc3663ea0fbe81326349
```

### Step 3: Read the password file
The cron job refreshes this file every minute, so it was already there:

```bash
bandit22@bandit:~$ cat /tmp/8ca319486bfbbc3663ea0fbe81326349
{Password for bandit23}
```

### Winning Command
Both steps in one line: the inner command builds the file name and `cat` reads it.

```bash
bandit22@bandit:~$ cat /tmp/$(echo I am user bandit23 | md5sum | cut -d ' ' -f 1)
{Password for bandit23}
```

## Flag
`Password for bandit23`

## Lessons learned
- Read a script line by line and ask *who* runs it: the same script gives a different result for bandit22 and bandit23 because of `$(whoami)`.
- A name that looks random is not secret if it is calculated from public input. Anyone who can read the script can recreate the MD5 hash.
- `mktemp` makes a new empty folder. It doesn't show where another program writes its files.
- Hashing is not encryption: an MD5 of a guessable input like a user name can simply be recalculated.

## References
- [md5sum](https://man7.org/linux/man-pages/man1/md5sum.1.html)
- [cut](https://man7.org/linux/man-pages/man1/cut.1.html)
- [Bash command substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html)
- [mktemp](https://man7.org/linux/man-pages/man1/mktemp.1.html)
- [MITRE ATT&CK T1053.003: Cron](https://attack.mitre.org/techniques/T1053/003/)