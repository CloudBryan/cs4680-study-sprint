# StudySprint Prep — Launch Brief & CS Quick-Reference Guide (Single-Agent Baseline)

> Companion to `baseline/single_agent_study_app.html`. The topics, complexities, and self-test prompts below match the app's flashcards and quiz questions.

---

## Part 1 — Product Launch Brief

### What it is
**StudySprint Prep** is a free, single-file, offline-capable study trainer for Computer Science and Algorithms fundamentals. Open the HTML file in any modern browser. No install, account, or internet connection needed.

### Who it's for
- CS undergraduates preparing for Data Structures, Algorithms, or Operating Systems exams
- Bootcamp grads and self-taught developers reviewing for technical interviews
- Anyone who wants short, focused 10-minute review sessions

### The problem
Most CS review material is either long and passive (textbooks, lecture videos) or scattered across many sites. Learners need **active recall** and **immediate feedback** in one place they can open quickly.

### Key features
| Feature | What it does | Why it matters |
|---|---|---|
| **Topic Filter** | Narrow to Data Structures, Algorithms & Big-O, or Operating Systems (or All) | Focus a session on your weakest area |
| **Flashcard Flip Mode** | 15 cards; flip to reveal, then mark *Got it* / *Missed* | Active recall instead of re-reading |
| **Scored Practice Quiz** | 12 multiple-choice questions with an explanation shown right after each answer | You learn *why*, not just *what* |
| **Live Score Counter** | Running correct / attempted and percentage in the header | Track progress in the moment |
| **Retry Missed** | Shows only the cards or questions you got wrong; they drop out once you get them right | Spends your time on what you don't know yet |
| **Keyboard Shortcuts** | `Space` flip · `1`–`4` answer · `→` next · `←` previous | Fast, mouse-free drilling |

### How to use it (a 10-minute sprint)
1. Pick a topic.
2. **Flashcards (4 min):** press `Space` to flip each card, mark it, then press `→`.
3. **Quiz (4 min):** switch to *Practice Quiz* and answer with `1`–`4`. Read each explanation.
4. **Retry Missed (2 min):** turn on *Retry Missed* until the count reaches 0.

### Launch messaging
- **Tagline:** *Ten minutes. Three topics. Zero excuses.*
- **One-liner:** A browser-based CS flashcard and quiz trainer with instant explanations and a Retry Missed loop. It runs offline from a single file.
- **Call to action:** Download `single_agent_study_app.html`, open it, and start your first sprint.

### Success metrics (for a pilot)
- At least 70% of pilot users finish one full sprint (flashcards + quiz)
- Average quiz score goes up between a user's first and third session
- At least 50% of users who miss an item use *Retry Missed*

### Known limitations
- Progress is kept in memory only, so refreshing the page resets the score.
- The question bank is fixed (15 cards, 12 questions) and you can't add your own items.
- Complexities given are typical textbook bounds. Real performance depends on implementation and hardware.

---

## Part 2 — CS Quick-Reference Study Guide

### 2.1 Data Structures

| Structure | Access | Search | Insert | Delete | Notes / Typical Use |
|---|---|---|---|---|---|
| Array (dynamic) | O(1) | O(n) | O(n) (amortized O(1) append) | O(n) | Contiguous memory and cache-friendly; random access by index |
| Singly Linked List | O(n) | O(n) | O(1) at head | O(1) at head (given node) | No random access; cheap splicing |
| Stack | O(n) | O(n) | O(1) push | O(1) pop | **LIFO**: undo, call stack, DFS, parsing |
| Queue | O(n) | O(n) | O(1) enqueue | O(1) dequeue | **FIFO**: BFS, scheduling, buffers |
| Hash Table | — | O(1) avg / O(n) worst | O(1) avg / O(n) worst | O(1) avg / O(n) worst | Worst case comes from collisions; depends on the hash function and load factor |
| Binary Search Tree | O(log n) balanced / O(n) worst | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | Becomes O(n) when unbalanced (e.g., sorted inserts); AVL and Red-Black trees guarantee O(log n) |
| Binary Heap | O(1) peek min/max | O(n) | O(log n) | O(log n) extract | Priority queues; build-heap is O(n) |

### 2.2 Sorting & Searching Algorithms

