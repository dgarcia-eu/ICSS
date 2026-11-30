# Solutions to Exercise Sheet 8: Time Complexity

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

---

## Exercise 1: Algorithmic complexity

a) The outer loop of REPEATED-MINIMUM-SEARCH runs $n - 1$ times. In iteration $i$ the inner loop goes from $i + 1$ to $n$, so it makes $n - i$ comparisons
to find the minimum of the unsorted part. Removing the minimum and inserting
it at position $i$ shifts the elements between the two positions if the list
is an array, which takes up to $n - i$ moves, and all the other lines take a
constant number of time units. We add the comparisons over all iterations:

| Iteration $i$ | 1 | 2 | 3 | … | $n - 1$ | Total |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| comparisons | $n - 1$ | $n - 2$ | $n - 3$ | … | 1 | $\dfrac{n\,(n-1)}{2}$ |

The moves are of the same order, so the running time grows with $n^2$ and the
time complexity is $\mathbf{O(n^2)}$. It is the same on every input because
neither loop stops early.

b) Bellman-Ford initializes every vertex in lines 2 to 4, which costs $O(|V|)$. Then it runs the loop of line 6 exactly $|V| - 1$ times. Each of
those iterations runs the loop of line 7 over **every** edge and does a
constant amount of work per edge, namely one comparison and at most two
assignments. The nested loops therefore cost $(|V| - 1) \cdot |E|$ operations
and the total is $\mathbf{O(|V| \cdot |E|)}$, because the initialization is
dominated. In comparison, BFS is $O(|V| + |E|)$ because it looks at each edge
a constant number of times, so allowing negative weights costs an extra factor
of $|V|$.

## Exercise 2: A complexity example

a)
```
Procedure K-SMALLEST-ELEMENT(L, k)
Inputs:
      L: a list of N comparable elements
      k: an integer with 1 ≤ k ≤ N
Result: the k-th smallest element of L
For t = 1 to k:
      m ← 1
      For j = 2 to length(L):
            If L[j] < L[m]
                  then m ← j
      smallest ← L[m]
      If t < k
            then remove L[m] from L
return smallest
```

Each pass finds the current minimum and removes it, so after $k - 1$ removals
the minimum of what is left is the $k$-th smallest element of the original
list.

b) **Yes.** With $k = 1$ the outer loop runs once and the inner loop makes $N - 1$ comparisons, so the running time is $f(N) = N - 1 + c'$ for some
constant $c'$ of bookkeeping. By definition, $f \in O(N^2)$ if there are
constants $c > 0$ and $n_0$ such that $f(N) \le c N^2$ for all $N \ge n_0$.
Take $c = 1$ and $n_0 = c' + 2$. Then for all $N \ge n_0$ we have $c' \le N - 2$, so $N - 1 + c' \le 2N - 3 \le 2N \le N^2$, where the last
step holds because $N \ge 2$. Therefore $f(N) \in O(N^2)$. $O$ gives an
**upper** bound that does not have to be tight. $f(N)$ is also in $O(N)$ and $O(N)$ is the tight bound ($f \in \Theta(N)$), but membership in $O(N^2)$ is
still a true statement. Answering "no, it is $O(N)$" confuses $O$ with $\Theta$.

c) With $k$ growing like $\sqrt{N}$ the algorithm costs about $k \cdot N = N^{1.5}$ comparisons, which grows faster than $N \log N$. We can therefore
sort the list once with mergesort in $O(N \log N)$ and read the element at
position $k$ in constant time. The total of $O(N \log N)$ is lower than $N^{1.5}$ for large $N$ and every further query about any position costs
nothing more. An alternative that needs less memory is to scan the list once
while keeping the $k$ smallest elements seen so far in a max-heap of size $k$,
which costs $O(N \log k)$ time and only $O(k)$ memory. The rationale is the
same in both cases, because each of the $k$ searches costs a full pass over
the data while one sort or one organized pass costs it only once.

## Exercise 3: O-notation

a) **Yes.** We need $c$ and $n_0$ with $200n + 1{,}000{,}000 \le c\,n^3$ for all $n \ge n_0$. For $n \ge 100$ we have $n^3 \ge 1{,}000{,}000$, so the constant
term is at most $n^3$, and $200n \le 200n^3$ for every $n \ge 1$. Hence $200n + 1{,}000{,}000 \le 200n^3 + n^3 = 201\,n^3$ for all $n \ge 100$, so the
definition holds with $c = 201$ and $n_0 = 100$. The bound is valid although
it is very loose, and the tight statement is $f \in \Theta(n)$.

