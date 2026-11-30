# Solutions to Exercise Sheet 7: Sorting Algorithms

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

---

## Exercise 1: Selection sort

a) In iteration $i$ the inner loop compares the current minimum with every
element of positions $i+1$ to 8, then the minimum is swapped into position $i$.

| $i$ | compared | minimum | swap | array after |
|:---:|:---|:---|:---:|:---|
| 1 | positions 2 to 8 | 1 at position 1 | none | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 2 | positions 3 to 8 | 2 at position 2 | none | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 3 | positions 4 to 8 | **3** at position 5 | 3 ↔ 5 | `[1, 2, 3, 4, 10, 7, 9, 11]` |
| 4 | positions 5 to 8 | 4 at position 4 | none | `[1, 2, 3, 4, 10, 7, 9, 11]` |
| 5 | positions 6 to 8 | **7** at position 6 | 5 ↔ 6 | `[1, 2, 3, 4, 7, 10, 9, 11]` |
| 6 | positions 7 to 8 | **9** at position 7 | 6 ↔ 7 | `[1, 2, 3, 4, 7, 9, 10, 11]` |
| 7 | position 8 | 10 at position 7 | none | `[1, 2, 3, 4, 7, 9, 10, 11]` |

The swap column gives the two positions that are exchanged. Selection sort
makes three swaps that change the array and $7 + 6 + 5 + 4 + 3 + 2 + 1 = 28$
comparisons, which are the same 28 as on any array of eight elements.

b) Repeated minimum search finds the minimum of the unsorted part, removes it
and appends it to the sorted part. Selection sort does the same search but
swaps the minimum into place inside the same array.

- **Advantage of selection sort.** It works **in place**, i.e. it needs only
  one extra variable for the swap. Repeated minimum search removes an element
  from the middle of the list and inserts it somewhere else, which in an array
  means shifting everything in between. Both algorithms make the same
  comparisons, but selection sort does much less copying on an array.
- **Disadvantage.** It is **not stable**, because the swap moves the element
  that was in position $i$ to the far position of the minimum and past the
  elements in between, which can reverse the order of two equal keys. Repeated
  minimum search takes the first minimum that it finds and keeps equal keys in
  their original order.

## Exercise 2: Mergesort

a) We split at the middle until every piece has one element and then merge upwards.

![The splitting and merging steps of mergesort](../figures/sol-07-mergesort.svg)

In the last merge the first elements of the two runs are compared. First, 1
and 3 give 1, 2 and 3 give 2, 4 and 3 give 3, and 4 and 7 give 4. Then 10 and
7 give 7, 10 and 9 give 9, and 10 and 11 give 10. Finally, 11 is copied
because the left run is used up.

b) Mergesort needs about $n \log_2 n$ comparisons, while selection sort needs
about $n^2/2$. The reason is the structure of the recursion. Mergesort halves
the array, so there are $\log_2 n$ levels of splitting, and merging all the
pieces of one level touches each of the $n$ elements once. Selection sort
scans the whole remaining array to find each minimum and does not reuse that
scan for the next one. For eight elements the difference is small, namely
$8 \cdot 3 = 24$ rounds of the loop of MERGE against 28 comparisons, but for a
million elements it is about $2 \times 10^7$ against $5 \times 10^{11}$.
Mergesort is also stable. Its cost is the extra memory used by MERGE, whereas
selection sort sorts in place.

## Exercise 3: More sorting algorithms

a) In pass $i$ the inner loop runs $j$ from 8 down to $i + 1$ and swaps
neighbors that are out of order, so the smallest element of the unsorted part
moves to position $i$. The table shows the array after each pass.

| pass $i$ | swaps during the pass | array after |
|:---:|:---|:---|
| 1 | 4 ↔ 3 (at $j = 5$), then 10 ↔ 3 (at $j = 4$) | `[1, 2, 3, 10, 4, 7, 9, 11]` |
| 2 | 10 ↔ 4 | `[1, 2, 3, 4, 10, 7, 9, 11]` |
| 3 | 10 ↔ 7 | `[1, 2, 3, 4, 7, 10, 9, 11]` |
| 4 | 10 ↔ 9 | `[1, 2, 3, 4, 7, 9, 10, 11]` |
| 5 to 7 | none | `[1, 2, 3, 4, 7, 9, 10, 11]` |

Pass 1 in detail:

