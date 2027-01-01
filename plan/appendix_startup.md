# Appendix: startup completion timeout of the interactive actor entry

Status: problem report. Explains the two error lines that appear in the Activity
tab shortly after every interactive `llmfun` start:

    actor entry did not receive typed AgentDone before completion timeout
    actor entry reached actor-system/pool teardown without a confirmed owner
    shutdown; preserving actor-owned backend state

They are not a startup failure and not a shutdown-handshake defect: the
interactive entry applies a 30-second deadline to the whole interactive
lifetime.

---

## 1. Symptom

Every interactive start shows both lines in the TUI Activity tab (the log stream
captured by `TuiLogger`). They normally carry the same timestamp and are
followed by nothing from the entry itself. The second line is the first one's
consequence, not an independent problem.

---

## 2. Where the two lines come from

- Line 1: `awaitAgentDone` in `source/llm/app_agent/actor_entry.d` —
  `logger.error("actor entry did not receive typed AgentDone before completion
  timeout")` at :66, followed by `return 1` at :67.
- Line 2: the `scope (exit)` of `appMainActor` in the same file —
  `logger.error("actor entry reached actor-system/pool teardown without a
  confirmed owner shutdown; ...")` at :101-102, logged when
  `backendsFinalized` is false while `ownerMayBeLive` is true.

---

## 3. Root cause

1. `appMain` (`source/llm/app_agent/package.d:1845-1855`) dispatches a normal
   (no prompt) invocation to `appMainActor`.
2. `appMainActor` (`actor_entry.d:80-114`) creates `sup = scopedActor`,
   the worker pool and the system, then spawns the shell
   `AppAgentActor(uconf, conf, &sys, sup.address())`, sets
   `ownerMayBeLive = true` (:107), sends `dynSend(shell, "start")` (:108) and
   immediately does `return awaitAgentDone(sup, backendsFinalized);` (:109) —
   with no explicit timeout.
3. `awaitAgentDone` (`actor_entry.d:40`) has the default
   `Duration timeout = 30.dur!"seconds"` and waits with
   `root.receiveTimeout(timeout, (AgentDone ad) { ... })` (:44). On deadline
   expiry it logs line 1 and returns 1.
4. In production the awaited `AgentDone` is sent only at the end of the
   application: `AppAgentActor.complete(ShutdownResult)` (`package.d:1785-1796`)
   does `dynSend(supervisor, "agentDone", AgentDone(result.exitCode, result));`
   at :1794; `complete` is invoked from `ShutdownSupervisor.progress()`
   (`shutdown_supervisor.d:373-417`, call at :413) after the shutdown barriers
   resolve. The shutdown begins in `startExit` (`package.d:1829-1842`, supervisor
   `begin` at :1837), reached from `uiTerminated` (:1636) or a failure path.
   Nothing sends `AgentDone` during a healthy interactive session.

So the 30 s clock starts at launch, while the only valid completion normally
arrives minutes or hours later, when the user quits. `receiveTimeout` stashes
non-matching messages and does not reset its timer, so no other message can keep
the wait alive: the expiry is deterministic, roughly 30 s after `appMainActor`
begins to wait.

---

## 4. Evidence from a real run

`/workarea/ui-20261222-111501.log`:

- 11:13:40.952 — first startup line (RAG database open, skill discovery)
- 11:14:08.157 — both error lines
- 11:14:19.315 — further activity (embedder / add chunk), consistent with pool
  work draining in `pool.finish(true)`

11:14:08.157 minus 30 s is 11:13:38.157: the deadline began just before the
first startup log, exactly as `appMainActor` calls `awaitAgentDone` right after
`dynSend(shell, "start")`. A session that ends in under 30 s receives the real
`AgentDone` in time and prints neither line, which is why the warnings "always"
show up for normal (longer) interactive sessions.

---

## 5. What the timeout does to the process

When `awaitAgentDone` expires, `appMainActor` unwinds and both `scope (exit)`
blocks run (in reverse declaration order):

1. `actor_entry.d:97-103`: `shouldDeinitProcessBackend(false, true)` (:74-76) is
   false, so `deinitLlmfunLocalModel()` is skipped and the `else if
   (!backendsFinalized)` branch logs line 2 — "preserving actor-owned backend
   state". This is the intended behavior of the flag logic given the timeout's
   false answer.
2. `actor_entry.d:85-88`: `sys.shutdown(); pool.finish(true);` tears down the
   actor system (the TUI is a `Config.detached` actor, so its thread is stopped
   and joined) and drains the pool. The pool drain is why log lines can still
   appear after the two errors (as at 11:14:19 in the log).

`appMainActor` then returns 1, so the whole interactive application is torn down
about 30 s after it starts. The Activity-tab errors are the visible trace of
that teardown.

---

## 6. Why the tests do not catch it

- `awaitAgentDone`'s unit tests (`actor_entry.d:116` onward) either deliver an
  `AgentDone` or pass an explicit tiny timeout (the missing-completion test at
  :206-214 uses `5.dur!"msecs"`), so they exercise the timeout logic without
  the production default.
- `appMainActor` itself has no test: grep shows only its definition
  (`actor_entry.d:80`) and the `appMain` dispatch (`package.d:1853-1854`).
- `entrypoint_tests.d:198` calls `awaitAgentDone` directly with a real
  completion, not through the interactive entry.

The 30 s default stays invisible to the suite because every test supplies its
own completion or its own timeout.

---

## 7. Fix direction

The deadline must not cover the interactive session's lifetime.

- Wait without a deadline for the interactive completion: `root.receive((AgentDone
  ad) { ... })` (`receive` uses `Duration.max`), or give `awaitAgentDone` an
  explicit no-timeout value for the interactive entry.
- Or keep a bounded completion budget but start it only after a shutdown has
  been initiated (after `startExit` / `uiTerminated`). The one-shot entry is
  already shaped that way: `awaitAgentStopped` (`actor_one_shot.d:256-276`) runs
  after the turn and bounds only the shutdown handshake
  (`OneShotShutdownBudget = 120.dur!"seconds"`, :45).

Either shape needs a test that drives the interactive wait beyond its previous
deadline without a completion.

---

## 8. What is not the cause

- There is no shutdown-handshake bug: `ShutdownResult.backendFinalized` /
  `hostFinalizedBackend` and `ShutdownCleanupKind` are read correctly.
- `backendsFinalized == false` and `ownerMayBeLive == true` at the teardown
  scope exit is the honest state after a timed-out wait, not a second defect.

---

## References

- `source/llm/app_agent/actor_entry.d`: :40 `awaitAgentDone` default timeout,
  :44 `receiveTimeout`, :66-67 timeout log/return, :74-76
  `shouldDeinitProcessBackend`, :85-88 sys/pool scope exit, :97-103 backend
  scope exit (line 2 at :101-102), :106-109 spawn / `ownerMayBeLive` /
  `dynSend("start")` / `awaitAgentDone`, :206-214 timeout unit test
- `source/llm/app_agent/package.d`: :1636 `uiTerminated`, :1785-1796
  `complete` (`dynSend(..., "agentDone", AgentDone(...))` at :1794), :1829-1842
  `startExit`, :1845-1855 `appMain` dispatch
- `source/llm/app_agent/shutdown_supervisor.d`: :373-417 `progress`,
  :413 `host.complete(result)`
- `source/llm/app_agent/actor_one_shot.d`: :45 `OneShotShutdownBudget`,
  :256-276 `awaitAgentStopped`
- `/workarea/ui-20261222-111501.log`: startup lines 11:13:40.952, errors
  11:14:08.157, post-timeout activity 11:14:19.315