b) **Yes.** For $n \ge 3$ we have $e < 3 \le n$, so $e^n \le n^n$. The
definition holds with $c = 1$ and $n_0 = 3$. It also holds with $c = 3$ and $n_0 = 1$, since $e^1 \le 3 \cdot 1$ and $e^2 \approx 7.4 \le 3 \cdot 4$. The
function $n^n$ grows much faster than $e^n$, since their ratio $(n/e)^n$ goes
to infinity. Therefore $e^n \in O(n^n)$ is true but far from tight, while the
reverse claim $n^n \in O(e^n)$ is false.

![*The two bounds, where f(n) stays below c·g(n) from n₀ on.*](../figures/sol-08-big-o.svg)

## Additional practice

### A1. Counting time units

a) We count the time units of each line and how often it runs:

| Lines | Time units | Runs | Contribution |
|:---|:---:|:---:|:---:|
| the three assignments before the loop | 3 | once | 3 |
| `preprevious ← previous` | 1 | $n - 1$ times | $n - 1$ |
| `previous ← current` | 1 | $n - 1$ times | $n - 1$ |
| `current ← preprevious + previous`, i.e. an addition and an assignment | 2 | $n - 1$ times | $2\,(n - 1)$ |

The runtime is $3 + (n - 1) \cdot 4 = 4n - 1$ time units.

b) We ignore the constant factor 4 and the constant $-1$, so $4n - 1 \in O(n)$.

c) No. The loop runs exactly $n - 1$ times for every value of $n$ and no line
depends on the values that are computed, so the best, the average and the
worst case are all $4n - 1$ time units.

### A2. Best, average and worst case

a) Every iteration of the While loop takes a constant number of time units
and halves the range between $p$ and $r$.

- **Best case.** $x$ is the element in the middle of the array, at position $\lfloor (1 + n)/2 \rfloor$. The first iteration returns it, so the best case
  is $O(1)$.
- **Worst case.** $x$ is not in the array, or it is found only when the range
  has one element. A range of $n$ elements can be halved about $\log_2 n$ times before it is empty, so the worst case is $O(\log n)$.
- **Average case.** The exact value depends on whether the searches are
  successful and on how likely each element is to be searched. Half of the
  elements of the array are only reached in the last iteration, so the average
  number of iterations is close to the worst case and the average case is $O(\log n)$ as well.

b) The worst case of quicksort is $\mathbf{O(n^2)}$. PARTITION scans its
subarray once, so on a subarray of $m$ elements it takes $c \cdot m$ steps.
The total therefore depends on the sizes of the subarrays of the recursive
calls. In the worst case the pivot is the smallest or the largest element of
every subarray, so PARTITION splits $m$ elements into a part of $m - 1$ elements and an empty part. The running time satisfies $T(n) = T(n-1) + c \cdot n$, which adds up to $c\,(n + (n-1) + \dots + 1)$ and grows with $n^2$.
This PARTITION takes the last element as the pivot, so the worst case happens
on an **already sorted** array, for example `[1, 2, 3, 4, 5]`, and also on an
array sorted in reverse.

In the best case the pivot splits every subarray into two halves. The running
time then satisfies $T(n) = 2 \cdot T(n/2) + c \cdot n$, which is the
recurrence of mergesort, so the best case is $O(n \log n)$. A6 solves both
recurrences.

| | best | average | worst |
|:---|:---:|:---:|:---:|
| binary search | $O(1)$ | $O(\log n)$ | $O(\log n)$ |
| quicksort | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ |

### A3. Formal proofs

By definition, $f(n) \in O(g(n))$ if there are constants $c > 0$ and $n_0$ such that $f(n) \le c\,g(n)$ for all $n \ge n_0$.

a) **No.** Suppose that such $c$ and $n_0$ exist. Then $345\,n^3 \le c\,n^2 \log n$ for all $n \ge n_0$, and dividing by $n^2 \log n$ gives $345\,n / \log n \le c$. However, $n / \log n$ grows without limit, so the left
side is larger than any fixed $c$ for large $n$. This is a contradiction, so
no such constants exist.
b) **Yes.** For $n \ge 1$ we have $\log n \le n$, so $345\,n^2 \log n \le 345\,n^3 \le 345\,n^5$. We can take $c = 345$ and $n_0 = 1$.
c) **Yes.** For $n \ge 1$ we have $n \le n^3$, so $345\,n \le 345\,n^3$. We
can take $c = 345$ and $n_0 = 1$.
d) **Yes.** $2^{n+1} = 2 \cdot 2^n$, so we can take $c = 2$ and $n_0 = 1$. A
constant added to the exponent is a constant factor.
e) **No.** $2^{2n} = (2^n)^2$, and $(2^n)^2 \le c\,2^n$ would require $2^n \le c$, which fails for large $n$. A constant that multiplies the exponent
is not a constant factor.

