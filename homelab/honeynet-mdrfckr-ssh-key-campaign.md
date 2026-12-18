<!--
Upload checklist (delete this block before publishing):
1. Upload this file to security-labs/homelab/.
2. Upload img/mdrfckr-sessions-per-day.png to security-labs/homelab/img/.
3. Set the write-up date in the table below to the day you publish.
-->
# One SSH key, 1,008 IPs: finding the "mdrfckr" campaign in my honeynet

| | |
| --- | --- |
| Platform | Own lab (BTH course project, DV1686 Network Security) |
| Type | Threat hunting / detection engineering |
| Date | Data 2026-09-10 to 2026-10-14, write-up 2026-12-18 |
| Skills | Cowrie log analysis, jq, Python, IoC pivoting, Suricata rules, MITRE ATT&CK |

## TL;DR

I ran three internet-facing hosts (Suricata + Cowrie + Conpot) for a month. Ranking attackers per IP showed the loud ones, but missed the biggest campaign: **1,008 different IPs ran the same script**, which installs one SSH key with the comment `mdrfckr`. Pivoting on the key instead of the IP tied them together. The key is publicly linked to the Outlaw cryptomining botnet.

## 1. Setup

| Host | Role |
| --- | --- |
| monitor | Suricata IDS on all honeynet traffic |
| honeypot1 | Cowrie (SSH/Telnet) and Conpot (ICS) |
| honeypot2 | Cowrie (SSH/Telnet) |

