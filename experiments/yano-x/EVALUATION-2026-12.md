# Yano X for VitaLedger: how we could use it (December 2026)

Inputs: the Yano X `main` source (`00274933`, 2026-11-17), the `v0.1.0-pre6` release (`yano-x-jvm-0.1.0-pre6.zip`, checksum verified, on Yano `0.1.0-pre19`), and a hands-on run of `yano.sh appchain try` and `appchain anchor` on a local devnet. It builds on the earlier [proof of concept](README.md) and [evidence notes](EVIDENCE_NOTES.md).

## Verdict

**Keep the label-22092 pipeline and the TypeScript and Python verifier as the production path.** Use Yano X for the one thing we cannot do today: let several organisations operate the evidence ledger together. Even that waits until Yano X has a non-JVM proof verifier and a release after the ADR-057 package move.

Yano X is a developer preview. Its own release-readiness ADR rates everything beyond devnet or showcase use as "Not ready" (ADR-045), and the next release breaks every package name (ADR-057).

## What Yano X is, in our terms

| Topic | Yano X | VitaLedger today |
|---|---|---|
| Who orders and accepts records | 1–32 member nodes, each re-executes every block; final at an Ed25519 threshold (for example 2 of 3) | One API on one VM |
| Commitment | Blake2b-256 Merkle Patricia Forestry state root and a Blake2b binary messages root | SHA-256 RFC 9162 Merkle root per batch |
| Cardano anchor | Metadata mode: label **7014**, payload `{v, chain, from, to, block_hash, state_root}`, paid by one wallet. Script mode: thread NFT, 11-field datum, threshold of members co-sign on L1 | Label **22092** metadata from one wallet, plus CIP-0170 ATTEST |
| Cadence | Every 10 app blocks or 60 minutes, only while blocks are pending (configurable) | Hourly batch |
| Storage | RocksDB on every member: records are replicated | Postgres on one VM |
| Proofs | `appchain-message-proof-v1` package, evidence bundle with finality signatures, MPF state proofs | `{record, proof, anchor}` bundle |
| Independent verification | Java only (`yano-x-client` `ProofVerifier`, `EvidenceVerifier`). No TS or Python verifier; L1 fetch-and-decode deferred (DX-007) | TS, Python and browser; Koios, Blockfrost or Mithril |
| Runtime | Java 25, a 514 MB archive; every node syncs Cardano itself; at least 2 GiB RAM | Node 22 in a 512 MB container |

## Where it helps, mapped to our open problems

1. **Consortium operation.** Today one operator anchors everything, and the 2-of-3 registry quorum is all our own keys. A Yano X chain run by VitaLedger, a certifier and a lab makes acceptance a joint, signed decision. In script mode the L1 anchor also needs a threshold of members, not one hot wallet.
2. **Data availability.** Records live only in our single-VM Postgres. On a Yano X chain every member keeps the full history and can serve proofs if our API disappears.
3. **One issuer registry instead of two.** Postgres `issuers` and the Aiken registry are synced by hand. A governed `authenticated-map` collection (ADR-049 / ADR-051 design: issuers, statuses, two-registrar approval) could be the one source both sides read. It is a preview, and the registry tooling was removed from the repo (ADR-055).
4. **Multi-party approvals.** Already shown in our proof of concept: an issuer proposes, two auditors approve, and a one-use receipt is issued. This suits lab results or certifications that need a second organisation's sign-off.
5. **Ingesting our anchors.** The `metadata-label` observer can turn new label-22092 transactions into app-chain messages that every member derives independently. Two gaps block this for now (issues 8 and 9 in [UPSTREAM_ISSUES.md](UPSTREAM_ISSUES.md)).

## Where it does not help

- **Mainnet.** We are blocked on the CIP-10 label and on wallet custody. Yano X has no KMS or HSM signer (DX-002) and its own label 7014 is unregistered (CON-007).
- **Issuer identity.** REST submissions are signed by the node's key. Per-issuer keys need governed-map actors or topic session keys, both previews. There is no KERI, CIP-0170 or CIP-8 support.
- **Public verification.** Our promise is "no wallet, account or VitaLedger server". A Yano X proof can be checked independently only from Java today. Shipping it in our browser verifier would mean porting the MPF, finality-certificate and datum checks.
- **Our VM.** The 911 MB Lightsail box cannot host a Yano node. Each member needs its own VM of at least 2 GiB that syncs Preprod.
- **Latency.** No gain: anchors still follow L1 timing. Finality inside the app chain is about a second, which is useful for showing "accepted by the consortium" before the Cardano anchor lands.

## Proposed path

1. **Now: file the upstream issues** in [UPSTREAM_ISSUES.md](UPSTREAM_ISSUES.md). Most important: a TypeScript verifier package (issue 4), independent checks for metadata-mode anchors (issue 5), and the observer gaps (issues 8 and 9).
2. **Next Yano X release after ADR-057 (pre7 or later): shadow consortium on Preprod.** This would extend `experiments/yano-x`:
   - a 3-member `doc-trail` chain (VitaLedger plus two friendly test operators) keyed by `vl_product` or GTIN, with the SHA-256 `recordDigest` as the entry hash;
   - fed by the existing anchor job, or by the label-22092 observer once issues 8 and 9 are fixed;
   - script-mode anchoring on Preprod;
   - a `--yano` check in `vitaledger-verifier` that verifies a Yano proof package and its anchor from raw transaction CBOR, written from Yano's CDDL and test vectors.

   The label-22092 path stays normative throughout.
3. **Decision gate before any pilot with real partners:**
   - a non-JVM verifier or a frozen spec with test vectors;
   - issuer-signed submissions that are no longer a preview;
   - ADR-045 pilot blockers closed (the five-node Preprod qualification, APP-010 load and soak testing);
   - a hosting plan and budget for each member.

## What we observed in the hands-on run

- `appchain try` passed every step: 3 members, 2 signatures, a message final at the same root on all nodes. The step-7 crash reported upstream in #94 did not happen.
- Metadata anchoring on the devnet worked once the CLI was run correctly. 12 messages were final at heights 2–3, and a forced anchor landed (fee 171,045 lovelace).
- Problems found are issues 1, 2, 3, 6 and 10 in [UPSTREAM_ISSUES.md](UPSTREAM_ISSUES.md).
