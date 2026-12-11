# 2. Attack simulations

> **Lab only.** Run these against your own lab VMs on the isolated NAT network. Do not run them against any other system.

For each exercise: run it, wait about a minute, then find the alerts in **Dashboard > Threat Hunting / Security events** (the menu name varies by version). Record the exact rule ID, description, level and agent you see. **Do not assume**: write down what actually appears, including when nothing does.

---

## Exercise 1: SSH failed logins (Linux)

**Goal:** see failed and repeated SSH authentication alerts.

On the Ubuntu agent, install the SSH server and create a throwaway account:

```
sudo apt update && sudo apt install -y openssh-server
sudo useradd -m labuser
echo 'labuser:Summer2026!' | sudo chpasswd
```

From the attacker VM (or from the Windows VM with an SSH client), try wrong passwords against the Ubuntu agent's IP:

```
ssh labuser@<UBUNTU_AGENT_IP>      # enter a wrong password 5-6 times
ssh nosuchuser@<UBUNTU_AGENT_IP>   # a user that does not exist
```

Optional, from Kali, a small automated guess against your own VM (create `words.txt` with 10-20 wrong passwords):

```
hydra -l labuser -P words.txt ssh://<UBUNTU_AGENT_IP> -t 4
```

**Record:** rule IDs and levels for single failures vs repeated failures, the source IP, the username field, and whether a brute-force style alert appears and after how many attempts.

---

## Exercise 2: Port scan

**Goal:** learn what Wazuh does and does not see.

From the attacker VM:

```
nmap -sV <UBUNTU_AGENT_IP>
```

**Record:** whether any alert appeared. Wazuh is a host-based tool and may not alert on a scan by default. "No alert" is a valid and useful finding. Note what log source (for example a firewall or network IDS) would be needed to detect scans, and check SSH logs for any side effects such as banner-grab connections.

---

## Exercise 3: Windows failed logons

**Goal:** see Windows Security event 4625 in Wazuh.

On the Windows agent, sign out and enter a wrong password at the sign-in screen 4-5 times, then sign in correctly. You can also run `runas /user:labuser cmd` (after creating the account) with wrong passwords.

**Record:** the rule ID and description, the target account, the logon type and the timestamp. Compare with Windows Event Viewer (Security log, event 4625) to confirm Wazuh matches the source event.

---

## Exercise 4: User account creation

**Goal:** detect persistence-style changes.

Linux:

```
sudo useradd -m backdoor-test
sudo usermod -aG sudo backdoor-test
```

Windows (PowerShell as Administrator):

```
net user labadmin "Temp#Pass2026" /add
net localgroup administrators labadmin /add
```

**Record:** which rules fired for account creation and for the group change. Map each to a MITRE ATT&CK technique shown in the alert, if any (the alert detail view lists them).

Clean up afterwards:

```
sudo userdel -r backdoor-test
net user labadmin /delete
```

---

## Exercise 5: File integrity monitoring (FIM)

**Goal:** detect changes to a monitored folder in near real time.

On the Ubuntu agent:

1. Create a folder: `sudo mkdir -p /opt/fim-test`
2. Edit the agent config: `sudo nano /var/ossec/etc/ossec.conf`. Inside the `<syscheck>` section add:

   ```
   <directories realtime="yes">/opt/fim-test</directories>
   ```
3. Restart the agent: `sudo systemctl restart wazuh-agent`
4. Make changes:

   ```
   echo "first" | sudo tee /opt/fim-test/notes.txt
   echo "second" | sudo tee -a /opt/fim-test/notes.txt
   sudo rm /opt/fim-test/notes.txt
   ```

**Record:** the alerts for file added, modified and deleted, the file path, and what changed (checksums, size, user if shown). Note the default scan frequency for non-real-time folders and why that matters for detection speed.

---

## After each exercise

1. Capture screenshots of the alert list and the expanded alert detail.
2. Fill in a copy of `templates/incident-note-template.md`.
3. Revert to the `clean-baseline` snapshot, or clean up the test accounts and files.
