# security-intel-aggregator
A Python-based CLI tool that aggregates real-time cybersecurity intelligence from multiple public sources including the CISA Known Exploited Vulnerabilities (KEV) catalog, NIST National Vulnerability Database (NVD), and leading security RSS feeds.
Built to stay ahead of critical CVEs, active exploits, and security research without relying on third-party aggregators. Filters vulnerabilities by severity (CVSS 8+), stores findings locally, and is designed to evolve into a full web dashboard with alerting capabilities.

### Data Sources

- CISA KEV — actively exploited vulnerabilities catalog
- NVD API — CVE details and CVSS scoring
- RSS — BleepingComputer, The Hacker News, Google Project Zero, PortSwigger

### Built With

- Python
- SQLite
- Scheduled via cron

