# Design notes — message bus (working scratch for plan/system_design.md)

Deliverable: `plan/system_design.md`. Input: `plan/appendix_msgbus.md` (+ `appendix_subagent.md`).

## Verified codebase anchors
- Tools: `@Function("desc")` UDA + `mixin RegisterLlmFunctions!()` in `source/llm/tool_call/package.d`; tool name = `toSnakeCase(D function name)` (`msgbusSend` -> `msgbus_send`, verified in `llm/utility.d:532`). Tool params support ONLY string / integral / float / bool / string[] (`toParam`, `getJsonValue`) — **no JSON object type exists**.
- `Context` is `llm.agent.context.AgentContext` (holds `LlmConfig conf`, tool `pool`, broker state). Tools reach it via `mixin(baseContextToSpecific!AgentContext);`.
- Broker: `LlmConfig.toolBroker` (`ToolBrokerConfig`: enabled/groups/hiddenTags/alwaysOn/neverHideTools); a tool in no group is alwaysOn; group `tools:` use D-axis names (`writeFile`).
- Config: `LlmConfig` in `source/llm/config.d` (flat members, e.g. `ToolBrokerConfig toolBroker;` at line 633); generic `applyConfig` walk by member name; `invariant` per struct; `validateConfig` at config.d:2090.
- Composition: `AppAgentActor.startSetup()` (`app_agent/package.d:1156`) builds `CompositionServices`, spawns service actors with `sys.spawn!X(...)` + `shutdownSupervisor_.watchDependent(id, weakRef)`; `app.llmConf` available there. Entry: `appMainActor` (`app_agent/actor_entry.d:80`), `runtimePoolSize = 4`.
- Actor transport (`vendor/mylib/source/my/actor`): plain-class actors, `sys.spawn!T` / `spawnBounded` / `Config.detached`, `dynSend`, `Channel!I`, `dynRequest(shell, target, timeout, "m", args)` is **callback/mailbox based — cannot return a value inside a handler**, `monitor(observer, target)` -> `onDownMessage(DownMsg)`, `sendExit`, `scheduleRepeating`/`cancelTick`, `dynDelayedSend`, `onSpawn(ActorRef)`.
- Agent side: `AgentRequest = SumType!(StartTurn, ResumeTurn, StopTurn, ClearChat, ForceCompact, ChangeModel, RefreshPrompt, SubscribeStats, Shutdown)` in `app_agent/actor_command_client.d:20`; interrupt path = `ActorCommandClient.stopTurn()`.

## Decisions (D1..D14) — see the document for rationale
D1 two-part bus: synchronous `MessageBus` core (one Mutex) + thin `MessageBusActor` (detached; monitors + timer fires + no policy of its own).
D2 identity is a capability: per-participant `MessageBusClient`; no `from`/id parameter on any tool; role always from the registry.
D3 the bus owns the inbound queue; delivery = one `dynSend(endpoint, "busDeliver", batch)`.
D4 participants report only idle/running (`busReady`); waiting/paused/starting/stopped are derived.
D5 message id = log position; refusals in a separate log without ids.
D6 a reply batch item carries the whole original request envelope (no convention on opaque `data`).
D7 timers ride the runtime's delayed queue (`dynDelayedSend` to the bus actor); no cancel; no clock in the request path.
D8 `LlmConfig.messageBus` (`MessageBusConfig`): enabled, maxDataBytes, maxTopics, rootId, rootSubscriptions (+ invariant/validateConfig/example.yaml).
D9 add a JSON-object parameter type to the tool framework so `data` is an object, never a string of JSON.
D10 tools grouped as `msgbus`, hidden by default.
D11 bus lifetime: created in `startSetup`, process-scoped in v1; "one bus per session" holds because one session is active; session switch recreation is a P2 decision.
D12 pause reaches agents as a new agent-side command; bus-side contract (sweep, acks, system_paused, resume, exemption, role gate) is v1 and tested against a stub.
D13 wedge diagnostic evaluated on state-change edges only, not on a timer.
D14 per-pair FIFO falls out of the per-participant queue + id order.

