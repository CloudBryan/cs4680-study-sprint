# StudySprint Prep — Launch Brief & CS Quick-Reference Study Guide

> Companion guide to `deliverables/study_app.html`. Topic names, counts, timer, shortcuts, and button labels below are taken directly from the app.

---

## 1. Product Launch Brief

### Value proposition
**StudySprint Prep turns core CS theory (data structures, algorithms and Big-O, operating systems) into short, offline study sprints: flip cards, take timed quizzes with an explanation for every choice, and retry what you missed until you get it right.**

### Target audience
CS undergraduates in data structures, algorithms, and operating systems courses, plus candidates preparing for technical interviews.

| Persona | Situation | How StudySprint Prep helps |
|---|---|---|
| **Maya, 2nd-year CS major** | Data Structures midterm on Friday; mixes up BST and heap complexities. | Picks `Data Structures` as her study topic, warms up with the 4 flashcards, then takes the 4-question timed quiz until she scores 100%. |
| **Dev, interview candidate** | Has a phone screen in a week and needs Big-O answers on instant recall. | Runs `Algorithms & Big-O` quizzes under the 30-second timer to practice answering under pressure. |
| **Priya, OS course student** | Can recite the Coffman conditions but can't apply them. | Reads the explanation under every answer choice, then uses **Retry Missed** until a retry round comes back perfect. |

### How to open the app
1. Download or clone the project.
2. Double-click `deliverables/study_app.html`. It opens in any modern browser (Chrome, Edge, Firefox, Safari).
3. That's it. It's one self-contained file with no installs, no account, and no internet connection needed. It runs fully **offline**.

### Key study workflows

**(a) Flashcard Flip warm-up (≈5 min)**
1. Choose a topic from the **Study topic** dropdown: `All topics`, `Data Structures`, `Algorithms & Big-O`, or `Operating Systems`.
2. Click the **Flashcards** tab (Flashcard Flip Mode, the default when the app opens).
3. Read the prompt, say your answer out loud, then press `Space` (or click the card) to flip to the answer. `Space` flips the card even if a button such as **Next →** has focus.
4. Press `ArrowRight` or **Next →** for the next card, or **← Previous** to go back. The counter shows `Card X of Y` and the card's topic, and the deck wraps around at the end.

**(b) Timed Practice Quiz (≈10 min)**
1. Click the **Timed quiz** tab (Timed / Scored Practice Quiz). A fresh quiz starts for the selected topic.
2. Each question has 4 choices and a **30-second countdown** that turns red in the last 8 seconds. Press `1`–`4` or click a choice to answer.
3. Once you answer, the correct choice is highlighted green (and a wrong pick red), and a short explanation appears under **every** choice saying why it's right or wrong. If the timer hits zero, it shows **Time up**, the question counts as missed, and the explanations appear the same way.
4. The live score reads `Score correct / answered · %` (it starts at `Score 0 / 0 · 0%`). Press `ArrowRight` or **Next question →** to continue.
5. After the last question, the **Quiz complete** summary shows your score (`correct / answered`), percent correct, and number missed.

**(c) Retry Missed loop (until mastery)**
1. On the summary screen, click **Retry Missed (N)**, where *N* is the number you missed in the round you just finished. A new round starts with only those questions, including any where time ran out.
2. Questions you answer correctly in a retry round drop out. The next **Retry Missed** contains only what you missed in *that* round, so the set shrinks each time.
3. Repeat until a round has no misses. Retry Missed then shows "Nothing missed — you got them all!" instead of starting an empty quiz. That's mastery for this topic.
4. Click **Restart quiz** to run the full question set for the topic again (this also clears your missed list).

> Changing the study topic restarts the quiz (or jumps back to the first card). Switching to the **Timed quiz** tab always starts a new quiz, and switching away stops the timer.

### Keyboard shortcuts

| Key | Action | Where it works |
|---|---|---|
| `Space` | Flip the current card, exactly once | Flashcards only. Works whatever has focus (never presses a focused button and never scrolls the page). In the Timed quiz, `Space` does nothing. |
| `Enter` | Press the focused button | Anywhere (standard browser behavior, e.g., **Next →**, an answer choice, **Next question →**, **Retry Missed**). `Enter` does not flip the flashcard; use `Space` or click it. |
| `1` `2` `3` `4` | Select answer choice 1–4 | Timed quiz, before you answer (ignored once an answer is locked in or time is up) |
| `ArrowRight` | Next card / next question | Flashcards: any time. Timed quiz: after you answer or time runs out. |

