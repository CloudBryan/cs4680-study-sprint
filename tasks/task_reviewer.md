# Task Brief: Reviewer — `reviews/review_round1.md` and `reviews/review_round2.md`

**Owner:** Reviewer (codex) · **Write scope:** `reviews/*` only.
**Read first:** `AGENTS.md`, `roles/reviewer.md`, this file, `tasks/task_engineer.md`, `tasks/task_copywriter.md`, `deliverables/study_app.html`, `deliverables/guide.md`.

## Acceptance checklist & rubric
Score each area PASS / FAIL with evidence.

### A. study_app.html — functionality
- [ ] Single file, zero external dependencies/network requests; works via `file://`.
- [ ] 3 topics with exact names; "All" filter; filter change resets state.
- [ ] Flashcard Flip Mode ↔ Timed/Scored Quiz Mode switch with no leaked timers/state.
- [ ] ≥ 12 flashcards, ≥ 10 MCQs (≥ 3 per topic), 4 choices each, explanation for **every** choice.
- [ ] Per-question timer; timeout counts as missed.
- [ ] Live score; 0-answered shows no `NaN`/divide-by-zero.
- [ ] Retry Missed works and has an empty state.
- [ ] Shortcuts: `Space` flip (no page scroll / double trigger), `1`–`4` answer, `ArrowRight` next; ignored after answer is locked; legend visible.
- [ ] End-of-quiz summary; responsive at 375 px; visible focus styles.

### B. Academic accuracy
- [ ] Every Big-O claim in both files is correct (best/avg/worst/space).
- [ ] Every quiz answer key is correct; explanations are accurate.
- [ ] OS concepts (Coffman conditions, scheduling, paging, mutex vs semaphore) are correct.

### C. guide.md — content
- [ ] Launch brief: value prop, audience, workflows, shortcut table.
- [ ] Data structure, sorting/search, and OS tables complete.
- [ ] Exactly 5 active-recall prompts with answers.

### D. Cross-file consistency
- [ ] Topic names, item counts, timer length, shortcuts, and features in guide.md match the app exactly.
- [ ] Complexity values agree between app and guide.

## Round 1 output — `reviews/review_round1.md`
- Findings tagged `[CRITICAL]` / `[MAJOR]` / `[MINOR]`, each with file, section, and line reference plus a concrete, actionable fix and which role owns it (Engineer / Copywriter).
- At least 3 concrete actionable improvements.
- Final line: `Status: CHANGES_REQUESTED`.

## Round 2 output — `reviews/review_round2.md` (only when asked by the Coordinator)
- Re-verify each Round 1 finding against `tasks/revision_notes.md`: mark FIXED / NOT FIXED with evidence (line refs).
- Note any regressions.
- Final line: `Status: APPROVED` only if all CRITICAL and MAJOR items are fixed; otherwise `Status: CHANGES_REQUESTED` with remaining items.

Do NOT edit `deliverables/*`, `roles/*`, or `tasks/*`. Do not run git commits — the Coordinator commits.
