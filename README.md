# Home SOC Lab

This is a virtualized Security Operations Center lab built in VirtualBox on a dedicated laptop, running a Wazuh SIEM and a Windows 11 endpoint with Sysmon. I use it to simulate attacks, write detections mapped to MITRE ATT&CK, and investigate the resulting alerts, to build hands-on detection engineering and log analysis skills.

**Status: In progress**
So far, I have built a working Wazuh server. I am currently working on adding the Windows endpoint with Sysmon next so I can actually simulate attacks. - 12/25/2026

## Goals
1. Build an isolated SOC lab. A Wazuh SIEM plus a Windows 11 endpoint with a Sysmon, on a host only network with the logs flowing into the dashboard.
2. Write and test 10 detections mapped to MITRE ATT&CK. Simulate each technique with Atomic Red Team, then confirm the detection fires and note false positives. Write the logic as both Wazuh and Sigma rules.
3. Document three investigations. Write short incident style reports covering things like what happened, which logs show it, and how it was detected. Also will be adding a setup and troubleshooting record that someone else could follow.

## Architecture
<!-- Show the host, each VM, and how they connect. A simple text diagram or a table is fine.
     Questions: What's the host? Which VMs exist or are planned? What network are they on?
     Which VM has internet access, and why? -->

| VM | Role | vCPU | RAM | Disk | Status |
|---|---|---|---|---|---|
| | | | | | |

## Progress
<!-- Tick items as you finish them: change [ ] to [x] -->
- [ ] Host prepared
- [ ] Isolated network
- [ ] Wazuh server installed
- [ ] Snapshot taken
- [ ] Windows victim VM
- [ ] Sysmon + Wazuh agent
- [ ] Atomic Red Team tests
- [ ] 8-10 ATT&CK-mapped detections
- [ ] Investigation write-ups

## Docs
- [01 - Host and network](docs/01-host-and-network.md)
- [02 - Wazuh server](docs/02-wazuh-server.md)
- [04 - Troubleshooting log](docs/04-troubleshooting-log.md)

## Lessons so far
<!-- 2-3 bullets in your own words. What surprised you? What would you tell someone starting this? -->
-
-

## Safety
<!-- How is the lab isolated? What do you never commit to this repo? -->
