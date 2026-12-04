# UpDive SIEM Agent Deployment: Lab Write-up

**Date:** 2026-12-04
**Made by:** Asiljon
**Goal:** Install UpDive SIEM agents on one Windows Server 2022 VM and one Ubuntu Server VM so that their logs are collected by the UpDive SIEM.
**Status:** Agents are installed, enrolled and shipping data. Final log-search verification (Step 6) and alert tuning are still open.

> Secrets note: the enrollment tokens used in this lab are deliberately **not** reproduced here. They appear as `enr_XXXXXXXX...`.

---

## 1. Environment

| Role | Hostname | IP | OS |
|---|---|---|---|
| UpDive SIEM server | – | 192.168.24.12 | – |
| Admin workstation (holds installers) | – | – | Windows 11 VM |
| Windows target | `agent-windows` | 192.168.211.30 /24, GW 192.168.211.2 | Windows Server 2022 |
| Linux target | `agent` | 192.168.211.20 /24 (interface `ens32`) | Ubuntu Server |

All VMs are on the same virtual network. The targets (192.168.211.0/24) reach the SIEM (192.168.24.12) through a router.

### Installer files (on the Windows 11 VM, `C:\Users\johna\Downloads`)

| File | Size | Used for |
|---|---|---|
| `updive-agent_2.2.1_amd64.deb` | ~188 MB | Ubuntu / Debian |
| `UpDive-Agent-x64.msi` | ~241 MB | Windows |
| `updive-agent-2.2.1-1.x86_64.rpm` | ~128 MB | RHEL family. **Not used** (no RPM-based host in this lab) |

### Ports used by UpDive (discovered during the lab)

| Port | Purpose | Used by |
|---|---|---|
| 8008/tcp | Enrollment API + control channel (`ws://.../ws/agents`) | `updive-helper` / `UpDive-helper-agent` |
| 5045/tcp | Logstash input | Winlogbeat (Windows), Auditbeat (Linux) |
| 5046/tcp | Logstash input | Filebeat (Linux) |

**Lesson:** a working connection on port 8008 only proves the agent can talk to the management server. Logs travel separately, through Beats to Logstash on 5045/5046, so those ports must be checked too.

---

## 2. What the agent actually is

The service names and log files show that the UpDive agent is **a management "helper" process wrapped around Elastic Beats** (Beats version 9.3.0):

| Linux service | Windows service | Function | Default state |
|---|---|---|---|
| `updive-helper` | `UpDive-helper-agent` | Enrollment, control channel, manages the Beats | Running (auto) |
| `updive-filebeat` | `UpDive-file` | Log files / syslog | Linux: running. Windows: stopped (Manual) |
| `updive-auditbeat` | `UpDive-audit` | Kernel audit / file integrity (FIM) | Linux: running. Windows: stopped (Manual) |
| – | `UpDive-winlog` | Windows Event Logs (Winlogbeat) | Running (auto) |
| (config written, not enabled) | `UpDive-heartbeat` | Uptime checks | Stopped (Manual) |
| (config written, not enabled) | `UpDive-metric` | Metrics | Stopped (Manual) |

Beats that are not enabled by default are set to *Manual* on Windows. The helper starts them when the server tells it to (the **Config rollouts** tab in the SIEM). So stopped services here are by design, not a fault.

---

## 3. Step-by-step procedure

### Step 0: Create an enrollment token in the SIEM

1. In the SIEM: **Agents → Enrollment tokens → Create token**.
2. A first token (`ubuntu-agent-test`) was created, then revoked. A second token, **`comparison test`** (unlimited uses, `0 / ∞`), was used for both servers. One token works for every OS.
3. The token is shown **only once**. Before closing the dialog:
   - Clicked **Download** to save `updive-enroll.conf`. Its contents:
     ```
     UPDIVE_URL=http://192.168.24.12:8008
     UPDIVE_ENROLL_TOKEN=enr_XXXXXXXXXXXXXXXX
     ```
   - Copied the token itself into Notepad temporarily (not saved).
   - Reviewed the **Windows**, **Linux (deb)** and **Linux (rpm)** command tabs.
4. Checked with File Explorer (*View → Show → File name extensions*) that the download was named exactly `updive-enroll.conf`, with no `.txt` or ` (1)` added.

**Two mismatches between the dashboard's commands and the actual files:**
- The Linux command expects `updive-agent.deb`, but the file is `updive-agent_2.2.1_amd64.deb`.
- The Windows command expects `UpDive.msi`, but the file is `UpDive-Agent-x64.msi`.

Both were handled by renaming the files (see below).

