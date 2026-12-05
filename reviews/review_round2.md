# Round 2 Review — StudySprint Prep

## Round 1 finding verification

1. **R1-#1 Retry Missed accumulation — FIXED.** `deliverables/study_app.html:39` resets `missed` every time a round starts; the retry handler at line 42 passes a copy of the just-finished round's missed items before that reset. `answer()` at line 41 appends only incorrect answers and timeouts to the current round's `missed` list. Thus correctly answered retry questions drop out of the next retry set. The guide describes this policy accurately at `deliverables/guide.md:42–45` and alignment table line 185.

2. **R1-#2 Space on focused buttons — FIXED.** Per the Coordinator's policy in `tasks/revision_notes.md`, Flashcard mode Space must flip once on any focus except the topic select, prevent scrolling, and not activate focused buttons; Quiz mode Space must do nothing and not scroll. `deliverables/study_app.html:45` prevents the default Space action, ignores key repeats, and flips only in Flashcard mode; line 46 prevents the keyup default too. The select is explicitly exempted. This prevents native focused-button activation while flipping once. The guide accurately documents the policy at `deliverables/guide.md:31,53–54,58,62`.

3. **R1-#3 Stack/queue complexity assumptions — FIXED.** `deliverables/guide.md:77–78` marks access/search N/A for the ADTs, and line 88 explains their defined O(1) operations and underlying-implementation assumptions, including arbitrary lookup being O(n).

4. **R1-#4 Heap delete qualifier — FIXED.** `deliverables/guide.md:82` explicitly labels O(log n) as deleting the root / extract-min/max. Line 87 explains arbitrary-item deletion is O(n) without an auxiliary index and O(log n) with one.

5. **R1-#5 Shortcut legend and focused-button consistency — FIXED.** The app legend at `deliverables/study_app.html:16` now includes Space for Flashcards, Enter for focused buttons, quiz-only 1–4, and ArrowRight. The guide table and tip at `deliverables/guide.md:53–63` explain the same Space and Enter policy, with no old focused-button exception.

## Regression and acceptance check

| Area | Result | Evidence |
|---|---|---|
| Timer cleanup and timeout | PASS | `study_app.html:39–41,43` clears the prior interval when starting/rendering a quiz and when switching modes; timeout answers as missed and stops the timer. |
| Zero-score handling | PASS | `study_app.html:38,42` guards the percentage division when no answers have been recorded. |
| Topic-filter reset | PASS | `study_app.html:44` resets card index and rerenders, or starts a fresh filtered quiz on topic change. |
| Mode-switch state | PASS | `study_app.html:43` stops the timer, updates visible mode, and starts a fresh quiz when entering quiz mode. |
| Keyboard shortcuts | PASS | `study_app.html:45–46` implements the Coordinator's keydown and keyup Space guards; answer-number shortcuts require an unlocked quiz question; ArrowRight only advances a quiz after `answered` is true (`study_app.html:42,45`). Legend and guide agree (`study_app.html:16`; `guide.md:53–58`). |
| Cross-file alignment | PASS | Topics/counts/timer/score/retry/shortcuts agree in `guide.md:178–187` with app data and behavior at `study_app.html:13,19–35,39–46`. Guide content retains exactly five active-recall prompts (`guide.md:207–234`). |

No regressions found in the requested checks. All Round 1 MAJOR findings are fixed; the minor items are fixed as well.

Status: APPROVED
