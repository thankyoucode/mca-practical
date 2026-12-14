# DAA (Design and Analysis of Algorithms) — Assignment 1

**Unit: Fundamentals of Algorithms & Asymptotic Analysis**

## Q1. Define the following terms.

### i. Space Complexity

> *"Space complexity is the amount of memory space required by an algorithm to run to completion as a function of the input size."* (Wikipedia — Space complexity)

Space complexity has two parts:
1. **Fixed part** — independent of input size (program code, constants, simple variables).
2. **Variable part** — depends on input size (arrays, dynamic memory, recursion stack).

It is expressed using asymptotic notation, e.g. $O(1)$, $O(n)$, $O(n^2)$.

### ii. Algorithm

> *"An algorithm is a finite sequence of mathematically rigorous instructions, typically used to solve a class of specific problems or to perform a computation."* (Wikipedia — Algorithm)

**Properties:** finiteness, definiteness, input, output, effectiveness.

### iii. Which kinds of problems are solved by algorithms?

- **Sorting and searching** — Merge Sort, Quick Sort, Binary Search.
- **Graph problems** — shortest path (Dijkstra), minimum spanning tree, connectivity.
- **Optimization problems** — Knapsack, Travelling Salesman Problem.
- **String and geometry problems** — pattern matching (KMP), closest pair of points.

### iv. Recursion

A technique in which a function calls itself, directly or indirectly, on a **smaller instance** of the same problem.

- **Base case** — stops the recursion.
- **Recursive step** — reduces the problem and calls itself.

Example: $n! = n \times (n-1)!$, with $0! = 1$.

### v. Iteration

Repetition of a set of instructions using loops (`for`, `while`, `do-while`) until a termination condition is satisfied. It uses loop variables instead of call-stack frames, so memory overhead is generally lower than recursion.

### vi. Binary Search

> *"Binary search is a search algorithm that finds the position of a target value within a sorted array by repeatedly halving the search interval."* (Wikipedia — Binary search)

- Works only on **sorted** data.
- Uses the **Divide and Conquer** principle.
- Compares the target with the middle element and discards one half.
- Time complexity: $O(\log n)$.

### vii. Define Algorithm (alternative formulation)

An algorithm is a well-defined computational procedure that takes some value(s) as input, processes it through a finite sequence of steps, and produces some value(s) as output.

### viii. Optimal Solution

A **feasible solution** that gives the best possible outcome among all valid alternatives — maximum profit/value or minimum cost/time/resources.

---

## Q2. Define the term analysis of an algorithm. State the reason why analysis is required.

**Analysis of an algorithm** is the theoretical study of the resources (time and space) required by an algorithm as a function of input size $n$, independent of hardware, language, or compiler.

**Why analysis is required**

1. **Predictability and scalability** — tells whether the algorithm will work on large inputs.
2. **Comparison** — chooses the best algorithm among alternatives (e.g. Bubble Sort vs Merge Sort).
3. **Resource planning** — estimates hardware and memory needs before deployment.
4. **Bottleneck identification** — helps optimise inefficient parts.

---

## Q3. Explain asymptotic notation in analyzing an algorithm.

Asymptotic notations describe the growth rate of a function as $n \to \infty$, ignoring constant factors and lower-order terms.

**1. Big-O — $O(g(n))$ (upper bound)**

$f(n) = O(g(n))$ if there exist positive constants $c$ and $n_0$ such that

$$0 \le f(n) \le c \cdot g(n) \quad \text{for all } n \ge n_0$$

It gives the **worst-case** guarantee.

**2. Omega — $\Omega(g(n))$ (lower bound)**

$$0 \le c \cdot g(n) \le f(n) \quad \text{for all } n \ge n_0$$

It gives the **best-case** guarantee.

**3. Theta — $\Theta(g(n))$ (tight bound)**

$f(n) = \Theta(g(n))$ when $f(n) = O(g(n))$ **and** $f(n) = \Omega(g(n))$.

**Example:** $3n^2 + 5n + 2 = O(n^2)$, $\Omega(n^2)$, and $\Theta(n^2)$.

---

## Q4. Write the characteristics of Best case, Worst case, and Average case.

| Case | Meaning | Characteristics |
|---|---|---|
| **Best case** | Minimum time for input of size $n$ | Best input arrangement (e.g. target at the first position); denoted by $\Omega$; rarely used for guarantees |
| **Worst case** | Maximum time for input of size $n$ | Most unfavourable input (e.g. target absent); denoted by $O$; most important for guaranteed performance |
| **Average case** | Expected time over all inputs of size $n$ | Assumes random input distribution; denoted by $\Theta$; realistic but mathematically complex |

**Example (Linear Search):** best $O(1)$, worst $O(n)$, average $O(n)$.

---

## Q5. For the given pair of functions, determine whether $f(n) = n^2$ is $O(g(n))$, $\Omega(g(n))$, or $\Theta(g(n))$ for $g(n) = 2^n$. Justify.

**Answer:** $f(n) = O(g(n))$, i.e. $n^2 = O(2^n)$.

**Justification:** Exponential growth eventually dominates polynomial growth. Using limits,

$$\lim_{n \to \infty} \frac{n^2}{2^n} = 0$$

Since the limit is $0$, $n^2$ grows slower than $2^n$. Hence $n^2 = O(2^n)$. It is **not** $\Omega(2^n)$ and **not** $\Theta(2^n)$.

---

## Q6. Arrange the given notations in increasing order of their values: $\log n,\ n^2,\ n\log n,\ n,\ 2^n,\ n^3,\ n!$

$$\log n \;<\; n \;<\; n\log n \;<\; n^2 \;<\; n^3 \;<\; 2^n \;<\; n!$$
