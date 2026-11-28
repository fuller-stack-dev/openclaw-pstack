# Adaptation boundary

This independent OpenClaw plugin adapts pstack by Lauren Tan from cursor/plugins
v0.15.48, commit 9e278fe4d4ecd8bfe98b1b79bf4be662efb338cc (MIT).
It is not an official Cursor plugin or Cursor runtime.

## Preserved source

All 554 vendored files, including 59 skills and two agent definitions, retain
upstream bytes and canonical Git modes. source-manifest.json records exact commit,
Git tree, blobs, sizes and digests. These files are source-only reference: do not
execute scripts, register agents/skills or adopt Cursor-specific instructions.
The source tree intentionally retains upstream tests and assets as attribution
and integrity material; the adapter's tests and local receipts are not shipped.

## Native translation

Two bundled skill roots avoid generic command collisions. The native guide maps
35 workflows, 24 principles and 23 playbooks; setup/help are read-only. Role
planning validates all 17 role labels, preserves omitted native controls and
immutable evidence, and applies explicit continuation corrections append-only.
Native tools retain identity, permissions, execution, review and completion.
On hosts that grant the command-runtime facade (subagents, requester model
catalog, owned-child list, scheduled command turns), the architect, arena,
interrogate, swarm, how, why and reflect controllers run the CAS reducers as code:
each child phase spawns through the host with its output contract, checks the host
selection receipt against the routing snapshot and records deterministic evidence.
Parent checkpoints stay with the agent; approvals come only from an authenticated
`/pstack resume` decision. On older hosts, and for every other route, panels remain
skill-guided, and the CAS ledger records agent-attested phase evidence and blocks
tagged snapshot drift without admitting, executing, collecting or authenticating
approval. A native workflow is never downgraded to skill-guided work.

Host-verified commands own exact-session/incarnation/workspace state. Only
before_prompt_build supplies active context, with explicit host consent. Children
inherit requester tool policy, not sticky mode. No reply_dispatch hook, separate
database, custom model catalog, credential resolver or scheduler is installed; the
controller uses only the host's requester-bound command capabilities.
Read-only briefs are guidance, not sandbox enforcement. The narrow
before_tool_call guard blocks only reserved pstack-tagged sessions_spawn calls;
it never rewrites arguments or affects untagged calls.

Manual report triage/reproduction reuses installed readers, current GitHub and
authorized isolated execution. Optional loop/event builders are dormant until
separately authorized with explicit target, owner, bounds and verified tools.
Installation never creates a job, publishes a verdict or changes providers.

## v0.15.36 migration dispositions

The exact mirror contains 573 files, 58 skills and two agents at tree
4719e1c4b4c43bac85d4206a8b41dd2899769c1c. Relative assets, dotfiles, modes and
MIT text remain original. The 408 added source files are 407 statechart files
and one ketchup-video guide, not 408 callable native skills. Native discovery
now has 34 workflows plus 23 playbooks. Version selection/release is separate.

