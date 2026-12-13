# Integrated governance and control register

## Purpose and scope

The capstone demonstrates an independently built, synthetic administrative prior-authorization document preparation workflow in Copilot Studio and Power Platform. The invoice orchestration pattern is a reference, not a separate commercial product. The agent prepares drafts, does not adjudicate clinical or coverage decisions, and cannot submit externally. All data and test cases are fictional.

Adopt a single risk and control register rather than duplicating controls across frameworks. ISO/IEC 27001:2022 (ISMS) and ISO/IEC 42001:2023 (AIMS) are complementary management-system standards, not application certifications. HIPAA is the initial healthcare regulatory overlay only where applicability is established; HHS Security, Privacy and Breach Notification obligations require context-specific analysis. This prototype is not an attestation of HIPAA compliance, ISO conformity, certification, or authorization to process ePHI.

## Governance basis

| Layer | Role |
|---|---|
| ISO/IEC 27001 | Information security risk assessment, treatment, access, supplier/security controls, evidence and continual improvement |
| ISO/IEC 42001 | AI system context, intended use, impact and risk assessment, responsible lifecycle, human oversight, monitoring, accountability |
| HIPAA | Sector overlay: ePHI protection, minimum necessary where applicable, access/audit/integrity/transmission safeguards, organizational procedures and business-associate obligations |
| NIST AI RMF | Voluntary AI risk management methodology: Govern, Map, Measure, Manage |
| OWASP agentic security | Practical threat scenarios and engineering tests, such as tool misuse, identity/privilege abuse, prompt manipulation and cascading failures |

Optional context-dependent overlays: HITRUST for a healthcare assurance requirement; NIST SP 800-53 for relevant federal controls; SOC 2 for service-organization assurance; additional privacy or payment requirements only if the use case warrants them. No additional framework is asserted or implemented merely by being listed.

## Control register (initial, qualitative alignment)

Each entry carries a control owner role, risk, implementation intent, evidence and test. ISO mappings below are thematic, not a complete clause/control crosswalk or a formal Statement of Applicability. Status labels distinguish configuration from operating effectiveness. Verify exact normative references and actual applicability before a real deployment.

| ID | Control and risk addressed | Alignment themes (ISO 27001 / ISO 42001 / HIPAA; supporting guidance) | Proposed owner | Status and acceptance evidence |
|---|---|---|---|---|
| GOV-01 | Isolated trial development environment; prevent shared data and unintended change | Environment separation / lifecycle governance / risk-based safeguards | Platform administrator | Configured; [baseline](../evidence/phase-01-governance-baseline.md). Verify isolation and lifecycle/exports; no production data. |
| IAM-01 | Dedicated Entra group; unauthorized environment access | Access and identity management / controlled access / access control | Identity administrator | Configured; membership boundary recorded. Positive/negative authorized test pending. |
| DLP-01 | Environment-scoped connector controls; unauthorized data movement | Data leakage prevention / data and tool governance / confidentiality | Platform administrator | Configured; approved connectors and explicit blocks recorded. Test allowed combination, denied combination, blocked connector and scope. |
| IAM-02 | Require authenticated agent access and narrow tool identity; privilege abuse | Authentication and authorization / responsible use / person or entity authentication; OWASP identity/tool risks | Agent owner and identity administrator | Policy baseline includes block on unauthenticated chat; agent and tool authorization tests pending. |
| AUD-01 | Environment audit and access logging; untraceable changes | Logging/monitoring / traceability / audit controls | Dataverse administrator | Environment settings configured. Enable appropriate table/column auditing and verify synthetic change event; read/export activity and retention separate. |
| AI-01 | Restrict unnecessary grounding; unexpected disclosure | Data disclosure/supplier risk / AI data governance / privacy and confidentiality | Agent owner and privacy/security reviewer | Bing grounding reported disabled; validate behavior and remaining grounding routes when agent exists. |
| AI-02 | Govern activity history; observability vs exposure | Log and privacy management / monitoring / confidentiality | Agent owner and privacy/security reviewer | Microsoft 365-powered history left enabled for synthetic DEV; assess mailbox location, retention, access, feature terms and production suitability separately. |
| DATA-01 | Restricted intake, data classification and minimum necessary output | Classification/access restriction / AI data quality/use / minimum necessary where applicable | Data owner | Planned; verify restricted SharePoint and Dataverse permissions, minimal chat/email fields, no unnecessary identifiers in traces. |
| HITL-01 | Mandatory reviewer gate; erroneous or unauthorized outcomes | Integrity/segregation of duties / human oversight and impact / integrity safeguards | Process owner | Planned; approved, denied, timeout and correction tests; no autonomous final disposition or submissions. |
| TOOL-01 | Narrow authenticated connectors and MCP/API contracts; tool abuse or exfiltration | Supplier and access risk / AI lifecycle & third parties / risk and contractual safeguards | Platform/agent owner | Planned; test authorized and denied action with synthetic data; document identities, scopes and feature terms. |
| ROUTE-01 | Bounded specialist delegation and fail-closed behavior | Secure design / lifecycle and accountability / integrity | Agent owner | Planned; routing, unexpected input, unavailable specialist and failure-containment tests; no invented facts. |
| EVAL-01 | Critical-control test suite and regression/release gate | Security evaluation / AI system evaluation and risk treatment / risk management | Evaluation and process owner | Planned; synthetic golden cases, critical failure counts and repeatable results; no release on unresolved critical failures. |
| ALM-01 | Versioning, change approvals, rollback and ongoing review | Change control/monitoring / lifecycle governance / risk management | Release/process owner | Planned; solution export/controlled release where possible, rollback, monitoring responsibility and reassessment triggers. |

## Implementation and assessment conventions

- Configured does not mean tested. Capture dated, sanitized evidence and record failed, blocked or reviewed-only checks honestly.
- A data policy is not record-level authorization, an exhaustive allow-list, an inspection of message content, or evidence of a BAA. A Business connector is not intrinsically approved for every kind of data.
- Environment-level auditing does not prove that every data change or retrieval is logged. Configure and test relevant table/column logging; evaluate separate read/export activity logging and retention where appropriate.
- Use synthetic fixtures, minimal field values and controlled negative tests. Record expected result, observed result, test date, sanitized evidence reference, owner, limitations and residual risk.
- As the build progresses, keep one concise risk assessment and AI system impact assessment, document the applicability rationale for selected controls, and link evidence to requirements, owners and release gates. Do not create a formal organization-wide SoA or conformity assertion from this lab alone.
- Before any real ePHI processing, establish the regulated entity/business-associate relationship, exact service and feature BAA coverage, administrative/physical/technical safeguards and local/privacy obligations, independent assessment as appropriate, and operational support/incident response. This capstone never processes real ePHI.

## Authoritative references

- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [ISO/IEC 42001:2023](https://www.iso.org/standard/42001)
- [HHS HIPAA Security Rule summary](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) and [risk analysis guidance](https://www.hhs.gov/hipaa/for-professionals/security/guidance/guidance-risk-analysis/index.html)
- [HHS HIPAA and cloud computing](https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html)
- [NIST AI RMF](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
- [Power Platform connector data policies](https://learn.microsoft.com/en-us/power-platform/admin/create-dlp-policy)
- [Copilot Studio data policies](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Dataverse auditing](https://learn.microsoft.com/en-us/power-platform/admin/manage-dataverse-auditing)
- [Copilot Studio activity data](https://learn.microsoft.com/en-us/microsoft-copilot-studio/manage-activity-data-m365)
