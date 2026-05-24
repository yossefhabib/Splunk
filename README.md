# Splunk SIEM Deployment – JuiceBox Home Lab

## Overview

This project documents the deployment of Splunk Enterprise as a SIEM within the JuiceBox Active Directory home lab environment. The setup includes a centralized Splunk server running on Ubuntu, a Universal Forwarder on a Windows 11 target machine, Sysmon for enhanced endpoint telemetry, and full log forwarding from both the target PC and the AD server.

**Environment:**
- Hypervisor: Hyper-V
- SIEM Server: Ubuntu (Splunk Enterprise)
- Endpoints: Windows 11 Target PC, Windows Server 2022 AD Server
- Network: Internal isolated switch (192.168.100.0/24) + Default Switch (NAT) for internet access

---

## Architecture


<img width="624" height="774" alt="Picture2" src="https://github.com/user-attachments/assets/2d4e75d5-dfb9-465a-90db-1d4af276a238" />


---

## Step 1: Connect Ubuntu Server to the Internet

The Ubuntu Splunk VM originally sat on the internal isolated switch. To download Splunk, a second network adapter was added using Hyper-V's Default Switch (NAT), allowing internet access while preserving the static internal IP.

**Netplan configuration** (`/etc/netplan/*.yaml`):


<img width="975" height="808" alt="image" src="https://github.com/user-attachments/assets/a15ce3e9-841d-4a9f-a415-cf32afc7488d" />


```

```

> **Hiccup:** eth1 would not show up — realized I forgot to run `sudo netplan apply` after saving the file.

Verified connectivity:

```bash

```
<img width="975" height="825" alt="image" src="https://github.com/user-attachments/assets/6eb83d42-2629-48ff-b557-45920316aeec" />

---

## Step 2: Install Splunk Enterprise

Splunk was downloaded on the host machine and transferred to the Ubuntu VM via SFTP using WinSCP.

**WinSCP setup:**
<img width="975" height="645" alt="image" src="https://github.com/user-attachments/assets/c9dfba80-da2b-45ac-8d27-1959d8dd66c1" />

> **Hiccup:** Initial connection failed --> Had to go back and see if SSH was running on my Ubuntu machine --> SSH wasn't installed on Ubuntu by default so I had to run the following.

```bash
sudo systemctl status ssh
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

> **Second hiccup:** Still not working! Remembered that my Ubuntu machine now has two IPs, one for the internal switch and one for the NAT. I was trying to connect to the internal network, which is isolated, when I should be connected to the IP created for NAT, which is in my case 172.25.178.178

</br>

<img width="775" height="586" alt="image" src="https://github.com/user-attachments/assets/99728387-26ff-40fc-b4cb-97f3d6872399" />

</br>

### I'm in --> Verified SSH host key fingerprint matched before accepting the connection to make sure I'm connecting to the correct "device".

</br>

<img width="975" height="123" alt="image" src="https://github.com/user-attachments/assets/064eba08-0cae-417d-b291-956a878cbc91" />

</br>

### Match ✅ --> Now I can send over my Splunk file to my Ubuntu machine. 

</br>

<img width="975" height="634" alt="image" src="https://github.com/user-attachments/assets/e1472ad9-e6d7-4eb7-94b1-6be54ef196a8" />



**Install Splunk from the transferred `.deb` package:**

```bash
sudo apt install ./splunk-*.deb
sudo /opt/splunk/bin/splunk start
```

Enable Splunk to start on boot and verify status:

```bash
sudo /opt/splunk/bin/splunk enable boot-start
sudo /opt/splunk/bin/splunk status
```
</br> 

<img width="975" height="199" alt="image" src="https://github.com/user-attachments/assets/fe09eb77-2fc1-490d-b96d-21c312f42259" />

</br>

Verified that Splunk is now running ✅

Now to access the Splunk web UI from the host machine through:

```
http://<Ubuntu-NAT-IP>:8000
```
</br> 

<img width="975" height="518" alt="image" src="https://github.com/user-attachments/assets/d892a0e6-df8f-49c2-9b70-83f23106fa68" />

</br> 


---

## Step 3: Install Splunk Universal Forwarder on Windows 11 Target

- Connected the Windows 11 target VM to the Default Switch (NAT) temporarily for the download
- Installed the Splunk Universal Forwarder

**`inputs.conf`** — created at:
```
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

