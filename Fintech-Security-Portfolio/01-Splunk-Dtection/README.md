Splunk Brute Force Detection

Project Overview

This project demonstrates a Splunk-based security detection rule designed to identify potential brute-force login activity in a fintech environment.

Objective

Detect multiple failed authentication attempts originating from the same IP address within a five-minute time window.

Detection Logic

* Data Source: Authentication Logs
* SIEM Platform: Splunk
* Detection Window: 5 Minutes
* Threshold: 5 Failed Login Attempts
* Detection Type: Brute Force Behavior

SPL Query

See: SPL-Queries/01-Brute-Force-Detection.spl

Security Value

This detection helps security teams identify suspicious authentication patterns and investigate potential account compromise attempts.

False Positive Considerations

* Legitimate users entering incorrect passwords.
* Misconfigured applications.
* Automated authentication services.

Recommended Investigation

* Review the source IP address.
* Identify targeted user accounts.
* Check for successful logins following failed attempts.
* Escalate suspicious activity according to the incident response process.

Disclaimer

This project uses simulated security scenarios for educational and portfolio purposes.
