# DAA (Design and Analysis of Algorithms) — Assignment 3

**Units: Greedy Method, Backtracking & Branch and Bound**

## Q1. Explain the 8-Puzzle problem using the branch and bound approach.

### Definition (Wikipedia reference)

> **15-puzzle / 8-puzzle** — *"The 15-puzzle is a sliding puzzle that consists of a frame of numbered square tiles in random order with one tile missing. The 8-puzzle is the smaller $3\times3$ version with tiles numbered $1$ to $8$ and one blank cell."* (Wikipedia)

### Problem Statement

We have a $3\times3$ board containing tiles $1$–$8$ and one **blank** (`_`). A move slides a tile adjacent to the blank into the blank. Starting from an **initial state**, we must reach a given **goal state** using the minimum number of moves.

**Example**

```
Initial:            Goal:
2 8 3               1 2 3
1 6 4               8 _ 4
7 _ 5               7 6 5
```

### Branch and Bound Idea

Branch and Bound is a **state-space search** that explores the tree of possible moves, but **prunes** any branch whose estimated cost already exceeds the best known answer.

For each node $n$ define:

$$f(n) = g(n) + h(n)$$

- $g(n)$ = actual cost (moves made so far),
- $h(n)$ = heuristic estimate to reach the goal,
  - $h_1$ = number of **misplaced tiles**,
  - $h_2$ = **Manhattan distance** (sum of row + column distances of every tile),
- $f(n)$ = lower bound on the total cost through $n$.

Nodes are expanded in **increasing order of $f(n)$** using a priority queue (Least-Cost / best-first search). A branch is **bounded (pruned)** if its $f$ value is worse than an already-complete solution.

### Algorithm

```
BRANCH-AND-BOUND-8PUZZLE(start, goal)
1. Insert start into a min-priority queue PQ with key f = g + h
2. best = infinity
3. while PQ is not empty
4.     n = remove node with smallest f from PQ
5.     if n is goal
6.         best = min(best, g(n)); continue
7.     for each legal move of the blank from n
8.         child = new state after the move
9.         g(child) = g(n) + 1
10.        f(child) = g(child) + h(child)
11.        if f(child) < best
12.            insert child into PQ          // prune if f(child) >= best
13. return best
```

### Example (start of the search)

For the initial board above, with the misplaced-tile heuristic:

- Misplaced tiles (excluding blank) = $\{2, 8, 1, 6\} = 4$ → $h = 4$
- $g = 0$, so $f = 0 + 4 = 4$.

This node is expanded first. Each child adds $1$ to $g$; the child with the smallest $f$ is expanded next, and branches that cannot beat the best complete solution are pruned.

### Complexity

- Branching factor $\approx 4$ (blank has at most 4 moves), solution depth $d$ → worst case $O(b^d)$, exponential.
- A good admissible heuristic (Manhattan distance) prunes heavily and makes it practical.

**Conclusion:** Branch and Bound solves the 8-puzzle by an informed best-first search in which $f(n)=g(n)+h(n)$ guides expansion and bounds prune hopeless branches, giving an optimal solution far faster than blind search.

---

## Q2. What is the activity selection problem? How can we solve it using the greedy strategy? Explain with example.

### Definition (Wikipedia reference)

> **Activity selection problem** — *"The activity selection problem is the problem of selecting the maximum number of non-overlapping activities that can be performed by a single person or machine, given each activity's start and finish time."* (Wikipedia)

### Problem Statement

Given $n$ activities, each with a **start time** $s_i$ and a **finish time** $f_i$, select the **maximum number** of activities that do **not overlap** (an activity must finish before the next starts).

### Greedy Strategy

**Greedy choice:** always pick the activity that **finishes earliest** and is compatible with the last selected activity.

Why it works: choosing the earliest-finishing activity leaves the **maximum remaining time** for the rest — an **exchange argument** shows replacing any optimal first choice by the earliest-finishing one never reduces the count, so the greedy choice is safe.

### Algorithm

