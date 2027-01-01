# Requirements notes — message bus implementation plan

Source: `plan/system_design.md` **revision 3**. Behaviour authority:
`plan/appendix_msgbus.md`. Plan date: 2026-12.

## What is being built (v1 scope)

A session-scoped message bus for llmfun: one policy core (`MessageBus`, plain
class, one mutex) plus a thin actor shell (`MessageBusActor`). **The agent actor
is the participant endpoint** (D20): it is registered unattached, attaches itself
once, and a `DownMsg` is terminal — no receipt actor, no endpoint swap, no
in-process recovery. Ten model-facing tools. Delivery ends when an envelope is
handed to a participant's mailbox — rendering a batch into a turn is actor-side
and **not** in scope.

In scope: envelope/id discipline, addressing by participant id and topic,
request/reply + the deadlock rule, notices and topic events, queueing/batching/
priority lane, pause sweep protocol, termination and deregistration, error
taxonomy, ten tools, log + state queries.

Out of scope: sub-agents/spawn/kill, the user as participant, durable replay,
wipe, retained messages, projection labels, duplicates, budgets, coalescing,
bounded queues.

## Non-functional requirements that shape the plan

- N1: a tool call returns an **id or a typed refusal synchronously** — no
  deferred result path exists (`ExecuteFuncResult` is a return value).
- N2: the bus never calls into an agent synchronously.
- N4: no clock in the request path (timers ride `dynDelayedSend`).
- N5: deterministic tests, no sleeps, no live model, no logger swaps.
- N8: p95 bus call < 1 ms with 16 participants / 1 000 envelopes (task 16).
- N9: four caps are configuration and their refusals are tested.
- N12: death is terminal — every `AgentActor` handler and the run path are
  `nothrow` (task 00a), a `DownMsg` deregisters exactly once (task 24), and
  `recovery_supervisor` is gone (task 00b).
- N11: the ten tool descriptions are verbatim (§6.4.1 of the design).

## Decision register (from design §15.5, one line each)

D1 policy core + thin actor shell · D2 identity is a capability (client token) ·
D3 the pending queue is the ActorAgent's, the bus only delivers (plus an
attachment buffer) · D4 every state is derived from traffic (`waiting`, `busy`) ·
D5 message id == log position,
refusals/diagnostics in separate logs · D6 a reply item carries the whole
request envelope · D7 timers ride the runtime delayed queue, clock only in
`actor.d` · D8 size cap + volume caps are `LlmConfig.messageBus` · D9 add a
JSON-object tool parameter type · D10 tools grouped `msgbus`, excluded when no
client · D11 process-scoped bus, one per active session · D12 pause is a bus
protocol **and** an actor behaviour · D13 wedge is edge-triggered · D14 per-pair
FIFO falls out of ordering by message id · D15 *(superseded by D20)* root endpoint
was the receipt actor, `swapEndpoint` for recovery · D16 topic cap enforced at creation ·
D17 the pending list is ordered by message id, not arrival · D18 no
`reportActivity`/`BusActivity`/`handoverSeq` · D19 the wake policy travels as a
`wakeNow` flag stamped at delivery · D20 the agent actor **is** the endpoint:
register unattached, `attach` once, `DownMsg` terminal, no receipt actor, no
in-process recovery.

## Plan-level decisions (P) — where the design was ambiguous or contradicted the tree

- **P1 — `send` takes a `ParticipantId`, `publish` takes a `TopicName`.** The
  design's `send(token, BusTarget, data)` duplicates `publish` and makes "a
  typo'd id silently becomes a topic" possible again. The ten tools already
  separate the two (`msgbus_send` / `msgbus_publish`), so the core does too.
  `BusTarget` stays as the envelope/log representation of "exactly one of".
  Effect: task 6b needs no topic table; task 7 owns topics.
- **P2 — the core learns the death observer address from the actor.**
  `monitor(observer, target)` needs the observer address; the core's ctor
  (`conf`, `sink`) has none. `MessageBusActor.onSpawn` calls
  `bus.attachActorShell(self.address)`; `register`/`attach` issue
  `monitor(deathObserver_, endpoint)` only when an observer is attached, so
  sink-only core tests are unaffected.
- **P3 — the production `DeliverySink` cannot use `WeakAddress.lock.get`**
  (`StrongAddress.get` is `package` to `my.actor`, mailbox.d:578). It uses the
  public `weak.lock()` + `StrongAddress.empty` (mailbox.d:508, 570). A `false`
  therefore means *"the address object was released"*, not *"the actor died"* —
  deaths are learned through `DownMsg`. This narrows design §4.3 honestly.
