
# Linux Security Incident Response Lab

## Project Overview

This project demonstrates a simulated security incident investigation conducted in a Parrot Security OS home lab. The investigation focuses on repeated unauthorized attempts to access a restricted company security report.

The project demonstrates practical SOC analyst skills, including Linux security monitoring, identity and access management, audit log analysis, event correlation, evidence preservation, incident response planning, and technical reporting.

## Incident Summary

| Attribute | Details |
|---|---|
| Incident ID | INC-001 |
| Analyst | Gbolahan Olowonyo |
| Incident Type | Attempted Unauthorized File Access |
| Environment | Parrot Security OS |
| Virtualization | VMware Workstation |
| Proposed Severity | Medium (P3) |
| Account Investigated | employee1 |
| User Group | marketing_team |
| Authorized Group | security_team |
| Affected Asset | /srv/company/security-report.txt |
| Report Date | December 9, 2026 |
| Classification | Simulated Access Control Violation |

## Project Objectives

- Implement and assess Linux file permissions.
- Enforce the principle of least privilege.
- Configure file activity monitoring using Linux Auditd.
- Investigate unauthorized file access attempts.
- Correlate sudo command records with audit events.
- Differentiate successful and failed file access events.
- Preserve and verify investigation evidence using SHA-256.
- Develop an incident containment plan.
- Produce a professional security incident report.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Parrot Security OS | Linux security lab environment |
| VMware Workstation | Virtualized lab environment |
| Linux Auditd | Security auditing and event monitoring |
| ausearch | Audit log searching and investigation |
| sudo logs | User activity investigation |
| Linux CLI | System administration and log analysis |
| SHA-256 | Evidence integrity verification |
| Graphviz | Incident response workflow visualization |
| Nano | Technical documentation |

## Incident Response Workflow

![Incident Response Workflow](diagrams/incident-response-workflow.png)

The investigation followed a structured workflow covering security assessment, incident detection, evidence collection, incident investigation, evidence integrity verification, containment planning, and incident reporting.

## Investigation Methodology

### 1. Security Assessment

Reviewed user identities, group memberships, file ownership, file permissions, and Auditd monitoring rules.

The employee1 account belonged to the marketing_team group, while the restricted security report was assigned to the security_team group.

![Security Assessment](screenshots/02-security-assessment.png)

### 2. Failed Access Investigation

Analyzed Linux audit records to identify unsuccessful attempts to open the restricted security report.

Four failed file-open events involving employee1 were confirmed. The audit records contained permission-denied results, demonstrating that existing file permissions prevented access during the observed tests.

![Failed Access Investigation](screenshots/03-failed-access-investigation.png)

### 3. Successful Access Analysis

Reviewed successful audit events to determine whether the investigated account had successfully opened the restricted file.

No successful file-open events involving employee1 were identified in the collected audit evidence.

Successful system calls were evaluated in context rather than automatically classified as successful access to sensitive information.

![Successful Access Analysis](screenshots/04-successful-access-analysis.png)

### 4. Sudo Activity Investigation

Analyzed sudo command records associated with employee1 and correlated relevant activity with Linux audit events.

Five relevant sudo command invocations were identified.

Sudo command records alone do not establish that a file was successfully accessed. Audit records were used to validate the observed file-open outcomes.

![Sudo Activity Investigation](screenshots/05-sudo-activity-investigation.png)

### 5. Evidence Integrity Verification

SHA-256 hashes were used to verify the integrity of the preserved portfolio evidence.

Verification command:

    sha256sum -c evidence/portfolio-hashes.sha256

All five listed evidence files passed integrity verification.

![Evidence Integrity Verification](screenshots/06-evidence-integrity-verification.png)

## Key Investigation Findings

| Finding | Result |
|---|---|
| Relevant sudo command invocations | 5 |
| Confirmed failed file-open events | 4 |
| Successful file-open events involving employee1 in collected evidence | 0 |
| Confirmed unauthorized disclosure | None |
| Observed access control effectiveness | Effective |
| Proposed incident severity | Medium (P3) |
| Evidence integrity verification | Passed |

The investigation confirmed repeated unauthorized access attempts. However, no unauthorized disclosure was confirmed.

## Investigation Limitations

Earlier activity occurred before Auditd file monitoring was configured.

Consequently, the outcome of all earlier access attempts could not be independently validated.

The absence of successful file-open events in the collected evidence does not conclusively establish that unauthorized access never occurred.

## Proposed Containment and Remediation

- Maintain existing restricted file permissions.
- Maintain separation between marketing_team and security_team.
- Continue Auditd monitoring of sensitive files.
- Implement persistent Auditd rules.
- Preserve investigation evidence and SHA-256 hashes.
- Review employee1 access privileges.
- Escalate repeated unauthorized access attempts for further investigation.

