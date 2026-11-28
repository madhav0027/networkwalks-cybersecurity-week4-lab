# NetworkWalks Week 4 | Black-Box Penetration Testing Report

**Milestone 4: Final Assessment Report**  
**Assessment target:** Mediroza General Hospital training target  
**Prepared by:** Madhav Pathak
**Programme:** NetworkWalks Cybersecurity Programme  
**Assessment approach:** Black-box web application assessment  
**Status:** Technical milestones M1–M3 reported complete; M4 final documentation

> **Training exercise notice:** This report documents a fictional NetworkWalks training scenario. The target, records, and findings are exercise material, not claims about a real hospital or real individuals. The tutor has approved sharing the exercise evidence, and supporting screenshots are embedded directly below.

---

## 1. Executive Summary

This report consolidates the reconnaissance, application assessment, document-security testing, and sensitive-data exposure activities completed during the NetworkWalks Week 4 black-box penetration testing exercise.

The assessment began with domain and web reconnaissance. The observed web service used LiteSpeed, redirected HTTP traffic to HTTPS, and disclosed some implementation details through its responses. Automated technology fingerprinting and WAF-detection results were inconsistent, so application mapping was continued manually through Burp Suite.

During application testing, the patient login workflow returned a database syntax error when supplied with unexpected input. A subsequent controlled test produced an HTTP redirect to the patient portal without a valid password. This behaviour demonstrated an SQL injection condition capable of bypassing the application's authentication check.

The portal exposed three password-protected PDF reports. Password recovery was performed against the exercise files, and all three documents were subsequently opened as part of the milestone work. Reviewing document properties and embedded comments led to an old/legacy location associated with database-related material. The exercise evidence records subsequent discovery of staff and shareholder information at that location.

The principal security concern is the combination of weak input handling and insufficient protection of sensitive resources. An authentication weakness can provide a route into restricted application functionality; weak document passwords and exposed legacy material can then increase the impact of that access.

**Overall qualitative assessment: Critical.** This is a qualitative assessment based on the sensitivity of the exercise data and the demonstrated authentication bypass and subsequent data exposure. No CVSS score was calculated.

### Milestone Status

| Milestone | Objective | Outcome |
|---|---|---|
| **M1** | Locate three confidential PDF lab reports | Completed |
| **M2** | Recover access to all three protected PDFs | Completed |
| **M3** | Identify the further critical data exposure | Completed |
| **M4** | Produce the consolidated professional report | Documented in this README |

---

## 2. Scope and Rules of Engagement

### 2.1 Authorised Scope

- **Target:** The Mediroza General Hospital hostname specified in the NetworkWalks exercise brief.
- **Assessment type:** Black-box assessment of the assigned web application.
- **Environment:** NetworkWalks-provided training environment (target isolation confirmed by tutor).
- **Assessment period:** Five days, according to the exercise brief.
- **Permitted objectives:** The three technical milestones described in the assignment and preparation of the final report.

### 2.2 Out of Scope

The assessment was limited to the assigned target. DNS references to mail providers, hosting control-panel services, third-party platforms, or other associated infrastructure were treated as reconnaissance context only and were not treated as permission to test those systems.

The exercise did not authorise denial-of-service activity, social engineering, persistence, testing unrelated infrastructure, or accessing systems outside the defined target.

### 2.3 Evidence Handling

Evidence is limited to what is necessary to demonstrate each finding. Patient-style records, staff details, shareholder information, passwords, session cookies, and database contents are redacted from this public documentation.

---

## 3. Scope and Methodology

The assessment followed a black-box workflow informed by the general principles of PTES and the OWASP Web Security Testing Guide (WSTG).

### 3.1 Environment & Tooling

- **Operating System:** Kali Linux virtual machine running in VMware (NAT network mode)
- **Web Proxy:** Burp Suite Community Edition for manual web application mapping and request inspection
- **Metadata & Document Analysis:** ExifTool, `strings`, and `qpdf`
- **Password Recovery:** John the Ripper for offline password recovery against the supplied exercise documents
- **Reconnaissance & Enumeration:** `whois`, `whatweb`, `nslookup`, `dnsrecon`, `curl`, and `wafw00f`

### 3.2 Assessment Phases

