# Weekly Social Radar Research Report
Period: 2026-12-20 to 2026-12-27 (UTC)

- Daily collection runs: 8/7 (scheduled; may be delayed or skipped)
- Candidate-day signals: 0
- Independently supported signals: 0
- Verified 1/3/7-day price outcomes: 0
- **Forecast quality: see forward-only price validation below; no skill claim without adequate samples and controls.**
- No trading. Scores are not probabilities.

## Collection limitations
- 2026-12-20: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-21: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-22: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-23: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-24: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-25: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-26: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-27: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]

## Source health and coverage
- coindesk: ok, 15 items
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

- Latest price feed: 2026-12-27 / ok / coingecko: 100 coin prices; 0 signal assets; 0 DEX contracts
- Saved price snapshots: 6900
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

- dexscreener: ok, 23 runs
- geckoterminal: ok, 23 runs
- pair_collection: ok, 23 runs
- Pair snapshots this week: 3939
- Unique tokens from dexscreener: 829
- Unique tokens from geckoterminal: 333
- Discovery scores are exploratory, not calibrated probabilities. One 24h volume measurement is not a 4h volume measurement.
- Candidate and security statuses are NOT investment recommendations; unverified means unverified.
- 2026-12-27T06:05:17+00:00 solana three: needs_review, score 100.0; security not independently verified
- 2026-12-27T06:05:17+00:00 solana FlyTrader: needs_review, score 100.0; security not independently verified
- 2026-12-27T06:05:17+00:00 bsc GMC: needs_review, score 100.0; security not independently verified
- 2026-12-27T06:05:17+00:00 base QUADRA: needs_review, score 100.0; security not independently verified
- 2026-12-27T06:05:17+00:00 ink INKAT: needs_review, score 97.2; security not independently verified
- 2026-12-27T06:05:17+00:00 ink SENTRY: needs_review, score 97.1; security not independently verified
- 2026-12-27T06:05:17+00:00 pulsechain DEX: needs_review, score 94.5; security not independently verified
- 2026-12-27T06:05:17+00:00 bsc 幸运羊 : needs_review, score 93.0; security not independently verified
- 2026-12-27T06:05:17+00:00 bsc 中文币: needs_review, score 90.5; security not independently verified
- 2026-12-27T06:05:17+00:00 solana SNIBBU: needs_review, score 90.0; security not independently verified
- 2026-12-27T06:05:17+00:00 solana DIGS: needs_review, score 83.9; security not independently verified
- 2026-12-27T06:05:17+00:00 solana DCA: needs_review, score 80.8; security not independently verified
- 2026-12-27T06:05:17+00:00 base SVAG: needs_review, score 69.0; security not independently verified
- 2026-12-27T06:05:17+00:00 ethereum MEH: needs_review, score 62.0; security not independently verified
- 2026-12-27T06:05:17+00:00 base HI: needs_review, score 56.0; security not independently verified

## V4.1 forward-only shadow evaluation (frozen rules)

- Not financial advice; no orders, no automatic weight changes.
- First observation per asset per UTC day; outcomes use same DEX pair and 1/3/7-day targets.
- Controls are a deterministic 20% sample of eligible watch-only assets, not matched random controls.
- Missing quotes and delistings are separately counted; ignoring them biases returns upward.
- 24h volume is a rolling 24h measure, not a four-hour acceleration measure.
- Frozen predictions: 2680
- signal cohort: 1544 predictions
  - 1d: evaluated=1062; missing=452; mean=-15.11%; positive=32.7%
  - 3d: evaluated=952; missing=522; mean=-19.58%; positive=29.7%
  - 7d: evaluated=771; missing=611; mean=-24.26%; positive=22.7%
- control cohort: 1136 predictions
  - 1d: evaluated=710; missing=409; mean=-11.10%; positive=30.4%
  - 3d: evaluated=709; missing=386; mean=-9.54%; positive=28.3%
  - 7d: evaluated=562; missing=472; mean=-13.15%; positive=26.7%
- Agent B market-only support does not mean contract safety; unverified remains unverified.
- Agent A watch_only / Agent B unconfirmed: 930
- Agent A candidate / Agent B unconfirmed: 896
- Agent A candidate / Agent B supported_market_only: 647
- Agent A watch_only / Agent B supported_market_only: 204
- Agent A watch_only / Agent B rejected: 2
- Agent A candidate / Agent B rejected: 1
