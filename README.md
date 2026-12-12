# HIPAA Compliance-Readiness Agentic Prior Authorization Platform

A build-led AB-620 learning project for a synthetic administrative prior-authorization packet workflow, using Microsoft Copilot Studio and Power Platform. No real PHI, autonomous medical or coverage decisions, or external filing. Not a HIPAA compliance assertion, regulated deployment, or finished product.

## Start here
1. Clone this public reference project. Publish only reviewed, sanitized technical artifacts; retain private learning notes separately.
2. Open the repository in Codex or Claude Code. Ask: "Read AGENTS.md and the curriculum. Start Lab 0.1 in tutor mode. Teach me the AB-620 objective, ask a retrieval question, guide one step at a time, and stop for my observed result. Update progress and Git only when evidence is available."
3. Complete Phase 0, then work through six implementation phases, using learning/CURRICULUM.md, OBJECTIVES.md and PROGRESS.md, labs/00-reference-architecture.md, labs/01-sandbox.md and the local curriculum.
4. Keep code, configuration descriptions, test fixtures and sanitized evidence here. Keep private study records separately; GitHub contains public technical artifacts and observed implementation status only.

## Sources
- [AB-620 official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-620)
- [Microsoft Copilot harness learning path](https://learn.microsoft.com/en-us/training/paths/create-agents-github-copilot-harness-copilot-studio/)
- [HHS Security Rule](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)
- [Microsoft Copilot Studio compliance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-certification)
- [Existing governance framework](https://github.com/Jimi-Ige/ai-governance-framework)

## Reference-first approach
- [Microsoft AI Agent Runbooks](https://github.com/microsoft/ai-agent-runbooks): primary implementation pattern (MIT); live tenant bindings require validation.
- [Signetic case study](https://learn.microsoft.com/en-us/power-platform/guidance/case-studies/signetic-transforms-healthcare): provider-side business precedent, not a complete downloadable solution.
- [Microsoft Prior Authorization Accelerator](https://github.com/microsoft/Prior-Authorization-Multi-Agent-Solution-Accelerator): MIT, code-first payer-side architecture reference only; no clinical or coverage decisions.
- [HL7 Da Vinci](https://github.com/HL7-DaVinci/prior-auth): Apache-2.0 interoperability reference; no claims of conformance or live integration.
- Complete docs/REFERENCE-REGISTER.md and docs/ADR-001.md before building. No upstream code has been copied.

## Status
Scaffold only. No connector, solution, workflow, evaluation, control or deployment has been implemented or verified. All implementation milestones begin unstarted.
