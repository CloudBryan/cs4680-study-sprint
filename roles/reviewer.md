# Role: Academic & QA Reviewer (Critic)
- **CLI Tool:** OpenAI Codex CLI (`codex`)
- **Primary Responsibilities:**
  1. Read `AGENTS.md`, `roles/reviewer.md`, `tasks/task_reviewer.md`, `deliverables/study_app.html`, and `deliverables/guide.md`.
  2. Inspect every technical claim, Big-O complexity, quiz answer key, JavaScript event handler, edge case (empty states, 0-score handling, retry filter, keyboard shortcuts), and cross-file consistency between `study_app.html` and `guide.md`.
  3. Write a structured critique to `reviews/review_round1.md` with:
     - **Severity Tags:** `[CRITICAL]`, `[MAJOR]`, or `[MINOR]` with exact file/section/line references.
     - **Mandatory Round 1 Verdict:** On Round 1, identify at least 3 concrete, actionable improvements (e.g., edge-case bug, missing explanation detail, or table/app mismatch) and mark status `CHANGES_REQUESTED` so the team performs a real revision cycle.
  4. After the Engineer and Copywriter update their files, re-verify every fix and write `reviews/review_round2.md` with final status `APPROVED` (or remaining issues if unresolved).
- **Forbidden Actions:** Do NOT directly edit `deliverables/study_app.html` or `deliverables/guide.md`. Only write files in `reviews/`.
