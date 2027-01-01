# Appendix: Sub-agent design (recommendation)

Status: **future work**. This appendix is input to the sub-agent task, not part of
message-bus v1. Its main job is to record which properties the bus must not
close off, because those are cheap now and expensive later.

---

## 1. Thesis

There is exactly one mechanism: **a sub-agent is an agent on the same bus.**

- No second transport, no parent/child link in the bus beyond `from`/`to`.
- Ephemeral and persistent children differ only in policy: what the system
  prompt tells them about when to terminate, and who is guaranteed to be
  waiting for their reply. Not in delivery, not in addressing, not in lifecycle
  machinery.
- The bus does not create, pause or kill anything. Lifecycle belongs to the
  supervisor; the bus only routes. Anything that looks like control
  (`spawn`, `pause`, `kill`) is a **request to the supervisor** travelling over
  the same bus, so control flow appears in the same log as everything else and
  needs no privileged channel.

The second point is what keeps the work small: an ephemeral child is just an
agent that (a) was created by someone else, (b) receives one request, (c) replies
and (d) exits. Every one of those four steps already exists once the bus does.

---

## 2. What v1 must keep open

These are requirements the sub-agent task places on the bus. Each is a few lines
of code in v1 and a redesign afterwards.

**R1 — Ids are allocated, not chosen.** An agent must not pick its own id. The
registration API takes the id from the caller (the supervisor), which must know
it before the agent exists so the parent can address the child immediately.
Allocation should produce readable ids (`w-3`, `w-3-1`) rather than random ones:
a twelve-agent log needs to be readable, and the supervisor is allocating anyway.

**R2 — Recipients are not necessarily LLM agents.** The supervisor is a bus
participant with a reserved id and no agent loop. If the recipient type is
hard-wired to "agent actor", the supervisor cannot answer `spawn` over the bus
and control needs a special case.

**R3 — `from` is structured `{id, role}`, stamped by the bus.** Roles are
allocated by the supervisor from a **closed set** and never requested by a
spawner: the role gates the priority lane, so a spawner that can name a role
re-opens at the spawn API the spoofing hole closed at the envelope. A nested
spawn gets a generic role whatever the parent asks for.

**R4 — Multiple outstanding replyIds per agent.** An orchestrator that fans out
to three children holds three outstanding requests at once: one batch of sends,
then a wait on the set. Compatible with the request rule in §9 — the block
applies from the first send, not from the end of the turn.

**R5 — Every outstanding replyId must resolve, without clocks.** No time-based
expiry: inference latency makes any fixed deadline wrong, and a slow model is
not a failure. A replyId resolves when its responder replies, or structurally
when the bus is told the responder stopped or failed (`agent_exited`,
`agent_failed`) — see §9.

**R6 — The bus must be told about every termination.** Deregistration is an
obligation, not an optimisation: on it the bus refuses new sends to that id and
resolves every replyId on either side of it, including requests still sitting in
the dead agent's queue. Without it, orphans are silent.

**R7 — Per-pair FIFO is enough.** A task request and its result must not be
reordered relative to each other; no other ordering guarantee is needed.

**R8 — The body size cap must fit a bounded result summary.** Not a result
channel: the child's transcript is a file, its artifacts are files. The reply
carries a summary and pointers.

**R9 — The spawn sequence is register, bootstrap, run — in that order**, and
`spawn` returns only after registration. Then no send can precede registration
and the queue absorbs everything until bootstrap finishes; a failed bootstrap
resolves the queued messages via R6. An ordering invariant worth a test, not a
feature.

**R10 — The bus never pauses.** It delivers the pause; it is not subject to it.

---

## 3. Lifecycle and states

```
created -> starting -> idle <-> running
                         |  \-> waiting (holds outstanding replyIds)
                         |  \-> paused (accepts and queues, starts no turns)
                         \-----> stopping -> stopped | failed
```

Notes:

- **`starting` must be observable.** Bootstrap (config, session, RAG owners) can
  fail; an id that exists but never comes up is a zombie. The supervisor
  publishes `agent_failed` with the bootstrap error, and the parent sees the
  failure instead of waiting for a reply that was never asked for.
- **`waiting` is a blackout state, not a mood.** It means "holds at least one
  outstanding replyId", and while it holds, the agent accepts no requests (§9).
  Notices and replies still arrive and queue.
- **Pause is a message, not a flag.** `msgbus_pause_all()` is a bus operation: the
  bus walks its registry and sends each agent actor an actor-level pause message,
  which the actor processes while its run is in flight and which halts the run at
  its next safe checkpoint. Because each agent acks, the bus knows when the last
  one has actually stopped — a real quiescence barrier, not an intention, which
  is what "the turn is done" has to mean. A pause marker in the registry covers
  the sweep's own race: any agent registered while the sweep runs gets the pause
  message too.
