# DAA (Design and Analysis of Algorithms) — Assignment 2

**Unit: Divide and Conquer, Recurrences & Algorithm Analysis**

## Q1. Explain the Master Method for solving recursion.

### Definition (Wikipedia reference)

> **Master theorem (analysis of algorithms)** — *"In the analysis of algorithms, the master theorem for divide-and-conquer recurrences provides an asymptotic analysis of recurrence relations of the form $T(n) = aT(n/b) + f(n)$."* (Wikipedia)

### The Recurrence Form

$$T(n) = a\,T\!\left(\frac{n}{b}\right) + f(n)$$

where $a \geq 1$ = number of subproblems, $b > 1$ = factor by which the problem shrinks, and $f(n)$ = cost of dividing and combining.

The **critical exponent** is $n^{\log_b a}$. Compare $f(n)$ with it:

### Three Cases

**Case 1 — Leaf-heavy:** If $f(n) = O(n^{\log_b a - \varepsilon})$ for some $\varepsilon > 0$, then

$$T(n) = \Theta(n^{\log_b a})$$

**Case 2 — Balanced:** If $f(n) = \Theta(n^{\log_b a})$, then

$$T(n) = \Theta(n^{\log_b a}\log n)$$

**Case 3 — Root-heavy:** If $f(n) = \Omega(n^{\log_b a + \varepsilon})$ for some $\varepsilon > 0$ and the regularity condition $a f(n/b) \le c f(n)$ holds for some $c < 1$, then

$$T(n) = \Theta(f(n))$$

### Worked Examples

1. $T(n) = 2T(n/2) + n$: $\log_2 2 = 1$, $f(n)=n=\Theta(n)$ → **Case 2** → $T(n)=\Theta(n\log n)$.
2. $T(n) = 9T(n/3) + n$: $\log_3 9 = 2$, $f(n)=n=O(n^{2-\varepsilon})$ → **Case 1** → $T(n)=\Theta(n^2)$.
3. $T(n) = T(n/2) + n$: $\log_2 1 = 0$, $f(n)=n=\Omega(n^{1+\varepsilon})$ → **Case 3** → $T(n)=\Theta(n)$.

### Limitations

It does **not** apply when subproblems are not the same size, when $f(n)$ falls in the gap between cases, or when the recurrence is not of the form $aT(n/b)+f(n)$.

**Conclusion:** The master method gives the asymptotic complexity of divide-and-conquer recurrences by comparing $f(n)$ with $n^{\log_b a}$ in one of three cases, avoiding a full recursion tree.

---

## Q2. Multiply these matrices using Strassen's algorithm: $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, $B = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$. Find $C = A \times B$.

### Definition (Wikipedia reference)

> **Strassen's algorithm** — *"The Strassen algorithm is an algorithm for matrix multiplication that is faster than the standard matrix multiplication algorithm for large matrices, with a better asymptotic complexity."* (Wikipedia)

### Standard Result (verification)

$$C = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 7 & 10 \\ 15 & 22 \end{bmatrix}$$

### Strassen's Seven Products

Write $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ and $B = \begin{bmatrix} e & f \\ g & h \end{bmatrix} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$.

$$\begin{aligned}
M_1 &= (a+d)(e+h) = (1+4)(1+4) = 25\\
M_2 &= (c+d)\,e = (3+4)\times 1 = 7\\
M_3 &= a(f-h) = 1\times(2-4) = -2\\
M_4 &= d(g-e) = 4\times(3-1) = 8\\
M_5 &= (a+b)\,h = (1+2)\times 4 = 12\\
M_6 &= (c-a)(e+f) = (3-1)(1+2) = 6\\
M_7 &= (b-d)(g+h) = (2-4)(3+4) = -14
\end{aligned}$$

### Combine to Get C

$$\begin{aligned}
C_{11} &= M_1 + M_4 - M_5 + M_7 = 25 + 8 - 12 - 14 = 7\\
C_{12} &= M_3 + M_5 = -2 + 12 = 10\\
C_{21} &= M_2 + M_4 = 7 + 8 = 15\\
C_{22} &= M_1 - M_2 + M_3 + M_6 = 25 - 7 - 2 + 6 = 22
\end{aligned}$$

