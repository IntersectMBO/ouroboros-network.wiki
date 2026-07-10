# Scope

This document summarizes an early exploration of an idea of how to obtain interesting per-peer statistics for dashboard reporting as well as exposing some of it to the miniprotocols themselves to facilitate their logic in a more sophisticated ways. A new package `window-stats` is currently in development to support this approach, and the rest of the document discusses how to instrument/probe the code in specific places to collect the necessary data in an online fashion, what are the various tradeoffs and/or alternatives.

# window-stats

`window-stats` is a new package for efficient sliding-window statistics, backed by a finger tree, with a cached user-supplied measure that updates incrementally. This package can be leveraged in `ouroboros-network` to compute such metrics of interest like delays, round trip times, thruput, etc. for monitoring purposes as well as exposing a subset of this data to the miniprotocols for use in their decision logic.

# Tracking Mux connection metrics with `window-stats`

A working document for instrumenting `network-mux` connection-level
metrics with the `window-stats` sliding-window machinery, intended to
feed dashboards (Grafana etc.).

## What `network-mux` already gives you

Looking at `Network.Mux.Trace` and `Network.Mux.Types`:

**`BearerTrace`** (high-frequency, low-level):
- `TraceRecvRaw Int`, `TraceRecvStart Int`, `TraceRecvEnd Int` — bytes per SDU read.
- `TraceSendStart SDUHeader`, `TraceSendEnd` — SDU sends (header carries protocol num, direction, length, remote timestamp).
- `TraceRecvDeltaQObservation`, `TraceRecvDeltaQSample` — DeltaQ samples are *already* computed in the muxer: sample duration, packet count, mean/variance of the delta-Q distribution, and an estimated rate.
- `TraceTCPInfo StructTCPInfo` (Linux): RTT, RTT variance, cwnd, lost, retrans, MSS, etc., straight from the kernel.
- `TraceSDUReadTimeoutException`, `TraceSDUWriteTimeoutException`.

**`ChannelTrace`** (per mini-protocol):
- `TraceChannelRecvStart MiniProtocolNum`, `TraceChannelRecvEnd MiniProtocolNum Int`.
- `TraceChannelSendStart MiniProtocolNum Int`, `TraceChannelSendEnd MiniProtocolNum`.

**`Trace`** (high-level lifecycle): mini-protocol start/exit, mux state transitions.

