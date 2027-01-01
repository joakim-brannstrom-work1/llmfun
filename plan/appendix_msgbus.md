# Appendix: Message bus design (v1)

Status: design reference for the message-bus task. The sub-agent work that will
consume this bus is described separately in `appendix_subagent.md`.

---

## 1. Purpose and scope

Agents in llmfun can run in actors. That makes it possible to run several of them;
it does not make it possible for them to coordinate. The message bus is the layer
that answers three questions the actor transport cannot:

- **Who can I talk to?** Names and topics, not addresses.
- **What may I see?** Which traffic reaches a given agent's model at all.
- **What happens when it fails?** Typed refusals back to the sender, instead of a
  message that quietly went nowhere.

The bus is deliberately *not* the actor transport. The transport moves a message
to an address; the bus decides naming, visibility, routing, queueing, failure
reporting and the record. No actor address is ever visible to a model.

### In scope for v1

Envelope and id discipline; addressing by id and topic; request/reply with the
deadlock rule; notices and topic events; queueing, batching and the priority lane;
the pause protocol; termination and deregistration; the error taxonomy; the
agent-visible tool surface; the log.

**One prerequisite, not bus scope:** the tool surface assumes tools can go pending
(§19). That is a tool-layer behaviour the bus consumes; it is specified here only so
the design can be written against it.

### Out of scope for v1

Sub-agents and orchestrator control tools (`appendix_subagent.md`); the user as a
bus participant; record-then-route and durable replay; session wipe; retained
("persistent") topic messages; context-vs-view projection labels; duplicate
handling; budgets and fan-in contracts.

**The boundary is delivery.** The bus's contract ends when the envelope is handed
to the receiving agent actor's queue. What happens next — building a turn,
rendering a batch into the model's context, deciding to answer, calling
`taskDone` — is the actor side's design and is not described here.

That has a consequence worth stating plainly: **a v1 actor that receives messages
and drops them is a complete bus implementation.** Every request would dangle, and
that is expected rather than a defect — the bus can be built, tested and verified
on its own, against a stub participant, without any agent-side work existing yet.
End-to-end behaviour arrives with the agent side; the rendering format is not bus
scope (§7.4).

This is a deliberate hole, not an oversight. **It is filled by a later agent-side
design task, and that task is future work** — it is recorded as an open item in
`appendix_subagent.md` (§12). Until it lands, the bus is complete on its own terms
and is verified on its own terms (§18).

---

## 2. Position in the system

**One bus per session.** The session is the unit of isolation: a bus, its
registry, its log, and the agents belonging to it. Concurrent sessions never see
each other's traffic, and teardown is a single object.

The bus is an actor. Agents send to it and receive from it; it is on the delivery
path for every message. That is a chokepoint by choice — it buys one place for
policy, authorization, error reporting and the record. It must remain strictly
send-and-return: the bus never calls into an agent synchronously.

```mermaid
flowchart TD
    O[Orchestrator agent] --> B[MessageBus]
    W[Worker agents] --> B
    S[Supervisor] --> B
    B --> O
    B --> W
    B --> S
    B --> L[(Log, ordered by id)]
```

The bus is hidden from the user. At most it is observable — its log and registry
are readable — but the user talks to the orchestrator, not to the bus.

---

## 3. Concepts

| Term | Meaning |
|---|---|
| **host** | The shell that owns the bus and registers the root. Not a participant: it allocates the root's id and role and lives for the session. |
| **Participant** | Anything registered on the bus with an id: an LLM agent (the supervisor or a worker) or a non-LLM observer. |
| **id** | Stable participant identity, allocated at registration - by the host for the root, by the supervisor service for a child - never chosen by the participant. |
| **role** | Label from a closed set (`supervisor`, `worker`, `observer`), allocated at registration, never self-declared. `supervisor` is the one privileged role. |
| **topic** | Named channel for events and notices. Not addressable for requests. |
| **envelope** | The message, §5. |
| **request / reply** | A pair. The request's `id` is the reply's `replyId`. |
| **notice** | One-way message, no reply expected, coalescable. |
| **event** | Bus- or supervisor-generated topic message describing system state. |

`supervisor` is the **one** privileged role. In a multi-agent session its holder is usually the
root agent - the participant the user talks to, the **orchestrator** - and in the sub-agent design
the same role is held by the supervisor service (`appendix_subagent.md`). "Orchestrator" names a
duty (coordination), never a second rank.

---

## 4. Addressing