$$C = \begin{bmatrix} 7 & 10 \\ 15 & 22 \end{bmatrix}$$

This **matches** the standard product.

**Conclusion:** Strassen's algorithm computes the same product using **7 multiplications** instead of the usual **8**.

---

## Q3. Write down the Hiring Problem with its algorithm, and discuss its analysis with an example.

### Definition

The **hiring problem** models an agency that interviews $n$ candidates one by one and hires a new candidate whenever one is better than the best hired so far. It models the cost of updating the "best so far".

### Algorithm

```
HIRE-ASSISTANT(n)
1. best = 0                       // dummy candidate, worst possible
2. for i = 1 to n
3.     interview candidate i
4.     if candidate i is better than best
5.         best = i
6.         hire candidate i
```

**Cost model:** interview cost is low ($c_i$), hiring cost is high ($c_h$).
Total cost $= n\,c_i + m\,c_h$, where $m$ = number of hires.

### Analysis

- The number of **interviews** is always $n$.
- The number of **hires** $m$ is random.
- Candidate $i$ is hired exactly when candidate $i$ is the **best among the first $i$** candidates, which happens with probability $1/i$ for a random order.

Let $X_i = 1$ if candidate $i$ is hired. Then $E[X_i] = 1/i$, so

$$E[m] = \sum_{i=1}^{n} E[X_i] = \sum_{i=1}^{n}\frac{1}{i} = H_n = \ln n + O(1)$$

Hence the expected cost is

$$E[\text{cost}] = n\,c_i + O(c_h \log n)$$

### Example

For $n = 10$ candidates:

$$H_{10} = 1 + \frac12 + \cdots + \frac1{10} \approx 2.93$$

So on average about **3 hires** occur, even for 10 candidates.

- **Best case:** candidates arrive in increasing ability → all $n$ are hired (worst for cost).
- **Worst-case hiring cost:** $\Theta(n\,c_h)$.
- **Expected hiring cost:** $O(c_h \log n)$.

**Randomised version:** randomly permute the candidates first, so no adversary can force the worst case.

**Conclusion:** Although $n$ interviews always occur, the expected number of hires is only $O(\log n)$, giving an expected cost of $O(c_h \log n)$.

---

## Q4. Solve the recurrence $T(n) = 4T(n/2) + n^2$ using the Master Method.

### Step 1 — Identify parameters

$$a = 4,\qquad b = 2,\qquad f(n) = n^2$$

### Step 2 — Compute the critical exponent

$$\log_b a = \log_2 4 = 2 \quad\Rightarrow\quad n^{\log_b a} = n^2$$

### Step 3 — Compare $f(n)$ with $n^{\log_b a}$

$$f(n) = n^2 = \Theta(n^2) = \Theta(n^{\log_b a})$$

This is exactly the **balanced** situation → **Case 2** of the master theorem.

### Step 4 — Apply Case 2

$$T(n) = \Theta\!\left(n^{\log_b a}\log n\right) = \Theta(n^2\log n)$$

### Verification

The recursion tree has $\log_2 n$ levels, each contributing $n^2$ work, so total $= n^2\log_2 n$. ✓

$$\boxed{T(n) = \Theta(n^2\log n)}$$

**Conclusion:** Since $f(n)$ grows at exactly the same rate as $n^{\log_b a}$, Case 2 applies and the complexity is $\Theta(n^2\log n)$.

---

## Q5. Find the Maximum Sum Subarray of `{5, -2, 1, 7, -4, 9, -3}` using algorithmic steps. Specify the strategy.

### Definition

> **Maximum subarray problem** — *"The maximum sum subarray problem is the task of finding a contiguous subarray with the largest sum within a given one-dimensional array of numbers."* (Wikipedia)

### Strategy

We apply **Kadane's algorithm (Dynamic Programming)** — $O(n)$ time, $O(1)$ space.