That's enough source data to derive *most* useful per-connection
metrics by post-processing in the trace consumer. Timestamps come
either from values embedded in the event itself (e.g., the SDU
header's `remoteTimestamp`) or by sampling `getMonotonicTime` at the
consumer when the event arrives — with the caveat that consumer-side
timestamping is fine for throughput but adds jitter to latency
measurements (see Cost considerations).

## Useful per-connection metrics

Rough priority order for a cardano node:

1. **Per-protocol throughput** (bytes/sec, SDUs/sec, in and out).
   Derivable today from `TraceChannelSendStart` /
   `TraceChannelRecvEnd` and their `Int` length fields. For
   "on-the-wire" throughput, cross-reference the SDU sizes in
   `BearerTrace`'s `TraceSendStart` header. Recipe in
   [Per-protocol throughput](#per-protocol-throughput) below.

2. **Per-protocol latency distribution**, split by direction:
   - **Inbound, channel-level**: time between `TraceChannelRecvStart`
     and `TraceChannelRecvEnd`. The muxer's portion of receive
     latency — useful for spotting slow deserialisers.
   - **Outbound, bearer-level**: time between `BearerTrace`'s
     `TraceSendStart` and `TraceSendEnd`. The kernel-handoff time for
     one SDU; the SDU header carries the `MiniProtocolNum` so this
     is naturally per-protocol. See
     [Bearer-occupancy distribution](#bearer-occupancy-distribution).

   The channel-level send pair (`TraceChannelSendStart` /
   `TraceChannelSendEnd`) is *not* the right measurement for
   outbound latency: it brackets a Wanton STM write and doesn't
   reflect the bearer.

   Both distributions are good candidates for a
   `TimedWindow Time (TDigest 100) (DigestSample 100)` per protocol.

3. **Bearer share / fairness**: bytes shipped per protocol over a
   rolling window, normalised by total. Reveals starvation.

4. **DeltaQ summary**. `TraceRecvDeltaQSample` is already a periodic
   summary; just window the latest few. The muxer pre-computes the
   heavy lifting.

5. **TCP-layer signals** (Linux): rolling mean/std of `tcpi_rtt` and
   rates of `tcpi_retrans` / `tcpi_lost`. Cheap to compute, often the
   earliest indicator of network trouble.

6. **Error rates**: count of `TraceSDU{Read,Write}TimeoutException`,
   `TraceExceptionExit` per protocol, over the window.

7. **Mini-protocol exit signals** — two distinct events that need
   to be treated separately:
   - `TraceExceptionExit` implies the whole mux instance is tearing
     down, so this is really a connection-death event, not a
     protocol restart. Track it as a system-wide monotone counter;
     dashboards derive the rate from counter deltas.
   - `TraceCleanExit` on a hot mini-protocol (ChainSync,
     BlockFetch) comes from a peer-selection governor hot→warm
     demotion; the connection itself persists. Count per active
     connection as a hot-warm churn signal.

   Sliding windows don't add much for either — a `Sum Int` counter
   suffices. All metrics in this document are **per-connection**:
   they live in state anchored to a single mux instance and die with
   it. ouroboros-network does not carry per-peer state across
   connection resets, so any per-peer historical view (e.g., "peer X
   has died 5 times in the last hour") would require the trace
   consumer to build its own by-address correlation layer above mux
   — deliberately out of scope here.

8. **Aggregate bearer throughput** for the whole connection — useful
   as a sanity check against the sum of per-protocol byte counts.

## Measurements blocked on missing traces

The following can't be derived from the current traces because the
relevant events aren't emitted:

1. **Egress queue depth per mini-protocol**. The muxer's egress side
   peels from per-protocol Wantons; queue length / bytes pending is
   the headline backpressure indicator.
   **Suggested trace:**
   `TraceEgressQueueBytes MiniProtocolNum Int`, sampled at each
   dispatch or periodically.

2. **Oldest-byte age in the egress queue**. How long bytes have been
   sitting in the per-protocol queue before being dispatched — the
   user-visible head-of-line latency.
   **Suggested trace:**
   `TraceEgressOldestByteAge MiniProtocolNum DiffTime` per dispatch.
   See [Time-in-queue and oldest-byte-age](#time-in-queue-and-oldest-byte-age).

3. **Ingress dispatch latency**. Symmetric to (2) but on the receive
   side: time the demuxer placed an SDU in the destination
   protocol's ingress queue → time the protocol picked it up.

4. **Per-protocol fairness counter** (egress slots awarded). Today
   you can infer this from `TraceSendStart` (header carries the
   protocol num), so this is *almost* there — usable as-is.

5. **Bearer wait time** — how long the egress thread blocked waiting
   for any protocol to have data. Distinguishes "bearer idle because
   no traffic" from "bearer saturated".

(1) and (2) are the most valuable additions; (3) is symmetric. (4)
and (5) are nice-to-haves. The recipe for (2) in particular hinges
on the Wanton model — see the dedicated section below before
considering an implementation.

## Cost considerations

### Window-count budget

For a node with ~80 inbound + ~50 outbound peers × 5 mini-protocols
× ~4 metrics = ~2600 windows. At ~32 KB per 1024-sample window with
a Welford measure, that's ~80 MB resident — significant but
tractable. TDigest-backed windows are smaller (the digest is
`O(δ)`, not `O(w)`). Insertion cost depends on the variant: the
per-sample TDigest window pays `O(δ log w)` on every insert (combining
digests up the finger-tree spine); the bucketed variant folds each
sample into the current open bucket's digest at `O(log δ)` and only
touches the tree once per bucket period, amortizing the `O(δ log w)`
tree work over the `k` samples per bucket to `O((δ log w) / k)` per
insert.

### Per-event cost

- **Pick `Time`, not `UTCTime`** for the timestamp type. Smaller
  per-sample footprint, no clock-jump correctness concerns, and
  consistent with the rest of ouroboros-network.

- **Avoid Welford for high-cardinality samples that don't need
  variance.** If you only want mean and rate, a `Sum`-measure window
  is markedly cheaper per insert than a `WelfordMeasure` one
  (Welford's `<>` does several mul/div per node along the spine).

- **Sample, don't track every event for low-importance metrics.** If
  you care about p99 RTT, you don't need every TCPInfo trace — a 1 Hz
  sample feeds a 5-minute window of 300 entries and is still
  informative.

### Where the windowing logic should live

**Default: at the trace consumer.** Adding new state to mux *for
stamping purposes* (e.g., the `oldestEnqueued :: TVar (Maybe Time)`
for the oldest-byte-age recipe below) is fine and sometimes
necessary, but the sliding-window machinery itself (the FT inserts,
the rolling-measure recomputations) belongs at the consumer.
Everything you push into the emit path is paid for by every
`traceWith`.

**Exception: statistics that feed back into protocol logic.** If a
mini-protocol needs to read the statistic — a rolling RTT quantile
to shape its own behavior, say — the window must live where the
protocol can observe it, which typically means a shared `StrictTVar`
updated on the emit path (or immediately alongside it). In that case
pay extra attention to keeping the update cheap: prefer a bucketed
t-digest so each emit is `O(log δ)` amortized rather than the
per-sample variant's `O(δ log w)`, and let the reader query the TVar
rather than recompute.

### Feeding an RTT window: opaque-cookie SDU echo

For the mini-protocol-facing RTT window mentioned above, the natural
place to source per-SDU RTT samples is the SDU header. Both peers
already parse it, and every SDU can be a probe — no dedicated
mini-protocol required.

**Why an opaque cookie and not a raw timestamp.** The obvious design
— stamp outgoing SDUs with the local clock and have the peer echo
that stamp back, RFC-7323-style — has a security problem: a hostile
peer can forge an arbitrarily low RTT by echoing a value close to
the receiver's "just now". Under that scheme the receiver has no
way to distinguish "you're echoing back a stamp I really sent" from
"you fabricated a stamp that happens to look plausibly recent". The
attacker can advertise itself as much closer/faster than it is.

An opaque cookie fixes that: each side draws send-cookies from a
PRNG whose state is private, and the remote peer echoes back cookies it has
actually received. The local peer keeps its own record of
`(cookie → local send time)` for outstanding sends; when an echo
arrives it looks the cookie up in that record and computes RTT
against its own clock. The remote peer can no longer manufacture cookies —
at best they can *delay* an echo (which correctly inflates the
observed RTT — that's real "peer responsiveness has degraded" data)
or echo an older cookie than the freshest they have (which we can
also detect, see below). What they cannot do is forge a low RTT.

**Scheme sketch.** Two Word16 fields in the SDU header, one for
`send` and one for `echo`:

- On egress, the local muxer draws a fresh cookie, records
  `(cookie, now)` in its outstanding-sends store, and populates
  `send` with the new cookie plus `echo` with the freshest peer
  cookie it has observed.
- On ingress, the local muxer looks up the incoming `echo` in its
  outstanding-sends store; on a hit it computes
  `RTT = now − sendTime` and samples the window.
- A reserved sentinel value distinguishes "no echo available yet"
  from a real cookie, so peers whose first SDU precedes any receipt
  don't produce a spurious match.

**Monotone-echo is enforced implicitly.** Peers should always echo
the freshest cookie they have received. A misbehaving or malicious
peer might replay an older cookie to inflate our RTT. We defeat
that by deleting the matched entry on a successful echo *and* every
outstanding entry sent before it. Any subsequent echo of a stale
cookie then finds nothing in the store and yields no sample — no
separate "last accepted" guard needed.

**How long to hold outstanding cookies.** A cookie needs to remain
in our store until either it's matched or we're sure the peer will
never echo it. The peer's response can be delayed by a real GC pause
of multiple seconds, and if the connection goes idle in the peer's
outbound direction the earliest we'll see any echo is at the next
KeepAlive fire. Practically: KeepAlive interval + reply timeout +
peer-pause-budget = tens of seconds. Retention also has to be
bounded by *count* to keep memory finite under bursty senders —
a per-connection cap of a few thousand outstanding is comfortable,
with drop-oldest on overflow.

**Cookie collisions.** Word16 gives 65 535 non-sentinel values;
a birthday-collision rate of ≈ N/2¹⁶ per insert means N in the low
thousands is fine (re-roll on collision, expected < 1.1 draws per
mint). Above that, either widen the cookie or accept the extra
re-rolls. The wire-cost trade-off is one field per direction: a
Word16 keeps us at 4 bytes of RTT-relevant header (same as the raw
Word32 timestamp we're replacing).

**Amortising cookie generation.** On high-throughput bursts, the
per-SDU PRNG draw and outstanding-store insert are non-trivial. We
can trade a bounded RTT-precision loss for less work by *reusing*
the last-minted cookie for SDUs sent within a small mint interval
(e.g. 1 ms). The recorded send time stays that of the first send in
the batch, so late SDUs report an RTT over-estimated by up to one
mint-interval. Cheap and appropriate for RTTs at ms scale and above.

**PRNG hygiene.** The cookie PRNG must be seeded with real entropy
per connection — a shared or predictable seed would defeat the
forgery defence, since a peer running the same code could predict
our cookie stream. In practice: split off a fresh generator from
whatever entropy tree already exists at connection-manager setup,
and give each mux instance its own splittable handle so multiple
muxes don't share state.

#### Impact on DeltaQ diagnostics

The existing DeltaQ trace pipeline (`TraceRecvDeltaQObservation` →
`TraceStats` → `TraceRecvDeltaQSample`) was originally driven by
per-SDU one-way transit derived from the raw sender timestamp. With
cookies there's no clock-domain information on the wire, so one-way
transit is unrecoverable from the SDU header alone. What we *do*
have is a per-echo round-trip delay against an SDU size (the size
of the incoming SDU that carried the echo). Repurposing the pipeline
to consume `(peerResponseSize, roundTripDelay)` pairs keeps the
trace shape and the downstream consumers.

The true round-trip model is

```
RTT ≈ G_rt + S_out · ourSize + S_in · peerSize + peerProcess
```

The `S_in · peerSize` term appears *once* — it's the peer's
outbound serialisation to us, on the return leg. If we regress
`RTT ~ peerSize` and `ourSize` is uncorrelated with `peerSize`
(the client's request size doesn't predict the server's response
size, which holds across virtually all Cardano mini-protocols):

```
E[RTT | peerSize] = (G_rt + peerProcess + S_out · <ourSize>) + S_in · peerSize
```

So the *slope* of the fit is still `S_in` — the exact same quantity
the historical one-way regression estimated. `estDeltaQS` retains
its meaning: seconds-per-byte on the receive-side path. The
*intercept* now bundles the fixed round-trip cost plus a small
constant from the mean of our-send-size contribution.

The saving grace is that in Cardano non-tx-submission traffic
(chain-sync, block-fetch, keepalive) *requests are tiny*: a slot
number, a hash, a heartbeat. `ourSize` is 10s of bytes. At
100 Mbit link speeds `S_out · ourSize` is sub-microsecond — far
below the millisecond-scale noise floor of a WAN RTT. The
unmodelled term contributes negligible residual variance and its
mean is a rounding error in the intercept. So the single-regressor
fit against `peerSize` is a good approximation for the dominant
traffic patterns.

**Tx-submission is the exception.** Transaction batches on the
producer→consumer direction can be KB-scale; `S_out · ourSize`
can reach millisecond levels and pollute the residual. Mixed with
other-protocol samples this shows up as extra V-variance and a
slightly worse R². If it becomes a real problem, filter
tx-submission SDUs from the trace input stream, or bucket the
StatsA accumulator by mini-protocol number so tx-submission has
its own regressor. Nothing needs to change on the wire.

**Halving the RTT before regressing is *wrong*.** It's tempting
because the intercept looks ~2× the historical one-way `G_ow`
under symmetric transit, so `RTT/2 ~ peerSize` would produce a
one-way-shaped intercept. But `S_in · peerSize` appears in RTT
once, not twice — halving `y` in the regression halves the slope
too, giving `S_in / 2` instead of `S_in`. That's a factor-of-2
error on the metric consumers actually care about. Don't halve.

Consumers that actually drive decisions (`PeerGSV` via `fromSample`
→ BlockFetch) don't touch this trace path — they already assume
symmetric halving of KeepAlive-derived RTT and derive their own
GSV estimates from there. So nothing decision-facing is affected
by the round-trip re-interpretation of the DeltaQ diagnostic
trace.

##### Recovering per-byte cost from response bursts

A single request often produces several response SDUs — the first
gets a proper RTT match, but the second through N-th echo the same
cookie (peer hasn't received a fresher one yet from us) and would
otherwise be dropped by the "delete-on-match + prune older" logic.
That's a lot of data left on the floor: for block-fetch or
chain-sync bulk replies the follow-up SDUs are exactly the ones
arriving back-to-back at the peer's serialisation rate.

The follow-up SDUs are worth capturing, but *what delay do we
attribute to them?* The natural candidates aren't equivalent:

1. **`now − originalSendTime`** (same reference as the first
   match). For SDU *i* of the burst this equals
   `RTT + peer_processing + Σ_{j<i} S · size_j` — it grows with the
   *cumulative* bytes received so far, not with SDU *i*'s own size.
   Feeding `(size_i, now − sendTime)` pairs into the existing G/S
   regression would bias the slope, because for a given size the
   delay depends on the SDU's position in the burst. Simple; wrong
   fit.
2. **`now − lastEchoTime`** (time since the previous SDU of the
   same burst). Equals `S · size_i + tiny_inter_SDU_gap` — a clean
   estimator of the peer's per-byte serialisation cost `S` with
   essentially no intercept G. Excellent for slope estimation;
   silent on G. Requires one extra piece of muxer state:
   `last-echo-time` alongside the tracked cookie.
3. **Cumulative-size + delay**. Track running `Σ size` under the
   cookie, feed `(cumSize, now − sendTime)` into the existing G/S
   regression. Same intercept + slope model as today, with
   proportionally more data points. Requires the running sum in
   state; also, each burst's samples are strongly correlated (same
   G and S offsets), which can over-tighten the regression's
   apparent confidence (R² inflated by autocorrelation rather than
   independent signal). Uses one accumulator but tricky
   statistically.

We pick **option 2**. It measures a genuinely distinct signal —
peer per-byte serialisation cost, with no G component — that
complements the RTT regression's estimates without competing with
it. The mux tracks a `(cookie, first-echo-time, last-echo-time)`
cursor holding the most recently matched cookie. On a follow-up
SDU that echoes the same cookie, the muxer computes the *inter-SDU
gap* `now − last-echo-time`, updates the cursor, and surfaces the
observation as a distinct trace event (`TraceRecvBurstSDU`)
carrying `(protocol, size, gap)`.

Two implementation notes worth calling out:

- **Two accumulators, one sample struct.** RTT and inter-SDU gaps
  measure different things: RTT is `G + S·size` (peer response
  byte cost plus fixed round-trip), inter-SDU gap is `S·size`
  through-origin (peer inter-SDU serialisation only). Mixing them
  into the same regression would give a biased slope. The mux
  keeps them separate in the sample accumulator and emits both
  `estDeltaQS` and `estBurstS` in the periodic
  `TraceRecvDeltaQSample`.
- **Adversarial upper bound.** A peer could keep echoing the same
  cookie forever to synthesise "burst" observations at will. The
  cursor therefore carries a first-match timestamp and is evicted
  once `now − first-match-time > burstMaxAge` (default 1 s —
  generous for a legitimate response burst at wire speed, tight
  enough to bound replay). A concrete number, tunable.

The `estBurstS` estimator itself is deliberately simple:
`Σ gap / Σ size` — total observed serialisation time divided by
total observed bytes. Through-origin least-squares would weight
larger SDUs more, but the total-time-over-total-bytes formulation
answers the intuitively-meaningful question "on average, how many
seconds does the peer take per byte in a burst?" with a single
division. NaN when a period has no burst observations.

#### If per-direction one-way delay is wanted back

The cookie scheme structurally cannot yield one-way transit — cookie
values carry no clock information, and the receiver's clock never
sees the sender's clock. Recovering that signal requires a
timestamp carried at a layer where a peer cannot fabricate it. The
natural home is a payload extension to KeepAlive: each request and
each response carries a full-precision send timestamp, giving a
per-KeepAlive-interval per-direction transit sample. That's a
versioned protocol change and out of scope for the current RTT
work; noted here because the diagnostic hook the DeltaQ pipeline
was originally built for could be revived that way if a need
materialises.

### Consumer-side vs emit-site timestamping

- **Capture-at-consumer is fine** for throughput, rate counters, and
  anything that's a count or ratio over a window much larger than
  scheduler jitter.
- **Capture-at-emit is needed** for latency distributions: latency
  is a *difference* of two timestamps; a small constant consumer
  delay cancels, but its *variance* doesn't. For sub-millisecond
  latencies the consumer-side jitter is the same order as the
  signal. Embed timestamps in the trace event or wrap the tracer
  with a stamping combinator.

## Recipes

The snippets below are in `IO` for brevity. In real mux code, use
the io-classes style — `MonadSTM m, MonadMonotonicTime m` —
consistent with the surrounding codebase. `getMonotonicTime` is
deliberately called *outside* `atomically` to avoid blocking IO
inside an STM transaction.

### Per-protocol throughput

#### The pitfall to avoid

The intuitive recipe goes:

```haskell
rate = windowSum w `div` windowDuration w
```

The trap: `windowDuration w` is the span from the oldest to the
newest sample currently in the window — not the configured duration.
Three failure modes:

1. **Sparse traffic.** Two samples 100 ms apart in a 60 s window:
   `windowDuration` returns 100 ms, the rate looks hundreds of
   times higher than the actual sustained rate.
2. **Single-sample window.** `windowDuration` is 0 / `Nothing`;
   division by zero.
3. **Cold start.** No samples, `windowDuration` is `Nothing`.

The metric you actually want is "bytes per second averaged over the
last N seconds, treating quiet periods as zero". The denominator
should be the **configured** duration, not the observed span.

#### The proper recipe

```haskell
import Control.Monad.Class.MonadTime.SI (Time, DiffTime, getMonotonicTime)
import Data.Window.Timed
import Data.Monoid (Sum (..))

-- For very long windows / very fast links, switch to Int64 / Integer
-- to avoid Int overflow (a 10 Gbit link over 60 s carries ~75 GB,
-- which still fits in 64-bit Int).
type ThroughputWin = TimedWindow Time (Sum Int) (SumSample Int)

newThroughputWin :: DiffTime -> ThroughputWin
newThroughputWin = empty

recordBytes :: Time -> Int -> ThroughputWin -> ThroughputWin
recordBytes t bytes = insert (t, bytes)

-- | Bytes per second averaged over the configured window. Returns
-- 'Nothing' until the window has actually spanned its configured
-- duration (i.e. it's warmed up).
bytesPerSecond :: ThroughputWin -> Maybe Double
bytesPerSecond w = do
  observed <- windowDuration w
  let configured :: DiffTime
      configured = windowMaxDuration w
  if observed < configured
    then Nothing
    else do
      total <- windowSum w
      return (fromIntegral total / diffTimeToSeconds configured)
  where
    diffTimeToSeconds = fromRational . toRational
```

- **Denominator is `windowMaxDuration w`, not `windowDuration w`.**
- **Warm-up handling.** Returning `Nothing` until
  `observed >= configured` keeps the first N seconds out of the
  dashboard rather than producing a misleading low spike.

#### Wiring it to mux traces

```haskell
sendThroughputTracer
  :: TVar IO (Map MiniProtocolNum ThroughputWin)
  -> ChannelTrace
  -> IO ()
sendThroughputTracer ref (TraceChannelSendStart mpn len) = do
  !now <- getMonotonicTime
  atomically $ modifyTVar' ref $
    Map.adjust (recordBytes now len) mpn
sendThroughputTracer _ _ = return ()
```

For receive, use `TraceChannelRecvEnd mpn len`. When publishing to
the dashboard, snapshot the `TVar` and run `bytesPerSecond` on each
window.

#### Pitfalls

- **Don't divide by the observed span.** Tempting when warm-up
  `Nothing`s look awkward on the dashboard — but the alternative is
  wildly wrong rates during low-traffic periods.
- **`TraceChannelSendStart` lengths are payload-only.** They exclude
  mux SDU headers. For *wire* throughput, cross-reference
  `BearerTrace.TraceSendStart` SDU header lengths.
- **Choose the configured duration thoughtfully.** Too short (1 s)
  gives noisy readings and short warm-up; too long (60 s) smooths
  over interesting transients. For most dashboards 5–15 s is a
  sensible default. Run multiple parallel windows (short for spike
  detection, long for trend).
- **Aggregating across protocols.** Don't naively sum per-protocol
  `bytesPerSecond` values — they may be in different warm-up
  states. Either maintain a separate aggregate window, or sum only
  warmed-up readings.

#### A `with-foldl` refinement

```haskell
import Data.Window.Fold.Timed (windowFoldRollingFull, windowMeasureFinal)
import Data.Monoid (Sum (..))
import qualified Control.Foldl as L

diffTimeToSeconds :: DiffTime -> Double
diffTimeToSeconds = fromRational . toRational

-- final total bytes at end of input (not a rate)
totalBytesFinal :: DiffTime -> L.Fold (Time, Int) (Sum Int)
totalBytesFinal = windowMeasureFinal

-- streamed rolling rates (Bytes/sec), warm-up gated
rollingRate :: DiffTime -> L.Fold (Time, Int) [Double]
rollingRate d =
  let perSecond (Sum total) =
        fromIntegral total / diffTimeToSeconds d
  in  fmap perSecond <$> windowFoldRollingFull d L.list
```

`windowFoldRollingFull` embeds the warm-up gate, matching the
`bytesPerSecond` semantics above.

### Time-in-queue and oldest-byte-age

The egress side is **not** a queue of messages: it's a `Wanton`,
i.e. a `TVar ByteString` (wrapped in a newtype). `send` appends
bytes to the buffer; `processSingleWanton` later peels off chunks of
up to ~12 kB (one SDU) and round-robins between protocols. A single
`send` may be fragmented across several SDU dispatches; multiple
`send`s may coalesce in the buffer with no gap. The mux has no
notion of "message boundary" — to it, each protocol is a continuous
byte stream:

```
  app calls Channel.send
   ↓
  bytes appended to Wanton           ← head-of-line ageing starts here
   ↓
  egress thread peels off an SDU
   ↓
  TraceSendStart                       ← bearer-occupancy starts ticking
   ↓
  kernel send() syscall
   ↓
  TraceSendEnd                         ← bearer-occupancy stops
```

This rules out the naive "wrap each enqueued element with a
timestamp" approach. We need to be clearer about what we want to
measure.

#### Candidate metrics

- **(A) First-byte latency per `send` call** — time from `send`
  returning to the first byte of that call's bytes hitting the wire.
- **(B) Last-byte latency per `send` call** — time from `send`
  returning to the last byte hitting the wire. The most
  user-visible: it's when the receiver can start parsing.
- **(C) Oldest-byte age signal** — one timestamp per Wanton: the
  arrival time of the oldest currently-unsent byte. Reported per
  dispatch.

#### Implementing (B): last-byte latency per `send`

You don't need to thread the timestamp through the buffer. Keep a
sidecar `Seq` of `(cumulativeEndOffset, sendTime)` plus running
counters:

```haskell
data Wanton = Wanton
  { bytes      :: TVar ByteString
  , sendStamps :: TVar (Seq (Int, Time))  -- (cumulative end offset, send time)
  , bytesIn    :: TVar Int                -- cumulative bytes ever enqueued
  , bytesOut   :: TVar Int                -- cumulative bytes ever dispatched
  }

send :: Wanton -> ByteString -> IO ()
send w bs = do
  !now <- getMonotonicTime   -- IO outside atomically by design
  atomically $ do
    n <- readTVar (bytesIn w)
    let n' = n + BS.length bs
    modifyTVar' (bytes      w) (<> bs)
    writeTVar    (bytesIn    w) n'
    modifyTVar' (sendStamps w) (Seq.|> (n', now))

-- inside processSingleWanton, after deciding to dispatch m bytes
onDispatch :: Tracer IO BearerTrace -> MiniProtocolNum -> Wanton -> Int -> IO ()
onDispatch tr mpn w m = do
  !now <- getMonotonicTime
  fired <- atomically $ do
    outBefore <- readTVar (bytesOut w)
    let outAfter = outBefore + m
    writeTVar (bytesOut w) outAfter
    stamps <- readTVar (sendStamps w)
    let (done, kept) = Seq.spanl (\(end, _) -> end <= outAfter) stamps
    writeTVar (sendStamps w) kept
    return done
  mapM_ (\(_, t0) -> traceWith tr (TraceEgressSendFinished mpn (now `diffTime` t0)))
        (toList fired)
```

The `Seq` is bounded by the number of in-flight sends — small in
practice (mini-protocols pipeline a handful of outstanding messages
and the buffer holds at most a few SDUs' worth).

#### Implementing (A): first-byte latency per `send`

Same shape as (B), but record the cumulative *start* offset and pop
when `bytesOut` crosses it.

#### Implementing (C): cheap oldest-byte age

A single timestamp per Wanton, updated on transitions
empty↔non-empty:

```haskell
data Wanton = Wanton
  { bytes          :: TVar ByteString
  , oldestEnqueued :: TVar (Maybe Time)
  }

send :: Wanton -> ByteString -> IO ()
send w bs = do
  !now <- getMonotonicTime
  atomically $ do
    isEmpty <- BS.null <$> readTVar (bytes w)
    when isEmpty (writeTVar (oldestEnqueued w) (Just now))
    modifyTVar' (bytes w) (<> bs)

onDispatch :: Tracer IO BearerTrace -> MiniProtocolNum -> Wanton -> IO ()
onDispatch tr mpn w = do
  !now <- getMonotonicTime
  age  <- atomically $ do
    bs <- readTVar (bytes w)
    case bs of
      _ | BS.null bs -> do
        writeTVar (oldestEnqueued w) Nothing
        return Nothing
      _ -> readTVar (oldestEnqueued w)
  forM_ age $ \t0 ->
    traceWith tr (TraceEgressOldestByteAge mpn (now `diffTime` t0))
```

After a partial dispatch leaves bytes behind, the "oldest" timestamp
stays put — those leftover bytes are still old. That's exactly the
head-of-line story the metric is trying to surface.

#### Recommendation

Start with **(C)**: one timestamp per Wanton, two cheap STM ops per
`send` and per dispatch, no `Seq` bookkeeping, and the metric it
produces is directly actionable for dashboards. Graduate to **(B)**
only if you need per-`send` resolution later. Skip **(A)** unless
there's a specific reason — first-byte latency is rarely what you
want for backpressure.

### Bearer-occupancy distribution

For each SDU shipped, time between `BearerTrace`'s `TraceSendStart`
and `TraceSendEnd` — the kernel-handoff time for that SDU. The SDU
header carries `MiniProtocolNum`, giving a per-protocol
distribution.

#### How it relates to oldest-byte age

The two metrics sound similar but probe adjacent layers; both are
worth tracking, neither subsumes the other.

- **Oldest-byte age** (queueing latency): how long bytes have been
  sitting in the per-protocol queue before being dispatched. One
  sample per dispatch.
- **Bearer occupancy** (transmission latency): how long the kernel
  `send` syscall took to accept one SDU. One sample per SDU.

Either can be high without the other:

- **Bearer-occupancy high, oldest-byte age low.** Kernel send is
  slow but the protocol is producing data sparsely; each SDU is
  handled before the next arrives. The bearer is having trouble but
  data is not queueing.
- **Bearer-occupancy low, oldest-byte age high.** Kernel send is
  fast per SDU, but the application is producing data faster than
  the bearer can ship it, or the fairness scheduler is starving
  this protocol. Data piles up in the Wanton.
- **Both low** — healthy.
- **Both high** — classic congestion.

Roughly:

```
oldest_byte_age(P) ≈
    (# SDUs ahead of head in P's Wanton)
      × (avg bearer occupancy)
    + (fairness wait while bearer serves other protocols)
```

Bearer-occupancy is a *rate*-like local measurement; oldest-byte age
is the accumulated latency that *integrates* the bearer's behaviour
over the queue's contents.

#### Dashboard layout

Pair them per protocol:

- A bearer-occupancy p95 / p99 chart catches kernel / network
  trouble per SDU.
- An oldest-byte-age chart catches the resulting queueing.
- Together they distinguish:
  - "bearer is slow but we're keeping up" (bearer p99 high,
    age low) → intermittent network jitter;
  - "bearer is fine but starvation" (bearer p99 low, age high) →
    fairness / producer-burst story;
  - "everything congested" (both high) → upstream pressure,
    alert-worthy.

#### Caveats

- **Local kernel handoff, not network transit.** For end-to-end
  transit, use the receiver's `TraceRecvDeltaQObservation` (which
  uses the SDU header's `remoteTimestamp`).
- **SDU-size confound.** Larger SDUs take longer on the same socket.
  When cross-comparing protocols with different typical SDU sizes,
  normalise by length (record ns/byte distributions) before
  drawing conclusions.

### Per-CBOR-message vs per-`send` latency

Both metrics are useful, but they answer different questions:

- **Per-`send`-call latency** (at the mux / channel boundary) —
  "from when a layer above mux handed bytes off, how long until
  those bytes were on the wire?" Captures **transport health**:
  bearer congestion, head-of-line blocking, per-protocol fairness.
- **Per-CBOR-message latency** (at the codec / typed-protocols
  driver) — "from when the protocol decided to send message M, how
  long until M was fully encoded and shipped?" Captures
  **application-visible latency**: includes encoding cost, includes
  protocol-level synchronisation, then includes everything
  mux-level latency would.

The mux number is a strict component of the codec number.

#### When per-CBOR-message earns its keep

- **Semantically meaningful unit.** "ChainSync `MsgRollForward` took
  8 ms" is more directly actionable than "send-call latency 8 ms".
- **Per-message-type breakdown.** Once at message granularity, you
  can keep one rolling window per `(protocol, message-tag)` pair and
  see e.g. "`MsgRollForward` is fine but `MsgRollBackward` shot up".
- **Stable across implementation changes.** Codec or buffering
  changes shift per-send numbers; per-message numbers don't.
- **Encoding cost is visible.** A codec regression shows up.

#### Trade-offs

- **Wiring is more invasive.** Either instrument each codec or hook
  the typed-protocols `Driver` (a shared layer currently agnostic of
  timing). The latter is one wiring change instead of N.
- **No direct lever on mux.** If per-message latency is bad, you
  need the mux-level numbers anyway to localise.
- **Loses byte-level granularity.** For backpressure analysis you
  want bytes.
- **Doesn't measure the bearer specifically.** Includes
  protocol-level time the bearer can't influence.
- **Duplicates some of what KeepAlive already gives** at a higher
  level.

#### Practical recommendation

Layer by question:

- **"Is the bearer keeping up?"** → mux-level (oldest-byte age,
  per-protocol throughput, bearer share). Cheap, uniform across
  protocols.
- **"Is a specific protocol healthy?"** → per-message latency at
  the typed-protocols driver, broken down by message tag. Worth the
  wiring cost for protocols with per-message SLOs (ChainSync,
  BlockFetch).
- **"Are peers responsive end-to-end?"** → existing KeepAlive RTT.
  Don't reinvent.

Per-message *adds to* per-send; it doesn't replace it. If you go
per-message, do it at the typed-protocols `Driver` — one wiring
change instead of N.

## Wiring it up at process start

A consumer should:

1. **Build the window map once** on connection setup — a `Map
   MiniProtocolNum ThroughputWin` (and similar per metric),
   pre-populated with one empty window per mini-protocol active on
   the connection.

2. **Hold it in a `StrictTVar`** (io-classes' strict variant) so the
   trace handler can update without thunk accumulation.

3. **Install the tracer** as part of mux's tracer composition.
   `contramap` to extract the events of interest (e.g.,
   `ChannelTrace` for throughput, `BearerTrace` for bearer
   occupancy) and route into the consumer's update function.

4. **Snapshot for publishing** on a separate timer (typically 1 Hz
   or 0.1 Hz for dashboards): read the `TVar` outside any STM
   transaction, run the read-side functions (`bytesPerSecond`,
   `windowQuantile` etc.), push to the metrics exporter (EKG,
   Prometheus, etc.).

5. **Tear down on connection close** — drop the map. There's nothing
   to flush; the windows are pure values.

The asymmetry between writers (the trace path, lots of fast updates)
and readers (the publisher, occasional snapshots) makes a single
`StrictTVar` per connection adequate up to the window counts in the
"Cost considerations" section. If contention becomes visible,
either switch to one `TVar` per `(peer, metric)` or move to a
`StrictMVar`-per-bucket scheme.

## Next steps

A reasonable first round:

1. **Implement [Per-protocol throughput](#per-protocol-throughput).**
   This needs no new traces, has the most direct dashboard value,
   and exercises the io-classes integration end-to-end.

2. **Benchmark in isolation.** Build a synthetic trace-event
   generator firing at target rates into the consumer. Measure CPU,
   RSS, and GC pressure with and without the windows wired up.

3. **Add the bearer-occupancy distribution.** Also no new traces;
   reuses the throughput consumer skeleton.

4. **Decide on the queue-depth and oldest-byte-age traces.** These
   are the most valuable additions to mux itself
   ([items 1 and 2 here](#measurements-blocked-on-missing-traces)),
   but they require library changes. Cleanest if done as a focused
   follow-up PR.


## Appendix: cleaning up tx-submission bias in the DeltaQ trace

The [DeltaQ diagnostics](#impact-on-deltaq-diagnostics) section
argued that the current round-trip-vs-response-size regression is a
good approximation for typical Cardano traffic because request sizes
are tiny relative to response sizes — with the notable exception of
tx-submission, where the client can send KB-scale transaction batches
and `S_out · ourSize` climbs into the millisecond band. This
appendix sketches how to keep tx-submission's data without letting it
pollute the fits.

### Prerequisite: enrich the per-echo observation with the protocol number

The muxer emits `TraceRecvDeltaQObservation Word16 DiffTime` today.
Widen it to carry the mini-protocol number:

```haskell
TraceRecvDeltaQObservation MiniProtocolNum Word16 DiffTime
```

The demuxer already has the full SDU header at hand when
`processIngress` returns a match, so the extra field is just
`msNum (msHeader sdu)`. This prerequisite is a self-contained diff
and doesn't force any pipeline shape — downstream trace consumers
can already start filtering or bucketing at their end. Everything
below builds on it.

### Shape A: filter, don't bucket

Drop observations whose protocol number is in a caller-supplied
excluded set. `StatsA` and the sample struct stay unchanged; you
just lose the polluted observations.

- Tiny change: one guard, one config field.
- Loses tx-submission DeltaQ data entirely.
- Preserves the trace's shape: still one `TraceRecvDeltaQSample`
  per period.
- Good if you only care about G/S for chain-sync / block-fetch /
  keepalive-shaped traffic (the majority).

### Shape B: bucket per protocol

Change `StatsA`'s `observables` from `IntMap PerSizeRecord` to
`Map MiniProtocolNum (IntMap PerSizeRecord)`. Thread the
`MiniProtocolNum` through `step`; have `constructSample` emit *a
list of samples* rather than one. Enrich the emitted trace to carry
the protocol tag.

- Larger change: `StatsA`, `step`, `constructSample`, the emitted
  trace, and the trace consumers all grow.
- Tx-submission data is isolated, not lost — dashboards can either
  display it separately or aggregate across all buckets.
- You get per-protocol G/S as a genuine diagnostic bonus
  (block-fetch vs chain-sync per-byte cost visible side-by-side).
- Downstream cost: more trace events per period (one per active
  protocol, ≤ 5-ish for Cardano).

### Recombining Shape-B buckets into an aggregate

Bucketing doesn't force per-protocol-only dashboards. Because
`PerSizeRecord` is a `Semigroup`, the raw per-protocol data folds
into a pooled record in one call:

```haskell
poolAcross :: Map MiniProtocolNum (IntMap PerSizeRecord)
           -> IntMap PerSizeRecord
poolAcross = Map.foldr (IntMap.unionWith (<>)) IntMap.empty
```

Feed the pooled `IntMap` through the same `constructSample`
machinery and you get an aggregate `OneWayDeltaQSample` with the
same shape as today's.

The interesting property is that `PerSizeRecord`'s `<>` does
asymmetric things to its fields:

- `minTransitTime a <> minTransitTime b = min a b` — the floor.
- `count`, `sumTransitTime`, `sumTransitTimeSq` — summed.

`estimateGS` regresses on `(size, minTransitTime)` per size bucket,
so the **slope estimate for the pooled fit uses the min-across-
protocols delay at each response size**. That's a nice property
here: for a given response size, the observation with the smallest
delay is going to be from the protocol whose *our-send* was
smallest — small `ourSize` gives a small `S_out · ourSize` term.
So the pooled slope naturally excludes tx-submission's
size-inflated observations from the regression — the min filter
does the same job as an explicit filter, without discarding
tx-submission from the population.

V-variance is a different story: `sumTransitTime` and
`sumTransitTimeSq` are summed straight, so the pooled V-mean and
V-var reflect *all* traffic, tx-submission included. That's
arguably what you want in an aggregate sample: "how much variance
did the peer's traffic show, including tx-submission bursts?"

So a pooled `OneWayDeltaQSample` under Shape B ends up with a
reasonable interpretation for free:

- `estDeltaQS`, `estDeltaQG` — close to what you'd get from the
  "clean" protocols alone, since the min-transit floor filters
  tx-submission's noise out of the slope.
- `estDeltaQVMean`, `estDeltaQVVar` — reflect the full population
  including tx-submission.
- `estR` — fit quality of the min-transit-vs-size regression;
  largely unaffected by tx-submission (whose contribution is above
  the min floor).

Practical shape for the trace transformer under Shape B: emit one
`TraceRecvDeltaQSample` per protocol *and* one pooled
`TraceRecvDeltaQSample` per period (tagged with a sentinel
`MiniProtocolNum 0` or a distinguished label). Dashboards then
choose per-protocol or aggregate as needed, without either view
having to be reconstructed downstream.

If a "clean" aggregate that leaves tx-submission out entirely is
preferable, the same fold just skips its bucket:

```haskell
poolExcluding :: [MiniProtocolNum]
              -> Map MiniProtocolNum (IntMap PerSizeRecord)
              -> IntMap PerSizeRecord
poolExcluding excludes = Map.foldrWithKey step IntMap.empty
  where step k v acc | k `elem` excludes = acc
                     | otherwise         = IntMap.unionWith (<>) v acc
```

Cheap, and gives whichever aggregate the caller wants.