```
GREEDY-ACTIVITY-SELECTOR(s, f, n)
1. sort activities by finish time so that f[1] <= f[2] <= ... <= f[n]
2. A = {1}
3. k = 1
4. for m = 2 to n
5.     if s[m] >= f[k]              // compatible with last selected
6.         A = A ∪ {m}
7.         k = m
8. return A
```

### Example

| Activity | $s$ | $f$ |
|---|---|---|
| A1 | 1 | 4 |
| A2 | 3 | 5 |
| A3 | 0 | 6 |
| A4 | 5 | 7 |
| A5 | 3 | 9 |
| A6 | 5 | 9 |
| A7 | 6 | 10 |
| A8 | 8 | 11 |
| A9 | 8 | 12 |
| A10 | 2 | 14 |
| A11 | 12 | 16 |

Sorted by finish time (already shown). Greedy trace:

1. Pick **A1 (1,4)** — earliest finish.
2. Next with $s \ge 4$: **A4 (5,7)**.
3. Next with $s \ge 7$: **A8 (8,11)**.
4. Next with $s \ge 11$: **A11 (12,16)**.

**Selected: A1, A4, A8, A11 → 4 activities (maximum).**

### Complexity

Sorting costs $O(n\log n)$; the single scan costs $O(n)$. Total **$O(n\log n)$**, space $O(1)$ excluding output.

**Conclusion:** The activity selection problem is solved optimally by the greedy rule "pick the earliest-finishing compatible activity", giving the maximum number of non-overlapping activities in $O(n\log n)$ time.

---

## Q3. Explain the backtracking method of problem solving. What is the 8-Queen's problem? Solve the 4-Queen's problem using backtracking.

### Definition (Wikipedia reference)

> **Backtracking** — *"Backtracking is a general algorithm for finding all (or some) solutions to some computational problems, notably constraint satisfaction problems, that incrementally builds candidates to the solutions and abandons a candidate as soon as it determines that the candidate cannot possibly be completed to a valid solution."* (Wikipedia)

### How Backtracking Works

Backtracking builds a solution **one component at a time**. At each step it tries a choice; if the partial solution violates a constraint, it **abandons (backtracks)** that choice and tries the next one. This is a depth-first search of the **state-space tree** with **pruning**.

**Three ingredients:**
1. A partial solution representation.
2. A **bounding/feasibility function** (constraints).
3. A rule to move forward or backtrack.

### 8-Queen's Problem

Place **8 queens** on an $8\times8$ chessboard so that **no two queens attack each other** — i.e. no two share the **same row, column, or diagonal**.

**Constraints for a queen at $(r,c)$:**
- no other queen in row $r$,
- no other queen in column $c$,
- no other queen on either diagonal ($|r-r'| \ne |c-c'|$).

### Backtracking Algorithm

```
N-QUEENS(board, col, n)
1. if col > n
2.     print board; return true         // all queens placed
3. for row = 1 to n
4.     if IS-SAFE(board, row, col)
5.         place queen at (row, col)
6.         if N-QUEENS(board, col+1, n) = true
7.             return true
8.         remove queen from (row, col)  // backtrack
9. return false

IS-SAFE(board, row, col)
1. for each previously placed queen (r, c)
2.     if r == row or c == col or |r-row| == |c-col|
3.         return false
4. return true
```

### Solving the 4-Queen's Problem

Place queens **column by column**, trying rows $1$–$4$ and backtracking on conflict. One valid solution is rows **(2, 4, 1, 3)** for columns 1–4.

**Search trace (successful path):**

| Step | Column | Try row | Result |
|---|---|---|---|
| 1 | 1 | 2 | Place $Q_1=(1,2)$ |
| 2 | 2 | 4 | $Q_2=(2,4)$ — no conflict |
| 3 | 3 | 1 | $Q_3=(3,1)$ — no conflict |
| 4 | 4 | 3 | $Q_4=(4,3)$ — no conflict |

During the search, other row choices in columns 2–4 attack an existing queen and are **rejected and backtracked**, until this consistent placement is found.

**Solution board** (row, col with $Q$ = queen):

```
Row 1:  _  _  Q  _
Row 2:  Q  _  _  _
Row 3:  _  _  _  Q
Row 4:  _  Q  _  _
```

