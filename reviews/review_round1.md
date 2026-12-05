# Round 1 Review — StudySprint Prep

## Rubric results

| Area | Result | Evidence |
|---|---|---|
| A. App functionality | FAIL | The single-file structure and required banks are present (app lines 19–35), and timer/zero-score/filter reset logic is present (36–45). Retry Missed retains stale misses across retry rounds (42). Space key handling allows native button activation and does not flip when a button is focused (45); this conflicts with the task requirement to avoid a focused-button double trigger and the guide's claim that Space flips the card (guide lines 31, 52). Responsive CSS and focus styling are present (8). |
| B. Academic accuracy | FAIL | Most stated complexities and quiz keys are correct. However, the data-structure table presents stack/queue arbitrary access as O(n) without defining that operation, and heap removal is presented as O(log n) without limiting it to root removal (guide lines 75–80, 85). App question keys/explanations at lines 23–34 are consistent with their questions. |
| C. Guide content | PASS with corrections | Launch brief/personas/workflows, reference tables, OS topics, and exactly five answered prompts are present (guide lines 7–61, 69–165, 200–232). Clarify complexity assumptions identified below. |
| D. Cross-file consistency | FAIL | The guide claims Retry Missed restarts with only questions still missed and supports retrying to mastery, but implementation preserves all previous misses (guide lines 42–44; app line 42). Space behavior also conflicts with the documented action when a button has focus (guide lines 52, 60; app line 45). Counts, topics, timer length, and shortcut names otherwise align. |

## Findings

1. **[MAJOR] Retry Missed does not narrow to questions missed in the latest round.** `deliverables/study_app.html:42` starts retries with a copy of `missed`, but `startQuiz(source)` at line 39 deliberately preserves the old `missed` array. Correctly answered retry questions therefore remain in the next Retry Missed set, and misses accumulate across rounds. The guide's mastery-loop description at `deliverables/guide.md:42–44` is misleading because a perfect retry round does not clear its questions from the next retry set. **Fix:** track the missed questions for the current round separately; when starting a retry, seed the new round from the selected missed set and replace it after each answer with only questions missed in that round. Update the guide to describe the resulting behavior. **Owner:** Engineer (app); Copywriter (guide, after implementation behavior is settled).

2. **[MAJOR] Space does not flip when a button has focus, contrary to the shortcut requirement and the app's advertised action.** The key handler at `deliverables/study_app.html:45` returns for a focused button without preventing its native Space activation. That can activate the focused control (such as Next) instead of flipping the card; the guide acknowledges this at `deliverables/guide.md:60`, while its shortcut table says Space flips the current card at line 52. **Fix:** define and implement a consistent policy for Space on focused buttons so it cannot both activate a button and flip (for example, ignore Space shortcut when a button is focused and accurately document the scope, or prevent native activation and flip exactly once); ensure card-focused Space flips without page scrolling. **Owner:** Engineer; Copywriter to align lines 52 and 60 to the implemented policy.

3. **[MAJOR] Stack and queue access/search entries imply a generic O(n) access operation without defining the operation model.** `deliverables/guide.md:75–76` lists access and search as O(n), but stacks and queues typically specify push/pop/peek or enqueue/dequeue, and arbitrary indexed access is implementation-dependent. This makes the table look like a universal abstract-data-type guarantee. **Fix:** label access/search as arbitrary element lookup and state the assumed array/list implementation, or mark them N/A and document only the ADT operations and their bounds. **Owner:** Copywriter.

4. **[MINOR] Heap delete complexity lacks the operation qualifier in the table.** `deliverables/guide.md:80` gives binary heap delete O(log n), while footnote 85 only later says this means extract-min/max (root deletion). Arbitrary-value deletion requires locating the item first and is O(n) overall without an auxiliary index. **Fix:** label the column entry “delete root / extract-min-max” and add the arbitrary-item caveat. **Owner:** Copywriter.

5. **[MINOR] The Space-focused-button guidance contradicts the general keyboard legend.** The guide's tip at `deliverables/guide.md:60` tells users Space activates a focused button rather than flipping, which is an important exception not shown in the app legend (`deliverables/study_app.html:16`) or shortcut table (`deliverables/guide.md:50–56`). **Fix:** after choosing the Space policy in finding 2, state the exception in the visible app legend and guide shortcut table/tip, or make Space consistently flip from the relevant focus contexts. **Owner:** Engineer and Copywriter.

## Required improvements

The findings above provide five concrete changes: correct retry-round tracking, resolve/document focused-button Space behavior, define stack/queue complexity assumptions, qualify heap deletion, and align the shortcut legend with actual behavior.

Status: CHANGES_REQUESTED