| $j$ | test $A[j] < A[j - 1]$ | result | array after |
|:---:|:---:|:---:|:---|
| 8 | $11 < 9$ | no | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 7 | $9 < 7$ | no | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 6 | $7 < 3$ | no | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 5 | $3 < 4$ | yes, swap | `[1, 2, 10, 3, 4, 7, 9, 11]` |
| 4 | $3 < 10$ | yes, swap | `[1, 2, 3, 10, 4, 7, 9, 11]` |
| 3 | $3 < 2$ | no | `[1, 2, 3, 10, 4, 7, 9, 11]` |
| 2 | $2 < 1$ | no | `[1, 2, 3, 10, 4, 7, 9, 11]` |

The array is sorted after pass 4, but the algorithm has no way to notice it
and runs the remaining passes, making $28$ comparisons in total.

b) **Yes, bubblesort is stable.** The line that decides it is the comparison
`If A[j] < A[j - 1]`. Two neighbors are swapped only when the right one is
strictly smaller, so two equal keys are never swapped with each other and
an element can only move past elements that are strictly larger or strictly
smaller than it. Therefore the relative order of equal keys never changes.
As an example, take two records with the same key, $2_a$ before $2_b$, in
the array $[2_a, 2_b, 1]$. In pass 1, at $j = 3$ we have $1 < 2_b$ and swap,
which gives $[2_a, 1, 2_b]$, and at $j = 2$ we have $1 < 2_a$ and swap, which
gives $[1, 2_a, 2_b]$. $2_a$ is still before $2_b$ and no later pass touches
them. With `≤` instead of `<`, pass 2 would test $2_b \le 2_a$ at $j = 3$,
swap them and end with $[1, 2_b, 2_a]$, so the algorithm would be unstable.

## Additional practice

### A1. Repeated minimum search and the k-th smallest element

a) Each round finds the smallest element of the unsorted part, removes it and
inserts it behind the sorted part.

| round $i$ | minimum found | list after the round |
|:---:|:---:|:---|
| 1 | 1 | `[1, 10, 12, 8, 4, 7, 33, 54]` |
| 2 | 4 | `[1, 4, 10, 12, 8, 7, 33, 54]` |
| 3 | 7 | `[1, 4, 7, 10, 12, 8, 33, 54]` |

b) After $k$ rounds, the $k$-th smallest element is at position $k$. Round $i$
moves the smallest element of the unsorted part to position $i$, so after $k$
rounds the first $k$ positions hold the $k$ smallest elements in
nondecreasing order, and the last of them is the $k$-th smallest. The third
smallest element of the list of (a) is 7.

c) We sort the list once and then read position $k$ of the sorted list. Each
round goes through the whole unsorted part, so one query
costs about $k \cdot N$ comparisons and every new value of $k$ pays that cost
again. Sorting costs about $N \log_2 N$ comparisons once, and after that every
query is a single access to an array.

### A2. Quicksort

a) The first call is `QUICK-SORT(A, 1, 8)`. `PARTITION` takes the last element of the subarray as the pivot. The table
lists the calls in the order in which they happen. Calls with $p \ge r$ return
without doing anything.

| call | pivot | swaps that change the array | $q$ | array after |
|:---|:---:|:---|:---:|:---|
| `QUICK-SORT(A, 1, 8)` | 1 | 8 ↔ 1 | 1 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 1, 0)` | | returns | | |
| `QUICK-SORT(A, 2, 8)` | 8 | none | 8 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 7)` | 7 | none | 7 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 6)` | 6 | none | 6 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 5)` | 5 | none | 5 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 4)` | 4 | none | 4 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 3)` | 3 | none | 3 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 2)` | | returns | | |

In the first call no element of `A[1..7]` is less than or equal to the pivot
1, so $q$ stays at 1 and the last line of `PARTITION` swaps 8 with 1. From
then on the array is sorted, but quicksort cannot notice it. Every later
pivot is the largest element of its subarray, so every element passes the
test `A[u] ≤ A[r]` and is swapped with itself, and the subarray shrinks by
only one element per call. After each call that returns $q = r$, the call
`QUICK-SORT(A, q + 1, r)` has an empty subarray and returns at once.

b) On $[4, 2, 3, 6, 8, 5, 1, 7]$ the pivots split the subarrays more evenly.

| call | pivot | swaps that change the array | $q$ | array after |
|:---|:---:|:---|:---:|:---|
| `QUICK-SORT(A, 1, 8)` | 7 | 8 ↔ 5, 8 ↔ 1, 8 ↔ 7 | 7 | `[4, 2, 3, 6, 5, 1, 7, 8]` |
| `QUICK-SORT(A, 1, 6)` | 1 | 4 ↔ 1 | 1 | `[1, 2, 3, 6, 5, 4, 7, 8]` |
| `QUICK-SORT(A, 2, 6)` | 4 | 6 ↔ 4 | 4 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 2, 3)` | 3 | none | 3 | `[1, 2, 3, 4, 5, 6, 7, 8]` |
| `QUICK-SORT(A, 5, 6)` | 6 | none | 6 | `[1, 2, 3, 4, 5, 6, 7, 8]` |