These actions represent proposed containment and remediation measures rather than a claim that every action was implemented.

## Project Structure

    linux-security-incident-response-lab/
    |
    |-- analysis/
    |-- assessment/
    |-- diagrams/
    |-- evidence/
    |-- reports/
    |-- response/
    |-- screenshots/
    |-- README.md

![Project Structure](screenshots/01-project-structure.png)

## Investigation Documentation

- [Security Assessment](assessment/)
- [Investigation Analysis](analysis/)
- [Preserved Evidence](evidence/)
- [Evidence Hashes](evidence/portfolio-hashes.sha256)
- [Containment Plan](response/containment-plan.txt)
- [Final Incident Report](reports/final-incident-report.txt)
- [Lessons Learned](reports/lessons-learned.txt)

## SOC Analyst Skills Demonstrated

- Security incident investigation
- Incident triage and severity classification
- Linux security administration
- Identity and access management
- Least privilege enforcement
- Audit log analysis
- Event correlation
- Unauthorized access detection
- Evidence collection and preservation
- Cryptographic integrity verification
- Containment and remediation planning
- Technical report writing
- Analytical and critical thinking

## Lessons Learned

- Linux file permissions provide an effective layer of access control.
- Group-based access controls help enforce departmental separation.
- Security monitoring should be configured before access testing begins.
- Persistent audit rules improve monitoring continuity.
- Multiple log sources improve investigation accuracy.
- Successful command execution does not necessarily establish successful access to sensitive data.
- Cryptographic hashing supports evidence integrity verification.
- Investigation conclusions must reflect the limitations of available evidence.

## Conclusion

This project demonstrates an end-to-end simulated Linux security incident investigation, from security assessment and unauthorized access detection to evidence analysis, integrity verification, containment planning, and incident reporting.

The investigation highlights the importance of least privilege, continuous security monitoring, event correlation, and evidence-based decision-making in security operations.

## Disclaimer

This project was conducted in a controlled cybersecurity home lab for educational and professional portfolio purposes. The incident, user accounts, and company resources were simulated.

## Author

Gbolahan Olowonyo

CompTIA Security+ Certified | Google Cybersecurity Professional Certificate | Information Security Analyst Training

Aspiring SOC Analyst | Cybersecurity | Security Operations

# Linux Security Incident Response Lab

## Project Overview

This project demonstrates a simulated security incident investigation conducted in a Parrot Security OS home lab. The investigation focuses on repeated unauthorized attempts to access a restricted company security report.

The project demonstrates practical SOC analyst skills, including Linux security monitoring, identity and access management, audit log analysis, event correlation, evidence preservation, incident response planning, and technical reporting.

## Incident Summary

| Attribute | Details |
|---|---|
| Incident ID | INC-001 |
| Analyst | Gbolahan Olowonyo |
| Incident Type | Attempted Unauthorized File Access |
| Environment | Parrot Security OS |
| Virtualization | VMware Workstation |
| Proposed Severity | Medium (P3) |
| Account Investigated | employee1 |
| User Group | marketing_team |
| Authorized Group | security_team |
| Affected Asset | /srv/company/security-report.txt |
| Report Date | December 9, 2026 |
| Classification | Simulated Access Control Violation |

## Project Objectives

- Implement and assess Linux file permissions.
- Enforce the principle of least privilege.
- Configure file activity monitoring using Linux Auditd.
- Investigate unauthorized file access attempts.
- Correlate sudo command records with audit events.
- Differentiate successful and failed file access events.
- Preserve and verify investigation evidence using SHA-256.
- Develop an incident containment plan.
- Produce a professional security incident report.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Parrot Security OS | Linux security lab environment |
| VMware Workstation | Virtualized lab environment |
| Linux Auditd | Security auditing and event monitoring |
| ausearch | Audit log searching and investigation |
| sudo logs | User activity investigation |
| Linux CLI | System administration and log analysis |
| SHA-256 | Evidence integrity verification |
| Graphviz | Incident response workflow visualization |
| Nano | Technical documentation |

## Incident Response Workflow

![Incident Response Workflow](diagrams/incident-response-workflow.png)

The investigation followed a structured workflow covering security assessment, incident detection, evidence collection, incident investigation, evidence integrity verification, containment planning, and incident reporting.

## Investigation Methodology

### 1. Security Assessment

Reviewed user identities, group memberships, file ownership, file permissions, and Auditd monitoring rules.

The employee1 account belonged to the marketing_team group, while the restricted security report was assigned to the security_team group.

![Security Assessment](screenshots/02-security-assessment.png)

### 2. Failed Access Investigation

