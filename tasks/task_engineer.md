# Task Brief: Engineer — `deliverables/study_app.html` (v1)

**Owner:** Engineer (codex) · **Write scope:** `deliverables/study_app.html` only.
**Read first:** `AGENTS.md`, `roles/engineer.md`, this file.

## Goal
A self-contained, zero-dependency, single-file HTML/CSS/JS study trainer for *StudySprint Prep* that opens offline via `file://` in any modern browser. No CDN links, no external fonts, no network requests, no build step.

## Curriculum (exactly these 3 topics — the Copywriter's guide will mirror them)
1. **Data Structures** — arrays, linked lists, stacks, queues, hash tables, BSTs/balanced trees, heaps, graphs.
2. **Algorithms & Big-O** — sorting (bubble, insertion, merge, quick, heap), binary search, BFS/DFS, Big-O notation.
3. **Operating Systems** — processes vs threads, scheduling (FCFS, SJF, Round Robin), deadlock (4 Coffman conditions), virtual memory/paging, mutex vs semaphore.

## Required features
1. **Topic filter**: "All" + each of the 3 topics. Changing the filter resets the current deck/quiz cleanly.
2. **Mode switcher**: **Flashcard Flip Mode** ↔ **Timed/Scored Practice Quiz Mode**. Switching modes must not leak state (timers stopped, scores reset or clearly preserved per mode).
3. **Question bank**
   - ≥ 12 flashcards (≥ 4 per topic), each with front (term/question) and back (answer).
   - ≥ 10 multiple-choice questions (≥ 3 per topic), 4 choices each, with an **explanation for every choice** (why it is right or wrong), shown immediately after answering.
   - All Big-O values must be technically correct (e.g., quicksort worst O(n²), heap insert O(log n), hash table average O(1)/worst O(n), BST unbalanced worst O(n)).
4. **Quiz timing & scoring**: per-question countdown timer (e.g., 30 s) — timeout counts as missed and reveals explanations; live score counter (`correct / answered` and %), with correct handling of 0 answered (no `NaN%`, no divide-by-zero).
5. **Retry Missed**: a filter/button that restarts the quiz using only previously missed questions; must show a friendly empty state when nothing has been missed.
6. **Keyboard shortcuts**: `Space` = flip card (and must not scroll the page or double-trigger a focused button), `1`–`4` = select answer, `ArrowRight` = next card/question. Display a visible shortcut legend in the UI. Shortcuts must be ignored when an answer is already locked in.
7. **End/empty states**: end-of-quiz summary screen (score, %, missed count, Retry Missed + Restart buttons); graceful handling if a filtered topic yields no items.
8. **Styling**: clean, responsive (usable at 375 px width and desktop), readable contrast, visible focus outlines.

## Definition of done
- File exists at `deliverables/study_app.html`, opens with no console errors.
- All counts above satisfied; topic names exactly: `Data Structures`, `Algorithms & Big-O`, `Operating Systems`.
- Add an HTML comment near the top listing: flashcard count, quiz question count, and the shortcut map (the Copywriter will align the guide to this).
- Do NOT modify `deliverables/guide.md`, `reviews/*`, `roles/*`, or `tasks/*`. Do not run git commits — the Coordinator commits.
