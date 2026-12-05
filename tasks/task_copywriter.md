# Task Brief: Copywriter — `deliverables/guide.md` (v1)

**Owner:** Copywriter (claude) · **Write scope:** `deliverables/guide.md` only.
**Read first:** `AGENTS.md`, `roles/copywriter.md`, this file. The Engineer is building `deliverables/study_app.html` in parallel — once it exists, read it and align the guide to it (see §3).

## Required sections
### 1. Product Launch Brief
- One-sentence value proposition for *StudySprint Prep*.
- Target audience: CS undergrads (data structures / algorithms / OS courses) and technical-interview candidates; 2–3 short personas.
- Key study workflows: (a) Flashcard Flip warm-up, (b) Timed Practice Quiz, (c) Retry Missed loop for mastery. Describe how to open the app (double-click `study_app.html`, works offline).
- Keyboard shortcuts table: `Space` flip, `1`–`4` answer, `ArrowRight` next — must match the app exactly.

### 2. Structured CS Quick-Reference Study Guide (Markdown tables)
- **Data Structures**: access / search / insert / delete (average & worst) + space for: array, singly linked list, stack, queue, hash table, BST (unbalanced), balanced BST (AVL/Red-Black), binary heap.
- **Sorting & Search Algorithms**: best / average / worst time, space, stable? for: bubble, insertion, selection, merge, quick, heap sort; plus linear search and binary search.
- **Core OS Concepts**: processes vs threads, CPU scheduling (FCFS, SJF, Round Robin — pros/cons), deadlock (4 Coffman conditions + prevention), virtual memory/paging, mutex vs semaphore.
- All complexities must be technically correct and consistent with the app.

### 3. App Alignment
- Topic names must match the app exactly: `Data Structures`, `Algorithms & Big-O`, `Operating Systems`.
- State the app's actual flashcard and quiz-question counts, timer length, and features (Retry Missed, score counter) as implemented — read `deliverables/study_app.html` (see the HTML comment at its top) before finalizing. Do not document features the app lacks.

### 4. Active-Recall Self-Test
- Exactly 5 prompts spanning all 3 topics, each with a concise, correct answer (use `<details>` blocks or a separate answer list).

## Definition of done
- `deliverables/guide.md` contains all 4 sections, clean Markdown that renders on GitHub.
- Do NOT modify `deliverables/study_app.html`, `reviews/*`, `roles/*`, or `tasks/*`. Do not run git commits — the Coordinator commits.
