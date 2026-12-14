| [Home](../README.md) |
|----------------------|

# Installation

Use the **Content Hub** to install the **Identity Threat Detection and Response (ITDR)** solution pack.

1. In FortiSOC, click **Content Hub** <picture><source media="(prefers-color-scheme: dark)" srcset="./res/icon-chevron-light.svg"><source media="(prefers-color-scheme: light)" srcset="./res/icon-chevron-dark.svg"><img alt=">" src="./res/icon-chevron-dark.svg"></picture> **Discover**.
2. Search for **Identity Threat Detection and Response** in the solution pack list.
3. Click the **Identity Threat Detection and Response** solution pack card.
4. Click **Install** at the bottom of the screen.

## Prerequisites

The **Identity Threat Detection and Response (ITDR)** solution pack requires the following.

### Dependent Connectors

The playbooks use the following connectors.

- **FortiSIEM** — Retrieves and updates FortiSIEM incidents, and adds comments.
- **Active Directory** — Retrieves user details, resets passwords, disables users, and removes users from groups.
- **SSH** — Disables user accounts on Linux servers.
- **Fortinet FortiGate** — Blocks or quarantines IP addresses on FortiGate.
- **Palo Alto Firewall** — Blocks IP addresses on Palo Alto firewalls.
- **Cisco ASA** — Blocks IP addresses on Cisco ASA.
- **Check Point** — Blocks IP addresses on Check Point Firewall.

### FortiSIEM

FortiSIEM generates the ITDR incidents that the playbooks act on.

- FortiSIEM v7.6.0 and later.
- The applicable ITDR rules have the ITDR tag. ITDR rules are available under **Resources** <picture><source media="(prefers-color-scheme: dark)" srcset="./res/icon-chevron-light.svg"><source media="(prefers-color-scheme: light)" srcset="./res/icon-chevron-dark.svg"><img alt=">" src="./res/icon-chevron-dark.svg"></picture> **Escalation Rules**.
- FortiSOC ingests ITDR incidents from FortiSIEM.

### Access and Credentials

The connector accounts need the following access on the target systems.

- **FortiGate**: A firewall policy and the `FAS_BlockIPs` address group, or an alternative group for blocking, and a quarantine configuration for quarantine.
- **Active Directory**: LDAPS connectivity, and permissions to reset passwords, disable accounts, and remove users from groups. LDAP is not supported for the password reset operation.
- **Linux**: Privileges to run `loginctl kill-user` and `usermod -L`.
- **Palo Alto** and **Check Point**: Connectivity from the target to the firewall.

# Configuration

Configure each dependent connector before you run the playbooks.

To configure any connector, refer to [Configuring a connector](https://docs.fortinet.com/document/fortisoar/0.0.0/configuring-a-connector/1/configuring-a-connector).

For detailed instructions on how to configure *each* connector, refer to the [FortiSOAR Connectors](https://docs.fortinet.com/fortisoar/connectors) page.

## Escalation rule - Identity Threat Detection and Response

The escalation rules ensures that *Alerts* are automatically escalated to *Cases*, as long as they meet certain conditions. For example, in ITDR solution pack, an alert is escalated to case as per the escalation rule - *`FSOC - Identity Threat Detection and Response (ITDR)`*. This rule has the following configurations:

- **Matching Conditions**:  Defines the filtering logic used to evaluate incoming alerts. If an alert satisfies these criteria, it becomes eligible for correlation and escalation. For example, `Tags` `Contains Any` `ITDR`
- **Correlation Criteria**:  Alerts with matching values in these fields are considered related. This enables grouping multiple alerts together before escalating them to a case.

  For example:

  - `Source IP = Source IP`
  - `Target User = Target User`

- **Target Case Name**: It contains a plain-text template with variables that is used to generate the name of the case. For example: The included rule contains the following text:
    ```
    Detected ITDR Activities from {{sourceIp}} Targeting User {{targetUser}}
    ```
- **Escalation Score Threshold**: A Threshold that determines whether an alert should be escalated to a case. An *Escalation Score* is computed from *Alert Confidence*, *Entity Risk*, *Threat Intelligence*, and *Alert Correlation*. Alerts with a score above or equal to this value are automatically escalated into cases. Default: `50`.
- **Target Case Activation Limit**: The number of linked alerts required before the Case is marked *Active* for analyst review.
-  **Target Case Type**: A dropdown that lists the available types to mark the escalated case. For example: *Malware*, *Phishing, etc.*
- **System**: If enabled, it means that this is a pre-defined rule that cannot be modified by users.
- **Active**: If enabled, it means that this escalation rule is enabled.

# Next Steps

| [Usage](./usage.md) | [Contents](./contents.md) |
|---------------------|---------------------------|