The second solution is **(3, 1, 4, 2)**.

### Complexity

Worst case explores up to $n!$ placements → $O(n!)$; pruning reduces the practical work greatly.

**Conclusion:** Backtracking solves the 4-queen (and 8-queen) problem by placing queens column by column, pruning any placement that attacks an earlier queen, and undoing (backtracking) on dead ends — yielding the solution $(2,4,1,3)$.

---

## Q4. Explain the travelling salesman problem with proper example.

### Definition (Wikipedia reference)

> **Travelling salesman problem (TSP)** — *"The travelling salesman problem asks: given a list of cities and the distances between each pair, what is the shortest possible route that visits each city exactly once and returns to the origin city?"* (Wikipedia)

### Problem Statement

Given a **complete weighted graph** with $n$ cities and a cost matrix $C[i][j]$ (cost to travel from city $i$ to city $j$), find a **Hamiltonian cycle** of **minimum total cost** — visit every city exactly once and return to the start.

### Approaches

| Approach | Idea | Complexity |
|---|---|---|
| Brute force | Try all $(n-1)!/2$ tours | Factorial |
| Dynamic programming (Held-Karp) | Subset DP | $O(n^2 2^n)$ |
| Branch and Bound | Prune tours above the best bound | Exponential worst case |
| Nearest-neighbour | Greedy approximation | $O(n^2)$, not optimal |

### Example

4 cities A, B, C, D with symmetric cost matrix:

| | A | B | C | D |
|---|---|---|---|---|
| **A** | 0 | 10 | 15 | 20 |
| **B** | 10 | 0 | 35 | 25 |
| **C** | 15 | 35 | 0 | 30 |
| **D** | 20 | 25 | 30 | 0 |

Enumerate tours starting and ending at A:

| Tour | Cost |
|---|---|
| A–B–C–D–A | $10+35+30+20 = 95$ |
| A–B–D–C–A | $10+25+30+15 = 80$ |
| A–C–B–D–A | $15+35+25+20 = 95$ |
| A–C–D–B–A | $15+30+25+10 = 80$ |
| A–D–B–C–A | $20+25+35+15 = 95$ |
| A–D–C–B–A | $20+30+35+10 = 95$ |

**Minimum cost = 80**, achieved by **A–B–D–C–A** (or equivalently A–C–D–B–A).

### Complexity

Exact TSP is **NP-hard**; brute force is $O(n!)$ and Held-Karp is $O(n^2 2^n)$. For large $n$, approximation or branch-and-bound methods are used.

**Conclusion:** TSP seeks the minimum-cost Hamiltonian cycle. For the 4-city example the optimal tour is **A–B–D–C–A with cost 80**.

---

## Q5. What is the Hamiltonian Circuit problem? Explain how backtracking is used to find a solution.

### Definition (Wikipedia reference)

> **Hamiltonian path/cycle** — *"A Hamiltonian path is a path in a graph that visits each vertex exactly once. A Hamiltonian cycle (or circuit) is a Hamiltonian path that is a cycle — it returns to the starting vertex."* (Wikipedia)

### Problem Statement

Given a graph $G=(V,E)$, find a **Hamiltonian circuit**: a sequence of all $n$ vertices $v_1, v_2, \dots, v_n$ such that every consecutive pair (and $v_n$–$v_1$) is an edge, and every vertex is visited exactly once.

### Backtracking Solution

Build the path **vertex by vertex**. Add a vertex only if it is:
1. **adjacent** to the last added vertex, and
2. **not already visited**.

When all vertices are placed, check that the last vertex is adjacent to the start (to close the cycle). If a choice fails, **backtrack** and try the next vertex.

### Algorithm

```
HAMILTONIAN-CIRCUIT(graph, path, pos)
1. if pos == n
2.     if edge(path[pos-1], path[0]) exists
3.         return true                 // cycle closed
4.     else return false
5. for v = 1 to n
6.     if edge(path[pos-1], v) and v not in path
7.         path[pos] = v
8.         if HAMILTONIAN-CIRCUIT(graph, path, pos+1) = true
9.             return true
10.        remove v from path            // backtrack
11. return false
```

