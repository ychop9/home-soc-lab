# Home SOC Lab

This is a virtualized Security Operations Center lab built in VirtualBox on a dedicated laptop, running a Wazuh SIEM and a Windows 11 endpoint with Sysmon. I use it to simulate attacks, write detections mapped to MITRE ATT&CK, and investigate the resulting alerts, to build hands-on detection engineering and log analysis skills.

**Status: In progress**
12/25/2026 - I have built a working Wazuh server. I am currently working on adding the Windows endpoint with Sysmon next so I can actually simulate attacks.
12/26/2026 - I built the windows victim and installed Sysmon along with enrolling the Wazuh agent "windows-victim".

## Goals
1. **Build an isolated SOC lab.** A Wazuh SIEM plus a Windows 11 endpoint with a Sysmon, on a host only network with the logs flowing into the dashboard.
2. **Write and test 8-10 detections mapped to MITRE ATT&CK.** Simulate each technique with Atomic Red Team, then confirm the detection fires and note false positives. Write the logic as both Wazuh and Sigma rules.
3. **Document three investigations.** Write short incident style reports covering things like what happened, which logs show it, and how it was detected. Also will be adding a setup and troubleshooting record that someone else could follow.

## Architecture

```
Windows 10 host (HP laptop, VirtualBox)
 |
 +-- Host-only network 192.168.56.0/24 (isolated from my home network)
      |
      +-- wazuh-server    192.168.56.10   Ubuntu Server 24.04 LTS + Wazuh 5.0.0   [built]
      +-- windows-victim  192.168.56.20   Windows 11 Enterprise (eval) + Sysmon    [built]
      +-- kali            (optional)      Attacker VM                              [planned]

NAT adapters are used only for downloads and updates.
```

| VM | Role | vCPU | RAM | Disk | Status |
|---|---|---|---|---|---|
| wazuh-server | SIEM/XDR (manager, indexer, dashboard) | 2 | 6 GB | 60 GB | Built |
| windows-victim | Monitored endpoint | 2 | 4 GB | 64 GB | Built |
| kali | Attacker | 2 | 2 GB | prebuilt | Planned | 

The host has only 2 physical cores and about 16 GB of RAM, so the Wazuh VM is smaller than the vendor recommends. The reasoning and tradeoffs are in [docs/01-host-and-network.md](docs/01-host-and-network.md).

## What works now
- The Windows endpoint runs Sysmon (v15.31) with a community configuration (SwiftOnSecurity's `sysmon-config`).
- The Wazuh agent is enrolled and shows as active.
- Sysmon events (for example, Event ID 1, process creation) reach Wazuh and are decoded into structured fields such as `process.name`, `process.command_line`, and `process.parent.*`. I search them in Discover with queries like `event.dataset : "sysmon"`.

## Progress
<!-- Tick items as you finish them: change [ ] to [x] -->
- [x] Host prepared
- [x] Isolated network
- [x] Wazuh server installed
- [x] Windows victim VM
- [x] Sysmon + Wazuh agent
- [x] Sysmon logs visible in the dashboard
- [ ] Atomic Red Team tests
- [ ] 8-10 ATT&CK-mapped detections
- [ ] Investigation write-ups

## Docs
- [01 - Host and network](docs/01-host-and-network.md)
- [02 - Wazuh server](docs/02-wazuh-server.md)
- [03 - Windows victim](docs/03-windows-victim.md)
- [04 - Troubleshooting log](docs/04-troubleshooting-log.md)

## Lessons so far
- Vendor docs change fast. Wazuh released version 5.0.0 while I was building this, and some steps I'd read for 4.x no longer applied, so I check the live docs for every command.
- An undersized VM is workable for a learning lab if you accept slower installs and watch disk space.
- Time matters in a SIEM. My Wazuh server's clock had drifted about 20 hours behind, which made recent searches look empty until I found the mismatch between event time and ingest time and fixed the time sync.
- Wazuh 5.0 stores events as structured fields, so searching for a plain word like "Sysmon" is less useful than filtering on fields like `event.dataset`.

## Safety
The lab runs on a host-only network, isolated from my home network. Credentials, ISOs, and VM disk files are never committed to this repo.