- **P4 — B3's lever is the per-agent `ReFilter`, not `toolCtx.pool`.** With
  `toolBroker.enabled: false` (the default) `rebuildModelTools` builds the
  model-facing array from `getFunctions()` + `toolFilter` and **ignores the
  pool** (`agent/package.d:193-201`). Post-filtering `pool` would leave the
  tools advertised in the default configuration. The exclusion must go into the
  `ReFilter` handed to `new Agent(...)` (`agent/production_resources.d:112-113`).
  `ReFilter.match` is applied to the **D** name (`msgbusSend`), so the pattern
  is `^msgbus`, not `msgbus_*`.
- **P5 — `clear()` keeps the calling participant.** The design says it empties
  the registry; taken literally the live agent's client token dies and every
  `msgbus_*` call refuses `not_permitted` after a session switch. `clear(token)`
  keeps the caller's record (id, role, endpoint, subscriptions, token), drops
  every other participant without `agent_exited`, clears topics/attachment
  buffers/outstanding/logs, re-grants the caller's subscriptions (recreating `agents` as
  `shared`), and keeps the id counters. Recorded in task 19 and flagged for
  review.
- **P6 — the pause transport is its own task (18b).** The design folds
  "receive `busPause` as `PauseTurn`" into task 18, which also carries the agent's
  `BusEndpoint` methods, the attach path and the smoke test. `PauseTurn` alone
  touches `AgentRequest`, its exhaustive `match` in `ActorAgentRequestPort`,
  `PendingKind`, and `AgentActor` + the ack. Split by the size budget.

## Task list (34 files; design §12 has 26 entries — 1-25 plus 6b)

| # | File | Design §12 | Priority |
|---|---|---|---|
| 04a | task_04a.md | async tool results: outcome + `MsgbusPort` | P0 |
| 04b | task_04b.md | pending batch in `Agent` | P0 |
| 04c | task_04c.md | suspension in `AgentActor` | P0 |
| 1 | task_01.md | 1 config | P0 |
| 2 | task_02.md | 2 value types | P0 |
| 3 | task_03.md | 3 tool framework | P0 |
| 4 | task_04.md | 4 logs | P0 |
| 5 | task_05.md | 5 endpoint + stub | P0 |
| 6 | task_06.md | 6 registry half | P0 |
| 6b | task_06b.md | 6b send paths + deadlock | P0 |
| 7 | task_07.md | 7 topics | P0 |
| 8 | task_08.md | 8 deregistration | P0 |
| 9 | task_09.md | 9 pause (bus side) | P1 |
| 9b | task_09b.md | 9b one privileged role (`supervisor`) | P1 |
| 10 | task_10.md | 10 delivery seam + attachment buffer | P1 |
| 11 | task_11.md | 11 timers | P1 |
| 12 | task_12.md | 12 wedge | P1 |
| 13 | task_13.md | 13 client handle | P1 |
| 13b | task_13b.md | (split of 13, size budget) | P1 |
| 13c | task_13c.md | bus actor client-protocol handlers + answer path | P1 |
| 14 | task_14.md | 14 shell composition (root unattached) | P1 |
| 15 | task_15.md | 15 client to tool execution | P1 |
| 16 | task_16.md | 16 acceptance + mutation proofs | P1 |
| 17 | task_17.md | 17 docs | P2 |
| 18 | task_18.md | 18 agent endpoint + attach | P2 |
| 18b | task_18b.md | (split of 18, P6) | P2 |
| 18c | task_18c.md | (follow-up to 18: agent owns its client, self-attach, P10) | P2 |
| 19 | task_19.md | 19 clear() | P2 |
| 20 | task_20.md | 20 pendingFor surface | P2 |
| 21 | task_21.md | 21 telemetry | P2 |
| 22 | task_22.md | 22 reserved codes | P3 |
| 23 | task_23.md | 23 non-goals | P3 |
| 24 | task_24.md | 24 death terminal + attach exact | P3 |
| 25 | task_25.md | 25 delivery seam + drift | P3 |

## Acceptance shape

Every rule of design §7 has a unittest named after the rule; every refusal code
has a test that names it; three mutation proofs exist (deadlock check,
`deregister` resolution loops, sink-false path); the whole plan is green under
plain multithreaded `dub test`.