1. **Reconnaissance:** Domain registration, DNS records, HTTP response headers, technology fingerprinting, and WAF behaviour.
2. **Application mapping:** Manual browsing and review of the Burp Suite site map to identify application routes and login surfaces.
3. **Authentication testing:** Review of the patient login request and response behaviour, including database error disclosure and authentication-bypass validation.
4. **Document assessment:** Identification of the three exercise PDFs, extraction of password hashes, offline password recovery, and verification that the documents could be opened.
5. **Metadata and exposure review:** Inspection of document metadata and embedded comments, followed by review of the legacy location identified during the exercise.
6. **Reporting:** Consolidation of evidence, impact, risk, and remediation recommendations.

> **Note on automated tooling:** WhatWeb and Wafw00f produced inconsistent responses, including a `403` response in one fingerprinting attempt and differing WAF identification results. These observations were treated as evidence of variable request handling rather than definitive proof of an effective WAF configuration.

---

## 4. Findings and Proof of Exploitation

The findings below describe the behaviour documented during the training exercise. Sensitive values and operational exploit strings are intentionally omitted from this public report.

### F-01 — SQL Injection Leading to Patient-Portal Authentication Bypass

- **Severity:** Critical  
- **Affected component:** Patient login workflow  
- **Category:** Injection / Authentication failure  

**Observation**

The patient login workflow returned a database syntax error when unexpected input was submitted in the username field, indicating that user-controlled input was reaching a database query unsafely. A subsequent controlled test produced an HTTP `302` redirect to the patient portal despite the absence of a valid password, demonstrating an authentication bypass.


**Impact**

An unauthenticated user could gain access to functionality intended for authenticated patients. In this exercise, that access provided a direct route to the three protected PDF reports. In a production environment, this weakness would expose sensitive personal and medical records.

**Recommendation**

- Use parameterised queries / prepared statements for every database operation involving user input.
- Avoid constructing SQL statements through string concatenation.
- Apply server-side input validation as a secondary control, not as a substitute for parameterisation.
- Return generic authentication errors to users and log detailed database errors securely on the server.
- Review all login and search endpoints for the same unsafe query pattern.
- Rotate or invalidate sessions after authentication state changes and enforce server-side authorisation checks on every protected resource.

