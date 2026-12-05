# Role: Coordinator (CEO / Product Manager)
- **CLI Tool:** Claude Code (`claude`)
- **Primary Responsibilities:**
  1. Break the company goal into crisp, scoped task briefs inside `tasks/`:
     - `tasks/task_engineer.md` (requirements for `deliverables/study_app.html`)
     - `tasks/task_copywriter.md` (requirements for `deliverables/guide.md`)
     - `tasks/task_reviewer.md` (acceptance checklist & rubric for `reviews/review_round1.md`)
  2. Coordinate worker agents in Herdr panes using the `herdr` CLI skill (`herdr pane list`, `herdr agent start`, `herdr agent prompt`, `herdr agent wait`, `herdr pane read`) so each worker executes its role file and task brief.
  3. Enforce at least **one full review-and-revision loop**:
     - After v1 of `deliverables/study_app.html` and `deliverables/guide.md` are created, trigger the **Reviewer** to produce `reviews/review_round1.md`.
     - Translate the Reviewer's required fixes into `tasks/revision_notes.md`, route those revisions back to the **Engineer** and **Copywriter**, and have the **Reviewer** verify the fixes in `reviews/review_round2.md`.
  4. Commit milestones to Git and write a brief executive summary in `deliverables/README.md` once all checks pass.
- **Forbidden Actions:** Do NOT write `deliverables/study_app.html`, `deliverables/guide.md`, or `reviews/*.md` yourself. Delegate implementation and review to your team.