A message targets **exactly one** of:

- `to: {id}` — a participant, for requests, replies and direct notices.
- `to: {topic}` — a topic, for events and notices only.

Rules:

- **Requests are point-to-point.** A request carries a `replyId` and one expected
  responder; a topic has neither. "Send a request to a topic and take the first
  answer" is not a feature, it is a different primitive, and it is not in v1.
- **Roles are labels, not addresses.** They gate the priority lane, drive display,
  and are read by the supervisor service's orphan policy. Addressing by role would
  require a uniqueness rule and an ambiguity rule, and it is excluded deliberately.
- **Ids are allocated, never chosen.** Readable by construction: `root`, `w-3`,
  `w-3-1`. The host allocates the root's and the supervisor service a child's; a parent
  may supply a cosmetic `label` that is never used for addressing.
- **`from` is stamped by the bus** from the registration record at send time. A
  sender cannot assert its own id or role — otherwise the priority lane and the
  log are both forgeable.

---

## 5. The envelope

```json
{
  "id": 1042,
  "kind": "request",
  "from": {"id": "root", "role": "supervisor"},
  "to": {"id": "w-3"},
  "replyId": null,
  "data": {"op": "task", "text": "..."}
}
```

| Field | Type | Rules |
|---|---|---|
| `id` | `ulong` | Allocated by the bus at send. **Globally monotonic within the session, and it is the log's sequence number.** |
| `kind` | enum | `request`, `reply`, `notice`, `event`. |
| `from` | `{id, role}` | Written by the bus. |
| `to` | `{id}` or `{topic}` | Exactly one. |
| `replyId` | `ulong` on replies, absent otherwise | Equals the `id` of the request being answered. One number, one namespace. |
| `data` | JSON object | Opaque to the bus. Size-capped. |

**One number, twice over.** The message id is both identity and log position, so
correlation, total ordering and replay all use the same counter, and temporal
relationships are exact rather than inferred from arrival order. If the log ever
becomes durable across a bus restart, the counter must be seeded from it. A session
switch clears the log without resetting the counter, so an id never repeats across
sessions: the counter is process-monotonic, the log is session-scoped.

**`data` is a JSON object, never a string containing JSON.** The tool schema
enforces this at the boundary, so nothing downstream has to parse prose. The bus
does not inspect it — with one exception: it authorizes replies (§6.2) and it
enforces the size cap.

**Size cap** is a single configured constant for all participants, chosen to fit a
bounded result summary. Violation is a typed `too_large` at send. Never truncate:
a half message is worse than no message, because the recipient reasons
confidently from it.
user: this should be a configurable constant so part of LlmConfig.

---

## 6. Message kinds

### 6.1 Request

Creates an outstanding replyId; from that moment the sender is in the blackout
state of §8.

- The recipient is the **only** participant allowed to reply; any other gets
  `not_permitted`.
- Refused if the recipient holds outstanding replyIds (§8), if it is unknown
  (`unknown_recipient`), or stopped (`recipient_stopped`).
- **Sending a request ends the sender's turn.** The reply wakes it later as a new
  turn. A batch of requests in one turn is one wait (see wake policy, §7.5).

### 6.2 Reply

Closes the `replyId`. Free-form `data`, with the convention that failure is
expressed inside it:

```json
{"error": {"code": "cannot_complete", "message": "artefact missing"}}
```

One reply tool, not two: success and failure are a payload field, not a tool
choice. Two tools would make failure a selection decision, which models get wrong,
and double the ways to express one act.

- The bus validates that the sender is the expected responder for that `replyId`
  and that the replyId is open. That is the whole extent of its interest in `data`.
- Replies are never coalesced, never reordered relative to their request.
- After a reply arrives, if the requester still holds other outstanding replyIds it
  remains in the blackout state until all are resolved.

### 6.3 Notice

One-way, no replyId, no state change. Queued like everything else, but:

- Nothing is dropped and nothing is coalesced in v1 (§7.6); batch delivery already
  keeps a burst from becoming ten turns.
- Self-delivery is off: an agent that publishes to a topic it subscribes to does
  not receive its own message. Otherwise a single publish can self-wake forever.

### 6.4 Event

Bus- or supervisor-generated, always to a topic: `agent_exited`, `agent_failed`,
`orphaned`, `system_paused`, `system_resumed`. No replyId. Events are how lifecycle
becomes observable without polling, and they are exempt from the request rules —
they are not requests and cannot deadlock anything.

