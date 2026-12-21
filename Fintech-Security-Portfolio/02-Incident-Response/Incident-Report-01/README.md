Incident Report 01 – Suspicious Login Activity

1. Project Overview

This project presents a simulated cybersecurity incident investigation involving suspicious authentication activity in a fintech application.

The scenario focuses on multiple failed login attempts against a user account, followed by successful authentication and an unexpected password change.

The investigation demonstrates a structured approach to identifying potential account compromise, analyzing authentication logs, assessing security risks, and recommending incident response actions.

2. Incident Scenario

A fintech security monitoring system identifies unusual authentication activity associated with a single user account.

The observed activity includes:

* Multiple consecutive failed login attempts.
* Successful authentication from an unusual source IP.
* A password modification shortly after authentication.
* Subsequent account access from the same source.

These events raise concerns about potential credential compromise and account takeover.

3. Objectives

* Analyze authentication logs.
* Identify suspicious login patterns.
* Build an incident timeline.
* Identify potential Indicators of Compromise (IOCs).
* Map observed behavior to MITRE ATT&CK.
* Assess potential business and security impact.
* Develop containment, eradication, and recovery recommendations.

4. Repository Structure

Incident-Report-01/
│
├── README.md
├── Incident-Details.md
├── Investigation.md
│
├── Evidence/
│   ├── authentication-logs.csv
│   └── findings.md
│
└── Remediation.md

5. Key Findings

Finding	Observation
Target Account	user_104
Failed Login Attempts	5
Successful Authentication	Detected
Password Change	Detected
Suspicious Source	198.51.100.23
Potential Threat	Account Compromise

6. MITRE ATT&CK Mapping

Technique	Technique ID
Brute Force	T1110
Valid Accounts	T1078
Account Manipulation	T1098

These mappings represent potential investigative hypotheses and do not independently confirm malicious activity.

7. Incident Response Actions

The recommended response includes:

Containment

* Temporarily restrict the affected account.
* Revoke active sessions.
* Preserve relevant evidence.

Eradication

* Reset credentials through a verified recovery process.
* Review account permissions and recovery settings.
* Investigate unauthorized access.

Recovery

* Restore account access after identity verification.
* Enforce MFA.
* Monitor authentication activity.

8. Security Recommendations

* Enforce Multi-Factor Authentication.
* Implement authentication rate limiting.
* Monitor unusual login patterns.
* Correlate authentication events through SIEM.
* Alert on suspicious password changes.
* Review account access regularly.

9. Tools & Technologies

* Authentication Log Analysis
* Security Information and Event Management (SIEM)
* MITRE ATT&CK Framework
* Incident Response Lifecycle
* CSV Log Analysis

10. Lab Disclaimer

This project uses synthetic authentication logs and fictional user information.

The IP addresses belong to documentation-only reserved address ranges and do not represent real attacker infrastructure.

No real customer data or production systems were used.

11. Final Conclusion

This investigation demonstrates how multiple authentication events can be correlated to identify potential account compromise.

The combination of repeated failed login attempts, subsequent successful authentication, and password modification represents a security concern requiring further investigation.

The project demonstrates practical knowledge of incident analysis, evidence documentation, threat identification, and incident response planning.
