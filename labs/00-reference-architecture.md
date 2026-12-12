## Phase 0 — Reference architecture and repository reconnaissance (3–5h)

### Lab 0.1 — Research before building

Read and compare the public references below. Microsoft Learn remains the authority for exam objectives and current product behavior; repositories are precedents, not certification content or HIPAA compliance evidence. No deployment, automated external submission, real PHI, or paid provisioning in this phase.

| Reference | Role and reuse decision | Licensing / limitation |
|---|---|---|
| [Microsoft AI Agent Runbooks](https://github.com/microsoft/ai-agent-runbooks) — [invoice orchestration, Microsoft Copilot harness](https://github.com/microsoft/ai-agent-runbooks/blob/main/01-scenarios/Autonomous-Invoice-Orchestration-Agent-GHCP/3.Runbook.md) | PRIMARY: adapt the document intake, skills, structured records, review gates, monitoring and release pattern to synthetic prior authorization | MIT; authoring blueprint, tenant bindings require validation; older GHCP name refers to the Copilot Studio harness, not IDE Copilot |
| [Signetic healthcare case study](https://learn.microsoft.com/en-us/power-platform/guidance/case-studies/signetic-transforms-healthcare) ([source](https://github.com/MicrosoftDocs/power-platform/blob/main/power-platform/guidance/case-studies/signetic-transforms-healthcare.md)) | DOMAIN precedent: provider-side administrative information gathering and packet preparation with Copilot Studio/Dataverse; adopt requirements, not a live submission workflow | Documentation, not a downloadable complete solution; verify terms before copying |
| [Microsoft Prior Authorization Multi-Agent Solution Accelerator](https://github.com/microsoft/Prior-Authorization-Multi-Agent-Solution-Accelerator) | SECONDARY: compare its Foundry/Agent Framework separation of responsibilities, observability and human oversight against our Microsoft-native design; defer code-first build to a later optional extension | MIT; payer-side review, not provider-side preparation. Do not transplant clinical or coverage adjudication logic |
| [HL7 Da Vinci prior-auth reference implementation](https://github.com/HL7-DaVinci/prior-auth) and [PAS implementation guide](https://github.com/HL7/davinci-pas) | INTEROPERABILITY: understand provider/payer boundary and synthetic data structures; defer real FHIR integration and submissions | Reference implementation Apache-2.0; verify guide-specific terms; no claim of conformance |
| [CopilotStudioSamples](https://github.com/microsoft/CopilotStudioSamples), [Agent Academy](https://github.com/microsoft/agent-academy) | Selective connector, workflow, human-review and learning references; recheck harness-specific guidance | Inspect exact files and license before copying |
| [Anthropic Healthcare](https://github.com/anthropics/healthcare) | Optional comparison of skill organization, not a dependency | Anthropic terms; no confirmed permissive license; do not copy or redistribute |

**Hands-on reconnaissance**
- [ ] Read the primary runbook and Signetic case study. Sketch the difference between invoice input/approval and our provider-side administrative PA packet workflow.
- [ ] Compare the Foundry accelerator with Copilot Studio: where does orchestration execute, which work is deterministic, what does the human decide, and how is evidence captured? Keep clinical/coverage decisions out of scope.
- [ ] Compare conceptual HL7 provider/payer boundaries with our fictional case schema. No clinical rules or live payer endpoints.
- [ ] Record each upstream URL, repository revision/commit if inspected, file path, license and planned use. Distinguish observed facts from proposed adaptation. Verify exact license and retain copyright/notice and modification attribution for any copied material; use independent implementation where terms are uncertain. Do not fork entire repositories by default.
- [ ] Document a component-by-component reuse/adapt/build decision: intake, extraction, validation, review, identity, data, tools, evaluation, observability, ALM and assurance. Identify which components require updated-harness-specific configuration.
- [ ] Draft ADR-001 (architecture selection), including alternatives (standalone Foundry, unmodified invoice sample, Copilot Studio adaptation), tradeoffs, prerequisites, risks, no real PHI boundary and explicit non-goals. Review with the tutor and defend choice unaided.
- [ ] Create a reference register and sanitized architecture diagram in Git. No code copied or license conclusions beyond verified evidence.

**Acceptance:** reference register with exact sources and license status; component reuse matrix; ADR-001; architecture diagram; list of unverified assumptions/dependencies; tutor teach-back and 3–5 original scenario questions. Phase 0 informs P1–P7 and I7 but does not count as demonstrated configuration or add new official exam objectives. Advance to Lab 1.1 only after explicit review of architecture and scope.

**Tutor start:** Read AGENTS.md and learning/CURRICULUM.md in the starter kit. Start at Lab 0.1 in TUTOR mode. The learner inspects sources and makes decisions; tutor offers guidance, checks understanding, records observed outcomes and commits approved, sanitized artifacts. GitHub contains sanitized implementation artifacts and technical evidence; private study notes remain separate.
