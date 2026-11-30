# Password Policy

**Company:** Brightloop (fictional 50-person B2B SaaS company)
**Document Owner:** Security & Compliance
**Effective Date:** 2026-11-29
**Review Cycle:** Annual

## 1. Purpose

This policy sets the minimum standard for how passwords and account authentication must be configured across all Brightloop systems. Weak or reused credentials are the single most common way real companies are breached — this policy exists to close that gap and to give Brightloop a documented control it can show customers and auditors.

## 2. Scope

Applies to all accounts used to access Brightloop systems: Google Workspace, Slack, GitHub, AWS, and any other business application.

## 3. Policy Statement

### 3.1 Multi-Factor Authentication (MFA)
- MFA (a second proof of identity beyond a password — e.g. a code generated on your phone) is **mandatory** on all accounts that support it, with no exceptions, including AWS, GitHub, Google Workspace, and Slack.
- MFA must use an authenticator app or hardware security key. SMS-based MFA (codes sent by text message) is discouraged where a stronger option is available, because SMS can be intercepted via SIM-swapping attacks.

### 3.2 Password Requirements
- Minimum 14 characters for all accounts.
- Passwords must not be reused across Brightloop systems or with any personal account.
- Passwords must not be shared between employees under any circumstance, even temporarily.
- Brightloop does not require forced periodic password *rotation* (e.g. "change your password every 90 days") for its own sake — current industry guidance (NIST) shows this often leads to weaker, predictable passwords (e.g. "Password1" becoming "Password2"). Instead, passwords are rotated immediately upon any suspected compromise.

### 3.3 Password Managers
- All employees must use an approved password manager to generate and store unique, high-strength passwords per account, rather than memorizing or reusing passwords. This directly prevents **credential stuffing** — where attackers take passwords leaked from one breached website and try them elsewhere, betting that people reuse passwords.

### 3.4 Single Sign-On (SSO)
- Where available, business applications should be connected to Brightloop's Google Workspace via SSO (one company login granting access to multiple connected tools), reducing the number of separate passwords employees must manage and giving Security one central point to immediately revoke all access if an account is compromised or an employee departs.

### 3.5 Service Accounts and Shared Credentials
- Shared logins for a single human are prohibited (see Acceptable Use Policy). Non-human "service accounts" (used by automated systems) must use randomly generated credentials stored in an approved secrets manager, never hardcoded in source code or shared in Slack.

## 4. Enforcement

Accounts found not to have MFA enabled will be suspended until brought into compliance. Violations are handled per the Acceptable Use Policy's enforcement section.

## 5. Related Documents

- Acceptable Use Policy
- Access Control Policy
