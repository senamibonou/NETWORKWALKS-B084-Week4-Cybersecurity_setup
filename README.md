# Penetration Test Report – target.com

Penetration test performed in **Black Box** mode, as part of an internship at **NetworkWalks**.

> ⚠️ The target's real name has been replaced with `target.com` throughout this report. Personal and financial data discovered during the test (names, salaries, shareholder information, etc.) are described by category only, with no nominative detail.

## 1. Mission Information

- **Target**: target.com
- **Test type**: Black Box
- **Authorized scope**: target.com domain (web only)
- **Performed by**: *(your name / NetworkWalks internship)*

## 2. Methodology

The test was carried out in black box mode following a structured approach: reconnaissance (passive and active), application mapping, vulnerability research, and documentation of results.

## 3. Reconnaissance

### 3.1 WHOIS and DNS
A WHOIS lookup on **target.com** revealed that the domain is hosted at **Namecheap**, on a **shared hosting** infrastructure (nameservers `dns1.namecheaphosting.com`).

This finding called for particular caution regarding the intensity of active testing, so as not to impact other tenants hosted on the same infrastructure.

### 3.2 Web server identification
```bash
curl -I https://target.com
```
The `Server: LiteSpeed` and `X-Turbo-Charged-By: LiteSpeed` headers confirm the use of the **LiteSpeed (LSWS)** web server, consistent with the Namecheap infrastructure. No application technology (CMS, framework) could be identified at this stage.

### 3.3 robots.txt analysis
```bash
curl -s https://target.com/robots.txt
```
```
# robots.txt
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://target.com/sitemap.xml
```
This file revealed the existence of three sensitive directories (`/patient/`, `/staff/`, `/old/`), making them easier for an attacker to discover — this file provides no security control whatsoever.

## 4. Findings / Vulnerabilities

### 4.1 — Authentication bypass via SQL injection
**Severity: 🔴 CRITICAL**

**Location**: `https://target.com/patient/login.php` (`username` field)

**Description**: The patient portal's login form is vulnerable to a SQL injection that allows a complete bypass of the password verification mechanism.

**Proof of concept**:
- `username` field: `admin' --`
- `password` field: (left empty)

**Impact**: Unauthorized access to an administrative application account, leading to full compromise of the data accessible from that account (see 4.3 and 4.4). Root entry point for most of the following findings.

---

### 4.2 — User account enumeration
**Severity: 🟡 LOW**

**Location**: `https://target.com/patient/login.php`

**Description**: The login form returns distinct error messages depending on whether the submitted username exists.

**Proof of concept**:

| Username tested | Message returned |
|---|---|
| `bob` | *"username not found"* |
| `admin` | *"incorrect password"* |

**Impact**: An attacker can determine whether an account exists without knowing its password, facilitating targeted attacks (brute force, credential stuffing).

---

### 4.3 — Broken access control exposing a database backup
**Severity: 🔴 CRITICAL**

**Location**: `https://target.com/old/`

**Description**: Following the access gained to the administrator account (4.1), three documents were located and downloaded from the interface. Metadata analysis of one of these documents (via `exiftool`) revealed an internal comment from the author:

> *"DB backup moved to /old before site migration, do not delete"*

This directory, already flagged via `robots.txt` (4.5), turned out to be **publicly accessible without authentication**, and contained a full database backup.

**Data exposed** (categories only):
- Staff information: names, roles, departments, professional email addresses, phone numbers, salaries
- Shareholder information: shareholder names, ownership percentages, share classes

**Impact**: Massive exposure of personal data and confidential financial/shareholder information. High risk of identity theft, targeted social engineering, financial disclosure, and regulatory non-compliance.

---

### 4.4 — Documents protected by weak passwords
**Severity: 🟠 MEDIUM**

**Location**: 3 documents downloaded from the compromised account (see 4.1)

**Description**: The three recovered documents were password-protected. After extracting their hashes, a dictionary attack successfully recovered the passwords of all three documents: the first two quickly, the third after using a larger wordlist.

**Impact**: Insufficient password protection, crackable with a simple dictionary attack.

---

### 4.5 — Information disclosure via robots.txt
**Severity: 🟡 LOW**

**Location**: `https://target.com/robots.txt`

**Description**: The `robots.txt` file explicitly lists sensitive directories (`/patient/`, `/staff/`, `/old/`).

**Impact**: Combined with broken access control (4.3), this disclosure directly facilitated the discovery of the exposed backup.

---

### 4.6 — Document metadata revealing internal information
**Severity: 🔵 INFORMATIONAL**

**Location**: Document #3 (see 4.3/4.4)

**Description**: The document's metadata contained the author's name — identified as the IT support administrator — along with an internal note not intended for public distribution.

**Impact**: Direct vector toward the discovery of finding 4.3. Illustrates a lack of metadata cleanup.

---

## Severity summary table

| # | Finding | Severity |
|---|---|---|
| 4.1 | Authentication bypass via SQL injection | 🔴 Critical |
| 4.2 | User account enumeration | 🟡 Low |
| 4.3 | Broken access control exposing a DB backup | 🔴 Critical |
| 4.4 | Documents protected by weak passwords | 🟠 Medium |
| 4.5 | Information disclosure via robots.txt | 🟡 Low |
| 4.6 | Document metadata revealing internal information | 🔵 Informational |

## 5. Recommendations

**SQL injection (4.1)**: prepared/parameterized statements, strict input validation, SAST/DAST testing, application code audit.

**Account enumeration (4.2)**: standardize authentication error messages.

**Exposed backup (4.3)**: immediate removal of the `/old/` directory, never store backups under the web root, encryption at rest, review of migration practices, assessment of a regulatory notification obligation.

**Weak passwords (4.4)**: strong passwords (≥14 characters), storage-level encryption, staff training.

**robots.txt (4.5)**: avoid listing sensitive paths, rely on robust access control instead.

**Metadata (4.6)**: systematic metadata cleanup before publication/sharing.

## 6. Conclusion

The black-box penetration test conducted on target.com uncovered critical vulnerabilities that compromise the confidentiality of data hosted by the application, particularly within the patient portal.

The primary entry point is a SQL injection in the authentication form (`/patient/login.php`), which allows a complete bypass of the password check and grants access to an administrator account without knowing its credentials. This access subsequently made it possible to locate, through the metadata of a downloaded document, a complete database backup exposed publicly and without authentication (`/old/`), containing staff data (identity, contact details, salaries) as well as confidential shareholder information (names, ownership percentages, share classes).

This exploitation chain illustrates how a single technical flaw, combined with broken access control and insufficient hygiene around archived data, can lead to a massive exposure of sensitive information. The account enumeration, robots.txt disclosure, and uncleaned metadata vulnerabilities, while lower in severity on their own, each contributed to facilitating this chain.

Given the sensitivity of the data involved (health data, staff personal data, financial information), **immediate remediation** is recommended, prioritizing the SQL injection (finding 4.1) and the removal of the `/old/` directory from the public environment (finding 4.3) above all other corrective actions. A follow-up retest is advised once the fixes have been applied, to confirm their effectiveness.

## Confidentiality

⚠️ **This repository must remain private.** It documents real vulnerabilities, some of them critical, discovered on a production system hosting health data and personal data. Do not make this repository public, even after remediation, without the explicit agreement of the client and the internship supervisor.
