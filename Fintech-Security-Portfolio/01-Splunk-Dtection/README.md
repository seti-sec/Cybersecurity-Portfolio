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

Detection 02: Suspicious Login Detection

Objective

Identify successful authentication events from unfamiliar source IP addresses.

Security Context

In fintech environments, unusual login locations and unfamiliar network sources may indicate compromised user credentials or unauthorized account access.

Detection Signals

* New source IP addresses.
* Unusual authentication patterns.
* Successful logins requiring additional investigation.

Investigation Recommendations

* Review the user’s historical authentication records.
* Verify whether the login was legitimate.
* Check for related failed authentication attempts.
* Apply additional authentication verification when appropriate.

False Positive Considerations

* VPN usage.
* Mobile network changes.
* Corporate network changes.
* Legitimate travel.

Disclaimer

Educational detection scenario using synthetic authentication data.

Detection 03: Unusual Account Activity

Objective

Identify unusual transaction frequency associated with financial accounts.

Detection Logic

Monitor successful financial transactions and aggregate transaction activity within five-minute time windows.

Detection Threshold

Five or more successful transactions within five minutes.

Security Value

This detection can help financial security teams identify unusual account behavior that may require fraud investigation.

Investigation Recommendations

* Review the transaction history.
* Verify whether the activity matches the account’s normal behavior.
* Review transaction types and amounts.
* Escalate suspicious activity to the appropriate fraud or security team.

False Positive Considerations

* Legitimate bulk payments.
* Automated recurring transactions.
* Business accounts with high transaction volumes.

Disclaimer

All transaction records are synthetic and created for educational portfolio purposes.
