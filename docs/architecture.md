# Proposed architecture (not deployed)

Synthetic intake documents → primary Copilot Studio agent → specialist extraction and checklist agents → deterministic draft workflow → mandatory human review → simulated approved draft and audit event. SharePoint/Dataverse sandbox, narrow approved tools, explicit workflow contracts, memory settings, evals and deployment gates. Keep source document unchanged; unsupported fields must remain unknown, never inferred as fact.

## Initial synthetic schema
Case: ID, type, status, owner. ExtractedField: case ID, field name, value, source reference, validation status. Review: case ID, outcome, reviewer role, reason, time. Event: case ID, event type, timestamp, correlation ID, status. Fields and actual synthetic checklist are fictional and not payer requirements.

## Scope
Read synthetic administrative package, validate completeness against fictional checklist, draft packet, route pending/denied/returned outcomes to a human reviewer. No submission, no clinical guidance, no adjudication. 
Identity: sandbox organizational authentication and authorized test roles. 
Controls: document access separation, audit logging, integrity checks, appropriate secure communications, documented risk analysis, release gate and evidence. Map selected requirements and controls through [the unified governance register](GOVERNANCE.md) using ISO 27001 information security themes, ISO 42001 AI governance themes, HIPAA applicability and OWASP technical tests. Use NIST AI RMF 1.0 for AI risk decisions and NIST AI 600-1 for generative components. A correction requires a source reference, a valid replacement and fresh human approval. A failed validation holds the affected case. See the [correction scenario](GOVERNANCE.md#worked-example-for-c7). Don't assume technical controls alone establish legal compliance. Track applicable Privacy and Breach Notification considerations, operational gaps, and exact BAA scope before production. See [the observed development baseline](../evidence/phase-01-governance-baseline.md); the proposed end-to-end architecture remains undeployed.
## Reference architecture
Proposed, not yet validated by learner: adapt Microsoft AI Agent Runbooks' Microsoft Copilot harness document workflow to provider-side administrative prior authorization preparation (Signetic); compare code-first Foundry Microsoft PA accelerator for a later optional extension. Use HL7 Da Vinci as interoperability context only. Complete ADR-001 and REFERENCE-REGISTER.md before implementing.

## Reuse
Same schema, requirements, golden test cases and tradeoff log can later inform an optional code-first implementation. Do NOT build the second stack during AB-620.