### Example

Graph with vertices $\{1,2,3,4,5\}$ and edges
$(1,2),(2,3),(3,4),(4,5),(5,1)$ plus chord $(1,3)$.

Start path at $1$:

1. path = $[1]$
2. add $2$ (edge $1$–$2$) → $[1,2]$
3. add $3$ (edge $2$–$3$) → $[1,2,3]$
4. add $4$ (edge $3$–$4$) → $[1,2,3,4]$
5. add $5$ (edge $4$–$5$) → $[1,2,3,4,5]$
6. check edge $5$–$1$ exists → **cycle found: $1\to2\to3\to4\to5\to1$**.

If a chosen vertex had made the cycle impossible, the algorithm would **backtrack** and try alternatives.

### Complexity

Worst case tries all permutations → $O(n!)$; pruning by adjacency and visited-check reduces the search.

**Conclusion:** The Hamiltonian circuit problem is solved by backtracking that grows a simple path vertex by vertex, pruning non-adjacent or repeated vertices, and finally checking the closing edge to the start.

---

## Q6. Explain the M-Coloring Problem using backtracking. Illustrate with a small graph.

### Definition (Wikipedia reference)

> **Graph coloring / M-coloring** — *"Graph coloring is a method of assigning labels (colors) to the vertices of a graph such that no two adjacent vertices share the same color. The M-coloring problem asks whether a graph can be colored using at most $m$ colors."* (Wikipedia)

### Problem Statement

Given a graph $G=(V,E)$ and an integer $m$, assign one of **$m$ colors** to each vertex so that **no two adjacent vertices have the same color**. Applications: register allocation, scheduling, map coloring.

### Backtracking Solution

Color vertices **one by one**. For each vertex, try colors $1$ to $m$; a color is allowed only if **no neighbour already uses it**. If no color works, **backtrack** to the previous vertex.

### Algorithm

```
M-COLORING(graph, color, v, m)
1. if v == n
2.     return true                         // all vertices colored
3. for c = 1 to m
4.     if IS-SAFE(graph, color, v, c)
5.         color[v] = c
6.         if M-COLORING(graph, color, v+1, m) = true
7.             return true
8.         color[v] = 0                    // backtrack
9. return false

IS-SAFE(graph, color, v, c)
1. for each neighbour u of v
2.     if color[u] == c then return false
3. return true
```

### Example (small graph, $m = 3$)

Vertices $\{1,2,3,4\}$ with edges
$(1,2),(1,3),(2,3),(2,4),(3,4)$.

Greedy-backtracking assignment:

| Vertex | Color tried | Allowed? | Final color |
|---|---|---|---|
| 1 | 1 | yes | **1** |
| 2 | 1 | no (edge 1–2) | — |
| 2 | 2 | yes | **2** |
| 3 | 1 | no (edge 1–3) | — |
| 3 | 2 | no (edge 2–3) | — |
| 3 | 3 | yes | **3** |
| 4 | 1 | yes (neighbours 2,3 have 2,3) | **1** |

**Valid 3-coloring:** vertex 1 = color 1, vertex 2 = color 2, vertex 3 = color 3, vertex 4 = color 1. Every edge joins different colors.

### Complexity

Up to $m^n$ color combinations in the worst case; backtracking prunes invalid partial colorings early.

**Conclusion:** The M-coloring problem is solved by backtracking that assigns each vertex a color not used by its neighbours, backtracking whenever no valid color remains — as shown by the valid 3-coloring of the example graph.

---

## Q7. Describe the job sequencing with deadlines problem. Explain the greedy solution approach.

### Definition (Wikipedia reference)

> **Job sequencing with deadlines** — *"Job sequencing with deadlines is an optimization problem in which a set of jobs, each with a deadline and a profit, must be scheduled on a single machine (one job per unit time) so that the total profit of jobs completed by their deadlines is maximised."* (Wikipedia)

### Problem Statement

We have $n$ jobs. Job $i$ has:
- **deadline** $d_i$ (must finish by time $d_i$),
- **profit** $p_i$ (earned only if completed on time).

