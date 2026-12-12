# Upstream reference register and reuse matrix
Status: reconnaissance pending. Repository-level licenses below were observed on public GitHub December 9, 2026; verify the exact files and current license/revision yourself before copying. No upstream code included.

| Upstream reference | Initial proposed use | License observed / required check | Revision / exact files inspected | Learner conclusion |
|---|---|---|---|---|
| [Microsoft AI Agent Runbooks](https://github.com/microsoft/ai-agent-runbooks) / [GHCP invoice runbook](https://github.com/microsoft/ai-agent-runbooks/blob/main/01-scenarios/Autonomous-Invoice-Orchestration-Agent-GHCP/3.Runbook.md) | Primary implementation pattern | MIT; verify file-level terms | Pending | Pending |
| [Signetic](https://learn.microsoft.com/en-us/power-platform/guidance/case-studies/signetic-transforms-healthcare) | Domain precedent | Documentation, not downloadable solution; verify terms before copying | Pending | Pending |
| [Microsoft PA Accelerator](https://github.com/microsoft/Prior-Authorization-Multi-Agent-Solution-Accelerator) | Foundry architecture comparison, not adjudication logic | MIT; verify file-level terms | Pending | Pending |
| [HL7 Da Vinci RI](https://github.com/HL7-DaVinci/prior-auth) / [PAS](https://github.com/HL7/davinci-pas) | Interoperability context | RI Apache-2.0; guide-specific terms unverified | Pending | Pending |
| [Copilot Studio Samples](https://github.com/microsoft/CopilotStudioSamples) / [Agent Academy](https://github.com/microsoft/agent-academy) | Supplemental labs | Check exact license and harness applicability | Pending | Pending |
| [Anthropic Healthcare](https://github.com/anthropics/healthcare) | Optional skill-format comparison, not dependency | Anthropic terms; no confirmed permissive license; no redistribution | Pending | Pending |

## Component decision matrix (complete with tutor)
For each component, choose independently implement, adapt with attribution, reuse permitted artifact, or defer; explain why, alternatives, and assumptions. No clinical/coverage decisions, external submission or production data.

| Component | Candidate reference | Decision | Rationale / evidence |
|---|---|---|---|
| Intake | Runbooks + Signetic | Pending | |
| Extraction | Runbooks | Pending | |
| Validation | Independent synthetic checklist | Pending | |
| Review and escalation | Runbooks | Pending | |
| Identity and permissions | Microsoft Learn + Runbooks | Pending | |
| Data/schema | Signetic + HL7 conceptual reference | Pending | |
| Tools and workflows | Runbooks + Learn | Pending | |
| Multi-agent | Foundry accelerator comparison | Pending | |
| Evaluation/monitoring | Runbooks + Learn | Pending | |
| ALM/release | Runbooks + Learn | Pending | |
| HIPAA assurance | HHS + original governance framework | Pending | |

## Attribution obligations
For copied/adapted material, record upstream revision, path, author, license, modifications and necessary copyright/NOTICE files. Respect exact product and dependency terms, not just repo-level license. For unclear terms use independent implementation. Preserve license texts where required. Never claim upstream work as original. No upstream code copied yet.