All three had public IPs and ran unchanged for about five weeks. Logs were pulled over SSH and merged with my script [`merge_logs.py`](https://github.com/felixforsman/honeynet-threat-hunting/blob/main/scripts/merge_logs.py).

Volume: 7,339 unique source IPs, 21,779 Suricata alerts, about 197,000 Cowrie sessions.

## 2. The per-IP ranking (and its blind spot)

I scored each source IP by weight: malware downloads > ICS sessions > successful logins > alert count. The top 50 were enriched with AbuseIPDB and AlienVault OTX.

This works for loud attackers. The top source alone had over 10,000 SSH sessions.

But a campaign spread thin over many IPs scores low per IP. Numbers from `data/attackers_ranked.csv`:

- 993 of the 1,008 campaign IPs are in the ranking. The best one is at **rank 172**, the median at **rank 1,222**.
- The median campaign IP had only **3 Cowrie sessions**. The busiest had 62.
- None of them made the top 50, so none were enriched.

The campaign only became visible when I stopped looking at *who* connected and looked at *what* they ran.

## 3. Pivoting on the behaviour

Cowrie logs every command an attacker types (`eventid: cowrie.command.input`). Grouping sessions by the command text instead of by IP made one script stand out.

Find every command that contains the key comment, across both honeypots:

```bash
cat cowrie.json* | jq -R -c 'fromjson? | select(.eventid=="cowrie.command.input" and (.input|contains("mdrfckr")))' > mdrfckr.jsonl
wc -l < mdrfckr.jsonl                      # 1495
jq -r .session mdrfckr.jsonl | sort -u | wc -l   # 1495 sessions
jq -r .src_ip  mdrfckr.jsonl | sort -u | wc -l   # 1008 source IPs
```

`jq -R 'fromjson?'` reads line by line and skips broken lines. One log line was cut off mid-write, and plain `jq` stopped there with a parse error and silently gave too low a count (123 instead of 1,495).

### What the script does

A typical session (key shortened, nothing else changed):

```
$ cd ~; chattr -ia .ssh; lockr -ia .ssh
$ cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAAB3Nza...  mdrfckr">>.ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```

That is the whole session for **1,421 of the 1,495** (95%). Step by step:

1. `chattr -ia .ssh` removes the "immutable" and "append-only" flags, in case someone locked the folder. `lockr` is not a standard Linux tool and does nothing on a normal system.
2. `rm -rf .ssh` deletes the folder, and with it **any other attacker's keys**.
3. One RSA key with the comment `mdrfckr` goes into `authorized_keys`, and `chmod go=` makes the folder private so SSH accepts the key.

This gives the attacker a way back in that keeps working **even if the password is changed**, and it locks out competing botnets.

A smaller group went further:

| Extra step | Sessions |
| --- | --- |
| System info (`/proc/cpuinfo`, `free -m`, `lscpu`, `uname`, `crontab -l`, `w`) | 73 |
| Set a new password with `passwd` | 63 |
| Kill rival scripts (`secure.sh`, `auth.sh`) and empty `/etc/hosts.deny` | 21 |

Checking CPU and memory fits a cryptominer deciding if a host is worth using. Killing other scripts and clearing the deny list is about taking the machine from rivals.

Key fingerprint: `SHA256:MkYY9qiVsFGBC5WkjoClCkwEFW5iSjcGQF7m4n4H7Cw`

### How they got in

- No campaign IP had a single failed login. Cowrie accepts most passwords, so the first guess worked.
- They used 633 different usernames, most often `root` (557 sessions), then `admin` and `ubuntu`.
- Every client identified as `libssh`, a library for scripted SSH, not an interactive SSH client.

### Scale

| | |
| --- | --- |
| Cowrie sessions | 1,495 |
| Unique source IPs | 1,008 (about 1 in 5 of all IPs Cowrie saw) |
| IPs that ran the script on both honeypots | 159 |
| First / last seen | 24 Sep / 14 Oct 2026 |

![Sessions per day](img/mdrfckr-sessions-per-day.png)

After two test-like sessions on 24 and 26 September, the campaign ran every day from 27 September until I shut the honeynet down, at 34 to 157 sessions a day.

## 4. A hash that is not malware

Cowrie stored a SHA-256 hash for the file the script wrote: `01ba4719...ca546b`. It looks like a malware hash, but it is the hash of a file with **one newline** in it (the emptied `/etc/hosts.deny`). Searching VirusTotal or MalwareBazaar for it would find nothing useful. The key fingerprint is the better pivot.

You can check it yourself:

```bash
echo | sha256sum    # 01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b
```

## 5. Attribution

The `mdrfckr` key and the `authorized_keys` sequence are publicly reported as a calling card of the **Outlaw** (also called Dota) cryptomining botnet. See Elastic Security Labs and Kaspersky Securelist in the references. Outlaw spreads by SSH brute force and installs this key for persistence.

I did not see the miner itself, since Cowrie is a medium-interaction honeypot and does not run downloaded binaries.

## 6. Detection

**On the wire (Suricata).** SSH is encrypted, so Suricata cannot see the key or the commands. My rule (shown as `alert`, since my Suricata ran as a passive IDS; the repo version uses `drop` for an inline setup) flags SSH from the 1,008 known campaign IPs, loaded as an IP reputation list:

```
alert tcp any any -> $HOME_NET [22,2222] (msg:"LOCAL ThreatHunt - SSH from a source seen running the mdrfckr key script"; iprep:src,mdrfckr,>,50; classtype:trojan-activity; sid:9000005; rev:2;)
```

Limit: an IP list ages fast. The campaign used over a thousand different hosts in three weeks, so new IPs will not match.

**On the host (better).** The key itself stays the same when the IP changes. On any Linux server:

```bash
grep -rn "mdrfckr" /root/.ssh/ /home/*/.ssh/ 2>/dev/null
```

A file integrity monitor (for example Wazuh FIM) on `authorized_keys` would catch any new key, not only this one.

Note: I never loaded these rules on the sensor during collection. The goal was to record as many attacks as possible, and an active rule could have cut some of them off. The rule is written for the course and still untested.

### MITRE ATT&CK

| Technique | Seen as |
| --- | --- |
| T1110.001 Brute Force: Password Guessing | Common username and password pairs (Cowrie accepted the first guess) |
| T1098.004 Account Manipulation: SSH Authorized Keys | Installing the `mdrfckr` key |
| T1082 System Information Discovery | CPU, memory, kernel collection |


## 7. Lessons learned

- **Pivot on behaviour, not only on IPs.** A per-IP ranking hid the largest campaign in the data.
- **Check what a hash is before you search for it.** Not every hash is a malware sample.
- **Check that your tools read all the data.** One broken log line made plain `jq` stop early and report 123 sessions instead of 1,495 The only sign was one parse error line that is easy to miss.
- **Hardening that would have stopped it:** no root login over SSH and no password login (keys only). Every session here logged in with a password, and most as `root`. My [linux-hardening-audit](https://github.com/felixforsman/linux-hardening-audit) script checks both.
- **Next time: structured data collection from day one.** I worked from raw JSON files and merged them afterwards. Shipping the logs into a SIEM such as Wazuh or Elastic while the honeynet runs would make it easy to chart, search and map patterns like this one as they happen, instead of afterwards.

## References

- Full course report and rules: [honeynet-threat-hunting](https://github.com/felixforsman/honeynet-threat-hunting)
- Elastic Security Labs, "Outlaw Linux Malware: Persistent, Unsophisticated, and Surprisingly Effective": https://www.elastic.co/security-labs/outlaw-linux-malware
- Kaspersky Securelist, Outlaw botnet: https://securelist.com/outlaw-botnet/116444/
- MITRE ATT&CK T1098.004: https://attack.mitre.org/techniques/T1098/004/
- Cowrie docs: https://docs.cowrie.org/