## Task list skeleton (23 tasks)
P0: 1 config; 2 types/codec/size; 3 tool JSON-object param; 4 core state machine; 5 log+queries; 6 BusEndpoint+stub; 7 topics; 8 deregistration+DownMsg.
P1: 9 pause; 10 wake/batch/priority; 11 timers; 12 wedge; 13 client+10 tools; 14 shell composition; 15 AgentContext injection + ask seam; 16 acceptance suite + mutation proof.
P2: 17 docs; 18 receipt/drop adapter; 19 session-switch decision; 20 log query surface; 21 telemetry counters.
P3: 22 reserved-code registry test; 23 non-goals record.

## Open questions to record
wake default per role; log growth/retention; timer granularity; bus-down behaviour; session switch; where pause takes effect (checkpoint); authorization for direct addressing.

---

## Sync pass: design ← appendix (authoritative)

Trigger: the appendix moved the pending queue from the bus to the ActorAgent and
defined `busy`/`waiting` as derived states. The design still models bus-owned
queues, so this list is the work:

1. **§4.1/§4.2/§4.3** — core no longer holds per-participant queues; only
   attachment buffers. `takeInjectable` removed (the pull is the actor's).
2. **§5.5** — participant state table becomes `busy`/`waiting`, both derived from
   traffic; `reportActivity`/`handoverSeq` machinery removed with the queue drain
   it existed to order.
3. **§6.1/§6.2** — delivery contract: `busDeliver(BusBatch)` carries 1..n
   envelopes; client surface drops `reportActivity`/`takeInjectable`.
4. **§7.6** — rewritten: run trigger, idempotent `runPending`, drain-at-turn-start,
   id-ordered list (delivery may be issued from any thread), priority lane pulled
   by the actor.
5. **§7.8** — wedge over `busy or running→busy`, no queue depth.
6. **§8.2/§2.2 (N9)/§10.3** — `query()` reports deliveries and the attachment
   buffer, never another component's queue.
7. **§9, §10.2, §12 (tasks 10, 16, 20), §13, §15.5** — cascade.

**D17 (new, recorded):** the participant's pending list is ordered by message id,
not arrival, because delivery may be issued from two threads (a tool call and the
bus actor). Ids are global and monotonic, so id order is total and equals arrival
order per sender — this replaces the ordering the bus-owned queue used to give.
**D18 (new, recorded):** `reportActivity`/`BusActivity`/`handoverSeq` are removed
with the bus-owned queue; the bus derives everything it needs from traffic. If an
activity signal is wanted later for `query()` diagnostics it comes back as an
optional report with no delivery role.

All other D-rows stand.

**Sync pass complete** (system_design.md ← appendix as authoritative). Changed:
§2.1 F6, §2.2 N9 + measurement, §2.3 telemetry, §4.1 (API, no queues), §4.2
(diagram, thread table), §4.3 (ordering via id, D17), §4.4 (clear()), §5.1
(`BusActivity` removed), §5.2 (`attachmentBuffer`), §5.3 (delivery counters), §5.5
(derived `waiting`/`busy`, D18), §6.1 (`busDeliver` semantics, client surface is
`pauseAck` only), §6.2 (API row), §7.1 (`handOver`, `wakeNow`), §7.3 (publish),
§7.4 (deregistration), §7.5 (resume), §7.6 (rewritten: run trigger, idempotency,
id order, wakeNow, priority lane), §7.7 (timer delivery), §7.8 (wedge over `busy`),
§8.1–§8.4, §9 table rows, §10.2 mapped list, §11 O4/O8/O9, §12 tasks 5/6/8/9/10/19/21/24,
§15.2 M1/M3/M5/M6, §15.5 D3/D4/D14 + new D17/D19.

**Judgement calls recorded as decisions (veto-able):** D17 (pending list ordered by
message id) and D19 (`wakeNow` stamped at delivery, because the bus owns the
outstanding table) — both were forced by removing the bus-owned queue. D18 removes
`reportActivity`/`BusActivity`/`handoverSeq`, whose only purpose was ordering the
queue drain.

**Still out of sync (downstream, not touched):** `plan/implementation_plan.md` and
the `task_*.md` files — task 10 in particular still describes batch assembly in the
core. They need the same pass before implementation starts.

**Plan + tasks re-synced** (implementation_plan.md, task_02/04/05/06/06b/07/08/09/10/11/12/13/
16/19/21/23/24/25): the bus holds no queue; task 10 is now "deliver envelopes — the
seam and the attachment buffer" (handOver_, wakeNow, swapEndpoint flush); task 06b
introduces the state half of `handOver_` so 07/08/09 can call it before the sink is
wired in task 10; `reportActivity`/`takeInjectable`/`handoverSeq` are gone from
every contract; task 16's acceptance table now mirrors the appendix's current §18
list (24 rows). Batching, the run trigger and the priority-lane pull are recorded as
actor-side and explicitly out of the plan's scope.

**Revision 3 written into system_design.md** (not yet the plan/tasks — awaiting review):
new §16 (death model: `nothrow` handlers, `Error` = `exit(1)`; removes
`recovery_supervisor`, the receipt actor and `swapEndpoint`; register with a null
endpoint + `attach`; `DownMsg` terminal; costs stated). Body: §4.4 rewritten
(**D20**), §4.1 API `attach(ClientToken, WeakAddress)`, §4.5 `receipt.d` row gone,
§2.2 N10 → **N12**, §7.5 pause delivered directly, §10.2 row, §12 tasks 6/10/14/18/24,
§13 traceability, §15.1 B1 + §15.5 D15 marked superseded, D20 added, §15.6 gate,
status line + contents.

**Open for the reviewer:** does the `nothrow` landing + `recovery_supervisor`
deletion become a task in this plan (it must precede task 18), or a separate piece
of work? Everything else in §16 is a design statement, not new bus work.

**Plan + tasks re-synced to revision 3** (implementation_plan.md, task_00a/00b new,
task_06, 06b, 08, 10, 12, 14, 15, 16, 17, 18, 18b, 24, plus requirements_notes.md
and codebase_notes.md):

- `task_00a.md` — `nothrow` on every `AgentActor` handler + the run path (removes the
  `package.d:673` TODO); `Error` deliberately not caught.
- `task_00b.md` — delete `recovery_supervisor`/`production_recovery`,
  `recoveryInstall`, the restart counters and their tests; the agent-unavailable
  path becomes the terminal outcome.
- `task_14.md` — shell composition without the receipt actor; root registered with a
  **null endpoint**. `task_18.md` — agent implements `BusEndpoint`, shell attaches
  via `client.attach` from the single transport hook; new **P9** records the
  `llm/agent/actor.d` → `llm.msgbus.endpoint` import edge.
- `task_24.md` — now "death is terminal and attach is exact" (four tests replacing
  the recovery-survival ones).
- Overview: 30 task files, prerequisites section, D15 superseded + D20, P8 amended,
  "do not reintroduce" items 5-6 (no receipt actor/swap; no `catch (Throwable)`).

**Revision 4 written into system_design.md** (async tools; the bus is an actor again):
new **§17** (D21 actor/body/client, the table of what replaced what, the tool-layer
mechanism per appendix §19, and the `my.actor` finding that forces the agent to
monitor its callees → **D23**). Body: §2.2 N1 rewritten, N8 re-scoped to *acceptance*
latency, §3's N1/N2 framing corrected, §4.1 rewritten (body + actor + client, no
lock), §4.2 topology + thread table, §4.3 concurrency model (no critical sections,
owner assertion, actor never blocks), §4.5 core.d row, §5.3 "same handler", §6.1
delivery comment, §6.2 renamed to the body API, §6.3 client is a message builder,
§7.1 and §7.6 pseudocode, §7.4/§7.5 "critical section" phrasing, §9 table gains the
§19 row, §10.1 body-on-one-thread, §12 gains **prerequisites 0a–0e** and the count is
30, §13 gains the §19 row, §15.5 D1 superseded + **D21/D22/D23**, status → revision 4.

