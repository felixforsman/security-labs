# Nmap quick reference

## Common scans
```bash
nmap -sn 10.0.0.0/24                 # host discovery (ping sweep)
sudo nmap -sS -p- -T4 <ip>           # all TCP ports, SYN scan
nmap -sC -sV -p <ports> <ip>         # default scripts + versions on found ports
sudo nmap -sU --top-ports 50 <ip>    # top UDP ports (slow)
nmap -p- --min-rate 5000 <ip>        # fast full scan in labs
nmap --script vuln -p <ports> <ip>   # vulnerability scripts
```

## Reading the results
| Scan | Response | State |
| --- | --- | --- |
| SYN (-sS) | SYN/ACK | open |
| SYN (-sS) | RST | closed |
| SYN (-sS) | nothing / ICMP unreachable | filtered |
| FIN / Xmas (-sF / -sX) | RST | closed |
| FIN / Xmas (-sF / -sX) | nothing | open\|filtered |
| UDP (-sU) | UDP reply | open |
| UDP (-sU) | ICMP port unreachable (type 3 code 3) | closed |
| UDP (-sU) | nothing | open\|filtered |

FIN/Xmas results depend on the target's TCP stack. Windows answers RST to everything.

## Output
```bash
-oN file.txt   # normal
-oA basename   # all formats (normal, grepable, XML)
```