### Algorithm

```
MAX-SUBARRAY(A)
1. max_so_far = A[1]
2. curr_max  = A[1]
3. for i = 2 to n
4.     curr_max = max(A[i], curr_max + A[i])
5.     max_so_far = max(max_so_far, curr_max)
6. return max_so_far
```

### Step-by-Step Trace

Array: $A = [5, -2, 1, 7, -4, 9, -3]$

| $i$ | $A[i]$ | $\max(A[i],\ curr+A[i])$ | curr_max | max_so_far |
|---|---|---|---|---|
| 1 | 5 | 5 | 5 | 5 |
| 2 | -2 | max(-2, 3) = 3 | 3 | 5 |
| 3 | 1 | max(1, 4) = 4 | 4 | 5 |
| 4 | 7 | max(7, 11) = 11 | 11 | **11** |
| 5 | -4 | max(-4, 7) = 7 | 7 | 11 |
| 6 | 9 | max(9, 16) = 16 | 16 | **16** |
| 7 | -3 | max(-3, 13) = 13 | 13 | 16 |

### Result

- **Maximum sum = 16**
- **Subarray = `{5, -2, 1, 7, -4, 9}`**
- **Time $O(n)$, Space $O(1)$.**

**Verification:** $5 - 2 + 1 + 7 - 4 + 9 = 16$; adding $-3$ gives $13 < 16$.

**Conclusion:** Using Kadane's DP strategy, the maximum sum is **16** for the subarray `{5, -2, 1, 7, -4, 9}`, found in linear time.

---

## Q6. Explain Strassen's algorithm for matrix multiplication and discuss its time complexity.

### Definition

Strassen's algorithm is a divide-and-conquer algorithm that reduces the scalar multiplications per $2\times2$ block from **8 to 7**, improving the asymptotic complexity over the naive method.

### Naive Matrix Multiplication

$$T(n) = 8\,T(n/2) + \Theta(n^2) = \Theta(n^3)$$

because each of the $n^2$ output entries needs $n$ multiplications.

### Strassen's Idea — 7 Multiplications

Split each matrix into four $\frac{n}{2}\times\frac{n}{2}$ blocks:

$$A = \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix}, \qquad B = \begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix}$$

$$\begin{aligned}
M_1 &= (A_{11}+A_{22})(B_{11}+B_{22})\\
M_2 &= (A_{21}+A_{22})B_{11}\\
M_3 &= A_{11}(B_{12}-B_{22})\\
M_4 &= A_{22}(B_{21}-B_{11})\\
M_5 &= (A_{11}+A_{12})B_{22}\\
M_6 &= (A_{21}-A_{11})(B_{11}+B_{12})\\
M_7 &= (A_{12}-A_{22})(B_{21}+B_{22})
\end{aligned}$$

$$\begin{aligned}
C_{11} &= M_1 + M_4 - M_5 + M_7\\
C_{12} &= M_3 + M_5\\
C_{21} &= M_2 + M_4\\
C_{22} &= M_1 - M_2 + M_3 + M_6
\end{aligned}$$

### Time Complexity

$$T(n) = 7\,T\!\left(\frac{n}{2}\right) + \Theta(n^2)$$

Using the master theorem: $a=7$, $b=2$, $\log_2 7 \approx 2.807$, and $f(n)=n^2=O(n^{2.807-\varepsilon})$ → **Case 1**:

$$T(n) = \Theta(n^{\log_2 7}) \approx \Theta(n^{2.807})$$

| Algorithm | Recurrence | Complexity |
|---|---|---|
| Naive | $8T(n/2)+n^2$ | $\Theta(n^3)$ |
| **Strassen** | $7T(n/2)+n^2$ | $\Theta(n^{2.807})$ |

### Advantages / Disadvantages

**Advantages:** asymptotically faster for large matrices; fewer multiplications.
**Disadvantages:** larger constant factor, extra additions/subtractions, more memory, less numerical stability; worthwhile only for large $n$.