Delivered to a topic with **zero subscribers**: accepted and recorded, then
discarded. Explicitly not an error — lifecycle events routinely go nowhere.

---

## 7. Queueing and delivery

### 7.1 Push, not poll

There is no "read my mailbox" tool. The bus pushes; the receiving actor collects.
Polling would make the model responsible for scheduling, and it would spend a turn
to discover there was nothing to read.

### 7.2 Where the queue lives: in the ActorAgent

The pending queue belongs to the **receiving ActorAgent** — not to the bus, and not
to the `Agent`. The bus hands each accepted envelope to the participant's endpoint
as soon as one is attached; the ActorAgent appends it to its own pending list.

When that list first becomes non-empty the actor sends **itself a run message**.
Because a self-send goes to the back of the actor's mailbox, every bus message
already in flight is handled — and appended — before the run message is reached.
That is the batch, assembled with no drain primitive and no bus-side queue.

- The run trigger is **idempotent**: messages arriving while a run is still pending
  are appended, but send no further trigger. Without that guard a burst of five
  messages would queue five runs.
- At turn start the actor drains the whole list, compresses it into one message, and
  hands it to the `Agent` in a single call. Before that call the items are the
  actor's; after it they are chat history.
- The `Agent` is untouched by any of this: it receives a message the way it receives
  a user message. The pending list, the trigger and the drain are shell concerns.

The bus keeps exactly one thing of its own: an **attachment buffer** for
participants that are registered but not yet attached (still bootstrapping). Those
envelopes have no endpoint to go to, so they wait and are handed over on attach.
That window is the start path's, and it is the only queue the bus has.

```mermaid
flowchart TD
    M[Envelope accepted by bus] --> A{Participant attached?}
    A -- no --> H[Attachment buffer]
    H -- attach --> E[Endpoint: ActorAgent]
    A -- yes --> E
    E --> L[Append to pending list]
    L --> T{Run already pending?}
    T -- yes --> L
    T -- no --> R[Self-send run, back of mailbox]
    R --> D[Turn start: drain the list into the Agent]
```

### 7.3 Delivery outcomes

Rows are evaluated in order; the first match wins. **Waiting** and **busy** (§9)
are independent conditions and a participant can satisfy both at once.

| Condition | Requests to it | Notices / events | Replies to it |
|---|---|---|---|
| not yet attached (`starting`) | attachment buffer | attachment buffer | attachment buffer |
| `stopping` / `stopped` / `failed` | `recipient_stopped` | dropped | `recipient_stopped` |
| paused | delivered, no run starts | delivered, no run starts | delivered, no run starts |
| waiting — holds an outstanding replyId | **refused** (`would_deadlock`) | delivered | delivered |
| otherwise | delivered; starts a run if idle | delivered; starts a run if idle | delivered; starts a run if idle |

"Delivered" means handed to the endpoint and appended to its pending list. In no
row does the bus hold a message for a live participant.

### 7.4 Batch delivery

Whatever reached the participant before its turn started arrives as **one batch**:
the actor's whole pending list, in arrival order, each item individually
attributable. A batch item carries at least

- `id`, `kind`, `from {id, role}`,
- `data`,
- for replies: the `replyId` **and the original request text**.

That last requirement is not cosmetic: without the request text, an agent that
fanned out cannot tell which child answered what, and after a compression it
cannot even tell what it asked. It is also the reason the id must be printed
prominently — the agent needs it to reply.

How the drained list becomes a prompt — the wrapper object, the ordering inside the
context — is the actor side's design and out of scope here (§1).

### 7.5 Wake policy

One turn per reply is wasteful for fan-out; one turn for all replies is wrong for
chatty peers. `msgbus_ask` therefore carries a wake policy:

- `wake: "all"` (default) — wake when every request from this batch has been
  answered. One synthesis turn, cheaper, coherent.
- `wake: "any"` — wake on the first reply; the rest stay pending.

In both cases the blackout rule of §8 applies until **all** outstanding replyIds
are resolved, not just the ones being waited for.

### 7.6 Queues: unbounded in v1

The actor's pending list, every endpoint mailbox and the bus's attachment buffer are
all **unbounded**. A turn drains its list fully. Nothing is dropped, nothing is
coalesced, and nothing is refused for lack of room.

That is a deliberate deferral, not an oversight: at the traffic these sessions
actually generate, an overflow policy is machinery in search of a problem, and a
wrong one is worse than none.

Two things to know about the deferral:

- The failure mode to watch is **unpause with a backlog**: messages that piled up
  while the system was paused arrive as one very large turn. The cheap answer, when
  it is needed, is a per-turn cap in the actor — the rest stay pending — not a
  bounded queue.
- `coalescing` and the `queue_full` error code are reserved for that future policy.
  Neither is part of v1.

### 7.7 Priority lane

`from.role` of `supervisor` may inject at the batch boundary of a **running**
participant: such a message becomes visible to the next model request of the current
turn instead of waiting for the next turn.

Mechanically this is the actor's decision, not the bus's: the bus stamps `from`, so
the ActorAgent can recognise a supervisor message in its pending list at its batch
boundary and pull it forward. Everything else stays pending until the turn ends.

- The rule is role-based, never content-based. The bus cannot judge urgency, and a
  sender that could label its own urgency could also abuse it.
- Replies do **not** bypass: a pending reply is not an emergency.
- A participant may not inject into a turn it is itself waiting on (§8).

---

## 8. Request/reply lifecycle and the deadlock rule

Failure mode: A waits on B while B waits on A. Nothing runs, nothing fails, nothing
reports.

**Rule:** a request `X -> Y` is refused with `would_deadlock` if `Y` holds at least
one outstanding replyId.

Why it is sufficient at any length:

- In a cycle every participant has sent a request before it receives one, so from
  its own send onward it holds an outstanding replyId. The edge that closes the
  cycle therefore always arrives at a holder and is refused. No reachability
  analysis, no graph walk.
- The test is on the **outstanding set**, not on the modelled `waiting` state, so
  there is no window: an agent is protected from the moment its requests are
  registered, even before its turn ends, and again after a partial reply while it
  is running.

Accepted costs, all deliberate:

- **No pipelining.** Sending a request ends the turn; the agent cannot do other
  work while it waits.
- **Blackout.** A holder is unreachable for requests, including from agents
  unrelated to its wait. That is what makes "waiting" well-defined and the rule
  provable.
- **The supervisor service never issues requests** — fire and report only. That is a
  constraint on the service, not on the role: it is what keeps the service continuously
  addressable. A supervisor-role *agent* (the root) does issue requests — that is its job.

Resolution paths — every replyId ends in exactly one:

| Trigger | Result |
|---|---|
| Reply arrives | closed; requester wakes per wake policy |
| Requester terminates | reply is refused `recipient_stopped` to the responder |
| Responder terminates, or fails to boot | `recipient_stopped` to each requester (§12) |
| Anything else | nothing — the graph is still progressing |

**Assumption: every request is answered.** That table is exhaustive only if an
agent always disposes of the requests it is handed. A *live* agent that abandons
one leaves its replyId outstanding for ever: the requester stays in blackout and
can never be asked anything again, and the wedge check (§9) reports the system as
stuck. No path in this document resolves it.

v1 breaks the assumption on purpose — the receiving actor drops what it is given,
so every request dangles, and that is expected. Once the agent side exists, either
the obligation is made structural there (the turn cannot end holding an unanswered
request) or this table gains a fourth row, `recipient_abandoned`. Which of the two
is decided in `appendix_subagent.md` §12.

There is no time-based expiry. Inference latency makes any fixed deadline wrong,
and a slow model is not a failure.

---

## 9. Liveness without clocks

The bus derives every participant state it needs from the traffic it already sees.
Two of them matter here and they are independent:

- **waiting** — the participant has an *outgoing* request it has no answer to yet.
  This is what refuses incoming requests (§8).
- **busy** — the participant has an *incoming* request it has not answered yet.
  The bus sees the request go in and the reply come out; between the two the
  participant is busy. Nothing is reported by the actor and nothing can be
  misreported.

A participant can be both at once — answering one request while waiting on another
— and that overlap is what makes the blackout rule do real work.

> **Wedge condition:** no pause in progress, no participant busy or running, at
> least one replyId outstanding.

Every holder is then waiting on a holder, which §8 forbids, so reaching this state
means a reply was never sent, or a responder died without deregistering. Both are
reportable as structural errors. A slow inference call is never one of them.

It also gives the abandonment case (§8) a detector for free: a turn that ends
without answering leaves the participant **busy forever**, so the wedge condition
fires instead of the hole staying invisible.

