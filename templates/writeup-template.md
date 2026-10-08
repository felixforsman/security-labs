# <Room / machine name>

| | |
| --- | --- |
| Platform | TryHackMe / Hack The Box (retired) / own lab |
| Difficulty | Easy / Medium / Hard |
| Date | YYYY-MM-DD |
| Skills | e.g. enumeration, SMB, privilege escalation |

## TL;DR
One or two sentences: the path from initial access to root.

## 1. Recon
```bash
nmap -sC -sV -p- -T4 <target> -oN nmap/full.txt
```
What was open and what looked interesting.

## 2. Enumeration
Services, versions, directories, users. What led to the foothold.

## 3. Initial access
The vulnerability, why it worked, and the exact steps.

## 4. Privilege escalation
How you went from user to root/SYSTEM, and why it worked.

## 5. Lessons learned
- What I'd do faster next time
- How a defender could detect or prevent this (detection idea, hardening fix)

## References
- Links to advisories, docs or tools used
