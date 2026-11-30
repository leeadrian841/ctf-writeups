# OverTheWire: Bandit Lvl 20 (Linux): Bandit (2026)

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
| Tags       | Linux, setuid, Netcat, Networking |

## TL;DR
Acting as the server for a setuid client: `suconnect` connects to a port I choose and expects the current password. By running my own listener with `nc -l` that sends that password, I made the binary send back the next one.

## Challenge
> There is a setuid binary in the homedirectory that does the following: it makes a connection to localhost on the port you specify as a commandline argument. It then reads a line of text from the connection and compares it to the password in the previous level (bandit20). If the password is correct, it will transmit the password for the next level (bandit21).

>NOTE: Try connecting to your own network daemon to see if it works as you think

- Files: `suconnect` (setuid)
- Service: `bandit20@bandit.labs.overthewire.org:2220` (online)

## First look
The home directory holds a single file, `suconnect`. `file` shows it is a **setuid** 32-bit program. Setuid means it runs with the permissions of its owner, which is how it can read the bandit21 password even though I can't. Running it without arguments printed its usage: it connects to a port on localhost that I choose, and if it receives the correct password from the other side, it sends the next password back.

That reverses the usual setup. In Levels 14 to 16 I was the **client** connecting to a service. Here `suconnect` is the client, so I have to be the **server**: something has to listen on a port and send the bandit20 password when `suconnect` connects.

```bash
ssh bandit20@bandit.labs.overthewire.org -p 2220
Password: {Password for bandit20}

bandit20@bandit:~$ ls
suconnect
bandit20@bandit:~$ file suconnect
suconnect: setuid ELF 32-bit LSB executable, Intel i386, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux.so.2, BuildID[sha1]=f5f4e327efe53d15fcf0c0fb08324d5f939ac4f0, for GNU/Linux 3.2.0, not stripped
bandit20@bandit:~$ ./suconnect
Usage: ./suconnect <portnumber>
This program will connect to the given port on localhost using TCP. If it receives the correct password from the other side, the next password is transmitted back.
```

### Theory
- **setuid:** a permission bit that makes a program run as its owner instead of as the user who starts it. `suconnect` belongs to `bandit21`, so it can read and send bandit21's password.
- **Client vs server:** a server *listens* on a port and waits. A client *connects* to that port. Both sides can then send and receive data over the same connection.
- **`nc -l -p 1234`:** puts netcat in listen mode (`-l`) on port 1234 (`-p`), so it acts as a tiny server. Whatever is piped into it is sent to the first client that connects, and whatever the client sends back is printed.
- **`&`:** runs a command in the background, so the terminal is free for the next command while the first keeps running.

## Dead ends
- Scanning for open ports with `nmap` and `nc`, then trying random ones with `suconnect`: none of them gave the password -> I assumed `suconnect` needed an existing service to connect to. The services already running don't know or send the bandit20 password, so no scanned port could work. The port has to be one where **I** am listening and sending the password, which is what the challenge's note about "your own network daemon" hints at.

## Solution
I solved it with two terminals first, to see each side of the connection clearly, then combined it into one command.

### Step 1: Start a listener that sends the bandit20 password
In the first terminal, I piped the bandit20 password into `nc -l -p 1234`. Netcat now waits on port 1234, ready to send the password to whoever connects. Any free port above 1024 works.

```bash
# Terminal 1
bandit20@bandit:~$ echo "{Password for bandit20}" | nc -l -p 1234

```

### Step 2: Point `suconnect` at the listener
In a second SSH session, I ran `suconnect` with the same port. It connected to my listener, read the password, confirmed it matched and sent the bandit21 password back over the same connection. The new password appeared in the first terminal, where netcat prints what it receives.

```bash
# Terminal 2
bandit20@bandit:~$ ./suconnect 1234
Read: {Password for bandit20}
Password matches, sending next password

# Terminal 1
bandit20@bandit:~$ echo "{Password for bandit20}" | nc -l -p 1234
{Password for bandit21}
```

### Winning Command
The two steps fit in one terminal: `&` runs the listener in the background, and `suconnect` connects to it straight away. `[1] 147` is the background job's number and process ID, and the last line is the shell reporting that the job finished.

```bash
# Winning Command (Single Terminal)
bandit20@bandit:~$ echo "{Password for bandit20}" | nc -l -p 1234 & ./suconnect 1234
[1] 147
Read: {Password for bandit20}
Password matches, sending next password
{Password for bandit21}
[1]+  Done                       echo "{Password for bandit20}" | nc -l -p 1234
```

If `suconnect` ever starts before the listener is ready, it fails to connect. Adding a short pause (`... & sleep 1; ./suconnect 1234`) gives netcat time to start listening first.

## Flag
`Password for bandit21`

## Lessons learned
- Read a program's usage message first: running `./suconnect` with no arguments explained exactly what it expected.
- Network connections work both ways. When a program is the client, you can be the server with `nc -l`.
- A setuid program runs with its owner's permissions, so it can reach files the current user cannot. That is why setuid programs are a common target in privilege escalation.
- `&` runs a command in the background, which lets a listener and a client run from the same terminal.

## References
- [nc](https://man.archlinux.org/man/nc.1.en)
- [setuid](https://en.wikipedia.org/wiki/Setuid)
- [Client–server model](https://en.wikipedia.org/wiki/Client%E2%80%93server_model)
- [Bash job control](https://www.gnu.org/software/bash/manual/html_node/Job-Control-Basics.html)