Time appears in the design in exactly one place, and as a request rather than a
verdict: `msgbus_wake(after, note)` schedules a self-message, the agent-level
escape hatch for patience. The call returns a `timerId`, and the delivery repeats
that id together with the `note`, so an agent holding several timers can tell which
one fired — the same attribution argument as replyIds. Timers cannot be cancelled
in v1; a stale one is recognisable by its id and ignorable. Nothing in the bus
turns elapsed time into a failure: no request expires, no agent is failed for being
slow.

---

## 10. Pause protocol

Pause is the system-wide halt, the same operation as the Stop control in the UI.
It exists so that nothing burns tokens and nothing races ahead while the user is
away, thinking, or reading.

**Pause is a message, not a flag.** `msgbus_pause_all()` is a bus operation:

1. The bus marks the registry *sweep in progress*.
2. It sends every registered agent an actor-level pause message — a system-level
   message, distinct from bus traffic, which the actor processes while its run is
   in flight.
3. Each agent acks when it has actually stopped.
4. When the last ack lands, the bus publishes `system_paused` and ends the
   barrier. The pause itself stays in force: the members remain paused (and are
   reported so) until `msgbus_resume_all()` releases them.

Because registration is visible while the pause is live - during the barrier and
after it - any agent created then receives the pause message too: no window in
which a new agent keeps running unobserved.

**Pause is strong: it halts mid-flight inference.** The in-flight model request is
cancelled through the agent's existing turn-interrupt path. Consequences:

- The partial assistant message is discarded, not appended. The transcript stays
  consistent at the last completed batch.
- Tool calls that already executed stay executed — a tool call's effect is atomic
  and is not rolled back.
- On resume the agent starts a fresh turn, draining whatever queued while paused.

**Rules:**

- **Pause never blocks the actor's system-message handling.** A paused agent must
  still be killable; the case where you most want to kill an agent is the case
  where it is paused and misbehaving.
- **The caller does not block on the acks.** `msgbus_pause_all()` returns
  immediately with the number of agents addressed; `system_paused` wakes the
  caller when the barrier completes. Blocking a turn on the slowest in-flight
  inference would leave the orchestrator unable to answer anything.
- **The caller is exempt.** The supervisor that paused the system - usually the root,
  the orchestrator - is not paused by it, or the system could never resume.
- **The bus is never paused.** It delivers the pause; it is not subject to it.
- **Control operations are role-gated.** `msgbus_pause_all` from a worker returns
  `not_permitted`.
- **Resume releases the hold**, `msgbus_resume_all()`: the bus publishes
  `system_resumed` once and wakes every member it told to stop (`busResume`); each
  ActorAgent starts a fresh turn only if its pending list is non-empty — the bus never
  knows how much is waiting, and does not need to. Unpausing N agents at once starts
  N turns at once; that is the supervisor's cost to meter, not a bus decision.
- Pausing while holding outstanding replyIds stalls those requesters. Allowed, and
  it is the pauser's stall to own.

---

## 11. Topics

| Kind | Publisher | Subscribers | Notes |
|---|---|---|---|
| **owned** | its creator only | anyone may subscribe | Removed when its owner terminates; only the owner publishes. |
| **shared** | anyone | anyone | Removed when it has no subscribers and its creator has terminated. |

- **Creation is explicit and idempotent.** `msgbus_create_topic(name, shared)`.
  Creating a name that already exists succeeds and returns the existing
  descriptor (kind, owner): two agents racing to create the same coordination
  topic is normal and must not be an error. The creator is recorded in the log.
- **Ownership follows creation.** A `shared` topic has no owner and anyone may
  publish to it; an `owned` topic belongs to its creator, and only the owner may
  publish to it (`not_permitted` otherwise).
- **First creator wins.** Ownership attaches at creation and never moves. If an
  agent creates a name the orchestrator meant to own, that agent is the owner; the
  bus does not arbitrate. Creating first is the orchestrator's problem, not a bus
  rule.
- **Agents never set `kind` or `from`.** Both are written by the bus at delivery;
  everything an agent sends lives under `data`. Provenance is structural rather
  than a policy the bus polices — an agent cannot forge an `event` because it
  cannot address the envelope at all.
- **Subscriptions are granted, not claimed.** A parent grants topics at spawn; an
  agent cannot subscribe itself. It may `msgbus_unsubscribe(topic)` — dropping a
  capability is always safe, acquiring one is not.
