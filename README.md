# Week 4 | Black-box Penetration Testing Report

**NetworkWalks Cybersecurity Internship Program: Batch B084**  
**Client:** Mediroza General Hospital (authorized training environment)  
**Classification:** Confidential, instructor / authorized reviewers only  
**Assessment:** Black-box web application penetration test  

> This report documents authorized educational testing. Sensitive values, credentials, exact exploit inputs, internal resource locations and raw recovered files are intentionally omitted. The project  report uses the participant's batch B084. Do not publish without instructor authorization.

## 1. Executive summary

The assessment evaluated authentication, document confidentiality and exposure of internal backup data. The evidence shows access to a restricted patient portal following injection-style authentication testing, retrieval and recovery of three encrypted pathology PDFs, and exposure of an internal SQL backup containing employee and shareholder information. The combined weaknesses undermine confidentiality and demonstrate the importance of layered controls. Overall qualitative risk: **Critical**, primarily because an exposed backup contains extensive sensitive records.

| Outcome | Evidence-supported result |
|---|---|
| Patient reports retrieved and recovered | 3 of 3 |
| Staff records in backup | 30 |
| Shareholder records in backup | 10 |
| Data integrity or availability impact | Not demonstrated |

## 2. Scope and methodology

The project brief authorizes testing of the designated Mediroza web application only. Social engineering, denial of service and testing other systems are excluded. This report relies on participant-provided screenshots and recovered files; no additional live testing was performed during report preparation.

| Tool | Purpose |
|---|---|
| Brave browser | Manual reconnaissance, authentication assessment and evidence capture |
| NetworkWalks Hash Calculator | Identification of PDF encryption and extraction of verification material |
| NetworkWalks Dictionary Attack Lab | Authorized password-strength assessment |
| Built-in dictionary and JTR default wordlist | Candidate lists for document password assessment |
| Kali Linux and QPDF | Local document processing and creation of decrypted copies |
| ExifTool 13.55 | Inspection of PDF metadata |
| PDF document viewer | Verification that recovered reports were readable |

The assessment followed reconnaissance, authentication testing, document recovery, metadata inspection, backup exposure verification and risk reporting. Limitations: no source code, server logs or independent access-control retest were available; the screenshot sequence supports but does not conclusively establish the server-side SQL injection mechanism. The backup is historical and does not establish current employee or shareholder information.

## 3. Findings and proof of exploitation

### F-01 : Apparent injection-related authentication bypass (Milestone 1)

**Severity: High | Status: Observed access; root cause inferred**

The patient portal initially presented a login form and rejected an invalid password. Following injection-style input testing, the screenshots show a restricted report listing with three downloadable encrypted documents. The recovered files corroborate access to the reports. The likely cause is unsafe handling of authentication input (candidate CWE-89); backend confirmation is required. No broader administrative access or database modification was demonstrated.

**Impact:** Exposure of restricted medical documents and patient-identifying information; downstream loss of confidentiality if document passwords are weak.

![Login form](screenshots/login.png)

*Figure 1. Patient portal authentication form.*

![Login testing](screenshots/login-testing.png)

*Figure 2. Authentication input testing to identify potential vulnerabilities.*

![Rejected login](screenshots/login-rejection.png)

*Figure 3. Incorrect-password response during baseline authentication testing.*

![SQL injection testing](screenshots/sql-injection.png)

*Figure 4. SQL injection testing at the patient login interface to assess authentication bypass.*

![Restricted report page heading](screenshots/portal-heading.png)

*Figure 5. Successful access to the restricted patient portal displaying three confidential encrypted PDF laboratory reports.*

### F-02 : Weak PDF password protection (Milestone 2)

**Severity: High | Status: Confirmed by screenshots and recovered files**

The three retrieved documents were identified by the training tool as PDF revision R3, version V2, with 128-bit protection; the lab displayed MD5/RC4-based key derivation. Dictionary testing recovered all three passwords. The first two matched within the built-in 100-entry dictionary; the third matched in a larger JTR default dictionary. QPDF screenshots show creation of three decrypted copies, which were verified as readable, single-page, unencrypted PDFs. This demonstrates weak password selection rather than a cryptanalytic break of the 128-bit key space.

| Report | Candidate list | Match position | Recovered copy |
|---|---|---:|---|
| 1 | Built-in (100) | 1 | Readable |
| 2 | Built-in (100) | 2 | Readable |
| 3 | JTR default (3,556) | 3,546 | Readable |

