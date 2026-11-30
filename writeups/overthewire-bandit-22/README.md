# {Challenge name} ({Category}, {points} pts): {Event name} {year}

| Field      | Value |
|------------|-------|
| Platform   | {HackTheBox / TryHackMe / OverTheWire / event organiser} |
| Event      | {Event name and edition} |
| Date       | {YYYY or YYYY-MM} |
| Category   | {web / crypto / pwn / reverse / forensics / OSINT / misc} |
| Difficulty | {Easy / Medium / Hard / Insane} |
| Points     | {final points} ({static / dynamic}) |
| Solves     | {number, if published} |
| Author     | {challenge author, if credited} |
| Solved by  | {your handle} ({team name}) |
| Status     | {Solved during event / Upsolved after event} |
| Tags       | {techniques, separated by commas} |

## TL;DR
{One or two sentences: the bug class or trick, and the key insight.}

## Challenge
> A program is running automatically at regular intervals from cron, the time-based job scheduler. Look in /etc/cron.d/ for the configuration and see what command is being executed.

> NOTE: Looking at shell scripts written by other people is a very useful skill. The script for this level is intentionally made easy to read. If you are having problems understanding what it does, try executing it to see the debug information it prints.

- Files: `{filename}` (sha256: `{hash}`)
- Service: `bandit22@bandit.labs.overthewire.org:2220` (online)

## First look
{What you checked first and why. Paste key output as text, trimmed.}

```
{command}
{trimmed output}
```

## Dead ends
- {Idea}: {what happened} -> {why it didn't work}
- {Idea}: {what happened} -> {why it didn't work}

## Solution
### Step 1: {what this step achieves}
{Why you took this step, what you expected, what you saw.}

### Step 2: {what this step achieves}
{Reasoning first, then the minimum command or code.}

```{language}
# solve script: minimal, commented, no hardcoded secrets
{code}
```

![{Describe what the screenshot shows}](img/{file}.png)

## Flag
`CTF7{...}`  {or: "Omitted at the organizer's request."}

## Lessons learned
- {What you'd check first next time}
- {Tool or technique you learned}
- {What made the challenge click}

## References
- {Docs, papers, other writeups that helped, with links}
- Thanks to {author} for the challenge and {teammates} for {help}.