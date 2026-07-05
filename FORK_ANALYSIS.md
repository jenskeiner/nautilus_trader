# Fork Analysis: NautilusTrader as the Foundation for a Tradeable-Centric, Tactic-Based Trading Engine

**Basis:** NautilusTrader `1.231.0` (`develop`, July 2026) — Rust-native core with Cython/Python API layer.

This document maps eight target capabilities for this fork against what NautilusTrader already
provides, identifies the precise gaps, and proposes a build plan. File references point at the
current source tree.

---

## 0. What NautilusTrader is, structurally

Understanding the platform's spine is a prerequisite for every goal below:

- **Rust core, Python surface.** Value types (`Price`, `Quantity`, `Money`), identifiers, order
  book, matching engine, and increasingly whole engines live in Rust (`crates/`), exposed to
  Python via Cython (`nautilus_trader/*.pyx`) and PyO3. The upstream roadmap's top priority is
  porting the remaining Cython to Rust — a fact that should shape *where* fork changes are made
  (prefer new modules over editing `.pyx` files that will be deleted upstream).
- **Deterministic event-driven kernel.** One `MessageBus` (topic pub/sub with wildcards and
  per-subscription priorities, `nautilus_trader/common/component.pyx:2682`), one `Cache`
  (central read model for instruments, books, orders, positions, accounts), and a set of engines
  (`DataEngine`, `RiskEngine`, `ExecutionEngine`) wired identically for backtest and live. Backtest
  is single-threaded and clock-driven; live wraps the same engines with bounded `asyncio` queues
  (`nautilus_trader/live/data_engine.py:80`).
- **Components.** `Actor` (data subscriptions, timers, state), `Strategy` (Actor + order
  management), `ExecAlgorithm` (child-order spawning), `Controller` (runtime creation/removal of
  actors and strategies, `nautilus_trader/trading/controller.py`).
- **Command path.** `Strategy → (OrderEmulator | ExecAlgorithm) → RiskEngine → ExecutionEngine →
  ExecutionClient`. Every order command passes through the `RiskEngine` gateway before reaching a
  venue (`docs/concepts/execution.md`).

This is a strong foundation: deterministic backtest/live parity, nanosecond timestamps, a real
L1/L2/L3 order book in Rust, Parquet-based data catalog, Redis-backed cache/bus options, and ~50
venue adapters.

---

## 1. Tradeable = instrument (incl. currency) + trading venue

### Already there — this is Nautilus's native model

- `InstrumentId = Symbol + Venue` (`nautilus_trader/model/identifiers.pyx:304`). Every piece of
  market data, every order, position, and book is keyed by this pair. `AAPL.XNAS` and `AAPL.XETR`
  are distinct first-class entities — exactly the "tradeable" concept.
- Each instrument carries `raw_symbol` (the venue-native symbol) alongside the normalized ID
  (`nautilus_trader/model/instruments/base.pyx:265`), plus venue-specific trading parameters:
  `price_increment`, `size_increment`, `lot_size`, min/max notional and quantity, margins, fees.
- A wide taxonomy: `Equity`, `FuturesContract`, `OptionContract`, `CurrencyPair`, `Cfd`,
  `Commodity`, `CryptoPerpetual`, `CryptoFuture`, `BinaryOption`, `BettingInstrument`,
  `TokenizedAsset`, spreads, indices (`nautilus_trader/model/instruments/`).
- Currencies: `Currency` is a value type (denomination/asset). *Trading* a currency is modeled as
  a `CurrencyPair` instrument at a venue — which is the correct shape: you never trade "EUR",
  you trade "EURUSD on LMAX". FX, crypto spot, and even on-chain tokenized assets all fit.
- Live instrument definitions arrive through per-adapter `InstrumentProvider`s and are cached and
  queryable per venue.

### Gap

- There is **no venue-independent "instrument" entity**. The platform has listings (tradeables)
  but no master record that says "these listings are the same underlying financial instrument".
  No ISIN/FIGI/master-ID field exists on `Instrument`. This is not a defect for goal 1 itself —
  goal 1 is essentially already satisfied — but it is the missing prerequisite for goals 3 and 4.

