# Engagement Scope — Example Co Ltd (Fictional)

> **Disclaimer:** Example Co Ltd is a fictional UK company created solely for educational ITGC, ISO/IEC 27001, and GRC audit simulation. It is not affiliated with any registered UK entity.

## 1. Engagement Overview
- **Entity:** Example Co Ltd (Fictional) — mid-sized UK digital payment services firm
- **Engagement Type:** Simulated Internal ITGC & ISO/IEC 27001 Readiness Review
- **Review Period:** 1 January 2026 – 31 December 2026
- **Prepared By:** Lead QA & Assurance Practitioner (15 years software QA; focused ITGC/GRC practice 2024–Present)

## 2. Audit Objectives
1. Confirm **Design Effectiveness (DE)** of key IT General Controls through end-to-end walkthroughs.
2. Evaluate **Operating Effectiveness (OE)** across the review period using sampled evidence and Information Produced by the Entity (IPE) checks.
3. Assess foundational alignment with **ISO/IEC 27001:2022** Annex A access, change, and operations controls.
4. Document any control deficiencies with root cause, business risk, owner, and a 30-day re-test plan.

## 3. Systems & Applications In Scope

| System / Layer | Purpose | In-Scope Processes |
| :--- | :--- | :--- |
| Core Payments Web App | Customer payment initiation & ledger | Application access, release approvals |
| Cloud Production DB (PostgreSQL) | Transaction storage | Privileged access, backup & restore |
| Identity Provider (SSO / Active Directory) | Central authentication | Joiners, movers, leavers (JML), MFA |
| Git & CI/CD Pipeline + Ticketing | Source control & deployment | Peer review, QA/UAT sign-off, SoD |

## 4. Audit Phases
1. **Planning & Scoping** — Define systems, period, owners, and request list (PBC — Prepared by Client).
2. **Walkthroughs & IPE Validation** — Trace one live transaction per process end to end and verify system report completeness and accuracy.
3. **ITGC Testing (DE & OE)** — Test Access Management & SoD, Change Management & Approvals, and Computer Operations.
4. **Findings & Re-test** — Log exceptions, agree corrective actions, and verify closure after 30 days.
5. **Executive Reporting** — Summarise overall posture and open risks for leadership.

## 5. QA-to-Audit Mapping
In software QA, scoping starts by listing critical user journeys, environments, and release gates. In IT audit, this scoping document serves the same purpose: preventing blind spots before evidence requests go out.