This run needs five calls to `PARTITION`, while the array of (a) needs seven,
although that array was only one swap away from being sorted. The number of
calls depends on how evenly the pivots split the subarrays. We will learn in
the Time Complexity session how to count the steps in the best and in the
worst case.

### A3. Counting sort

a) After the second loop, $C$ holds how many times each value appears. After
the third loop, it holds how many elements are less than or equal to each
value.

| $i$ | 0 | 1 | 2 | 3 | 4 |
|:---|:---:|:---:|:---:|:---:|:---:|
| $C[i]$ after the second loop | 1 | 2 | 0 | 2 | 0 |
| $C[i]$ after the third loop | 1 | 3 | 3 | 5 | 5 |

The last loop goes through $A$ from right to left and places each element.

| $j$ | $A[j]$ | $C[A[j]]$ | assignment | $B$ after | $C$ after |
|:---:|:---:|:---:|:---:|:---|:---|
| 5 | 1 | 3 | $B[3] \leftarrow 1$ | `[_, _, 1, _, _]` | `[1, 2, 3, 5, 5]` |
| 4 | 3 | 5 | $B[5] \leftarrow 3$ | `[_, _, 1, _, 3]` | `[1, 2, 3, 4, 5]` |
| 3 | 0 | 1 | $B[1] \leftarrow 0$ | `[0, _, 1, _, 3]` | `[0, 2, 3, 4, 5]` |
| 2 | 3 | 4 | $B[4] \leftarrow 3$ | `[0, _, 1, 3, 3]` | `[0, 2, 3, 3, 5]` |
| 1 | 1 | 2 | $B[2] \leftarrow 1$ | `[0, 1, 1, 3, 3]` | `[0, 1, 3, 3, 5]` |

The result is $B = [0, 1, 1, 3, 3]$.

b) After the second loop, $C[i]$ is the number of elements of $A$ that are
equal to $i$. After the third loop, $C[i]$ is the number of elements that are
less than or equal to $i$, which is also the last position of $B$ that an
element with value $i$ can take.

c) **Yes, counting sort is stable.** The line that decides it is
`For j = n downto 1`. Each value is written to the last free position of its
group and the counter is then decreased, so of two equal values the one that
comes later in $A$ gets the later position in $B$. In the example, the 1 of
$A[5]$ goes to $B[3]$ and the 1 of $A[1]$ goes to $B[2]$. If the loop ran from
1 to $n$, equal values would come out in reverse order.

### A4. Heaps and heapsort

a) In round $i$, the element in position $i$ is swapped with its parent while
it is smaller than its parent.

| $i$ | swaps | array after the round |
|:---:|:---|:---|
| 2 | 9 ↔ 10 | `[9, 10, 6, 12, 3, 5]` |
| 3 | 6 ↔ 9 | `[6, 10, 9, 12, 3, 5]` |
| 4 | none | `[6, 10, 9, 12, 3, 5]` |
| 5 | 3 ↔ 10, 3 ↔ 6 | `[3, 6, 9, 12, 10, 5]` |
| 6 | 5 ↔ 9 | `[3, 6, 5, 12, 10, 9]` |

The final min-heap has 3 at the top with the children 6 and 5. The children of
6 are 12 and 10, and the only child of 5 is 9.

b) Node 1 (value 3) has the children 9 and 5, node 2 (value 9) has the
children 10 and 12, and node 3 (value 5) has the child 6. No child is smaller
than its parent and the levels are filled from the left, so the min-heap is
**valid**. It is the first tree of the figure in (c).

