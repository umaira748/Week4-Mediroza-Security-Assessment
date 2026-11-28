
# Mediroza Hospital — Security Assessment

> **Portfolio-safe project documentation.** This write-up describes the assessment at a high level. It intentionally excludes bypass payloads, passwords, hashes, raw database contents, personal data, and sensitive target details.

## Project Overview
A final internship lab assessment of a simulated healthcare web environment, covering authentication/access control, confidential document exposure, PDF password-strength assessment, metadata review, and legacy database-backup exposure.

## Objectives
- Review authentication and access-control behavior.
- Assess the exposure and protection of encrypted PDF documents.
- Inspect document metadata for accidental disclosures.
- Identify risks associated with publicly reachable legacy files/backups.
- Document impact and defensive recommendations.

## Assessment Areas
### 1. Authentication & Access Control
A login-flow weakness was demonstrated in the training environment, showing that protected access controls require robust server-side enforcement. The public write-up omits the exact test payload and reproduction steps.

### 2. Encrypted PDF Security
Three encrypted PDF documents were identified. Authorized lab password-strength testing was performed using extracted document-security hashes and password-analysis tools. The documents were unlocked for validation. **No recovered passwords or hash strings are published.**

### 3. Metadata Inspection
Metadata was reviewed with ExifTool to identify potentially revealing fields such as author, title, subject, creator, keywords, and comments. Metadata may disclose internal notes or operational context even when the document content is protected.

### 4. Legacy Database Backup Exposure
A legacy backup was found in a publicly accessible web location during the lab. Review indicated that the backup contained staff and shareholder record categories. This represents a potentially high-impact confidentiality issue.

## Tools
- **Nmap:** network/service discovery within the lab scope
- **cURL:** review of HTTP responses and web-accessible resources
- **ExifTool:** metadata inspection
- **Hashcat:** authorized password-strength assessment
- **Network Walks password-analysis tools:** lab password testing
- **PDF utilities:** document-security inspection and validation
- **Manual analysis:** evidence correlation and risk assessment

## High-Level Findings
| ID | Finding | Provisional Severity |
|---|---|---|
| F-01 | Authentication/access-control weakness | High |
| F-02 | Confidential PDFs exposed; weak/recoverable document passwords | High |
| F-03 | Metadata disclosure | Low–Medium |
| F-04 | Public legacy database backup exposure | Critical |

Severity is provisional and should be adjusted to the verified scope, impact, and risk methodology.

## Recommendations
- Enforce server-side authentication and authorization on every protected route.
- Use safe input handling and parameterized database queries.
- Store confidential files outside public web directories and gate downloads through authorization checks.
- Use strong, unique document passwords or managed encryption; limit document access.
- Sanitize metadata and internal comments before distributing files.
- Remove backup files from public locations; store backups privately, encrypted, and with controlled access.
- Rotate potentially exposed credentials and review access logs if a real exposure is confirmed.
- Apply least privilege, supported software versions, monitoring, and an incident-response process.

## Evidence / Screenshots

### Authentication Assessment


<img width="1920" height="820" alt="Screenshot 2026-11-28 232537" src="https://github.com/user-attachments/assets/c4367468-2706-41c2-b3d1-757f278d3e4f" />



<p align="center">
  <img src="./Screenshot%202026-11-28%20100734.png" width="90%">
</p>

### PDF Security Assessment

<p align="center">
  <img src="./Screenshot%202026-11-28%20100429.png" width="90%">
</p>

<p align="center">
  <img src="./Screenshot%202026-11-28%20101844.png" width="90%">
</p>


<p align="center">
  <img src="./Screenshot%202026-11-28%20101901.png" width="90%">
</p>

<p align="center">
  <img src="./Screenshot_2026-11-28%20232537.png" width="90%">
</p>

### Metadata Analysis
<p align="center">
  <img src="./Screenshot_2026-11-28_01_06_10.png" width="90%">
</p>


### Legacy Backup Discovery
<p align="center">
  <img src="./Screenshot_2026-11-28_01_07_33.png" width="90%">
</p>


### Database Exposure Assessment
<p align="center">
  <img src="./Screenshot_2026-11-28_01_07_33.png" width="90%">
</p>


## Scope & Ethics
This project is presented as an authorized training-lab exercise. Testing real systems requires explicit written authorization and a defined scope. The public portfolio intentionally avoids operational exploitation instructions and sensitive data.

## Conclusion
The assessment demonstrated how authentication weaknesses, exposed documents, metadata leakage, and legacy backup exposure can combine to create confidentiality risks. Defensive priorities are consistent access control, secure document handling, metadata hygiene, and removal of legacy backups from public infrastructure.

## Credits
Network Walks internship training. Mentor: **Waqas Karim CCIE**.