**Conclusion:** Strassen uses 7 block multiplications instead of 8, giving $\Theta(n^{\log_2 7})=\Theta(n^{2.807})$, an asymptotic improvement over naive $\Theta(n^3)$.

---

## Q7. What is the maximum sub-array problem? How can we find the maximum sub-array from an array? Explain with an example.

### Definition

> **Maximum subarray problem** — *"The maximum sum subarray problem is the task of finding a contiguous subarray with the largest sum within a given one-dimensional array of numbers."* (Wikipedia)

Given $A[1..n]$ of positive and negative numbers, find the **contiguous subarray** with the **largest sum**. (Applications: stock-price analysis, image processing, genomics.)

### Methods

1. **Brute force** — check all subarrays → $O(n^2)$ or $O(n^3)$.
2. **Divide and Conquer** — $O(n\log n)$.
3. **Kadane's algorithm (DP)** — $O(n)$, optimal.

### Kadane's Algorithm

Keep `curr_max` = best sum of a subarray ending at the current position, and `max_so_far` = best sum seen. At each element, `curr_max = max(A[i], curr_max + A[i])`, then update `max_so_far`.

### Example

Array $A = [5, -2, 1, 7, -4, 9, -3]$:

| Step | Element | curr_max | max_so_far |
|---|---|---|---|
| 1 | 5 | 5 | 5 |
| 2 | -2 | 3 | 5 |
| 3 | 1 | 4 | 5 |
| 4 | 7 | 11 | 11 |
| 5 | -4 | 7 | 11 |
| 6 | 9 | 16 | 16 |
| 7 | -3 | 13 | 16 |

**Maximum sum = 16**, subarray $[5, -2, 1, 7, -4, 9]$.

**Verification:** $5-2+1+7-4+9 = 16$; including $-3$ gives $13 < 16$.

### Divide and Conquer (brief)

Split at the middle; the answer is the maximum of (1) best subarray in the left half, (2) best in the right half, (3) best crossing the middle. Recurrence $T(n)=2T(n/2)+O(n)=O(n\log n)$.

**Conclusion:** The maximum subarray problem finds the contiguous segment with the largest sum; Kadane's algorithm solves it in $O(n)$, and the example gives sum **16**.

---

## Q8. What is the time complexity of an algorithm? Explain with the insertion sort algorithm.

### Definition

> **Time complexity** — *"Time complexity is the computational complexity that describes the amount of computer time it takes to run an algorithm, usually expressed as a function of the input size."* (Wikipedia)

It counts the number of **basic operations** as a function of input size $n$, ignoring machine-dependent constants, and is expressed using $O$, $\Omega$, $\Theta$.

### Insertion Sort

```
INSERTION-SORT(A)
1. for j = 2 to A.length
2.     key = A[j]
3.     i = j - 1
4.     while i > 0 and A[i] > key
5.         A[i+1] = A[i]
6.         i = i - 1
7.     A[i+1] = key
```

### Complexity Analysis

- **Best case** (already sorted): the `while` condition fails immediately → $T(n)=\Theta(n)$.
- **Worst case** (reverse sorted): each element is compared with and shifts all previous elements →

$$T(n) = \sum_{j=2}^{n} j = \frac{n(n+1)}{2} - 1 = \Theta(n^2)$$

- **Average case** (random): about half the previous elements are greater → $\Theta(n^2)$.

### Example

Sort $A = [5, 2, 4, 6, 1, 3]$:

- $j=2$: key $=2$, shift 5 → $[2,5,4,6,1,3]$
- $j=3$: key $=4$, shift 5 → $[2,4,5,6,1,3]$
- $j=4$: key $=6$, no shift → $[2,4,5,6,1,3]$
- $j=5$: key $=1$, shift 6,5,4,2 → $[1,2,4,5,6,3]$
- $j=6$: key $=3$, shift 6,5,4 → $[1,2,3,4,5,6]$

