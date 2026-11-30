# Changelog

All notable changes to daily-brief are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/). Versions match `plugin.json`.

## [0.12.10] — Remove remaining real names from examples (2026-11-30)

### Fixed
- `/process-brief` examples and the brief template's delegate placeholder named a real contact, client and vendor. Replaced with fictional ones.
- The delegate action no longer hardcodes one person as the default delegatee: it uses the default delegatee in `briefing.user-context.md` when one is set, otherwise asks.

## [0.12.9] — README refresh (2026-11-17)

### Changed
- README brought up to date: `/review`, `/timeline` and `/dashboard` listed; the outdated roadmap replaced with how the brief fits the nightly and morning loop. Documentation only; no behavior change.

## [0.12.8] — Remove real client and contact names (2026-11-17)

Privacy fix. Examples, an eval prompt, a test fixture and older changelog
entries still named real clients, prospects and contacts. All replaced with
fictional names. No functional change.

### Fixed
- Real client, prospect and contact names removed from command examples,
  reference templates, evals, tests and earlier changelog entries.

## [0.12.7] — Eval fixture sync (2026-11-16)

### Changed
- Eval fixture synced with cortex 4.40.0: the fictional transcript sits under `archive/<date>/transcripts/`. Tests only.

## [0.12.6] — Eval fixture and a quality test (2026-11-16)

