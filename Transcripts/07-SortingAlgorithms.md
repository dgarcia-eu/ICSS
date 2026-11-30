# Session 7: Sorting Algorithms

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
#selection-trace { width: 36em; }
#selection-trace .stepper-bar { height: 4.2em; }
#selection-trace .stepper-cap { max-height: 3.9em; }
#selection-trace .stepper-frame, #selection-trace img { height: 19em; }
#merge-trace { width: 34em; }
#merge-trace .stepper-frame, #merge-trace img { height: 17em; }
#heapsort-trace { width: 34em; }
#heapsort-trace .stepper-frame, #heapsort-trace img { height: 21em; }
</style>

*Introduction to Computing for the Social Sciences · lecture transcript*

**Reading for this session:** Chapters 2 and 3 of Cormen, *Algorithms Unlocked*
(2013). References at the end.

---

## Contents

1. [Sorting](#sorting)
2. [Iterative sorting: repeated minimum search and selection sort](#iterative-sorting)
3. [Divide and conquer: mergesort and quicksort](#divide-and-conquer)
4. [Data structures for sorting: heapsort](#heapsort)

---

<!-- MOTIVATION-SECTION:BEGIN -->
## Motivating examples

<!-- MOTIVATION:M07-A:BEGIN -->
### A · Sorted by date, then by user, and the model is wrong

You have a table with the daily activity of 200 social media users, with one
row per user and day. You want to know how much the activity of a user depends
on their activity of the day before, so you fit an *autoregressive model*,
which predicts each value of a time series from the value before it. You
prepare the table in three steps:

1. You sort the table by date.
2. You sort the table by user, so that the rows of each user are together.
3. You fit the model on the rows of each user, from top to bottom.

The data is simulated, so you know the right answer. The activity of each day
is 0.8 times the activity of the day before plus random noise. However, the
model estimates an effect of 0.32. There was no error and no warning, and the
table is correctly sorted by user. A colleague runs the same three steps with
another sorting function and gets 0.81.

What happened is that the sort of step 2 was not **stable**. It put the users
in order, but it did not keep the dates of each user in the order that step 1
had produced, so the model compared days that have nothing to do with each
other. In this session you will learn what stability is and how to tell
whether a sorting algorithm has it.

<!-- MOTIVATION:M07-A:END -->
<!-- MOTIVATION:M07-B:BEGIN -->
### B · Two seconds, or fourteen hours

You have to sort a million social media posts by their timestamp, and you can
choose between two algorithms. Both are correct, both fit in a dozen lines and
both do very simple work in each step. On a computer that makes ten million
comparisons per second, the first one finishes in about two seconds. The
second one needs about fourteen hours.

The slow one is selection sort, which makes about $5 \times 10^{11}$
comparisons for a million posts. The fast one is mergesort, which makes about
$2 \times 10^7$. A faster computer does not close this gap, because the gap
grows with the size of the data. In this session you will learn how both
algorithms work, and you will see where in the structure of each one this
difference comes from.

<!-- MOTIVATION:M07-B:END -->

---

<!-- MOTIVATION-SECTION:END -->
## 1. Why sorting {#sorting}

We sort data more often than we think. Rankings, timelines and most of the
tables that we show or analyze are sorted first, and the speed of sorting
matters for analysts and users. However, sorting is rarely the goal by itself.
We sort so that the next operation is cheap, as in the following cases:

- **Finding duplicates.** In an unsorted list you have to compare every item against every other. After sorting, equal items are next to each other, so one pass over the list finds them.
- **Searching.** Looking up a code in an unsorted codebook of 6,000 entries takes up to 6,000 comparisons. If the codebook is sorted, binary search finds the code with 13 comparisons at most.
- **Comparing sets.** To decide whether two unsorted sets of numbers are different, you must check every element of one set against all elements of the other. If both sets are sorted, you go through the two lists in parallel once.
- **Noticing data issues.** Impossible values and outliers gather at the two ends of a sorted column, where they are easy to see.

Sorting does not create any new information, but it rearranges data so that
questions which needed about $n^2$ comparisons need about $n$, or $\log n$
with binary search. Sorting also has a cost. If you look up a single code in
the codebook, sorting it first is wasted effort, because the sort costs more
than one scan of the unsorted list. With millions of lookups, sorting is what
makes the job possible. The practical Python examples of this session measure
how much faster lookups become once a list is sorted.

---

## 2. The formal problem

Formally, we operate on a set of objects $U$, a set of keys $S$ with a linear
order relation $\le$ (i.e. a linearly ordered set), and a sorting function $s: U \rightarrow S$ that maps every object to its key. We are searching for a
permutation $i_1, \dots, i_n$ of the indices of the objects in $U$ such that

$$\forall\, 1 \leq k \leq n-1: \; s(u_{i_k}) \leq s(u_{i_{k+1}}).$$

In words, we look for a rearrangement of the objects in which each key is no
larger than the next. As an example, take three objects with the keys
$s(u_1) = 7$, $s(u_2) = 2$ and $s(u_3) = 5$. The permutation $2, 3, 1$ sorts
them, because $s(u_2) \leq s(u_3) \leq s(u_1)$. This formal definition makes two things explicit. First,
the objects and the keys are different. For example, when you sort survey
respondents by age, the respondent is the object and the age is the key.
Second, the order relation must be linear, which means that any two keys can
be compared. If your order is only partial, for example "is an ancestor of"
between people, some pairs cannot be compared and sorting in this sense is not
defined.

---

## 3. Stable and unstable sorting {#stable-and-unstable-sorting}

Different objects can have the same key value, for example all the posts of
one user or respondents of exactly the same age. A sorting
algorithm is called **stable** if it does not change the relative sequence of
items with equal keys, and otherwise it is called **unstable**. In the figure
below, $2_a$ and $2_b$ are two objects with the key 2. A stable algorithm keeps
$2_a$ in front of $2_b$, while an unstable algorithm can exchange them.

![*An input with two equal keys, sorted by a stable and by an unstable algorithm.*](../Slides/07-SortingAlgorithms/figures/07-stable-unstable.svg){width=30%}

Stability matters because it lets you sort by several criteria in sequence. If
objects with the same value for a sorting function $s_1$ have different values
for another function $s_2$, then a stable sort by $s_1$ after a sort by $s_2$
leaves the $s_2$ order intact within each $s_1$ group. The example below is
the one of the first motivating example. The input is sorted by date and we
sort it by user.

| Input, sorted by date | | Stable sort by user | | Unstable sort by user | |
|:---|:---|:---|:---|:---|:---|
| ana | 1 March | ana | 1 March | ana | 1 March |
| ben | 1 March | ana | 2 March | ana | 2 March |
| ana | 2 March | ana | 3 March | ana | 3 March |
| ben | 2 March | ben | 1 March | ben | **2 March** |
| ana | 3 March | ben | 2 March | ben | **1 March** |
| ben | 3 March | ben | 3 March | ben | 3 March |

Both results are sorted by user, but only the stable one keeps the dates of
each user in the order of the input. The unstable result is what selection
sort gives for this input. In practice, if you want a table
sorted by user and, within each user, by date, you sort by date first
and then by user with a stable sort. With an unstable sort, the second pass
can destroy the order of the first one. The practical Python examples of this
session show this with a ranking of survey respondents who have the same age.

---

## 4. Sorting algorithm 1: Repeated minimum search {#iterative-sorting}

The fundamental principle of iterative sorting is selection. The intuitive
strategy is to find the minimum (or the maximum) of a set, move it to the
front and apply the same logic to the remaining set. The algorithmic strategy
is called *repeated minimum search*. It splits the list into two parts, namely
a sorted part $L$ on the left and an unsorted part $R$ on the right. At the
start $L$ is empty and $R$ is the entire list. In each round, the minimum of
$R$ is found and appended to $L$, and the process stops when $R$ has length 1.

```
Procedure REPEATED-MINIMUM-SEARCH(A, n)
Inputs:
      A: a list
      n: the number of elements in A
Result: the elements of A are sorted into nondecreasing order
For i = 1 to n - 1:
      m ← i
      For j = i + 1 to n:
            If A[j] < A[m]
                  then m ← j
      x ← A[m]
      remove the element at position m from A
      insert x into A at position i
```

In round $i$, the first $i - 1$ elements of the list are the sorted part $L$.
The inner loop goes through $R$ and remembers in $m$ the position of its
smallest element. The last three lines take that element out of the list and
insert it at position $i$, which is directly behind $L$.
In the figure below, each row shows one round. The cells of $L$ are blue and
the cells of $R$ are white. The smallest element of $R$ has an orange ring,
and in the next row it has moved to the end of the sorted part, while the
elements that were in front of it have shifted one place to the right.

![*Example of repeated minimum search, with one round per row.*](../Slides/07-SortingAlgorithms/figures/07-repeated-minimum.svg)

---

## 5. Sorting algorithm 2: Selection sort {#selection-sort}

*Selection sort* implements the same idea with swaps instead of insertions.
The pseudocode is the one that we saw in the Introduction session, taken from
Cormen (2013, pp. 32–34):

```
Procedure SELECTION-SORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 1 to n - 1:
      smallest ← i                        # find the smallest in R
      For j = i + 1 to n:
            If A[j] < A[smallest]
                  then smallest ← j
      swap A[i] with A[smallest]           # swap it to be the last of L
```

Every round of the outer loop does two things. First, the inner loop goes
through $R$ and remembers the position of its smallest element. Then the swap
exchanges that element with the first element of $R$, so that it becomes the
last element of $L$. The example below sorts the same list as before. In
round 1, the inner loop finds that 1 is the smallest element, and the swap
exchanges 1 and 3, so $L$ has one element. In round 4 the smallest element of
$R$, which is 4, is already its first element, so the swap changes nothing.
The outer loop repeats the two steps until one element is left in $R$. The
smallest element of $R$ has an orange ring, and so do the two elements that
were swapped. You can go through the twelve steps of the six rounds with the buttons below.

<!-- SELECTION-STEPPER:BEGIN -->
```{=html}
<div class="stepper" id="selection-trace">
<div class="stepper-frame">
<img class="on" src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-01.svg" alt="Step 1 of the selection sort example" data-cap="Step 1 of 12. Round 1: the inner loop finds the smallest element of R, which is 1.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-02.svg" alt="Step 2 of the selection sort example" data-cap="Step 2 of 12. Round 1: 1 is swapped with 3, the first element of R, and is now the last of L.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-03.svg" alt="Step 3 of the selection sort example" data-cap="Step 3 of 12. Round 2: the inner loop finds the smallest element of R, which is 2.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-04.svg" alt="Step 4 of the selection sort example" data-cap="Step 4 of 12. Round 2: 2 is swapped with 6, the first element of R, and is now the last of L.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-05.svg" alt="Step 5 of the selection sort example" data-cap="Step 5 of 12. Round 3: the inner loop finds the smallest element of R, which is 3.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-06.svg" alt="Step 6 of the selection sort example" data-cap="Step 6 of 12. Round 3: 3 is swapped with 8, the first element of R, and is now the last of L.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-07.svg" alt="Step 7 of the selection sort example" data-cap="Step 7 of 12. Round 4: the inner loop finds the smallest element of R, which is 4.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-08.svg" alt="Step 8 of the selection sort example" data-cap="Step 8 of 12. Round 4: 4 is already the first element of R, so the swap changes nothing.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-09.svg" alt="Step 9 of the selection sort example" data-cap="Step 9 of 12. Round 5: the inner loop finds the smallest element of R, which is 6.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-10.svg" alt="Step 10 of the selection sort example" data-cap="Step 10 of 12. Round 5: 6 is swapped with 8, the first element of R, and is now the last of L.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-11.svg" alt="Step 11 of the selection sort example" data-cap="Step 11 of 12. Round 6: the inner loop finds the smallest element of R, which is 7.">
<img src="../Slides/07-SortingAlgorithms/figures/07-selection-trace-12.svg" alt="Step 12 of the selection sort example" data-cap="Step 12 of 12. Round 6: 7 is swapped with 8. One element is left in R, so the list is sorted.">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 12. Round 1: the inner loop finds the smallest element of R, which is 1.</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
```
<!-- SELECTION-STEPPER:END -->

Compare the two examples carefully. Both end with a sorted list but they reach
it differently, because repeated minimum search preserves the relative order
of the elements that it does not move, while selection sort changes that order
by swapping. The two algorithms share two properties and differ in two others:

- **Partial correctness.** Both algorithms are partially correct, because at every step any element still in $R$ is larger than or equal to any element in $L$, and $L$ is sorted.
- **Termination.** Both algorithms terminate, because $R$ shrinks in every step and eventually has length 1.
- **Data structure.** Repeated minimum search inserts in the middle of the list, so it is better for linked lists, where insertion is cheap and index access is expensive. Selection sort uses swaps, so it is better for arrays, where index access is cheap and insertion is expensive.
- **Stability.** Repeated minimum search is stable, because in case of a tie it takes the first minimum in $R$, which preserves any other ordering. Selection sort is unstable, because a swap moves the element that was at the front of $R$ into the position of the minimum, where it can end up behind another element with the same key.

As a concrete example, let's sort a list of three records in which $2_a$ and
$2_b$ are two records with key 2 and the third record has key 1. Selection
sort swaps the first position with the minimum, which is the 1, and produces
the order $1, 2_b, 2_a$, so the two records with key 2 have changed places.
Repeated minimum search produces $1, 2_a, 2_b$ instead.

![*Selection sort on two records with key 2 and one record with key 1. The swap moves the first record with key 2 behind the second one.*](../Slides/07-SortingAlgorithms/figures/07-selection-unstable.svg)

---

## 6. Divide and conquer {#divide-and-conquer}

*Divide and conquer* is a fundamental algorithmic principle named after the
military maxim *divide et impera*. The idea is to split a problem into
separate sub-problems, to continue until those sub-problems are solvable, and
then to recombine the partial results into the full solution. Divide and
conquer is not the same as recursion, i.e. recursive calls of the same
function. Recursion is a natural implementation strategy for
divide-and-conquer algorithms, because by definition the sub-problems are
self-similar and the overall solution is generated by combining the solutions
of the sub-problems. However, a divide-and-conquer strategy can also be
implemented iteratively. Thinking in terms of divide and conquer is useful
because it tells you where to look when an algorithm is slow, namely at the
split, at the sub-problems or at the combination.

![*The divide and conquer principle, in which a problem is divided into sub-problems whose solutions are combined.*](../Slides/07-SortingAlgorithms/figures/07-divide-and-conquer.svg)

---

## 7. Sorting algorithm 3: Mergesort {#mergesort}

*Mergesort* first divides the list into equal halves and then combines them in
a sorted manner, so it sorts by merging sublists. The principle is that a list
with one element is trivially sorted and that merging two sorted lists is
simple. To merge, you compare the first element of each sublist, append the
smaller of the two to the merged list, remove it from its sublist and continue
with the remaining sublists. The algorithmic strategy is to divide the list
repeatedly until one element remains per list, and then to merge sorted
sublists repeatedly until only one sorted list remains.

The merge operation works because both lists are sorted, so the smallest
element that is left is always at the front of one of them. In the figure
below, the blue list $B$ and the yellow list $C$ are merged into the list $A$,
and every arrow leads from an element to its place in the merged list.

![*The merge operation on two sorted lists. The color of a cell shows which list its element comes from.*](../Slides/07-SortingAlgorithms/figures/07-merge-idea.svg)

The pseudocode of mergesort, from Cormen (2013, pp. 40–47), uses two
procedures. The first one is MERGE, which does this operation on two sorted
halves of an array.

```
Procedure MERGE(A, p, q, r)
Inputs:
      A: an array
      p, q, r: indices such that A[p..q] and A[q+1..r] are sorted
Result: A[p..r] contains the elements of both subarrays, sorted
n1 ← q - p + 1; n2 ← r - q
B[1..n1] ← copy of A[p..q]; C[1..n2] ← copy of A[q+1..r]
B[n1 + 1] ← ∞; C[n2 + 1] ← ∞          # sentinels, never copied
i ← 1; j ← 1
For k = p to r:
      If B[i] ≤ C[j]
            then A[k] ← B[i]
                 i ← i + 1
            else A[k] ← C[j]
                 j ← j + 1
```

The two sentinels at the end of $B$ and $C$ make the loop simple. When one of
the two copies is exhausted, its next element is $\infty$, which is never
smaller than anything, so the loop keeps copying from the other array without
a special case. As an example, let's merge the two sorted halves of
$A = [2, 3, 4, 6, 1, 5, 7, 8]$. MERGE first copies them into $B = [2, 3, 4, 6, \infty]$ and $C = [1, 5, 7, 8, \infty]$. Each line of the table is
one round of the loop:

| $k$ | $B[i]$ | $C[j]$ | $B[i] \le C[j]$ | To $A[k]$ | Advances |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 2 | 1 | no | 1 | $j$ |
| 2 | 2 | 5 | yes | 2 | $i$ |
| 3 | 3 | 5 | yes | 3 | $i$ |
| 4 | 4 | 5 | yes | 4 | $i$ |
| 5 | 6 | 5 | no | 5 | $j$ |
| 6 | 6 | 7 | yes | 6 | $i$ |
| 7 | $\infty$ | 7 | no | 7 | $j$ |
| 8 | $\infty$ | 8 | no | 8 | $j$ |

You can follow the example step by step with the buttons below. The first
step is the state after the copies, and each of the other eight steps is one
round of the loop. The gray cells of $B$ and $C$ have already been copied, the
arrows show where $i$, $j$ and $k$ point, and the blue cells of $A$ hold the
merged elements. The numbers in light gray are the old values of $A$, which
the next rounds will overwrite. In every round, the element that was copied
and the cell of $A$ where it was written have an orange ring. In the last two
rounds $B$ is used up, so its sentinel loses every comparison and the rest of
$C$ is copied.

<!-- MERGE-STEPPER:BEGIN -->
```{=html}
<div class="stepper" id="merge-trace">
<div class="stepper-frame">
<img class="on" src="../Slides/07-SortingAlgorithms/figures/07-merge-step-0.svg" alt="Step 1 of the MERGE example" data-cap="Step 1 of 9. MERGE copies the two sorted halves of A into B and C and adds the sentinels.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-1.svg" alt="Step 2 of the MERGE example" data-cap="Step 2 of 9. k = 1: B[1] = 2 > C[1] = 1, so 1 is copied to A[1] and j advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-2.svg" alt="Step 3 of the MERGE example" data-cap="Step 3 of 9. k = 2: B[1] = 2 ≤ C[2] = 5, so 2 is copied to A[2] and i advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-3.svg" alt="Step 4 of the MERGE example" data-cap="Step 4 of 9. k = 3: B[2] = 3 ≤ C[2] = 5, so 3 is copied to A[3] and i advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-4.svg" alt="Step 5 of the MERGE example" data-cap="Step 5 of 9. k = 4: B[3] = 4 ≤ C[2] = 5, so 4 is copied to A[4] and i advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-5.svg" alt="Step 6 of the MERGE example" data-cap="Step 6 of 9. k = 5: B[4] = 6 > C[2] = 5, so 5 is copied to A[5] and j advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-6.svg" alt="Step 7 of the MERGE example" data-cap="Step 7 of 9. k = 6: B[4] = 6 ≤ C[3] = 7, so 6 is copied to A[6] and i advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-7.svg" alt="Step 8 of the MERGE example" data-cap="Step 8 of 9. k = 7: B[5] = ∞ > C[3] = 7, so 7 is copied to A[7] and j advances.">
<img src="../Slides/07-SortingAlgorithms/figures/07-merge-step-8.svg" alt="Step 9 of the MERGE example" data-cap="Step 9 of 9. k = 8: B[5] = ∞ > C[4] = 8, so 8 is copied to A[8] and j advances.">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 9. MERGE copies the two sorted halves of A into B and C and adds the sentinels.</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
```
<!-- MERGE-STEPPER:END -->

The test `B[i] ≤ C[j]` uses $\le$ and not $<$. This single character
makes mergesort stable, because on a tie the element from the left half goes
first, and the left half was earlier in the original list.

The second procedure is MERGE-SORT, which calls itself on the two halves of
the array and then calls MERGE on the results.

```
Procedure MERGE-SORT(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: the elements of the subarray A[p..r] are sorted into
        nondecreasing order
If p ≥ r
      then return without doing anything    # A[p..r] has at most one element
      else q ← ⌊(p + r) / 2⌋
           MERGE-SORT(A, p, q)              # sort the left half recursively
           MERGE-SORT(A, q + 1, r)          # sort the right half recursively
           MERGE(A, p, q, r)                # merge the two sorted halves
```

The example below sorts a list of eight elements. In the split step, the list
is divided repeatedly into equal halves without changing the sequence of the
items until single elements are reached. In the figure, each row is one level
of the recursion and two arrows lead from every sublist to its two halves.

![*The split step of mergesort, which divides the list down to single elements.*](../Slides/07-SortingAlgorithms/figures/07-mergesort-split.svg)

The merge step starts from the sublists with one element, which are sorted,
and combines them back in sorted order. In the figure below, each row is the
result of the calls to MERGE on the row above, and an arrow leads from every
number to its place in the merged sublist. The arrow is orange when the number
changes its position. The first row of merges produces sorted pairs, the
second one produces two sorted halves, and the last call to MERGE produces the
sorted list.

![*The merge steps of mergesort, from single elements to the sorted list.*](../Slides/07-SortingAlgorithms/figures/07-mergesort-merge-3.svg)

As a divide-and-conquer strategy, mergesort has two steps:

- **Divide.** The list is split into two sublists of half the size, which are sorted recursively by calling mergesort on itself. We assume that the output of each recursive call is a sorted list, and we rely on a well-defined base case, which is the list with one element.
- **Combine.** Two sorted lists are merged while preserving their order, which is a systematic and efficient way to turn partial lists into one large sorted list.

All of the work happens in the combine step, while the divide step
is just arithmetic on indices. Regarding correctness, the merge steps sort
correctly, no order is changed outside merging, all elements end up sorted and
the algorithm terminates. Regarding memory, mergesort needs additional memory
beyond the list itself to handle the sublists, i.e. the copies $B$ and $C$.
Regarding stability, mergesort is a stable algorithm because merging preserves
the order of equal elements. You can compare the running times of selection
sort and mergesort on lists of growing size in the practical Python examples
of this session.

Mergesort was invented in 1945 by John von Neumann (Neumann János Lajos,
Budapest 1903–1957), one of the most influential figures in computer science,
mathematics and physics of the 20th century. Besides inventing mergesort, he
was among the first to discuss the time complexity of algorithms in the 1950s.
He popularized the modern computer architecture with main memory, arithmetic
logic unit and registers, which still bears his name. He also proposed
self-replicating cellular automata and warned about anthropogenic global
warming as early as 1955.

---

## 8. Sorting algorithm 4: Quicksort {#quicksort}

*Quicksort* follows a divide-and-conquer logic similar to mergesort, but the
division into sublists is not necessarily regular. The idea is to pick a
*pivot* element from the list and to rearrange the list so that all elements
to the left of the pivot are smaller than its value and all elements to the
right are larger. After this *partition* operation the pivot is already in its
final sorted position, so sorting only has to happen to its left and to its
right. Therefore the list is split at the pivot and the same logic is applied
recursively to each side. The pseudocode is from Cormen (2013, pp. 49–56).

```
Procedure QUICK-SORT(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: the elements of the subarray A[p..r] are sorted into
        nondecreasing order
If p ≥ r
      then return without doing anything
      else q ← PARTITION(A, p, r)      # A[q] is now in its final place
           QUICK-SORT(A, p, q - 1)
           QUICK-SORT(A, q + 1, r)
```

PARTITION is the procedure that rearranges the elements and returns the final
position of the pivot.

```
Procedure PARTITION(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: A[p..r] is rearranged so that every element in A[p..q - 1] is
        less than or equal to A[q] and every element in A[q + 1..r] is
        greater than A[q]. The index q is returned to the caller
q ← p                                   # A[r] is the pivot
For u = p to r - 1:
      If A[u] ≤ A[r]
            then swap A[q] with A[u]
                 q ← q + 1
swap A[q] with A[r]                     # the pivot moves to its final place
return q
```

This version of PARTITION takes the last element of the subarray as the pivot.
The loop goes through the other elements once and collects those that are not
larger than the pivot at the front of the subarray, where $q$ marks the end of
this group. The final swap places the pivot directly behind the group.

The figure below shows quicksort on the list $[7, 2, 3, 6, 8, 5, 1, 4]$, with
one level of recursion per row. Cells in their final place are blue, pivots
have an orange ring, and the sublists that are still to sort have a thick
frame. In the first row, PARTITION takes the last element, 4, as the pivot. In
the second row, 4 is in its final place, with the smaller elements 2, 3, 1 on
its left and the larger elements 8, 5, 7, 6 on its right. The two sublists are
then partitioned around their pivots 1 and 6. In the third row, 1 and 6 are in
their final places. The sublists 3, 2 and 7, 8 are partitioned around 2 and 8,
while the sublist with only 5 has one element and is already sorted. In the
fourth row, the sublists that are left have one element, and in the last row
the list is sorted.

![*Example of quicksort, with one level of recursion per row.*](../Slides/07-SortingAlgorithms/figures/07-quicksort-5.svg)

Quicksort is very memory efficient because it is an in-place
procedure, and it is usually faster than mergesort in practice. Its
disadvantage is that its efficiency depends on the choice of the pivot and on
the partition scheme, as we will learn in the Time Complexity session. For
example, a bad pivot choice such as always taking the last element of an
already sorted list makes quicksort much slower. Quicksort and mergesort
differ in where they do their work. In quicksort all the work is done while
dividing the array into subarrays and the combine step does absolutely
nothing, while in mergesort all the real work happens while merging the
subarrays.

---

## 9. Heaps {#heapsort}

Sorting algorithms can use data structures for help, and heapsort is an
example in which the data structure does the sorting. A **heap** is a partially
ordered binary tree without gaps or holes. This means that the children of any
node are not larger than the node, all levels are filled, and the last level
is filled from the left. A heap is not a binary search tree, because we only
require local ordering between a node and its children. Does the tree of the
figure below satisfy the heap property?

![*Example of a tree that does not satisfy the heap property. The node 4 and its larger child 8 have an orange ring.*](../Slides/07-SortingAlgorithms/figures/07-heap-example-no.svg)

It does not, because node 4 has the child 8 and $8 > 4$. However, the property
can be efficiently recovered by swapping a node with a child that is larger
than it. Each of the two trees below repairs one violation of the example with
a single swap between a parent and its child, namely 5 with 6 and 4 with 8. A
swap can create a new violation one level higher, as 8 and its new parent 7
show in the second tree, and then the swap is repeated there.

![*The tree of the example after 5 and 6 are swapped.*](../Slides/07-SortingAlgorithms/figures/07-heap-fix-2.svg)

![*The tree of the example after 4 and 8 are swapped.*](../Slides/07-SortingAlgorithms/figures/07-heap-fix-3.svg)

Two things distinguish a heap from a binary search tree. First, the heap
condition is local, i.e. it only relates a parent and its children, so it is
much cheaper to maintain. Second, the heap is complete, so its depth is always
about $\log_2 n$ and it can never degenerate into a long chain as an
unbalanced BST does. A **min-heap** is the same structure but with the children
of any node not smaller than the node, so the smallest element is at the top.
Because a heap is complete, we can store it in a plain array with no pointers
at all by writing the levels one after the other. With 1-based indices, the
children and the parent of the node at position $x$ are found with the
following arithmetic.

$$\text{left}(x) = 2x, \qquad \text{right}(x) = 2x+1, \qquad \text{parent}(x) = \lfloor x/2 \rfloor.$$

![*Example of a min-heap stored as an array. The blue numbers are the positions in the array.*](../Slides/07-SortingAlgorithms/figures/07-min-heap-array.svg)

To build a min-heap from an unsorted array, we can add the elements one by
one. The first element alone is a min-heap. Each of the other elements is
added at the end of the heap and moves up by swapping with its parent while it
is smaller than its parent.

```
Procedure BUILD-MIN-HEAP(A, n)
Inputs:
      A: an array
      n: the number of elements in A
Result: the elements of A are rearranged so that A is a min-heap
For i = 2 to n:
      x ← i                               # add A[i] to the min-heap A[1..i - 1]
      While x > 1 and A[x] < A[⌊x / 2⌋]:
            swap A[x] with A[⌊x / 2⌋]     # it moves up while it is smaller than its parent
            x ← ⌊x / 2⌋
```

As an exercise, run BUILD-MIN-HEAP with pen and paper on the array
$[10, 9, 6, 12, 3, 5]$. You can check your result with the solutions of the
exercise sheet of this session.

---

## 10. Sorting algorithm 5: Heapsort {#heapsort-algorithm}

The conceptual foundation of *heapsort* is that in a min-heap the smallest
element is on top, the children are not smaller because of the heap property,
and the same is recursively true for the entire tree. Therefore we can start
by building a heap out of the list with BUILD-MIN-HEAP. The idea is then to remove the top, i.e.
the smallest element, to replace it with the last element of the tree, and to
recover the heap property by permuting elements downwards. If we repeat this
until the heap is empty, the removed elements come out in sorted order.

The example below starts from the min-heap of the previous figure and writes
the sorted output into the array $B$. Each round consists of the same three
steps. First, the top is extracted and placed in the next free cell of $B$.
Then the last element is moved to the top. Finally, the min-heap property is
recovered by swapping that element with its smaller child for as long as it is
larger than a child. In round 1, for example, 2 is placed in $B[1]$, then 16
is moved to the top, and 16 is swapped with 4 and with 8 on its way down. In
every step, the elements that move have an orange ring. Two elements that
were swapped are connected by an orange line, and a dashed circle is drawn
where the last element was before it moved to the top. You can go through the 31 steps of the ten rounds with
the buttons below.

<!-- HEAPSORT-STEPPER:BEGIN -->
```{=html}
<div class="stepper" id="heapsort-trace">
<div class="stepper-frame">
<img class="on" src="../Slides/07-SortingAlgorithms/figures/07-heapsort-00.svg" alt="Step 1 of the heapsort example" data-cap="Step 1 of 31. Round 1: extract the top (minimum), 2, and place it in B[1].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-01.svg" alt="Step 2 of the heapsort example" data-cap="Step 2 of 31. Round 1: move the last element, 16, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-02.svg" alt="Step 3 of the heapsort example" data-cap="Step 3 of 31. Round 1: recover the min-heap property by swapping 16 and 4.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-03.svg" alt="Step 4 of the heapsort example" data-cap="Step 4 of 31. Round 1: recover the min-heap property by swapping 16 and 8.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-04.svg" alt="Step 5 of the heapsort example" data-cap="Step 5 of 31. Round 2: extract the minimum, 4, and place it in B[2].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-05.svg" alt="Step 6 of the heapsort example" data-cap="Step 6 of 31. Round 2: move the last element, 11, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-06.svg" alt="Step 7 of the heapsort example" data-cap="Step 7 of 31. Round 2: recover the min-heap property by swapping 11 and 8.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-07.svg" alt="Step 8 of the heapsort example" data-cap="Step 8 of 31. Round 2: recover the min-heap property by swapping 11 and 10.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-08.svg" alt="Step 9 of the heapsort example" data-cap="Step 9 of 31. Round 3: extract the minimum, 8, and place it in B[3].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-09.svg" alt="Step 10 of the heapsort example" data-cap="Step 10 of 31. Round 3: move the last element, 17, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-10.svg" alt="Step 11 of the heapsort example" data-cap="Step 11 of 31. Round 3: recover the min-heap property by swapping 17 and 10.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-11.svg" alt="Step 12 of the heapsort example" data-cap="Step 12 of 31. Round 3: recover the min-heap property by swapping 17 and 11.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-12.svg" alt="Step 13 of the heapsort example" data-cap="Step 13 of 31. Round 4: extract the minimum, 10, and place it in B[4].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-13.svg" alt="Step 14 of the heapsort example" data-cap="Step 14 of 31. Round 4: move the last element, 18, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-14.svg" alt="Step 15 of the heapsort example" data-cap="Step 15 of 31. Round 4: recover the min-heap property by swapping 18 and 11.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-15.svg" alt="Step 16 of the heapsort example" data-cap="Step 16 of 31. Round 4: recover the min-heap property by swapping 18 and 16.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-16.svg" alt="Step 17 of the heapsort example" data-cap="Step 17 of 31. Round 5: extract the minimum, 11, and place it in B[5].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-17.svg" alt="Step 18 of the heapsort example" data-cap="Step 18 of 31. Round 5: move the last element, 15, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-18.svg" alt="Step 19 of the heapsort example" data-cap="Step 19 of 31. Round 5: recover the min-heap property by swapping 15 and 14.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-19.svg" alt="Step 20 of the heapsort example" data-cap="Step 20 of 31. Round 6: extract the minimum, 14, and place it in B[6].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-20.svg" alt="Step 21 of the heapsort example" data-cap="Step 21 of 31. Round 6: move the last element, 18, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-21.svg" alt="Step 22 of the heapsort example" data-cap="Step 22 of 31. Round 6: recover the min-heap property by swapping 18 and 15.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-22.svg" alt="Step 23 of the heapsort example" data-cap="Step 23 of 31. Round 7: extract the minimum, 15, and place it in B[7].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-23.svg" alt="Step 24 of the heapsort example" data-cap="Step 24 of 31. Round 7: move the last element, 17, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-24.svg" alt="Step 25 of the heapsort example" data-cap="Step 25 of 31. Round 7: recover the min-heap property by swapping 17 and 16.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-25.svg" alt="Step 26 of the heapsort example" data-cap="Step 26 of 31. Round 8: extract the minimum, 16, and place it in B[8].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-26.svg" alt="Step 27 of the heapsort example" data-cap="Step 27 of 31. Round 8: move the last element, 18, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-27.svg" alt="Step 28 of the heapsort example" data-cap="Step 28 of 31. Round 8: recover the min-heap property by swapping 18 and 17.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-28.svg" alt="Step 29 of the heapsort example" data-cap="Step 29 of 31. Round 9: extract the minimum, 17, and place it in B[9].">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-29.svg" alt="Step 30 of the heapsort example" data-cap="Step 30 of 31. Round 9: move the last element, 18, to the top.">
<img src="../Slides/07-SortingAlgorithms/figures/07-heapsort-30.svg" alt="Step 31 of the heapsort example" data-cap="Step 31 of 31. Round 10: extract the minimum, 18, and place it in B[10].">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 31. Round 1: extract the top (minimum), 2, and place it in B[1].</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
<script>
document.querySelectorAll(".stepper").forEach(function (box) {
  var imgs = box.querySelectorAll("img"), cap = box.querySelector(".stepper-cap");
  var prev = box.querySelector(".prev"), next = box.querySelector(".next"), k = 0;
  function show() {
    imgs.forEach(function (im, i) { im.classList.toggle("on", i === k); });
    cap.textContent = imgs[k].getAttribute("data-cap");
    prev.disabled = k === 0;
    next.disabled = k === imgs.length - 1;
  }
  prev.addEventListener("click", function () { if (k > 0) { k--; show(); } });
  next.addEventListener("click", function () { if (k < imgs.length - 1) { k++; show(); } });
  show();
});
</script>
```
<!-- HEAPSORT-STEPPER:END -->

Each extraction costs about $\log_2 n$ swaps, which is the depth of the heap,
and there are $n$ extractions, so the total time cost grows with $n \log_2 n$ (we will learn more about this in the Time Complexity session). The pseudocode of heapsort, from
Cormen (2013, pp. 98–99), leaves the two heap operations to other procedures.

```
Procedure HEAPSORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: an array B containing the elements of A, sorted

build a binary min-heap Q from the elements of A
let B[1..n] be a new array

For i = 1 to n:
      B[i] ← EXTRACT-MIN(Q)

return B
```

EXTRACT-MIN does the three steps of one round of the example and returns the
element that was on top. The exercise sheet of this session gives the
pseudocode of EXTRACT-MIN and asks you to decide whether heapsort is stable.

---

## 11. To learn more about sorting {#to-learn-more}

Two videos show the algorithms of this session at work in an unusual way. In
[15 Sorting Algorithms in 6 Minutes](https://www.youtube.com/watch?v=kPRA0W1kECg),
Timo Bingmann visualizes how each algorithm moves the data and turns every
comparison into a sound, so you can see and hear how differently the
algorithms proceed. In [Quick-sort with Hungarian folk
dance](https://www.youtube.com/watch?v=ywWBy6J5gz8), the AlgoRythmics group
acts out quicksort with dancers who carry numbers, and you can follow the
pivot and the partition step by step.

---

## 12. Why does this matter? Practical Python examples

Check the [practical Python examples in this Jupyter
notebook](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples07-SortingAlgorithms.ipynb).
There, you will see selection sort, mergesort and Python's built-in `sorted`
timed on lists of growing size, a ranking with ties that an unstable sort
reorders, and ten thousand lookups that become much faster once the list is
sorted.

---

## 13. Check yourself

**1.** You have a table of social media posts and you want it ordered by
user, and within each user by date. What do you sort by first?

<details><summary>Answer</summary>

You sort by date first and then by user, and the second sort must be stable.
Sorting by user first and by date second would destroy the grouping by user.
The general rule is to sort by the least significant key first.

</details>

**2.** Repeated minimum search and selection sort both move the minimum of
$R$ to the end of $L$. Why is only one of them stable?

<details><summary>Answer</summary>

Repeated minimum search takes the minimum out of the list and inserts it
behind $L$, and the other elements only shift one place without passing each
other. Selection sort swaps the minimum with the first element of $R$. This
swap moves the first element of $R$ to a distant position, where it can end up
behind another element with the same key.

</details>

**3.** Mergesort needs extra memory, while quicksort does not. Why is
mergesort still used?

<details><summary>Answer</summary>

Mergesort is stable, while quicksort is not, because PARTITION swaps elements
across the array. Real libraries often use hybrids. For example, Python's
`sorted` uses Timsort, a stable variant of mergesort that exploits runs
already present in the data.

</details>

**4.** A heap is not sorted. So how can heapsort be a sorting algorithm?

<details><summary>Answer</summary>

The heap property only guarantees that the top is the minimum, but heapsort
needs nothing more. Repeatedly taking the minimum yields a sorted sequence.
After each extraction, the heap property is recovered with a few swaps along
one path from the top towards the leaves, without looking at the rest of the
tree.

</details>

**5.** In mergesort and quicksort, which step does the real work?

<details><summary>Answer</summary>

In mergesort the divide step only calculates the middle index, and the work
happens in the combine step, i.e. in MERGE. In quicksort it is the other way
around. PARTITION does the work while it divides the array, and after the two
recursive calls there is nothing left to combine.

</details>

**6.** We run selection sort and mergesort on a list of a million elements.
Which one needs fewer comparisons, and by roughly how much?

<details><summary>Answer</summary>

Mergesort needs fewer comparisons, by a factor of about 25,000. Selection sort
does about $n^2/2 \approx 5 \times 10^{11}$ comparisons, while mergesort does
about $n \log_2 n \approx 2 \times 10^7$. We will learn how to count the steps
of an algorithm and how to compare algorithms in this way in the Time
Complexity session.

</details>

---

## 14. References

- **Cormen, T. H. (2013).** *Algorithms Unlocked*, MIT Press. Chapter 2 (how to
  describe and evaluate algorithms) and chapter 3 (selection sort pp. 32–34,
  insertion sort pp. 35–39, merge sort pp. 40–48, quicksort pp. 49–56) are the
  reading for this session and the source of all the pseudocode here. Chapter
  4 gives the lower bound for comparison sorting, and pp. 98–99 the heap
  operations and heapsort.
- **Cormen, T. H., Leiserson, C. E., Rivest, R. L. & Stein, C. (2009).**
  *Introduction to Algorithms*, 3rd ed., chapters 2, 6 and 7. The full
  treatment, including the correctness proofs we skip.
- **Knuth, D. E. (1998).** *The Art of Computer Programming, Vol. 3: Sorting
  and Searching*, 2nd ed. Addison-Wesley. The exhaustive reference, in which
  von Neumann's 1945 mergesort is documented.
- **Peters, T.** *Timsort*, the algorithm behind Python's `sorted`.
  <https://github.com/python/cpython/blob/main/Objects/listsort.txt>
- **Bingmann, T.** *15 Sorting Algorithms in 6 Minutes*, a visualization of
  sorting algorithms with sound. <https://www.youtube.com/watch?v=kPRA0W1kECg>
- **AlgoRythmics.** *Quick-sort with Hungarian folk dance*.
  <https://www.youtube.com/watch?v=ywWBy6J5gz8>
