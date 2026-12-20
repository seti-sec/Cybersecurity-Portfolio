Fintech Security Detection Engineering

Splunk SPL Queries | Sigma Rules | Authentication Monitoring | Financial Security

⸻

1. Project Overview

This repository demonstrates practical Security Information and Event Management (SIEM) detection engineering skills with a focus on fintech and financial services environments.

The project includes custom Splunk Search Processing Language (SPL) queries, Sigma detection rules, synthetic authentication logs, and financial transaction monitoring scenarios.

The primary objective is to demonstrate the ability to identify suspicious authentication patterns, investigate unusual account behavior, and support security monitoring operations in financial environments.

2. Objectives

* Detect potential brute-force authentication attempts.
* Identify suspicious login activities.
* Monitor unusual financial account behavior.
* Develop reusable SIEM detection queries.
* Apply Sigma detection rule concepts.
* Support security investigation and incident response workflows.
* Understand false-positive scenarios in financial security monitoring.

3. Repository Structure

01-Splunk-Detection/
│
├── SPL-Queries/
│   ├── 01-Brute-Force-Detection.spl
│   ├── 02-Suspicious-Login.spl
│   └── 03-Unusual-Account-Activity.spl
│
├── Sigma-Rules/
│   └── brute-force-login.yml
│
├── Sample-Logs/
│   └── authentication.log
│
└── README.md

4. Detection Use Cases

Detection 01: Brute Force Detection

Objective:

Identify repeated failed authentication attempts originating from the same source IP address.

Detection Logic:

* Monitor failed authentication events.
* Group events into five-minute windows.
* Identify source IPs with five or more failed attempts.
* Identify potentially targeted user accounts.

Technology: Splunk SPL

File: SPL-Queries/01-Brute-Force-Detection.spl

Security Value:

Helps SOC analysts identify potential credential-guessing activity and investigate suspicious authentication behavior.

False Positive Considerations:

* Users entering incorrect passwords.
* Misconfigured authentication services.
* Legitimate automated authentication processes.

⸻

Detection 02: Suspicious Login Detection

Objective:

Identify successful authentication events from unfamiliar source IP addresses.

Detection Logic:

* Review successful login events.
* Compare login activity with historical user behavior.
* Identify unfamiliar source IP addresses.
* Flag suspicious authentication events for investigation.

Technology: Splunk SPL

File: SPL-Queries/02-Suspicious-Login.spl

Security Value:

Helps identify potentially compromised user accounts and unauthorized access attempts.

False Positive Considerations:

* VPN usage.
* Mobile network changes.
* Corporate network changes.
* Legitimate user travel.

⸻

Detection 03: Unusual Account Activity

Objective:

Identify unusual financial transaction frequency associated with customer accounts.

Detection Logic:

* Monitor successful financial transactions.
* Aggregate transactions within five-minute windows.
* Identify accounts with five or more transactions.
* Review transaction frequency and total transaction amounts.

Technology: Splunk SPL

File: SPL-Queries/03-Unusual-Account-Activity.spl

Security Value:

Supports financial security monitoring by identifying unusual transaction patterns that may require fraud investigation.

False Positive Considerations:

* Legitimate bulk payments.
* Automated recurring transactions.
* High-volume business accounts.

⸻

5. Sigma Detection Rules

Brute Force Authentication Rule

File: Sigma-Rules/brute-force-login.yml

This rule demonstrates the use of Sigma for identifying repeated failed Windows authentication events.

Key Components:

* Windows Authentication Event ID 4625.
* Five-minute detection timeframe.
* Repeated failed authentication attempts.
* MITRE ATT&CK mapping: T1110 – Brute Force.
* False-positive considerations.

Sigma rules provide a platform-independent detection format that can be adapted to supported SIEM backends.

6. MITRE ATT&CK Mapping

Detection	MITRE ATT&CK Technique
Brute Force Detection	T11