### Added
- `evals/_fixtures/seed-config-root.sh` (a copy of cortex's fictional config folder) and `evals/README.md`. `brief-natural-language` now runs against it.
- Output-quality eval `brief-quality`: the real top priority first, the other open items, and no invented meetings.

## [0.12.5] — Dashboard reads the automatic agent log (2026-11-16)

### Changed
- `/dashboard` reads agent activity from the automatic agent run log at `<config-root>/plugins/ops/agent-runs/` (ops 0.21.0) instead of `~/.brightway-state/agent-log.jsonl`, and labels the figures as agent runs. The log records sub-agent runs, not every command.

## [0.12.4] — Plain plugin names (2026-11-16)

### Changed
- Plugins are named for the work they cover: Ops, Clients, Comms, Growth, Briefing, Alignment (were Chief of Staff, Client Success, Comms Desk, Growth Engine, Today's Brief, Team Alignment). In ChatGPT the mention changes to match, for example `@Ops`. Plugin IDs, commands, and behavior are unchanged.
- Description rewritten to say what the plugin covers. It had grown into a version-by-version history, which is in this changelog.

## [0.12.3] — Cloud config-root portability (2026-10-30)

### Fixed
- Align OpenAI root resolution with Cortex, including materialized cloud roots and unreachable-root checks.
- Specify cloud bootstrap/sync, private-repo boundaries, MCP-only degradation, and per-schedule verification.

## [0.12.2] — Config-root guard (2026-10-30)

### Changed
- `/brief` and `/process-brief` start with a config-root guard: if the root is unreachable it stops with the plain-English fix instead of building a brief from nothing.

## [0.12.1] — Plugin-directory pre-submission fix (2026-10-15)

### Fixed
- Added the one-step `/plugin marketplace add` + `/plugin install briefing@nucleus` install block to `README.md`'s Install section (previously prose-only, no runnable command).

## [0.12.0] — Closures fallback derivation + artifact-runtime contract (2026-09-18)

### Added
- `/brief` Step 3.0 hosted path now writes `<config-root>/briefs/.artifact-runtime.json` on every publish (`artifact_url`, `capability`, `collection`, `doc_id_pattern`, `updated_at`) — the cross-plugin pointer cortex `/listen` Step 1.5a reads instead of re-discovering the shared-state capability itself.
- The artifact-db preflight (read the hosted store back to `<date>.state.json`) moved from Step 3.0's own narrative into a new Step 0.A2, run before Step 0D0, so the closures/fallback pass always has the freshest data before render.
- `/brief` Step 0D0 fallback: when yesterday's `.closures.json` is missing but `.state.json` (or a readable artifact-db doc) exists, derive closed/snoozed/carried/reflection directly from it and write `.closures.json` with `written_by: "/brief fallback"`. `/listen` treats this as authoritative and will not overwrite it.
- The markdown twin footer now says "yesterday's brief state not found — nightly-listen may not be running; run ops `/status`" instead of silently rendering unfiltered content when neither closures nor state exists at all.

### Fixed
- Previously, a broken `nightly-listen` schedule meant `/brief` quietly rendered stale/unfiltered content with no signal to the user that anything was wrong.

## [0.11.0] — Full round-trip: brief state stops depending on /end-day (2026-09-17)

### Added
- Hosted claude.ai artifact-capabilities discovery path in `/brief` Step 3.0 — desktop Cowork's filesystem-MCP mirror can't reach a browser-tab hosted artifact, so the render step now loads the artifact-capabilities skill to find whatever shared-state capability exists at render time, and degrades explicitly (manual-sync banner) when none does.
- A shared preflight step in `/brief`, `/process-brief`, `/end-day`, and `/listen` (cortex) that reads a discovered hosted shared-state store back and writes it to `briefs/<date>.state.json` before anything else runs. No-op on desktop Cowork.
- Outreach rows gain an annotation textarea (`annotations["outreach-<id>"]`) and a Skip duration mini-form (1d/3d/next week/2 weeks/1 month/pick a date → computed `return_on`, weekday-adjusted for 1d/3d) — Skip no longer commits immediately with no detail.
- Calendar events gain a per-meeting note textarea (`annotations["event-<id>"]`).
- The reflection card splits into read-only "Yesterday's Reflection" and an editable "Today's Reflection" (three autosaving fields, plus tappable chips built from today's done tasks that insert their title).
- `/brief` Step 0D0 reads yesterday's `closures.json` and the new `briefs/.snooze-ledger.json` before every render — closed/suppressed items disappear, snoozed items hide until `return_on`, and returning items render tagged "back from snooze" even if the live source forgot about them. When `relationships/today.json` is missing, the outreach queue now falls back to snooze-ledger returns + unclosed carryover + person/bizdev open loops instead of requiring hand-carried state.
- ChatGPT/Codex chat-native state binding: when no interactive artifact exists, the brief keeps stable item ids in Markdown and merges only explicit user actions into the same local v0.7.0 state file that `/process-brief` and cortex `/listen` read.

### Changed
- localStorage schema bumped to `0.7.0` (additive-only — 0.4.x–0.6.0 blobs still read fine). Adds `tasks[id].return_on`, `outreach_actions[id].return_on`, and `reflection: {biggest, blocked, one_thing, ts}`.
- The manual sync button is renamed "🔄 Sync brief state" (was "Sync for end-day") — it's read by `/process-brief`, `/end-day`, and `/listen` now, not just `/end-day`.
- All "run `/end-day` to capture a reflection" strings replaced with "fill in Today's reflection at the bottom of the brief" — `/end-day` is optional; the artifact and cortex `/listen` + `/morning` are the primary path.
- The OpenAI `brief` and `process-brief` skill entrypoints now document the six-section surface, v0.7.0 state, closures/snooze inputs, and `/listen` ownership instead of the retired v0.5.0 `/end-day` contract.

## [0.10.2] — OpenAI host adapter (2026-09-14)

### Added
- Native Codex/ChatGPT plugin manifest, durable `AGENTS.md` entrypoint, and an explicit OpenAI capability/degradation contract.
- GPT-discoverable skill aliases for canonical command workflows and read-only Codex role bindings where this plugin ships agents.
- Shared config-root resolution compatible with Cortex and Claude; all GPT tests use repository fixtures or temporary directories only.

## [0.10.1] — config-root precedence wording fix (2026-09-15)

### Fixed
- `README.md` config section previously implied `~/Documents/.claude-plugin-config-root` was the primary pointer file. Corrected to describe the actual precedence chain (explicit override → `CORTEX_CONFIG_ROOT` → `~/.cortex/config-root` primary → legacy fallback → default).

## [0.10.0] — absorbs `/review`, `/timeline` (cortex), `/dashboard` (ops) (2026-09-15)

Part of the "Today's Brief is every what's-going-on surface at any cadence" consolidation.

### Added
- `commands/review.md` + `skills/review/SKILL.md` — synthesized weekly digest, moved from `cortex`. Rewritten to resolve `<config-root>` via `commands/brief.md` Step A's precedence chain (the old `cortex`-specific `references/core-contract.md` reference doesn't exist in this plugin) and rewritten as a native briefing SKILL.md (the cortex-generated Codex-adapter wrapper assumed cortex's own repo layout — `AGENTS.md`, `scripts/cortex_cli.py` — which don't exist here).
- `commands/timeline.md` + `skills/timeline/SKILL.md` — chronological activity view, moved from `cortex`. Same `<config-root>` resolution fix.
- `commands/dashboard.md` + `skills/dashboard/SKILL.md` + `references/nucleus-dashboard-template.html` — rich visual Cowork-artifact stack surface, moved from `ops`. `ops` retains `/status` (terse text) and `/diagnose` (troubleshooting) — those did not move.

### Changed
- `skills/brief/SKILL.md` — "weekly summaries" pointer updated from "cortex's `/review`" to this plugin's own `/review`.

## [0.9.0] — `/setup-voice` ownership moves to Comms Desk (2026-09-15)

### Changed
- `skills/setup/SKILL.md` updated to attribute `/setup-voice` to Comms Desk instead of cortex.
- `commands/process-brief.md` `draft_reply` action now degrades gracefully with an explicit "No voice file found — using generic tone; run comms's `/setup-voice` to fix this" message when `<config-root>/memory/me/voice.md` doesn't exist, instead of silently assuming it's present.

## [0.8.0] — pipeline-analyst ownership moved to growth (2026-09-15)

### Changed
- `pipeline-analyst` / `pipeline-forecast` now live in the `growth` plugin (moved from `ops`). `/plan-tomorrow` and `/setup-plan` updated to delegate to `growth:pipeline-analyst` and report "Growth Engine not installed; pipeline analysis skipped" when growth isn't present.

## [0.7.0] — renamed to briefing (2026-09-15)

### Changed
- Renamed from `daily-brief` to `briefing` (display name: Today's Brief) as part of the 2026-09-15 Nucleus plugin rename. Old plugin ID/repo name redirects; see marketplace catalog.

## [0.6.10] — consolidation boundary hardening (2026-09-15)

### Changed
- Made Relationships the active outreach source and isolated the old weekly-outreach file behind an explicit migration-only compatibility branch.
- Standardized setup and runtime entry points on the vendor-neutral config-root resolver.

## [0.6.9] — Codex adapter synchronization (2026-09-15)

### Fixed
- Synchronized the Codex manifest with the current brief and tomorrow-planning surface.

## [0.6.8] — claude plugin eval suite (2026-09-15)

Nucleus Operating Model Refactor Phase 4 step 4.2.

### Added
- `evals/brief-natural-language/` — eval case testing the brief skill's natural-language trigger, with an `llm` grader
  checking the response acts on the natural-language request directly rather
  than asking the user to type the explicit command. Run with
  `claude plugin eval . --case brief-natural-language`; `--ablation with-without`
  (the default when the plugin resolves) reports the delta between installed
  and not — a delta near zero means the skill's description isn't matching
  natural phrasing and needs work.
- `.gitignore` — excludes `evals/results/` (per-run output, not checked in).

## [0.6.7] — Skill auto-invocation audit (2026-09-15)

Nucleus Operating Model Refactor Phase 3 step 3.7. Ritual and side-effecting
skills marked `disable-model-invocation: true` so they only run on explicit
invocation, not loose natural-language matching — the model can still be
asked to run them by name. Read-mostly, low-stakes, or high-frequency
conversational skills are left auto-invocable. Marketplace-wide this brings
model-invocable skills from ~81 to 27, under the ≤30 target audited with
`/skill-doctor`.

### Changed
- Marked `disable-model-invocation: true` on: `plan-tomorrow`, `setup`, `setup-brief`, `setup-plan`.

## [0.6.6] — /brief --tomorrow is the documented next-day entry point (2026-09-15)

Nucleus Operating Model Refactor Phase 3 step 3.5.

### Changed
- `commands/brief.md` gains a Step -1 mode dispatch: `/brief --tomorrow` (or
  clear next-day-planning phrasing) delegates the whole request to
  `commands/plan-tomorrow.md`, which remains the canonical calendar-writing
  procedure — today's artifact-rendering pipeline and tomorrow's
  calendar-block-writing pipeline are different jobs with different
  mechanisms (read-only render vs. new-event writes), so this is a routing
  packaging change, not a merge of the two procedures into one.
- `commands/plan-tomorrow.md` — fixed a pre-existing bug: Step 2C read memory
  from the hardcoded `~/Documents/Claude/memory/` path, predating the
  `<config-root>` convention. Now resolves per cortex's core-contract.
- `skills/brief/SKILL.md`, `skills/plan-tomorrow/SKILL.md`, `README.md`
  updated to describe `/brief --tomorrow` as the documented entry point with
  `/plan-tomorrow` as a direct alias.

## [0.6.5] — writing-style renamed to voice (2026-09-15)

### Changed
- `commands/process-brief.md` — reference to the `writing-style` plugin's draft
  skill updated to `voice` (Nucleus Operating Model Refactor Phase 3 step 3.4).

## [0.6.4] — surfacing-prefs.md path moved to memory/me/ (2026-09-15)

### Changed
- `commands/brief.md`, `skills/brief/SKILL.md` — `memory/surfacing-prefs.md` reference updated to `memory/me/surfacing-prefs.md`, per the Nucleus Operating Model Refactor Phase 2 scopes restructure (surfacing preferences are personal, not org-shared). No behavior change beyond the path.

## [0.6.3] — Identity/voice moved to memory/me/ (2026-09-15)

### Changed
- Path references updated from `<config-root>/identity.md` / `<config-root>/voice.md` to `<config-root>/memory/me/identity.md` / `<config-root>/memory/me/voice.md`, per the Nucleus Operating Model Refactor Phase 2 scopes restructure (identity/voice are personal, not org-shared facts). No behavior change beyond the path.

## [0.6.2] — OpenAI host adapter (2026-09-14)

### Added
- Native Codex/ChatGPT plugin manifest, durable `AGENTS.md` entrypoint, and an explicit OpenAI capability/degradation contract.
- GPT-discoverable skill aliases for canonical command workflows and read-only Codex role bindings where this plugin ships agents.
- Shared config-root resolution compatible with Cortex and Claude; all GPT tests use repository fixtures or temporary directories only.

## [0.6.1] — Fix D2a state mirror: allowlisted MCP write tool + honest degraded mode (2026-07-07)

Coordinated with cortex v4.13.2. Root-caused by inspecting the Cowork artifact sandbox bridge (`coworkArtifact.js` preload + main-process handlers): the 0.6.0 auto-mirror **never worked** — it failed silently at three independent layers, every day, so no `.state.json` was ever written and `/end-day` always fell back to asking.

### Fixed — auto-mirror uses the sandbox's real mechanism

`window.cowork.callMcpTool` only reaches tools that are (a) fully qualified `mcp__<server>__<tool>`, (b) declared in the artifact's `mcp_tools` allowlist at `create_artifact`/`update_artifact` time, and (c) connected to Cowork as MCP servers. 0.6.0 called a malformed name (`fs__write_file`), declared no allowlist, and no such tool existed. Now:

- **`/brief` Step 3.0 (new):** resolves a file-write MCP tool from the session (canonical: `mcp__filesystem__write_file`), **verifies it by writing the day's `.state.json` once** (empty blob if missing — so `/end-day` always finds a state file, even on a zero-action day), declares it via `mcp_tools` on the create/update call, and injects it into the template as `{{FS_WRITE_TOOL}}` + absolute `{{STATE_MIRROR_PATH}}`.
- **Template `mirrorState()`:** calls the injected tool, and checks the bridge's `{isError}` result — `callMcpTool` does not throw on tool errors, which is how 0.6.0's failure stayed invisible.
- **`cowork-artifact-meta`** now lists exactly the tools the HTML calls (share/import re-grant surface), not the unused calendar/email/CRM set.

### Added — honest degraded mode when no write tool is connected

- Persistent status banner ("⚠️ Auto-sync unavailable — click 🔄 Sync for end-day before you close") shown on load and after any failed mirror, instead of silence.
- `/process-brief` gains the **paste path**: user clicks 🔄 Sync for end-day, pastes the blob, the command validates it and writes `.state.json` itself. (Same path added to `/end-day` Step 2c.0 in cortex v4.13.2.)
- `/setup-brief` Section 7 (new): optional auto-sync enablement — walks the user through adding a filesystem MCP server scoped to `<config-root>` to the Claude desktop app.

### Notes

- localStorage `schema_version` stays `0.6.0` — the blob shape is unchanged; only the transport out of the sandbox changed.
- New template tokens: `{{FS_WRITE_TOOL}}`, `{{STATE_MIRROR_PATH}}`.

## [0.6.0] — Daily-Brief Improvement Spec (D1–D4): sandbox-safe controls, state mirror, reprioritize (2026-07-03)

Implements the daily-brief items of the Daily-Brief Improvement Spec (2026-07-02). Coordinated with cortex v4.13.1.

### Fixed — sandbox-safe action controls (D1)

In the Cowork artifact iframe, **Delegate / Skip / Not important** were dead buttons — they called browser `prompt()`/`confirm()`, which the sandbox silently blocks. All native dialogs removed from `references/brief-artifact-template.html`:
- **Delegate** → inline `.mini-form` with a text input ("Delegate to whom?") + OK/Cancel (OK requires non-empty input).
- **Skip** → inline `.mini-form` with a duration `<select>` (1d / 3d / next week) + OK/Cancel.
- **Not important** → two-tap confirm (button relabels to "🚫 Tap again to confirm" for 4s; second tap commits). No dialog.
- All paths funnel through a single `commitTask(row, action, detail)` writing the existing localStorage shape. A template-wide invariant comment now forbids `prompt()`/`confirm()`/`alert()`.

### Added — state mirror so `/end-day` can read brief state (D2a)

Cowork exposes no widget-context handle for *persisted* artifacts, so brief clicks were invisible to the close and completed items resurfaced in the next brief. The artifact now mirrors its full localStorage blob to `<config-root>/briefs/<date>.state.json` on every action (via `window.cowork.callMcpTool` when available, else a visible **"Sync for end-day"** button that copies the blob). `/end-day` Step 2c and `/process-brief` read this file first. (The `/end-day` explicit fallback gate for the unreadable case ships in cortex v4.13.1 — D2c.)

### Added — on-the-fly reprioritize (D3)

Each task row now has a P0/P1/P2 priority toggle. It merges `{ priority, reprioritized: true }` into the same `tasks` map without clobbering any disposition `action`; `/end-day` routes it as a source-node priority edit and carries it into tomorrow's ordering. An entry may now have a `priority` with no `action`.

### Changed — schema_version 0.6.0 + template hygiene (D4)

- `schema_version` bumped to `0.6.0` (additive over 0.5.0 — `tasks` entries gain optional `priority` / `reprioritized`; 0.5.0 blobs read unchanged; `tasks_checked` back-compat mirror retained).
- `.item-tag.p2` styling kept in the canonical template — briefs now legitimately carry approved P2 rows. `/brief` allows user-approved P2 tasks (no auto-promotion).
- Render discipline tightened: all `{{PLACEHOLDER}}` tokens must be resolved or their block stripped; the HOW-TO comment block is static and must not leak example prose into a generated artifact.

## [0.5.0] — End-Day Routine Improvement Spec: 5-section brief, richer actions, surfacing-prefs filter (2026-06-08)

Implements Part A of the End-Day Routine Improvement Spec. Coordinated with cortex v4.13.0.

### Changed — canonical brief is now 5 fixed sections (was 6)

`references/brief-artifact-template.html` rebuilt from Zach's hand-built reference prototype. Fixed section order, identical formatting whether produced by `/brief` or cortex `/end-day` pre-stage:

1. **Center of Gravity** — accent banner, the single most important thing (from yesterday's "one thing that has to move" + top P0). Not interactive.
2. **Calendar Block** — visual timeline strip (8a–6p, blocks positioned by time, color-coded meeting/focus/personal/open) + written block list with per-meeting notes (context / why this matters / last touch from the linked person/client node).
3. **Priority Tasks** — P0/P1 only. Richer per-row actions replace the bare checkbox: ✓ Done · 👉 Delegate (→ who) · ⏭ Skip (→ how long) · 🚫 Not important · 📝 Annotate. Progress bar driven by `done`.
4. **Outreach Queue** — tiered (today / this week / backlog), per-contact actions (Sent / Nudge / Booked / Skip / Let go) + an **optional** category quick-tag (bucket + value-add chips; signal auto-fills from the pipeline entry).
5. **Yesterday's Reflection** — read-only, from yesterday's `## Reflection`.

The old "inbox action items" and "drafts awaiting approval" sections are gone from the canonical surface; the brief is the working surface — mining/drafting happen in `/process-brief` + `/end-day`.

### Template — reconciled to the spec-v2 reference layout (visual source of truth)

`references/brief-artifact-template.html` is now based on the handoff `brief-artifact-template.v2.html` / `todays-brief.reference-2026-06-09.html` (the stated visual source of truth), not the earlier hand-built draft:
- Visual calendar strip is built in JS from a `BLOCKS` array (`{{TL_BLOCKS_JSON}}`, decimal-hour `{s,e,label,cls}` with cls meeting/focus/personal) + `{{TL_START_HOUR}}`/`{{TL_END_HOUR}}` — the skill fills the array rather than emitting pre-positioned divs.
- v2 token scheme (`{{DATE_LONG}}`, `{{CENTER_OF_GRAVITY}}`, `{{EVENT_*}}`, `{{TASK_*}}`, `{{CONTACT_*}}`, `{{REFLECT_*}}`, `{{DATE_ISO}}`, `{{FOOTER_NOTE}}`) + a tokenized `cowork-artifact-meta` block (`{{META_DESCRIPTION}}` / `{{META_MCP_TOOLS}}` / `{{META_MCP_SERVERS}}`).
- Outreach category selects (bucket/signal/value-add) are **always visible**; signal auto-fills by emitting the matching `<option>` first. Outreach buttons are Sent / Nudge / Skip / Let go (Booked dropped from the default render to match the reference; `booked`/`dead` remain reader-accepted synonyms).
- Preserved contracts: per-task annotation textarea (📝 Annotate toggle) keyed by `data-item-id`; `schema_version:"0.5.0"` + `last_interaction_at`; `tasks_checked` back-compat mirror written on every `done`; the research link (below); target_date race guard owned by the skill.

### Added — research link per outreach contact

Each outreach row now shows a research link next to the name — a "🔗 LinkedIn" link when a profile URL is known (from the contact's cortex person/bizdev node or the pipeline entry), else a "🔍 Research" link built as a LinkedIn people-search (or web search) from name + company. Always non-empty so every contact is one click from prep. New template tokens `{{OUTREACH_LINK}}` / `{{OUTREACH_LINK_LABEL}}`; the markdown twin includes a `[research](url)` link too.

### Added — surfacing-prefs filter (suppression learning)

`/brief` now reads `<config-root>/memory/surfacing-prefs.md` (Step 0D) and **filters priority tasks + outreach against the Do-not-resurface list and noise rules before render**. Suppressed items never appear; noise-class items never reach P0/P1. Closes the "brief resurfaces items I've ignored for weeks" complaint.

### Changed — localStorage contract → schema_version 0.5.0 (breaking)

One JSON blob per day at `brief-YYYY-MM-DD`:
- `tasks: {id: {action: done|delegate|skip|not_important, detail, ts, name}}` (was `tasks_checked: {id: bool}`)
- `annotations: {item_id: free-text}`
- `outreach_actions: {id: {name, action: sent|skip|nudge|let_go|booked|dead, bucket, signal, value_add, detail, ts}}`
- `last_interaction_at`

Back-compat: readers map a legacy `tasks_checked` `true` → `{action:"done"}`. `/process-brief` and cortex `/end-day` updated to read the new shape.

### Changed — `/process-brief` handles the new action types

Reads the v0.5.0 blob; routes task actions (done→CRM COMPLETED, delegate→delegatee task, skip→defer, not_important→log for `/end-day` suppression) and outreach actions (sent/nudge→touch, booked→prep task, let_go/dead→log). Intra-day actor; durable memory write-backs + suppression learning are owned by cortex `/end-day` Step 2c.

### Notes

- Markdown twin at `<config-root>/briefs/YYYY-MM-DD.md` mirrors the 5 sections and footers the filtered-item count.
- `/brief` reads `briefs/<date>.seed.json` (written by `/end-day` Steps 4.5/4.6) to seed tomorrow's priorities/outreach.

## [0.4.2] — Artifact race serialization + stale-refs cleanup (2026-05-28)

Followup to v0.4.1 completing the deferred items from the v0.4.0/0.4.1 review punch list. Coordinated with cortex v4.12.3 + relationships v0.2.3.

### Added — Artifact race serialization via target_date metadata

`/brief` Step 3 and cortex `/end-day` Step 5 both write to artifact id `todays-brief`. v0.4.0 had no race protection — last-write-wins could produce confusing state ("artifact shows tomorrow's content labeled with today's date").

v0.4.2 adds `target_date` field on artifact metadata:
- `/brief` writes `target_date: today_local`.
- cortex `/end-day` Step 5 pre-stage writes `target_date: tomorrow_local`.
- Before any update, both readers check existing metadata.target_date. If conflict (existing != intended), surface to user with proceed/abort prompt rather than silent overwrite.
- Same-date overwrites preserve annotation + tasks_checked state per existing Step 3a logic.
- Metadata also carries `schema_version: "0.4.2"` so future readers can detect.

### Changed — Stale-references sweep (continuation from v0.4.1)

Three more files now use current plugin names:
- `commands/setup-brief.md` — Section 1 enable-list, Section 2 sort defaults, and intro paragraph all reference `relationships` (v0.2.0+) with legacy weekly-outreach fallback note.
- `commands/plan-tomorrow.md` — Step 0 companion plugins extract list, Step 2E outreach plan check rewritten to prefer `relationships` first.
- `commands/process-brief.md` — description, Step 2 classification table, Step 3 draft_outreach routing, and Step 3.6 association handling all route to `relationships` `/draft-touchpoint` and `/touchpoint` instead of legacy weekly-outreach.

### Acceptance

- [ ] Artifact metadata.target_date check before overwrite.
- [ ] No live-plugin references to weekly-outreach / bizdev-outreach in setup-brief, plan-tomorrow, process-brief, brief. Only migration-context references remain.
- [ ] `plugin.json` bumped to 0.4.2.

---

## [0.4.1] — Canonical localStorage shape lock + brief.md / process-brief.md alignment (2026-05-28)

Same-day patch fixing the CRITICAL localStorage-shape mismatch surfaced by post-ship review: v0.4.0 described the state shape three different ways across `brief.md:184` (per-task sub-keys), `brief.md:208-214` (JSON blob), and `process-brief.md:41` (nested key path). UIs would have hit silent state-not-found errors.

### Fix

- **Canonical shape locked: single JSON blob at key `brief-YYYY-MM-DD`** containing `{schema_version: "0.4.1", tasks_checked: {<task_id>: bool}, annotations: {<item_id>: str}, outreach_tier_collapsed: {...}, last_interaction_at: iso8601}`. No per-task sub-keys; no nested namespaces.
- **`brief.md` Section 4 corrected** — checkbox state path is now described as "the single JSON-blob localStorage entry described below" (was the per-task sub-key form).
- **`brief.md` Interactive state contract section rewritten** with the canonical shape + the exact JS incantation for reading: `JSON.parse(localStorage.getItem("brief-YYYY-MM-DD") || "{}")`.
- **`process-brief.md` Step 1 rewritten** with the v0.4.1 canonical shape (was the v0.4.0 nested-key description).
- **`schema_version: "0.4.1"` field added** so future readers can gate compatibility. Missing → treat as v0.4.0 (pre-canonical-lock).

### Stale-reference cleanup

- **`brief.md` Section 4 outreach queue:** replaced `weekly-outreach` plugin reference with `relationships` v0.2.0+ (reads from `<config-root>/relationships/today.json`); kept `weekly-outreach` fallback path for migration grace.

### Coordinated with cortex v4.12.2

- Cortex `/end-day` Step 4.0 (NEW in v4.12.2) reads `state.tasks_checked` and `state.annotations` via `mcp__cowork__read_widget_context` using the v0.4.1 canonical shape. Sanitizes annotations (paraphrases, doesn't quote verbatim) before writing to reflection.

### Coordinated with nucleus contracts.md

- contracts.md row for `mcp__cowork__update_artifact(id: "todays-brief")` updated with the canonical localStorage shape + data-flow trace ("annotation content may transit through browser localStorage → cortex /end-day Step 4.0 → reflection → committed memory; /end-day sanitizes").

### Not in this release

- Drag-to-reorder, bulk-action toolbar — still v0.5 candidates.
- `process-brief.md` Step 3.6 (mark-complete in CRM) unchanged — already canonical.

---

## [0.4.0] — Interactive brief + canonical 6-section format (2026-05-28)

Closes the brief-interactivity observation logged 2026-05-21 in workstream/nucleus-improvements: "the brief is read-only today; it should be a working surface — check off items, annotate inline, de-prioritize, and have state feed `/end-day`."

### Added — interactive priority tasks
- P0 tasks now have checkboxes keyed by `task-<task_id>`.
- Checkbox state persists in browser localStorage under `brief-YYYY-MM-DD.tasks_checked`.
- Sticky header includes a progress bar reflecting checked-off ratio in real time.
- Only P0 tasks are shown in this card — P1+ are excluded to reduce clutter.

### Added — tiered bizdev outreach queue
- Outreach items grouped into 4 collapsible tiers: Today / Next week (≤ +7d) / Early next month (≤ +35d) / Backlog.
- Each tier collapses independently; collapsed state persists in `brief-YYYY-MM-DD.outreach_tier_collapsed`.
- Empty tiers hidden; whole card hidden if all tiers empty.

### Added — day-at-a-glance timeline strip
- Horizontal time strip (8am–6pm scale) above the meetings card.
- Meeting blocks placed by time; click jumps to corresponding meetings-card item.

### Changed — sticky header
- Date badge, generated-at timestamp, total counts line, progress bar.
- Sticky on scroll.

### Changed — canonical artifact id
- Artifact id is ALWAYS `todays-brief`. Both `/brief` and cortex `/end-day` Step 5 reference the same persistent surface. Closes the format-inconsistency observation from 2026-05-21.

### Changed — /process-brief reads checked dictionary
- Step 1 reads both annotations AND `tasks_checked` from widget context.
- New Step 3.6: for every checked-off task, queue HubSpot status: COMPLETED with batch confirmation table.

### Cortex contract (cortex v4.12.0)
- Cortex `/end-day` Step 4 reads the checked dictionary via `read_widget_context`. The brief feeds `/end-day` — closes the working-surface loop.
- Cortex `/end-day` Step 5 references this v0.4.0 format as canonical render target.

### Canonical 6-section format (locked)
1. Sticky header (always visible)
2. Day-at-a-glance timeline strip (always visible)
3. Meetings card (read-only; hide if empty)
4. Priority tasks card (interactive — P0 only, checkboxes + progress bar; hide if empty)
5. Bizdev outreach queue (tiered; hide if all tiers empty)
6. Yesterday's reflection (read-only; always visible — placeholder if missing)

### Out of scope for v0.4
- De-prioritize on-the-fly (drag to reorder)
- Multi-day state persistence (rotates by date)
- Bulk-action toolbar

---

## [0.3.0] — Cleanup pass: remove brief overhead (2026-05-16)

### Why this exists
Real-user feedback: `/brief` and `/process-brief` "feel like overhead" — the artifact suggests there's lots to act on, but most of the annotation fields don't route to anything actionable. Empty motions train you to ignore the ritual. This release cuts the no-op surfaces so what's left is the actionable spine.

### Removed
- **Section 7 (end-of-day prompts) is gone from `/brief`.** Three reflection textareas at brief-generation time were dead weight — you don't fill them until end-of-day, and only after running `/end-day`. Reflection capture is now owned by cortex `/end-day` Step 4 (which appends a `## Reflection` section to the day's brief markdown). Tomorrow's `/brief` Section 6 reads from there.
- **Meeting annotation textareas removed.** Meeting cards are now read-only context cards. The old `add_talking_point` annotation appended a bullet to the markdown snapshot — not useful enough to justify a textarea per meeting. Use cortex `/recall <person>` for prep context instead.
- **`add_talking_point` action removed from `/process-brief` classifier.** Three real actions remain (`draft_reply`, `reschedule_task`, `draft_outreach`) plus `dismiss` and `clarify`.

### Changed
- **Empty sections now auto-hide in the artifact.** If you have zero meetings, the meetings section doesn't render at all. Same for inbox, tasks, outreach. The brief shrinks to what's actually present today instead of carrying empty placeholders.
- **Section 5 (drafted replies awaiting approval) hides when empty.** Only renders after `/process-brief` has produced drafts today.

### Migration
- No user action required. Re-running `/brief` regenerates the markdown snapshot and artifact in the new shape.
- Yesterday's brief Section 7 entries (if any) are still preserved in their markdown snapshots — the v0.3.0 brief just doesn't generate new ones.
- `daily-brief.user-context.md` is unchanged; no setup migration.

### Why this matters
The brief should be a working surface where every visible item is something you can act on. Empty annotation fields with no downstream action erode trust in the artifact. After this release, what's on-screen is what the system can actually do — and the ritual stops feeling like overhead.

## [0.2.0] — Absorbed plan-tomorrow (2026-05-12)

### Added
- **`/plan-tomorrow` command + skill folded in from the deprecated standalone plan-tomorrow plugin.** Same data sources (CRM tasks, cortex memory, inbox action items, calendar) the daily-brief was already pulling — different verb, different output (creates calendar blocks for the next business day). Pulls together the daily ops loop in one plugin instead of two.
- **`/setup-plan` command + skill** moved alongside, configures /plan-tomorrow's working hours, CRM ownership, calendar conventions.
- **User-context backward compatibility.** /plan-tomorrow continues reading `<config-root>/plugins/plan-tomorrow.user-context.md` exactly as it did in the standalone plugin — no migration required for existing users.

### Why this matters
Daily-brief and plan-tomorrow shared ~90% of their data sources. Two plugins for one ops loop added decision cost ("which do I run?") without adding capability. Folding them keeps both verbs (today's working surface + tomorrow's calendar planning) but reduces the marketplace catalog by one and clarifies the mental model.

The standalone `BrightWayAI/plan-tomorrow` GitHub repo is being archived (read-only). Anyone who had it installed via the marketplace will see the deprecation notice; new installs should use daily-brief.

## [0.1.0] — Initial release (2026-05-12)

### Added
- Daily-brief plugin — live daily working surface as a Cowork artifact, with a per-day markdown snapshot for audit.
- **`/brief`** — pulls calendar, inbox action items, CRM priority tasks, outreach queue, yesterday's reflection. Renders an HTML artifact titled "Today's Brief" with a `<textarea>` per item for annotations. Writes a markdown snapshot to `<config-root>/briefs/YYYY-MM-DD.md`. Read-only across all sources.
- **`/process-brief`** — reads the artifact's annotation values via `mcp__cowork__read_widget_context`. Two-stage triage: Haiku-class classifier assigns each annotation to a normalized action (`draft_reply`, `reschedule_task`, `add_talking_point`, `dismiss`, `clarify`); Sonnet-tier synthesis only runs on drafting actions. Drafts go to Gmail; CRM tasks get rescheduled; meeting talking points get appended to the markdown snapshot.
- **`/setup-brief`** — captures section toggles, sort defaults, empty-state behavior, annotation placeholder hints, optional auto-run schedule. Writes results to `<config-root>/plugins/daily-brief.user-context.md`.
- **HTML artifact template** at `references/brief-artifact-template.html` — seven sections (meetings, inbox, tasks, outreach, drafts-awaiting-approval, yesterday's reflection, end-of-day prompts). Each section's items render with their own `<textarea>` keyed by item ID. A "Process all annotations" button calls `window.sendPrompt` to trigger `/process-brief` from inside the artifact.
- **Cross-plugin integration** — pulls inbox items from `inbox-triage` (Phase 2 plugin) when installed; falls back to direct Gmail otherwise. Pulls outreach queue from `weekly-outreach` when installed. Pulls meeting attendee context from cortex `person/` and `client/` nodes when available.
- **Same-day annotation preservation** — re-running `/brief` on the same day reads existing annotation textareas via `read_widget_context` and pre-fills the new render with prior annotation values where item IDs still match.
- **Platform-aware** — works in both Cowork (full artifact lifecycle) and Claude Code (markdown snapshot only; a single clear message explains the artifact-tool limitation).

### Why this exists
Phase 1 of SECOND-BRAIN-V2-SPEC. The brief is the surface that turns cortex memory + connector context into action. Before this plugin, cortex memory existed and the per-domain plugins existed, but there was no daily working surface that pulled it all together. Now there is.
