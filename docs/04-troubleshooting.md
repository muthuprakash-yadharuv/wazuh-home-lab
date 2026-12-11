# 4. Troubleshooting

| Problem | Things to check |
|---|---|
| Dashboard not reachable | Use `https://` and the server's current IP. Check the server VM is on the `soclab` NAT network. Check services: `sudo systemctl status wazuh-manager wazuh-dashboard wazuh-indexer` |
| Browser certificate warning | Expected with the default self-signed certificate. Accept it for the lab. |
| Forgot the admin password | `sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt` in the directory where you ran the installer |
| Agent shows Never connected or Disconnected | Server IP in the agent config must be correct. Agents talk to the manager on ports 1514 and 1515 (TCP by default). Check `ping` between VMs and any firewall (`sudo ufw status`). |
| Agent installed but not in the list | Restart it: `sudo systemctl restart wazuh-agent` (Linux) or restart the Wazuh service on Windows. Check the agent log (`/var/ossec/logs/ossec.log` on Linux). |
| Server IP changed after reboot | Agents still point to the old address. Edit the agent's `ossec.conf` server address and restart the agent, or give the server a fixed IP. |
| No alerts for an exercise | Wait a minute or two. Confirm the agent is Active. Widen the dashboard time range. Some activities are not detected by default, which is a valid finding. |
| Dashboard slow or indexer crashes | The server VM likely has too little RAM. Give it the recommended 8 GB or close other VMs. |
| FIM does not alert | The folder must exist before the agent restarts. Check the `<directories realtime="yes">` line is inside `<syscheck>` and the XML is valid. |

When asking for help, include the exact command, the full error message and the Wazuh version.
