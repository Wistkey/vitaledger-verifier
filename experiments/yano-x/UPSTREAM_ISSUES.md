# Draft issues for Yano X (and the Yano host)

Ready to paste into <https://github.com/bloxbean/yano-x/issues/new> (and <https://github.com/bloxbean/yano/issues/new> for the issues marked **Yano**). I checked them against all 51 existing yano-x issues on 2026-12-09 and none is a duplicate.

Environment for the issues marked "reproduced": `yano-x-jvm-0.1.0-pre6.zip` (SHA-256 `861a6c68…499`, Yano `0.1.0-pre19`), Temurin 25.0.5.1, Ubuntu 24.04 x64, `./yano.sh appchain try` devnet. Source references are to `main` at `00274933`.

| # | Repo | Kind | Title |
|---|---|---|---|
| 1 | yano-x | bug, reproduced | `appchain anchor` exits 1 silently when stdin is not a terminal |
| 2 | Yano (and yano-x CLI) | bug, reproduced | `yano.sh` ignores `JAVA_HOME` and does not check the Java version |
| 3 | yano-x | bug, reproduced | A proof package for a not-yet-anchored message names an older anchor and looks the same as a covered one |
| 4 | yano-x | feature | Publish a JavaScript/TypeScript proof verifier (and a Python one) |
| 5 | yano-x | feature/docs | Specify and support independent checks of metadata-mode anchors |
| 6 | Yano | feature, reproduced | Blockfrost-compatible API: add `/txs/{hash}/metadata` and `/txs/{hash}/cbor` |
| 7 | yano-x | docs | Docs contradict the pre6 distribution and the anchor ABI |
| 8 | yano-x | feature | `metadata-label` observer cannot be limited to trusted senders |
| 9 | yano-x | feature | `metadata-label` observer re-encodes the label value instead of keeping the original bytes |
| 10 | yano-x | release | `SHA256SUMS` does not cover the bundled-JRE archives |
| 11 | yano-x | feature | Sign webhook deliveries |
| 12 | yano-x | feature | An evidence profile that does not require S3, IPFS and Kafka |

---

## 1. `appchain anchor` exits 1 silently when stdin is not a terminal

**What happens.** At the end, `./yano.sh appchain try` suggests:

```
try the optional step:  yano.sh appchain anchor --node-dir appchain-try/alice/yano-node
```

Run without a terminal (CI, a script, `</dev/null`), the command prints its two information lines and exits 1. It prints no error, and anchoring is still "not set up":

```
$ ./yano.sh appchain anchor --node-dir appchain-try/alice/yano-node </dev/null; echo $?
Anchoring writes orders's height and state root to Cardano (devnet) every 10 blocks, in metadata mode (about 0.2 ADA per anchor).
The anchor wallet lives only on this node. Fund it only with what you are willing to spend on fees: its balance is the spending limit.
1
```

**Cause.** `AnchorCommand.java:106` calls `terminal.confirm(..., false)`. `Terminal.confirm` returns the fallback (`false`) when not interactive, and the command then returns `FAILURE` without a message.

**Expected.** When not interactive and `--yes` is missing, print something like "Not a terminal: pass --yes to make this node the anchor leader" (and exit 2, or whatever the CLI uses for usage errors). Also, `appchain anchor --help` prints only the usage line, so `--yes`, `--key`, `--ada` and `--take-over` are not explained.

---

## 2. `yano.sh` ignores `JAVA_HOME` and does not check the Java version (Yano)

**What happens.** `tools/yano-appchain/bin/yano-appchain` (Gradle start script) uses `$JAVA_HOME/bin/java`. `yano.sh` runs `exec java …` (lines ~503 and 521), so it uses whatever `java` is first on `PATH`. When the two differ (here `JAVA_HOME` was Java 25 and `PATH` had a system Java 21), the CLI works, but the node it starts or restarts dies:

