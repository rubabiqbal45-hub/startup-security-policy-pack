# Access Control Policy

**Company:** Brightloop (fictional 50-person B2B SaaS company)
**Document Owner:** Security & Compliance
**Effective Date:** 2026-11-29
**Review Cycle:** Annual

## 1. Purpose

This policy governs how access to Brightloop systems is granted, reviewed, and revoked. Access control failures — most commonly, a departed employee whose accounts were never disabled — are one of the most frequently cited findings in real security audits, and a direct cause of real breaches. This policy exists to make sure access always matches current business need, nothing more.

## 2. Scope

Applies to all Brightloop systems: Google Workspace, Slack, GitHub, AWS, and any system storing customer or company data.

## 3. Policy Statement

### 3.1 Principle of Least Privilege and Role-Based Access Control (RBAC)
- Access is granted based on **Role-Based Access Control (RBAC)**: predefined roles (e.g. Engineer, Support, Finance) carry a defined set of system access, rather than access being decided ad-hoc for each individual.
- Employees receive only the access required for their current role (**least privilege**). Any request for access beyond the standard role requires written manager approval and, for production systems or customer data, Security approval.

### 3.2 Onboarding
- New employees' access is provisioned only after an approved access request tied to their confirmed role, on or after their official start date — never in advance "just in case."
- All new accounts require MFA to be configured before first use (see Password Policy).

### 3.3 Offboarding
- On an employee's last working day, IT/Security must revoke **all** access — Google Workspace, Slack, GitHub, AWS, and any other system — the same day, following a documented offboarding checklist. This is not "whenever someone remembers to do it" — it is a required, same-day step tied to HR's termination process, with no exceptions for amicable departures.
- Shared or service-account credentials known to a departing employee must be rotated (changed) immediately.

### 3.4 Privileged Access
- **Privileged access** (AWS admin rights, production database access, GitHub repository admin) is granted to the smallest possible number of people, and is reviewed every quarter to confirm it is still required.
- Privileged actions (e.g. changes to production infrastructure) must be logged and attributable to a specific individual — shared "admin" accounts for privileged access are prohibited.

### 3.5 Periodic Access Reviews
- Every quarter, managers must review and confirm (or correct) the access list for their direct reports. This catches "access creep" — access granted for a past project or role that was never removed when circumstances changed.

## 4. Enforcement

Any account found with access inconsistent with the employee's current role will have that access revoked pending manager review. Offboarding failures are treated as a security incident and escalated per the Incident Reporting Policy.

## 5. Related Documents

- Acceptable Use Policy
- Password Policy
- Data Classification Policy
