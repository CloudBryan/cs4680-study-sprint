# Revision Notes — Round 1 → v2

Source: `reviews/review_round1.md` (Status: CHANGES_REQUESTED). All 5 findings are in scope for v2.

## Coordinator decisions (binding for both roles)
- **Space policy:** In **Flashcard Flip Mode**, `Space` always flips the current card exactly once, regardless of which element has focus (except the topic `<select>`), calls `preventDefault()` so the page never scrolls, and never activates a focused button. `Enter` activates focused buttons. In **Quiz Mode**, Space has no shortcut role (it does nothing and does not scroll the page).
- **Retry Missed policy:** Each Retry Missed round contains **only the questions missed in the most recent round**, including timeouts. Questions answered correctly in a retry round are dropped from the next retry set. When the latest round had zero misses, Retry Missed shows the friendly "nothing to retry" empty state, or the button is disabled with that message.

## Engineer — `deliverables/study_app.html`
1. **[MAJOR] R1-#1 Retry Missed accumulation** (`study_app.html` ~lines 39–42): track misses per round. Starting a normal quiz clears the list. Starting a retry seeds the round from the previous round's misses, and only that round's misses become the next retry set. Check: miss Q1 and Q2, retry, answer both correctly → Retry Missed shows the empty state.
2. **[MAJOR] R1-#2 Space on focused button** (~line 45): implement the Space policy above. Check: click "Next →", press Space → card flips and does not advance; page doesn't scroll.
3. **[MINOR] R1-#5 Legend** (line ~16): update the visible shortcut legend to read: `Space = flip card (Flashcards) · Enter = press focused button · 1–4 = choose answer (Quiz) · → = next card or question`.
4. Update the top-of-file HTML comment if counts or shortcuts change. Don't regress anything else: timer, 0-score display, topic filter reset, mode-switch timer cleanup.

## Copywriter — `deliverables/guide.md`
1. **[MAJOR] R1-#3 Stack/queue complexities** (~lines 75–76): mark arbitrary access/search as "N/A (ADT)" or explicitly label it "arbitrary element lookup, O(n), array/list-backed". Add the ADT operations (push/pop/peek, enqueue/dequeue = O(1)).
2. **[MINOR] R1-#4 Heap delete** (~line 80): label it "delete root (extract-min/max) O(log n)". Add a caveat that arbitrary-item deletion is O(n) without an auxiliary index (search O(n) + sift O(log n)).
3. **[MAJOR] R1-#1 guide side** (~lines 42–44): describe the Retry Missed loop per the policy above (only the latest round's misses; correct answers drop out; empty state when nothing is missed).
4. **[MAJOR/MINOR] R1-#2/#5 guide side** (~lines 50–60): update the shortcut table and tip to the Space policy above. Add `Enter` and remove the old "Space activates a focused button" exception.
5. Re-read the final `study_app.html` after the Engineer finishes and confirm everything still aligns.

## Reviewer — Round 2
Re-verify each R1 finding (#1–#5) as FIXED / NOT FIXED with line evidence, check for regressions, and write `reviews/review_round2.md` per `tasks/task_reviewer.md`.
