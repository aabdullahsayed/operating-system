# Scheduling Problems (Practice Problems)

Work through these — they're classic interview/exam style questions.

## Problem 1: FCFS
Processes arrive at time 0 with burst times: P1=4, P2=1, P3=8, P4=1.
- Draw the Gantt chart for FCFS.
- Calculate average waiting time.

<details><summary>Solution</summary>

```
P1[0-4] P2[4-5] P3[5-13] P4[13-14]
```
Wait times: P1=0, P2=4, P3=5, P4=13 → Avg = 22/4 = **5.5**
</details>

## Problem 2: SJF
Same processes as above. Apply SJF instead.

<details><summary>Solution</summary>

Order by burst time: P2(1), P4(1), P1(4), P3(8)
```
P2[0-1] P4[1-2] P1[2-6] P3[6-14]
```
Wait times: P2=0, P4=1, P1=2, P3=6 → Avg = 9/4 = **2.25** (much better!)
</details>

## Problem 3: Round Robin
Same processes, quantum = 2. Compute the Gantt chart.

<details><summary>Solution</summary>

```
P1[0-2] P2[2-3](done) P3[3-5] P4[5-6](done) P1[6-8](done) P3[8-11](done)
```
(P1 needs 4 total → 2+2; P3 needs 8 total → 2+2+... continues until done)
</details>

## Problem 4: Priority + Starvation
Design a scenario where a low-priority process starves under strict priority scheduling, then explain how "aging" fixes it.

<details><summary>Solution</summary>

If high-priority processes keep arriving, a low-priority process may never run. **Aging**: gradually increase the priority of processes the longer they wait, guaranteeing they eventually run.
</details>

## Interview-style question
> "Design a scheduler for a video streaming server that must never let any request wait more than 2 seconds, while still preferring shorter requests when possible."

Think: Round Robin with a short quantum, or SJF with an aging mechanism / hard timeout fallback. There's no single right answer — the point is showing you understand trade-offs.
