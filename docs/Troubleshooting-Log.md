# 04 - Troubleshooting Log

Problems I hit while building the lab, in the order they happened. Each entry has the symptom, the cause, and the fix.

| # | Problem | Area |
|---|---|---|
| 1 | VirtualBox vCPU warning | Host sizing |
| 2 | Ubuntu used only half the disk for `/` | Wazuh server |
| 3 | Install script: "Access Denied" then "No such file" | Wazuh install |
| 4 | Optional repo-disable command failed | Wazuh install |
| 5 | Admin password not in the install folder | Wazuh credentials |
| 6 | Guest Additions menu item did nothing | Windows VM |
| 7 | Sysmon: "failed to compile configuration" | Sysmon |
| 8 | Sysmon: "requires administrator privileges" | Sysmon |
| 9 | Discover: no Sysmon results, and the server clock was behind | Wazuh / time sync |
| 10 | Instructions were for an older Wazuh version | Documentation |

---

## 1. VirtualBox vCPU warning

**Symptom:**
VirtualBox warned: "More virtual CPUs are assigned to the virtual machine than the number of physical CPUs on the host system (2)."

**Cause:**
My laptop has 2 physical cores (4 logical processors), and VirtualBox compares vCPUs to physical cores. I had planned 4 vCPUs to match Wazuh's recommendation.

**Fix:**
I reduced the Wazuh VM to 2 vCPUs and accepted a slower install and dashboard.

---

## 2. Ubuntu used only half the disk for `/`

**Symptom:**
On the installer's storage screen, `/` was about 29 GB even though the disk was 60 GB, with about 29 GB shown as free space.

**Cause:**
Ubuntu's default LVM layout doesn't allocate the whole volume group to the root logical volume.

**Fix:**
I edited the `ubuntu-lv` logical volume in the installer and set it to the maximum size.

---

## 3. Install script: "Access Denied" then "No such file or directory"

**Symptom:**
```
<Error><Code>AccessDenied</Code><Message>Access Denied</Message></Error>
bash: ./wazuh-install-5.0.0.sh: No such file or directory
```

**Cause:**
Two typos in my command. I wrote `productions` instead of `production` in the URL, so the server had no file at that address. I also typed `-s0` (zero) instead of `-sO` (capital letter O), so curl printed the error to the screen instead of saving a file, and bash then had nothing to run.

**Fix:**
I copied the command from Wazuh's quickstart page instead of retyping it, and the install ran.

---

## 4. Optional repo-disable command failed

**Symptom:**
```
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sed: can't read ...: No such file or directory
```

**Cause:**
That step came from older 4.x-era instructions. The file didn't exist on my 5.0 install, and the step isn't part of the current quickstart.

**Fix:**
I skipped it. It was an optional precaution against accidental package upgrades, and I can get the same protection by not running `apt upgrade` on the server.

---

## 5. Admin password not in the install folder

**Symptom:**
After the install, `ls` in my home folder showed only the installer script and a YAML config file. The `.tar` file of generated passwords that older guides describe wasn't there, so I couldn't find the `admin` password.

**Cause:**
Wazuh 5.0 doesn't leave the generated-passwords archive in the install folder the way 4.x guides describe. It stores the credentials in a file under the indexer's configuration directory instead.

**Fix:**
Wazuh's 5.0 documentation lists the indexer's admin password in `/etc/wazuh-indexer/export/credentials.env`. I connected over SSH, read that file with `sudo cat`, and copied only the admin value into the login page. I never stored the password in the repo or in a screenshot.

---

## 6. Guest Additions menu item did nothing

**Symptom:**
Choosing Devices > Insert Guest Additions CD image appeared to do nothing.

**Cause:**
The CD was mounted silently and was in This PC.

**Fix:**
I went into the CD location inside This PC and ran the VBoxWindowsAdditions.exe file.

---

## 7. Sysmon: "failed to compile configuration"

**Symptom:**
```
Error: failed to compile configuration
Caused by: I/O error: The system cannot find the file specified. (os error 2)
```

**Cause:**
The config file was named `sysmonconfig-export.xml`, but I had typed `sysmonconfig.xml`.

**Fix:**
I ran `dir C:\Tools` to see the real filename and used it in the command. Sysmon then reported "Configuration file validated."

---

## 8. Sysmon: "requires administrator privileges"

**Symptom:**
```
ERROR this operation requires administrator privileges.
Run this command from an elevated (Administrator) command prompt.
```

**Cause:**
Installing Sysmon loads a driver and a service, and my PowerShell window wasn't elevated.

**Fix:**
I reopened PowerShell with Run as administrator (the title bar says "Administrator:") and reran the command.

---

## 9. Discover: no Sysmon results, and the server clock was behind

**Symptom:**
Searching "Sysmon" returned nothing, and short time ranges such as the last 15 minutes returned no new events. Inspecting an event, its `@timestamp` was about 20 hours earlier than its `event.start`. `timedatectl` on the server said `System clock synchronized: no`.

**Cause:**
Two separate things:
1. Wazuh 5.0 stores events as structured fields, so a plain-text search for "Sysmon" didn't match. The reliable filter is `event.dataset : "sysmon"`. I confirmed the pipeline in the agent log (it was analyzing `Microsoft-Windows-Sysmon/Operational`) and in the event's decoder list, which included `windows-sysmon`.
2. The Wazuh server's clock was about 20 hours behind the Windows VM, so ingest time and event time didn't line up.

**Fix:**
I filtered on `event.dataset : "sysmon"`. For the clock, restarting `systemd-timesyncd` failed with "Unit not found", so I installed chrony until `timedatectl` showed `System clock synchronized: yes`.

---

## 10. Instructions were for an older Wazuh version

**Symptom:**
Commands I had planned from 4.x-era guidance didn't match what the live quickstart showed.

**Cause:**
Wazuh released 5.0.0 on 15 December 2026, while I was building the lab, and some guides still described 4.x (for example password handling and agent enrollment, which now uses a token).

**Fix:**
I used the current Wazuh documentation for the installer, enrollment, and log collection, and checked it again when something didn't match.