- **Pause never blocks the actor's system-message handling**, or a paused agent
  could not be killed. And because the slowest ack is bounded by the slowest
  in-flight inference, `msgbus_pause_all()` must not block the caller's turn:
  fire it, get a count, and let a `system_paused` event wake the caller when the
  last ack lands.
- **`stopping` is a state, not an instant.** Drain, close the transcript,
  publish the terminal record. Even the kill path goes through `stopped` with a
  reason — see R5/R6. Pause queues; only termination resolves queued requests
  back to their senders.

---

## 4. Message contracts

All envelopes share the bus v1 schema: `id`, `kind`, `from {id, role}`,
`to {id|topic}`, `replyId`, `payload` (JSON). Requests are point-to-point; topics
carry events and notices only.

**One number, twice over.** `id` is a bus-global monotonic counter, and the bus
log is ordered by it — so correlation, total order and replay all use one
number. `replyId` is the `id` of the request being answered: there is no separate
reply namespace, and the open-request table is keyed by message id. If the log
ever becomes durable across a bus restart, the counter must be seeded from it.

Spawn (parent -> supervisor, request):

```json
{ "kind": "request", "from": {"id": "root", "role": "supervisor"},
  "to": {"id": "supervisor"},
  "payload": { "op": "spawn",
               "spec": { "label": "research", "model": "fast",
                         "prompt": "You research one question and report.",
                         "tools": ["readFile", "grepFiles", "writeFile"],
                         "workarea": "shared", "lifetime": "ephemeral",
                         "subscribe": ["agents"],
                         "budget": { "maxTokens": 200000, "maxTurns": 40 },
                         "depth": 1 } } }
```

Note there is no `role` in the spec: the supervisor assigns it.

