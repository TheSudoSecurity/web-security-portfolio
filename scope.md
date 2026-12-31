# Web Security Testing - Scope Document

**Project:** SecureLab Personal Web Security Lab  
**Document Version:** 1.0  
**Status:** Active  
**Environment:** Kali Linux / Docker  
**Document Owner:** Lab Owner

---

## 1. Scope Statement

This document defines the authorized scope, testing limitations, testing window, and emergency stop conditions for my personal Web Penetration Testing laboratory.

The purpose of this laboratory is to practice Web Application Security Testing, identify common vulnerabilities, and develop practical Application Security skills.

All active security testing must be limited to systems and services explicitly controlled by the lab owner.

No third-party systems, public websites, or production environments are authorized by this document.

## 2. Laboratory Environment

| Component | Description |
|---|---|
| Operating System | Kali Linux |
| Container Platform | Docker |
| Testing Proxy | Burp Suite Community Edition |
| Browser | Firefox / Burp Browser |
| Documentation | Markdown / GitHub |
| Network Environment | Local Docker Network |

## 3. In-Scope Assets

The following asset is explicitly authorized for testing within this personal laboratory.

| Asset Name | URL / Address | Environment | Status |
|---|---|---|---|
| SecureLab Web Application | `http://127.0.0.1:3000` | Local Docker Lab | In Scope |

**Authorized Activities:**

- Web Application Reconnaissance within the local lab.
- Authentication and Session Management Testing.
- Access Control Testing.
- IDOR Testing using synthetic accounts.
- Input Validation Testing.
- XSS Testing.
- SQL Injection Testing within the isolated lab.
- HTTP Request and Response Analysis.

## 4. Out-of-Scope Assets

The following assets and environments are explicitly excluded.

| Asset Name | URL / Address | Owner | Status |
|---|---|---|---|
| External Production Website | `https://production.example.test` | Third Party | Out of Scope |

**Excluded Activities and Assets:**

- Public websites and external systems.
- Production databases and services.
- Third-party infrastructure.
- Real customer accounts and personal information.
- Denial of Service (DoS / DDoS).
- Unapproved Brute Force Testing.
- Destructive operations.
- Testing outside the approved laboratory environment.

Discovery of an external asset does not grant permission to test it.

## 5. Testing Window

Testing is permitted only while the personal laboratory is intentionally running and under the lab owner's control.

| Parameter | Policy |
|---|---|
| Start Time | When the lab is intentionally started |
| End Time | When the lab is stopped |
| Time Zone | Local System Time |
| Testing Days | As scheduled by the lab owner |

No active testing is permitted against external systems outside this laboratory.

## 6. Testing Limitations

The following restrictions must be respected:

1. Only explicitly authorized laboratory assets may be tested.
2. All test accounts must use synthetic data.
3. Real customer information must never be used.
4. Destructive testing and service disruption are prohibited.
5. Docker services must not be unnecessarily exposed to the local network.
6. Database services must not be publicly exposed.
7. Testing must remain within the defined asset and activity scope.
8. Any new asset must be reviewed and explicitly added to the scope before active testing.
9. All findings and test evidence must be stored securely.
10. No sensitive credentials, tokens, or private information may be committed to GitHub.

## 7. Stop Conditions

Testing must be stopped immediately or the affected activity must be suspended when any of the following conditions occur:

- Unexpected service disruption or instability.
- Accidental access to real user information.
- Unexpected access to an external or production system.
- Exposure of sensitive credentials or confidential information.
- Unexpected interaction with third-party services.
- Discovery of an active security incident.
- Any condition that could cause data loss or system damage.

### Emergency Response Procedure

When a stop condition occurs:

1. Stop the affected testing activity.
2. Avoid further access to sensitive data.
3. Preserve only the minimum necessary evidence safely.
4. Record the time and circumstances of the event.
5. Review the laboratory configuration.
6. Resume testing only after the issue has been resolved and the required authorization is confirmed.

## 8. Data Handling

- Use synthetic data exclusively.
- Do not import real customer databases.
- Do not store real passwords or credentials.
- Do not commit sensitive Burp Suite project files.
- Remove temporary test data when no longer needed.
- Keep security evidence inside the controlled laboratory.

## 9. Authorization Statement

This document authorizes testing only within the personal laboratory assets controlled by the document owner.

It does not grant permission to test any external website, third-party infrastructure, production environment, or system belonging to another organization.

Any expansion of the testing scope requires separate, explicit authorization from the relevant asset owner or an authorized representative.

---

**End of Scope Document**

**Project:** SecureLab  
**Version:** 1.0
