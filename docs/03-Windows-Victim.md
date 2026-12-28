# 03 - Windows Victim

## Goal
Build a monitored Windows 11 endpoint: install Sysmon for detailed telemetry, enroll a Wazuh agent, and confirm that Sysmon events reach the SIEM.

## Environment

| Item | Value |
|---|---|
| OS | Windows 11 Enterprise (90-day evaluation) |
| vCPU / RAM / Disk | 2 / 4 GB / 64 GB |
| Hostname | DESKTOP-NLGN39B |
| Host-only IP | 192.168.56.20 |
| Sysmon | v15.31 with SwiftOnSecurity's `sysmon-config` |
| Wazuh agent | v5.0.0, name `windows-victim`, agent ID 001 |
| Evaluation installed on | 12/23/2026 (expires about 90 days later) |

## Steps

### 1. Create the VM
I created `windows-victim` in VirtualBox from the Windows 11 Enterprise evaluation ISO (the regular Enterprise edition, not LTSC) from Microsoft's Evaluation Center, using type Windows 11 (64-bit), 4 GB RAM, 2 vCPUs, and a 64 GB disk. I ticked **Skip Unattended Installation** and confirmed EFI and TPM 2.0 were enabled, because Windows 11 checks for them.

### 2. Configure network adapters
- **Adapter 1:** NAT, for installing Windows and downloading tools. The VM got `10.0.2.15`.
- **Adapter 2:** Host-only, on the lab network `192.168.56.0/24`. It got `192.168.56.[CONFIRM]`.

### 3. Install Windows
I installed Windows 11 Enterprise with a custom install and created a local account with a throwaway password, not a personal Microsoft account.

### 4. Guest Additions and clipboard
I installed VirtualBox Guest Additions for a usable screen and mouse. The "Insert Guest Additions CD image" showed nothing at first, so I had to go into the File Explorer and execute the VBoxWindowsAdditions.exe file. I set the shared clipboard to bidirectional, so I can paste commands in and out for troubleshooting.

### 5. Verify connectivity
`ipconfig` shows both addresses, and `ping 192.168.56.10` gets replies from the Wazuh server.

### 6. Install Sysmon
Sysmon generates detailed Windows telemetry (process creation, network connections, file and registry changes) that the default Windows logs don't capture.

1. In the VM, I downloaded Sysmon from Microsoft's Sysinternals page and the community config `sysmonconfig-export.xml` from GitHub (the Raw file), and extracted everything into `C:\Tools`.
2. From an **Administrator** PowerShell:
   ```
   cd C:\Tools
   .\Sysmon64.exe -accepteula -i sysmonconfig-export.xml
   ```
3. Verified with `Get-Service Sysmon64` (Running) and by checking Event Viewer under Applications and Services Logs > Microsoft > Windows > Sysmon > Operational.

Two errors along the way are in the [troubleshooting log](Troubleshooting-Log.md): a wrong config filename, and running the installer without administrator rights.

### 7. Install and enroll the Wazuh agent
Wazuh 5.0 enrolls agents with a token, so I used the dashboard's **Deploy new agent** generator, not an older tutorial command. I opened the dashboard in the VM's browser at `https://192.168.56.10`, chose Windows, entered the server address and the name `windows-victim`, and ran the generated command in an Administrator PowerShell. The installer doesn't start the agent, so I started the Wazuh service afterward, following the given Wazuh directions. The agent showed as **active** on the Agents page.

### 8. Forward Sysmon logs to Wazuh
By default the agent only collects the Application, Security, and System channels. I made a backup copy of `C:\Program Files (x86)\ossec-agent\ossec.conf`, then added this block inside `<ossec_config>`:

```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

I restarted the agent with `Restart-Service -Name wazuh`. The agent log (`ossec.log`) then showed it analyzing the event log `Microsoft-Windows-Sysmon/Operational`, with no errors.

## Verification
- `Get-Service Sysmon64` shows Running, and Event Viewer's Sysmon log has events.
- The agent shows **active** in the dashboard.
- In Discover, the query `event.dataset : "sysmon"` returns Sysmon events from `windows-victim`.
- The events are decoded into structured fields. For example, a process-creation event (Event ID 1, `message: Process Create`) for `taskhostw.exe` shows `process.executable`, `process.command_line`, `process.parent.*`, hashes, and user, and the decoder list includes `windows-sysmon`.

## Screenshots

![Sysmon running](../screenshots/sysmon-running.png)
*The Sysmon service running*

![Agent active](../screenshots/windows-victim-agent-active.png)
*`windows-victim` active in the Wazuh dashboard.*

![Sysmon events in Wazuh](../screenshots/sysmon-event-in-wazuh.png)
*Sysmon events in Discover, filtered with `event.dataset : "sysmon"`.*

## What I learned
- Sysmon and the Wazuh agent do different jobs: Sysmon creates the detailed logs, and the agent ships them to the server.
- The agent only collects the default Windows channels until you add a `localfile` block for Sysmon.
- Wazuh 5.0 stores events as structured fields, so filtering on `event.dataset` is more reliable than a plain-text search.
- Event time and ingest time can differ. The server clock was about 20 hours behind, which made recent searches look empty (details in the [troubleshooting log](Troubleshooting-Log.md)).
- Evaluation Windows expires after 90 days, so the VM is disposable and snapshots matter.

## Next
Install Atomic Red Team in this VM (with a Defender exclusion scoped to this lab VM only), run a first technique, and look for it in Wazuh.