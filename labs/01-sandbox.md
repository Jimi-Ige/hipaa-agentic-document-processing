# Lab 1.1 — Sandbox and architecture
Estimated 2 hours. P1–P7, T5 where solution is actually created.

Prerequisite: complete Lab 0.1, review ADR-001 and settle scope; use reference register without importing entire upstream repos.

## Tutor sequence
Start with a retrieval question: "When would an instruction-driven Copilot harness be preferable to a fixed workflow, and which parts of our proposed system need determinism?" Wait for response and correct gaps.
Read the official [harness overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/microsoft-copilot-harness-overview), [create agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/build-new-agent), and [settings](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/settings-overview). Recheck current version.

1. Inventory sandbox access (do not collect secrets): Microsoft Copilot harness, Copilot Credits, Dev/Test, Dataverse, approved connections, permissions to create/publish agents, potential pipeline host. Record availability only, no real tenant IDs or credentials. Stop if tool access or paid resources require authorization.
2. Explain and choose harness, planned audience and channel. Have the learner draw data flow and identify synchronous vs asynchronous work. 
3. Define data ownership, role access, review checkpoint, draft-only limits, source integrity and privacy boundaries. Avoid unnecessary data.
4. If authorized and able, have the learner create a purpose-specific solution in Dev. Record intended solution and safe schema prefix; investigate prerequisites and distinguish standard/custom deployment hosts. Do not create agent yet if first-save settings are unresolved.
5. Review design and record a configuration observation; if unable to reach actual sandbox, mark access blocked, not completed.
6. Ask fresh scenario questions and evaluate after he answers. Require a teach-back on harness, identity, channel and integration choices. Record status and update artifacts only on observed evidence.

## Acceptance
Sandbox inventory; data-flow diagram; synthetic data dictionary; role matrix; rationale for choice of harness; approval boundary; plan for internal vs external audience; actual solution creation or explicit blocker; learner can defend all design choices. No production access, external submission or real PHI.
