# Agentic 75 — 75 agentic-AI developments, 75 governed products

**CAIN-42 is an experimental research platform for governed recursive self-improvement (RSI). RSI beyond first-order gains is not shown.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The **Agentic 75** maps the 75 defining agentic-AI developments of 2026 to the seven CAIN moats. Each is shipped as a governed product with a published rule set, a runnable engine, a signed sample and an offline verifier. The shift it describes is from "AI that can act" to **"AI that can prove it was allowed to act."**

| Evidence | Measured |
|---|---|
| `evidence/agentic-75-products-2026-11-12` | **75 SKUs, 75 engine-backed, selftest 75/75 verified**: catalog, invariants, audit index and sample deliveries with signed samples + standalone `verify_offline.py` |
| `evidence/agentic-75-verification-2026-11-13`, `…try-it…`, `…paradigm…` | Verification record, live try-it records, paradigm map |

A sample run is not a production assessment. Prices are proposals. No partnership or integration with the named vendors is claimed.


## Verify, don't trust

Everything under `evidence/` is a signed record: Ed25519 signatures, SHA-256 hashes, Merkle roots, and PBFT quorum receipts where noted. Each folder ships its own standalone verifier (`verify_*.py`), which needs only the standard library plus `pip install cryptography` and imports no CAIN code. **Pin keys from the issuer** (`https://cainstudio.online/keystone/public-key`, `/.well-known/cain-keys.json`), never from the bundle itself.

## What this repo is not

This repo contains evidence and verifiers, not the product implementation; that remains FIRME AI CORPORATION IP. Detectors are heuristic, results come from the same team that built the products, and there has been **no third-party audit and no external reviewer yet**. Read each folder's `LIMITATIONS`/README before quoting a number.

## One repository per product (75)

Each product has its own repository with the signed sample, the published rules and an offline verifier. The sample verifier passes at build time; the parent bundle predates the OMEGA seal scheme, so the evidence is the signed sample, not a sealed corpus bundle.

