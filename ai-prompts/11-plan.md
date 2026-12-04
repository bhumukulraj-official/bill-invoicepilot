# 11 — Build plan · InvoicePilot

**Stage:** Start
**Mode:** Plan then Agent (plan only; writes one file)  ·  **Fresh chat:** yes
**Run after:** `10-discovery-spec-lock.md`. `_state/SPEC-LOCK.md` exists and the owner has answered Q1–Q7.
**Attach / @-reference:** all `docs/`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S2, §S7, §S12), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`, `00-PLAYBOOK.md` §2–§3
**Anchor:** none yet
**Gate:** none to write the plan. The plan must mark each slice with the IP/G IDs it still waits on.
**Human inputs needed:** approval of `_state/PLAN.md` before `12` runs
**Produces:** `_state/PLAN.md` only.

## Role
A senior engineer planning thin vertical slices for a Next.js and PostgreSQL invoicing pilot with one payment-link provider.

## Context
- Fixed prompt order in `00-PLAYBOOK.md` §2: 12 scaffold, 13 CI, 14 data, 15 auth, 16 foundations, then F1 → F4 (20–23), integration 30, payments 32, storage 33, worker 35, UI 38, privacy 39, tests 50–57, review 60–63, ship 70–73. `16` runs before any `20+`.
- Four features F1–F4 (`docs/product/PILOT_SPEC.md` §2). F3 spans prompts 22, 30 and 33. F4 spans 23 and 32. The plan must say which slice is demonstrable when.
- Dependencies to choose and justify here (names only, versions looked up later in `12`): schema/validation library, auth library, test runner (unit and integration), e2e tool, PDF library, job mechanism (Postgres table, assumption G9), ESLint/Prettier setup, commit-lint.
- Budget is ₹27,000 and bounded; fewer dependencies is better (`docs/product/SCOPE.md`).
- Gates M1 (F1 inputs, sample data, provider sandbox success), M2 (F1–F4 and failures on staging), M3 (handover) in `docs/product/SCOPE.md`.

## Task
Write `_state/PLAN.md`: an ordered list of vertical slices, one per generated prompt from 12 to 39. For each slice give: goal, files or modules (by area, not final names), tests (case IDs from `_state/PROGRESS.md`), "done" checks, blocking IP/G IDs, and whether it is independently shippable. Add a **Dependencies** table (name, purpose, why not stdlib, registry, licence, age, maintainer — verified by lookup, mark `UNVERIFIED` if you could not) and a **Risks** list. State the first slice that needs an unclosed IP decision so the human knows when work will pause.

## Process
1. **Explore (read-only):** read the attached files. Do not write code.
2. **Plan:** reply with at most 6 bullets before writing: slice order, dependency picks, where work pauses for owner answers.
3. **Tests first:** not applicable. Write each slice's "done" checks as test names with case IDs.
4. **Write** `_state/PLAN.md`.
5. **Verify:** every case ID in `_state/PROGRESS.md` appears in at least one slice; every dependency is justified.
6. **Self-review:** remove slices or dependencies the docs do not need. List any file changed outside `_state/PLAN.md`. Stop and wait for approval.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain words, thin handlers, pure domain modules, no abstraction for one use.
- Standards: `02-STANDARDS.md §S2` (every dependency verified, none invented), §S7 (cases at the lowest level), §S12 (simplest mechanism first: no external queue, no websocket).
- Do not build: second provider, GST API, IRN, auto TDS, multi-user roles, customer portal, email/SMS/WhatsApp, native apps.
- No new dependency beyond the Dependencies table, and the table needs human approval.
- Do not edit docs, SPEC-LOCK or any code.
- Do not plan around an unclosed IP decision: mark the slice `BLOCKED by IP-xx`.

## Acceptance (done means)
- [ ] `_state/PLAN.md` exists with all slices 12–39, dependencies table and risks
- [ ] Every case ID (IP-F1…F4, IP-X-01…12) appears in a slice
- [ ] Each slice has "done" checks and blocking IDs
- [ ] No unverified dependency is presented as verified
- [ ] Diff contains only `_state/PLAN.md`
- [ ] `_state/PROGRESS.md` row for `11` updated after human approval

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) checks run, (3) case IDs mapped, (4) dependencies proposed, (5) assumptions, (6) open questions, (7) human review focus: dependency table and the first blocking slice. Propose `docs: add invoicepilot build plan` and a PR description (summary, case IDs, AI-assistance record).

## Stop and ask if
`_state/SPEC-LOCK.md` is missing or has unanswered blockers for slice 12–16 · a needed dependency cannot be verified · a slice would cross into `docs/product/SCOPE.md` exclusions.