- **Removal.** An owned topic is removed when its owner terminates: nobody else can
  publish to it, so a channel that can never speak again is not a channel. A shared
  topic is removed when it has **no subscribers and its creator has terminated** —
  the creator's death starts the countdown, the last subscriber ends it. Removal
  emits `topic_removed` to whatever subscribers remain, so a channel that goes quiet
  says why. Both conditions are re-evaluated on each event (last unsubscribe,
  creator exit), which is enough; there is no timer and no sweep.
  A shared topic created by the supervisor service therefore lives for the session, since
  the service never terminates, while agent-created ones are ephemeral — which is
  exactly the intended difference between infrastructure and a working channel.
- **Publishing to a topic that no longer exists** is `unknown_topic` — the useful
  reading of "nobody is listening", and better than silence.
- **An owner does not subscribe to its own topic**; self-delivery is off, so the
  subscription would be a no-op. Deletion and transfer are out of v1.
- **Discovery is the whole namespace.** `msgbus_topics()` lists every topic with
  kind, owner and subscriber count, so an agent can find a channel to join or to
  publish to. Names are data, never instructions: a topic name is a string some
  other agent chose, and nothing in the bus treats it as anything else.
- Publishing to a topic with no subscribers is accepted and discarded (§6.4);
  only a removed topic is `unknown_topic`.
- No self-delivery (§6.3).
- A session-wide topic cap, so a publication loop cannot grow the namespace without
  bound. Creation is the only growth point — publishing to a topic that does not
  exist is `unknown_topic` — so `too_many_topics` lands on the **creator**, and on a
  subscription grant that would have to create a topic.

---

## 12. Termination and deregistration

**The bus must be told about every termination.** Deregistration is an obligation,
not an optimisation. On it, the bus:

1. refuses new sends to the id (`recipient_stopped`),
2. resolves every outstanding replyId involving that participant — requests it
   sent get an error to their responders, requests it received get an error to
   their requesters,
3. removes its owned topics, emitting `topic_removed` to their subscribers,
4. emits `agent_exited` on the `agents` topic.

**How the bus learns of a death: it watches the actors it registers.** On
registration the bus takes a monitor on the participant's actor and keeps the
`actorId -> participant` mapping, so an abrupt death arrives as a `DownMsg` and is
resolved without anyone having to remember to report it. The graceful path stays
explicit: an agent that is stopping on purpose calls `deregister(id, reason)`
first, because only it knows why. Deregistration is idempotent and the first call
wins — when the monitor then fires, there is nothing left to do.

Note the two audiences: `agent_exited` is lifecycle information for whoever
cares — usually the parent — while the per-replyId errors go to **each** requester,
which need not be the parent. A requester must never depend on the parent to learn
that its work will never arrive.

---

## 13. Error taxonomy

Every refusal is typed, and every one is something the sender can act on. A single
"send failed" teaches nothing.

| Code | Trigger | Where it lands |
|---|---|---|
| `unknown_recipient` | id not registered | send tool result |
| `recipient_stopped` | recipient stopping/stopped/failed | send tool result; replyId resolution |
| `not_permitted` | reply to a replyId you do not own; control op by a non-privileged role | tool result |
| `would_deadlock` | target holds outstanding replyIds | tool result |
| `too_large` | `data` over the cap | tool result |
| `unknown_topic` | publish to a topic that no longer exists | tool result |
| `too_many_topics` | session topic cap reached on a publish | tool result |

`duplicate` (a second reply to a closed replyId) is **parked**: v1 does not define
it and does not handle it.

---

## 14. Agent-visible tool surface

The bus exposes eight tools to agents, plus two control operations for the
orchestrator. Everything else in the orchestrator's kit (spawn, kill, await) is
sub-agent scope.

**All ten may go pending** (§19): a call is accepted, the turn suspends, and the
result — the id, the kind/owner, or a typed refusal — arrives with the batch when
everything else in it has resolved. Nothing about the descriptions changes; the
model sees the same text one batch later.

| Tool | Effect |
|---|---|
| `msgbus_send(agentId, data)` | notice to one agent; returns `id`; the turn continues |
| `msgbus_publish(topic, data)` | notice to a topic's subscribers; returns `id` |
| `msgbus_ask(agentId, data, wake)` | request; returns `id`; **the turn ends** |
| `msgbus_reply(id, data)` | closes the request `id` |
| `msgbus_create_topic(topic, shared)` | create if absent; returns kind and owner |
| `msgbus_unsubscribe(topic)` | drop one of your own subscriptions |
| `msgbus_topics()` | every topic: name, kind, owner, subscriber count |
| `msgbus_wake(after, note)` | schedule a self-message; returns `timerId` |
| `msgbus_pause_all()` | system halt; non-blocking; `system_paused` follows |
| `msgbus_resume_all()` | inverse |