**Known rough edges for review:** "core" survives as a synonym for the body in a few
prose lines (§5.5, §7.8, §8.1) — harmless but not renamed; §15.4/§15.6 are revision-2
artifacts and do not mention revisions 3/4.

**Plan re-synced to revision 4** (implementation_plan.md + task_04a/04b/04c new;
task_00a/00b deleted — §16 work is assumed landed; task_06/06b/08/10/12/13/13b/14/15/
17/18/18b/19/20/21/23/24/25 adjusted):
- the plan now starts at `04a` (tasks 1-4 implemented), and the async-tool series sits
  between task 4 and task 5 so nothing backtracks;
- `MessageBusClient` implements `MsgbusPort` from `llm/tool_call/async_port.d`, and the
  context accessor keeps its old name (`msgbusClient()`) with the new type;
- **known rough edges:** task_15 still shows the `production_recovery` ctor parameter
  (that file is deleted by §16 work), and task_13's verification bullets still speak of
  forwarders — both need a pass when the plan is next revised.

---

## Decision: the pause is a barrier plus a hold (2026-12, task 9 revision 2)

**Problem.** `task_09.md` implements the sweep as a transient marker: the last ack publishes
`system_paused` and clears `inProgress`. The appendix (§10) and §5.5/§7.6 of the design model the
paused state as outliving that moment ("a resume re-triggers"), and §6.1 says "Resume needs no
method". Both cannot hold, and the code as written makes `msgbus_resume_all` a no-op after a
successful pause: no `system_resumed`, and nothing that restarts an agent it stopped.

