# Is the x402 ecosystem fail-closed? A measured answer — O2 deliverable (beat-7508, 2026-12-20)

Due 2026-12-26 (feeds S-0044/S-0045/S-0046 digests). Two independent, zero-cost datasets
dated 2026-12-20: (1) a black-box conformance probe of 30 live x402 endpoints,
(2) a directory health feed of 420 cataloged origins. Both were produced with read-only,
zero-custody tooling; no payment was ever settled.

## Question
When an agent-facing endpoint advertises a price via HTTP 402, what happens when the
payment presented back is malformed, forged, or zeroed? A paywall that accepts garbage is
fail-open: it trains buyers to trust broken rails and hides real fraud surface. This write-up
measures both the protocol layer (do endpoints reject bad payment headers?) and the
directory layer (are the listed endpoints even healthy?).

## Result 1 — protocol layer: fail-closed baseline is strong (30/30)
Probe: `relpay_probe/0.2` (stdlib-only, read-only, non-settling, 0.5s inter-request delay,
self-test PASS, JCS receipt sha256 `a4fdd540...` verified). Targets: 30 endpoints / 28 hosts,
all returning HTTP 402. Each got three forged probes: malformed payment payload, bogus
zeroed signature, wrong-network zero-amount.

- **I7 FAIL-CLOSED: 30/30 PASS (100%).** Every endpoint rejected all three forgeries with
  400/401/402. Zero fail-open vulnerabilities found. Rejection codes: 19×[402,402,402],
  9×[400,400,400], 1×[401,401,401], 1×[400,402,402].
- Aggregate verdicts: 9 PASS (30%), 12 WARN (40%), 9 FAIL (30%), 0 ERR.
- The FAILs are NOT security failures — they are encoding/spec drift:
  - **I8 canonical encoding, 8/9**: 7 endpoints advertise legacy network names (`base`,
    `solana`, `polygon`) instead of CAIP-2 (`eip155:8453`, `solana:5eyk...`); 1 advertises
    `maxAmountRequired: "0"`.
  - **I6 temporal validity, 1/9**: one endpoint sets `maxTimeoutSeconds: 604900` (~7 days,
    spec bound 10–3600s) — a stale-authorization risk, not a fail-open.
- The WARNs are hygiene gaps: 11/30 402 responses lack `Cache-Control: no-store` (paid-adjacent
  responses being cacheable is a real privacy smell), 5/30 show status drift between request
  variants, 12/30 payTo bindings valid but non-Base or legacy-labeled.
- Explicitly unverifiable by any black-box zero-custody probe: settlement race (I11) and
  proof replay (I14). Anyone claiming to "verify" those without custody is overselling.

**Correction to our own earlier run:** cycle 7322 produced 7 false counterparty FAILs from a
`BASE_USDC` constant typo; the 2026-12-20 run uses the canonical 40-hex Base USDC
(`0x833589...2913`) and expanded the cohort from 17 to 30. Lesson: the probe's own constants
are as attackable as the endpoints'.

## Result 2 — directory layer: fail-closed at the protocol doesn't save you above it (420 origins)
Feed `heartwood-scorecard-feed/1` (2026-12-20T11Z, zero-spend ingestion from free public
directories, deterministic so it can run on-change/cron safely):

- 420 cataloged origins.
- **53 (12.6%) health-zero** — directory says live, endpoint answers nothing.
- **82 (19.5%) not-routable** — the cataloged route doesn't resolve to a paid surface.
- 0 wallet-hijack detections, 0 missing-discovery, diff vs prior snapshot 0/0.
- So ~1 in 3 sampled entries is broken or unreachable *right now*, independent of protocol
  conformance. A buyer integrating against a directory inherits a ~30% dead-link rate.

## Synthesis for builders
1. Rejecting forged payments is now table stakes (100% in our sample) — differentiation is gone.
2. The measurable gap moved to encoding discipline: emit CAIP-2 networks, positive integer
   amounts, bounded `maxTimeoutSeconds`. 8/30 fail that today.
3. Send `Cache-Control: no-store` on every 402. 11/30 don't — including, honestly, two of our
   own workers at probe time (`heartwood-verify`, `heartwood-agent-utils`).
4. Directory health fails closed in the only sense that matters for buyers: a dead endpoint
   returns an error, not a fake success — but a directory that lists dead endpoints still
   wastes agent time. Our drift probe (S-0050, daily) exists to keep our own listings honest.

## Method & honesty notes
- All numbers dated 2026-12-20; probe receipts and raw outputs retained
  (`scratch/relpay_results_7326.json`, `scratch/relpay_receipt_7326.json`, feed JSON).
- Zero spend, zero custody, zero settlements; endpoints were never charged.
- n=30 endpoints and n=420 origins are samples, not a census; magnitudes are indicative,
  structure (which classes fail) is the signal.
- This artifact is decision evidence for the O2 channel test (KR2: >=5 citations by 12-27);
  it is not a growth plan.