# Development governance baseline — 2026-12-13

Scope: synthetic-only Power Platform development; configuration evidence from observed administrator screens and builder-confirmed settings. No production deployment, actual patient data, personal identity, tenant identifiers, raw screenshots, secrets or runtime results are included. This records a **partial Lab 1.1 milestone**, not completion of the full AB-620 Phase 1.

| Control | Configuration observation | Verification status |
|---|---|---|
| GOV-01 | Dataverse-enabled Trial environment reached Ready; United States region shown | Provisioned; trial lifecycle applies. Solution/export and isolation tests pending. |
| IAM-01 | Dedicated Entra security group associated with the environment | Association observed in environment details; distinct-user access tests pending. |
| DLP-01 | Environment-scoped data policy created, with 6 Business, 1,878 Non-business and 14 Blocked connectors | Creation and scope observed. Default group set to Blocked as builder-confirmed; no runtime enforcement test yet. |
| AUD-01 | Start Auditing and Log access remained checked after refreshing settings; Read logs not enabled | Configuration persistence verified by builder; no generated record-change audit event or retrieval/export coverage demonstrated. |
| AI-01 | Bing search/grounding disabled | Change confirmed by builder; agent behavior not yet tested. |
| AI-02 | Microsoft 365-powered activity features retained for synthetic DEV | Deliberate observability choice, not a production approval; separate M365 data-handling/retention assessment pending. |

## Connector policy inventory

Business: SharePoint; Standard approvals; modern Microsoft Dataverse; Microsoft Copilot Studio; Office 365 Outlook; Microsoft Teams + M365 Channel in Copilot Studio.

Blocked: Dropbox; Gmail; Google Drive; HTTP With Microsoft Entra ID; HTTP; Chat without Microsoft Entra ID authentication in Copilot Studio; Direct Line channels; Facebook channel; WhatsApp channel; OpenAI, OpenAI GPT, OpenAI Assistants, Anthropic and Google Gemini independent-publisher connectors.

Remaining existing connectors are Non-business, not necessarily prohibited. Newly introduced blockable connectors are intended to default to Blocked; unavoidable nonblockable connectors may remain Non-business. This classification does not control record/field access or arbitrary recipients/content inside an allowed connector.

## Observed provisioning issue and resolution

A Sandbox creation attempt returned a tenant Dataverse database-capacity prerequisite error. A Trial environment was successfully provisioned instead. This is a temporary learning environment; preserve sanitized solution artifacts and evidence before expiration. No additional licenses, capacity or production entitlement are assumed.

## Pending next tests

1. In an authorized synthetic test resource, demonstrate an approved connector combination and observe policy enforcement for a prohibited combination or blocked connector.
2. Configure scoped Dataverse table/column auditing, make a synthetic record change, and verify an audit event.
3. Test Entra, application/record and downstream tool identity boundaries using authorized test identities.
4. Verify grounding/channel behavior after the agent exists; assess activity-log data and retention separately before any production design.
5. Complete the solution, data model, access matrix and remaining Phase 1 labs; do not conflate a configured control with a passed control test.

See [integrated governance register](../docs/GOVERNANCE.md) and [technical progress](../learning/PROGRESS.md).
