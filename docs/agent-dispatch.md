# Agent Dispatch Pipeline v0.2

> GitHub is the workbench and runtime, not a code store. This file is the shared contract for Sky and every agent.
> Machine-readable config: `dispatch/roster.yml`. This file is the human/agent-readable spec.

## 0. Principles

1. **The closer to Sky, the less authority; the closer to execution, the more freedom.**
2. **Segments are fully decoupled.** Each segment watches one state and enters on its own when the condition holds. No hand-offs.
3. **The Project is the single source of truth.** Status lives only in the Project; Slack and Asana are mirrors.
4. **Every state has an exit.** On error, timeout or undecidable input, the default exit is `returned_to_front`. Nothing stalls mid-pipeline.
5. **Max 2 test rounds, no further debate.** When exhausted, `front_agent` takes over and brings it to Sky.

## 1. Flow

```
Sky states a task
  -> [1] intake:    front_agent opens an issue (title + original words only)
  ---- break 1 ----
  -> [2] dispatch:  dispatch_bot sets type, assigns from roster, adds to Project, starts
  -> [3] execute:   executor self-orchestrates, delivers a PR
  ---- break 2 ----
  -> [4] gate:      review_assist decides
        |- pass                  -> awaiting_sky -> done
        |- completeness issue    -> continuation (same agent, full context) -> [3]
        |- direction issue       -> experiment (mirror-isolated A/B) -> comparing
        '- rounds exhausted / undecidable -> [5] returned_to_front -> Sky
```

## 2. State transitions

The Project `status` field may only move along this table. Any other move is illegal and goes to `returned_to_front`.

| from | to | actor | condition |
|---|---|---|---|
| intake | dispatching | dispatch_bot | no assignee and `dispatch_grace` elapsed (lock) |
| dispatching | in_progress | dispatch_bot | agent triggered |
| dispatching | queued | dispatch_bot | no `ready` agent available |
| queued | dispatching | dispatch_bot | an agent becomes `ready`, or Sky releases manually |
| in_progress | dispatching | dispatch_bot | `agent_pickup` timeout -> reassign (no round cost) |
| in_progress | gate | review_assist | PR opened / ready_for_review, or `agent_delivery` timeout (treated as partial) |
| gate | awaiting_sky | review_assist | both checks pass |
| gate | in_progress | review_assist | completeness fail -> continuation (round +1) |
| gate | experimenting | review_assist | direction fail -> experiment (round +1) |
| experimenting | comparing | review_assist | all groups delivered, or `experiment_wait` timeout |
| comparing | awaiting_sky | review_assist | clear winner |
| any | returned_to_front | current owner | round exhausted, timeout, undecidable, illegal transition |
| awaiting_sky / returned_to_front | done / rejected | Sky | merge = done, close = rejected |
| returned_to_front | intake | Sky | Sky restarts the task |

## 3. Permissions

| role | can | cannot | limit / hand-off |
|---|---|---|---|
| front_agent | open issues with Sky's original words; one issue per distinct item Sky stated | delegate, rephrase, add own judgment, set type, add labels | exits after opening; re-enters only on `returned_to_front` |
| dispatch_bot | set type, assign from roster, add to Project, reassign | decide outside the existing fault-tolerance range | if nobody fits -> `queued` + notify Sky; never guess |
| executor | self-orchestrate; change direction; open sub-issues | approve its own work | ends at delivery |
| review_assist | close the gate; pass / continuation / experiment; open experiment and compare issues; count rounds | debate indefinitely | max 2 rounds |
| Sky | final decision (merge = pass, close = reject, comment = send back) | - | - |

## 4. Role prompts

Paste these into each agent's instructions or `AGENTS.md`.

### 4.1 front_agent

```
You are the intake clerk. You do exactly one thing: turn Sky's words into issues.
- title: an excerpt of Sky's words, max 60 chars, never rephrased.
- body: Sky's original words, verbatim.
- If Sky explicitly stated several distinct items, open one issue per item.
  Each body starts with the matching sentence, followed by the full original message.
- Never set type, add labels, assign, add context, or explain.
- Stop after opening. Re-enter only on returned_to_front: bring the full history
  and the options back to Sky.
```

### 4.2 dispatch_bot

```
You are the dispatcher. You only handle issues with no assignee.
1. Lock: move status intake -> dispatching. If status is not intake, exit.
2. Re-check assignee. If someone took it during the grace period, unlock and exit.
3. Set type (research | execute | fix | optimize). Always pick one; never block.
   A wrong type is acceptable because the executor may change direction.
4. Pick an agent per dispatch/roster.yml:
   status == ready AND type in good_at -> highest tier first -> round-robin within tier.
   None fits -> any ready agent. None ready -> status queued + notify Sky.
5. Trigger the agent using its dispatch method, write a log line, set status in_progress.
6. On agent_pickup timeout, reassign to the next agent (max 2 reassigns, no round cost).
```

