# Session 8: Time Complexity

<style>
figure, .figure, .float { margin: 1.4em 0 1.8em 0; }
figure img, .float img { display: block; max-width: 100%; }
figcaption, .figcaption, .figure p.caption { margin-top: 0.3em; font-size: 0.88em; color: #555; }
.float img, .figure img { margin-left: auto; margin-right: auto; }
.float .figcaption, .figure p.caption { text-align: center; }
details { margin: -0.5em 0 2.2em 0; }
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
span.math.inline, .MathJax, mjx-container { white-space: nowrap; }
.stepper { width: 27em; max-width: 100%; box-sizing: border-box; margin: 1.4em auto 1.8em auto; border: 1px solid #c9d1d9; border-radius: 8px; padding: 0.6em 0.8em 0.6em 0.8em; background: #fff; }
.stepper-frame { height: 12em; display: flex; align-items: center; justify-content: center; }
.stepper img { display: none; height: 12em; max-width: 100%; margin: 0; }
.stepper img.on { display: block; }
.stepper-bar { display: grid; grid-template-columns: 5.6em 1fr 5.6em; align-items: center; column-gap: 0.6em; height: 3em; margin-top: 0.5em; }
.stepper-bar button { width: 5.6em; height: 2em; box-sizing: border-box; border: 1px solid #3e5496; background: #fff; color: #3e5496; border-radius: 5px; padding: 0; cursor: pointer; white-space: nowrap; }
.stepper-bar button.prev { grid-column: 1; justify-self: start; }
.stepper-bar button.next { grid-column: 3; justify-self: end; }
.stepper-bar button:disabled { border-color: #ccc; color: #bbb; cursor: default; }
.stepper-cap { grid-column: 2; text-align: center; font-size: 0.88em; line-height: 1.3; font-style: italic; color: #555; max-height: 2.6em; overflow: hidden; }
figure.wrap-right { float: right; width: 40%; margin: 0.3em 0 0.8em 1.4em; }
figure.wrap-right img { width: 100%; }
figure.wrap-right figcaption { text-align: left; }
.side-by-side { display: flex; align-items: center; gap: 1.6em; margin: 1.4em 0 1.8em 0; }
.side-by-side pre { flex: 1 1 60%; margin: 0; }
.side-by-side figure { flex: 0 0 34%; margin: 0; }
.side-by-side figure img { width: 100%; }
.side-by-side .hl-line { display: inline-block; width: 100%; background: #fde3a7; }
</style>

*Introduction to Computing for the Social Sciences · lecture transcript*

**Reading for this session:** Chapters 9 and 10 of Guttag, *Introduction to
Computation and Programming Using Python* (2016). References at the end.

---

## Contents

1. [Complexity](#complexity)
2. [Runtime analysis](#runtime-analysis)
3. [O-notation](#o-notation)

---

<!-- MOTIVATION-SECTION:BEGIN -->
## Motivating examples

<!-- MOTIVATION:M08-A:BEGIN -->
### A · Most friends and largest group of friends

You have the friendship network of 60 social media users, with 600 friendships
among them, and you ask two questions that sound similar. Who has the most
friends? Which is the largest group in which everybody is friends with
everybody else?

For the first question you can try every user and look up how many friends
they have, which takes 60 steps. For the second question you can try every possible
group of users and check whether all its members are friends with each other.
Every user is either in a group or not, so there are $2^{60}$ possible groups,
which is more than $10^{18}$. A computer that checks a billion groups per
second needs about 37 years, and twice as long if one more user joins the
network.

![*A friendship network. The blue user has the most friends, and the four orange users are the largest group in which everybody is friends with everybody else.*](../Slides/08-TimeComplexity/figures/08-clique.svg){width=45%}

Both questions are about the same network, and both can be answered by trying
every candidate. Why does that work for one of them and not for the other? Is
there a faster way to find the largest group?

<!-- MOTIVATION:M08-A:END -->
<!-- MOTIVATION:M08-B:BEGIN -->
### B · A computer 10,000 times faster

Your analysis of a set of social media posts takes one day on your laptop.
Then you get access to a supercomputer that is 10,000 times faster, and you
want to know how much more data you can analyze in one day. The answer depends
on your program. If it reads every post once, you can analyze 10,000 times
more posts. If it compares every pair of posts, you can analyze only 100 times
more. If it is the search for the largest group of friends of the first
example, the network can have 13 more users.

The machine is the same in the three cases. What is it about a program that
decides how much a faster computer helps?

<!-- MOTIVATION:M08-B:END -->

---

<!-- MOTIVATION-SECTION:END -->
## 1. Efficiency of selection sort {#complexity}
Recall selection sort from the Sorting Algorithms session. For a list of
length $n$ we search $n-1$ times for the minimum over a list of decreasing
length. The first search looks at $n-1$ elements, the search after the first
swap looks at $n-2$, the search after the second swap looks at $n-3$, and so
on. In total, the number of elements that we look at is

$$\sum_{i=1}^{n-1} i = \frac{(n-1)\,n}{2} \simeq \frac{n^2}{2}.$$

What does that mean in practice? Sorting a list of double the size takes four
times as long, and sorting a list of ten times the size takes a hundred times
as long. In this session you will learn to make statements of this kind. They
do not say anything about seconds or about your laptop. Instead, they say how
the cost of an algorithm scales with the size of its input, which is a
property of the algorithm itself.

---

## 2. Three kinds of complexity

The word complexity has three meanings in computer science:

- **Algorithmic complexity** typically refers to the time complexity of a
  given algorithm. It depends on the particular implementation.
- **Memory complexity** is the memory required during the calculation. For
  example, mergesort needs a stack because of the recursion plus a temporary
  second list, while quicksort in its optimal implementation only requires the
  stack.
- **Problem complexity** is the minimal effort needed to solve a problem,
  analyzed for typical cases. Its classification is independent of the
  specific algorithm but it depends on the algorithms known to solve the
  problem. We will learn more about it in the Theoretical Computer Science
  session.

The three meanings lead to three different kinds of claims. For example,
"sorting is $n\log n$" is a claim about the problem, "selection sort is $n^2$" is a claim about an algorithm, and "this Python implementation takes 4 seconds"
is a claim about an implementation on a machine.

Outside computer science the word complexity has a more general meaning, which
we can see by comparing complicated and complex systems. A *complicated*
system has many pieces with specific functions and well-defined relationships,
and it has been carefully engineered or designed. A *complex* system is
composed of many particles that interact following some forces or dynamics,
and its behavior follows from natural principles instead of from a design. For
example, a program with lots of lines of code, functions and objects is
complicated. A problem whose elements depend on each other, such as a graph,
can be complex, and the time required to solve it depends both on that
complexity and on the algorithms that we have to solve it.

We care about complexity for two reasons. First, problem complexity decides
whether we can in principle solve a problem in a reasonable amount of time.
Second, algorithmic and memory complexity determine whether solutions are
feasible to implement with the memory and time that are actually available.

---

## 3. Running time estimates {#running-time-estimates}

Assume that a home computer executes $10^8$ operations per second and a
supercomputer $10^{12}$. If we count $n^2$ operations for selection sort and $n \log_2 n$ for mergesort, we get the following running times to sort a
thousand, a million and a billion elements.

**Selection sort ($n^2$)**

| computer | thousand | million | billion |
|:---|:---:|:---:|:---:|
| home | instant | 2.8 hours | 317 years |
| super | instant | 1 second | 1.6 weeks |

**Mergesort ($n \log n$)**

| computer | thousand | million | billion |
|:---|:---:|:---:|:---:|
| home | instant | 0.2 sec | 5 min |
| super | instant | instant | instant |

We can read these tables horizontally and vertically. Horizontally, going from
a thousand to a million items with selection sort turns "instant" into hours,
and the size of the data that we work with keeps growing. Vertically, the
supercomputer is 10,000 times faster but it still takes more than a week to
sort a billion items with selection sort. Buying a bigger machine does not fix
a bad algorithm, while changing the algorithm turns 317 years into five
minutes on the same home computer. You can measure the same effect yourself in
the [Python examples notebook of this session](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples08-TimeComplexity.ipynb),
which times three solutions of one problem and extrapolates them to large
data.

Memory complexity and time complexity can differ, and the trade-off between
them is often relevant in practice. For example, memoization in the Recursion
session used more memory to save time. In this session we focus on time
complexity.

Time complexity varies in how it changes with the number of elements $n$. The
running time of some algorithms rises slowly at first and then sharply, while
the running time of others rises sharply at first and then slowly. This makes
certain algorithms more favorable for small $n$ and others for large $n$.

![*The running times of two algorithms. Algorithm A is faster for small inputs and algorithm B is faster for large inputs.*](../Slides/08-TimeComplexity/figures/08-crossover.svg)

Complexity may also vary depending on the data, so we distinguish between
worst-case, average-case and best-case complexity. For example, when we search
a value in a list of $n$ elements one by one, in the best case the value is
the first element and we need 1 comparison. In the worst case the value is the
last element or is missing and we need $n$ comparisons.

The analysis that we use in this session is deliberately simplified. It is an
approximate calculation of the time complexity in terms of the input size $n$.
It is machine independent because it is a property of the algorithm, and time
is measured in the number of basic computer steps.

---

## 4. Runtime analysis {#runtime-analysis}
The runtime of an algorithm sums up the time units needed per instruction. We
count them as follows:

| Instruction | Time units |
|:---|:---|
| **primitive operations**, i.e. assignments, comparisons and arithmetic operations | 1 time unit each, as a simplified measure |
| **loops** | the number of iterations times the time units per iteration |
| **method calls** | the time units of the method |
| **recursive calls** | the sum of all the calls inside the recursion |

Let's apply these rules to selection sort in Python. The figure below shows
the code on the left and the count of each line on the right. The six lines
that do the work are numbered from # 1 to # 6, and an arrow leads from each of
them to its row of the table. The lines of the outer loop are blue and the
lines of the nested loop are yellow.

![*Runtime analysis of selection sort, line by line.*](../Slides/08-TimeComplexity/figures/08-selection-runtime.svg)

We fill in the table in two steps. First, we count the primitive operations of
each line, which gives the column of time units. For example, line # 1 calls `range`, gets the length of the list and subtracts 1, so it takes 3 time units.

Second, we count how often each line runs. Line # 1 is a loop with a maximum
of $n-1$ iterations, and line # 3 is a nested loop with a maximum of $n-1$ iterations for each iteration of the outer loop. Therefore the blue lines # 1,
# 2 and # 6 run at most $n-1$ times, and the yellow lines # 3, # 4 and # 5 run
at most $(n-1) \times (n-1) = (n-1)^2$ times. We say "at most" because the
nested loop really runs $n-1$ times in the first iteration of the outer loop,
then $n-2$ times, and so on until it runs only once. Replacing the exact count
with its maximum is an upper-bound approximation, which is acceptable because
we only care about how the running time grows.

The contribution of a line is its time units multiplied by the number of times
that it runs:

| # | Time units | Runs at most | Contribution |
|:---:|:---:|:---:|:---:|
| 1 | 3 | $n-1$ times | $3\,(n-1)$ |
| 2 | 1 | $n-1$ times | $n-1$ |
| 3 | 3 | $(n-1)^2$ times | $3\,(n-1)^2$ |
| 4 | 1 | $(n-1)^2$ times | $(n-1)^2$ |
| 5 | 1 | $(n-1)^2$ times | $(n-1)^2$ |
| 6 | 2 | $n-1$ times | $2\,(n-1)$ |

Finally, we add the contributions and simplify the worst-case running time:

| Step | Worst-case running time |
|:---|:---:|
| add all the contributions | $(n-1) \times \big(3 + 1 + (n-1)\times(3+1+1) + 2\big)$ |
| add the time units of each loop | $(n-1) \times \big(6 + 5\,(n-1)\big)$ |
| multiply by $n-1$ | $6n - 6 + 5\,(n-1)^2$ |
| expand the square | $6n - 6 + 5n^2 - 10n + 5$ |
| collect the terms | $5n^2 - 4n - 1$ |

The asymptotically dominant term is $n^2$. Constant terms and lower-order
terms influence the runtime only marginally as $n$ grows, as the following
values show:

| $n$ | $5n^2$ | $4n + 1$ | $5n^2 - 4n - 1$ |
|:---:|:---:|:---:|:---:|
| 10 | 500 | 41 | 459 |
| 100 | 50,000 | 401 | 49,599 |
| 1,000 | 5,000,000 | 4,001 | 4,995,999 |

O-notation formalizes this observation. The 3 time units for `range` were a
guess, and a different guess would change the constant 5 but not the $n^2$.
The result of the analysis therefore does not depend on details that we cannot
know.

---

## 5. Best, average and worst case {#best-average-and-worst-case}

The *average* running time is the mean over all possible problem cases,
assuming that they are all equally likely. The *worst-case* running time is
the maximum over any possible problem case and the *best-case* running time is
the minimum. For sorting, the problem cases are the possible initial orders of
the list. When we select an algorithm we should have an idea of the
distribution of problem cases in order to reason about the average running
time. We mostly care about the average but we should check that the worst case
is not too bad or too frequent. An algorithm with a great average and a very
bad worst case works well until your data happens to be the worst case. For
example, the worst case of quicksort with the last element as pivot is an
already sorted list, which is an input that often appears in practice.

Insertion sort is an example of an algorithm whose cases differ. Its rationale
is to sort incrementally by pushing each value to the position where it
belongs among the elements that are already sorted:

```{=html}
<div class="side-by-side">
<pre>Procedure INSERTION-SORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 2 to n:
      key ← A[i]
      j ← i - 1
      While j &gt; 0 and A[j] &gt; key:
            A[j + 1] ← A[j]
            j ← j - 1
      A[j + 1] ← key</pre>
<figure>
<img src="../Slides/08-TimeComplexity/figures/08-insertion-sort.svg" alt="Insertion sort on an array of five elements">
<figcaption><em>Insertion sort on an array of five elements, with one iteration of the For loop per row. The sorted part is blue, the key has an orange frame and the arrow shows where the key is inserted.</em></figcaption>
</figure>
</div>
```

In the worst case the For loop runs $n-1$ times and the While loop runs
backwards all the way to $j = 0$, i.e. up to $n-1$ iterations. We count the
time units as we did for selection sort:

| Lines | Time units | Run at most |
|:---|:---:|:---:|
| `key ← A[i]` and `j ← i - 1` | 2 | $n-1$ times |
| the two comparisons of the While loop and its two assignments | 2 + 2 | $(n-1)^2$ times |
| `A[j + 1] ← key` | 1 | $n-1$ times |

The worst-case running time is therefore

$$(n-1) \times \big(2 + (n-1)\times(2+2) + 1\big)$$

This expression grows with $n^2$. The best case is an already sorted list.
There the While loop always stops at its first test because `A[j] > key` is
immediately false. The outer loop runs $n - 1$ times with a constant number of
time units each, so the best-case running time is linear, i.e. it grows with $n$.

```{=html}
<div class="side-by-side">
<pre>Procedure INSERTION-SORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 2 to n:
      key ← A[i]
      j ← i - 1
<span class="hl-line">      While j &gt; 0 and A[j] &gt; key:</span>
            A[j + 1] ← A[j]
            j ← j - 1
      A[j + 1] ← key</pre>
<figure>
<img src="../Slides/08-TimeComplexity/figures/08-insertion-sort-best.svg" alt="Insertion sort on an already sorted array">
<figcaption><em>Insertion sort on an already sorted array. Every key stays where it is, because the highlighted test is false at once.</em></figcaption>
</figure>
</div>
```

| Case | Input | Running time grows with |
|:---|:---|:---:|
| best | already sorted | $n$ |
| average | any order | $n^2$ |
| worst | sorted in reverse | $n^2$ |

Selection sort is different because its loops run to completion regardless of
the input, so its best case is $n^2$ too. If your data is nearly sorted, which
often happens with time series, identifiers and log files, insertion sort is
fast and selection sort is not.

What are the best and worst-case running times of quicksort? You can find this
question in the exercise sheet of this session. You can also see the three
cases in practice in the Python examples notebook of this session, which times
the best, average and worst case of a linear search on the same list.

---

## 6. Complexity of mergesort

For a recursive algorithm, the running time is also defined recursively. We
can see this with mergesort:

```
Procedure MERGE-SORT(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: A[p..r] is sorted
If p ≥ r
      then return without doing anything
      else q ← ⌊(p + r) / 2⌋
            MERGE-SORT(A, p, q)
            MERGE-SORT(A, q + 1, r)
            MERGE(A, p, q, r)
```

Let $n$ be the length of $A$. The best case is a single element and takes one
operation. Otherwise the last three lines do the work. There are two recursive
calls on arrays of length $n/2$, and the call to MERGE with an array of length $n$ takes $c \cdot n$ steps for some constant $c$. The running time therefore
satisfies

$$T(n) = T(n/2) + T(n/2) + c \cdot n = 2 \cdot T(n/2) + c \cdot n$$

We can unroll this recurrence by replacing $T$ on the right side by its own
definition again and again. For example, replacing $T(n/2)$ by $2 \cdot T(n/4) + c \cdot n/2$ gives $2 \cdot [2 \cdot T(n/4) + c \cdot n/2] + c \cdot n$, which is the second row of the table:

| Step | Subarrays | $T(n)$ |
|:---:|:---:|:---|
| 1 | 2 of length $n/2$ | $2 \cdot T(n/2) + c \cdot n$ |
| 2 | 4 of length $n/4$ | $2^2 \cdot T(n/4) + 2c \cdot n$ |
| 3 | 8 of length $n/8$ | $2^3 \cdot T(n/8) + 3c \cdot n$ |
| ⋮ | ⋮ | ⋮ |
| $k$ | $2^k$ of length $n/2^k$ | $2^k \cdot T(n/2^k) + k \cdot c \cdot n$ |

The recursion stops when the subarrays have one element, i.e. when $n/2^k = 1$, which means $k = \log_2 n$. Substituting this $k$ and $T(1) = 1$ gives

$$T(n) = 2^{\log_2 n} + \log_2 n \cdot c \cdot n = n + c \cdot n \log_2 n$$

The dominant term is $n \log_2 n$. There is also an intuition behind the
algebra. Each level of the recursion does $c \cdot n$ work in total because
every element is merged exactly once at that level, and there are $\log_2 n$ levels because halving $n$ that many times reaches 1. Multiplying the work per
level by the number of levels gives $c \cdot n \log_2 n$.

![*The levels of the mergesort recursion. Every level merges $n$ elements in total and there are $\log_2 n$ levels.*](../Slides/08-TimeComplexity/figures/08-mergesort-levels.svg)

---

## 7. Complexity of BFS

For graphs, the input size needs two numbers, namely the number of vertices $|V|$ and the number of edges $|E|$. Recall breadth-first search from the
Algorithms session:

![*Running time of BFS when the graph is stored as adjacency lists.*](../Slides/08-TimeComplexity/figures/08-bfs-runtime.svg)

The figure shows the pseudocode with the lines that we count. We reason about
the running time in two parts:

- **The $|V|$ part.** The blue lines put vertices into the queue and take them out. A vertex is enqueued only while it is white, and it is colored gray at that moment, so each vertex enters the queue exactly once and leaves it exactly once. All the blue lines together therefore run a number of times that grows with $|V|$.
- **The $|E|$ part.** The yellow lines go through the neighbors of the vertex $u$ that has just left the queue. With adjacency lists, the neighbors of $u$ are the entries of the list of $u$. In an undirected graph each edge appears in two lists, once for each of its ends, so over all vertices the lists have $2|E|$ entries. Each vertex leaves the queue once, so each list is read once and each edge is checked exactly twice.

Adding the two parts, the running time of BFS grows with $|V| + 2|E|$. We add
them instead of multiplying them because the For loop does not run $|E|$ times
for every vertex. It runs once for each neighbor of $u$, and the numbers of
neighbors of all the vertices add up to $2|E|$.

This count depends on how the graph is stored:

- **Adjacency lists.** As we have just seen, the running time of BFS grows with $|V| + 2|E|$.
- **Adjacency matrix.** To find the neighbors of $u$ we have to go through the whole row of $u$, which has $|V|$ cells, whether they hold an edge or not. We do this once for each vertex, so the running time of BFS grows with $|V|^2$.

As an example, take a social network with $10^6$ users and $10^7$ friendships.
BFS needs about $2 \times 10^7$ steps with adjacency lists and $10^{12}$ steps
with an adjacency matrix. We can learn two general things from this example.
When the input has more than one size parameter, the answer has more than one
term. In addition, the running time of an algorithm depends on the data
structure that stores its input, so the choice of data structure that we
discussed in the Algorithms session appears here as a difference in
complexity.

<figure class="wrap-right" style="width: 26%;">
<img src="../Slides/08-TimeComplexity/figures/manuel-blum.png" alt="Manuel Blum">
</figure>

A computer scientist who shaped the study of complexity is Manuel Blum. He was
born in Venezuela in 1938 and has been a professor of computer science at UC
Berkeley and, since 2001, at Carnegie Mellon University. He is one of the
inventors of the linear-time algorithm for finding the $k$-th smallest element
of a list, together with the calculation of its complexity. He received the
Turing Award for his contributions to the foundations of computational
complexity theory and its application to cryptography and program checking,
and he is one of the inventors of CAPTCHA as a Turing test. He is also known
for being the mentor of very influential computer scientists, namely three
Turing Award winners, several winners of the Gödel and Knuth prizes, and about
twenty professors of computer science at top US universities.

<div style="clear: both;"></div>

---

## 8. Asymptotic behavior and O-notation {#o-notation}
The *asymptotic behavior* of a function $f(x)$ describes its value towards
infinity. This includes the values of $f(x)$ as $x \rightarrow \infty$ or $x \rightarrow -\infty$ and the values of $x$ where $f(x) \rightarrow \infty$ or $f(x) \rightarrow -\infty$.

![*The asymptotic behavior of a function is how it continues towards infinity.*](../Slides/08-TimeComplexity/figures/08-asymptotic.svg)

O-notation describes classes of functions with specific asymptotic properties.
It is also called Big O notation, pronounced "big-oh", or Landau's symbol. The
idea is that the values of a given function, after some large value $n_0$, are
always larger than or equal to, or always smaller than or equal to, the values
of another function. Constants are not considered or are absorbed into an
arbitrarily chosen pre-factor. There are three notations, where $O$ refers to
the **upper bound**, $\Omega$ to the **lower bound** and $\Theta$ to the
**tight bound**, which is also called the exact bound. Of the three, $O$ is by
far the most used.

The upper bound $O(g(n))$ is the set of functions that grow no faster than $g$:

$$
\begin{aligned}
O(g(n)) = \{\, f(n) : {}& \text{there exist positive constants } c \text{ and } n_0 \text{ such that} \\
& 0 \le f(n) \le c\,g(n) \text{ for all } n \ge n_0 \,\}
\end{aligned}
$$

![*An upper bound. From $n_0$ on, the orange function $f(n)$ stays below the blue function $c\,g(n)$.*](../Slides/08-TimeComplexity/figures/08-bound-upper.svg){width=60%}

To show that a function is in one of these sets, we have to give values of $c$
and $n_0$ for which the definition holds. As an example, let's show that $f(n) = 3n^2 + 10n + 5$ is in $O(n^2)$, so $g(n) = n^2$. We replace the two
lower-order terms by terms with $n^2$ that are at least as large. We have $10n \le n^2$ for all $n \ge 10$, and $5 \le n^2$ for all $n \ge 3$. Both hold from $n = 10$ on, so for all $n \ge 10$

$$3n^2 + 10n + 5 \;\le\; 3n^2 + n^2 + n^2 \;=\; 5n^2.$$

The definition holds with $c = 5$ and $n_0 = 10$, and therefore $3n^2 + 10n + 5 \in O(n^2)$. These two numbers are only example values. Other
values work too, for example $c = 18$ and $n_0 = 1$, and finding one pair that
works is enough to prove the claim.

How do we show that a function is not in a class? As an example, let's ask
whether $f(n) = 2n^3 + n$ is in $O(n^2)$. No pair of constants works here, and
we can show it with the limit of the ratio of the two functions:

$$\lim_{n \to \infty} \frac{f(n)}{g(n)} = \lim_{n \to \infty} \frac{2n^3 + n}{n^2} = \lim_{n \to \infty} \left( 2n + \frac{1}{n} \right) = \infty.$$

The ratio grows beyond every constant $c$, so $f(n) \le c\,g(n)$ fails for
large $n$ whatever $c$ we choose, and therefore $2n^3 + n \notin O(n^2)$. In
general, for positive functions, if the limit of $f(n)/g(n)$ is a finite
number then $f \in O(g)$, and if the limit is $\infty$ then $f \notin O(g)$.
When the ratio is not easy to simplify, L'Hôpital's rule helps. If $f$ and $g$
both go to $\infty$, the limit of $f/g$ is the limit of the ratio of their
derivatives $f'/g'$. For example,

$$\lim_{n \to \infty} \frac{n}{\ln n} = \lim_{n \to \infty} \frac{1}{1/n} = \infty,$$

so $n \notin O(\log n)$.

The lower bound $\Omega(g(n))$ is the set of functions that grow no slower
than $g$:

$$
\begin{aligned}
\Omega(g(n)) = \{\, f(n) : {}& \text{there exist positive constants } c \text{ and } n_0 \text{ such that} \\
& 0 \le c\,g(n) \le f(n) \text{ for all } n \ge n_0 \,\}
\end{aligned}
$$

![*A lower bound. From $n_0$ on, $f(n)$ stays above $c\,g(n)$.*](../Slides/08-TimeComplexity/figures/08-bound-lower.svg){width=60%}

The exact bound $\Theta(g(n))$ is the set of functions that grow as fast as $g$, i.e. the functions for which $g$ is an upper and a lower bound at once:

$$
\begin{aligned}
\Theta(g(n)) = \{\, f(n) : {}& \text{there exist positive constants } c_1, c_2 \text{ and } n_0 \text{ such that} \\
& 0 \le c_1\,g(n) \le f(n) \le c_2\,g(n) \text{ for all } n \ge n_0 \,\}
\end{aligned}
$$

![*An exact bound. From $n_0$ on, $f(n)$ stays between $c_1\,g(n)$ and $c_2\,g(n)$.*](../Slides/08-TimeComplexity/figures/08-bound-exact.svg){width=60%}

In the three figures the bound only has to hold in the shaded region to the
right of $n_0$, and the functions can cross each other before it. The
definitions say two things. We ignore any finite prefix, which is the role of $n_0$, and we ignore any constant factor, which is the role of $c$. What
remains is how fast the function grows.

Some conventions of use follow from these definitions. People often write $f = O(g)$ instead of $f \in O(g)$, which is a tolerated abuse of notation that we
use too. The notation describes asymptotic upper, lower and exact bounds of a
function for large values. We are interested in the dominant terms for large
values only, for three reasons. More precise analyses are often very
cumbersome and unnecessary, constant factors may not be of interest, and a
linear acceleration is typically easy to achieve with new hardware. The goal
is to describe complexity through classes of functions. If the complexity is $O(f)$, this literally means that "it cannot get worse than $f$".

It is important to remember that $O$ is only an upper bound. It says that a
function does not grow faster than another one. The running time of selection
sort is in $O(n^2)$, but it is also in $O(n^3)$, in $O(2^n)$ and in $O(n!)$.
All four statements are true, but only the first one is informative. For this
reason, when we describe an algorithm we look for the tightest upper bound
that we can prove. An upper bound is tight if it is also a lower bound, as for
selection sort, whose running time is in $\Theta(n^2)$. In practice, when
people say that an algorithm is $O(n^2)$, they mean that its running time
grows like $n^2$ in the worst case.

The general
rules are to ignore constants and to ignore lower-order terms, because certain
terms dominate others in the following order.

$$O(1) \subset O(\log n) \subset O(n) \subset O(n \log n) \subset O(n^2) \subset O(2^n) \subset O(n!)$$

![*The number of operations of the common complexity classes for inputs of up to 40 elements. Each class is a set of functions, namely all the functions that stay in the shaded area below its curve, so each class contains the ones below it.*](../Slides/08-TimeComplexity/figures/08-growth-chart.svg)

The following table shows how fast some functions grow with $n$:

| $n$ | 1 | 10 | 100 | 1,000 | 10,000 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $\log_{10} n$ | 0 | 1 | 2 | 3 | 4 |
| $\log_2 n$ | 0 | $\approx 3$ | $\approx 7$ | $\approx 10$ | $\approx 13$ |
| $\sqrt{n}$ | 1 | $\approx 3$ | 10 | $\approx 32$ | 100 |
| $n^2$ | 1 | 100 | 10,000 | 1,000,000 | 100,000,000 |
| $n^3$ | 1 | 1,000 | 1,000,000 | 1,000,000,000 | $10^{12}$ |
| $2^n$ | 2 | 1,024 | $\approx 10^{30}$ | $\approx 10^{301}$ | $> 10^{3{,}000}$ |
| $1.1^n$ | $\approx 1$ | $\approx 3$ | $\approx 13{,}781$ | $\approx 2 \cdot 10^{41}$ | $> 10^{414}$ |
| $n!$ | 1 | 3,628,800 | $\approx 9 \cdot 10^{157}$ | $\approx 4 \cdot 10^{2{,}567}$ | $\approx 3 \cdot 10^{35{,}659}$ |
| $n^n$ | 1 | 10,000,000,000 | $10^{200}$ | $10^{3{,}000}$ | $10^{40{,}000}$ |

The logarithms and the square root barely grow, the polynomials $n^2$ and $n^3$ grow by a constant factor for every factor of 10 in $n$, and the last
four rows grow faster than any polynomial. For example, $2^n$ has 302 digits
for $n = 1{,}000$, and even $1.1^n$, which starts slowly, is larger than $n^3$ there.

In the same way, the running time of selection sort that we calculated above, $5n^2 - 4n - 1$, is $O(n^2)$, because we drop the constant 5 and the
lower-order terms $-4n$ and $-1$. Formally, we can take $c = 5$ and $n_0 = 1$, since $5n^2 - 4n - 1 \le 5n^2$ for all $n \ge 1$.

---

## 9. Using O-notation

Let's go back to the tables of running times above, which we can now label
properly. Selection sort is $O(n^2)$ and mergesort is $O(n \log n)$. Using
your laptop for an $O(n^2)$ algorithm is unfeasible for $n$ above a few
million. O-notation is a language to describe upper bounds on complexity. Here
are some sentences in that language that you should be able to write and to
read:

- **BFS.** The complexity of BFS is $O(|V|+|E|)$, because the runtime of BFS
  grows with $|V| + 2|E|$ and the constant 2 is dropped.
- **Sorting.** Mergesort is much better than selection sort, because the
  complexity of mergesort is $O(n \log n)$ and that of selection sort is $O(n^2)$.
- **Matrices.** Inverting matrices with the method taught in high school is $O(n^3)$.
- **Prime numbers.** Testing whether a number $k$ is prime with a brute-force
  algorithm that divides by all numbers up to $k-1$ is $O(k)$.
- **Hamiltonian paths.** A Hamiltonian path is a path that visits every vertex
  of a graph exactly once. Finding one with a brute-force algorithm that
  explores all paths is $O(|V|!)$.

![*A graph with a Hamiltonian path, drawn in red, from $s$ over $w$, $v$ and $u$ to $t$.*](../Slides/08-TimeComplexity/figures/08-hamiltonian.svg)

An $O(|V|!)$ algorithm is already useless for a graph of $|V| = 20$ vertices,
because $20!$ is more than $10^{18}$ paths. We will come back to problems of
this kind in the Theoretical Computer Science session.

---

## 10. The largest clique problem {#largest-clique}

Let's go back to the friendship network of the first motivating example. A
group of vertices in which every pair is connected is called a *clique*, and
the problem of finding the largest one is the largest clique problem. The
brute-force algorithm tries all $2^{|V|}$ groups of vertices and checks the
pairs of each group, which is $O(2^{|V|} \cdot |V|^2)$. Finding who has the
most friends only needs one look at each friendship, which is $O(|V| + |E|)$.
The two problems sound similar, but their brute-force algorithms are in very
different complexity classes.

![*The largest clique of this network has four vertices.*](../Slides/08-TimeComplexity/figures/08-clique.svg){width=45%}

Can we find the largest clique faster? There are several ideas:

- **Leave out hopeless candidates.** A member of a clique of size $k$ needs at least $k - 1$ friends, so users with fewer friends cannot be part of it.
- **Grow groups step by step.** We start with one user and add only users who are friends with all members so far. In this way we never look at groups that contain two users who are not friends.
- **Accept a good answer.** A greedy algorithm that always adds the next possible user is fast, but it can miss the largest clique.

The first two ideas save a lot of time in practice, but they do not change the
kind of growth. The best known algorithms that always find the largest clique
need about $O(1.2^{|V|})$ steps. This is far better than $2^{|V|}$, but it is
still exponential, because every four more users double the time. The table
shows the running times at a billion steps per second.

| $|V|$ | $2^{|V|}$ steps | $1.2^{|V|}$ steps |
|:---:|:---:|:---:|
| 20 | instant | instant |
| 60 | 37 years | instant |
| 100 | $4 \times 10^{13}$ years | 0.1 seconds |
| 200 | $5 \times 10^{43}$ years | 79 days |
| 300 | $6 \times 10^{73}$ years | 18 million years |

With $1.2^{|V|}$ steps, a network of 100 users is solved at once, but a
network of 300 users is out of reach. A problem is called **intractable** if
all known algorithms for it need more than polynomial time, so that they are
useless beyond small inputs. The largest clique problem is intractable in this
sense, because nobody knows an algorithm that solves it in polynomial time. In
the Theoretical Computer Science session we will learn about complexity
classes, which group problems by how hard they are. A number of common
social science applications lead to problems of this kind, and many of them
are about graphs and networks.

---

## 11. Why does this matter? Practical Python examples

Check the [practical Python examples in this Jupyter notebook](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples08-TimeComplexity.ipynb).
There, you will see three ways to find duplicate ids timed on samples of
growing size, how to read their growth rates from a plot and extrapolate them
to a billion rows, and how the same linear search has different best, average
and worst-case running times.

---

## 12. Check yourself

**1.** Simplify to O-notation: (a) 3n + 100, (b) n²/2 + 1,000n, (c) 2ⁿ + n¹⁰⁰, (d) log(n²).

<details><summary>Answer</summary>

(a) $O(n)$, because we drop the constant 100 and the factor 3. (b) $O(n^2)$,
because $1{,}000n$ is dominated for large $n$ even though it is bigger up to $n = 2{,}000$. (c) $O(2^n)$, because every exponential eventually beats every
polynomial. (d) $\log(n^2) = 2\log n$, so it is $O(\log n)$. The base of the
logarithm does not matter either, since $\log_a n$ and $\log_b n$ differ by a
constant factor.

</details>

**2.** An algorithm takes 1 second on n = 1,000. How long does it take on n = 10,000 if it is O(n), O(n log n), O(n²), O(2ⁿ)?

<details><summary>Answer</summary>

For $O(n)$ it takes 10 seconds. For $O(n\log n)$ it takes $10 \times \frac{\log 10{,}000}{\log 1{,}000} \approx 13$ seconds. For $O(n^2)$ it takes
100 seconds. For $O(2^n)$ it takes $2^{9{,}000}$ times longer, which is a
number with about 2,700 digits, so in practice it never finishes.

</details>

**3.** Is an O(n²) algorithm always slower than an O(n log n) one?

<details><summary>Answer</summary>

No, only for large enough $n$. O-notation says nothing about small $n$ and the
constants can differ by orders of magnitude. For example, insertion sort is $O(n^2)$ but it is faster than mergesort for $n$ up to roughly 30 to 60, which
is why real library sorts switch to insertion sort on small subarrays.

</details>

**4.** Your code loops over a list of 10⁵ items and for each does `if x in mylist`. Why is it slow, and what is the fix?

<details><summary>Answer</summary>

`x in mylist` is a linear scan, so the total is $10^5 \times 10^5 = 10^{10}$ operations, which takes hours. Converting `mylist` to a `set` or a `dict`
makes each test a hash lookup of roughly $O(1)$, so the total drops to $10^5$ operations, which takes milliseconds. A change of one line saves five orders
of magnitude, and this performance bug is very common in research code.

</details>

**5.** Prove that f(n) = 200n + 1,000,000 is in O(n³).

<details><summary>Answer</summary>

Take $c = 1$ and $n_0 = 101$. At $n = 101$ we have $n^3 = 1{,}030{,}301$ and $200n + 1{,}000{,}000 = 1{,}020{,}200$, so $f(n) \le n^3$ holds. Since $n^3 - 200n - 1{,}000{,}000$ is increasing for $n \ge 9$, because its derivative $3n^2 - 200$ is positive there, the inequality holds for all $n \ge 101$. The
claim is true because $O$ is an upper bound and a loose upper bound is still a
valid one. The tight bound is $\Theta(n)$.

</details>

---

## 13. References

- **Guttag, J. V. (2016).** *Introduction to Computation and Programming Using
  Python*, 2nd ed., MIT Press, chapters 9 and 10. The reading for this session.
- **Cormen, T. H., Leiserson, C. E., Rivest, R. L. & Stein, C. (2009).**
  *Introduction to Algorithms*, 3rd ed., chapter 3 (growth of functions) and
  chapter 4 (recurrences and the master theorem, the general form of the
  mergesort calculation above). Source of the formal $O$, $\Omega$ and $\Theta$ definitions.
- **Cormen, T. H. (2013).** *Algorithms Unlocked*, chapters 1 and 2.
- **Knuth, D. E. (1976).** "Big Omicron and big Omega and big Theta". *ACM
  SIGACT News* 8(2), 18–24. Where the modern convention for the three symbols
  was fixed.
- **Blum, M.,** profile and academic lineage:
  <https://www.technologyreview.com/2023/10/24/1081478/manuel-blum-theoretical-computer-science-turing-award-academic-advisor/>
- **Python time complexity of built-in operations:**
  <https://wiki.python.org/moin/TimeComplexity>. The practical reference behind
  check-yourself question 4.
