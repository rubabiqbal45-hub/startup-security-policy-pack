# Startup Security Policy Pack

A full set of 5 foundational security policies written for a fictional 50-person B2B SaaS company ("Brightloop," running AWS/Slack/GitHub/Google Workspace), the way a real GRC analyst would write them for a client or employer who has none yet.

This is the 8th project in my security portfolio, and the first in a new GRC-focused series. Every policy explains *why* it exists in business terms, not just what the rule is — the point of this project is demonstrating the skill of translating security risk into language a non-technical founder, auditor, or client can act on.

## Why this project matters

A startup without written security policies can't pass a SOC 2 audit, can't confidently answer a client's security questionnaire, and has no documented standard to point to if something goes wrong. Writing these 5 policies is usually one of the very first things a company's first security/GRC hire does — this project simulates exactly that.

## The 5 policies (full documents linked below)

| Policy | What it governs |
|---|---|
| [Acceptable Use Policy](01-Acceptable-Use-Policy.md) | How employees may use company devices, accounts, and internet access |
| [Password Policy](02-Password-Policy.md) | Authentication standards: MFA, password managers, SSO |
| [Access Control Policy](03-Access-Control-Policy.md) | Least privilege, role-based access, onboarding/offboarding, access reviews |
| [Data Classification Policy](04-Data-Classification-Policy.md) | A 4-tier system (Public/Internal/Confidential/Restricted) for handling data by sensitivity |
| [Incident Reporting Policy](05-Incident-Reporting-Policy.md) | How and when to report a suspected security incident, and why reporting is never punished |

## Methodology

Each policy follows a standard real-world structure: Purpose, Scope, Policy Statement, Enforcement, and Related Documents — the same structure used in actual company policy libraries, so a policy can be read and referenced on its own without the rest of the pack.

## Skills demonstrated

- Writing enforceable, auditable security policy in standard professional structure
- Translating abstract security principles (least privilege, defense in depth, blameless culture) into concrete, specific rules
- Business framing throughout: every policy ties back to a concrete business risk (failed audits, legal liability, breach cost) rather than security for its own sake
- Building a foundation that the rest of the GRC project series (Risk Register, ISO 27001 Gap Assessment, Vendor Risk Assessment, Business Impact Analysis) builds directly on top of

## Running it yourself

Pick a fictional (or real, with permission) small company, list the systems and data it actually uses, and write each of these 5 policies for it — not generic templates, but policies that reference the company's actual tools (if they use AWS, write the Access Control Policy around AWS IAM; if they use Google Workspace, reference it directly for SSO). A policy that doesn't reference anything specific to the company reads as a template, not real work.
