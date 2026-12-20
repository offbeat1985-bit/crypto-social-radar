# Weekly Social Radar Research Report
Period: 2026-12-13 to 2026-12-20 (UTC)

- Daily collection runs: 7/7 (scheduled; may be delayed or skipped)
- Candidate-day signals: 0
- Independently supported signals: 0
- Verified 1/3/7-day price outcomes: 0
- **Forecast quality: see forward-only price validation below; no skill claim without adequate samples and controls.**
- No trading. Scores are not probabilities.

## Collection limitations
- 2026-12-13: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-15: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-16: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-17: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests", "google_news: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-18: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-19: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-20: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]

## Source health and coverage
- coindesk: ok, 15 items
- cointelegraph: ok, 30 items
- decrypt: ok, 37 items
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

- Latest price feed: 2026-12-20 / ok / coingecko: 100 coin prices; 0 signal assets; 0 DEX contracts
- Saved price snapshots: 6200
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

- dexscreener: ok, 17 runs
- geckoterminal: error, 1 runs
- geckoterminal: ok, 16 runs
- pair_collection: ok, 17 runs
- Pair snapshots this week: 2920
- Unique tokens from dexscreener: 650
- Unique tokens from geckoterminal: 381
- Discovery scores are exploratory, not calibrated probabilities. One 24h volume measurement is not a 4h volume measurement.
- Candidate and security statuses are NOT investment recommendations; unverified means unverified.
- 2026-12-20T05:21:58+00:00 solana LAURA: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 solana ZOGE: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 solana Jesus: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 robinhood AGI: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 robinhood CLWCAT: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 bsc 善绵绵: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 bsc 币安不打羊: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 base QUADRA: needs_review, score 100.0; security not independently verified
- 2026-12-20T05:21:58+00:00 solana CBUCKS: needs_review, score 99.4; security not independently verified
- 2026-12-20T05:21:58+00:00 solana NYAN: needs_review, score 97.9; security not independently verified
- 2026-12-20T05:21:58+00:00 ink PIRATES: needs_review, score 87.8; security not independently verified
- 2026-12-20T05:21:58+00:00 bsc BREW: needs_review, score 73.6; security not independently verified
- 2026-12-20T05:21:58+00:00 solana MoonBoy: needs_review, score 72.4; security not independently verified
- 2026-12-19T23:12:22+00:00 solana three: needs_review, score 100.0; security not independently verified
- 2026-12-19T23:12:22+00:00 solana SNIBBU: needs_review, score 100.0; security not independently verified

## V4.1 forward-only shadow evaluation (frozen rules)

- Not financial advice; no orders, no automatic weight changes.
- First observation per asset per UTC day; outcomes use same DEX pair and 1/3/7-day targets.
- Controls are a deterministic 20% sample of eligible watch-only assets, not matched random controls.
- Missing quotes and delistings are separately counted; ignoring them biases returns upward.
- 24h volume is a rolling 24h measure, not a four-hour acceleration measure.
- Frozen predictions: 2418
- signal cohort: 1382 predictions
  - 1d: evaluated=965; missing=388; mean=-16.29%; positive=32.4%
  - 3d: evaluated=853; missing=455; mean=-21.29%; positive=27.7%
  - 7d: evaluated=666; missing=573; mean=-28.38%; positive=20.6%
- control cohort: 1036 predictions
  - 1d: evaluated=650; missing=365; mean=-9.90%; positive=31.5%
  - 3d: evaluated=644; missing=334; mean=-8.49%; positive=27.8%
  - 7d: evaluated=456; missing=445; mean=-13.80%; positive=22.6%
- Agent B market-only support does not mean contract safety; unverified remains unverified.
- Agent A watch_only / Agent B unconfirmed: 846
- Agent A candidate / Agent B unconfirmed: 815
- Agent A candidate / Agent B supported_market_only: 566
- Agent A watch_only / Agent B supported_market_only: 190
- Agent A candidate / Agent B rejected: 1
