# SOC Analyst & Blue Team Foundations

## 1. Core knowledge
- CIA triad, threat/vulnerability/risk, defense in depth and least privilege.
- Windows and Linux logs, authentication events, process/network activity and time synchronization.
- Endpoint protection/EDR, firewall, DNS, proxy, VPN, email and cloud audit logs.
- SIEM concepts: ingestion, parsing, normalization, correlation, dashboards, alerts and retention.

## 2. SOC workflow
1. Receive alert and confirm source, timestamp, asset and user context.
2. Validate signal; check related endpoint, identity, network and cloud events.
3. Establish scope and timeline; preserve evidence and follow playbooks.
4. Assign severity based on impact and confidence; escalate promptly when required.
5. Contain only under approved procedures and authority.
6. Document actions, notify stakeholders, support recovery and improve detections.

## 3. Detection and investigation skills
- Windows Event Viewer and Sysmon concepts; Linux auth/system logs.
- Identify suspicious login patterns, impossible travel indicators, unusual process activity, unexpected persistence indicators and abnormal outbound connections.
- Understand phishing headers, URLs, attachments and safe email reporting.
- Learn basic KQL/SPL-style query thinking using public training datasets or a local lab.
- Build a timeline and distinguish evidence from assumptions.

## 4. Tools to explore
- Microsoft Sentinel learning resources, Splunk free learning resources, Elastic Security, Wazuh and Sysmon.
- Windows Event Viewer, Linux journalctl, Wireshark and osquery.
- Use synthetic datasets and isolated VMs; never upload confidential employer logs to public services.

## 5. Labs and portfolio
- Build a two-VM Windows/Linux lab and centralize sample logs with Wazuh.
- Write a phishing triage checklist and sanitized case report.
- Investigate a supplied training dataset and create a timeline.
- Create three simple detection use cases with test events, expected alerts and false-positive notes.
- Write an incident escalation note with impact, evidence, actions and next steps.

## Interview topics
What is SIEM/EDR, event vs alert, false positive, IOC, TTP, severity, triage, containment, evidence preservation, log correlation and escalation?