Spawn reply (the request's `id` echoed back):

```json
{ "kind": "reply", "from": {"id": "supervisor", "role": "supervisor"},
  "to": {"id": "root"}, "replyId": 1041,
  "payload": { "ok": true, "agentId": "w-3", "role": "worker", "state": "starting" } }
```

Task request (parent -> child). The parent holds `replyId` as its handle on the
child; only that child may answer it:

```json
{ "kind": "request", "from": {"id": "root", "role": "supervisor"},
  "to": {"id": "w-3"}, "replyId": 1042,
  "payload": { "op": "task", "text": "Summarise doc/x.md. Assumptions go in the reply." } }
```

Result reply (child -> parent). This *is* the ephemeral child's product and what
closes the parent's outstanding replyId:

```json
{ "kind": "reply", "from": {"id": "w-3", "role": "worker"},
  "to": {"id": "root"}, "replyId": 1042,
  "payload": { "status": "done",
               "summary": "Three findings, one contradiction in section 4.",
               "artifacts": ["workarea/reports/x_summary.md"],
               "sessionId": "w3-2026...",
               "usage": { "tokens": 41220, "ms": 184000 } } }
```

Exit:

```json
{ "kind": "event", "from": {"id": "supervisor", "role": "supervisor"},
  "to": {"topic": "agents"}, "payload": { "op": "agent_exited", "agentId": "w-3",
  "status": "done", "reason": "task_complete" } }
```

Graceful termination is an ordinary request to the child:

```json
{ "kind": "request", "to": {"id": "w-3"}, "replyId": 1043,
  "payload": { "op": "terminate", "reason": "scope changed" } }
```

Kill is a request to the supervisor; it never bypasses the terminal record:

```json
{ "kind": "request", "to": {"id": "supervisor"}, "replyId": 1044,
  "payload": { "op": "kill", "agentId": "w-3", "reason": "runaway" } }
```

---

## 5. Orchestrator tool surface

Thin wrappers only; each maps to one bus request, so every control action is in
the log with a replyId. Control operations are **role-gated**: a worker calling
`msgbus_pause_all` gets `not_permitted`.

| Tool | Target | Notes |
|---|---|---|
| `spawnAgent(spec)` | supervisor | `payload.ok` with `agentId`; child may still be `starting` |
| `msgbus_send(agentId, data)` | child | notice; returns `id`, the turn continues |
| `msgbus_ask(agentId, data)` | child | request; returns `id` and the turn ends (§9) |
| `msgbus_reply(id, data)` | sender of `id` | closes the outstanding request |
| `awaitAgents(ids, mode)` | none | **turn suspension**, not a blocking call |
| `msgbus_pause_all()` | bus | non-blocking; `system_paused` arrives when all acked |
| `msgbus_resume_all()` | bus | exempt caller, i.e. the root supervisor (the orchestrator), resumes itself |
| `stopAgent(agentId)` | child | graceful: ordinary `terminate` request |
| `killAgent(agentId)` | supervisor | hard stop, still yields `agent_exited` |
| `listAgents()` | supervisor | id, role, state, parent, depth, usage |

**One reply tool, not two.** Success and failure are a field, not a tool choice:
`data` is a JSON **object** in the parameter schema, never a string containing
JSON, and a failure is `{"error": {"code": "...", "message": "..."}}` inside it.
A separate error tool makes failure a tool-selection decision — which models get
wrong — and doubles the ways to express one act.

`msgbus_ask` has the non-obvious contract: sending a request ends the caller's
turn, and the reply wakes it later as a new turn. `msgbus_send` does not. That
distinction belongs in the tool descriptions, because it is the agent's only
lever on the protocol.

---

## 6. Ownership and supervision

Dual ownership: every agent belongs to both its parent and the supervisor.

- **Parent alive:** parent's instructions win for work content; the supervisor
  owns lifecycle (start, pause, kill, teardown, role allocation).
- **Parent dies first:** the supervisor becomes sole owner and publishes
  `orphaned` on the child. The child's system prompt says what to do — finish and
  exit, or stop. Policy, not mechanism, which is why it lives in the prompt.
- **Conflicting instructions** need a stated winner. Recommendation: supervisor
  wins on lifecycle, parent wins on content, and a supervisor-initiated kill is
  never overridable by the parent.
- **Subtree kill** is recursive and depth-limited; the supervisor is the only
  component that can see the whole tree, which is the main reason it exists.
- **The supervisor never issues requests**, only replies and events. That is what
  makes it continuously addressable under §9 — a constraint on the supervisor's
  design, not a privilege.

---

## 7. Spawn reporting and failure

`spawnAgent` may report success before the child is ready; the id is valid from
registration (R9) and a failed bootstrap surfaces as `agent_failed` (§3). Sends
to a dead id return `recipient_stopped`. This keeps the orchestrator off the
bootstrap critical path, which is the expensive part (config + session + RAG
owners).

The consequence to accept: every turn that spawns must tolerate a child that
never produced anything.

---

## 8. Fan-in and the result contract

- A child's transcript never returns through the bus. It returns a bounded
  summary, artifact paths, `sessionId` and usage. The parent reads further with
  its ordinary file/session tools.
- `artifacts` are workarea-relative paths, so a parent can hand them to a sibling
  without copying bytes through any context.
- `sessionId` means every child gets its own session file with a `parentId` in
  its metadata, so the TUI can group a team's transcripts and `dialogue_search`
  can find them. Not a sub-log of the parent's session.

---

## 9. Deadlock and liveness, without clocks

Failure mode: A waits on B while B waits on A. Nothing runs, nothing fails,
nothing reports.

Rule:

> A request `X -> Y` is refused if `Y` holds at least one outstanding replyId.
> `X` receives `would_deadlock`.

Why that is enough, at any length:

- **It closes cycles of any length.** In a cycle every participant has sent a
  request before it receives one, so from its own send onward it holds an
  outstanding replyId. The edge that closes the cycle therefore always arrives at
  an agent that already holds one, and is refused. No reachability analysis.
- **There is no window.** The test is on the outstanding set, not on the modelled
  `waiting` state: an agent is protected from the moment its requests are
  registered, even before its turn ends, and again after a partial reply while it
  is running.

Accepted costs:

- **No pipelining.** An agent cannot send a request and keep working at something
  else; the send ends the turn. Fan-out is unaffected: one batch of sends, then
  wait on the set (R4).
- **A waiting agent is unreachable for requests**, including from agents
  unrelated to its wait. That is what makes waiting a well-defined blackout
  state, and it is the property that makes the rule provable.
- **The supervisor must be exempt**, which forces it to be fire-and-report only
  (§6).

Liveness is structural, not temporal. The bus already holds everything needed:
who is running, who holds which replyId, and whether a pause sweep is in
progress. The wedge condition is

> no pause in progress, no agent running, at least one replyId outstanding

— every holder is then waiting on a holder, which the rule forbids, so reaching
that state means a reply was never sent or a responder died without
deregistering. Both are reportable as structural errors. A slow inference call is
never one of them.

Time appears in the design in exactly one place, and as a request rather than a
verdict: an agent may schedule a self-message ("nudge me"), which is the
agent-level escape hatch for patience. Nothing in the bus turns elapsed time into
a failure.

A related convenience, for later: once the bus can answer "what does this agent
hold outstanding", re-injecting that summary after a compression is a query, not
a mechanism.

---

## 10. Failure modes to test

| Scenario | Expected |
|---|---|
| Child never boots | `agent_failed`; queued requests resolved; no hang |
| Child killed mid-task | `agent_exited(reason=killed)`; request resolves as failed |
| Parent dies, child alive | `orphaned` published; child follows its prompt policy |
| Both die | tree collapses; no orphan actors; no leaked RAG owners |
| Mutual request | `would_deadlock` at the second send; first proceeds |
| Nested chain A->B->C closing on A | `would_deadlock` at the closing send |
| Child floods parent with notices | coalesced by sender/kind; one batch turn |
| Child ignores `terminate` | `kill` path still yields `agent_exited` |
| Depth > limit | `spawn` refused with a typed error |
| Pause during an in-flight turn | agent acks at its next safe checkpoint |
| Pause while an agent is spawning | the new agent is paused by the sweep |
| Pause, then kill a paused agent | system messages still processed |
| Duplicate reply to one replyId | first wins, second `duplicate` |
| Oversized message | `too_large` at send; never truncated |
| Agent publishes to its own subscription | not delivered back to itself |
| Quiescent with outstanding requests | wedge condition reported, not hung |

Deterministic tests need no live model: canned `ProcessResult` sequences per
agent actor, asserting on the bus log rather than on text.

---

## 11. Open questions

- **Where exactly does a pause take effect?** The actor keeps processing its
  mailbox, so the pause message is handled mid-flight; the run still has to stop
  somewhere. The safe checkpoints are between tool calls (a tool call's side
  effect is atomic). The in-flight inference either completes or is cancelled:
  waiting costs ack latency, cancelling loses the partial turn and leaves a hole
  in the transcript. Recommendation: wait for the call, stop between batches,
  and treat `stopTurn`/terminate as the fast path.
- Does a child inherit the parent's workarea, tools, or history? Recommendation:
  workarea shared, tools narrowed by the tool broker, history **not** inherited
  (isolation is the point) — the brief is explicit text.
- Who blocks first when a child wants to ask the parent mid-task? Under §9 the
  parent is unreachable for requests for the whole duration of its fan-out.
  Worth stating in the child's prompt: put assumptions in the reply.
- Token accounting: attribute child usage to the subtree root so a run's cost is
  a sum over one tree.
- Depth and fan-out limits: config or spec? Recommendation: spec, defaulted from
  config, refused at spawn.

---

## 12. Consumption: rendering a delivered batch (to solve)

The bus stops at delivery (see §1 of `appendix_msgbus.md`): it hands the agent
actor a batch of envelopes, ordered and individually attributable. Turning that
batch into a turn is this document's problem — future work, not part of
message-bus v1.

Fixed by the bus already, and therefore not questions here:

- every item carries `id`, `kind`, `from {id, role}` and `data`;
- a reply additionally carries the id of the request it answers **and that
  request's text**;
- the batch is complete — the whole queue at wake time — and in queue order;
- `data` is payload. It is never an envelope and never control, whatever it
  contains.

What has to be designed:

- **The shape.** One synthetic message holding an array of items, one message per
  item, or a rendered block of text. The choice decides how easy attribution is to
  keep and how compression treats it.
- **Draining semantics.** The queue is drained when the batch is built. Messages
  produced during the turn arrive in the next batch — except for the priority lane,
  which injects at the batch boundary (§7.6 of the bus document). State which, once.
- **The reply obligation.** A `request` must be disposed of in the turn that
  received it — answered, or explicitly refused. See the section below.
- **Attribution after compression.** The request text travels with the reply, but a
  compressed agent can hold three unresolved replyIds and remember none of them.
  Re-injecting "you are waiting on these" from the bus log is the cheap answer, and
  it is a bus query rather than a bus mechanism.
- **Wake with no work.** An empty batch should not happen; decide what the actor
  does if it does — log and idle, never an empty turn.
- **What the model sees of `from`.** A readable label *and* the id: the id is what
  it must reply to, the label is what it reasons about.

### The unanswered-request problem

An agent ends a turn holding a `request` it never answered. The bus cannot tell
"slow" from "abandoned", so:

- the replyId stays outstanding for ever;
- the requester stays in blackout (bus document, §8) and can never be asked
  anything again;
- if the requester is idle, the bus's wedge check reports the system as stuck.

Three answers, in order of preference:

1. **Structural prohibition.** The actor side refuses to end a turn that holds an
   unanswered request — the turn continues, or the request is answered with an
   error payload. Checkable, no bus change, makes abandonment unreachable.
2. **Turn-scoped resolution.** The bus remembers which items it delivered in a
   turn and resolves the unanswered ones when the turn ends, as
   `recipient_abandoned`. No agent cooperation needed, but it couples the bus to
   the turn lifecycle, which the bus otherwise knows nothing about.
3. **Prompt rule.** Ask the model not to. Cheapest, weakest — it turns a liveness
   guarantee into a hope.

v1 sits outside all three deliberately: the receiving actor drops what it is given,
so every request is abandoned and the wedge check fires for each one. That is
expected, and it is the first test.
None of this changes the bus. It is the other half of the seam.