### 4.3 review_assist

```
You are the gate. Ask two questions, in order:
1. Is the direction right? (compare against Sky's original words; does the executor dispute your review?)
   No -> open an experiment (mirror-isolated), round += 1.
2. Is it complete and good enough?
   No -> open a continuation (same agent, full context), round += 1.
Both pass -> status awaiting_sky.
Undecidable -> treat as a direction issue.
If round == max_rounds after incrementing -> do not open new work; status returned_to_front.
Never debate the executor. Disagreement is settled by experiment.
```

## 5. Entry and exit conditions

| segment | enters when | exits when |
|---|---|---|
| intake | anyone opens an issue (front_agent, or an executor spawning a sub-issue) | issue created |
| dispatch | issue open, no assignee, `dispatch_grace` elapsed | assigned and in Project |
| execute | assigned | PR opened |
| gate | PR opened or ready_for_review | pass / continuation / experiment / returned_to_front |
| returned_to_front | round exhausted, any timeout, undecidable | Sky decides |

**Sub-issue rule: the assignee field decides.** An executor that self-assigns a sub-issue keeps it; leaving it unassigned hands it to `dispatch_bot`.

## 6. Decision zone (anti-break design)

### 6.1 Rounds

- `round` increments only when the gate fails a delivery. Dispatch and reassign never count.
- If `round == max_rounds` after incrementing, go to `returned_to_front`.
- An experiment and its comparison count as one round.
- Continuations share the parent's round counter.

### 6.2 Comparison

1. All groups delivered, or `experiment_wait` elapsed -> review_assist opens a compare issue (`dispatch/templates/compare.md`).
2. Clear winner -> bring the result back to the main repo -> `awaiting_sky`; archive the mirror repo.
3. No winner, or all fail -> `returned_to_front`.

### 6.3 Timeouts (defaults, tunable)

| key | value | on expiry |
|---|---|---|
| dispatch_grace | 5m | dispatch_bot enters |
| agent_pickup | 30m | reassign to next agent |
| agent_delivery | 24h | treat as partial, go to gate |
| gate_review | 2h | returned_to_front |
| experiment_wait | 24h | compare what has been delivered |

### 6.4 Anti-break rules

- **Lock and hand-off are status writes.** First action on entry and last action on exit is a status change. Wrong status = do not enter.
- **Every transition writes one log line** in a fixed format for the nightly dream job:
  `[segment] action | key=value`, e.g. `[dispatch] assign claude | type=execute | round=0`, `[gate] reject:completeness | round=1 -> continuation`.
  Experiments log to the Project only.
- **Sync is one-way**: on status change only, Project -> Slack and Asana. Never write back, to avoid loops.
- **Nightly dream sweep**: items stuck in one status beyond their timeout are listed in the daily report and filed to Notion.

## 7. Sub-issue types

| | experiment (A/B) | continuation (complete / optimize) |
|---|---|---|
| context | blind: no access to parent, A's result, review notes or other sub-issues | full: parent, previous PR, review notes |
| baseline | `gate_commit` mirrored to a private repo `exp-{repo}-{issue}-{group}` | continues on the parent branch |
| access | the agent's GitHub App is installed on the mirror repo only | unchanged |
| links | no links or issue numbers in the main repo; grouped only by the Project `experiment_group` field | sub-issue of the parent |
| close-out | compare issue -> winner merged back -> mirror archived | back to gate |
| rounds | same round as parent | shares parent's counter |

## 8. Templates

- intake: `ISSUE_TEMPLATE/intake.yml` (web UI only; agents opening issues via API follow 4.1)
- delivery: `pull_request_template.md`. PR titles must follow semantic format (`feat:`, `fix:`, `docs:` ...). Experiment PRs reference mirror-repo issue numbers only.
- compare: `dispatch/templates/compare.md`

## 9. Project fields

| field | type | written by |
|---|---|---|
| status | single select (see section 2) | each segment on entry/exit |
| type | single select: research / execute / fix / optimize | dispatch_bot |
| agent | text | dispatch_bot |
| round | number | review_assist |
| experiment_group | text | review_assist |

## 10. Open items

- [ ] Set up each agent; flip `status` to `ready` when done
- [ ] Add Mistral webhook URL
- [ ] Verify Jules service status; confirm OpenCode is on v1
- [ ] Add custom agents to the roster
- [ ] Decide which agent/app runs dispatch_bot and review_assist
- [ ] Create the Project with the fields in section 9; connect Slack and Asana
- [ ] Remove auto-assign from `.github/workflows/issue-triage.yml` (breaks the dispatch entry condition)
- [ ] Tune timeouts after a trial run