### Verdict: **~95% covered.** Adopt `InstrumentId` as-is for "tradeable"; the venue-independent
instrument master is built under goal 3.

---

## 2. Full order book per tradeable from L2 data

### Already there

- A production-grade Rust `OrderBook` (`crates/model/src/orderbook/`, Cython facade
  `nautilus_trader/model/book.pyx`) supporting `L1_MBP`, `L2_MBP` (price levels), `L3_MBO`
  (market-by-order). Operations: `apply_delta/apply_deltas/apply_depth`, `add/update/delete/clear`,
  sequence numbers, `check_integrity`, best bid/ask, spread/midpoint, depth traversal,
  `get_avg_px_for_quantity`, `simulate_fills`, and `update_quote_tick`/`update_trade_tick` for
  top-of-book maintenance from tick data (`nautilus_trader/model/book.pyx:795,820`).
- The `DataEngine` **maintains managed books automatically** on subscription
  (`nautilus_trader/data/engine.pyx:1079`), applies deltas, and can publish timer-driven
  snapshots via `subscribe_order_book_at_interval` (`nautilus_trader/common/actor.pyx:1550`).
- `buffer_deltas` coalesces delta bursts until the `F_LAST` flag so consumers only see atomic
  book transactions (`nautilus_trader/data/config.py:47`).
- `OwnOrderBook` (`crates/model/src/orderbook/own.rs`) tracks the trader's own resting orders in
  book form — valuable later for tactics that provide liquidity.
- Full persistence of `OrderBookDelta`/`OrderBookDepth10` in the Parquet catalog, and the backtest
  matching engine can execute directly against L2/L3 books (`nautilus_trader/backtest/config.py:161`).

### Gap / nuance

- Books are **fed by venue depth streams** (deltas/depth). Quote and trade ticks update only
  top-of-book (that is an information-theoretic limit, not a platform one). If a venue provides
  only trades+quotes, you get an L1 book; if it provides L2 MBP data, Nautilus maintains full
  depth today. If you want *inferred* depth decay from prints (e.g., decrementing displayed size
  on trades between depth refreshes), that is a small custom enhancement in the book-maintenance
  path.

### Verdict: **~90% covered.** Optionally add trade-informed level decay and per-tradeable book
health/staleness metrics.

---

## 3. Linking tradeables that represent the same instrument

### Already there

- Nothing first-class. The closest neighbors:
  - `SyntheticInstrument` (`nautilus_trader/model/instruments/synthetic.pyx`) — components +
    formula → derived *price* stream. It relates instruments but for pricing, not identity, and
    it produces synthetic quotes/trades, not books.
  - `raw_symbol` + `info` dict on instruments can carry master identifiers ad hoc, but nothing
    consumes them.

### Gap → design

Introduce an **instrument master layer**:

1. **`InstrumentMasterId`** — a new identifier (ISIN+MIC-agnostic; opaque string works) plus an
   optional standard-identifier bag (ISIN, FIGI, CUSIP, underlying currency pair, contract
   identity for derivatives).
2. **`InstrumentLink` data type** — a versioned, timestamped record `{master_id, member:
   InstrumentId, role, ts_event}` published on the message bus like any other data
   (fits the existing custom-data machinery, `docs/concepts/custom_data.md`), persisted in the
   catalog, replayable in backtests.
3. **Cache extensions** — `cache.instrument_group(master_id) -> list[InstrumentId]`,
   `cache.master_for(instrument_id)`, `cache.linked_instruments(instrument_id)`. The `Cache` is
   already the discoverability surface for everything else; linking belongs there.
4. **Population** — a `LinkageProvider` actor: static config (curated tables), adapter-supplied
   identifiers (many providers deliver ISIN/FIGI), and heuristics as a last resort. Links can
   change intraday (halts, re-listings) — hence event-sourced records, not static config alone.

Effort: small-to-medium. Purely additive; no upstream files need modification beyond cache
extension points, which minimizes fork drift.

### Verdict: **0% covered — but cheap to build cleanly on existing custom-data + cache machinery.**

---

## 4. Consolidated order books over subsets of linked tradeables

### Already there

- Nothing. `OrderBook` is keyed to exactly one `InstrumentId`. `SyntheticInstrument` aggregates
  *prices* by formula, not *depth*.

