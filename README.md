# Release Information

- **Version**: 1.0.0
- **Certified**: Yes
- **Publisher**: Fortinet
- **Compatible Version**: FortiSOC 26.4.1 and later

# Overview

The **Identity Threat Detection and Response (ITDR)** solution pack automates remediation of identity-related threats that FortiSIEM detects.

FortiSIEM detects identity threats using its ITDR rules and generates incidents tagged ITDR. FortiSOC ingests these incidents, consolidates related alerts through escalation rules, and runs response playbooks that remediate the threat on the affected system. Most remediation actions run only after an operator approves them.

## Remediation actions

This solution pack provides the following remediation actions:

- Remove an unauthorized user from the Active Directory Domain Admins group and disable the account.
- Reset the password of a suspected compromised Active Directory user, and optionally disable the account.
- Disable a suspected compromised user account on a Linux server.
- Block or quarantine a suspicious IP address on a FortiGate firewall.
- Block a suspicious source IP address on Palo Alto, Cisco ASA, and Check Point Firewall-1 firewalls.
- Classify the incident as **True Positive** or **False Positive** based on the operator's decision.

## How it works

The ITDR workflow runs in the following sequence:

1. **Detect**: FortiSIEM detects identity and security events using ITDR rules.
2. **Generate incident**: FortiSIEM creates incidents and tags them ITDR.
3. **Ingest and escalate**: FortiSOC ingests the ITDR incidents and correlates related alerts into a single incident.
4. **Orchestrate**: FortiSOC runs the response playbooks and requests operator approval where required.
5. **Remediate**: The playbooks run actions against the target systems through connectors.
6. **Update and classify**: The playbooks update the incident with the remediation result and classify it as **True Positive** or **False Positive**.

> [!Note]
> This release covers remediation only. Investigation workflows are not part of this solution pack.

## Next Steps

| [Installation](./docs/setup.md#installation) | [Configuration](./docs/setup.md#configuration) | [Usage](./docs/usage.md) | [Contents](./docs/contents.md) |
|----------------------------------------------|------------------------------------------------|--------------------------|--------------------------------|
