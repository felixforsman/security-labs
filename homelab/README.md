# Home lab (planned)

> **Status:** planned, not built yet. This page is the design I will follow. Build notes go here as each part is done.

My planned pentest and defence lab, for OSCP prep and to practice what my BTH courses cover. It will run isolated on my own hardware. No testing against anything I don't own.

## Hardware

HP OMEN 25L: Ryzen 7 3700X (8c/16t), 32 GB RAM, RTX 3070. Plenty for a handful of VMs at once.

## Hypervisor

VirtualBox or VMware Workstation Player (free). Both do host-only networking, which is what keeps the lab isolated.

## Network design

Three host-only / internal networks, so vulnerable machines can never reach my home LAN or the internet:

| Segment | Purpose | Reaches internet? |
| --- | --- | --- |
| `labnet-attack` | Kali attacker | No (NAT only when I deliberately need updates) |
| `labnet-targets` | Vulnerable VMs | No |
| `labnet-ad` | Windows AD lab | No |

Rule of thumb: a vulnerable VM gets **one** adapter, on an internal network, and nothing else. Snapshot every VM clean before first use so I can roll back.

## VMs to build (in order)

1. **Kali Linux**: attacker box. 4 GB RAM, 2 cores. Snapshot after setup.
2. **Metasploitable 2**: classic intentionally vulnerable Linux. Good for enumeration and service exploitation practice (matches DV1686 Assignment 1).
3. **VulnHub boxes**: download OSCP-like ones from the Tj_Null list. Start with easy: Kioptrix series, FristiLeaks, Stapler.
4. **Windows AD lab**: the part that matters most for OSCP:
   - 1 Windows Server (Domain Controller)
   - 1-2 Windows 10/11 clients joined to the domain
   - Use the free [GOAD](https://github.com/Orange-Cyberdefense/GOAD) or a hand-built domain to practice Kerberoasting, AS-REP roasting, lateral movement.
5. **Blue-team box (optional)**: a small Linux VM running Suricata or a SIEM (matches DV1686 L06). Mirror traffic to it and write detection rules for the attacks you run. This turns every red-team exercise into a detection-engineering exercise too, which is rare and looks great to employers.

## Cisco / networking lab

Separate from the VM lab: **Cisco Packet Tracer** (9.0) or GNS3 for the DV1685/DV1686 switching and routing work (VLANs, DHCP snooping, DAI, OSPF).

## Workflow per box

1. Snapshot clean.
2. Recon → enumerate → exploit → privesc, taking notes as you go.
3. Write it up with the template in [`../templates/writeup-template.md`](../templates/writeup-template.md).
4. For each box, add one *defender* note: how would you detect or stop this? That's the bridge between your red and blue coursework.
5. Revert the snapshot.

## Safety checklist

- [ ] Vulnerable VMs are on an internal/host-only network, never bridged.
- [ ] No shared folders or clipboard between a vulnerable VM and the host.
- [ ] Snapshots taken before first boot.
- [ ] Downloads verified against published checksums.
- [ ] Lab powered off when not in use.
