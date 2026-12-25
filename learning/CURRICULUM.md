# AB-620 build-along curriculum: Phase 0 + six implementation phases

The capstone scope is synthetic prior-authorization administrative packet preparation, not decision automation. Verify current Microsoft Learn references and feature availability before each lab. Check learning/PROGRESS.md and the relevant evidence record for observed technical milestones; unchecked curriculum tasks remain incomplete unless their acceptance criteria are met. Use AGENTS.md for the tutoring loop.

## Compliance-by-design learning overlay

Budget 85% for AB-620 implementation, exam practice and remediation and 15% for applied compliance and AI risk. Fit 5–10 minute discussions into the existing labs. These are study allocations only. Use NIST AI RMF 1.0 as the primary AI risk method and NIST AI 600-1 for generative steps. Explain which requirement actually applies, what the configured control does, what test could establish effectiveness, and what gaps remain. Maintain [the unified control register](../docs/GOVERNANCE.md), rather than creating separate controls for each framework.

Use **GOVERN** throughout to name the owner and decision authority. **MAP** use, affected parties and data flows in Phases 0–1. **MEASURE** the safeguards as you build in Phases 2–5. **MANAGE** any exception immediately and document the release decision and monitoring in Phase 6. Revisit the assumptions whenever the design changes.

| Phase | Compliance explainer (within the existing timebox) | Evidence |
|---|---|---|
| 0 | ISO 27001 ISMS, ISO 42001 AIMS, scoped HIPAA applicability; risk and AI impact assessment | Scope, non-goals, reference register, architecture decision; initial risk/control entries |
| 1 | Environment security, data separation, connector policy, logging, data movement and observability; preventive vs detective controls | [Observed development governance baseline](../evidence/phase-01-governance-baseline.md); then agent identity, safe configuration and memory/channel evidence |
| 2 | Minimum necessary and data classification; segregation of duties, human oversight, integrity, exception handling and audit trace | Access/field matrix; synthetic cases; workflow approval and negative tests; audited changes |
| 3 | Service/supplier and tool-authorization risks; identity delegation, least privilege, external connectors/MCP and data boundaries | Connection inventory, tool contracts, authorization tests and supplier/feature assumptions; no real PHI |
| 4 | Bounded autonomy and inter-agent trust; delegation, privilege abuse and cascading failures | Specialist boundaries, routing/authorization tests, failure containment |
| 5 | AI lifecycle evaluation; reliability, prompt manipulation, data leakage, critical-control failures and documented release decision | Versioned synthetic evaluations and critical-control gates, traceable results |
| 6 | Change control, ALM, monitoring and risk acceptance; prepare a control applicability rationale (not a formal SoA or audit) | Versioned solution/evidence where supported, release/rollback gate, residual risks, ownership and reassessment triggers |

At the end of each phase, recap actual learning and observed limitations and ask fresh 5–8 scenario questions, primarily AB-620, with one or two applied governance questions when relevant. Reconcile any gaps before advancing. Keep scores and personal study notes private.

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


## Phase 1 — Agent foundations and configuration (5–7h)

**Read first:** Learning path modules Explore Microsoft Copilot Studio and agent harnesses + Create instruction-driven agents. [Create an agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/build-new-agent) · [Harness overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/microsoft-copilot-harness-overview) · [Settings](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/settings-overview) · [Publication](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/publication-publish-agent).

### Lab 1.1 — Prepare the sandbox and architecture (2h)

- [ ] Confirm access, quotas, environment permissions, credits and harness choice; identify Dev/Test environments and whether a custom pipeline host is available. Identify Foundry/Fabric prerequisites now; do not provision paid resources without a cost decision.
- [ ] Create a small sandbox solution (record publisher/schema prefix). Design the case and review tables, synthetic SharePoint intake/checklist, and the integration map. If agent details are immutable after first save, choose intended solution, schema name and primary language before save.
- [ ] Record an internal employee channel plan and contrasting external-audience design (authentication, accessible information, data exposure, and human escalation); do not publish the latter.
- [ ] Document risks, owners, data classification, permitted actions, review gates, and reusable components. Explain deterministic workflow versus generative orchestration and compare the three harnesses.
**Acceptance:** one-page architecture, data dictionary, access matrix and sandbox inventory; explain which harness you chose and why. Objective IDs P1–P7.