| SKU | Product | Repository | Status |
|---|---|---|---|
| CAIN-A75-001 | Long-Run Engineering Attestation | [cain-42-a75-001-long-run-engineering-attestation](https://github.com/cainstudio/cain-42-a75-001-long-run-engineering-attestation) | DELIVERABLE |
| CAIN-A75-002 | Physical Autonomy Assurance Review | [cain-42-a75-002-physical-autonomy-assurance-review](https://github.com/cainstudio/cain-42-a75-002-physical-autonomy-assurance-review) | DELIVERABLE |
| CAIN-A75-003 | Discovery Loop Evidence Review | [cain-42-a75-003-discovery-loop-evidence-review](https://github.com/cainstudio/cain-42-a75-003-discovery-loop-evidence-review) | DELIVERABLE |
| CAIN-A75-004 | Proof-Carrying Change Review | [cain-42-a75-004-proof-carrying-change-review](https://github.com/cainstudio/cain-42-a75-004-proof-carrying-change-review) | DELIVERABLE |
| CAIN-A75-005 | Research Provenance Review | [cain-42-a75-005-research-provenance-review](https://github.com/cainstudio/cain-42-a75-005-research-provenance-review) | DELIVERABLE |
| CAIN-A75-006 | Swarm Delegation Audit | [cain-42-a75-006-swarm-delegation-audit](https://github.com/cainstudio/cain-42-a75-006-swarm-delegation-audit) | DELIVERABLE |
| CAIN-A75-007 | Physical Action Twin Review | [cain-42-a75-007-physical-action-twin-review](https://github.com/cainstudio/cain-42-a75-007-physical-action-twin-review) | DELIVERABLE |
| CAIN-A75-008 | Robotics Release Gate Review | [cain-42-a75-008-robotics-release-gate-review](https://github.com/cainstudio/cain-42-a75-008-robotics-release-gate-review) | DELIVERABLE |
| CAIN-A75-009 | Autonomous R&D Change Review | [cain-42-a75-009-autonomous-r-d-change-review](https://github.com/cainstudio/cain-42-a75-009-autonomous-r-d-change-review) | DELIVERABLE |
| CAIN-A75-010 | Failure-Driven Improvement Audit | [cain-42-a75-010-failure-driven-improvement-audit](https://github.com/cainstudio/cain-42-a75-010-failure-driven-improvement-audit) | DELIVERABLE |
| CAIN-A75-011 | Formal Artifact Review | [cain-42-a75-011-formal-artifact-review](https://github.com/cainstudio/cain-42-a75-011-formal-artifact-review) | DELIVERABLE |
| CAIN-A75-012 | Research Evidence Review | [cain-42-a75-012-research-evidence-review](https://github.com/cainstudio/cain-42-a75-012-research-evidence-review) | DELIVERABLE |
| CAIN-A75-013 | Multi-Model Orchestration Review | [cain-42-a75-013-multi-model-orchestration-review](https://github.com/cainstudio/cain-42-a75-013-multi-model-orchestration-review) | DELIVERABLE |
| CAIN-A75-014 | Memory Authority Audit | [cain-42-a75-014-memory-authority-audit](https://github.com/cainstudio/cain-42-a75-014-memory-authority-audit) | DELIVERABLE |
| CAIN-A75-015 | Context Integrity Review | [cain-42-a75-015-context-integrity-review](https://github.com/cainstudio/cain-42-a75-015-context-integrity-review) | DELIVERABLE |
| CAIN-A75-016 | Memory Consolidation Review | [cain-42-a75-016-memory-consolidation-review](https://github.com/cainstudio/cain-42-a75-016-memory-consolidation-review) | DELIVERABLE |
| CAIN-A75-017 | Portable Skill Review | [cain-42-a75-017-portable-skill-review](https://github.com/cainstudio/cain-42-a75-017-portable-skill-review) | DELIVERABLE |
| CAIN-A75-018 | Enterprise Agent Governance Review | [cain-42-a75-018-enterprise-agent-governance-review](https://github.com/cainstudio/cain-42-a75-018-enterprise-agent-governance-review) | DELIVERABLE |
| CAIN-A75-019 | Runtime Containment Audit | [cain-42-a75-019-runtime-containment-audit](https://github.com/cainstudio/cain-42-a75-019-runtime-containment-audit) | DELIVERABLE |
| CAIN-A75-020 | OS Containment Review | [cain-42-a75-020-os-containment-review](https://github.com/cainstudio/cain-42-a75-020-os-containment-review) | DELIVERABLE |
| CAIN-A75-021 | Agent Credential Review | [cain-42-a75-021-agent-credential-review](https://github.com/cainstudio/cain-42-a75-021-agent-credential-review) | DELIVERABLE |
| CAIN-A75-022 | Agent Wallet Mandate Review | [cain-42-a75-022-agent-wallet-mandate-review](https://github.com/cainstudio/cain-42-a75-022-agent-wallet-mandate-review) | DELIVERABLE |
| CAIN-A75-023 | Vulnerability-to-Patch Proof | [cain-42-a75-023-vulnerability-to-patch-proof](https://github.com/cainstudio/cain-42-a75-023-vulnerability-to-patch-proof) | DELIVERABLE |
| CAIN-A75-024 | Coding-Agent Action Gate | [cain-42-a75-024-coding-agent-action-gate](https://github.com/cainstudio/cain-42-a75-024-coding-agent-action-gate) | DELIVERABLE |
| CAIN-A75-025 | Fleet Governance Design Review | [cain-42-a75-025-fleet-governance-design-review](https://github.com/cainstudio/cain-42-a75-025-fleet-governance-design-review) | DELIVERABLE |
| CAIN-A75-026 | Signed Deliverable Pack | [cain-42-a75-026-signed-deliverable-pack](https://github.com/cainstudio/cain-42-a75-026-signed-deliverable-pack) | DELIVERABLE |
| CAIN-A75-027 | Agent Lease Review | [cain-42-a75-027-agent-lease-review](https://github.com/cainstudio/cain-42-a75-027-agent-lease-review) | DELIVERABLE |
| CAIN-A75-028 | Mobile Agent Action Review | [cain-42-a75-028-mobile-agent-action-review](https://github.com/cainstudio/cain-42-a75-028-mobile-agent-action-review) | DELIVERABLE |
| CAIN-A75-029 | Personal Context Review | [cain-42-a75-029-personal-context-review](https://github.com/cainstudio/cain-42-a75-029-personal-context-review) | DELIVERABLE |
| CAIN-A75-030 | Business-System Connector Review | [cain-42-a75-030-business-system-connector-review](https://github.com/cainstudio/cain-42-a75-030-business-system-connector-review) | DELIVERABLE |
| CAIN-A75-031 | Context Graph Review | [cain-42-a75-031-context-graph-review](https://github.com/cainstudio/cain-42-a75-031-context-graph-review) | DELIVERABLE |
| CAIN-A75-032 | Research Retrieval Provenance | [cain-42-a75-032-research-retrieval-provenance](https://github.com/cainstudio/cain-42-a75-032-research-retrieval-provenance) | DELIVERABLE |
| CAIN-A75-033 | Clinical Tool Boundary Review | [cain-42-a75-033-clinical-tool-boundary-review](https://github.com/cainstudio/cain-42-a75-033-clinical-tool-boundary-review) | DELIVERABLE |
| CAIN-A75-034 | Regulated Workflow Evidence Review | [cain-42-a75-034-regulated-workflow-evidence-review](https://github.com/cainstudio/cain-42-a75-034-regulated-workflow-evidence-review) | DELIVERABLE |
| CAIN-A75-035 | Real-Time Agent Gate Review | [cain-42-a75-035-real-time-agent-gate-review](https://github.com/cainstudio/cain-42-a75-035-real-time-agent-gate-review) | DELIVERABLE |
| CAIN-A75-036 | Threat Investigation Evidence Review | [cain-42-a75-036-threat-investigation-evidence-review](https://github.com/cainstudio/cain-42-a75-036-threat-investigation-evidence-review) | DELIVERABLE |
| CAIN-A75-037 | Enterprise Execution Governance | [cain-42-a75-037-enterprise-execution-governance](https://github.com/cainstudio/cain-42-a75-037-enterprise-execution-governance) | DELIVERABLE |
| CAIN-A75-038 | Parallel Agent Run Review | [cain-42-a75-038-parallel-agent-run-review](https://github.com/cainstudio/cain-42-a75-038-parallel-agent-run-review) | DELIVERABLE |
| CAIN-A75-039 | Fast-Path Authority Review | [cain-42-a75-039-fast-path-authority-review](https://github.com/cainstudio/cain-42-a75-039-fast-path-authority-review) | DELIVERABLE |
| CAIN-A75-040 | Creative Tool Boundary Review | [cain-42-a75-040-creative-tool-boundary-review](https://github.com/cainstudio/cain-42-a75-040-creative-tool-boundary-review) | DELIVERABLE |
| CAIN-A75-041 | Creative Workflow Provenance | [cain-42-a75-041-creative-workflow-provenance](https://github.com/cainstudio/cain-42-a75-041-creative-workflow-provenance) | DELIVERABLE |
| CAIN-A75-042 | Background Agent Lease Review | [cain-42-a75-042-background-agent-lease-review](https://github.com/cainstudio/cain-42-a75-042-background-agent-lease-review) | DELIVERABLE |
| CAIN-A75-043 | Physical Schedule Assurance Review | [cain-42-a75-043-physical-schedule-assurance-review](https://github.com/cainstudio/cain-42-a75-043-physical-schedule-assurance-review) | DELIVERABLE |
| CAIN-A75-044 | Contract Evidence Review | [cain-42-a75-044-contract-evidence-review](https://github.com/cainstudio/cain-42-a75-044-contract-evidence-review) | DELIVERABLE |
| CAIN-A75-045 | Approval-Gated Remediation Review | [cain-42-a75-045-approval-gated-remediation-review](https://github.com/cainstudio/cain-42-a75-045-approval-gated-remediation-review) | DELIVERABLE |
| CAIN-A75-046 | Ontology & Policy Review | [cain-42-a75-046-ontology-policy-review](https://github.com/cainstudio/cain-42-a75-046-ontology-policy-review) | DELIVERABLE |
| CAIN-A75-047 | Commerce Protocol Authority Review | [cain-42-a75-047-commerce-protocol-authority-review](https://github.com/cainstudio/cain-42-a75-047-commerce-protocol-authority-review) | DELIVERABLE |
| CAIN-A75-048 | Agent Checkout Mandate Review | [cain-42-a75-048-agent-checkout-mandate-review](https://github.com/cainstudio/cain-42-a75-048-agent-checkout-mandate-review) | DELIVERABLE |
| CAIN-A75-049 | Web Tool Definition Review | [cain-42-a75-049-web-tool-definition-review](https://github.com/cainstudio/cain-42-a75-049-web-tool-definition-review) | DELIVERABLE |
| CAIN-A75-050 | Agent Interaction Risk Review | [cain-42-a75-050-agent-interaction-risk-review](https://github.com/cainstudio/cain-42-a75-050-agent-interaction-risk-review) | DELIVERABLE |
| CAIN-A75-051 | Agent Identity Review | [cain-42-a75-051-agent-identity-review](https://github.com/cainstudio/cain-42-a75-051-agent-identity-review) | DELIVERABLE |
| CAIN-A75-052 | Agent-to-Agent Deal Review | [cain-42-a75-052-agent-to-agent-deal-review](https://github.com/cainstudio/cain-42-a75-052-agent-to-agent-deal-review) | DELIVERABLE |
| CAIN-A75-053 | Consumer Agent Authority Review | [cain-42-a75-053-consumer-agent-authority-review](https://github.com/cainstudio/cain-42-a75-053-consumer-agent-authority-review) | DELIVERABLE |
| CAIN-A75-054 | Deployment Trace Evaluation | [cain-42-a75-054-deployment-trace-evaluation](https://github.com/cainstudio/cain-42-a75-054-deployment-trace-evaluation) | DELIVERABLE |
| CAIN-A75-055 | Memory Evaluation Review | [cain-42-a75-055-memory-evaluation-review](https://github.com/cainstudio/cain-42-a75-055-memory-evaluation-review) | DELIVERABLE |
| CAIN-A75-056 | Benchmark Evidence Review | [cain-42-a75-056-benchmark-evidence-review](https://github.com/cainstudio/cain-42-a75-056-benchmark-evidence-review) | DELIVERABLE |
| CAIN-A75-057 | Commerce Refusal Review | [cain-42-a75-057-commerce-refusal-review](https://github.com/cainstudio/cain-42-a75-057-commerce-refusal-review) | DELIVERABLE |
| CAIN-A75-058 | Framework Evaluation Review | [cain-42-a75-058-framework-evaluation-review](https://github.com/cainstudio/cain-42-a75-058-framework-evaluation-review) | DELIVERABLE |
| CAIN-A75-059 | Browser Agent Control Review | [cain-42-a75-059-browser-agent-control-review](https://github.com/cainstudio/cain-42-a75-059-browser-agent-control-review) | DELIVERABLE |
| CAIN-A75-060 | Research Toolchain Review | [cain-42-a75-060-research-toolchain-review](https://github.com/cainstudio/cain-42-a75-060-research-toolchain-review) | DELIVERABLE |
| CAIN-A75-061 | Domain Model Authority Review | [cain-42-a75-061-domain-model-authority-review](https://github.com/cainstudio/cain-42-a75-061-domain-model-authority-review) | DELIVERABLE |
| CAIN-A75-062 | Local Agent Containment Review | [cain-42-a75-062-local-agent-containment-review](https://github.com/cainstudio/cain-42-a75-062-local-agent-containment-review) | DELIVERABLE |
| CAIN-A75-063 | Chat Approval Review | [cain-42-a75-063-chat-approval-review](https://github.com/cainstudio/cain-42-a75-063-chat-approval-review) | DELIVERABLE |
| CAIN-A75-064 | Agent Inventory Review | [cain-42-a75-064-agent-inventory-review](https://github.com/cainstudio/cain-42-a75-064-agent-inventory-review) | DELIVERABLE |
| CAIN-A75-065 | Mobile Data Boundary Review | [cain-42-a75-065-mobile-data-boundary-review](https://github.com/cainstudio/cain-42-a75-065-mobile-data-boundary-review) | DELIVERABLE |
| CAIN-A75-066 | Browser Errand Review | [cain-42-a75-066-browser-errand-review](https://github.com/cainstudio/cain-42-a75-066-browser-errand-review) | DELIVERABLE |
| CAIN-A75-067 | Campaign Authority Review | [cain-42-a75-067-campaign-authority-review](https://github.com/cainstudio/cain-42-a75-067-campaign-authority-review) | DELIVERABLE |
| CAIN-A75-068 | Third-Party Agent Review | [cain-42-a75-068-third-party-agent-review](https://github.com/cainstudio/cain-42-a75-068-third-party-agent-review) | DELIVERABLE |
| CAIN-A75-069 | Interop Authority Review | [cain-42-a75-069-interop-authority-review](https://github.com/cainstudio/cain-42-a75-069-interop-authority-review) | DELIVERABLE |
| CAIN-A75-070 | Brand Agent Review | [cain-42-a75-070-brand-agent-review](https://github.com/cainstudio/cain-42-a75-070-brand-agent-review) | DELIVERABLE |
| CAIN-A75-071 | Proactive Agent Lease Review | [cain-42-a75-071-proactive-agent-lease-review](https://github.com/cainstudio/cain-42-a75-071-proactive-agent-lease-review) | DELIVERABLE |
| CAIN-A75-072 | Saved Workflow Review | [cain-42-a75-072-saved-workflow-review](https://github.com/cainstudio/cain-42-a75-072-saved-workflow-review) | DELIVERABLE |
| CAIN-A75-073 | Industrial Knowledge Review | [cain-42-a75-073-industrial-knowledge-review](https://github.com/cainstudio/cain-42-a75-073-industrial-knowledge-review) | DELIVERABLE |
| CAIN-A75-074 | Mobile Expansion Review | [cain-42-a75-074-mobile-expansion-review](https://github.com/cainstudio/cain-42-a75-074-mobile-expansion-review) | DELIVERABLE |
| CAIN-A75-075 | Delegation Measurement Review | [cain-42-a75-075-delegation-measurement-review](https://github.com/cainstudio/cain-42-a75-075-delegation-measurement-review) | DELIVERABLE |


## CAIN-42 ecosystem and public evidence

[Three-site evidence archive](https://github.com/cainstudio/cain-42-public-evidence/tree/main/ecosystem). The ecosystem inventory maps every Agentic-75 SKU to its public delivery records and the 2026-12-04 live consistency sweep. The 259 recorded checks used publisher-authored expectations, were unsigned, and do not establish current availability or independent validation.