### Step 1: Check network reachability from each target

**Windows Server (PowerShell):**
```powershell
ipconfig                                       # 192.168.211.30
Test-NetConnection 192.168.24.12 -Port 8008   # TcpTestSucceeded : True
```

**Ubuntu:**
```bash
ip -4 addr                     # 192.168.211.20 on ens32
nc -vz 192.168.24.12 8008      # succeeded
```

Result: both targets reach the SIEM management port.

### Step 2: Copy the Linux installer to Ubuntu (from the Windows 11 VM)

The OpenSSH server was already running on Ubuntu (install it with `sudo apt install -y openssh-server && sudo systemctl enable --now ssh` if it isn't).

From PowerShell on the Windows 11 VM. This copies and renames the file in one step to match the dashboard command:
```powershell
cd $HOME\Downloads
scp .\updive-agent_2.2.1_amd64.deb agent@192.168.211.20:/tmp/updive-agent.deb
```
- Accepted the host key (ED25519) on first connection.
- Transfer: 188 MB at ~131 MB/s.

Checked on Ubuntu:
```bash
cd /tmp && ls -lh updive-agent.deb    # 189M
```

### Step 3: Copy the Windows installer to Windows Server

1. RDP'd from the Windows 11 VM (`mstsc`) to 192.168.211.30 as Administrator.
2. Created `C:\Temp` on the server.
3. Copied `UpDive-Agent-x64.msi` and `updive-enroll.conf` on Windows 11 and pasted them into `C:\Temp` through the RDP clipboard.
4. Renamed the MSI to **`UpDive.msi`** so the installer finds the conf file it expects next to it.

Checked:
```powershell
cd C:\Temp; dir     # updive-enroll.conf (102 bytes), UpDive.msi (253,034,496 bytes)
```

(Fallback if RDP clipboard sharing is disabled:
`Copy-Item .\UpDive-Agent-x64.msi, .\updive-enroll.conf "\\SERVER-IP\C$\Temp\" -Credential (Get-Credential)`)

### Step 4: Install and enroll on Ubuntu

Ran the dashboard's **Linux (deb)** command from `/tmp`:
```bash
read -rs -p 'Enrollment token: ' T; echo
printf 'UPDIVE_URL=http://192.168.24.12:8008\nUPDIVE_ENROLL_TOKEN=%s\n' "$T" | sudo install -D -m 0600 /dev/stdin /etc/updive/updive-enroll.conf; unset T
sudo dpkg -i updive-agent.deb
```
- The token was pasted at the `Enrollment token:` prompt. Nothing is shown while typing (`-s`), which is intended.
- The command writes the conf file readable by root only (`0600`), so the token never appears in shell history.

Installer output (in Uzbek), translated:
- Pre-install preparation completed
- Folders and permissions ready
- Settings written to **`/etc/updive/enroll.conf`** (URL + token "provided")
- `updive-helper` started
- **Agent connected to server (agent_id: 5)**
- Re-configure later with: `sudo /opt/updive/configure-updive.sh --url URL --enroll-token-file -`
- Status: `/opt/updive/configure-updive.sh --status`

Note: `/etc/updive/updive-enroll.conf` no longer exists after installation. The installer moves the settings into `/etc/updive/enroll.conf`. This is expected.

Checks:
```bash
systemctl list-units | grep -i updive
#   updive-auditbeat.service  loaded active running
#   updive-filebeat.service   loaded active running
#   updive-helper.service     loaded active running

sudo journalctl -u updive-helper -n 50
cat /var/lib/updive/status.json   # "phase": "connected", "agent_id": 5
```

Key lines from the helper log:
```
UpDive agent 2.2.1 starting (protocol v2)
Enrolling with http://192.168.24.12:8008 (token from enroll.conf ...)
WARNING: UPDIVE_URL uses plain http: the enrollment token and agent credential travel unencrypted
Outbound IP selected: 192.168.211.20
Enrolled: agent_id=5 (new record: true), control channel ws://192.168.24.12:8008/ws/agents
Default auditbeat/filebeat/heartbeat/metricbeat config written (logstash 192.168.24.12)
Enabling default beat filebeat
Enabling default beat auditbeat
WARNING: the control channel uses plain ws:// - the agent credential is not encrypted in transit
Control channel connected
desired_state v0: applied
```

### Step 5: Install and enroll on Windows Server

In **PowerShell as Administrator**:
```powershell
cd C:\Temp
$p = Start-Process msiexec.exe -ArgumentList '/i "C:\Temp\UpDive.msi" /qn /l*v "C:\Temp\updive-install.log"' -Wait -PassThru
$p.ExitCode        # 0 = success
Get-Service UpDive-* | Select-Object Name, Status, StartType
```
`Start-Process -Wait` is used because a plain `msiexec` call in PowerShell returns immediately, so you can't see whether the install succeeded.

Result: exit code **0**.

| Service | Status | StartType |
|---|---|---|
| UpDive-audit | Stopped | Manual |
| UpDive-file | Stopped | Manual |
| UpDive-heartbeat | Stopped | Manual |
| UpDive-helper-agent | Running | Automatic |
| UpDive-metric | Stopped | Manual |
| UpDive-winlog | Running | Automatic |

### Step 5b: Agents appear in the dashboard

**Agents → Agents** showed both, Online, version 2.2.1:

| Name | Internal IP | MAC | OS |
|---|---|---|---|
| agent-windows | 192.168.211.30 | 00:0c:29:78:51:9f | Windows |
| agent | 192.168.211.20 | 00:0c:29:c5:74:83 | Linux |

### Step 5c: Check the data path (Beats → Logstash)

"Online" only shows the control channel is working. The data path was checked separately.

**Windows.** Winlogbeat log at `C:\ProgramData\UpDiver\logs\winlogbeat.log-20261204.ndjson` (note: "UpDive**r**"):
```powershell
$logs = Get-ChildItem 'C:\Program Files\UpDive*','C:\ProgramData\UpDive*' -Recurse -Include 'winlogbeat*.ndjson','winlogbeat*.log' -ErrorAction SilentlyContinue
$logs | Select-String -Pattern 'established|refused|timeout|error' | Select-Object -Last 20
```
- `Connection to ... tcp://192.168.24.12:5045 ... established`
- Monitoring: `acked:1, failed:1, retry:1` (the failed send was retried and acknowledged).

**Ubuntu.** The Beats log to files, not to journald. Found the paths with:
```bash
systemctl cat updive-filebeat  | grep -i exec
systemctl cat updive-auditbeat | grep -i exec
```
| Beat | Config | Logs |
|---|---|---|
| Filebeat | `/etc/updive/filebeat.yml` | `/var/log/updiver/filebeat.log-YYYYMMDD.ndjson` |
| Auditbeat | `/etc/updive/auditbeat.yml` | `/var/log/updiver/auditbeat.log-YYYYMMDD.ndjson` |

```bash
sudo grep -A3 'output.logstash' /etc/updive/filebeat.yml /etc/updive/auditbeat.yml
#   filebeat.yml  -> hosts: ["192.168.24.12:5046"]
#   auditbeat.yml -> hosts: ["192.168.24.12:5045"]
nc -vz 192.168.24.12 5045      # succeeded
sudo grep -hE 'established|refused|timeout|Failed to publish' /var/log/updiver/filebeat.log-20261204.ndjson  | tail -5
sudo grep -hE 'established|refused|timeout|Failed to publish' /var/log/updiver/auditbeat.log-20261204.ndjson | tail -5
sudo grep -ho '"output":{"events":{[^}]*}' /var/log/updiver/filebeat.log-20261204.ndjson  | tail -3
sudo grep -ho '"output":{"events":{[^}]*}' /var/log/updiver/auditbeat.log-20261204.ndjson | tail -3
```
- Filebeat: `established` on :5046. Acked counts 5 (2 failed, then retried), then 3/3, then 9/9.
- Auditbeat: `established` on :5045. Acked 16/16, 21/21, 16/16, no failures.

**Recurring errors (harmless):**
`Failed to publish events ... connection reset by peer` (Linux) or `wsasend: An existing connection was forcibly closed by the remote host` (Windows), every 2–4 minutes, each followed straight away by `established` again.
Cause (likely): the Logstash Beats input closes idle connections (`client_inactivity_timeout`, 60 s by default). On a quiet host, the next send fails, the Beat reconnects and resends, and the event is acknowledged. Nothing is lost. Optional fix on the SIEM side: raise `client_inactivity_timeout`.

**Other harmless warning:** Winlogbeat `Event metadata not found` for the *Windows Error Reporting* provider. The event is still sent, just without its formatted message text.

### Step 5d: Clean up secrets

```bash
# Ubuntu: /tmp/updive-enroll.conf was owned by another user, so sudo was needed
sudo rm /tmp/updive-enroll.conf
ls /tmp/          # confirmed: no updive files left (the .deb was already gone)
```
Still to do:
- [ ] Delete `C:\Temp\updive-enroll.conf` on the Windows Server.
- [ ] `Select-String C:\Temp\updive-install.log -Pattern 'enr_'`. Delete the log if it contains the token.
- [ ] Delete `updive-enroll.conf` from Downloads on the Windows 11 VM.
- [ ] **Revoke the `comparison test` token** (unlimited uses, and it was exposed in screenshots), then check that both agents stay Online.

### Step 6: End-to-end check (in progress)

1. Test event sent on Ubuntu: `logger UPDIVE-TEST-UBUNTU`.
2. **Alerts** page (today): **2,061 alerts**, from both hosts:
   - `agent` (Linux): *Access: SSH Session Login — user_start Event* (Low), *Agent Info: Successful Network Login with Source Address* (Low). These match our own SSH/scp sessions, which shows real activity is detected.
   - `agent-windows`: *Agent FIM: Windows FIM Error — File Locked by Another Process (Possible Ransomware)* (**Critical**), many of them.

Still to do:
- [ ] Search **Discover** (not Alerts) for `UPDIVE-TEST-UBUNTU`. A plain log line matches no detection rule, so it only shows up in the raw log search.
- [ ] Windows test: lock the server and enter a wrong password once, then search Discover for **event 4625** from `agent-windows`.
- [ ] Check that timestamps show local time (+05:00), not UTC.

---

## 4. Problems found and how they were handled

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Dashboard commands reference `updive-agent.deb` / `UpDive.msi` | Generic filenames in the UI | Renamed the files (with `scp` on Linux, `Rename-Item` on Windows) |
| 2 | `cat /etc/updive/updive-enroll.conf` → No such file | Installer moves the settings into `/etc/updive/enroll.conf` | Expected, no action |
| 3 | `journalctl -u <service-name>` → bash error | Placeholder copied literally; `<` is a shell redirect | Use the real name: `updive-helper` |
| 4 | 4 of 6 Windows services stopped | Beats are Manual and controlled by the helper/server config | By design |
| 5 | `nc` to 5044 refused | Wrong port assumed (Logstash default) | Real ports are 5045/5046, read from the Beat configs and logs |
| 6 | Empty `journalctl` output for the Beats | Beats log to files in `/var/log/updiver/` | Read the ndjson files |
| 7 | Periodic "connection reset / forcibly closed" | Logstash idle timeout | Harmless. Optionally raise `client_inactivity_timeout` |
| 8 | `rm /tmp/updive-enroll.conf` → Operation not permitted | Sticky-bit `/tmp`, file owned by another user | `sudo rm` |

---

## 5. Open issues and risks

1. **Plain HTTP/WS transport.** The agent itself warns that the enrollment token, the agent credential and the control channel are unencrypted. Acceptable in a lab, but switch to HTTPS/WSS (and TLS on the Logstash inputs) before production.
2. **Alert volume.** 2,061 alerts from two idle VMs in one day is too many to review. Next: check **Summary by Rule**, and review a sample FIM alert's file path. Locked system files (pagefile, registry hives, `.evtx`, the agent's own logs) are likely false positives → exclude them or lower the severity. Files in user folders or with unusual new extensions should be investigated, not excluded.
3. **Unexplained FIM source on Windows.** `UpDive-audit` was *Stopped* right after install, but Windows FIM alerts are arriving. Check whether it was started remotely (Config rollouts) by running `Get-Service UpDive-*` again.
4. **Windows audit policy.** Windows logs little by default. To get useful detections, enable advanced audit policy (Logon/Logoff, Account Management, Policy Change, Privilege Use), process creation 4688 with command line, and PowerShell Script Block Logging. Consider Sysmon.
5. **auditd conflict on Ubuntu.** Auditbeat takes over the kernel audit system (its service file runs `delete-auditd-rules` on stop). Do not install the `auditd` package alongside it.
6. **Token hygiene.** Revoke `comparison test`. Use limited-use tokens for future enrollments.

---

## 6. Quick reference

**Ubuntu**
```bash
systemctl status updive-helper updive-filebeat updive-auditbeat
sudo journalctl -u updive-helper -n 50
cat /var/lib/updive/status.json
sudo /opt/updive/configure-updive.sh --status
ls /var/log/updiver/
sudo grep -A3 'output.logstash' /etc/updive/*.yml
```

**Windows Server**
```powershell
Get-Service UpDive-* | Select-Object Name, Status, StartType
Get-ChildItem C:\ProgramData\UpDiver\logs
Select-String C:\ProgramData\UpDiver\logs\winlogbeat*.ndjson -Pattern 'established|error' | Select-Object -Last 10
Test-NetConnection 192.168.24.12 -Port 8008
Test-NetConnection 192.168.24.12 -Port 5045
```