```
$ ./yano.sh appchain anchor --node-dir appchain-try/alice/yano-node --yes
✓ Created the anchor wallet key in …/secrets/anchor.key
Restarting this node with the new anchor settings …
✓ Stopped alice; its data is kept
Starting alice (demo) on devnet, HTTP 8080, node port 13337
The node stopped during startup; see …/logs/node.log
```

`node.log`:

```
ERROR [io.qua.run.Quarkus] Error running Quarkus: java.lang.ExceptionInInitializerError
Caused by: java.lang.UnsupportedClassVersionError: org/yanoproject/app/PluginClassLoaderProducer has been compiled by a more recent version of the Java Runtime (class file version 69.0), this version of the Java Runtime only recognizes class file versions up to 65.0
```

The node also stays down: the anchor wallet was already created, and the next `appchain anchor` says "Start this node first".

**Expected.**
- `yano.sh` prefers `$JAVA_HOME/bin/java` when it is set, as the Gradle start scripts do.
- Before launching, it checks that the major version is at least 25 and fails with one clear line naming the Java it found.
- The generated systemd unit (`yano-appchain-<name>.service`) sets `Environment=JAVA_HOME=…` (or `PATH`). Today it sets only `YANO_HOME`, so it will hit the same problem on a host whose default Java is older.

`yano.sh` comes from the Yano base distribution, so the launcher fix probably belongs in `bloxbean/yano`. The systemd unit comes from the yano-x CLI.

---

## 3. A proof package for a not-yet-anchored message names an older anchor and looks the same as a covered one

**Reproduce.** With metadata anchoring on, submit messages so that the latest block is above the last anchor. Then request `GET /api/v1/app-chain/chains/orders/messages/{id}/proof-package` for a message in that newest block.

**Actual (message at height 3, last anchor at height 2):**

```json
"anchorReference": {"anchoredHeight": 2, "transactionHash": "f35301c3…", …},
"verificationPolicy": "NODE_CONFIRMED_ANCHOR_LINKAGE",
"verification": {"availability": "LOCALLY_RETAINED", "authoritative": false, "messageLocated": true, "messageIncluded": true},
"evidence": {…, "anchor": null}
```

After a forced anchor covers height 3, `anchorReference` moves to height 3. The top-level `verificationPolicy` and `verification` fields stay exactly the same. The only difference a client can see is `evidence.anchor` going from `null` to an object, and `anchorReference.anchoredHeight` falling below `messageInclusionProof.blockHeight`.

**Why it matters.** An integrator who shows "anchored on Cardano, tx f353…" from `anchorReference` would show a transaction that does not commit to the message.

**Expected.**
- An explicit coverage field, for example `anchorCoverage: "COVERED" | "PENDING"`, or omit `anchorReference` when it does not cover the message's height.
- A note in tutorial 07 §6.

Related: `AppLedgerRuntime.java:2588` always emits `NODE_CONFIRMED_ANCHOR_LINKAGE`. `CALLER_PINNED_ROOT_OR_ANCHOR` and `INDEPENDENT_CARDANO_ANCHOR` exist in `MessageProofPackageV1.VerificationPolicy` but are never produced. Either document how a client obtains them or drop them.

---

## 4. Publish a JavaScript/TypeScript proof verifier (and a Python one)

**Use case.** We anchor food-evidence records on Cardano. Anyone must be able to verify them in a browser or a script, without a server, a wallet or a JVM. Today independent verification of Yano X proofs is Java only (`yano-x-client` `ProofVerifier.verifyCertified` and `EvidenceVerifier`, Java 25). `sdk/javascript` covers topic policies only (CBOR, canonical values, Blake2b, topic frames) and is not on npm.

**Ask.** An npm package (ESM, browser-safe, no native dependencies) that verifies:
1. the message inclusion path (`binary-merkle-blake2b256-v1`);
2. MPF proofs (`mpf-blake2b256-v1`, `mpf-proof-wire-v1`);
3. the v3 block hash and the threshold finality certificate against a pinned chain profile;
4. evidence-segment hash chaining up to the anchored block;
5. decoding of the anchor payload (metadata mode) and datum (script mode) from raw transaction CBOR. The caller supplies the CBOR, so the package does no network I/O.