| Case | Input | Comparisons | Complexity |
|---|---|---|---|
| Best | Sorted | $n-1$ | $\Theta(n)$ |
| Average | Random | $\approx n^2/4$ | $\Theta(n^2)$ |
| Worst | Reverse sorted | $n(n-1)/2$ | $\Theta(n^2)$ |

**Conclusion:** Time complexity measures operations as a function of input size; insertion sort is $\Theta(n)$ on sorted data but $\Theta(n^2)$ on reverse-sorted data, so it suits small or nearly-sorted arrays.

---

## Q9. Given time complexities $O(2^n)$ and $O(n^2)$, which algorithm runs faster? Why?

**Answer:** For sufficiently large $n$, the algorithm with **$O(n^2)$** runs **faster**.

**Reason:** $n^2$ is polynomial, while $2^n$ is exponential, and exponential growth eventually dominates any polynomial:

$$\lim_{n\to\infty} \frac{n^2}{2^n} = 0$$

| $n$ | $n^2$ | $2^n$ |
|---|---|---|
| 4 | 16 | 16 |
| 5 | 25 | 32 |
| 10 | 100 | 1,024 |
| 20 | 400 | 1,048,576 |
| 50 | 2,500 | $\approx 10^{15}$ |

For tiny $n$ (≤4) they are close, but from $n=5$ onward $2^n$ overtakes and quickly becomes impractical.

**Conclusion:** Asymptotically $O(n^2)$ is far faster than $O(2^n)$; exponential algorithms are feasible only for very small inputs.

---

## Q10. What is a recurrence relation? What are the different ways of solving it? Explain any one with an example.

### Definition

> **Recurrence relation** — *"A recurrence relation is an equation that recursively defines a sequence, once one or more initial terms are given: each further term is defined as a function of the preceding terms."* (Wikipedia)

In algorithm analysis, a recurrence expresses $T(n)$ in terms of smaller input sizes, e.g. $T(n)=2T(n/2)+n$.

### Ways to Solve a Recurrence

1. **Substitution method** — guess the form, then prove by induction.
2. **Recursion-tree method** — draw the tree and sum per-level costs.
3. **Master theorem** — direct formula for $aT(n/b)+f(n)$.
4. **Characteristic equation / generating functions** — for linear homogeneous recurrences.
5. **Iteration method** — repeatedly substitute until a base case is reached.

### Explanation: Substitution Method

Solve $T(n)=2T(n/2)+n$, $T(1)=1$.

**Guess:** $T(n)=O(n\log n)$, i.e. $T(n)\le c\,n\log n$.

**Assume** for $n/2$: $T(n/2)\le c\,(n/2)\log(n/2)$.

**Substitute:**

$$\begin{aligned}
T(n) &\le 2\left[c\frac{n}{2}\log\frac{n}{2}\right] + n\\
&= c\,n\log\frac{n}{2} + n\\
&= c\,n(\log n - 1) + n\\
&= c\,n\log n - (c-1)n
\end{aligned}$$

For $c\ge 1$, $-(c-1)n\le 0$, so $T(n)\le c\,n\log n=O(n\log n)$.

**Base case:** start at $n_0=2$ where $T(2)=4\le 2c$ holds for $c\ge 2$.

**Lower bound:** symmetric argument gives $\Omega(n\log n)$, hence

$$T(n)=\Theta(n\log n)$$

**Conclusion:** A recurrence defines a function via smaller inputs; the substitution method guesses the asymptotic form and proves it by induction, giving $\Theta(n\log n)$ here.

---

## Q11. Explain the Divide and Conquer (D & C) strategy. What happens in D & C?

### Definition

> **Divide-and-conquer algorithm** — *"Divide and conquer is an algorithm design paradigm that works by recursively breaking down a problem into two or more sub-problems of the same or related type, until these become simple enough to be solved directly."* (Wikipedia)

### The Three Steps

1. **Divide** — break the problem into smaller subproblems of the same type.
2. **Conquer** — solve the subproblems recursively; solve directly if small enough (base case).
3. **Combine** — merge the subproblem solutions into the original solution.

### What Happens in D & C

