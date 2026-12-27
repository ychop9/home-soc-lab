# 02 - Wazuh Server

## Goal
Build the SIEM at the center of the lab: an Ubuntu Server VM running Wazuh (manager, indexer, and dashboard), reachable only on the isolated host-only network.

## Environment

| Item | Value |
|---|---|
| OS | Ubuntu Server 24.04 LTS |
| Wazuh version | 5.0.0 (all-in-one install) |
| vCPU / RAM / Disk | 2 / 6 GB / 60 GB |
| IP address | 192.168.56.10 (host-only, static) |

## Steps

### 1. Create the VM
In VirtualBox I created a VM named `wazuh-server` from the Ubuntu Server 24.04 LTS ISO, with 6 GB of RAM, 2 vCPUs, and a 60 GB disk. I ticked **Skip Unattended Installation** so I could choose the network and storage settings myself and avoid default credentials.

These specs are below Wazuh's recommended 4 vCPU / 8 GB / 120 GB for 1-25 agents, because my host only has 2 physical cores. The tradeoffs are in [01 - Host and network](01-host-and-network.md).

### 2. Configure network adapters
- **Adapter 1:** NAT, for internet access during installation.
- **Adapter 2:** Host-only, on the `192.168.56.0/24` lab network.

### 3. Install Ubuntu Server
- I chose the standard **Ubuntu Server** install, not the minimized one.
- On the network screen I left the NAT adapter on DHCP and set the host-only adapter to a manual address: `192.168.56.10/24`, with no gateway or DNS. A fixed address means agents can always find the server.
- On the storage screen, the default layout gave the root volume only about 29 GB of the 58 GB volume group and left the rest unused. I extended the logical volume to use the full space, because Wazuh stores a lot of data.
- I created a normal user with a throwaway password, and I updated the system with `sudo apt update && sudo apt upgrade -y`.

### 4. Install Wazuh
I used the command from Wazuh's current quickstart page, which installs version 5.0.0:

```
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

My first attempt failed because of two typos in the command (`productions` instead of `production`, and `-s0` with a zero instead of `-sO`). The details are in the [troubleshooting log](04-troubleshooting-log.md).

### 5. Access the dashboard
I browsed to `https://192.168.56.10` from the Windows host. Chrome showed "Your connection is not private" because Wazuh uses a self-signed certificate. That is expected in a lab, so I accepted it and continued, because I typed the address myself and the server is on an isolated network.

The VirtualBox console can't copy text out, so I connected over SSH from PowerShell. I found the generated `admin` password in the credentials file that Wazuh's documentation describes for the indexer node (`/etc/wazuh-indexer/export/credentials.env`). The password is not stored anywhere in this repo.

## Verification
- I can log in to the dashboard at `https://192.168.56.10`.
- With no agents enrolled, the Agents page was empty. In Wazuh 5.0 the manager no longer appears as its own agent (the old agent 000), so an empty list is expected.
- After the Windows agent enrolled, the server received its events. See [03 - Windows victim](03-windows-victim.md).

## Screenshots

![Wazuh dashbaord certificate warning](C:\Users\ychop\home-soc-lab\screenshots\Wazuh dashboard certificate warning.PNG)

![Wazuh dashboard home](C:\Users\ychop\home-soc-lab\screenshots\wazuh dashaboard.PNG)
*The dashboard after first login.*


## What I learned
- Vendor docs change quickly. The quickstart moved from 4.x to 5.0.0 while I was building, so I used the live page and verified each command.
- Fixed addresses on the host-only network keep agents from losing the server.
- Self-signed certificate warnings are normal in a lab, but you should know why you're accepting one.

## Next
Build the Windows 11 endpoint, install Sysmon and the Wazuh agent, and confirm events reach the server: [03 - Windows victim](03-windows-victim.md).