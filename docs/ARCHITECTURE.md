# Technical Architecture

## System shape

1. **Connector service**: Microsoft Graph/Entra collection workers with least-privilege scopes and tenant isolation.
2. **Evidence normalization layer**: converts raw settings/logs into typed evidence objects.
3. **Control mapping engine**: deterministic rules map evidence to CMMC/NIST control requirements.
4. **Gap engine**: flags missing, weak, stale, or contradictory evidence.
5. **Remediation assistant**: generates operator-facing steps with citations to evidence and official control language.
6. **MSP dashboard**: portfolio readiness, client drill-down, export center, white-label branding.
7. **Audit trail**: immutable scan history, report generation events, user actions, and evidence provenance.

## Data model

- Tenant(id, msp_id, name, industry, locations, contract_deadline, status)
- Connector(id, tenant_id, provider, scopes, status, last_scan_at)
- EvidenceArtifact(id, tenant_id, source, artifact_type, control_refs, hash, collected_at, retention_until)
- Control(id, framework, family, requirement, assessment_objectives)
- ControlAssessment(id, tenant_id, control_id, status, confidence, evidence_ids, gaps, updated_at)
- RemediationTask(id, tenant_id, control_id, owner, priority, instructions, due_at, status)
- Report(id, tenant_id, type, version, evidence_snapshot, generated_at)

## Security posture

- Tenant-level encryption keys.
- Hash and redact sensitive exports where possible.
- Read-only connector defaults.
- Full admin consent review and scope minimization.
- SOC 2-ready logging from day one.
- No customer CUI content ingestion unless explicitly needed and contracted.

## Build sequence

1. Static mapping library and sample evidence binder.
2. M365 connector for Entra/MFA/conditional access/audit settings.
3. Multi-tenant MSP console.
4. Exportable evidence binder.
5. Feedback loop from consultants/C3PAO-style reviewers.
6. Add firewall/endpoint integrations only after M365 reports are accepted.