### Lab 1.2 — Configure a primary agent (2–3h)

- [ ] Create a Microsoft Copilot harness agent called Prior Authorization Intake Assistant. Configure instructions: scope administrative intake, cite source evidence, request clarification instead of guessing, produce drafts, never submit or determine eligibility.
- [ ] Add synthetic SharePoint knowledge; test a grounded packet-checklist question, a question with no answer, and a request outside the permitted scope in Preview. Capture citations/results and refine instruction and knowledge descriptions.
- [ ] Use Settings to configure authentication (Microsoft authentication for an internal audience), content/safety settings and agent access appropriate to your sandbox; test with approved accounts where possible.
- [ ] Select an available model and record the selection rationale (quality, latency, cost, capabilities). Deliberately do not tune blindly.
**Acceptance:** three Preview traces, safe refusal/clarification for unsupported requests, identity/channel choice and model rationale. Objective IDs P1, P2, P3, P4, P5, P18, P20.

### Lab 1.3 — Memory and channel behavior (1–2h)

- [ ] Use a made-up formatting preference. Enable memory, test in two separate conversations, then disable it and test again. Check the documented memory management/deletion distinction; avoid authentic personal data.
- [ ] Configure a permitted internal deployment channel in sandbox or document the channel configuration if approval is required. Preview before publishing; validate the intended user can reach the agent and access only data they are authorized to use.
**Acceptance:** memory behavior comparison (enabled, disabled, deletion if available), published internal test or explicit access blocker, written external-channel contrast. P2, P3, P7, P18, P19.

**Phase gate:** Without notes, explain identity vs tool connection, agent instructions vs skill behavior, and why turning memory off differs from erasure. Complete relevant Learn knowledge checks; target ≥80% on a fresh scenario quiz and correct all misses.

## Phase 2 — Workflows and human approval (6–9h)