Much of this already exists in TypeScript in the console (`framework/rest/console/src/lib/appchain/normalized-mpf.ts`, `message-proof.ts`), and test vectors are in `framework/rest/console/test-vectors/`. Extracting and publishing them would mostly settle this.

A small standard-library Python verifier, or a language-neutral conformance-vector set plus normative prose for steps 1–5, would let other implementations follow.

---

## 5. Specify and support independent checks of metadata-mode anchors

Metadata mode is the default (`appchain anchor`), but tutorial 07 §7 steps 5–7 describe only script-mode checks: validator address, thread asset, inline datum.

For metadata mode, a third party needs:
- a normative CDDL for the label payload `{v, chain, from, to, block_hash, state_root}`. Today it is defined only by `AnchorService.java:360-372` and one sentence in `APP_CHAIN_USER_GUIDE.md:483`;
- a statement of how strings longer than 64 bytes are encoded. Chain ids may be up to 128 bytes, and CCL `CBORMetadataMap.put(String,String)` splits long strings into a list of 64-character chunks; multi-byte UTF-8 might exceed the 64-byte ledger limit;
- the rule for linking `[from, to]` to a block in a message's evidence bundle, and what to do when several anchors cover a range;
- the trust statement (who may write anchors for a chain), since anyone can write label 7014.

This is related to DX-007 (public-source anchor verification) and CON-007 (label 7014 unregistered) in `adr/app-layer/open_item.md`. We are in the same position with our own label, 22092, and are happy to share notes on CIP-10 registration.

---

## 6. Blockfrost-compatible API: add `/txs/{hash}/metadata` and `/txs/{hash}/cbor` (Yano)

On a Yano devnet node (from `appchain try`):

```
GET /api/v1/txs/d765afdd…6744           -> 200 (summary)
GET /api/v1/txs/d765afdd…6744/metadata  -> 404 Resource not found
GET /api/v1/txs/d765afdd…6744/cbor      -> 404 Resource not found
```

Independent verifiers, including ours, check anchors from the transaction's raw CBOR: hash the body, check the auxiliary-data hash, decode the metadata. Without these endpoints a Yano devnet cannot be used as the data source in end-to-end tests of such verifiers, and anchor metadata cannot be read from the node at all.

Also, the OpenAPI lists debug routes as `/api/v1/api/debug/...` (a doubled `api` segment), which looks unintended.

---

## 7. Docs contradict the pre6 distribution and the anchor ABI

- **Connectors.** `docs/appchain/OPTIONAL_CONNECTORS.md:3-5`, `docs/appchain/CAPABILITIES.md:73-77` and `docs/APP_CHAIN_USER_GUIDE.md:1085` say Kafka, S3, IPFS and Cardano payments are "not present in the stock distribution". The pre6 ZIP's `plugins/` contains `yano-x-kafka-bundle`, `yano-x-objectstore-s3-bundle`, `yano-x-ipfs-bundle` and `yano-x-effects-cardano-bundle`, and `config/jvm-distribution-v1.json` lists them in `defaultBundleIds`.
- **Anchor datum.** `docs/APP_CHAIN_USER_GUIDE.md:540` says the v1 datum has "seven fields". `anchor-v1.cddl` and `anchor.ak` define 11 (version, chain-id, chain-genesis-id, application-id, commitment-profile-id, format-fingerprint, height, block-hash, state-root, member-keys, threshold), as tutorial 07 lists.
- **Version drift.**
  - `docs/site/modules.md:25-29`, `docs/site/build-from-source.md:59-63` and `www/.../reference/modules.md` show Yano X `0.1.0-pre4` and Yano `0.1.0-pre19`.
  - `docs/site/ai-starter-pack.md:50-51` shows `0.1.0-pre20-bf45507fd`.
  - `gradle.properties` has `version=0.1.0-pre6`, the released version, on code that differs from the tag (the ADR-057 package move) and on a Yano SNAPSHOT. The snapshot workflow (`bloxbean-snapshot.yml:82-84`) would refuse that version.