| Algorithm | Best | Average | Worst | Extra Space | Stable? | Notes |
|---|---|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Best case only with the early-exit check; teaching tool only |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Very good on small or nearly sorted data |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No | Fewest swaps |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Guaranteed O(n log n); good for linked lists and external sorting |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) avg stack | No | Fastest in practice; random or median-of-three pivots avoid the worst case |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | In-place with a guaranteed bound |
| Linear Search | O(1) | O(n) | O(n) | O(1) | — | Works on unsorted data |
| Binary Search | O(1) | O(log n) | O(log n) | O(1) iterative | — | **Requires sorted, random-access data** |
| BFS / DFS (graph) | — | O(V + E) | O(V + E) | O(V) | — | With an adjacency list; BFS gives the fewest-edges shortest path |

**Big-O simplification rules:** drop constants (O(3n) → O(n)) and keep only the dominant term (O(n² + n log n) → O(n²)).
Growth order: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!).

### 2.3 Core Operating Systems Concepts

| Concept | Definition | Key Facts | Common Pitfall |
|---|---|---|---|
| Process | A running program with its own address space | Isolated memory; heavier context switch | Treating a process as the same thing as a thread |
| Thread | A unit of execution inside a process | Shares heap, globals, and files; has its **own stack, PC, and registers** | Race conditions on shared data |
| Mutex | Mutual-exclusion lock | Only one holder at a time; the owner unlocks | Forgetting to unlock, which causes deadlock |
| Semaphore | Integer counter with wait/signal | A counting semaphore allows N holders; also used for signaling | Mixing up a binary semaphore with a mutex (ownership semantics differ) |
| Deadlock | Processes waiting on each other forever | Needs all 4 **Coffman conditions**: mutual exclusion, hold & wait, **no preemption**, circular wait | Breaking any one condition prevents it |
| Virtual Memory / Paging | Virtual pages mapped to physical frames | Page table per process; the TLB caches translations | A **page fault** means the page isn't in RAM; it isn't an error by itself |
| Round Robin Scheduling | Preemptive, fixed time quantum per process | Fair, good response time | Quantum too small causes context-switch overhead; too large behaves like FCFS |
| Context Switch | Saving one task's state and loading another's | Pure overhead; there's no useful work during the switch | Thread switches are cheaper than process switches |

---

## Part 3 — Active-Recall Self-Test (5 prompts)

Try to answer each one from memory before opening the answer. Each prompt matches a card or question in the app.

**1. Why is hash-table lookup "O(1) average" but O(n) worst case?**
<details><summary>Answer</summary>
The hash function sends a key straight to a bucket, so a typical lookup is constant time. If many keys collide in the same bucket (because of a poor hash function or a high load factor), the lookup has to scan all of them, which is O(n) in the worst case. *(App: Flashcard "Hash Table", Quiz Q1)*
</details>

**2. You insert the keys 1, 2, 3, 4, 5 in order into a plain BST. What is the search complexity and why?**
<details><summary>Answer</summary>
O(n). Each key goes to the right of the one before, so the tree becomes a linked list of height n. Self-balancing trees (AVL, Red-Black) prevent this and keep it at O(log n). *(App: Flashcard "Binary Search Tree", Quiz Q3)*
</details>

**3. Merge sort vs. quick sort: which has the better worst case, and why do people still use quick sort?**
<details><summary>Answer</summary>
Merge sort is O(n log n) in every case. Quick sort is O(n²) in the worst case (consistently bad pivots). Quick sort is still popular because it sorts in place (O(log n) average stack space versus merge sort's O(n) buffer) and has good cache behavior, which usually makes it faster in practice. Randomized pivots make its worst case very unlikely. *(App: Flashcards "Merge Sort" and "Quick Sort", Quiz Q5)*
</details>

**4. Name the four conditions needed for deadlock and one way to prevent it.**
<details><summary>Answer</summary>
Mutual exclusion, hold and wait, **no preemption**, and circular wait. To prevent deadlock, break any one of them. For example, make every thread acquire locks in the same global order, which removes circular wait. *(App: Flashcard "Deadlock", Quiz Q9)*
</details>

**5. What do two threads in the same process share, and what does each one have to itself?**
<details><summary>Answer</summary>
They **share** the code, heap, global variables, and open files (the process's address space). Each thread has its **own** stack, program counter, and registers. Because memory is shared, threads need synchronization (a mutex or semaphore) to avoid race conditions. *(App: Flashcard "Process vs. Thread", Quiz Q10)*
</details>

---

*StudySprint Prep: single-agent baseline build, produced in one pass with no review loop.*