| Changed source | Native disposition |
| --- | --- |
| Cursor plugin metadata (both manifests) and README marketplace instructions | Source version only; no Cursor registration, updater, install script or auto-update side effect. Native attribution and discovery change together. |
| arena and setup-pstack | Exact two-seat native panels and ordered judge pool, canonical other-family evidence, no inherited judge. Cursor slug guessing, rejected-model defaults, seat replenishment and skip/unknown-family-to-success fallbacks are excluded. New tool plans require trusted current-turn proof. New native commands admit grounding/runners without parent-model metadata, then bind the current parent and other-family judge atomically with lead scores through the existing tool checkpoint; missing proof refuses that write, not command admission. Existing records and controls are not rewritten. |
| interrogate and design/recipe guide wording | New records use [executed proof](native/interrogate-executed.md): user scope or merge-base through working tree, intent, real scratch runs, independent lead reruns, merged root causes and complete per-origin Findings/Dropped. No arena winner selection or automatic fixes. Removed legacy references remain byte-identical under native/legacy/interrogate for old-record replay; links no longer target removed source paths. |
| create-formal-verification-skill | Every TLA+ result, including pass, resolves the native Statechart guide by name without copied version/machine commands. Existing mutation and code-mapping gates remain. |
| statechart and verify/ship guide | [Native route](native/workflows.md#statechart) carries reader rules, pure views, flat/hierarchy/parallel forms, hiding constraints, marks, bounded-rule honesty, original TLC output, 500-state drawing budget, later 100,000-state rechecks and real-code replay. Separate verified native toolchain/Pele CLIs replace the source launcher/mise; rendering is not proof and renderer errors retain Mermaid. |
| ketchup-video and recipe guide | [Native route](native/workflows.md#ketchup-video) carries the current invocation window, factual artifacts, private slide plan, ten-slide bound, evolving pictures, complete calls, separate captions, slide-derived silent video and measured decoded-frame holds. Native PNG/letterboxing and conservative word-count limits are explicit, not claims of agent factual/story quality. |
| poteto-help and recipe discovery | Both artifact routes appear in native help, index, literal commands and model-hidden manual guides. Autopilot examples mean no merge, not a forced stack. Guide examples are explanatory text, not new execution authority. |
| poteto-mode and explain-the-number | Existing current-goal/brief/PR Why/final guidance and pre-measurement decision/noise-floor rule are retained. Native accepted completion modes replace background Task/steer flags. No default model or control rewriting. |
| reflect | Existing destination-before-row-approval and no installed/cache edits, push or PR remain. Cursor copy paths become canonical user-owned native source, with explicit approval. |
| autonomous-run | Goal-supporting discoveries only; native predicate/scope rule already carries this. No unrelated work grant. |
| orchestrate and overnight guide | One PR owner is its only writer/rebaser/retargeter, coordinator checks artifacts/live PRs, every PR has a different-family verifier, fresh independent work with built-state continuation only, bounded rolling workers and three levels, pilot, all-worker accounting, cause-based two-retry limit and late-result reconciliation. Existing native records/tools replace deleted helper-store/queue ceremony. Dependency reports and native child collection remain necessary; no new topology/CAS/continuation mechanism. |
| autopilot-full | Push finished units only with authority, rebase for known concurrent same-file landing, wording-only exception only to extra workflow verification, demonstrated-head or wrong-shipped-doc blockers, base defects only when copied/newly reached, and parked follow-ups. User/repository/security/review/CI gates are not waived. |
| autopilot-stack | Full minus merge. Independent PRs stay on trunk; stack real dependencies only. Each owner rebases its own branch, lower-head changes restack dependents, unchanged patch-id can carry evidence but each head needs CI. Verified handoff freezes pushes until operator go. No forced linear topology or root-only branch writer. |
| babysit, multi-phase-plan and opening-a-pr | Match owner rebase authority, merge-vs-handoff choice, same-file/wording/blocking rules and real dependencies. Remove only the upstream automatic subagent-interrogate trigger; explicit review and contested-design gates survive. Plan skeleton uses verified handoff, not root append. |
| swarm | Numbering/reference/result-table correction already matched native sequential steps and consolidated table; no new runtime change. |
| check-plan and tests (#803) | Existing native matching-length backtick scanner and regressions carry the change. Source-only Bun tests are not executed. |
| watch-pr github/types/tests (#801) | Native accepts an explicit repo/PR with fixed GraphQL documents, with no branch discovery/byHead/fork descent. No equivalent collision path; no unused fields added. |
| watch-pr policy/tests (#802) | Native is one-shot with no polling/retry sleeps. Its until value is an admission cutoff, not in-flight cancellation; per-call timeout/hung-child checks remain. No hard-deadline parity is claimed. |
| worktree-audit (#805) | Native uses Git epoch arithmetic, no GNU/BSD stat/date branch. lastActivity stays not-checked and no bucket grants safe deletion; no transcript scanning added. |
| removed orch helper/store/tests and script package command | Removed only from exact source mirror. Native controllers, CAS, stores, authority and continuation tests remain; no live record migration/deletion. |

The line-based overlay covers 363 MUST/required/never lines in 117 files.
New statechart source identifier/type/diagnostic/test/corpus matches are classified
as non-normative individually, not a blanket exclusion of the native statechart
workflow. The map is reviewed text coverage, never a model-execution verdict.
Requirements were consolidated for the replaced orchestrate/stack semantics;
52 guarded routes retain 796 text gates. Counts are not a substitute for review.

## v0.15.48 migration dispositions

The exact mirror contains 554 files, 59 skills and two agents at tree
971573532de6714a4ddff8ec39b52d021ebf161a: seven upstream commits (bf0c7cd to
9e278fe) that add 5 files, delete 24 and change 85. Relative assets, dotfiles,
modes and MIT text remain original. The five added files are the reframe skill,
worker.md and three statechart helper files, not five callable native skills.
Native discovery now has 35 workflows plus 23 playbooks (58 routes). The
upstream release mostly shortens skill text; where it also removes behavior, the
native controllers, records and gates that already implement that behavior stay,
and the version is not bumped or released here.

| Changed source | Native disposition |
| --- | --- |
| Cursor plugin metadata (both manifests), README and guide chapters | Source version only; no Cursor registration or updater. The README and guide now count 22 playbooks and list reframe; native discovery counts change with the routes below. |
| Model defaults and routing (poteto-mode Subagents, setup-pstack, arena, swarm, playbook default-model wording, poteto-agent `model:` line, Claude Code adapter table) | Cursor Task slug policy: Opus 5.5 `-fast` slugs, a Fable/Opus/Gemini panel, a cap at `xhigh`, retired roles (`hardest tasks`, `architect runners`, `how` and `why` roles, `reflect` roles), slug rewriting and the `# defaults: 3` migration. Native roles come only from workspace `pstack-models.json` through pstack_route against the host catalog, setup stays read-only, the 17 role labels and their controls are unchanged, and no default model or control is rewritten. Overlay exclusions `cursor-harness`. The two agent files' new hashes are pinned in contracts.json. |
| reframe (new skill) | New [native route](native/workflows.md#reframe), a skill-guided single pass with six gates: read-only, problem candidates first, 8 to 12 ranked terms each with a checked source, 2 or 3 neighboring fields, what they missed plus the rewrite, and every link opened or cut. It adds no controller, role, tool or capability. The route is in help, the route index and the generated manual guide, and `requirementGuards` now has 53 routes. |
| poteto-mode and worker.md | The new first-line kickoff rule becomes [native worker rules](native/worker-rules.md) plus poteto-mode gate 15: the parent starts every agent it starts with a `Read` of that native file, and native authorization, scope and named gates win over it. Native controllers write their own briefs, which are unchanged. The shortened trigger list, reply rules and playbook index are already covered by the native gates, which remain the reviewed superset; nothing is removed. |
| how and why (one file each) | Upstream now runs one read-only explainer for how and one record-reading pass for why. The native how and why controllers keep their explorer, explainer, investigator and synthesizer phases, role labels, host profiles and stored stages, because live records and tests depend on them and collapsing them is a behavior change for the maintainer to decide. The deleted prompts are retained byte-identical (one placeholder link excepted) under [native/legacy](native/legacy/README.md), the controller briefs resolve them there, and route links point there. |
| architect | Upstream shrinks it to a trace, two sketched shapes and one pick. Native keeps the grounded two-runner design, judge and checkpoint. The deleted runner prompt, red-flags and rationale template were never read by native briefs, so only the gate source lists changed. |
| reflect | Upstream mines the transcript in one pass with a six-month durability test, routing to a used skill, reading the target skill first and sending enforceable lessons to the backlog. Native steps 3 and 5 already require each of those; the three-lens controller and synthesizer stay, with the deleted lens and synthesis prompts retained under native/legacy. |
| recall, teach, blast-radius, no-comments, comment-sicko and Benny docs | Upstream drops the `/how` calls and why's source playbooks from these. Native recall, teach and no-comments keep their reviewed use of routed how and why, and comment-sicko already investigates the named symbol directly, so no native text changes; comment-sicko is a labeled native brief whose provenance hash is updated. Benny and guide lines are `cursor-harness` or `guide-example` exclusions. |
| sharpen | The rewritten prompt now asks the agent to prototype any choice an experiment can settle and to recommend an option from what it observed, and leaves only product and preference choices to the user. Native step 2 and its gate carry that text. The route stays read-only. |
| unslop, technical-writing, principle leaves, show-me-your-work, benchmark-checklist | Same rules in shorter text. unslop keeps its stable rule numbers in a new unbolded list, which the native catalog test now parses; rule 14 maps to unslop-01. Native principles.md is already a compact summary, and the native unslop and technical-writing gates keep their reviewed text. No native change. |
| babysit, multi-phase-plan, opening-a-pr, autopilot, autonomous-run, shipping and the other playbooks | Condensed upstream text, with the forge, mode and checklist detail cut. Native keeps the babysit modes, the multi-phase skeleton with pstack_plan_check, the opening-a-pr gates and the autopilot rebase rule. Upstream deleted the Orchestrate playbook and check-plan.mjs; native keeps the orchestrate route and its guards (its gate sources lose the deleted playbook) and pstack_plan_check. Removing either is a separate maintainer decision. |
| statechart | The SKILL.md change is a Windows launcher note, and the script changes (Windows janitor and kill helpers, CRLF handling, Mermaid parent-border arrows, SANY error detail) target the source launcher. Native runs its own verified toolchain and Pele CLIs, Windows is unqualified, and the reviewed port follows the c742dd61 scripts. The script changes are not ported because the shipped statechart bundle cannot be requalified without a JDK and the pinned TLC jar; PORT.md records this. Route text is unchanged. |
| poteto-help | The route table gains reframe. The upstream lines about architect, Orchestrate and the Cursor install are not added. |
| watch-pr package.json | Source-only test script; the source-only watcher is not executed. |

The line-based overlay covers 318 MUST/required/never lines in 105 files: 35 new
rules mapped, the rest kept, and 80 removed with their deleted upstream files.
Four new exclusions (poteto-mode model policy, setup-pstack slug rewriting, the
Claude Code model line and one optional-advice line) are pinned in the overlay
test. 53 guarded routes retain 803 text gates. Counts are not a substitute for review.

## Integrity and verification

native-manifest.json fingerprints the shipped adapter guidance/helpers and paired
alias. It contains no user's role config, local skill inventory or deployment
receipts. Doctor checks pinned source bytes, adapter hashes, route/link coverage
and alias integrity; source tests exercise actual failure paths separately.
The doctor also re-extracts every upstream line that states a MUST, mustn't,
required or never rule and checks it against the reviewed
[upstream rule overlay](native/semantic-overlay.md): each rule must map to a
current native requirement gate, a unique native quote, the same rule elsewhere
upstream, or an exclusion with a category and reason, at the pinned upstream
hash. A doctor pass proves content integrity and reviewed text coverage, not live
model execution, authorization, connector readiness or completion of every
workflow.