The same legend appears at the bottom of the app: *Space = flip card (Flashcards) · Enter = press focused button · 1–4 = choose answer (Quiz) · → = next card or question.*

**Tips**
- Shortcuts are ignored while the **Study topic** dropdown has focus. After picking a topic, click anywhere on the page before using the keys.
- `Space` is reserved for flipping. To press a button from the keyboard, Tab to it and press `Enter`.
- There's no keyboard shortcut for **← Previous**; use the button.

---

## 2. Structured CS Quick-Reference Study Guide

*n* = number of elements. "Avg" = average case, "Worst" = worst case.

### 2.1 Data Structures: time & space complexity

| Structure | Access (Avg / Worst) | Search (Avg / Worst) | Insert (Avg / Worst) | Delete (Avg / Worst) | Space |
|---|---|---|---|---|---|
| Array | O(1) / O(1) | O(n) / O(n) | O(n) / O(n) | O(n) / O(n) | O(n) |
| Singly linked list | O(n) / O(n) | O(n) / O(n) | O(1) / O(1) ¹ | O(1) / O(1) ¹ | O(n) |
| Stack | N/A (ADT) ⁵ | N/A (ADT) ⁵ | O(1) / O(1) (push) | O(1) / O(1) (pop) | O(n) |
| Queue | N/A (ADT) ⁵ | N/A (ADT) ⁵ | O(1) / O(1) (enqueue) | O(1) / O(1) (dequeue) | O(n) |
| Hash table | N/A | O(1) / O(n) | O(1) / O(n) | O(1) / O(n) | O(n) |
| BST (unbalanced) | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | O(log n) / O(n) | O(n) |
| Balanced BST (AVL / Red-Black) | O(log n) / O(log n) | O(log n) / O(log n) | O(log n) / O(log n) | O(log n) / O(log n) | O(n) |
| Binary heap (min/max) | O(1) / O(1) ² | O(n) / O(n) | O(log n) / O(log n) ³ | Delete root (extract-min/max): O(log n) / O(log n) ⁴ | O(n) |

¹ Insert or delete **at the head**, or after a node you already hold a pointer to. Inserting or deleting at an arbitrary position or by value needs an O(n) traversal first. (Deleting the tail of a *singly* linked list is O(n).)
² Peek at the root (min or max) only. Accessing any other element means searching.
³ Sift-up is bounded by tree height, O(log n). For random insertion order the *expected* cost is O(1), but O(log n) is the standard bound to quote.
⁴ Delete root only: swap in the last element, then sift down, bounded by the O(log n) height. Deleting an **arbitrary** item is O(n) overall without an auxiliary index (O(n) to find it, then O(log n) to sift). With an index from item to position, it drops to O(log n).
⁵ Stacks and queues are abstract data types defined by their operations, not by indexed access or search. **Stack:** push, pop, peek are O(1). **Queue:** enqueue, dequeue, peek/front are O(1). That assumes a dynamic array (push is amortized O(1)), a linked list, or a circular buffer for the queue. Looking up an arbitrary element means scanning the underlying array or list, which is O(n), but that isn't part of the ADT.

**Key takeaways**
- An unbalanced BST degrades to a linked list (O(n)) when keys arrive in sorted order. Self-balancing trees guarantee O(log n).
- A hash table's worst case of O(n) comes from many keys colliding into one bucket. A good hash function and resizing keep the average at O(1).

### 2.2 Sorting & Search Algorithms

| Algorithm | Best | Average | Worst | Extra Space | Stable? |
|---|---|---|---|---|---|
| Bubble sort | O(n) ¹ | O(n²) | O(n²) | O(1) | Yes |
| Insertion sort | O(n) ² | O(n²) | O(n²) | O(1) | Yes |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick sort | O(n log n) | O(n log n) | O(n²) ³ | O(log n) ⁴ | No |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Linear search | O(1) | O(n) | O(n) | O(1) | N/A |
| Binary search ⁵ | O(1) | O(log n) | O(log n) | O(1) iterative / O(log n) recursive | N/A |