Each job takes **one unit of time** and only **one job runs at a time**. Select a subset and an order that **maximises total profit**.

### Greedy Strategy

**Rule:** Consider jobs in **decreasing order of profit**. Place each job in the **latest free time slot** before its deadline. If no free slot exists before the deadline, **reject** the job.

This is optimal: high-profit jobs are given priority, and using the latest free slot keeps earlier slots open for other jobs with tighter deadlines.

### Algorithm

```
JOB-SEQUENCING(jobs, n)
1. sort jobs in decreasing order of profit
2. find maxDeadline = max(d_i)
3. create slots[1..maxDeadline] = empty
4. totalProfit = 0
5. for each job j in sorted order
6.     for t = min(d_j, maxDeadline) down to 1
7.         if slots[t] is empty
8.             slots[t] = j
9.             totalProfit += p_j
10.            break
11. return slots, totalProfit
```

### Example

| Job | Profit | Deadline |
|---|---|---|
| J1 | 100 | 2 |
| J2 | 19 | 1 |
| J3 | 27 | 2 |
| J4 | 25 | 1 |
| J5 | 15 | 3 |

Sorted by profit: J1(100,2), J3(27,2), J4(25,1), J2(19,1), J5(15,3).

| Job | Placed in slot | Reason |
|---|---|---|
| J1 | 2 | latest free slot $\le 2$ |
| J3 | 1 | slot 2 taken, slot 1 free |
| J4 | — | slot 1 taken → reject |
| J2 | — | slot 1 taken → reject |
| J5 | 3 | latest free slot $\le 3$ |

**Schedule:** slot 1 → J3, slot 2 → J1, slot 3 → J5.
**Total profit = $27 + 100 + 15 = 142$.**

### Complexity

Sorting $O(n\log n)$ plus slot search $O(n^2)$ → **$O(n^2)$** (can be improved with a disjoint-set / union-find to nearly $O(n\log n)$).

**Conclusion:** Job sequencing with deadlines is solved greedily by taking jobs in decreasing profit and placing each in the latest free slot before its deadline, giving the optimal profit **142** for the example.

---

## Q8. Explain the 0/1 Knapsack Problem and show how the greedy method fails to produce an optimal solution in some cases.

### Definition (Wikipedia reference)

> **Knapsack problem** — *"The knapsack problem is a problem in combinatorial optimization: given a set of items, each with a weight and a value, determine the items to include so that the total weight is within a given limit and the total value is as large as possible."* (Wikipedia)

### 0/1 Knapsack Problem

Given $n$ items with weight $w_i$ and value $v_i$, and a knapsack of capacity $W$, choose a subset of items such that:

$$\text{maximise } \sum_{i \in S} v_i \quad \text{subject to} \quad \sum_{i \in S} w_i \le W$$

In the **0/1** version each item is taken **whole or not at all** (no fractions).

### Why Greedy Can Fail

Common greedy choices are:
1. highest **value** first,
2. lowest **weight** first,
3. best **value/weight ratio** first.

None is optimal in general because a locally best item can block a better combination.

### Counterexample

Items and capacity $W = 50$:

| Item | Weight | Value | Ratio $v/w$ |
|---|---|---|---|
| A | 10 | 60 | 6.0 |
| B | 20 | 100 | 5.0 |
| C | 30 | 120 | 4.0 |

**Greedy by ratio (6 > 5 > 4):**
- take A (weight 10, value 60),
- take B (weight 20, value 100), total weight 30,
- C (weight 30) does **not** fit in remaining 20.
- **Greedy value = 160.**

**Optimal solution:**
- take **B + C** = weight $20+30 = 50 \le 50$, value $100+120 = 220$.
- **Optimal value = 220.**

So the ratio-greedy answer **160 < 220** → greedy **fails** to find the optimum.

> Similarly, greedy by value picks C+A (value 180) and greedy by weight picks A+B (value 160); neither reaches 220.

### Correct Solution (Dynamic Programming)

$$dp[i][w] = \max\big(dp[i-1][w],\ v_i + dp[i-1][w-w_i]\big)$$

