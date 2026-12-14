| [Home](../README.md) |
|----------------------|

# Usage

This page describes how to find ITDR incidents and run the remediation playbooks.

## Manual approval

ITDR remediation actions run only after a manual confirmation. The operator reviews the incident information and then approves or rejects the action.

- **Approved**: The playbook runs the remediation. If it succeeds, the playbook classifies the incident as **True Positive** and closes it based on the configured workflow.
- **Rejected**: The playbook does not run the remediation and classifies the incident as **False Positive**.

## Disabling a Linux user

The **ITDR Action - Disable User in Linux Server** playbook disables a suspected compromised user on a Linux server.

1. Run the playbook on the ITDR incident.
2. Confirm whether to disable the user.
    - If you confirm, the playbook ends the user's active sessions, locks the user, and classifies the incident as **True Positive**.
    - If you do not confirm, the user stays active and the incident is classified as **False Positive**.

## Resetting a compromised Active Directory user password

The **ITDR Action - Reset Compromised User Password in AD** playbook resets the password of a suspected compromised user, and optionally disables the account.

1. Run the playbook on the ITDR incident.
2. Approve the password reset.
3. Choose whether to also disable the account.

The playbook adds the remediation result to the incident.

## Blocking or quarantining a source IP

The **ITDR Action - Block or Quarantine Source IP in Firewall** playbook starts firewall remediation for a suspicious IP address. It calls the child playbook for the selected firewall.

### FortiGate

The FortiGate child playbook can block an IP address or quarantine it.

To block an IP address, the playbook adds it to the address group used by the configured firewall policy. After you confirm, the IP is blocked and the incident is classified as **True Positive**.

To quarantine an IP address, the playbook does the following:

1. Gets the source and destination IP addresses from the incident.
2. Asks you to select the **Source IP** or the **Destination IP** to quarantine.
3. Sends the quarantine request to the approvers.
4. Quarantines the IP address on FortiGate for 12 hours after an approver approves the request.
5. Updates the incident with the result.

### Cisco ASA, Palo Alto, and Check Point

The Cisco ASA, Palo Alto, and Check Point child playbooks block the source IP after you confirm the action.

- If you confirm, the playbook blocks the IP and classifies the incident as **True Positive**. On Cisco ASA, the playbook adds the IP to the `FAS_BlockIPs` group.
- If you do not confirm, the IP is not blocked and the incident is classified as **False Positive**.

## Incident updates

The playbooks update the FortiSIEM incident with the following steps:

- **Add Summary**: Adds a summary of the remediation to the incident.
- **Not Blocked**: Records that the remediation was not performed.
- **Add Blocked Comment**: Adds a comment that the remediation was performed.
- **Clear Incident**: Clears the incident.
- **Close TP**: Closes the incident as **True Positive**.

# Next Steps

| [Installation](./setup.md#installation) | [Configuration](./setup.md#configuration) | [Contents](./contents.md) |
|-----------------------------------------|-------------------------------------------|---------------------------|