```ini
[WinEventLog://Application]
index = endpoint
disabled = false

[WinEventLog://Security]
index = endpoint
disabled = false

[WinEventLog://System]
index = endpoint
disabled = false

[WinEventLog://Microsoft-Windows-Sysmon/Operational]
index = endpoint
disabled = false
renderXml = true
source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
```

**`outputs.conf`** — points the forwarder to the Splunk server:
```ini
[tcpout]
defaultGroup = default-autolb-group

[tcpout:default-autolb-group]
server = 192.168.100.30:9997
```

Changed the forwarder's "Log on as" to Local System in Windows Services to avoid permission issues, then restarted the SplunkForwarder service.

---

## Step 4: Install Sysmon

Sysmon was installed on the Windows 11 target to capture kernel-level telemetry including process creation, network connections, file modifications, and persistence mechanisms — supplementing standard Windows event logs.

Used the **Olaf Hartong Sysmon config** to balance detection coverage with noise reduction:

```powershell
.\Sysmon64.exe -i ..\sysmonconfig.xml
```

---

## Step 5: Configure Splunk – Index & Listening Port

From the Splunk web UI (accessed via the internal switch on the target VM):

1. Created the `endpoint` index under **Settings → Indexes**
2. Enabled the receiving port under **Settings → Forwarding and Receiving → Receive Data → port 9997**

</br> 

<img width="975" height="647" alt="image" src="https://github.com/user-attachments/assets/0894f1ce-1f7c-4288-b65e-ac15dbd7704f" />

</br> 

---

## Step 6: Troubleshooting – Forwarder Not Sending Logs

Splunk was showing zero results when searching `index=endpoint`.

**Steps taken:**
1. Verified `inputs.conf` and `outputs.conf` were in the correct `/local` directory ✅
2. Confirmed all VMs could communicate ✅
3. Checked Ubuntu Splunk server — forwarder was visible ✅
4. Tried indexing `_internal` — worked ✅
5. Getting extremely frustrated ✅
6. Used PowerShell to see what inputs.conf my forwarder was using, and it was using the default one, not the one I had created in the local folder... whyyyy!

</br> 

<img width="975" height="438" alt="image" src="https://github.com/user-attachments/assets/b033c229-c629-4702-8eb3-890ad2aecf32" />

</br>

**Root cause:** Found out that my file was named `Inputs.conf` with a capital `I`. Splunk configuration files are case-sensitive!!! It was loading the default `inputs.conf` and ignoring the custom one entirely.

**Fix:** Renamed `Inputs.conf` → `inputs.conf`, restarted the forwarder service. A whole hour and some change over an uppercase letter! 

<img width="975" height="644" alt="image" src="https://github.com/user-attachments/assets/70cad81e-bee8-4976-9432-d3646f47e669" />


</br> 
</br> 

## Step 7: Install Splunk Forwarder & Sysmon on AD Server

Repeat Steps 3 and 4 on the Windows Server 2022 AD VM:
- Installed Splunk Universal Forwarder with the same `inputs.conf` and `outputs.conf`
- Installed Sysmon with the Olaf config

**Final verification** — both hosts reporting into the `endpoint` index:


<img width="975" height="630" alt="image" src="https://github.com/user-attachments/assets/7f615bda-1e6e-45e0-91fe-e21ccad9a442" />



```spl
index=endpoint | stats count by host
```

| host | count |
|------|-------|
| AD-Server | 3,847 |
| target-pc | 9,070 |

---

## Key Takeaways

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| eth1 not coming up | Forgot `sudo netplan apply` | Run apply after every netplan edit |
| WinSCP connection refused | OpenSSH not installed | `sudo apt install openssh-server` |
| WinSCP wrong IP | Was using internal IP, not NAT IP | Use NAT adapter IP for host-to-VM comms |
| No logs in Splunk | `Inputs.conf` capital I — case sensitive | Rename to lowercase `inputs.conf` |

---

## Next Steps

- [ ] Run Atomic Red Team attack simulations against the lab
- [ ] Build Splunk detection rules / alerts based on generated telemetry
- [ ] Document threat hunting queries in SPL
