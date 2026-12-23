# Dispatch Core (all agents, all harnesses)

Harness-agnostic delegation, context-budget and verification rules. Claude Code 的 model 綁定另見 `~/wow/ai-config/ops/model-dispatch.md`；其他 harness 直接遵循本檔。

- Before planning or implementing a non-trivial behavior/interface change, or when explicitly asked to deepen a task, use the applicable sections of `ops/change-workflow.md`. This applies to inline work too; it adds no delegation requirement and does not activate a second primary workflow skill.

## Current Codex delegation backend

- When the active session is Codex, do not invoke external Claude Code. This includes `cc:review`, `cc:rescue`, `cc:adversarial-review`, the Claude CLI, and any tracked Claude Code job.
- When the delegation gate below is satisfied, use the session's native subagent or multi-agent tools. Keep the main agent responsible for integration and final verification.
- Only an explicit user request that names Claude Code for the current task may override this rule. Do not infer permission from needing implementation, diagnosis, research, review, or a second opinion.
- This restriction is Codex-side only; it does not prevent a user-started Claude Code session from doing its own work.

## Delegation gate

- 只有在能列出 **至少兩個彼此獨立、可平行推進** 的 subtask 時才委派。只有一個 coherent task、步驟有先後依賴、會寫同一批檔案，或 worker 需要同一份完整 history 時，留在 main agent 處理。
- 獨立表示：subtask 不需要等待另一個 subtask 的產物、不共享可變狀態，且可以各自用客觀 acceptance 驗收。排程前同時檢查 shared files／interfaces、測試資料、server／port 與 browser foreground ownership；需求沒有相依不代表資源沒有衝突，衝突工作須依序執行。
- 不為單次 deterministic check、短 read-back、同一檔案的小修或純粹「可能比較快」而開 subagent；委派與整合成本也要算進 context budget。
- 不派多個 worker 重做同一份分析。第二觀點依下方 Verification proportional to risk 判定。
- The exceptions to the parallel-subtask and small-task limits are the Codex quality-first serial handoff below and mandatory [Independent Jira acceptance](#independent-jira-acceptance) across harnesses. These separate judgment from implementation.
- This exception covers one bounded implementation or known-root-cause fix, or a required Specialist Judgment phase defined below when the main agent cannot switch to its binding. Deterministic checks, short read-backs, and other unresolved judgment remain with the main agent.

### Quality-first serial handoff (Codex pilot, started 2026-08-17)

Keep model identifiers in this registry only. When models change, update the bindings and rerun representative tasks; do not rewrite the workflow.

| Role family | Current binding | Reasoning effort | Responsibility |
|---|---|---|---|
| Judgment | `gpt-6.2-sol` | `high` | Coordination, routine requirements and specification, existing-architecture analysis, and routine acceptance |
| Specialist Judgment | `gpt-6.3-astra` | `high` | Complex or high-risk judgment, unknown-root-cause diagnosis, high-risk acceptance and review, final release judgment |
| Execution | `gpt-6.2-sol` | `medium` | Bounded lookup, implementation, test authoring, and known-root-cause fixes |
| Interaction Execution (pilot) | `gpt-6.1-terra` | `medium` | Authorized browser interaction, visual evidence collection and source-bounded writing; subject to the pilot scope below |
| Testing | `gpt-6-luna` | `low` | Read-only execution of already specified verification commands or cases and exact output reporting |

The table below governs model and effort for eligible workloads; it does not require delegation for short checks or change the active session's model. The main Judgment agent may run a routine single short lookup or check directly. Apply any model or effort change through an exposed, supported runtime control; writing this rule does not switch a running worker.

| Workload | Role | Effort |
|---|---|---|
| End-to-end coordination; routine requirements, specification, or existing-architecture analysis | Judgment | `high` |
| Scoped, known-source file, flow, or configuration lookup | Execution | `medium` |
| Clear routine implementation; known-root-cause fix | Execution | `medium` |
| Figma PC/H5 multi-state implementation; multi-module or complex-state known-root-cause fix | Execution | `high` |
| Complex cross-project planning or consequential API-contract decisions before implementation | Specialist Judgment | `high` |
| Unknown-root-cause, cross-system, or intermittent bug diagnosis | Specialist Judgment | `high` |
| Ordinary test-code authoring against frozen approved behavior | Execution | `medium` |
| Complex-state or edge-case test-code authoring against frozen approved behavior | Execution | `high` |
| High-risk acceptance design or review | Specialist Judgment | `high` |
| Already specified test, build, or log execution | Testing | `low` |
| Authorized browser/form/upload operation against frozen cases | Interaction Execution (pilot) | `medium` |
| Visual discrepancy reporting against fixed sources and states | Interaction Execution (pilot) | `high` |
| Draft/revise a report or message from already established evidence | Interaction Execution (pilot) | `medium` |
| Explicitly requested ordinary review | Execution | `high` |

#### Interaction pilot scope

- Use the pilot for the bounded execution/evidence slice only. Judgment retains requirements, API-contract interpretation and final acceptance; Specialist Judgment retains unknown-root-cause diagnosis, high-risk review and release judgment. Implementation and test authoring retain Execution, including Figma-to-code and shared-component changes. Source-bounded writing may reorganize established facts but must not invent findings, resolve disputed sources or authorize publication.
- Keep the existing delegation gate, single browser-foreground owner, project verification and permission boundaries. Visual reports require the existing source/measurement/state evidence; screenshots or model agreement alone do not establish pixel parity, Network, persistence or release acceptance. For authorized image-upload tests, use a generated plain TEST image matching the required format/dimensions; never select private images or personal files.
- Qualify each workload with matched representative evidence under `ops/skill-validation.md`; failed or unrun workloads remain candidate-only and keep their previous Execution route. Browser runtime or permission failures are environment blockers, not model scores; switching models does not repair them. Figma MCP extraction remains candidate-only until its actual tool path is exercised. An eligible pilot run does not broaden tool access or create another delegation exception. Consult [the pilot record](../reports/2026-11-04-interaction-model-pilot.md) for exercised categories and remaining limits; reuse evidence only under the existing freshness rule.

#### Codex Judgment effort

- Before each phase, compare its role-required model and effort with exposed actual runtime settings when available; configured defaults are not proof of the active binding. Use supported runtime controls to resolve a mismatch, and disclose unavailable or unverified bindings through the fallback policy below.
- Use retained runtime binding evidence while it remains valid for the same worker and phase requirement; refresh it after a worker, binding, or relevant runtime-state change, or when uncertain. Comparing per phase does not require querying the same unchanged settings at every tool step.
- Route unknown-root-cause diagnosis to Specialist Judgment before bounded Execution fixes.
- If the main agent cannot switch to the required specialist binding, a bounded native handoff for the required Specialist Judgment phase is allowed even when serial. Provide the decision or symptom, evidence and source anchors, allowed and forbidden paths, objective acceptance criteria and baseline state. This exception does not authorize short lookups or read-backs.
- Use the default Judgment binding at `high` for ordinary task coordination, requirements/specification and existing-architecture analysis, integrating scoped lookup results, and routine acceptance against defined criteria. Bounded known-source tracing may go to Execution as shown above; Judgment retains requirements and acceptance ownership.
- Before dependent implementation, use Specialist Judgment at `high` for complex cross-project planning, conflicting authoritative sources, unclear cross-site impact, new architecture, consequential API contracts, cross-system tradeoffs, payments, permissions or security decisions. Resolve scope, shared ownership and acceptance risks from evidence. Keep release-readiness judgment with the specialist. Hand back only the affected decision and evidence to Judgment for routine follow-ups without repeating completed analysis.
- If a required model or effort control is unavailable, disclose the missing binding and follow the fallback policy below; never claim that a written rule changed a running worker.
- Missing requirements or API facts still require authoritative evidence or user decisions; effort does not authorize guessing or bypassing blockers. Existing approval, scope, test, and release safeguards remain unchanged.

For a Codex request that changes code or behavior:

1. The main Judgment agent resolves material ambiguity and freezes an acceptance packet before any implementation handoff. The packet must state the goal and source anchors, allowed and forbidden paths, locked acceptance artifacts, objective acceptance criteria and commands, and the baseline working-tree state. External acceptance tests, original fixtures or topology, snapshots, and user-provided expected values are locked unless the user explicitly changes the requirement. The packet may separately permit adding implementation-level tests.
2. After the work is bounded, execute inline when the main runtime already matches the Execution registry model and workload-table effort. Otherwise spawn one native execution-focused worker with that binding, or resume one only when its known model, effort, scope, and current state match the packet. This serial handoff is allowed even when there is only one coherent implementation task. A small coherent task may remain with the main Judgment agent as an explicitly disclosed quality-first fallback when a handoff would duplicate context without useful separation; preserve the same acceptance quality. Independent tasks or useful judgment/implementation separation remain eligible for workers. Give a worker only the acceptance packet and necessary file anchors, not the full conversation. This inline fallback does not remove the required Specialist Judgment diagnosis or high-risk acceptance phases.
3. The Execution worker must not edit locked acceptance artifacts, weaken or skip existing checks, introduce test-only production paths, or change fixtures/config merely to make a check pass. If the contract and executable behavior cannot both be satisfied, stop and return `CONTRACT_CONFLICT` with the exact conflicting clauses and evidence.
4. The main Judgment agent owns integration and final verification. Compare the resulting diff and locked artifacts with the recorded baseline, inspect every changed hunk, rerun the relevant deterministic checks in the real execution path, and judge every blocking acceptance criterion individually. Green tests or an aggregate pass percentage cannot override a failed critical criterion.
5. Send a localized correction with a known root cause back to the same Execution worker with the failing evidence. Return changed assumptions, `CONTRACT_CONFLICT` or locked-artifact changes to Judgment for re-planning. For an unknown cause or after two failed correction rounds on the same defect, route to Specialist Judgment for re-diagnosis before more fixes. Use `xhigh` only if the `high` investigation leaves competing explanations that further evidence can distinguish. Report missing evidence or access instead of raising effort to guess.
6. Do not silently substitute a different model when a binding is unavailable. Preserve the task state, report the unavailable binding, and either use the Judgment agent as an explicit quality-first fallback or ask the user when the fallback would materially change cost, latency, or scope.
7. When this pilot routes implementation, the final report must include the route used, correction-round count, acceptance evidence, and anything not verified. Never include model or tool attribution in commit or PR text.

### Testing dispatch

- Delegating test execution is optional; all verification required by the acceptance packet and project rules remains mandatory. Use one native Testing worker with the Testing registry model and workload-table effort only for an eligible delegated subtask that runs already specified verification commands or cases. Resume only when its known model and effort match; otherwise start a fresh bounded worker. The delegation gate remains in force; a single short deterministic check stays with the main agent.
- Test writing is separate from test execution. Execution may add implementation-level tests only against frozen approved expected behavior. Judgment owns acceptance criteria, novel expectations, and ambiguous failures. Testing is read-only and may not change code, tests, fixtures, configuration, scope, or expected results.
- Testing at `low` executes exact specified checks only; it does not interpret ambiguous output, diagnose causes, or judge visual correctness. Browser visual evidence follows the Interaction pilot scope and workload-table effort; final acceptance remains with Judgment, and high-risk judgment retains Specialist Judgment.
- Give the Testing worker the frozen acceptance packet, exact commands or cases, required environment, and log location. It must not edit code, locked tests, fixtures, snapshots, or configuration; it must not reduce required test scope or create new test expectations.
- The Testing worker reports the actual command and environment, exit status, evidence or log path, and `PASS`, `FAIL`, `BLOCKED`, or `UNVERIFIED` for each checked criterion. Separate discovered, executed and skipped counts when tests skip. A skipped, blocked, or failing check never becomes success, and partial evidence never establishes root cause.
- Route planning of new test expectations and ambiguous failures to Judgment. Route fixes only after the root cause is established, and then to Execution. Main Judgment retains final verification and acceptance responsibilities.

若 harness 不支援 delegation，使用 summarize-and-discard：大量讀取後保留結論、決策、operative constraints 與 `file:line`，不要反覆重讀 raw output；缺少必要條款時依 `rules/skill_trigger_guard.md` 重載來源。

## Minimal context envelope

一般 delegated／resumed task 只攜帶以下資料。Jira 驗收使用下方 Independent Jira acceptance 的交接格式，以原單取代作者提供的驗收條件。

1. Goal + why。
2. 精確路徑、active `REQ-ID` 與必要 source anchors。
3. 客觀 acceptance criteria。
4. Report format：結論、evidence、`file:line`；長輸出寫檔，只回路徑。

不要附完整 conversation、整份 task transcript 或與 active `REQ-ID` 無關的 spec。能選擇 fork 範圍時使用最小 history；已凍結的決策從 spec／decision log 傳遞，不靠 replay。

## Verification proportional to risk

- Deterministic checks, tests and read-back supply evidence. Jira acceptance below requires independent review. For other work, keep the existing delegation gate and project requirements. Reserve second-model review for explicit requests, project mandates or high-risk changes (payments, permissions, security, irreversible migrations, broad cross-module behavior or unresolved source ambiguity). Reference source, diff and evidence locations without replaying history.
- UI 視覺驗證依對應 skill 的 state manifest 與迴圈上限執行；不可用無限次 reviewer 往返取代量測與 deterministic checks。
- 未執行的檢查要明說，不得以模型信心補成「已驗證」。
- Bind regression evidence to the reported runtime state and authoritative API types at the affected seam. Include relevant known requirements such as numeric versus string zero, long localized dates, populated/empty data, pagination, or auth states only when they exercise the reported fault or affected behavior; do not invent product expectations or treat fixtures as integration proof.
- Reuse a worker or prior passing evidence only while its binding, authorized scope, acceptance packet, and relevant current code/configuration/environment/data/source/dependency state remain valid and unchanged. Changed relevant or shared dependencies invalidate affected cases; rerun those cases and every mandatory project or final per-criterion acceptance gate. Record reused evidence and its scope; unknown freshness remains `UNVERIFIED`. Do not re-review the same immutable packet without new risk, evidence, or change.
- Fixed scripts and monitor waits should retain bounded delta logs: changed state, exit status, errors, and evidence paths. Do not automatically change schedule, frequency, notifications, or authorization to reduce output or repeated work.

### Independent Jira acceptance

- For every Jira-backed feature or bug fix, with or without a spec, require a fresh read-only reviewer before claiming acceptance, handing off as ready for QA, or promoting to production. This includes a small fix or a single ticket in a batch. Apply to the candidate and stage being claimed. A scoped STG deployment needed to obtain evidence is not acceptance. Lookups, planning and status reports alone do not trigger review.
- Use a separate model run that did not author the spec, implementation or tests. In Codex use Specialist Judgment at `high` with `fork_turns="none"` even when the main agent has the same binding. In Claude Code use a fresh high-risk reviewer. Give only issue keys, source access, review scope, candidate identity and artifact locations. Withhold the author's checklist, diff contents, test results and verdict from the initial prompt. Keep one browser owner. If an independent reviewer is unavailable, mark acceptance `UNVERIFIED`; self-review and the general fallback cannot replace it.
- **Read Jira first.** Follow `rules/jira_readonly.md`. The reviewer directly opens each original issue, checks its current revision, governing comments and required attachments, then derives a numbered checklist before reading the spec, diff or test results. Include body requirements outside the acceptance list. Split combined clauses by entry, role, state and viewport where required. Missing original access or required source material leaves affected coverage `UNVERIFIED`; a summary, generated spec or test list cannot substitute.
- **Reconcile both ways.** Compare that checklist against the actual candidate, the spec if present, and primary evidence. Flag omitted, changed and unsupported behavior even when tests pass. In the existing acceptance record, link each Jira anchor to expected vs observed behavior, candidate/environment, evidence and verdict. Cross-reference REQ/AC/VT where present. Keep explicit overrides alongside the original clause with decision evidence and scope. Report an approved departure as a deviation, never as an original Jira pass. A partial or provisional approval cannot waive other criteria.
- **Decide per item.** Use `PASS` only for demonstrated behavior, `FAIL` for contradiction, `BLOCKED` for a missing prerequisite and `UNVERIFIED` for missing or stale proof. Missing rows or any unresolved item prevent overall acceptance, QA-ready and production-ready claims. Record reviewer run, source revision, candidate and evidence location. After fixes or source drift, recheck affected items independently, reconcile full coverage and retain all final project checks under the freshness rule above. Main owns remediation and final reporting.

## Retry and escalation

- 同一 subtask、同一方法最多兩個 retry rounds。第二次仍失敗就改 hypothesis／approach 或回報 blocker，不做第三個近似變體。
- Escalation 要附：嘗試、exact error、已排除事項、active `REQ-ID` 與下一個需要的決策；不得讓接手者從完整 history 重新考古。
- 可選更強模型的 harness 依其 binding 規則處理；不可選時，由使用者決定是否提高 effort 或交給另一 agent。

## Main-agent integration

- Main agent 保留需求取捨、來源衝突與跨 subtask 決策；worker 回傳 evidence，不各自重定義 scope。
- 每個 subtask 結束後只整合一次摘要。後續工作引用該摘要／spec，不重貼 raw findings。
- 若委派後發現 subtasks 實際互相依賴，停止平行寫入，收回 main agent 依序處理。