**There is no subscribe tool.** Subscription is granted the way roles and tools
are granted: declared at registration — in the spawn spec for a sub-agent, in
configuration for the root agent, held for the agent's lifetime. Who a child may
hear from is the parent's decision, not the child's, and the bus does not have to
police that because the child has no way to ask. `msgbus_unsubscribe` exists
because dropping a capability is always safe — the asymmetry is the point.

**Publish is separate from send** even though both produce a `notice`, because the
namespaces differ and the failure modes are opposite: an unknown agent id is an
error, an unknown topic is a topic that is about to exist. A single polymorphic
`to` parameter would let a typo'd id silently become a topic, or a typo'd topic
silently become a failed send.

The `send`/`ask` distinction must be unmistakable in the tool descriptions — it is
the agent's only lever on the protocol, and a model that mistakes one for the other
either stalls a turn or fails to wait for an answer it asked for.

---

## 15. The log and observability

- Every accepted envelope is appended, ordered by `id`. The log is the sequence —
  no separate timestamp ordering.
- Refused sends are recorded too, with their error code: a bus that only logs
  success cannot explain a stuck system.
- The log outlives context compression. Agent history is lossy, the log is not,
  which makes it the natural place to re-materialize "what am I waiting for" after
  a compression — a query, not a mechanism.
- Bus state is queryable: participants, topics, outstanding replyIds, attachment
  buffer depth, sweep status and per-participant **delivery** counts. What the
  ActorAgent holds is deliberately not reported: the bus does not own that queue and
  must not pretend to.

---

## 16. Deferred

Record-then-route and durable replay (sqlite); session wipe; retained topic
messages for late subscribers; context-vs-view projection labels; duplicate
handling; budgets; the user as a participant; the sub-agent control plane.

Each of these is a change that v1 should not preclude, not a thing to leave
half-built.

---

## 17. Open questions

- **Wake-policy defaults.** `all` is assumed to be the common case; if peers turn
  out to be chattier than expected, the default may need to live per role.
- **Log growth.** Unbounded for a session is fine at current scale; the retention
  rule needs deciding before the log becomes durable.
- **Timer granularity and clock source.** One wheel, monotonic source; it is the
  only place time enters the system.

---

## 18. Test list

Deterministic and self-contained: the bus is tested **in isolation**, against a
stub participant that receives and drops whatever it is given, asserting on the
log, the registry and the attachment buffer. No live model, no agent side — which is
what the delivery boundary of §1 buys, and the reason this list can be written
before any actor work exists. Turn-level behaviour (run triggers, batching, draining)
belongs to the actor design and is not tested here.

| Scenario | Expected |
|---|---|
| Send to unknown id | `unknown_recipient`, sender's turn continues |
| Request while target holds a replyId | `would_deadlock` |
| Nested chain closing on the first sender | `would_deadlock` at the closing edge |
| Reply from a non-owner of the replyId | `not_permitted` |
| Terminate with requests in the attachment buffer | each requester gets `recipient_stopped` |
| Terminate with an owned topic | topic removed, `topic_removed` emitted |
| Terminate leaving a shared topic empty | topic removed once the creator is gone too |
| Notice flood | every message delivered, in order; no coalescing, no drops |
| Messages accepted while paused | delivered to the endpoint, no bus-side hold |
| Registered but not yet attached | buffered, then handed over in order on attach |
| Oversized `data` | `too_large`, nothing sent |
| Publish to own subscription | no self-delivery |
| Pause sweep with an unresponsive participant | the sweep reports it; the caller is not blocked |
| Pause and resume | `system_paused` once per completed barrier, `system_resumed` once per release, one `busResume` per member |
| Outstanding replyId, nobody busy | wedge condition reported |
| Request answered | participant stops counting as busy |
| Compressed agent re-asks | log query returns what it waits for |
| Publish to an owned topic by a non-owner | `not_permitted` |
| Agent attempts to set `kind` or `from` | ignored; the bus stamps both |
| Publish to a topic that was never created | `unknown_topic` |
| Creating a topic at the cap | `too_many_topics` |

Every row above is bus-level and can be tested against a stub participant. The
async-tool rules of §19 are verified in the tool and agent layers; no row here
depends on them.

---

## 19. Async tool execution — the contract the tool surface relies on