¹ With the early-exit check: stop when a pass makes no swaps, so an already-sorted input takes one pass.
² Already-sorted input means each element is compared once.
³ Happens when pivots are consistently the smallest or largest element, e.g. first-element pivot on sorted input. Random or median-of-three pivots make this unlikely.
⁴ Recursion stack depth on average. A naive implementation can reach O(n) stack in the worst case. Recursing on the smaller partition first caps it at O(log n).
⁵ Requires a **sorted** array.

#### Graph traversal (quizzed in the app)

| Algorithm | Explores | Data structure | Time | Space | Typical use |
|---|---|---|---|---|---|
| BFS (breadth-first search) | Level by level, nearest vertices first | Queue | O(V + E) | O(V) | Shortest path in an **unweighted** graph |
| DFS (depth-first search) | One path as deep as possible, then backtracks | Stack (or recursion) | O(V + E) | O(V) | Cycle detection, topological sort, connected components |

*V* = vertices, *E* = edges, using an adjacency list.

### 2.3 Core Operating Systems Concepts

#### Processes vs. Threads

| | Process | Thread |
|---|---|---|
| Definition | An independent program in execution | A unit of execution *within* a process |
| Memory | Own address space (code, data, heap) | Shares code, data, and heap with sibling threads; has its own stack and registers |
| Creation / context-switch cost | Higher | Lower |
| Communication | IPC (pipes, sockets, shared memory, message queues) | Directly through shared memory, which needs synchronization |
| Fault isolation | A crash usually affects only that process | A crash can bring down the whole process |

#### CPU Scheduling

| Algorithm | How it works | Pros | Cons |
|---|---|---|---|
| **FCFS** (First-Come, First-Served) | Non-preemptive. Runs jobs in arrival order. | Simple, fair by arrival, no starvation | **Convoy effect**: short jobs wait behind long ones, so average waiting time is high |
| **SJF** (Shortest Job First) | Runs the job with the shortest next CPU burst (preemptive variant: SRTF) | Gives the **minimum average waiting time** for a given set of jobs (provably optimal) | Burst lengths must be predicted; long jobs can **starve** |
| **Round Robin** | Preemptive. Each job gets a fixed **time quantum**, then goes to the back of the queue. | Good response time, fair, no starvation, suits time-sharing systems | Context-switch overhead if the quantum is too small; behaves like FCFS if it's too large |

#### Deadlock: the 4 Coffman conditions
A deadlock can occur only if **all four** hold at the same time:

| Condition | Meaning | Prevention (break it) |
|---|---|---|
| **Mutual exclusion** | At least one resource is non-shareable | Make resources shareable where possible (e.g., read-only files) |
| **Hold and wait** | A process holds resources while waiting for others | Request all resources up front, or release held ones before requesting more |
| **No preemption** | Resources can't be forcibly taken away | Allow the OS to preempt resources (e.g., roll back and restart) |
| **Circular wait** | A cycle of processes, each waiting on the next | Impose a **global ordering** on resources and always acquire them in that order |