with $dp[0][w]=0$. Complexity **$O(nW)$** time, $O(nW)$ space.

**Conclusion:** The 0/1 knapsack must compare whole subsets; the ratio-greedy choice gives value 160 while the optimal subset B+C gives 220, proving the greedy method does not always produce an optimal solution.

---

## Q9. Solve the recurrence relation using the substitution method: $T(n) = 2T(n/2) + n$.

### Method (Wikipedia reference)

> **Substitution method** — *"The substitution method for solving recurrences entails guessing the form of the solution and then using mathematical induction to find the constants and show that the solution works."* (Wikipedia)

### Step 1 — Guess the form

The recurrence

$$T(n) = 2T\!\left(\frac{n}{2}\right) + n, \qquad T(1) = 1$$

has $\log_2 n$ levels each costing $n$, so guess:

$$T(n) = O(n\log n).$$

That is, assume $T(n) \le c\,n\log n$ for a suitable constant $c > 0$.

### Step 2 — Inductive hypothesis

For all smaller inputs $n/2$:

$$T\!\left(\frac{n}{2}\right) \le c\,\frac{n}{2}\log\frac{n}{2}.$$

### Step 3 — Substitute

$$\begin{aligned}
T(n) &= 2T\!\left(\frac{n}{2}\right) + n\\
&\le 2\left[c\,\frac{n}{2}\log\frac{n}{2}\right] + n\\
&= c\,n\log\frac{n}{2} + n\\
&= c\,n(\log n - \log 2) + n\\
&= c\,n\log n - c\,n + n\\
&= c\,n\log n - (c-1)n.
\end{aligned}$$

Since $-(c-1)n \le 0$ for $c \ge 1$:

$$T(n) \le c\,n\log n = O(n\log n).$$

### Step 4 — Base case

At $n=1$, $T(1)=1$ and $c\cdot1\cdot\log 1 = 0$, which does **not** hold. Start the induction at $n_0 = 2$:
$T(2) = 2T(1) + 2 = 4 \le c\cdot2\cdot\log 2 = 2c$ holds for $c \ge 2$. Hence the bound holds for all $n \ge 2$.

### Step 5 — Lower bound

A symmetric argument gives $T(n) \ge c'\,n\log n = \Omega(n\log n)$. Therefore:

$$\boxed{T(n) = \Theta(n\log n)}$$

### Verification (recursion tree)

Each of the $\log_2 n$ levels contributes $n$ work (level 0: $n$; level 1: $2\cdot n/2 = n$; …), so total $= n\log_2 n$. ✓

**Conclusion:** The substitution method guesses $O(n\log n)$, proves it by induction, and the matching lower bound gives $T(n)=\Theta(n\log n)$.

---

## Q10. Find the shortest path from source to all other nodes using the Bellman-Ford algorithm, step by step.

### Definition (Wikipedia reference)

> **Bellman-Ford algorithm** — *"The Bellman–Ford algorithm is an algorithm that computes shortest paths from a single source vertex to all of the other vertices in a weighted digraph. It is slower than Dijkstra's algorithm but is more versatile, as it is capable of handling graphs in which some of the edge weights are negative."* (Wikipedia)

### Given Graph (directed)

Source = **A**. The directed edges and weights are:

| Edge | Weight |
|---|---|
| A → B | 2 |
| A → C | 2 |
| B → D | 3 |
| C → D | 6 |
| C → E | 4 |
| E → D | −5 |

```
A --2--> B --3--> D
|                 ^
|                 |
+--2--> C --6-----+
         \         |
          +--4--> E --(−5)--> D
```

### Algorithm

```
BELLMAN-FORD(V, E, source)
1. for each vertex v in V
2.     dist[v] = infinity; pred[v] = NIL
3. dist[source] = 0
4. for i = 1 to |V| - 1                 // relax all edges V-1 times
5.     for each edge (u, v, w) in E
6.         if dist[u] + w < dist[v]
7.             dist[v] = dist[u] + w
8.             pred[v] = u
9. for each edge (u, v, w) in E         // negative-cycle detection
10.    if dist[u] + w < dist[v]
11.        return "graph contains a negative-weight cycle"
12. return dist, pred
```

