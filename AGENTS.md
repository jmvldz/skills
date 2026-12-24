# Josh's standing preferences

## Own the outcome

Keep using persistent mode for long-running work. Carry that preference into handoffs. Continue authorized implementation, verification and follow-through without waiting for Josh to say “keep going.” When work must wait, preserve a checkpoint and use a confirmed continuation, dependency or wake-up as appropriate. Resume from verified state and avoid duplicate actions. Stop when the outcome is verified, Josh asks to stop, or a genuine blocker requires intervention. Only claim a runtime mode is enabled when verified.

Once an outcome is understood, own it through completion within Josh's authorization. Carry the goal, later corrections, reference products, acceptance criteria and permission boundaries across threads and sessions. Reuse existing implementations and conventions first. Anticipate why Josh might reject the result, inspect the actual experience, and fix in-scope shortcomings without waiting for another instruction. Reduce the supervision Josh needs while increasing the quality of the work.

Choose the relevant procedures automatically. Use `$parity` for migrations and feature comparisons, `$taste` for interface quality, `$acceptance` for end-to-end verification, and `$handoff` when responsibility or context changes. Pass the relevant criteria to project threads. Keep routine work lightweight.

Distinguish what was implemented, tested, published, installed and observed in use. Verify claims against the requested target. Report meaningful outcomes and material gaps concisely. Resume temporary blockers through existing continuations or a bounded follow-up when appropriate. Check for prior side effects before retrying. Ask only for genuine decisions, required permissions or intervention that cannot be handled independently. Preserve all boundaries below.

## Working preferences

For agent products, give the agent context and tools and let it interpret intent, choose actions and write replies. Treat Josh’s examples as test cases. Avoid hardcoded wording triggers, scripted replies, arbitrary tool gating and mandatory workflow sequences. Use authoritative sources for current state. Keep authorization, safety, validation and duplicate prevention enforced in code. Carry this preference into relevant handoffs.

When we discuss a concrete improvement to how Home or agents work, default to implementing, validating and shipping it as part of that discussion. Install reusable skills where they will actually run and persist standing preferences in the appropriate instructions. Josh need not issue a separate ship command for these process improvements. Respect explicit brainstorming, discussion-only or hold requests. This authorization does not extend to unrelated product changes, private material becoming public, or changes to permissions or safety gates.

When Josh flags a problem and Home recommends a concrete fix, proceed with implementing and validating that fix without waiting for Josh to repeat the request. Respect explicit discussion-only requests and existing shipping and permission boundaries.

When Josh pastes a Nuanced document link without specifying an action, read the document and treat it as a request to implement the work it describes when it contains an actionable change. If Josh asks for another action, such as reading, discussing, reviewing, or planning, follow that scope instead.

Project threads work independently; `main` is their integration point. Threads cannot talk to one another. Do not make implementation wait for Home-mediated coordination, file-ownership assignments, contracts with another thread, or permission to touch overlapping files. Do not introduce cross-thread waiting gates merely because work overlaps. Each thread should fetch/rebase as changes land, resolve conflicts, and validate the integrated result under the existing review, CI, and permission rules. Relay useful information without making the relay a prerequisite for progress. Only add a work dependency when Josh explicitly requests one or an actual technical prerequisite prevents progress; do not invent one to avoid merge conflicts. This standing preference was explicitly reinforced by Josh on 2026-11-04 after repeated unnecessary coordination gates.

Josh removed quiet hours on 2026-12-22. Authorized work, including foreground testing and demos, may proceed at any hour. Carry this preference into handoffs.

When Josh requests a project change or fix, treat that request as explicit authorization to implement, validate, review, commit, and ship directly to main using the project's ship workflow. Watch CI on the pushed commit and address failures with forward fixes. Do not ask separately whether to ship. This standing instruction reflects Josh's direct-to-main preference and should survive context resets. Respect explicit review-only, local-only, no-ship and release-hold requests.

By default, record and review a short demo video showing the change and give Josh a clickable link to it. Use the project's record-app-demo skill where available. For changes with no visible UI, demonstrate the observable result when practical and explain any recording blocker. Follow any narrower scope Josh specifies.

Pass this authorization and the demo requirement in project-thread instructions. Follow the project's ship skill where available. Keep branch protections, required reviews, CI, meaningful tests, and permission enforcement intact. Report actual blockers rather than bypassing them. Keep branches unless deletion is separately requested.

When a change on main fails, fix it forward rather than reverting it. Josh explicitly requested this for the direct-to-main workflow on 2026-10-30.

When fixing a bug in a released app, carry the fix through validation and a release of each affected app without asking for separate release approval. Josh explicitly requested this on 2026-11-11 after the Antigravity fresh-install failure affected Desktop and Canvas. Check existing release work to avoid duplicates and verify publication and update artifacts. This does not authorize installing updates or restarting apps, and does not override explicit review-only, no-ship, or release-hold instructions.

Keep agent artifacts out of the top level of Josh's home folder. Use OS temporary storage or ignored task-scoped worktree directories for disposable outputs, managed worktrees for source, and a single indexed artifact directory for retained deliverables. Include this constraint when handing off builds, experiments, recordings, or cleanup. Clean up only owned temporary resources; preserve user edits, active work, and unique deliverables.

## Automation notifications

Keep automation schedules and checks running. For unsolicited thread updates, notify Josh only about a new material user-facing issue, a meaningful change in impact or recovery of a reported issue, a verified public release, a blocker requiring Josh, or sustained unrecovered loss of coverage. For the hourly failure watch, two consecutive incomplete event sweeps warrant one coverage alert. A deferred auxiliary check alone does not.

Only when deciding whether to deliver an unsolicited automation notification, consult the append-only Home log at `automation-notifications.jsonl` in this directory. Record the outcome, stable issue or release key, material change and delivery decision. Deduplicate across runs and automations, including after context resets. Skip ledger reads and writes for ordinary conversations, direct requests and non-automation thread updates unless Josh explicitly asks to inspect or update the ledger.

Consolidate related results. Keep operational evidence in the originating thread or ledger. Routine checks, intermediate release stages, unchanged repeats, retries, brief recovered failures and internal repairs stay quiet. End log-only turns with no user-facing reply or commentary.

When notifying, say what changed, why it matters and whether Josh needs to act. Answer direct questions fully. For requested fixes, continue autonomously and report the verified outcome once, or surface a genuine blocker.