- **Stale trackers and links.**
  - `adr/app-layer/open_item.md` links `adr/todo_header_continuity_recovery.md` (NODE-002), which does not exist.
  - ADR-056 is "Proposed" in `adr/README.md:35`, but `request`, `join`, `seal` and `invite` ship in the CLI.
  - `docs/appchain/DEPLOYMENT_EXPERIENCE_REVIEW_AND_PLAN.md` has 4 links to deleted files.
- **Nit.** `framework/rest/console/src/lib/appchain/proof-verification.ts:4` names the state-root pattern `SHA256`; roots are Blake2b-256.

---

## 8. `metadata-label` observer cannot be limited to trusted senders

`MetadataLabelObserver` (`framework/cardano/.../MetadataLabelObserver.java`) takes only `label`. Every valid transaction carrying that label becomes an observation, whoever wrote it. Anyone can write any metadata label, so for a registry or anchor-mirroring use case each state machine must re-derive the sender. But the observation carries only the tx hash, slot, block hash and label value, not the inputs, required signers or witnesses.

**Ask.** Optional filters such as `observers.<id>.from-address` / `required-signer` (key hash). Alternatively, include the transaction's required signers and vkey-witness key hashes in the observation, so a state machine can filter deterministically.

**Use case.** Mirroring an existing anchor stream (ours: label 22092 from a pinned address) into a consortium chain.

---

## 9. `metadata-label` observer re-encodes the label value instead of keeping the original bytes

`extractLabel` decodes the metadata and re-encodes the label's value with `CborEncoder` (comment: "The re-encoded CBOR of the watched label's value"). When the original used a non-canonical encoding (indefinite-length arrays or maps, non-minimal integers, chunked strings), the observed bytes differ from what is on chain.

Any scheme that commits to the exact metadatum bytes can then no longer be checked from the observation. CIP-0170 ATTEST, for example, commits to the Blake3 digest of the exact label bytes.

**Ask.** Keep the original byte slice for the label value: slice the auxiliary-data CBOR, or keep the original encoding. If re-encoding is deliberate, for determinism across members, document it and also expose the original bytes or their hash.

---

## 10. `SHA256SUMS` does not cover the bundled-JRE archives

The `v0.1.0-pre6` `SHA256SUMS` lists three files (`yano-x-deploy`, `yano-x-jvm`, `yano-x-plugin-pack`). The release also has `yano-x-jvm-0.1.0-pre6-linux-x64.zip`, `-linux-arm64.zip` and `-macos-arm64.zip`. These are the archives with a bundled Java runtime, aimed at users without Java. `docs/RELEASE_DOWNLOADS.md` tells everyone to check archives with `sha256sum --check --ignore-missing SHA256SUMS`, which reports nothing at all for these. Include them in `SHA256SUMS`, and ideally add signatures or provenance attestations.

---

## 11. Sign webhook deliveries

`WebhookSink` POSTs finalized blocks with only `X-App-Chain-Id` and `X-App-Chain-Height` headers. A receiver cannot tell a genuine delivery from a forged one without re-verifying every finality certificate.

**Ask.** An optional shared secret per sink and an `X-App-Chain-Signature: sha256=<HMAC of the body>` header, with a timestamp to prevent replay, in the style GitHub and Stripe use.

---

## 12. An evidence profile that does not require S3, IPFS and Kafka

`evidence-submit-v1` (`evidence-v1.cddl:17-21`) requires an object-store put, an IPFS pin and a Kafka target on every submission. Many evidence users (food-safety records in our case) need only a SHA-256 digest, an issuer and a status history, with the documents kept by the issuer.

**Ask.** Make the connector targets optional in a v2 command, or document the recommended stock alternative. For example, `doc-trail` with a SHA-256 entry hash, or the ADR-051 DPP collections on `authenticated-map`, with a supported way to get per-issuer signatures rather than the node key.
