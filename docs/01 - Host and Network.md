# 01 - Host and Network

## Goal
Prepare the laptop and design an isolated network, so the lab VMs can talk to each other but attack simulations can't reach my home network.

## Host

| Item | Value |
|---|---|
| Laptop | HP, dedicated to this lab |
| OS | Windows 10 |
| CPU (cores / threads) | 2 cores / 4 logical processors |
| RAM | 15.9 GB |
| Hypervisor + version | VirtualBox 7.2.24 |
| Virtualization enabled? | Yes |

I checked that virtualization was enabled in Task Manager before creating any VMs. VirtualBox can't run 64-bit guests without it. Windows 10 as a host is fine because the guests run their own operating systems. Windows 10 no longer gets regular security updates, so I keep the laptop off my personal accounts and isolate the lab network.

## Sizing decision
Wazuh's quickstart lists recommended hardware for an all-in-one server (1-25 agents), and my host can't match it.

| | Wazuh recommended | My Wazuh VM |
|---|---|---|
| vCPU | 4 | 2 |
| RAM | 8 GB | 6 GB |
| Storage | 120 GB (about 90 days of data) | 60 GB |

**Reasoning:** the host has only 2 physical cores and about 16 GB of RAM. Windows 10 uses several GB itself, and the Windows 11 VM runs alongside Wazuh, so the budget is roughly:

| Component | RAM |
|---|---|
| Windows 10 host (VMs off) | about 6.5 GB in use of 15.9 GB |
| Wazuh VM | 6 GB |
| Windows 11 VM | 4 GB |

VirtualBox also warned that I had assigned more vCPUs than the host has physical cores, so I reduced the Wazuh VM to 2.

**Tradeoffs and mitigations:**
- The Wazuh install and dashboard are slower than the vendor's estimates.
- Disk could fill over time with 60 GB, so I check `df -h /` periodically and can grow the virtual disk later.
- I don't run Kali at the same time as the other two VMs.

## Network design
- **Host-only network:** `192.168.56.0/24`, with the host at `192.168.56.1`. Every lab VM attaches to it, so they can reach each other and the host, but not my home LAN.
- **NAT adapters:** both VMs also have a NAT adapter, used only for downloads and updates (installing Wazuh, Sysmon, and the agent installer). Once tools are installed, NAT can be disabled so a VM only reaches the lab network.
- **No bridged adapters:** the lab will run attack simulations, so nothing in it should be reachable from my home network.
- **Fixed addresses:** the Wazuh server uses `192.168.56.10`, so agents always know where to connect. The Windows VM uses `192.168.56.

## Verification
- `ip a` on the Wazuh VM shows a NAT address and `192.168.56.10`.
- The Wazuh dashboard loads from the host at `https://192.168.56.10`.
- From the Windows VM, `ping 192.168.56.10` gets replies.
- The Windows agent enrolled and shows as active in the dashboard.

## Screenshots

![Windows VM connectivity](C:\Users\ychop\home-soc-lab\screenshots\windows connectivity.PNG)
*`ipconfig` and a successful ping to the Wazuh server.*

## What I learned
- Physical cores and logical processors are different, and VirtualBox warns when you assign more vCPUs than physical cores.
- Host-only networking is the safe default for a lab that will run attack tools.
- Check the vendor's current hardware recommendations and decide on purpose where to go below them, and write down the tradeoffs.