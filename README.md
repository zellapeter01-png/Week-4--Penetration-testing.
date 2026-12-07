Mediroza General Hospital – Week 4 Penetration Testing Project

Project Overview

This repository contains my Week 4 practical cybersecurity project completed as part of the NetworkWalks Cybersecurity Training.

The project involved a four-milestone black-box penetration-testing assessment of the Mediroza General Hospital website. The objective was to practise reconnaissance, web application security assessment, PDF password recovery, database exposure investigation and professional security reporting.

Project Details

- Training: NetworkWalks Cybersecurity Training
- Batch: B083
- Project: Week 4 – Mediroza General Hospital
- Assessment Type: Black-Box Web Application Penetration Testing
- Testing Environment: Kali Linux
- Target: "medirozahospital.com"

Project Objectives

- Perform domain and DNS reconnaissance.
- Identify web application entry points and potential security weaknesses.
- Investigate reported SQL injection and restricted patient-document access.
- Analyse and recover password protection on three PDF files.
- Investigate an exposed SQL database backup.
- Identify potential information-disclosure risks.
- Prepare a professional penetration-testing report with findings and recommendations.

Milestone 1 – Initial Reconnaissance and Web Application Assessment

Objective: Gather information about the target domain and assess its publicly observable web application security.

Tools used:

- WHOIS
- NSLOOKUP
- WAFW00F
- DNSRecon
- Burp Suite
- Curl
- Kali Linux

Activities and findings:

- Retrieved domain registration information using WHOIS.
- Identified the domain's IP address and nameservers.
- Identified three mail exchanger records.
- Detected a LiteSpeed-associated Web Application Firewall using WAFW00F.
- Performed standard DNS enumeration and identified 12 DNS records using DNSRecon.
- Identified publicly accessible website directories and entry points.
- Documented the reported SQL injection weakness and retrieval of three password-protected patient PDF reports.

Outcome: M1 was reported as completed, with three PDF reports retrieved.

Milestone 2 – PDF Password Recovery

Objective: Analyse the password protection on the three retrieved PDF files and recover access to their contents.

Tools used:

- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker

Activities and findings:

- Analysed the three password-protected PDF files.
- Used the NetworkWalks tools to perform password recovery.
- Verified that all three retrieved PDF files could be opened.

Outcome: All three PDF files were successfully opened.

Milestone 3 – Database Exposure Investigation

Objective: Investigate exposed database information and identify staff and shareholder data structures.

Activities and findings:

- Identified a publicly accessible SQL database backup in the website's "/old/" directory.
- Examined the file properties and metadata.
- Identified the "staff" and "shareholders" database table structures.
- Identified fields associated with employee details, monthly salaries and shareholder information.
- Documented the potential confidentiality risks associated with exposing database backups.

Outcome: The exposed database backup and relevant table structures were identified. Verification of the complete employee salary and shareholder data summary remains outstanding.

Milestone 4 – Final Security Assessment and Reporting

Objective: Consolidate the assessment findings and prepare a professional penetration-testing report.

The final report includes:

- Executive summary.
- Scope and methodology.
- Technical findings.
- Evidence register.
- Provisional risk ratings.
- Security recommendations.
- Remediation measures.
- Assessment limitations and conclusion.

Key security concerns identified:

- Reported SQL injection and restricted patient-record access.
- Retrieval and password recovery of three patient PDF files.
- Publicly accessible SQL database backup.
- DMARC monitoring-only policy.
- DNSSEC reported as unsigned.

Tools and Technologies

Tool| Purpose
Kali Linux| Penetration-testing environment
Burp Suite| Web application reconnaissance
WHOIS| Domain registration lookup
NSLOOKUP| DNS record lookup
WAFW00F| WAF detection
DNSRecon| DNS enumeration
Curl| HTTP inspection
ExifTool| File metadata inspection
NetworkWalks Hash Calculator| PDF hash analysis
NetworkWalks Password Cracker| PDF password recovery

Key Learning Outcomes

This project helped me develop practical experience in:

- Domain and DNS reconnaissance.
- Web application reconnaissance.
- Understanding SQL injection risks.
- Identifying information-disclosure weaknesses.
- Analysing password-protected documents.
- Investigating exposed database backups.
- Understanding security risk ratings.
- Preparing technical reports and remediation recommendations.

Repository Structure

Mediroza-Week4-Penetration-Testing/
│
├── README.md
│
├── reports/
│   └── Mediroza-Week4-Penetration-Testing-Report.pdf
│
├── evidence/
│   ├── M1-Reconnaissance/
│   ├── M2-PDF-Password-Recovery/
│   ├── M3-Database-Exposure/
│   └── M4-Final-Assessment/
│
└── documentation/
    └── Remediation-Recommendations.md

Disclaimer

This repository is intended for educational and portfolio documentation. The assessment was conducted as part of a controlled training exercise described by the assignment as authorised.

Sensitive patient information, employee records, shareholder identities, passwords, private database contents and other confidential materials are intentionally excluded.

All security testing was conducted only with explicit authorisation and within the agreed scope.

---

Project: NetworkWalks Week 4 – Mediroza General Hospital
Focus: Web Application Penetration Testing and Security Assessment
