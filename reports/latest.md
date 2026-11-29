# Weekly Social Radar Research Report
Period: 2026-11-22 to 2026-11-29 (UTC)

- Daily collection runs: 8/7 (scheduled; may be delayed or skipped)
- Candidate-day signals: 0
- Independently supported signals: 0
- Verified 1/3/7-day price outcomes: 0
- **Forecast quality: see forward-only price validation below; no skill claim without adequate samples and controls.**
- No trading. Scores are not probabilities.

## Collection limitations
- 2026-11-22: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-23: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-24: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-25: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-26: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-27: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-28: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-11-29: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]

## Source health and coverage
- coindesk: ok, 25 items
- cointelegraph: ok, 30 items
- decrypt: ok, 36 items
- google_news: ok, 100 items
- reddit_cryptocurrency: error, 0 items (HTTPError: HTTP Error 404: Not Found)
- reddit_cryptomoonshots: error, 0 items (HTTPError: HTTP Error 429: Too Many Requests)
- reddit_memecoins: error, 0 items (HTTPError: HTTP Error 429: Too Many Requests)

## Signals and adversarial checks
No qualifying signals recorded.

## Model improvement proposals
- Increase verified source coverage before changing scoring weights.
- Add contract-level token disambiguation and historical backtesting.
- Maintain a frozen baseline and evaluate changes only on subsequent unseen data.

## Important caveats
- Public RSS does not cover all coins or all social media.
- No historical price data ingestion is included, so this version cannot demonstrate profitable prediction.
- A GitHub scheduled job is not guaranteed to run at the exact time; free quotas and platform terms may change.

## Forward-only price validation

- Latest price feed: 2026-11-29 / ok / coingecko: 100 coin prices; 0 signal assets; 0 DEX contracts
- Saved price snapshots: 4400
- Matched asset predictions: 0
- Top-100 ticker matches or Ethereum contract-address DEX matches only; no backfilled entries. CoinPaprika is an outage fallback, not an interchangeable historical ID.
### 1-day validation
- Agent A candidates: n=0; insufficient observations or BTC benchmark
- Agent B supported: n=0; insufficient observations or BTC benchmark
- Agent A rejected by B: n=0; insufficient observations or BTC benchmark
### 3-day validation
- Agent A candidates: n=0; insufficient observations or BTC benchmark
- Agent B supported: n=0; insufficient observations or BTC benchmark
- Agent A rejected by B: n=0; insufficient observations or BTC benchmark
### 7-day validation
- Agent A candidates: n=0; insufficient observations or BTC benchmark
- Agent B supported: n=0; insufficient observations or BTC benchmark
- Agent A rejected by B: n=0; insufficient observations or BTC benchmark
Scores are not probabilities. BTC is a benchmark, not a matched random-signal control. Small samples cannot establish predictive skill.


## DEX discovery (experimental, not trading signals)

- dexscreener: ok, 15 runs
- geckoterminal: ok, 15 runs
- pair_collection: ok, 15 runs
- Pair snapshots this week: 2582
- Unique tokens from dexscreener: 613
- Unique tokens from geckoterminal: 33
- Discovery scores are exploratory, not calibrated probabilities. One 24h volume measurement is not a 4h volume measurement.
- Candidate and security statuses are NOT investment recommendations; unverified means unverified.
- 2026-11-28T08:07:14+00:00 solana BRUH: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 ethereum PEI: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 elysium TAIL: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 elysium QUOTED: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 elysium VOLTA: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 bsc TeslaSI: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 bsc 幸运羊 : needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 bsc DragonRiders: needs_review, score 100.0; security not independently verified
- 2026-11-28T08:07:14+00:00 solana 1: needs_review, score 96.7; security not independently verified
- 2026-11-28T08:07:14+00:00 solana Marvin: needs_review, score 94.6; security not independently verified
- 2026-11-28T08:07:14+00:00 bsc BREW: needs_review, score 72.9; security not independently verified

## V4.1 forward-only shadow evaluation (frozen rules)

- Not financial advice; no orders, no automatic weight changes.
- First observation per asset per UTC day; outcomes use same DEX pair and 1/3/7-day targets.
- Controls are a deterministic 20% sample of eligible watch-only assets, not matched random controls.
- Missing quotes and delistings are separately counted; ignoring them biases returns upward.
- 24h volume is a rolling 24h measure, not a four-hour acceleration measure.
- Frozen predictions: 1754
- signal cohort: 1021 predictions
  - 1d: evaluated=877; missing=124; mean=-18.64%; positive=30.8%
  - 3d: evaluated=729; missing=232; mean=-24.07%; positive=25.8%
  - 7d: evaluated=588; missing=301; mean=-29.92%; positive=19.7%
- control cohort: 733 predictions
  - 1d: evaluated=592; missing=119; mean=-11.48%; positive=30.7%
  - 3d: evaluated=525; missing=160; mean=-10.19%; positive=25.3%
  - 7d: evaluated=398; missing=231; mean=-13.23%; positive=21.4%
- Agent B market-only support does not mean contract safety; unverified remains unverified.
- Agent A candidate / Agent B unconfirmed: 608
- Agent A watch_only / Agent B unconfirmed: 602
- Agent A candidate / Agent B supported_market_only: 412
- Agent A watch_only / Agent B supported_market_only: 131
- Agent A candidate / Agent B rejected: 1