Besides prevention, systems can use **avoidance** (e.g., Banker's algorithm keeps the system in a safe state), **detection and recovery**, or simply ignore the problem (the "ostrich algorithm").

#### Virtual Memory & Paging
- **Virtual memory** gives each process the illusion of a large, private, contiguous address space, backed by RAM plus disk.
- **Paging** splits virtual memory into fixed-size **pages** and physical memory into same-size **frames**. A per-process **page table** maps pages to frames. Paging removes external fragmentation, though internal fragmentation in the last page is still possible.
- The **TLB** (Translation Lookaside Buffer) caches recent page-table translations to speed up address translation.
- **Page fault**: the referenced page isn't in RAM, so the OS loads it from disk, evicting a page if needed (replacement policies: FIFO, LRU, Optimal).
- **Thrashing**: the system spends more time swapping pages than executing, because the working sets don't fit in memory.

#### Mutex vs. Semaphore

| | Mutex | Semaphore |
|---|---|---|
| Value | Locked / unlocked (binary) | Integer counter (counting) or 0/1 (binary) |
| Ownership | Has an owner. Only the thread that locked it should unlock it. | No owner. Any thread may `signal`/`post`. |
| Purpose | **Mutual exclusion**: protect one critical section | **Signaling / resource counting**: allow up to *N* concurrent holders, or coordinate order (e.g., producer–consumer) |
| Operations | `lock()` / `unlock()` | `wait()` (P, decrement) / `signal()` (V, increment) |

---

## 3. App Alignment

What's in `study_app.html`, checked against the app itself:

| Item | In the app |
|---|---|
| Topics (**Study topic** dropdown) | `All topics`, `Data Structures`, `Algorithms & Big-O`, `Operating Systems` |
| Modes (tabs) | **Flashcards** (Flashcard Flip Mode) · **Timed quiz** (Timed / Scored Practice Quiz) |
| Flashcards | **12** total, **4 per topic** |
| Quiz questions | **12** multiple-choice, **4 per topic**, 4 choices each, with an explanation for every choice |
| Quiz timer | **30 seconds** per question, turning red at 8 s. A timeout shows **Time up**, counts as missed, and reveals the explanations. |
| Score counter | Live `Score correct / answered · %`. Shows `0%` before any answers, never `NaN%`. |
| End-of-quiz summary | **Quiz complete** screen with `correct / answered`, percent correct, missed count, and **Retry Missed (N)** and **Restart quiz** buttons |
| Retry Missed | Starts a round with only the questions missed (including timeouts) in the most recent round. Questions answered correctly drop out of the next retry. When the latest round had no misses, shows "Nothing missed — you got them all!" |
| Shortcuts | `Space` flip (Flashcards only, regardless of focus) · `Enter` press focused button · `1`–`4` answer (Quiz) · `ArrowRight` next (legend shown in the app) |
| Requirements | None. A single offline HTML file. |

**What the app's cards and questions cover, by topic**

| Topic | Flashcards (4) | Quiz questions (4) |
|---|---|---|
| `Data Structures` | Array, linked list, stack, queue | Hash table lookup, binary heap insert, unbalanced BST search, stack (LIFO) |
| `Algorithms & Big-O` | Binary search, merge sort, quicksort, Big-O notation | Binary search, quicksort worst case, merge sort worst case, BFS vs. DFS |
| `Operating Systems` | Process vs. thread, Round Robin, deadlock conditions, virtual memory | Thread shared resources, Round Robin quantum, Coffman conditions, page faults |

**Complexity values the app states** (all match the tables in Section 2): array index access O(1); linked list insert after a known node O(1), indexed access O(n); hash table lookup O(1) expected, O(n) worst; binary heap insert O(log n) worst; unbalanced BST search O(n) worst, balanced O(log n); binary search O(log n); merge sort O(n log n) worst with O(n) auxiliary space; quicksort O(n log n) expected, O(n²) worst.

> Section 2 goes further than the app's question bank for completeness. The app does not quiz bubble, insertion, selection, or heap sort, linear search, FCFS/SJF scheduling, or mutex vs. semaphore; those are extra reference material.

---

## 4. Active-Recall Self-Test

Answer each prompt from memory before expanding it.

**1. (Data Structures)** What are the average and worst-case search times of a hash table, and what causes the worst case?
<details><summary>Answer</summary>

Average **O(1)**, worst **O(n)**. The worst case happens when many keys collide into the same bucket (poor hash function or high load factor), so a lookup has to scan them all linearly.
</details>

**2. (Data Structures)** You insert the keys 1, 2, 3, …, n in order into an *unbalanced* BST. What's the search time afterward, and how do you fix it?
<details><summary>Answer</summary>

**O(n)**. The tree degenerates into a linked-list-shaped chain. A self-balancing BST (AVL or Red-Black) keeps the height at O(log n), so search, insert, and delete stay **O(log n)**.
</details>

**3. (Algorithms & Big-O)** What is quicksort's worst-case time, when does it happen, and how is it usually avoided?
<details><summary>Answer</summary>

**O(n²)**. It happens when the pivot is consistently the smallest or largest element (e.g., first-element pivot on already-sorted input). It's usually avoided with randomized or median-of-three pivot selection, which gives **O(n log n)** expected time.
</details>

**4. (Algorithms & Big-O)** What precondition does binary search require, and what is its worst-case time?
<details><summary>Answer</summary>

The input must be **sorted**. Worst case is **O(log n)**, because each comparison halves the remaining search range.
</details>

**5. (Operating Systems)** Name the four Coffman conditions for deadlock, and give one way to prevent deadlock by breaking one of them.
<details><summary>Answer</summary>

**Mutual exclusion, hold and wait, no preemption, circular wait.** All four must hold at once. Example prevention: break **circular wait** by imposing a global ordering on resources and always acquiring locks in that order.
</details>
