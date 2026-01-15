# Brute Force Login Attempts Alert – Splunk (Apache)

## Description
This project demonstrates a Splunk alert designed to detect potential brute-force login attempts against an Apache `/login` endpoint.

The alert triggers when **2 or more failed (401) authentication attempts** are observed from the same client IP within a **5-minute window**.

## SPL Query
```spl
index=main sourcetype=access_combined uri="/login" status=401
| stats count as fails by clientip
| where fails >= 2

# Brute Force Login Attempts Alert – Splunk (Apache)

## Description
This project demonstrates a Splunk alert designed to detect potential brute-force login attempts against an Apache `/login` endpoint.

The alert triggers when **2 or more failed (401) authentication attempts** are observed from the same client IP within a **5-minute window**.

## SPL Query
```spl
index=main sourcetype=access_combined uri="/login" status=401
| stats count as fails by clientip
| where fails >= 2