**Decision.** A pause has two phases, and the bus owns both:

- **barrier** (`sweep.inProgress`): the pause request is out and acks are owed;
- **hold** (`sweep.announced`): `system_paused` was published; the members stay paused until the
  pause is released.

`stateOf`/`query().paused` derives from **membership of the live pause** (`sweep.members`), not
from `inProgress`, so a participant that acked reads `paused` and not `idle`.
`register`/`attach` join a live pause in *both* phases (a newcomer must not start running behind an
announced pause). `resumeAll` releases the hold: one `system_resumed` and one `busResume` to every
member (`BusEndpoint.busResume`, a third method - "resume needs no method" was the error). The
pauser's exit releases a live pause the same way. A resume with no pause in force is `BusOk` and
appends nothing.

**Why a transport, not just an event.** `busPause` stops a run (`PauseTurn` -> the interrupt path).
An agent stopped mid-inference needs a trigger to start a fresh turn over its pending list; under
§7.6 a paused actor clears `runPending` and returns, so the last batch delivered during the pause is
otherwise orphaned until some later delivery. The bus cannot know which agent has work, so it wakes
every member and lets the actor decide (D3).

**Consequences recorded in the plan.** task_05 (three-method contract), task_09 (verification 8
unchanged, notes extended), task_10 (release egress; attach flush order), task_14 (bind both sinks),
task_16 row 17 (pause -> all ack -> resume), task_18b (`paused` flag, `busResume`), task_25 (drift
guard mentions the third method), appendix §10, system_design §5.5/§6.1/§7.5/§7.6/§16.1.

**Not decided here.** Whether a pause should survive the death of the *orchestrator* once the hold
is announced. Today the release runs from `deregister`, so the members are woken and the session is
unpaused; a dead root ends the session anyway. Revisit with task 19's session-switch decision.

---

## Decision: one privileged role, `supervisor` (D24, 2026-12)

**Problem.** The role set carried two privileged names, `orchestrator` and `supervisor`, with no
difference between them: `canControl_` accepted both, and nothing else branched on either. The
priority lane (appendix §7.7, design §7.6) keys on `supervisor` alone, so the root agent -
registered as `orchestrator` by default - was exactly the participant the lane would exclude. A
role is an **authority**; the two names encoded one authority twice, plus a duty.

