# Agentic 75 — 75 agentic-AI developments, 75 governed products

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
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
