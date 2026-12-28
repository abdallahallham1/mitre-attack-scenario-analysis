# MITRE ATT&CK – Attack Scenario Analysis

## Overview

This project demonstrates the analysis and classification of five cybersecurity attack scenarios using the MITRE ATT&CK framework.

The objective was to identify adversary tactics and techniques based on the behaviors described in each scenario and provide technical reasoning for each classification.

## Framework

- MITRE ATT&CK Enterprise
- Tactics, Techniques, and Sub-techniques (TTPs)

## Scenario Analysis

| Scenario | Tactic | Technique | Technique ID |
|---|---|---|---|
| Phishing | Initial Access | Spearphishing Link | T1566.002 |
| Exploit Vulnerability | Initial Access | Exploit Public-Facing Application | T1190 |
| Credential Reuse | Credential Access | Credential Stuffing | T1110.004 |
| DDoS | Impact | Network Denial of Service | T1498 |
| Lateral Movement | Lateral Movement | Remote Services | T1021 |

## Key Analytical Concepts

During this analysis, I explored important distinctions between commonly confused attack techniques:

- Credential Stuffing vs. Password Guessing.
- Privilege Escalation vs. Lateral Movement.
- Remote Services vs. Lateral Tool Transfer.
- Collection vs. Exfiltration.

## Analysis Methodology

Each scenario was examined according to the behavior explicitly described.

The classification process focused on:

1. Identifying the adversary's behavior.
2. Determining the relevant MITRE ATT&CK tactic.
3. Selecting the closest supported technique.
4. Identifying the appropriate technique ID.
5. Providing reasoning for the classification.
6. Avoiding unsupported sub-technique assumptions.

## Learning Outcomes

This project helped develop practical understanding of:

- MITRE ATT&CK framework navigation.
- Adversary Tactics, Techniques, and Procedures (TTPs).
- Attack behavior analysis and classification.
- Initial Access and Credential Access techniques.
- Impact and Denial-of-Service techniques.
- Lateral Movement concepts.
- Analytical reasoning and technical documentation.

## Documentation

The complete analysis, including scenario explanations, classification reasoning, reference tables, and official MITRE ATT&CK references, is available in:

[Download the MITRE ATT&CK analysis (PDF)](MITRE_ATTACK_Task_Analysis.pdf)

## References

Official MITRE ATT&CK Enterprise Knowledge Base:

https://attack.mitre.org/

## Author

Abdullah Yahya Al-Lahham

Informatics Engineering Student | Cybersecurity Trainee
