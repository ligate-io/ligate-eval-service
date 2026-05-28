# ligate-eval-service

The off-chain **Evaluation Pool** for Ligate prompt bounties: a neutral, M-of-N service that scores a worker's prompt against a buyer's test cases in a sandbox and signs an on-chain attestation when the work passes.

Design RFC: [ligate-chain#534](https://github.com/ligate-io/ligate-chain/issues/534) (`docs/protocol/prompt-evaluation-pool.md`).

## Why this exists

The Ligate **bounty** primitive pays the *submitter of an accepted attestation*. That works for fungible parallel work, but it can't directly handle the work-for-hire case ("one buyer wants one specific prompt") without someone trusted vouching that the delivered work is good. If the buyer is the judge, they can refuse to pay; if the worker is the judge, they can't be trusted. The Evaluation Pool is the neutral third party that breaks that standoff.

It is the missing piece that lets a prompt engineer get paid for a verified-working prompt, without the buyer ever seeing the prompt before settlement.

## What it guarantees

Four parties: **buyer**, **worker**, the **M-of-N Evaluation Pool**, and the **chain**.

- **The buyer can't steal the prompt** — the worker submits it encrypted to the pool; the buyer never sees it until on-chain settlement.
- **The buyer can't refuse to pay** — the *pool* signs the attestation, not the buyer.
- **The worker doesn't have to trust the buyer** — the pool is the cryptographic intermediary.
- **The pool can't unilaterally cheat** — it takes a threshold (e.g. 3 of 5) of independent evaluators to sign.
- **The worker only gets paid for work that passes** — the pool actually runs the prompt against the buyer's test cases.

## Flow

```
1. Buyer posts a bounty on-chain against the canonical eval-pool schema,
   with the pool as the attestor set. Publishes test cases off-chain.
2. Worker writes the prompt, encrypts it to the pool, submits via the intake API.
3. Pool decrypts in a sandbox, runs it against the test cases, scores it.
   If >= threshold evaluators independently agree it passes, each signs.
4. Pool submits the attestation on-chain (submitter = worker's address,
   signatures = the threshold of evaluator sigs).
5. Buyer (or anyone) calls ClaimBounty. Chain pays the worker.
6. Pool watches for the BountyClaimed event, then releases the prompt to the buyer.
```

## How it composes with the chain (no new chain crypto)

The "M-of-N" is **not** a bespoke threshold-signing scheme. It maps directly onto the chain's existing attestation primitive:

- Each evaluator node is an attestor (an ed25519 key) in the canonical eval-pool **attestor set**, registered with a threshold (e.g. 3-of-5).
- An `Attestation` already carries multiple `AttestorSignature`s, and the chain's attestation module enforces the set's threshold at submission time.
- So an evaluator that judges a prompt "passes" simply signs the attestation; a coordinator collects >= threshold signatures and submits.

The only pool-specific cryptography is the worker -> pool prompt **encryption** (so the buyer can't see it pre-settlement). v0 can keep this simple (TLS intake + encrypted-at-rest, released on settlement); threshold-decryption is a v1 hardening.

`@ligate-labs/sdk` already builds + signs + submits attestations (including the multi-signature path), so the chain-facing side is mostly SDK calls.

## Why a separate repo (and not just a Themisra feature)

The pool's **neutrality is the entire security model**. If the eval logic lived inside Themisra (a single product run by one operator), that operator could bias evaluations, and the "buyer can't refuse / pool can't cheat" guarantees would collapse. Keeping the engine separate and **open source** means:

- anyone can audit the scoring, sandboxing, and signing,
- the pool can **federate** (v1: evaluators run by >= 3 distinct organisations; v2: permissionless entry via the staking module, [ligate-chain#50](https://github.com/ligate-io/ligate-chain/issues/50)),
- the trust artifacts (scores, signatures) are verifiable on-chain independently of any UI.

The **user experience** lives on [Themisra](https://github.com/ligate-io/themisra-dashboard): worker intake, buyer test-case authoring, and the transparency view. Themisra *calls* this service; it does not *embed* it.

```
Themisra (frontend)                 ligate-eval-service (this repo)
  worker intake form      ------>   intake API (encrypted prompt in)
  buyer criteria editor             sandboxed run + score
  results / transparency  <------   threshold sign -> submit attestation
```

## Roadmap

- **v0** — Ligate Labs operates all evaluator nodes. Simple intake + sandbox + multi-sig submission. Proves the flow end-to-end.
- **v1** — Federated: evaluators run by >= 3 distinct organisations; TEE / Firecracker sandboxing.
- **v2** — Permissionless evaluator entry via stake-to-evaluate ([ligate-chain#50](https://github.com/ligate-io/ligate-chain/issues/50)).

## Proposed stack (not yet locked)

TypeScript, reusing `@ligate-labs/sdk` for attestation building/signing/submission and the first-class LLM provider SDKs for evaluation. This also aligns with Themisra (Next.js/TS). The sandbox isolation tightens over the roadmap (process isolation -> Firecracker/TEE). Open to revisiting before the first line of service code lands.

## Status

Scaffolding / design phase. No service code yet. Tracking the v0 build under the RFC's sub-issues (see ligate-chain#534).

## License

Dual-licensed under Apache-2.0 or MIT, at your option. See [LICENSE-APACHE](LICENSE-APACHE) and [LICENSE-MIT](LICENSE-MIT).