- The problem size **shrinks** at each recursion (typically by half).
- Each level performs some **linear or polynomial work** for splitting and merging.
- Recursion **bottoms out** at a base case of size 0 or 1.
- The total cost is captured by a recurrence $T(n)=aT(n/b)+f(n)$, solved by the master theorem or recursion tree.

### Classic Examples

| Problem | Divide | Combine | Complexity |
|---|---|---|---|
| Merge Sort | Split into halves | Merge sorted halves | $O(n\log n)$ |
| Quick Sort | Partition | Concatenate | $O(n\log n)$ avg |
| Binary Search | Halve the array | None | $O(\log n)$ |
| Strassen | Block split | 7 products | $O(n^{2.807})$ |
| Max Subarray | Split at mid | Combine cross-sum | $O(n\log n)$ |

### Advantages / Disadvantages

**Advantages:** lower complexity, naturally parallelisable, modular, efficient for large inputs.
**Disadvantages:** recursion overhead, extra memory (stack), not always better for small inputs, merge cost can dominate.

**Conclusion:** Divide and Conquer solves a problem by dividing it into independent subproblems, solving them recursively, and combining the results — turning many $O(n^2)$ problems into $O(n\log n)$ algorithms.

---

## Q12. Write the algorithm for Binary Search using the D & C method.

### Definition

> **Binary search** — *"Binary search is a search algorithm that finds the position of a target value within a sorted array by repeatedly dividing the search interval in half."* (Wikipedia)

### Approach

For a **sorted** array, compare the target with the middle element: if equal → found; if smaller → search the **left half**; if larger → search the **right half**. This is Divide and Conquer with no combine step.

### Recursive Algorithm (D & C)

```
BINARY-SEARCH(A, low, high, key)
1. if low > high
2.     return -1                              // not found
3. mid = floor((low + high) / 2)
4. if A[mid] == key
5.     return mid                             // found
6. else if key < A[mid]
7.     return BINARY-SEARCH(A, low, mid - 1, key)    // left half
8. else
9.     return BINARY-SEARCH(A, mid + 1, high, key)   // right half
```

### Iterative Version

```
ITERATIVE-BINARY-SEARCH(A, key)
1. low = 1, high = A.length
2. while low <= high
3.     mid = floor((low + high) / 2)
4.     if A[mid] == key return mid
5.     else if A[mid] < key low = mid + 1
6.     else high = mid - 1
7. return -1
```

### Recurrence and Complexity

$$T(n) = T\!\left(\frac{n}{2}\right) + O(1)$$

$a=1, b=2$, $\log_2 1 = 0$, $f(n)=O(1)=\Theta(1)$ → **Case 2** → $T(n)=\Theta(\log n)$.

### Example

Search $7$ in $A = [1, 3, 5, 7, 9, 11, 13]$:

| Step | low | high | mid | $A[mid]$ | Action |
|---|---|---|---|---|---|
| 1 | 1 | 7 | 4 | 7 | Found at index 4 |

Search $11$:

| Step | low | high | mid | $A[mid]$ | Action |
|---|---|---|---|---|---|
| 1 | 1 | 7 | 4 | 7 | $11>7$ → right |
| 2 | 5 | 7 | 6 | 11 | Found at index 6 |

**Conclusion:** Binary search applies divide and conquer by halving the sorted array each step, achieving $\Theta(\log n)$ time — far better than linear $\Theta(n)$ search.

---

## Q13. Define Recursion. Explain the Substitution Method for solving any recurrence (take your own example).

### Definition

> **Recursion (computer science)** — *"Recursion is a method of solving a computational problem where the solution depends on solutions to smaller instances of the same problem. Recursion solves such problems by using functions that call themselves from within their own code."* (Wikipedia)

A recursive algorithm has a **base case** that stops the recursion and a **recursive case** that calls itself on a smaller input.

### Substitution Method

1. **Guess** the form of the solution (e.g. $O(n\log n)$).
2. **Verify** by substitution using mathematical induction.
3. **Prove** the bound for all $n\ge n_0$ by choosing suitable constants.

