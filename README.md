# Home SOC Lab with Wazuh

A hands-on SOC L1 lab: a Wazuh manager, a Linux agent and a Windows agent in VirtualBox. You simulate common attacks **against your own virtual machines**, then triage the alerts and write incident notes.

This repo holds the setup guide, the attack exercises, a triage checklist and an incident-note template. Your own screenshots and findings go in `evidence/` and `incidents/`.

## Lab goals

1. Deploy Wazuh (manager, indexer, dashboard) and enrol a Linux and a Windows agent.
2. Generate failed logins, scans, user changes and file changes in a safe, isolated network.
3. Find each event in the dashboard, record the rule and the evidence, and decide: true positive, false positive or needs escalation.
4. Write a short incident note for each exercise.

## Architecture

```
          Host PC (VirtualBox)
   ┌────────────────────────────────────────────┐
   │   NAT Network: 10.0.2.0/24 (isolated lab)  │
   │                                            │
   │   [Wazuh server]  <---- agents ----+       │
   │    manager + indexer + dashboard   |       │
   │                                    |       │
   │   [Ubuntu agent]  [Windows agent]  |       │
   │                                            │
   │   [Kali attacker, optional]                │
   └────────────────────────────────────────────┘
```

## Contents

| File | What it covers |
|---|---|
| `docs/01-lab-setup.md` | VM sizing, network, installing Wazuh, enrolling agents |
| `docs/02-attack-simulations.md` | Five safe exercises with commands and what to record |
| `docs/03-triage-checklist.md` | The questions a SOC L1 analyst answers for each alert |
| `docs/04-troubleshooting.md` | Common setup problems |
| `templates/incident-note-template.md` | Blank incident note |
| `evidence/README.md` | Screenshot checklist |

## Safety rules

- Run every exercise only against VMs you built for this lab, on the isolated lab network.
- Never point these tools at your home network, a school or work network, or any internet host.
- Use throwaway passwords and test accounts. Delete or snapshot-revert the VMs when finished.

## Progress (update as you go)

- [ ] Wazuh server installed and dashboard reachable
- [ ] Ubuntu agent active
- [ ] Windows agent active
- [ ] Exercise 1: SSH failed logins
- [ ] Exercise 2: Port scan
- [ ] Exercise 3: Windows failed logons
- [ ] Exercise 4: User account creation
- [ ] Exercise 5: File integrity monitoring
- [ ] Incident notes written and screenshots added

## Results

*Fill this in after you finish the exercises: what Wazuh detected, what it missed, and what you would tune.*

## License

MIT