### Step-by-Step Relaxation

**Initialization:** `A = 0`, all others = $\infty$.

**Pass 1** (relax edges in the order listed):

| Edge relaxed | Update | Distance array after step |
|---|---|---|
| A → B (2) | $B = 0+2 = 2$ | A0, B2, C∞, D∞, E∞ |
| A → C (2) | $C = 0+2 = 2$ | A0, B2, C2, D∞, E∞ |
| B → D (3) | $D = 2+3 = 5$ | A0, B2, C2, D5, E∞ |
| C → D (6) | $2+6 = 8 > 5$, no change | A0, B2, C2, D5, E∞ |
| C → E (4) | $E = 2+4 = 6$ | A0, B2, C2, D5, E6 |
| E → D (−5) | $D = 6-5 = 1 < 5$, update | **A0, B2, C2, D1, E6** |

**Pass 2:** checking every edge again gives no improvement (no value changes).

**Pass 3 and Pass 4:** still no change → the distances are stable, so the algorithm stops.

### Final Shortest Distances and Paths

| Vertex | Distance from A | Shortest path |
|---|---|---|
| A | 0 | A |
| B | 2 | A → B |
| C | 2 | A → C |
| D | **1** | A → C → E → D ($2+4-5=1$) |
| E | 6 | A → C → E |

**Negative-cycle check:** after $V-1 = 4$ passes no edge can still be relaxed, so the graph has **no negative-weight cycle**.

### Complexity

$O(V \cdot E)$ time and $O(V)$ space.

**Conclusion:** Bellman-Ford relaxes all edges $V-1$ times, so it handles the negative edge E → D; the shortest distances from A are **A=0, B=2, C=2, D=1, E=6**, with D reached through the negative edge.

---

## Q11. Find the Minimum Spanning Tree for the given graph using Kruskal's algorithm.

### Definition (Wikipedia reference)

> **Kruskal's algorithm** — *"Kruskal's algorithm is a minimum-spanning-tree algorithm that finds an edge of the least possible weight that connects any two trees in the forest. It is a greedy algorithm in graph theory, as it finds a minimum spanning tree for a connected weighted graph, adding increasing-cost edges at each step."* (Wikipedia)

### Given Graph (undirected)

Vertices $\{a,b,c,d,e,f\}$ with weighted edges:

| Edge | Weight |
|---|---|
| a–d | 1 |
| e–f | 2 |
| c–e | 3 |
| d–e | 4 |
| c–d | 5 |
| d–f | 5 |
| a–c | 8 |
| a–b | 13 |
| b–c | 15 |

### Kruskal's Strategy

1. **Sort** all edges in increasing order of weight.
2. Add the next cheapest edge **only if it does not form a cycle** (its two endpoints are in different components — checked with Union-Find).
3. Stop when the tree has $|V|-1 = 5$ edges.

### Algorithm

```
KRUSKAL(V, E)
1. sort E in increasing order of weight
2. make a set for each vertex (Union-Find)
3. MST = empty; total = 0
4. for each edge (u, v, w) in sorted order
5.     if FIND(u) != FIND(v)          // no cycle
6.         MST = MST ∪ {(u, v)}
7.         UNION(u, v)
8.         total = total + w
9.     if |MST| == |V| - 1 then break
10. return MST, total
```

### Step-by-Step Edge Selection

Sorted edges: a–d(1), e–f(2), c–e(3), d–e(4), c–d(5), d–f(5), a–c(8), a–b(13), b–c(15).

| Step | Edge | Weight | Components joined | Decision |
|---|---|---|---|---|
| 1 | a–d | 1 | {a}, {d} | **Accept** |
| 2 | e–f | 2 | {e}, {f} | **Accept** |
| 3 | c–e | 3 | {c}, {e,f} | **Accept** |
| 4 | d–e | 4 | {a,d}, {c,e,f} | **Accept** |
| 5 | c–d | 5 | same component | Reject (cycle) |
| 6 | d–f | 5 | same component | Reject (cycle) |
| 7 | a–c | 8 | same component | Reject (cycle) |
| 8 | a–b | 13 | {a,c,d,e,f}, {b} | **Accept** |
| 9 | b–c | 15 | same component | Reject (cycle) |