Analyzed Linux audit records to identify unsuccessful attempts to open the restricted security report.

Four failed file-open events involving employee1 were confirmed. The audit records contained permission-denied results, demonstrating that existing file permissions prevented access during the observed tests.

![Failed Access Investigation](screenshots/03-failed-access-investigation.png)

### 3. Successful Access Analysis

Reviewed successful audit events to determine whether the investigated account had successfully opened the restricted file.

No successful file-open events involving employee1 were identified in the collected audit evidence.

Successful system calls were evaluated in context rather than automatically classified as successful access to sensitive information.

![Successful Access Analysis](screenshots/04-successful-access-analysis.png)

### 4. Sudo Activity Investigation

Analyzed sudo command records associated with employee1 and correlated relevant activity with Linux audit events.

Five relevant sudo command invocations were identified.

Sudo command records alone do not establish that a file was successfully accessed. Audit records were used to validate the observed file-open outcomes.

![Sudo Activity Investigation](screenshots/05-sudo-activity-investigation.png)

### 5. Evidence Integrity Verification

SHA-256 hashes were used to verify the integrity of the preserved portfolio evidence.

Verification command:

    sha256sum -c evidence/portfolio-hashes.sha256

All five listed evidence files passed integrity verification.

![Evidence Integrity Verification](screenshots/06-evidence-integrity-verification.png)

## Key Investigation Findings

| Finding | Result |
|---|---|
| Relevant sudo command invocations | 5 |
| Confirmed failed file-open events | 4 |
| Successful file-open events involving employee1 in collected evidence | 0 |
| Confirmed unauthorized disclosure | None |
| Observed access control effectiveness | Effective |
| Proposed incident severity | Medium (P3) |
| Evidence integrity verification | Passed |

The investigation confirmed repeated unauthorized access attempts. However, no unauthorized disclosure was confirmed.

## Investigation Limitations

Earlier activity occurred before Auditd file monitoring was configured.

Consequently, the outcome of all earlier access attempts could not be independently validated.

The absence of successful file-open events in the collected evidence does not conclusively establish that unauthorized access never occurred.

## Proposed Containment and Remediation

- Maintain existing restricted file permissions.
- Maintain separation between marketing_team and security_team.
- Continue Auditd monitoring of sensitive files.
- Implement persistent Auditd rules.
- Preserve investigation evidence and SHA-256 hashes.
- Review employee1 access privileges.
- Escalate repeated unauthorized access attempts for further investigation.

These actions represent proposed containment and remediation measures rather than a claim that every action was implemented.

## Project Structure

    linux-security-incident-response-lab/
    |
    |-- analysis/
    |-- assessment/
    |-- diagrams/
    |-- evidence/
    |-- reports/
    |-- response/
    |-- screenshots/
    |-- README.md

![Project Structure](screenshots/01-project-structure.png)

## Investigation Documentation

- [Security Assessment](assessment/)
- [Investigation Analysis](analysis/)
- [Preserved Evidence](evidence/)
- [Evidence Hashes](evidence/portfolio-hashes.sha256)
- [Containment Plan](response/containment-plan.txt)
- [Final Incident Report](reports/final-incident-report.txt)
- [Lessons Learned](reports/lessons-learned.txt)

## SOC Analyst Skills Demonstrated

- Security incident investigation
- Incident triage and severity classification
- Linux security administration
- Identity and access management
- Least privilege enforcement
- Audit log analysis
- Event correlation
- Unauthorized access detection
- Evidence collection and preservation
- Cryptographic integrity verification
- Containment and remediation planning
- Technical report writing
- Analytical and critical thinking

## Lessons Learned

- Linux file permissions provide an effective layer of access control.
- Group-based access controls help enforce departmental separation.
- Security monitoring should be configured before access testing begins.
- Persistent audit rules improve monitoring continuity.
- Multiple log sources improve investigation accuracy.
- Successful command execution does not necessarily establish successful access to sensitive data.
- Cryptographic hashing supports evidence integrity verification.
- Investigation conclusions must reflect the limitations of available evidence.

## Conclusion

This project demonstrates an end-to-end simulated Linux security incident investigation, from security assessment and unauthorized access detection to evidence analysis, integrity verification, containment planning, and incident reporting.

The investigation highlights the importance of least privilege, continuous security monitoring, event correlation, and evidence-based decision-making in security operations.

## Disclaimer

This project was conducted in a controlled cybersecurity home lab for educational and professional portfolio purposes. The incident, user accounts, and company resources were simulated.

## Author

Gbolahan Olowonyo

CompTIA Security+ Certified | Google Cybersecurity Professional Certificate | Information Security Analyst Training

Aspiring SOC Analyst | Cybersecurity | Security Operations
