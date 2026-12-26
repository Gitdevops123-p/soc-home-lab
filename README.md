# SOC Home Lab (Wazuh)

A two-VM lab to practise alert triage, documentation and escalation.

## Setup
- **Wazuh server** (manager, indexer, dashboard) on a Debian VM in VirtualBox
- **Debian endpoint** monitored by the Wazuh agent

## Tests
| Test | MITRE ATT&CK | Key alert | Level |
|---|---|---|---|
| SSH brute force (non-existent user) | T1110 | 5712 | 10 |
| New local account | T1136.001 | 5902 | 8 |
| Failed sudo attempts | T1548.003 | 5404 | 10 |

## Automated response
Wazuh Active Response (firewall-drop) on rule 5712 blocks the source IP for 180 seconds (alert 651). Detection uses Wazuh's built-in rules.

## Files
- Case reports: [brute force](cases/brute-force-case.md), [new account](cases/new-account-case.md)
- Playbooks: [brute force](playbooks/brute-force-playbook.md), [new account](playbooks/new-account-playbook.md)

## Screenshots
See the screenshots folder.
