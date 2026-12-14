# Weekly Social Radar Research Report
Period: 2026-12-07 to 2026-12-14 (UTC)

- Daily collection runs: 6/7 (scheduled; may be delayed or skipped)
- Candidate-day signals: 0
- Independently supported signals: 0
- Verified 1/3/7-day price outcomes: 0
- **Forecast quality: see forward-only price validation below; no skill claim without adequate samples and controls.**
- No trading. Scores are not probabilities.

## Collection limitations
- 2026-12-07: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-08: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests", "decrypt: TimeoutError: The read operation timed out"]
- 2026-12-09: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-11: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-12: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]
- 2026-12-13: ["reddit_cryptocurrency: HTTPError: HTTP Error 404: Not Found", "reddit_memecoins: HTTPError: HTTP Error 429: Too Many Requests", "reddit_cryptomoonshots: HTTPError: HTTP Error 429: Too Many Requests"]

## Source health and coverage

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

- Latest price feed: 2026-12-13 / ok / coingecko: 100 coin prices; 0 signal assets; 0 DEX contracts
- Saved price snapshots: 5600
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

- dexscreener: ok, 10 runs
- geckoterminal: error, 1 runs
- geckoterminal: ok, 9 runs
- pair_collection: ok, 10 runs
- Pair snapshots this week: 1666
- Unique tokens from dexscreener: 431
- Unique tokens from geckoterminal: 297
- Discovery scores are exploratory, not calibrated probabilities. One 24h volume measurement is not a 4h volume measurement.
- Candidate and security statuses are NOT investment recommendations; unverified means unverified.
- No eligible reviewed candidates yet.

## V4.1 forward-only shadow evaluation (frozen rules)

- Not financial advice; no orders, no automatic weight changes.
- First observation per asset per UTC day; outcomes use same DEX pair and 1/3/7-day targets.
- Controls are a deterministic 20% sample of eligible watch-only assets, not matched random controls.
- Missing quotes and delistings are separately counted; ignoring them biases returns upward.
- 24h volume is a rolling 24h measure, not a four-hour acceleration measure.
- Frozen predictions: 2164
- signal cohort: 1253 predictions
  - 1d: evaluated=934; missing=300; mean=-17.95%; positive=32.0%
  - 3d: evaluated=808; missing=384; mean=-23.52%; positive=26.6%
  - 7d: evaluated=641; missing=490; mean=-29.64%; positive=20.1%
- control cohort: 911 predictions
  - 1d: evaluated=622; missing=277; mean=-10.01%; positive=31.2%
  - 3d: evaluated=590; missing=272; mean=-8.69%; positive=26.6%
  - 7d: evaluated=440; missing=374; mean=-13.82%; positive=21.6%
- Agent B market-only support does not mean contract safety; unverified remains unverified.
- Agent A watch_only / Agent B unconfirmed: 747
- Agent A candidate / Agent B unconfirmed: 743
- Agent A candidate / Agent B supported_market_only: 509
- Agent A watch_only / Agent B supported_market_only: 164
- Agent A candidate / Agent B rejected: 1
