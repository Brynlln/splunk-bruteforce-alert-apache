# Brute Force Login Attempts Alert – Splunk (Apache)



## Description
This project demonstrates a Splunk alert designed to detect potential brute-force login attempts against an Apache `/login` endpoint.

The alert triggers when **2 or more failed (401) authentication attempts** are observed from the same client IP within a **5-minute window**.

## SPL Query
```spl
index=main sourcetype=access_combined uri="/login" status=401
| stats count as fails by clientip
| where fails >= 2


## How It Works
- Apache access logs are ingested into Splunk
- Failed login attempts generate HTTP 401 responses
- Events are grouped by client IP address
- The alert triggers when the failed login threshold is exceeded within a 5-minute window


## Alert Configuration
- Alert type: Scheduled search
- Time window: 5 minutes
- Trigger condition: Number of results > 0
- Threshold logic: ≥ 2 failed authentication attempts per client IP
- Action: Add to Triggered Alerts