**Reference:** [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

### F-02 — Weak Password Protection on PDF Reports

- **Severity:** High  
- **Affected assets:** Three exercise PDF lab reports  
- **Category:** Weak cryptographic protection / Weak password strength  

**Observation**

The three password-protected exercise PDFs were processed locally. Password hashes were extracted and tested offline using John the Ripper, resulting in successful password recovery and access to all three documents.


**Impact**

Password-protected documents secured with weak or guessable passwords are vulnerable to offline password recovery. Once cracked, the contents can be read outside the application, bypassing controls that rely solely on document passwords.

**Recommendation**

- Do not rely on PDF passwords as the primary access-control mechanism for sensitive records.
- Store sensitive documents behind authenticated, role-based application access controls.
- Use strong, unique, randomly generated document passwords where document-level encryption is required.
- Distribute document passwords through a separate, controlled channel.
- Review whether sensitive reports need to be downloadable, and implement access logging where appropriate.

---

### F-03 — Sensitive Information Exposed Through Document Metadata and a Legacy Location

- **Severity:** Critical  
- **Affected component:** `/old` location associated with database-related material  
- **Category:** Sensitive information exposure / Inadequate protection of backup material  

**Observation**

During review of the exercise PDFs, document properties and embedded comments were examined alongside the visible content. A metadata/comment clue in one of the reports pointed to an unlinked `/old` legacy location associated with database-related material, where staff and shareholder information was exposed.

*(Database contents, names, salary figures, shareholder details, credentials, and exact resource paths are intentionally omitted.)*

**Proof of Exploitation**


**Impact**

Legacy backups and unreferenced directories can expose sensitive internal records outside normal application controls. Depending on the contents, unauthorised access can lead to disclosure of employee records, compensation figures, shareholder data, and database credentials.

**Recommendation**

- Remove database backups, exports, and legacy files from web-accessible directories.
- Store backups in access-controlled locations unreachable from the public internet.
- Enforce least-privilege access and deny directory listing by default.
- Remove sensitive metadata and embedded comments from documents before distribution.
- Rotate any credentials potentially exposed in legacy files and audit access logs.
- Establish a documented backup-retention and secure-deletion policy.

---

### F-04 — Missing or Incomplete HTTP Security Headers

- **Severity:** Low (hardening observation; not independently exploited)  
- **Affected component:** Public web response  
- **Category:** Security configuration  

**Observation**

The recorded `curl` response showed an HTTP-to-HTTPS redirect followed by a `200 OK` HTTPS response from a LiteSpeed server. The response omitted several recommended browser security headers, including `Strict-Transport-Security`, `Content-Security-Policy`, and `X-Frame-Options`.


**Recommendation**

Configure and test the following security headers across application routes:

- `Strict-Transport-Security` (HSTS) once HTTPS deployment is verified across all hostnames.
- `Content-Security-Policy` (CSP) to mitigate content-injection and XSS risks.
- `X-Content-Type-Options: nosniff` to prevent MIME-type sniffing.
- `X-Frame-Options` and/or CSP `frame-ancestors` to prevent clickjacking.
- `Referrer-Policy` and `Permissions-Policy` as appropriate.

---

## 5. Risk Rating Summary

The ratings below are qualitative and based on observed exercise outcomes, potential impact, and data sensitivity (no CVSS score was calculated).

| ID | Finding | Rating | Rationale |
|---|---|---|---|
| **F-01** | SQL injection leading to authentication bypass | **Critical** | Authentication controls were bypassed and restricted portal functionality was reached |
| **F-02** | Weak password protection on PDF reports | **High** | Offline password recovery enabled access to all three exercise documents |
| **F-03** | Sensitive information exposed through metadata / legacy location | **Critical** | Exercise evidence records access to database-related material and staff/shareholder information |
| **F-04** | Missing or incomplete HTTP security headers | **Low** | Browser-side hardening opportunity; no direct exploit was demonstrated |

### Overall Assessment

The combined chain of weaknesses creates a critical overall risk. The SQL injection flaw provides an initial unauthenticated route into restricted functionality, while weak document passwords and exposed legacy material escalate the impact to full disclosure of sensitive internal records.

---

## 6. Recommendations and Remediation Priorities

| Priority | Recommended Action | Related Finding |
|---|---|---|
| **Immediate** | Correct unsafe database query construction using prepared statements; review all similar endpoints | F-01 |
| **Immediate** | Restrict access to the legacy location and remove exposed backups or exports from web-accessible paths | F-03 |
| **Immediate** | Rotate credentials if any database or application secrets were present in exposed material; review access logs | F-03 |
| **High** | Enforce server-side authorisation checks for every report and record request | F-01, F-02 |
| **High** | Replace weak document passwords and review the use of PDF encryption for sensitive records | F-02 |
| **High** | Review backup storage, migration procedures, retention, and secure deletion | F-03 |
| **Medium** | Remove verbose database errors from user-facing responses and improve secure server-side logging | F-01 |
| **Medium** | Strip unnecessary metadata and embedded comments from distributed documents | F-03 |
| **Low** | Implement and validate appropriate HTTP security headers | F-04 |

---

## 7. Limitations

- Risk ratings are qualitative; no formal CVSS vector or numerical score was calculated.
- Testing was constrained to the five-day exercise window and authorised black-box scope.

---

## 8. Conclusion

The Week 4 exercise demonstrated how a black-box assessment can progress from external reconnaissance to application-level testing and secondary sensitive-data exposure.

The most significant finding was the SQL injection authentication bypass in the patient login workflow. Subsequent document analysis showed that weak PDF passwords undermine file-level protection, while metadata and legacy-directory review can expose sensitive records hidden outside the primary application interface. Remediation should prioritise patching the SQL injection vulnerability and removing exposed legacy files before implementing broader hardening controls.

---

![SQL Syntax Error Response](1.png)
![Authentication Bypass HTTP 302 Redirect](2.png)
![Authenticated Patient Portal Access](3.png)

![SQL Syntax Error Response](4.png)
![Authentication Bypass HTTP 302 Redirect](5.png)
![Authenticated Patient Portal Access](6.png)

![SQL Syntax Error Response](7.png)
![Authentication Bypass HTTP 302 Redirect](8.png)
![Authenticated Patient Portal Access](9.png)

![Authenticated Patient Portal Access](10.png)

## 10. References

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Cheat Sheet Series – SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Cheat Sheet Series – Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Cheat Sheet Series – Cryptographic Storage](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [CWE-200: Exposure of Sensitive Information](https://cwe.mitre.org/data/definitions/200.html)