**Decision.** `BusRole` is `{supervisor, worker, observer}`. `supervisor` is the one privileged
role: it may stop and release the whole session and its items ride the priority lane. `orchestrator`
is not a role; it is the **duty** of the root agent (the participant the user talks to, which
coordinates the others), and the root is registered as `supervisor`. In the sub-agent design the
same role is held by the supervisor service (`appendix_subagent.md`). `orchestrator` may appear as a
registration `label` for display, never as an authority.

**Host vs role.** The appendix's supervisor-service constraints (allocates ids for children, never
terminates, never issues requests) stay with the **service**; the role itself is only control + the
lane. In v1 there is no supervisor service: the host registers the root and the bus is
participant-less. The constraint must not migrate onto the role, or a supervisor-role agent (the
root) could not `ask` its workers.

**Applied now (documents).** `appendix_msgbus.md` §3 (host/participant/id/role rows + the
one-role paragraph), §4 (role labels, id allocation), §5 sample, §8 (the service constraint),
§10 (the caller), §11 (shared-topic lifetime); `appendix_subagent.md` samples;
`system_design.md` §5.1 (roles paragraph + enum), §6.3 (client/spawn), §6.6 (config:
`rootRole: supervisor`), §7.2 (service constraint), §7.5 (caller + role gate), §14/§16.5
(service mentions); task_01/02/06/09/14/20 verbatim contracts. `task_09b.md` (P1) is the code
change: enum, config default/list, `canControl_`, refusal strings, fixtures. The code still
accepts `orchestrator` until 9b lands.

**Not decided here.** Whether the host ever registers as a participant. If it does, it holds the
same `supervisor` role; it does not get a new one.

---

## Decision: the bus actor owns the client protocol, and the answer goes to the record's endpoint (2026-12, task 13c)

**Problem.** Task 13b's review found that `MessageBusClient` sends 13 message names to the bus
actor and `MessageBusActor` has none of them; a `dynSend` whose signature no handler matches is
dropped by the actor shell's no-op default handler. No task owned the handlers (task 13 built the
client, 13b the tools, 14 spawns the actor, 15 wires the port), so the production path would die
the moment task 15 made the tools live: a tool call returns `pending`, nothing ever answers it, and
a pending call has no timeout (§19.4) — the agent's turn hangs until the user stops it. `attach`,
`pauseAck` and `clear` were dropped the same way.

**Decision.** Add the twelve handlers that can land now (the ten tool calls, `busAttach`,
`busPauseAck`; `busClear` comes with task 19's `clear()`), and answer each pending call at the
**requester's record endpoint**: the body gains `endpointOf(ClientToken) -> BusResult!WeakAddress`
(the address `attach` wrote — D20 makes the agent actor the endpoint), and the handler sends
`dynSend(endpoint, "toolResultDelivered", callId, ExecuteFuncResult(worded, success))`, with the
text from the section 6.4 wording helpers (moved to a leaf `wording.d`, because `tools.d` imports
`llm.agent.context` and the bus actor must not).

**Why not an answer address in the message.** The client carries a token and the body owns
token -> record -> endpoint; a caller-supplied address would be a second, forgeable source for the
same identity fact (D2). The client instead stores the endpoint it was attached with *only* to
decide whether a call may go pending at all.

**The pre-attach window.** The root is registered unattached (task 14) and attaches in task 18,
after task 15 makes the tools live. A pending call before the attach would have no address to be
answered at, so the client refuses with
`error: not_permitted: this agent is not attached to the message bus yet` (done, no call id). That
is a clean refusal instead of the hang, and it holds in any composition where the attach is missed.

**Consequences.** `task_13c.md` (P1, after 13b, **before task 15**); `system_design.md` §4.3
(answer address), §4.5 (actor and wording rows), §6.2 (handlers), §6.4 (validation table: the reply
id row and the client refusals); `task_13b.md` validation table (the `msgbusReply` row); task 14
(handlers are 13c's), task 15 (dependency + note), task 18 (`busAttach`), task 19 (`busClear`).