### Gap → design

A **`ConsolidatedOrderBook`** (new Rust type in a fork-owned crate, mirroring `OrderBook`'s API):

- **Inputs:** the maintained per-tradeable books of a chosen subset of a linked group
  (goal 3's `master_id` + member filter). Consumes the same `OrderBookDeltas` stream the
  `DataEngine` already routes; incremental merge, not rebuild.
- **Level model:** each consolidated level = price → per-venue size contributions with venue
  attribution preserved (essential for routing decisions by tactics).
- **Hard problems to decide up front:**
  - *Price-grid normalization* — members may differ in `price_increment`/precision; define a
    canonical grid (finest common increment) and bucketing rules.
  - *Currency normalization* — same instrument listed in EUR and USD: either restrict
    consolidation to same-currency members (recommended v1) or convert via FX with explicit
    staleness bounds.
  - *Clock skew and staleness* — per-member `ts_last`; levels from a member whose feed is stale
    beyond a threshold are flagged or excluded; consolidated book carries per-member health.
  - *Sequencing* — consolidated `sequence` is a vector of member sequences; expose a scalar
    monotonic `update_count` for consumers.
- **Distribution:** the `DataEngine` maintains consolidated books exactly as it maintains managed
  books today, publishing on new topics (`data.book.consolidated.{master_id}` and interval
  snapshots) so `Actor.subscribe_consolidated_book(...)` is symmetric with existing APIs.
- **Backtest parity:** works out of the box since it is driven by the same delta streams the
  backtest engine replays.

Effort: medium-to-large (the Rust book merge is the core work; wiring is mechanical given how
managed books already flow).

### Verdict: **0% covered — flagship differentiator of the fork; all inputs it needs already exist.**

---

## 5. Conflated delivery for slow consumers, with full introspection

### Already there

- **Backtest:** single-threaded, synchronous dispatch — consumers can never fall behind; the
  question only exists in live (or if algo cycles become async, see below).
- **Live:** engines drain bounded `asyncio.Queue`s (default large `qsize`), and
  `ThrottledEnqueuer` (`nautilus_trader/live/enqueue.py:95`) **never drops or conflates** — when
  full it schedules async puts, so backpressure manifests as growing latency, never as skipping.
- Partial mitigations that exist today:
  - `subscribe_order_book_at_interval` — consumer receives the *current* maintained book on a
    timer; intermediate churn is implicitly skipped. This is conflation-by-sampling.
  - `buffer_deltas` — atomic-transaction batching.
  - MessageBus subscription priorities order handlers within one dispatch, but all handlers share
    one event loop: one slow strategy delays every other component.

### Gap → design

This is the deepest architectural change of the fork, because it touches the concurrency model:

1. **Per-consumer conflating mailbox.** Between the bus and each algo, insert a mailbox with
   *keyed coalescing*: for book updates keyed by `instrument_id` (or `master_id`), only the latest
   state is pending; non-conflatable events (fills, order events, links) remain FIFO and are never
   skipped. Rust implementation with a lock-free latest-value slot per key.
2. **Cycle-based algo scheduling.** An algo runs in *cycles*: drain mailbox → observe latest
   states → act. Whether cycles run on dedicated threads (true parallelism, live) or are
   cooperatively scheduled on the loop (deterministic, backtest) must be pluggable so backtest
   determinism is preserved — the platform's single most valuable property. Recommended: a
   `CycleScheduler` abstraction with a deterministic (backtest) and a threaded (live) impl.
3. **Introspection ring buffer.** Every superseded event is not discarded but appended to a
   bounded per-key ring buffer; the cycle context exposes
   `ctx.events_since_last_cycle(key) -> Iterator[Event]` (with an overflow marker when the ring
   wrapped). The existing `Cache` + message bus retention do not provide this; it is new but
   self-contained.
4. **Safety rule:** conflation applies to *state-like* data (books, quotes, mark prices) only.
   Order lifecycle events, fills, and account events must be lossless — this split should be a
   type-level property of the data classes.

Effort: large. Fork-specific; keep it as a layer *around* the message bus rather than modifying
bus internals, so upstream sync remains feasible.

### Verdict: **~15% covered** (interval snapshots + buffering are workable interim tools; the real
mechanism must be built).

---

## 6 & 7. Algos decomposed into autonomous tactics

### Already there

- **`Actor`** — subscriptions, timers, state save/load, msgbus access: the right base for a tactic.
- **`Strategy`** — Actor + full order management, per-`StrategyId` position attribution and OMS.
- **`ExecAlgorithm`** (`nautilus_trader/execution/algorithm.pyx`) — receives a *primary* order and
  spawns child orders (`spawn_market/spawn_limit/spawn_market_to_limit`), where spawning
  *atomically reduces the primary's quantity* and restores it if the child is denied/rejected
  (`algorithm.pyx:934` Notes). This is precisely the "slice consumption with automatic return of
  unused lots" primitive — at order granularity.
- **`Controller`** (`nautilus_trader/trading/controller.py`) — create/start/stop/remove actors and
  strategies *at runtime*, including from config. Dynamic tactic lifecycle management exists.
- **MessageBus** custom topics + `publish_data`/`publish_signal` — clean intra-algo communication
  between a parent and its tactics without tight coupling.
- Order `tags` and `exec_spawn_id` — attribution hooks.

### Gap → design

No parent/child *hierarchy* exists — strategies are flat siblings. Build a thin framework:

1. **`Tactic`** — an Actor/Strategy subclass owned by a parent algo; ID scheme
   `AlgoId:TacticName` layered on `StrategyId` so cache attribution (orders, positions, P&L per
   tactic) works with zero changes to the cache.
2. **`Algo` container** — a Strategy subclass that registers tactics via the Controller pattern,
   routes conflated market state to them (goal 5's cycles), owns the slice ledger (goal 8), and
   arbitrates when tactics conflict (e.g., a passive quote tactic and a crossing tactic on the
   same tradeable — self-match prevention using `OwnOrderBook`).
3. **Tactic lifecycle contract** — `on_slice_assigned`, `on_slice_revoked`, `done_for_day()`
   signaling so the parent can repartition (goal 8).

Effort: medium — mostly composition of existing machinery, little new infrastructure.

### Verdict: **~60% covered** — all raw materials exist (dynamic lifecycle, attribution, spawn
mechanics, bus); the hierarchy and contracts are new.

---

## 8. Slice-based exposure + a central preventive circuit breaker

### Already there

- **`RiskEngine` is already the central pre-trade gate** — every order command flows through it
  before the `ExecutionEngine` (`nautilus_trader/risk/engine.pyx`). Checks today: price/quantity
  validity vs instrument spec, per-instrument `max_notional_per_order`, submit/modify rate
  throttling, and cash-account balance sufficiency including *cumulative open sell quantity vs.
  long position* (`engine.pyx:701-1031`) — i.e., it already reasons about in-flight orders, not
  just resting state, for the cash case.
- **`TradingState.REDUCING`** — "only new orders or updates which reduce an open position are
  allowed" (`engine.pyx:86`). This is exactly the semantics needed for the one allowed exception:
  when an algo's exposure target is cut at runtime, flip that algo to REDUCING while working the
  exposure down, with fills still arriving. Today the state is engine-global, not per-algo.
- **Portfolio** provides live `net_exposure(s)` per instrument/venue with currency conversion
  (`nautilus_trader/portfolio/portfolio.pyx:1029,1407`).
- **ExecAlgorithm spawn accounting** (see §6/7) — reserve-on-spawn, restore-on-reject at order
  level.

### Gap → design

1. **Exposure budget ledger (the circuit breaker core).** Per algo (and per tactic slice):
   `budget`, `reserved` (worst-case exposure of in-flight + working orders), `used` (filled).
   On every submit/modify the RiskEngine must **atomically reserve** the order's worst-case
   exposure delta against the algo's remaining budget *before* forwarding to execution — deny if
   it would breach. Release reservations on cancel/reject/expire; convert to `used` on fill.
   "Before it can happen" is achievable here because the engine is the single serialized command
   gateway — no TOCTOU window exists in-process. (Caveat to document: fills from *emulated/
   external* flows and reconciliation adjustments arrive asynchronously; the ledger must absorb
   them as post-hoc corrections.)
   - Today's RiskEngine has **no portfolio/strategy-level exposure limit at all** — per-order
     notional is its ceiling. The ledger is new, but the placement, event feeds
     (`events.position.*`, order events) and denial machinery (`_deny_command`,
     `OrderDenied`) all exist.
2. **Per-algo trading state.** Generalize `TradingState` from engine-global to
   `{algo_id → state}` so one algo can be REDUCING while others stay ACTIVE. When a budget is
   lowered below current exposure, the breaker auto-flips that algo to REDUCING (reduce-only
   orders pass, everything else denied) until `used + reserved ≤ budget`.
3. **Slice ledger in the Algo container.** Budgets subdivide into per-tactic slices;
   `done_for_day()`/revocation returns unused lots to the parent pool, which repartitions across
   active tactics by policy (pro-rata, priority, custom). The RiskEngine enforces the *algo*
   total (hard guarantee); the Algo container enforces slice discipline internally (soft,
   fast-path) — two layers, one source of truth at the breaker.
4. **Runtime budget adjustment API** — commands over the bus (`SetAlgoBudget`), observable as
   events, persisted for audit.

Effort: medium (ledger + per-algo state in RiskEngine) + small (slice layer, once §6/7 exists).

### Verdict: **~35% covered** — the *placement*, gating architecture, REDUCING semantics, denial
machinery, and exposure telemetry all exist; the budget/reservation ledger and per-algo scoping
are new.

---

## Build plan

Ordered by dependency, not importance:

| Phase | Deliverable | Depends on | Size | Risk |
|---|---|---|---|---|
| 1 | Instrument master + `InstrumentLink` + cache discoverability (goal 3) | — | S–M | Low — additive |
| 2 | `ConsolidatedOrderBook` (Rust) + DataEngine maintenance + subscribe API (goal 4) | 1 | M–L | Medium — normalization semantics |
| 3 | Conflating mailboxes + cycle scheduler + introspection rings (goal 5) | — | L | High — touches concurrency model; must preserve backtest determinism |
| 4 | Algo/Tactic framework with lifecycle contracts (goals 6–7) | 3 (for cycles) | M | Low–medium |
| 5 | Exposure ledger + per-algo trading state in RiskEngine; slice ledger in Algo (goal 8) | 4 | M | Medium — correctness-critical; needs exhaustive property tests |
| 6 | Book enhancements: trade-informed decay, health metrics (goal 2 residual) | — | S | Low |

Phases 1–2 and 3 are independent tracks and can proceed in parallel.

## Fork strategy & risks

- **Upstream is actively rewriting Cython → Rust** (top roadmap priority). Any edit to `.pyx`
  files is a future merge conflict. Rule: new capabilities live in *new* modules/crates
  (`crates/consolidation`, `nautilus_trader/tactics/`, …) that plug into existing extension
  points (custom data types, Actor subclasses, msgbus topics, Controller). Only the RiskEngine
  ledger genuinely requires touching an upstream engine — isolate it behind a hook/subclass.
- **License:** LGPL-3.0-or-later — the fork must remain LGPL; fine for internal/proprietary
  strategies (they are consumers, not derivatives), but engine modifications stay copyleft.
- **Determinism is the crown jewel.** Every phase must run identically in backtest; phase 3 is
  where this is most at risk — the deterministic `CycleScheduler` implementation is not optional.
- **Testing:** the repo has extensive test infrastructure (`tests/`, Rust `testkit`,
  property-based tests in the book). Consolidation and the exposure ledger deserve
  property/fuzz suites from day one.

## Bottom line

Nautilus already delivers goals 1 and 2 nearly outright, and supplies every structural
prerequisite the remaining goals need: a single serialized risk gateway, managed books driven by
replayable delta streams, dynamic component lifecycle, per-strategy attribution, and
reserve/restore order spawning. What the fork adds is genuinely differentiating and cleanly
layerable: an instrument master with linking, consolidated depth, conflated cycle-based delivery
with introspection, a tactic hierarchy, and a preventive exposure breaker. None of it fights the
architecture; all of it builds on extension points the platform already exposes.