c) `EXTRACT-MIN` saves the 3 and moves the last element, 6, to the top, which
gives $[6, 9, 5, 10, 12]$. The children of 6 are 9 and 5, the smaller one is 5
and $5 < 6$, so they are swapped, which gives $[5, 9, 6, 10, 12]$. Position 3
has no children in a heap of five elements, so the loop stops and the
procedure returns 3.

![The heap before the extraction, after the last element is moved to the top, and after the swap](../figures/sol-07-heap-extract.svg)

d) **No, heapsort is not stable.** Take two records with the same key, $2_a$
before $2_b$, in the array $[1, 2_a, 2_b]$, which is already a min-heap. The
first round extracts 1 and moves the last element, $2_b$, to the top. Its only
child $2_a$ is not smaller, so nothing is swapped. The second round extracts
$2_b$ and the third round extracts $2_a$. The output is $[1, 2_b, 2_a]$, in
which the two records have changed places.

### A5. Insertion sort

a) In each round, the element in position $i$ is compared with the elements
to its left, which move one place to the right while they are larger.

| $i$ | key | times `A[j] > key` is evaluated | array after |
|:---:|:---:|:---:|:---|
| 2 | 2 | 1 | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 3 | 10 | 1 | `[1, 2, 10, 4, 3, 7, 9, 11]` |
| 4 | 4 | 2 | `[1, 2, 4, 10, 3, 7, 9, 11]` |
| 5 | 3 | 3 | `[1, 2, 3, 4, 10, 7, 9, 11]` |
| 6 | 7 | 2 | `[1, 2, 3, 4, 7, 10, 9, 11]` |
| 7 | 9 | 2 | `[1, 2, 3, 4, 7, 9, 10, 11]` |
| 8 | 11 | 1 | `[1, 2, 3, 4, 7, 9, 10, 11]` |

Insertion sort evaluates the comparison 12 times, while selection sort needs
28 comparisons for the same array.

b) On a sorted array, every key is compared once with its left neighbor,
which is not larger, so the loop ends at once. This gives $n - 1$
comparisons. Selection sort makes $n(n-1)/2$ comparisons on every array of
$n$ elements, because its loops do not depend on the values. For a million
elements this is about $10^6$ against $5 \times 10^{11}$.

c) **Yes, insertion sort is stable.** The part that decides it is the test
`A[j] > key` in the condition of the While loop. An element moves to the
right only if it is strictly larger than the key, so the key stops behind any
element that is equal to it, and equal keys keep their order. With `≥` the
key would move in front of equal elements and the algorithm would be unstable.

### A6. Stability in practice

a) We sort by time first and then by user, and the second sort must be
**stable** so that it does not disturb the chronological order inside the
posts of one user. The general rule is to sort by the least significant key
first. The table is already ordered by time, so here only the sort by user is
needed.

b) Selection sort compares only the user names, and on a tie it keeps the
first minimum that it finds.

| $i$ | smallest of the unsorted part | swap of positions | order of the posts after |
|:---:|:---|:---:|:---|
| 1 | ana (post 2) | 1 ↔ 2 | 2, 1, 3, 4, 5, 6 |
| 2 | ana (post 5) | 2 ↔ 5 | 2, 5, 3, 4, 1, 6 |
| 3 | ben (post 3) | none | 2, 5, 3, 4, 1, 6 |
| 4 | ben (post 1) | 4 ↔ 5 | 2, 5, 3, 1, 4, 6 |
| 5 | ben (post 6) | 5 ↔ 6 | 2, 5, 3, 1, 6, 4 |

The result is the following table:

| post | user | time |
|:---:|:---|:---:|
| 2 | ana | 09:20 |
| 5 | ana | 10:30 |
| 3 | ben | 09:40 |
| 1 | ben | 09:15 |
| 6 | ben | 11:00 |
| 4 | cem | 10:05 |

The table is sorted by user, but the posts of ben are not in chronological
order any more. The swap of round 2 moved post 1 behind post 3, which has the
same user.

c) Each line sorts by one key, and the second sort keeps the order of the
first one within every user.

```python
posts = sorted(posts, key=lambda p: p["time"])
posts = sorted(posts, key=lambda p: p["user"])
```

d) We sort once by a **composite key**, i.e. the pair (user, time), so that
ties on the user are decided by the time inside a single comparison. No two
posts are equal under this key, so stability does not matter any more. In
Python this is `sorted(posts, key=lambda p: (p["user"], p["time"]))`.
