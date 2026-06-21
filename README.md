# Vuln Scanner

A Python-based CLI vulnerability scanner that combines Nmap service detection with real-time CVE lookups from the National Vulnerability Database (NVD).

Features

- Scans a target IP for open ports and running services using Nmap
- Queries the NIST NVD API to match services against known CVEs
- Calculates an overall risk score per host based on CVSS scores
- Generates timestamped JSON reports per scan
- Fully Dockerized — runs with a single command
- Retry logic for NVD API rate limiting


Requirements

Python 3.11+, Nmap, Docker