In the cases with the answer yes it is enough to give one pair of constants
that works. In the cases with the answer no we have to show that every choice
of constants fails, which needs a contradiction or the limit of $f(n)/g(n)$.

### A4. Posts and users

a) The direct solution compares every post with every user:

```
Procedure FILTER-POSTS(posts, users)
Inputs:
      posts: a list of posts, each with the id uid of its author
      users: a list of users, each with an id uid
Result: the posts whose author is in the users list
result ← empty list
For each p in posts:
      found ← FALSE
      For each u in users:
            If p.uid = u.uid
                  then found ← TRUE
      If found
            then append p to result
return result
```

The outer loop runs $P$ times and the inner loop runs $U$ times for each post,
so the runtime of this algorithm is $O(P \cdot U)$.

b) **Yes.** $O$ is an **upper bound**, and $P \cdot U \le U^2 P^3 + C^4$ for
all $P, U, C \ge 1$, so the runtime is in that class. However, the bound is
very loose and therefore not informative, because it would also hold for an
algorithm that is billions of times slower. The tight statement is $\Theta(P \cdot U)$. In addition, $C$ does not appear in the algorithm at all,
because the algorithm never reads the comments.

c) **Yes**, with a hash set:

```
Procedure FILTER-POSTS-FAST(posts, users)
Inputs:
      posts, users: as in FILTER-POSTS
Result: the posts whose author is in the users list
S ← empty hash set
For each u in users:                    # U iterations
      add u.uid to S
result ← empty list
For each p in posts:                    # P iterations
      If p.uid ∈ S                      # constant time on average
            then append p to result
return result
```

Building the set takes one pass over the users. Each membership test takes
constant time on average, because the hash function computes the slot
directly instead of scanning the users. The two loops run one after the other,
so their costs add up to $O(P + U)$ time, in exchange for $O(U)$ additional
memory for the set.

### A5. The h-index

a)
```
Procedure H-INDEX(C)
Inputs:
      C: an array C[1..N] with the citation count of each article
Result: the h-index of the scientist
sort C in decreasing order
h ← 0
For i = 1 to N:
      If C[i] ≥ i
            then h ← i
            else return h         # once the test fails it cannot hold again
return h
```

After sorting, the test `C[i] ≥ i` means that there are at least $i$ articles
with at least $i$ citations. The largest $i$ for which it holds is the
h-index. For example, `[3, 0, 6, 1, 5]` is sorted to `[6, 5, 3, 1, 0]`:

| $i$ | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|
| $C[i]$ | 6 | 5 | 3 | 1 |
| $C[i] \ge i$ | yes | yes | yes | no |
| $h$ | 1 | 2 | 3 | return 3 |

b) $\mathbf{O(N \log N)}$. Sorting with mergesort or heapsort is $O(N \log N)$ and the loop afterwards is a single pass over at most $N$ elements, i.e. $O(N)$. The sort dominates, so the total is $O(N \log N)$. A version without
sorting that counts, for every candidate $h$, how many articles have at least $h$ citations is $O(N^2)$.

c) The input itself is $N$ numbers. Beyond the input, the algorithm only
needs the variables $i$ and $h$, which do not depend on $N$. The additional
memory is therefore constant if the sort works in place, as heapsort does. If
the sort needs a copy of the array, as mergesort does, the additional memory
grows with $N$, i.e. it is $O(N)$.

### A6. Recurrences

We replace $T$ on the right side by its own definition $k$ times and then
choose $k$ so that we reach $T(1) = c$.

| | After $k$ replacements | Reaches $T(1)$ when | Result |
|:---|:---:|:---:|:---:|
| a) | $T(n/2^k) + k\,c$ | $k = \log_2 n$ | $c \log_2 n + c = O(\log n)$ |
| b) | $2^k\,T(n/2^k) + k\,c\,n$ | $k = \log_2 n$ | $c\,n \log_2 n + c\,n = O(n \log n)$ |
| c) | $T(n-k) + c\,(n + (n-1) + \dots + (n-k+1))$ | $k = n - 1$ | $c\,\dfrac{n\,(n+1)}{2} = O(n^2)$ |
| d) | $2^k\,T(n-k) + c\,(2^k - 1)$ | $k = n - 1$ | $c\,(2^n - 1) = O(2^n)$ |

a) Each step costs a constant and halves $n$, so after $\log_2 n$ steps we
reach the base case.
b) Each of the $\log_2 n$ levels does $c\,n$ work in total and the $n$ base
cases cost $c$ each.
c) The sum $n + (n-1) + \dots + 2$ of the $n - 1$ replacements plus the 1 of
the base case is $n\,(n+1)/2$.
d) The number of calls doubles at each level and there are $n$ levels.

**Halving** the problem gives logarithmic factors, **removing one element**
gives linear factors, and **doubling the calls** gives exponentials.