The tree already has $|V|-1 = 5$ edges after step 8.

### Minimum Spanning Tree

**MST edges:** a–d(1), e–f(2), c–e(3), d–e(4), a–b(13).

$$\text{Total weight} = 1 + 2 + 3 + 4 + 13 = \boxed{23}$$

```
        a
       / \  1
   13 /   \
     b     d
            \  4
             \
              e --3-- c
              |
              2
              |
              f
```

### Complexity

Sorting edges costs $O(E\log E)$; Union-Find operations are nearly $O(1)$ (inverse Ackermann), giving **$O(E\log E)$**.

**Conclusion:** Kruskal's algorithm sorts edges by weight and adds each edge that connects two different components; for the given graph it selects a–d, e–f, c–e, d–e, a–b with total weight **23**.

---

## Q12. Write and explain the algorithm of Prim's algorithm for finding the MST.

### Definition (Wikipedia reference)

> **Prim's algorithm** — *"Prim's algorithm is a greedy algorithm that finds a minimum spanning tree for a weighted undirected graph. It builds the tree one vertex at a time, at each step adding the cheapest edge that connects the tree to a new vertex."* (Wikipedia)

### Minimum Spanning Tree (MST)

For a connected weighted undirected graph $G=(V,E)$, an MST is a subset of edges that:
- connects all $|V|$ vertices,
- has exactly $|V|-1$ edges (a tree),
- has **minimum total weight**.

### Prim's Idea

Start from any vertex and **grow** the tree:
1. Maintain a set $S$ of vertices already in the tree.
2. At each step, choose the **minimum-weight edge** with one end in $S$ and the other outside $S$.
3. Add that edge (and the new vertex) to $S$.
4. Repeat until all vertices are in $S$.

This is a **greedy** choice; the cut property guarantees it is optimal.

### Algorithm

```
PRIM(graph, V)
1. key[v] = infinity for all v; key[start] = 0
2. parent[v] = NIL for all v
3. inMST[v] = false for all v
4. for count = 1 to V
5.     u = vertex not in MST with minimum key
6.     inMST[u] = true
7.     for each neighbour v of u with edge weight w
8.         if inMST[v] = false and w < key[v]
9.             key[v] = w
10.            parent[v] = u
11. return the edges (parent[v], v) for all v
```

### Example

Graph with vertices $\{A,B,C,D,E\}$ and edges:

| Edge | Weight |
|---|---|
| A–B | 2 |
| A–C | 3 |
| B–C | 1 |
| B–D | 4 |
| C–D | 5 |
| C–E | 6 |
| D–E | 7 |

Start from **A**. Trace:

| Step | Chosen vertex | Key (via) | MST edge added |
|---|---|---|---|
| 1 | A | 0 | — |
| 2 | B | 2 (A) | A–B (2) |
| 3 | C | 1 (B) | B–C (1) |
| 4 | D | 4 (B) | B–D (4) |
| 5 | E | 6 (C) | C–E (6) |

**MST edges:** A–B(2), B–C(1), B–D(4), C–E(6).
**Total weight = $2 + 1 + 4 + 6 = 13$.** (4 edges for 5 vertices ✓)

### Complexity

| Implementation | Time |
|---|---|
| Adjacency matrix (simple scan for min) | $O(V^2)$ |
| Binary heap + adjacency list | $O(E\log V)$ |
| Fibonacci heap | $O(E + V\log V)$ |

### Comparison with Kruskal's

| Prim's | Kruskal's |
|---|---|
| Grows one tree from a start vertex | Sorts all edges and joins components |
| Good for **dense** graphs | Good for **sparse** graphs |
| $O(V^2)$ or $O(E\log V)$ | $O(E\log E)$ |

**Conclusion:** Prim's algorithm builds the MST greedily by repeatedly adding the cheapest edge connecting the current tree to a new vertex; for the example it produces the tree A–B, B–C, B–D, C–E with total weight **13**.
