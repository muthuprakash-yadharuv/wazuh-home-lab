# 1. Lab setup

## 1.1 What you need

| Item | Notes |
|---|---|
| Host PC | Recommended 16 GB RAM or more, 100 GB free disk, virtualisation enabled in BIOS |
| VirtualBox | Free, from virtualbox.org |
| Ubuntu Server ISO | 22.04 or 24.04 LTS (supported by Wazuh at the time of writing) |
| Windows evaluation ISO | Windows 10 or 11 evaluation from Microsoft |
| Kali Linux (optional) | For the attacker role. You can also attack from the Ubuntu agent. |

## 1.2 VM sizing

Wazuh's quickstart documentation recommends **4 vCPU, 8 GiB RAM and 50 GB storage** for the all-in-one server with 1-25 agents. Check the current numbers on the official quickstart page before you build.

| VM | vCPU | RAM | Disk |
|---|---|---|---|
| Wazuh server (Ubuntu Server) | 4 | 8 GB | 50 GB |
| Ubuntu agent | 1-2 | 2 GB | 20 GB |
| Windows agent | 2 | 4 GB | 50 GB |
| Kali (optional) | 2 | 2-4 GB | 30 GB |

If your host has less than 16 GB RAM, run the server plus one agent at a time. A smaller server may work but will be slow, and it is outside the documented recommendation.

## 1.3 Network

1. In VirtualBox: File > Tools > Network Manager > NAT Networks > Create. Name it `soclab` and keep the default range.
2. Attach every VM's adapter to that NAT Network.
3. VMs can reach each other and the internet (for package installs), but nothing from outside can reach them.
4. Note each VM's IP with `ip a` (Linux) or `ipconfig` (Windows) and write them in the table below.

| VM | IP address |
|---|---|
| Wazuh server | |
| Ubuntu agent | |
| Windows agent | |
| Kali (optional) | |

Use a fixed IP for the Wazuh server (or note it again after each reboot), because agents connect to it by address.

## 1.4 Install the Wazuh server

1. Open the official quickstart: <https://documentation.wazuh.com/current/quickstart.html>
2. On the server VM, copy the install command **from that page** and run it. At the time of writing the stable command was:

   ```
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```

   A 5.x release was in pre-release then. Use whatever the current page shows, not this line.
3. The install takes about 5-10 minutes. When it finishes, the output shows the dashboard URL, the username and a password. **Save them.**
4. To print the passwords again later:

   ```
   sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
   ```
5. From the host browser (or a VM with a browser), open `https://<server-ip>`. The certificate warning is expected in a lab. Accept it and log in.

Take a screenshot of the dashboard overview for `evidence/`.

## 1.5 Enrol the agents

Use the dashboard wizard so the commands always match your Wazuh version:

1. Dashboard > Agents > **Deploy new agent**.
2. Choose the OS (Linux DEB amd64 for Ubuntu, Windows for the Windows VM).
3. Enter the **Wazuh server IP** as the server address. Give the agent a name such as `ubuntu-agent` or `win-agent`.
4. Copy the generated commands and run them on the agent VM (PowerShell as Administrator on Windows).
5. Start the agent with the commands the wizard shows.
6. Back in the dashboard, Agents should list the agent as **Active** within a minute or two.

Take a screenshot showing both agents active.

## 1.6 Take snapshots

When the setup works, snapshot every VM (`clean-baseline`). After each exercise you can revert to a clean state.
