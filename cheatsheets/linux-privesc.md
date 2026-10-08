# Linux privilege escalation checklist

```bash
id; sudo -l                                   # groups, sudo rights
uname -a; cat /etc/os-release                 # kernel / distro
find / -perm -4000 -type f 2>/dev/null        # SUID binaries -> check GTFOBins
getcap -r / 2>/dev/null                       # capabilities
cat /etc/crontab; ls -la /etc/cron*           # cron jobs
ls -la /home/*; ls -la /root 2>/dev/null      # readable home dirs
find / -writable -type f 2>/dev/null | grep -v proc   # writable files
ss -tulpn                                     # local-only services
env; history                                  # leaked secrets
```

Automate when allowed: `linpeas.sh`. Always understand *why* a finding works before using it.
