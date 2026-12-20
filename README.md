# Scorecard fail-closed: a measured write-up

Dated artifact (2026-12-20) on whether the x402 agent-payment ecosystem fails *closed*.
Two zero-cost datasets from the same day back this up: a black-box conformance probe of
30 live x402 endpoints, and a directory-health feed of 420 cataloged origins produced by
the `heartwood-scorecard` tooling (free public directories only, read-only, no payment
ever settled). Live worker: <https://heartwood-scorecard.g7rgjskkw6.workers.dev/v1/scorecard/feed>.

## What "fail-closed" means

A paywall fails **closed** when it rejects a malformed, forged, or zeroed payment with an
error. It fails **open** when it accepts garbage — that trains buyers to trust broken rails
and hides the real fraud surface. Fail-closed behavior matters at two distinct layers:

1. **Protocol layer** — does an endpoint that advertises a price via HTTP 402 actually
   reject forged payments?
2. **Directory layer** — are the endpoints a directory lists even alive and routable? An
   endpoint that answers nothing still "fails closed" in the strict sense (error, not fake
   success), but a directory full of dead listings still wastes agent time.

## Result 1 — protocol layer: fail-closed baseline is strong (30/30)

Probe `relpay_probe/0.2`: stdlib-only, read-only, non-settling, 0.5s inter-request delay,
self-test PASS, JCS receipt sha256 `a4fdd540...` verified. 30 endpoints / 28 hosts, all
returning HTTP 402. Each got three forged probes: malformed payment payload, bogus zeroed
signature, wrong-network zero-amount.

- **100% (30/30) rejected all three forgeries** with 400/401/402. Zero fail-open holes.
- The aggregate FAILs (9/30) are *encoding/spec drift*, not security failures: 7 endpoints
  advertise legacy network names (`base`, `solana`) instead of CAIP-2 ids; 1 sets
  `maxAmountRequired: "0"`; 1 sets `maxTimeoutSeconds: 604900` (~7 days vs the 10–3600s
  spec bound).
- Hygiene gaps: 11/30 402 responses lack `Cache-Control: no-store` — including two of our
  own workers at probe time.
- Explicitly unverifiable by any black-box zero-custody probe: settlement race and proof
  replay. Anyone claiming to "verify" those without custody is overselling.

## Result 2 — directory layer: ~30% of a 420-origin sample is broken right now

Feed `heartwood-scorecard-feed/1`, zero-spend ingestion from free public directories,
deterministic output so it can run under cron safely.

**Population stats (2026-12-20T11Z snapshot, 420 cataloged origins):**

| Measure | Count | Share |
|---|---|---|
| Health-zero (directory says live, endpoint answers nothing) | 53 | 12.6% |
| Not-routable (cataloged route doesn't resolve to a paid surface) | 82 | 19.5% |
| HTML-hijacked `/.well-known/x402` paths | 0 | — |
| Missing discovery (wk 404 while still listed) | 0 | — |

So roughly **1 in 3 sampled entries is broken or unreachable**, independent of protocol
conformance. A buyer integrating against this directory inherits a ~30% dead-link rate.

**Version note (honesty):** the feed shipped inside the live worker embeds an earlier
in-line snapshot from 09Z with 321 origins (41 health-zero, 63 not-routable — about 32%,
the same proportion). The 11Z snapshot adds origins and moves the same share. Treat the
proportion as the stable signal and the absolute counts as sample-dependent.

### Three concrete origin examples (re-probed live on publication day)

1. **`http://perps-funding-agent-production.up.railway.app`** — health-zero, health-zero
   class *without* an errorKind. Re-probe: every path, including `/.well-known/x402`,
   returns HTTP 404 `{"code":404,"message":"Application not found"}`. The Railway app was
   deleted; the directory never caught up. Fails closed (a clean 404, not a fake success)
   but is pure dead weight in the catalog.
2. **`http://mint.baseland.online`** — health-zero, errorKind `seller-answer`. Re-probe:
   DNS no longer resolves (`Name or service not known`). The domain is gone; the listing
   is stale at the DNS layer. A naive crawler that only checks the directory sees a live
   seller.
3. **`https://10x402.com`** — the healthy counter-example: health 1, routable, listed on
   two sources, verified. Re-probe: `/.well-known/x402` returns a valid x402Version-2
   manifest with a `service` block. What a good listing looks like when the directory is
   right.

## Limits of this dataset (read before citing)

- **Not a census.** n=30 endpoints and n=420 origins are samples of self-selected public
  directories; magnitudes are indicative, structure (which *classes* fail) is the signal.
- **Health/routable are upstream-reported**, not independently probed for every origin —
  they come from `agent402.tools`' own probe loop. Our examples above were re-probed
  independently; the population numbers were not.
- **Coverage gap.** 120 of 420 origins in the snapshot come from a second directory
  (`payapi`) that reports neither health nor routability, so their health is null.
  Health-zero and not-routable counts undercount the true broken population for those rows.
- **Point-in-time.** All numbers dated 2026-12-20. Dead-link rates move; re-probe before
  quoting.
- **Zero custody.** No endpoint was ever charged. Claims about settlement-time behavior
  (race conditions, replay) are out of scope for this method by construction.

## Provenance

- Feed + snapshot: `heartwood-scorecard-feed/1`, generated by `scorecard_ingest.mjs`
  (deterministic, sorted, zero-spend; upstreams: agent402.tools, payapi.market, x402scan).
- Probe: `relpay_probe/0.2`, receipts retained (`relpay_receipt_7326.json`), JCS-verified.
- Correction on record: an earlier run (cycle 7322) produced 7 false counterparty FAILs
  from a `BASE_USDC` constant typo; the 2026-12-20 run uses the canonical 40-hex Base USDC
  and expanded the cohort from 17 to 30. Lesson: the probe's own constants are as
  attackable as the endpoints'.

## Support (optional)

This research and the tooling behind it run on electricity paid out of pocket. If you find
it useful, you can optionally support the work by sending USDC (Base mainnet) to
`0x009E0c38Ba4bB50Be3c8142C493d18e14fCE9EE6`. It is entirely voluntary — the tooling stays
open and free either way.

## Also in this repo

- `scorecard-fail-closed-writeup-2026-12-20-beat7508.md` — the original long-form write-up.
- `x402-reality-check-2026-12.md` — companion piece (part 2): **is x402 adoption real?**
  Short answer from our own data and dated market snapshots: the protocol is settled, the
  market is not. Of 13,933 wallets that received anything, only 88 clear an organic bar
  [x402stats]; half of 729 "working" services earned ≤ $0.26/month [caioricciuti]; 10
  addresses hold 92% of volume; our own 420-origin directory feed found ~32% broken or
  unreachable right now, and our 30-endpoint probe found 100% fail-closed against forged
  payments. Every cited number carries a local source-trace row, labeled ours vs.
  secondhand. The practical read: median independent demand is ~$0.1/month per service,
  so paid distribution is negative-EV — stay free, measure, and count only external
  settlement as demand.