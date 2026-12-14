| [Home](../README.md) |
|----------------------|

# Contents

The **Identity Threat Detection and Response (ITDR)** solution pack contains the following resources.

## Playbook Collection

| 02 - ITDR Remediations |
| ---------------------- |

Each parent playbook is the ITDR action that an operator runs on an incident. The parent playbook calls a child playbook that performs the system-specific remediation.

| Playbook Name                                                   | Description                                                                                                                                                                                                                                   |
|-----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| > ITDR Action - Block Alert Source IP                           | Block the source ip using checkpoint-firewall, paloalto-firewall, cisco-asa or fortigate-firewall                                                                                                                                             |
| AD Compromised User - Reset Password and Disable User           | Resets the password and optionally disables a suspected compromised Active Directory user account.                                                                                                                                            |
| Block or Quarantine Source IP in FortiGate Firewall             | Blocks or quarantines a suspicious IP address on a FortiGate firewall after operator confirmation.                                                                                                                                            |
| Block Source IP in CheckPoint Firewall                          | Blocks a suspicious source IP on a Check Point Firewall after operator confirmation.                                                                                                                                                          |
| Block Source IP in Cisco ASA                                    | This playbook will block a malicious IP on a Cisco ASA. The playbook will ask the user to confirm if they need to block the IP, if confirmed the Incident will also be set to a True Positive, else will be set to a False Positive.          |
| Block Source IP in Palo Alto Firewall                           | This playbook will block a malicious IP on a Palo Alto firewall. The playbook will ask the user to confirm if they need to block the IP, if confirmed the Incident will also be set to a True Positive, else will be set to a False Positive. |
| Disable User in Linux Server                                    | Disables a Linux user account by terminating active sessions and locking the account.                                                                                                                                                         |
| ITDR Action - Block Source IP in Firewall (Manual)              | Block the source ip using checkpoint-firewall, paloalto-firewall, cisco-asa or fortigate-firewall                                                                                                                                             |
| ITDR Action - Block Source IP in Firewall (On Create)           | Block the source ip using checkpoint-firewall, paloalto-firewall, cisco-asa or fortigate-firewall                                                                                                                                             |
| ITDR Action - Block Source IP in Firewall (On Update)           | Block the source ip using checkpoint-firewall, paloalto-firewall, cisco-asa or fortigate-firewall                                                                                                                                             |
| ITDR Action - Disable User in Linux Server (Manual)             | Disables a suspected compromised user account on a Linux server after operator confirmation.                                                                                                                                                  |
| ITDR Action - Disable User in Linux Server (On Create)          | Disables a suspected compromised user account on a Linux server after operator confirmation.                                                                                                                                                  |
| ITDR Action - Disable User in Linux Server (On Update)          | Disables a suspected compromised user account on a Linux server after operator confirmation.                                                                                                                                                  |
| ITDR Action - Reset Compromised User Password in AD (Manual)    | Resets the password of a suspected compromised Active Directory user and optionally disables the account after operator approval.                                                                                                             |
| ITDR Action - Reset Compromised User Password in AD (On Create) | Resets the password of a suspected compromised Active Directory user and optionally disables the account after operator approval.                                                                                                             |
| ITDR Action - Reset Compromised User Password in AD (On Update) | Resets the password of a suspected compromised Active Directory user and optionally disables the account after operator approval.                                                                                                             |

### Connectors

The playbooks use the following connectors.

| Name               | Purpose                                                                                  |
|--------------------|------------------------------------------------------------------------------------------|
| FortiSIEM          | Retrieves and updates FortiSIEM incidents, and adds comments.                            |
| Active Directory   | Retrieves user details, resets passwords, disables users, and removes users from groups. |
| SSH                | Disables user accounts on Linux servers.                                                 |
| Fortinet FortiGate | Blocks or quarantines IP addresses on FortiGate.                                         |
| Palo Alto Firewall | Blocks IP addresses on Palo Alto firewalls.                                              |
| Cisco ASA          | Blocks IP addresses on Cisco ASA.                                                        |
| Check Point        | Blocks IP addresses on Check Point Firewall-1.                                           |

## Escalation rules

The solution pack documentation uses the following escalation rule as an example.

| Name | Criteria |
|------|----------|
| FSOC - Identity Threat Detection and Response (ITDR) | Groups ITDR-tagged incidents for the same user created in the last 7 days. |

# Next Steps

| [Installation](./setup.md#installation) | [Configuration](./setup.md#configuration) | [Usage](./usage.md) |
|-----------------------------------------|-------------------------------------------|---------------------|
