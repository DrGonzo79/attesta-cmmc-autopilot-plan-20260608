# Product Requirements Document: Attesta

## One-liner

Attesta turns a defense subcontractor's Microsoft 365 and security configuration into a CMMC readiness score, evidence binder, and remediation queue.

## ICP

- MSPs serving small defense manufacturers, machine shops, avionics suppliers, electronics assemblers, and engineering firms.
- 20-250 employee subcontractors with no internal GRC team.
- Companies already using Microsoft 365/Entra ID and needing CMMC/NIST evidence within 30-90 days.

## Jobs to be done

1. "When a prime asks for CMMC proof, help me know exactly what evidence I have and what I am missing."
2. "When an assessor requests artifacts, help me produce a clean packet without weeks of screenshots."
3. "When a gap exists, tell my MSP/operator the concrete setting or policy to change."

## MVP

- OAuth/admin connection to M365/Entra.
- Evidence inventory: users, admins, MFA, conditional access, audit logging, guest access, mailbox rules, device compliance, encryption controls, groups, and retention settings.
- Control mapping for 35-50 high-friction CMMC/NIST controls.
- Report: green/yellow/red control status, evidence artifact links, missing artifacts, remediation owners, and due dates.
- Export: PDF/HTML evidence binder plus CSV control matrix.
- MSP console: multi-tenant portfolio dashboard and white-label branding.

## Non-goals

- Do not become a full SIEM.
- Do not promise certification.
- Do not replace C3PAO assessors or consultants.
- Do not ingest broad customer data beyond configuration/evidence artifacts needed for readiness.

## Success metrics

- 10 MSP design partners signed before public launch.
- 50 tenant scans in first 60 days.
- 60%+ reduction in manual evidence-prep hours.
- 80% of generated artifacts accepted without assessor rework in pilot.
- $10K MRR by day 90 from MSP channel.

## AI/model strategy

Use deterministic collectors for evidence, then LLMs only for controlled-language explanations, remediation drafting, and assessor-question summarization. Every AI-generated recommendation must cite the exact observed configuration and mapped control. No opaque pass/fail decisions.