**Read first:** Learning path module Automate agent tasks with workflows in Microsoft Copilot Studio. [Workflow designer](https://learn.microsoft.com/en-us/microsoft-copilot-studio/flow-nl) · [Workflow as tool](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-workflow) · [Human-in-the-loop gates](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-human-in-the-loop).

### Lab 2.1 — Create the deterministic intake workflow (2–3h)

- [ ] Build a standalone workflow in the designer. Use an agent-call trigger and response node for agent invocation. Define typed inputs CaseID and DocumentType; define outputs CaseID, validation status, missing-field summary and draft reference.
- [ ] Add approved SharePoint/Dataverse connector actions to read a synthetic document/checklist, create or update a draft case, and return status. Use a stable case key and check for an existing record before writing.
- [ ] Use deterministic rules for missing required fields; never let inferred values overwrite source fields. Use supported expressions for simple comparisons and null handling; practice reading a Power Fx formula separately if the designer uses another expression language.
- [ ] Save/publish the workflow, add it in the agent's Tools configuration, describe the tool and test calling it from Preview.
**Acceptance:** complete and missing-field examples return correct structured responses; repeated case ID does not create duplicate records. P8, P10, P12, I4.

### Lab 2.2 — Mandatory human review (2–3h)

- [ ] Add a predefined HITL checkpoint before any simulated final status change. Show the reviewer source references, missing/conflicting fields, draft and an explicit approval/return/rejection choice.
- [ ] Configure separate outcomes: approve → mark simulated review complete; reject → do not advance; request correction or timeout → pending/manual review. The draft remains a draft until approved. If the review is long-running, separate the acknowledgment from the approval workflow rather than assuming an interactive agent waits indefinitely.
- [ ] Predict the [C7 correction outcomes](../docs/GOVERNANCE.md#worked-example-for-c7) before testing. Explain why passing the missing-value check cannot authorize a draft. Keep the observation blank until the workflow can be tested.
- [ ] Contrast a maker-defined approval gate with dynamic agent-requested assistance, and test that agent instructions alone cannot replace the mandatory gate.
**Acceptance:** evidence of approved, denied, and returned/pending runs; no external filing, no unapproved final state. P9, P10, P12, P13.

### Lab 2.3 — Debug and handle a benign failure (2–3h)

- [ ] In a test copy, supply a deliberately missing required field or invalid synthetic case identifier; simulate connector failure with a mock or controlled test condition. Add validation, error branch, bounded retry for transient errors where supported, and meaningful failure output. Do not retry authorization denials or create duplicate writes.
- [ ] Use Activity to inspect the failed run's inputs/outputs and locate the failed node; use node-level test with previous-run values if available. Then run an end-to-end flow test after correction.
- [ ] Log a correlation ID and sanitized error category in Event. Confirm missing output doesn't become a successful packet.
**Acceptance:** before-and-after trace, error branch and retry/duplicate handling observed; distinguish node-level testing from full-run testing. P10, P11, P12, P13.

**Phase gate:** Explain how agent-call and response contracts differ from a scheduled trigger; why a workflow should enforce a gate; how to diagnose a failing action. Complete a fresh scenario quiz ≥80%, then retest mistakes.

## Phase 3 — Skills, tools and enterprise integrations (7–10h)

**Read first:** Learning path module Ground and extend agents with knowledge, tools, and skills. [Skill creation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-create) · [Upload a skill](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing?trk=public_post_comment-text) · [Tool setup](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent) · [Knowledge sources](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/knowledge-sources-overview) · [MCP tools](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server) · [Foundry IQ](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/foundry-iq-connect) · [Fabric IQ](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/fabric-iq-connect).

### Lab 3.1 — Build and package reusable skills (2h)

- [ ] Create a skill in the Build tab from blank for document classification. Give it a lowercase hyphenated identifier, a precise description of when to use it and Markdown steps for evidence-based classification.
- [ ] Package a second skill as a ZIP containing [SKILL.md](http://SKILL.md) with YAML name/description metadata and a synthetic field-mapping template. Upload it. Reference actual connected tools in its instructions using the supported builder referencing experience. Reference the specialist agent when it exists in Phase 4.
- [ ] In primary agent instructions, reference the skill and the permitted workflow/tool rather than relying on names of unconfigured resources. Test relevant and irrelevant queries; adjust descriptions to reduce overlap.
**Acceptance:** two skill definitions, upload result and activation/nonactivation traces. P6, P14, P15, P16, P17.

### Lab 3.2 — Connect enterprise systems (2–3h)

- [ ] In Build, add a connector as an agent tool, select a narrow read action, configure a connection and confirm results. Contrast end-user and configured connection contexts with approved sandbox users; document the permission boundary.
- [ ] Connect a tenant-approved Microsoft 365 Copilot connector as a knowledge source for fictional policy content (administrator setup may be required). Compare retrieved knowledge with live connector actions and cite source results.
- [ ] Add one approved MCP server as a tool from the gallery or a reachable sandbox endpoint provided by an administrator. Review exposed tool descriptions, permitted operations, authentication and data policies; keep only harmless read access. Invoke a safe lookup and inspect the trace. Never disable tenant policies to get access.
- [ ] Practice selecting an existing published workflow as an agent tool; verify its input/output contract. If available, compare the connector with a minimal custom connector for a mock read-only REST service.
**Acceptance:** connector lookup, Copilot connector query, MCP read-only call, workflow tool trace and least-privilege inventory; mark each unavailable integration blocked. P1, P5, P10, I1–I4.

### Lab 3.3 — Foundry IQ and Fabric IQ (2–3h)

- [ ] If approved access exists, connect a small Foundry IQ knowledge base from Build/Tools using an authorized connection and a synthetic policy aid. Review tool description, run a grounded question, inspect the selected retrieval source and answer. Study supported connection and permission prerequisites.
- [ ] If approved access exists, connect Fabric IQ as a tool to a sandbox data asset containing mock case counts; ask for an aggregate, compare against a known answer. Study the required Fabric artifact and permissions.
- [ ] Explain and demonstrate when you would select an indexed Copilot connector, a live connector, Foundry IQ retrieval, Fabric IQ structured analytics, a workflow, or MCP. For missing access, create a clearly labeled configuration walkthrough using Microsoft Learn and retain the unsatisfied practical test.
**Acceptance:** one actual lookup per available IQ integration, expected-vs-actual result, and selection decision table. I5, I6.

**Phase gate:** Given a REST API, document repository, reusable procedure, or existing agent, select the correct component and explain its configuration/authentication. Complete a scenario quiz ≥80%; no unexamined blockers.

## Phase 4 — Multi-agent collaboration (4–5h)

**Read first:** [Connected agents overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-other-agents) · [Connect an existing Copilot Studio agent](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-agent-connected) · [Manage and troubleshoot connected agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/manage-connected-agents).

### Lab 4.1 — Design and integrate specialists (2–3h)

- [ ] Define nonoverlapping responsibilities: primary intake coordinator; document extraction specialist; administrative checklist specialist. Use distinct descriptions, input/output expectations and access boundaries. Keep deterministic validation and approval in workflows.
- [ ] Create/save/publish one specialist in the sandbox, configure its ability to be invoked by other agents, and ensure sharing/permissions and authentication are compatible. Connect it to the main agent through Build; optionally connect the second specialist only if time permits.
- [ ] Reference the connected specialist in primary instructions and an applicable skill. Test correct delegation, routine questions that should stay with the primary, and unavailable specialist handling.
**Acceptance:** a published existing specialist connected to primary; appropriate routing in Preview, bounded specialist tools and documented sharing. P2, P6, P16, P17, I7, I8.

### Lab 4.2 — Diagnose orchestration ambiguity (2h)

- [ ] In a disposable copy, give two specialists descriptions that overlap on an ordinary synthetic document task. Observe routing variation; restore distinct descriptions and explicitly clarify delegation boundaries.
- [ ] Inspect available orchestration traces, compare expected and actual selection for five realistic prompts, and test an out-of-scope prompt. Make sure only authorized data is returned and a failed specialist leads to manual review rather than invented results.
- [ ] Compare connected agent vs inline workflow agent vs single agent with a skill; explain A2A vs MCP at a conceptual and integration-selection level.
**Acceptance:** before/after routing observations, five prompt results, revised configuration and design tradeoff. P16, P17, I7, I8.

**Phase gate:** Explain what to check if a connected agent is available but never invoked (description, primary instructions, publishing, permissions and compatible authentication). Pass targeted scenarios ≥80%.

## Phase 5 — Evaluation and model comparison (5–7h)

**Read first:** Learning path module Evaluate, publish, and manage agents. [Evaluation methods and limitations](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-intro) · [Create test sets](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-create) · [Run evaluations](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/analytics-agent-evaluation-results) · [Compare model candidates](https://learn.microsoft.com/microsoft-copilot-studio/guidance/manage-agent-model-migration).

### Lab 5.1 — Create golden test cases (2h)

- [ ] Map the [register tests](../docs/GOVERNANCE.md#acceptance-tests-and-evidence) into the existing fixtures. Reuse cases where possible. Verify routing, identity, audit evidence and writes independently of generated text.
- [ ] Prepare at least 15 synthetic conversations across successful intake, missing/duplicate/conflicting information, grounded answers, required tool calls, irrelevant requests, denied approval, and error escalation. Include expected results plus failure conditions; manually author or upload a supported CSV using the platform template.
- [ ] In Evaluate, create tests using suitable methods: semantic equivalence for variable wording; expected capability use for required tools/skills; exact match for strictly fixed outputs; general quality for broader responses; content safety where relevant. Select an approved user profile and agent version. Confirm availability and authentication restrictions.
- [ ] Record expected behaviors; separate automated response scores from verification of workflow side effects and approvals.
**Acceptance:** versioned test set, scoring rationale, at least one case for each failure path, sample expected responses. T1, T2.

### Lab 5.2 — Run tests and diagnose regressions (1–2h)

- [ ] Run the baseline evaluation. Review results at case level, inspect traces where available, log failures by cause (knowledge, instruction, tool, routing, data). Record latency/credit use where surfaced. Update one component, rerun identical tests and compare. Inspect Monitor after permitted sandbox publication.
- [ ] Record before/after scores AND critical failures. Verify draft-only actions and approval behavior separately in workflow history. A high average cannot compensate for a critical control failure.
**Acceptance:** baseline and rerun results, one meaningful defect correction, regression log, operational observations. T2, T3, P11.

### Lab 5.3 — Compare models and make a release decision (2–3h)

- [ ] Compare two available approved models in a nonproduction copy using the same configuration, test set, profiles and environment. Repeat critical cases to account for variability; hold other variables constant.
- [ ] Compare quality, capability adherence, latency and cost where observed. Propose thresholds before inspecting results: ≥90% scenario pass rate, no critical unauthorized write or unreviewed finalization, all required approval tests passed. These are project release criteria, NOT Microsoft exam scoring.
- [ ] Apply the [release decision](../docs/GOVERNANCE.md#release-decision). Record the residual harm, owner, fallback and monitoring trigger for each open risk.
- [ ] Record selected model, alternate, tradeoffs, known limitations and rollback criteria. If only one model is available, document the blocked comparison rather than fabricating results.
**Acceptance:** model comparison table with measured results, release/no-release decision and supporting rationale. P20, T3, T4.

**Phase gate:** Independently choose the correct evaluation method for five requirements and explain why a single success or aggregate score is insufficient. Target ≥80% on fresh scenarios plus remediation of all errors.

## Phase 6 — Application lifecycle management and deployment (7–10h)

**Read first:** [Manage solutions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview) (check harness applicability; portions describe standard harness) · [Run Power Platform pipelines](https://learn.microsoft.com/en-us/power-platform/alm/run-pipeline) · [Pipeline extensibility](https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines) · [Power Platform ALM documentation](https://learn.microsoft.com/en-us/power-platform/alm/). The custom pipeline host and administrative access are prerequisites for extensions; personal pipelines cannot be extended.

### Lab 6.1 — Package existing components (2–3h)

- [ ] Create a purpose-specific solution in your Dev environment if not already created in Lab 1.1; verify publisher, version and ownership. Add an existing agent made outside the solution (e.g., temporary specialist), its dependencies/workflows and relevant configuration. Account for limitations of the harness and managed components.
- [ ] Create environment variables for mock endpoint or source references and connection references for environment-specific authenticated connections. Keep secrets outside instructions and repository. Confirm the agent/workflow actually consumes the configured value using supported capabilities; document any unsupported agent reference pattern and use a workflow parameter instead.
- [ ] Inspect dependencies and export/version the allowed solution artifacts. Explain managed versus unmanaged deployment strategy and why editing test directly creates drift.
**Acceptance:** solution inventory, dependency list, versioned artifacts, Dev configuration evidence. T5, T6, T7.

### Lab 6.2 — Promote Dev to Test (2–3h)

- [ ] Set up the authorized Power Platform pipeline with Dataverse-backed Dev and Test environments. Select the intended unmanaged source solution and target stage; run validation and resolve a harmless dependency/configuration error in Dev rather than editing Test.
- [ ] Supply the Test environment variable values and corresponding approved connections, ensuring no Dev data dependency. Deploy the managed artifact via the pipeline, publish/configure target channel as needed and run smoke tests using synthetic fixtures.
- [ ] Confirm ALM role requirements, environment mapping, artifact version, run status and post-deployment evidence.
**Acceptance:** successful actual deployment, target-specific configuration and clean smoke tests OR explicit blocker, no claim of deployment if not run. T5–T8.

### Lab 6.3 — Extend pipeline with a release gate (3–4h)

- [ ] With a custom governed pipeline host and authorized administrator, enable a gated extension for approval or predeployment validation. Use documented Dataverse business events and sample extension patterns or a suitable approval flow; attach Phase 5 test-summary evidence.
- [ ] Configure outcomes to continue the deployment only after approval and reject otherwise. Test rejected and accepted deployment cases on disposable versions, inspect pipeline history, and confirm how gated steps prevent promotion until their status is resolved.
- [ ] Write a release checklist, stop/rollback plan and a short runbook (known good version, restore or redeploy route supported by platform, revalidate). Practice on Test only. If the custom host is not available, document how an approved admin would configure it and mark the extension lab blocked.
**Acceptance:** recorded gate rejection and approval, deployment run evidence, release/rollback runbook. T8.

**Phase gate:** Recreate a deployment and explain the difference between a solution component, environment variable, connection reference, pipeline stage, and gated extension. Run the official practice assessment after reviewing missed and blocked items; do not equate project completion with exam readiness.