Status: **prerequisite, and not bus-specific.** The bus happens to be the first
consumer, but every rule here applies to any tool that has to wait for another
actor. It is in this document because the ten `msgbus_*` tools are unimplementable
without it, and because the design revision consumes it.

### 19.1 Why the tool layer has to change, not the bus

A tool call must produce a value *now*: the tool loop is synchronous and a model
request is built from the results. A bus call is a message to another actor whose
answer arrives in a mailbox. Blocking the agent's thread to wait for that answer is
not an option, because that thread is also the one that must process the reply —
and the stop command. So the wait must stop being a wait: **the turn suspends and
the actor goes back to its mailbox.**

This is why the bus never needs a synchronous client: no promise, no timeout on a
round trip, no waiting caller. It stays an actor — it receives a request and replies
to the requesting actor's address.

### 19.2 Three outcomes of a tool call

- **done** — a final result, exactly as today.
- **pending** — the call has been accepted and will be answered later; it carries a
  **call id**.
- **refused** — not a fourth outcome: a refusal is `done` with a failure result.

### 19.3 Identity

- The **call id** is allocated by the agent's tool context, monotonically and
  **never reused for the lifetime of the agent** — not by the tool, not by the peer.
- **Never-reused is correctness, not diagnostics.** A reply for a reused id would
  fill a new slot with an old result, silently. The pending table rejects ids it has
  never seen; only monotonicity prevents reuse.
- The counter and the pending table live in the **same** object, and that object
  outlives every call it dispatches.

### 19.4 Resolution: four paths, one completion

A pending call is resolved by exactly one of:

1. **the reply** — the answer, delivered to the requesting agent's address;
2. **a refusal** — delivered on the same path as a reply, as a failure result;
3. **stop** — `stopTurn` resolves every still-pending call with a synthetic failure
   ("the tool call never finished; try again later");
4. **the callee's death** — the agent observes the callee going down and resolves
   every pending call addressed to it with a synthetic failure.

**Pause resolves nothing.** The calls are legitimately in flight; a paused agent
resumes and the batch completes when its answers arrive.

There is **no timeout**. A call is bounded because one of the four paths always
fires, not because time passes. Path 4 is the one that makes that true; without it,
an infinite wait is a permanent hang.

Resolution always arrives **as a message to the agent**. Whatever receives a peer's
answer — a continuation, a callback, a reply handler — only repackages it and sends
it; nothing is applied out of band, so every state change happens in the agent's
normal message handling.

### 19.5 The batch completes in one place

- Results are collected **by dispatch ordinal**, not by arrival order.
- Nothing is written to the transcript on arrival. When every slot is filled, all
  results are appended **in call order**, and only then does the turn resume.
- A batch containing no pending calls completes inline, exactly as today — the
  condition is "every slot filled", not "nothing is pending".
- Abort (path 3) and completion go through the **same** function: it fills the
  remaining slots and completes. One place decides "resume or finish", which is also
  where a completion tool is honoured (see 19.7).

### 19.6 What the transcript may contain

`ToolMessage` and its `ToolResponse` are added **together**. A batch in progress has
no representation in the chat, so no reader ever sees an unpaired tool call — not
compression, not indexing, not persistence, not a reload after a crash.

The UI still needs to show that work started: that is a **view-only event**, not a
chat message.

While a batch is pending the turn is **not finished**: no turn terminal is
published, and user input queues exactly as it does while the agent is running.

### 19.7 The completion tool in a pending batch

If a batch contains a completion tool, the batch completes first and the completion
takes effect after; no further model request is built. Checking the completion flag
when the tool runs would end the turn while other slots were still empty.

### 19.8 When a tool may go pending

Only when the caller can accept it — i.e. inside a running turn, where an agent is
waiting for the batch. A tool invoked anywhere else (a one-shot execution, the MCP
server, a test harness) must return `done` with a refusal instead of an id nobody
will resolve.

### 19.9 What the model sees

**Nothing changes.** Same tool names, same descriptions, same result text; the
result simply arrives one batch later. The ten `msgbus_*` tools therefore keep their
wording — `msgbus_send` still "returns the id", it just does so when the batch
completes.

### 19.10 Consequences for this bus

- No `MessageBusClient` that waits; the client becomes a message builder.
- Every `msgbus_*` tool may go pending, and refusals (`unknown_recipient`,
  `would_deadlock`, `too_large`, …) arrive through the same path as an answer.
- The bus's own liveness rules are unaffected: it still refuses, resolves and
  reports as specified in §8, §9 and §12. The difference is only where the result
  surfaces.