### Own Example: $T(n)=2T(n/2)+1$

**Guess:** $T(n)=O(n)$, i.e. $T(n)\le c\,n$.

**Substitute** assuming $T(n/2)\le c\,(n/2)$:

$$T(n) = 2\left(c\frac{n}{2}\right) + 1 = c\,n + 1 > c\,n$$

The direct guess fails. **Refine** to $T(n)\le c\,n-b$:

$$T(n) = 2\left(c\frac{n}{2}-b\right) + 1 = c\,n - 2b + 1$$

We need $-2b+1\le 0$, i.e. $b\ge 0.5$. Choosing $b=1$ works, so $T(n)\le c\,n-1$.

**Base case:** $T(1)=1\le c-1$ for $c\ge 2$. Therefore $T(n)=O(n)$, and similarly $T(n)=\Theta(n)$.

**Conclusion:** Recursion solves a problem via smaller instances of itself; the substitution method guesses a bound and proves it by induction, giving $T(n)=\Theta(n)$ for $T(n)=2T(n/2)+1$.

---

## Q14. Explain the Maximum Sum Subarray problem and its solution using the divide and conquer strategy.

### Definition

> **Maximum subarray problem** — *"The maximum sum subarray problem is the task of finding a contiguous subarray with the largest sum within a given one-dimensional array of numbers."* (Wikipedia)

Given $A[1..n]$, find a contiguous subarray $A[i..j]$ maximising $\sum_{k=i}^{j}A[k]$.

### Divide and Conquer Solution

Split at $mid$. The answer is the best of:
1. subarray entirely in the **left half**,
2. subarray entirely in the **right half**,
3. subarray **crossing** the midpoint = maximum suffix of the left half + maximum prefix of the right half.

### Algorithm

```
MAX-SUBARRAY(A, low, high)
1. if low == high
2.     return (low, high, A[low])            // base case
3. mid = floor((low + high)/2)
4. (l_low, l_high, l_sum) = MAX-SUBARRAY(A, low, mid)
5. (r_low, r_high, r_sum) = MAX-SUBARRAY(A, mid+1, high)
6. (c_low, c_high, c_sum) = MAX-CROSSING(A, low, mid, high)
7. return the tuple with the largest sum among the three

MAX-CROSSING(A, low, mid, high)
1. left_sum = -infinity, sum = 0
2. for i = mid down to low
3.     sum = sum + A[i]
4.     if sum > left_sum: left_sum = sum; max_left = i
5. right_sum = -infinity, sum = 0
6. for j = mid+1 to high
7.     sum = sum + A[j]
8.     if sum > right_sum: right_sum = sum; max_right = j
9. return (max_left, max_right, left_sum + right_sum)
```

### Recurrence and Complexity

$$T(n) = 2T(n/2) + \Theta(n)$$

$a=2, b=2$, $\log_2 2 = 1$, $f(n)=\Theta(n)=\Theta(n^1)$ → **Case 2** → $T(n)=\Theta(n\log n)$.

### Worked Example

Array $A = [5, -2, 1, 7, -4, 9, -3]$, $mid = 4$.

- **Left half** $[5, -2, 1, 7]$: best = whole = $11$.
- **Right half** $[-4, 9, -3]$: best = $[9] = 9$.
- **Crossing:** max suffix of left = $11$; max prefix of right = $-4+9 = 5$; crossing sum $= 11+5 = 16$.

**Combine:** $\max(11, 9, 16) = 16$ for subarray `{5, -2, 1, 7, -4, 9}`.

| Approach | Time | Space |
|---|---|---|
| Brute force | $O(n^2)$ | $O(1)$ |
| **Divide & conquer** | $O(n\log n)$ | $O(\log n)$ |
| Kadane (DP) | $O(n)$ | $O(1)$ |

**Conclusion:** The divide-and-conquer solution recursively finds the best left and right subarrays, computes the best crossing subarray in linear time, and combines — giving $\Theta(n\log n)$; for the example the maximum sum is **16**.
