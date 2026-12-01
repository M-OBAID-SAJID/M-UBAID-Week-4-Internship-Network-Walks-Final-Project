# 🏥 Mediroza General Hospital — Web Application Penetration Test

[![Status](https://img.shields.io/badge/status-completed-brightgreen)]()
[![Engagement](https://img.shields.io/badge/batch-B082%20%7C%20Week%204-blue)]()
[![Classification](https://img.shields.io/badge/classification-confidential-red)]()
[![License](https://img.shields.io/badge/scope-authorized%20testing%20only-lightgrey)]()

> An educational, fully authorized black-box penetration test of a simulated hospital patient portal — from a single `robots.txt` entry to a complete database compromise.

---

## 📌 Overview

This repository documents a web application penetration test performed against **Mediroza General Hospital**'s patient portal (`medirozahospital.com`) as part of the **Networkwalks Batch B082, Week 4** training engagement. The assessment traces one continuous attack chain: reconnaissance → authentication bypass → data exfiltration → metadata analysis → full backend compromise.

**Target:** `https://medirozahospital.com`
**Engagement type:** Black-box web application pentest
**Authorization:** Conducted with explicit written permission, for educational purposes only

---

## ⚠️ Disclaimer

> This project is for **educational purposes only**, performed in a **controlled, authorized lab environment** provided by Networkwalks. The techniques documented here must **never** be used against any system without explicit written permission from its owner. Unauthorized access to computer systems is illegal.

---

## 🧭 Attack Chain at a Glance

```
robots.txt disclosure
        │
        ▼
/patient/login.php discovered
        │
        ▼
Username enumeration  ──► confirms "admin" exists
        │
        ▼
SQL Injection (admin' --)  ──► authentication bypass
        │
        ▼
3 encrypted patient reports downloaded
        │
        ▼
Weak passwords cracked (wordlist + JTR list)
        │
        ▼
PDF metadata reveals "/old" backup hint (j.malik)
        │
        ▼
/old/ directory listing exposed
        │
        ▼
mediroza_db_backup_2019.sql downloaded
        │
        ▼
Staff salaries + shareholder data fully exposed
```

---

## 🧩 Methodology

| Milestone | Phase | Summary |
|---|---|---|
| **1** | Initial Access | Recon via `robots.txt`, login page discovery, username enumeration, SQL injection login bypass |
| **2** | Crack the Encryption | Hash extraction and password cracking of 3 downloaded patient report PDFs |
| **3** | Deep Reconnaissance | Metadata analysis (`exiftool`) linking back to the `robots.txt` clue, exposed backup directory, database backup download |
| **4** | Reporting | Consolidated findings, risk ratings, and remediation recommendations |

---

## 🔎 Findings Summary

| # | Vulnerability | Location | Risk |
|---|---|---|:---:|
| 1 | Username enumeration on login page | `/patient/login.php` | 🟡 Medium |
| 2 | SQL injection — authentication bypass | `/patient/login.php` | 🔴 Critical |
| 3 | Encrypted PDFs accessible after login bypass | `/patient/reports/` | 🟠 High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | 🟠 High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | 🟡 Medium |
| 6 | Forgotten backup folder, directory listing enabled | `/old/` | 🔴 Critical |
| 7 | Confidential staff & shareholder data in plaintext | `/old/mediroza_db_backup_2019.sql` | 🔴 Critical |

**Severity breakdown:** 🔴 3 Critical · 🟠 2 High · 🟡 2 Medium

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| `curl` | Fetching `robots.txt` and probing endpoints |
| Browser / manual testing | Login form enumeration & SQL injection testing |
| Networkwalks Hash Calculator | Extracting `$pdf$` hashes from encrypted PDFs |
| Networkwalks Password Cracker | Wordlist-based password recovery |
| `qpdf` | Decrypting password-protected PDFs |
| `exiftool` | Extracting hidden document metadata |
| `wget` | Downloading the exposed database backup |
| ChatGPT / AI assistant | Converting raw SQL `INSERT` statements into readable tables |

---

## 🩹 Key Recommendations

- **Authentication:** Return identical, generic error messages for invalid usernames and passwords; use parameterized queries everywhere.
- **Access control:** Store reports outside the web root and enforce server-side authorization independent of login.
- **Data protection:** Enforce strong, system-generated passwords on distributed files; strip metadata before release (`exiftool -all=`).
- **Server hygiene:** Disable directory listing; remove forgotten/legacy backups from public web folders; encrypt backups at rest.

---

## 📄 Full Report

The complete, formatted penetration testing report — including detailed evidence, impact analysis, and remediation guidance for every finding — is available here:

📎 **[`Mediroza_Pentest_Report.docx`](./Mediroza_Pentest_Report.docx)**

---

## 👤 Author

**M Obaid**
BS Information Technology · Cyber Security
Networkwalks Pentest Training — Batch B082

---

<p align="center"><i>Produced for educational purposes only. Target systems were authorized for testing.</i></p>
