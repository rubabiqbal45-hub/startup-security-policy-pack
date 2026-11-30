# Data Classification Policy

**Company:** Brightloop (fictional 50-person B2B SaaS company)
**Document Owner:** Security & Compliance
**Effective Date:** 2026-11-29
**Review Cycle:** Annual

## 1. Purpose

This policy defines how Brightloop classifies data by sensitivity, so that every employee applies consistent, appropriate handling — rather than treating all data the same (which leads either to excessive caution that slows the business down, or careless handling of genuinely sensitive information).

## 2. Scope

Applies to all data created, processed, or stored by Brightloop, whether **at rest** (stored — e.g. in a database or file) or **in transit** (actively moving — e.g. sent via an API call or email).

## 3. Policy Statement

### 3.1 Classification Tiers

| Tier | Definition | Examples |
|---|---|---|
| **Public** | Approved for public release; no harm if disclosed | Marketing website content, published blog posts |
| **Internal** | Not for public release, but low harm if leaked internally | Internal meeting notes, non-sensitive Slack discussions |
| **Confidential** | Would cause real harm to the business or customers if disclosed | Customer contact lists, contracts, financial reports, source code |
| **Restricted** | Highest sensitivity; legal/regulatory consequences if disclosed | Customer **PII** (Personally Identifiable Information — names, emails, phone numbers tied to real individuals), authentication credentials, encryption keys |

### 3.2 Handling Requirements by Tier

- **Public:** No special handling required.
- **Internal:** Accessible only to employees (not posted publicly); no special encryption required.
- **Confidential:** Access restricted to employees with a business need (see Access Control Policy); must be encrypted at rest and in transit; must not be stored on personal devices or unapproved cloud tools.
- **Restricted:** All Confidential-tier requirements, plus: access logged and reviewed quarterly, encryption required using approved methods, and any transfer outside the company requires Security sign-off.

### 3.3 Labeling
- Documents and database tables containing Confidential or Restricted data should be labeled or tagged accordingly (e.g. a header on a document, a tag in the data catalog) so the classification travels with the data, not just with institutional memory.

### 3.4 Third Parties
- Confidential or Restricted data may only be shared with a third-party vendor after that vendor has been reviewed per the Vendor Risk Assessment process, and only under a signed agreement covering how the data will be protected.

## 4. Enforcement

Mishandling of Confidential or Restricted data (e.g. pasting customer PII into an unapproved tool) is treated as a security incident per the Incident Reporting Policy, regardless of intent.

## 5. Related Documents

- Access Control Policy
- Vendor Risk Assessment process
- Incident Reporting Policy