![Report 1 recovery status](screenshots/pdf1-success.png)

![Report 2 recovery status](screenshots/pdf2-success.png)

![Report 3 recovery status](screenshots/pdf3-success.png)


**Impact:** Disclosure of medical test results, identifiers and demographic information. Offline verification is not constrained by web login rate limits. Candidate password policy weakness (CWE-521) and legacy cryptography warrant separate remediation.

### F-03 : Sensitive internal information in PDF metadata (Milestone 3)

**Severity: Medium | Status: Confirmed by supplied metadata screenshot**

ExifTool inspection of a recovered PDF revealed an internal migration comment referring to a retained database backup, together with author and software information. This unnecessarily exposed operational details and helped explain the discovery of an internal resource. The comment and internal location are withheld from this report copy. Candidate classification: CWE-200.

**Impact:** Internal infrastructure disclosure that compounds other weaknesses; metadata alone does not establish access to the backup.

### F-04 : Web-accessible SQL backup and directory listing (Milestone 3)

**Severity: Critical | Status: Confirmed exposure in browser screenshots and supplied backup**

The evidence shows an indexed legacy directory and a readable SQL backup in the browser. The backup includes staff and shareholder table definitions and populated rows. Review of the supplied text confirmed 30 staff and 10 shareholder records. The directory listing and backup exposure are assessed together because the same sensitive resource is affected. Candidate classification: CWE-530 (backup file exposure) and CWE-548 (directory listing).

| Data category | Exposed fields (values withheld) | Records |
|---|---|---:|
| Staff | Name, role, department, email, phone, national ID, monthly salary in ZAR, joining date | 30 |
| Shareholders | Name, ownership percentage, shares held and share class | 10 |

![Staff schema excerpt](screenshots/staff-schema.png)

*Figure 7. Staff table schema.*

**Impact:** Significant confidentiality loss, potential identity fraud, privacy harm and disclosure of internal financial arrangements. No evidence demonstrates modification of the live database. The backup header is dated 2019 and some records contain later dates; its historical accuracy and currency are unverified.

## 4. Risk rating

Qualitative ratings consider sensitivity, demonstrated access, prerequisites and potential business impact; no numeric CVSS score is claimed without sufficient technical detail.

| ID | Finding | Rating | Rationale |
|---|---|---|---|
| F-01 | Apparent authentication bypass | High | Restricted medical documents were accessible following authentication testing; root cause remains inferred. |
| F-02 | Weak PDF protection | High | All three sensitive documents were recovered using dictionary candidates. |
| F-03 | Metadata disclosure | Medium | Internal information supports further discovery but does not independently grant access. |
| F-04 | Exposed database backup | Critical | Readable backup contains extensive personal and financial data. |

## 5. Recommendations and remediation

| Priority | Finding | Recommended action | Verification criteria |
|---|---|---|---|
| Immediate | F-04 | Remove backups from web-accessible storage; enforce deny-by-default access; disable directory indexing; review access logs and assess potential disclosure. | Unauthorized requests cannot retrieve backups or enumerate restricted directories. |
| Immediate | F-01 | Review authentication code, use parameterized queries, validate input, enforce server-side authorization on all reports, implement secure sessions and generic login errors. | Injection regression tests fail safely; unauthorized users cannot access documents. |
| High | F-02 | Use unique high-entropy secrets and modern PDF encryption where necessary; prefer authenticated secure delivery; replace weakly protected copies. | Reissued files resist the previous dictionary assessment and are accessible only to intended recipients. |
| Medium | F-03 | Strip unnecessary comments and internal metadata at export; review publication pipelines and use metadata allowlists. | Exported documents contain no operational notes or internal paths. |

### Retest and closure

After remediation, perform an authorized retest of authentication, per-document access, backup isolation, directory indexing and PDF export controls. Record evidence of successful fixes and residual risks. No remediation or retest has been verified in the supplied materials.

### Conclusion

The practical objectives of Milestones 1–3 are supported by the supplied evidence. This README constitutes the Milestone 4 report, with confidential evidence summarized and cropped for safe handling. The report demonstrates how authentication, password selection, metadata hygiene and deployment controls can interact to undermine defense in depth.

**Evidence handling:** Raw screenshots, recovered documents and backup data must remain in approved confidential storage. Full evidence may be provided to the instructor through the authorized submission channel.
