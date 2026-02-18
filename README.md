# ISO/IEC 27001:2022 Risk Assessment – Linked to Asset Register

## Project Overview

This project builds on the ISO/IEC 27001 Asset Register for a simulated UK-based financial services SME.  

The objective is to evaluate threats and vulnerabilities against the 15 identified assets, quantify risk levels, and create a risk treatment plan. This aligns with ISO/IEC 27001:2022 Clauses 6.1 (Risk Assessment) and Annex A controls.  

It demonstrates practical Information Security Analyst skills including risk identification, scoring, prioritisation, control mapping, and executive reporting.

---

## Methodology

Risk Score = Likelihood (1–5) x Impact (1–5)  
Risk Levels:
- 1–5 → Low  
- 6–12 → Medium  
- 15–25 → High  

Assets were assessed individually, with threats and vulnerabilities mapped to ISO 27001 controls.

---

## Standards Referenced

- ISO/IEC 27001:2022  
- ISO/IEC 27002:2022  
- UK GDPR (for regulated data impact)

# Risk Assessment Methodology

### Steps:

1. **Asset Identification:** Use the 15 assets documented in the Asset Register.
2. **Threat Identification:** Identify potential threats (e.g., phishing, ransomware, insider misuse, DDoS).
3. **Vulnerability Identification:** Identify weaknesses in systems, processes, or controls.
4. **Likelihood Assessment:** Rate probability of threat exploiting the vulnerability (1–5 scale).
5. **Impact Assessment:** Rate potential business impact (1–5 scale) considering financial, operational, regulatory, and reputational consequences.
6. **Risk Scoring:** Multiply Likelihood x Impact.
7. **Risk Level Classification:** Assign Low, Medium, or High.
8. **Treatment Recommendation:** Propose risk reduction, mitigation, or acceptance strategies.

---

### Notes:

- Risk assessment is **asset-centric**, directly linked to ownership, classification, and criticality from the Asset Register.
- This methodology follows ISO/IEC 27005 risk management guidance.

# Risk Register (Linked to Asset Register)

| Risk ID | Asset ID | Asset Name | Threat | Vulnerability | Likelihood | Impact | Risk Score | Risk Level | Treatment Recommendation | Owner |
|---------|----------|------------|--------|---------------|------------|--------|------------|------------|--------------------------|-------|
| R001 | A001 | Customer Financial Database | Phishing attack | No MFA | 4 | 5 | 20 | High | Enforce MFA, phishing awareness training | IT Manager |
| R002 | A006 | Azure Virtual Machines | Unauthorised access | Weak monitoring | 4 | 4 | 16 | High | Implement centralized monitoring, review access controls | Security Lead |
| R003 | A002 | CRM Application | Insider misuse | Excessive permissions | 3 | 4 | 12 | Medium | Conduct quarterly access reviews, enforce least privilege | Operations Manager |
| R004 | A007 | Corporate Laptops | Malware infection | No EDR | 3 | 4 | 12 | Medium | Deploy Endpoint Detection & Response | IT Manager |
| R005 | A004 | Employee HR Records | Data leakage | Weak access controls | 3 | 4 | 12 | Medium | Encrypt sensitive HR data, enforce access approvals | HR Manager |
| R006 | A011 | Backup Storage Repository | Backup corruption or ransomware | No regular integrity testing | 4 | 5 | 20 | High | Implement automated backup verification, offline copies | IT Manager |
| R007 | A015 | Corporate Website | DDoS attack | No WAF | 2 | 3 | 6 | Medium | Deploy Web Application Firewall and monitoring | Marketing Lead |
| R008 | A003 | Microsoft 365 Tenant | Credential compromise | Lack of conditional access policies | 4 | 4 | 16 | High | Configure conditional access and alerting | IT Manager |
| R009 | A009 | Active Directory | Privilege escalation | Weak password policies | 3 | 5 | 15 | High | Enforce strong password policy, implement privileged account monitoring | IT Manager |
| R010 | A010 | Email Exchange Online | Phishing / spoofing | No email threat protection | 4 | 4 | 16 | High | Enable anti-phishing, anti-spam, and monitoring | IT Manager |
| R011 | A013 | VPN Gateway | Unauthorised access | Weak authentication | 3 | 4 | 12 | Medium | Enforce MFA, restrict access by IP | IT Manager |
| R012 | A014 | Endpoint Protection Platform | Failure to detect malware | Outdated signatures | 3 | 3 | 9 | Medium | Schedule automatic updates, central monitoring | IT Manager |
| R013 | A008 | Network Firewall | Misconfiguration | No periodic audit | 3 | 4 | 12 | Medium | Implement quarterly firewall audits | IT Manager |
| R014 | A005 | Financial Reporting System | Data tampering | Inadequate change controls | 3 | 5 | 15 | High | Implement version control and approval workflows | Finance Manager |
| R015 | A012 | SharePoint Online | Unauthorized access | Excessive sharing permissions | 3 | 4 | 12 | Medium | Review sharing policies, apply least privilege | IT Manager |

# Detailed Risk Analysis – Sample Highlights

### R001 – Credential Compromise (Customer Financial Database)
- **Threat:** Phishing attack
- **Vulnerability:** No MFA
- **Likelihood:** 4
- **Impact:** 5
- **Risk Score:** 20 (High)
- **Business Impact:** Breach of financial customer data, regulatory fines, reputational damage
- **Recommended Controls:** Enforce MFA, conduct phishing awareness training
- **ISO Control Reference:** A.5.15 Access Control

### R006 – Backup Storage Repository Failure
- **Threat:** Backup corruption or ransomware
- **Vulnerability:** No regular integrity testing
- **Likelihood:** 4
- **Impact:** 5
- **Risk Score:** 20 (High)
- **Business Impact:** Potential permanent loss of business-critical data
- **Recommended Controls:** Implement automated verification, maintain offline copies
- **ISO Control Reference:** A.8.3.3 Media Handling

# Risk Treatment Plan

| Risk ID | Treatment Strategy | ISO Control Reference | Owner | Target Date |
|---------|------------------|--------------------|-------|------------|
| R001 | Risk Reduction | A.5.15 | IT Manager | 30 Days |
| R002 | Risk Mitigation | A.8.16 | Security Lead | 60 Days |
| R006 | Risk Mitigation | A.8.3.3 | IT Manager | 30 Days |
| R009 | Risk Reduction | A.9.2 | IT Manager | 60 Days |
| R014 | Risk Mitigation | A.12.5.1 | Finance Manager | 60 Days |

# Executive Summary

A structured risk assessment was conducted against 15 organisational assets from the Asset Register.

**Key Findings:**
- 6 High risks, 7 Medium risks, 2 Low risks
- Critical exposures: MFA enforcement, backup integrity, monitoring gaps, excessive permissions

**Immediate Recommendations:**
1. Enforce Multi-Factor Authentication for critical systems
2. Implement backup integrity checks and offline storage
3. Conduct access reviews and least-privilege enforcement
4. Deploy monitoring and alerting on critical systems

The risk assessment provides a foundation for ISO 27001 compliance, informs the risk treatment plan, and supports future internal audits.
