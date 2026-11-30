# Exercise Sheet 7: Sorting Algorithms

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

Exercises 1 to 3 will be covered in the exercise session. The *Additional practice* section is for self-study and to be covered if time allows.

---

## Exercise 1: Selection sort

Consider the pseudocode of **selection sort**:

```
Procedure SELECTION-SORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 1 to n - 1:
      smallest ← i
      For j = i + 1 to n:
            If A[j] < A[smallest]
                  then smallest ← j
      swap A[i] with A[smallest]
```

a) Consider the following array:

$$[1,\; 2,\; 10,\; 4,\; 3,\; 7,\; 9,\; 11]$$

Show how selection sort reorders the array. Indicate each state of the array
in temporal sequence, marking which entries are compared and/or swapped in each
state.

b) *Repeated minimum search* finds the smallest element of the unsorted part
   of a list, removes it and appends it to the sorted part, and repeats this
   until the unsorted part is empty. Explain the advantages and disadvantages
   of selection sort compared to repeated minimum search.

---

## Exercise 2: Mergesort

Consider the pseudocode of **mergesort**, in which `MERGE(A, p, q, r)` combines
the two sorted subarrays `A[p..q]` and `A[q+1..r]` into one sorted subarray
`A[p..r]`:

```
Procedure MERGE-SORT(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: the elements of the subarray A[p..r] are sorted into
        nondecreasing order
If p ≥ r
      then return without doing anything
      else q ← ⌊(p + r) / 2⌋
           MERGE-SORT(A, p, q)
           MERGE-SORT(A, q + 1, r)
           MERGE(A, p, q, r)
```

a) Using the same array as in exercise 1, show how mergesort would sort it.
   Show the splitting phase and each merging step.

b) What is the advantage of mergesort compared to selection sort? Explain the
   reasoning behind your answer.

---

## Exercise 3: More sorting algorithms

Consider the pseudocode of **bubblesort**:

```
Procedure BUBBLESORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 1 to n - 1:
      For j = n downto i + 1:
            If A[j] < A[j - 1]
                  then swap A[j] with A[j - 1]
```

a) Show how it sorts the same array as in exercise 1.

b) Is it a stable sorting algorithm? Why? Find the line of the pseudocode that
   decides the answer and construct a small input with two equal keys that
   proves your case.

---

## Additional practice

### A1. Repeated minimum search and the k-th smallest element

Consider the pseudocode of **repeated minimum search**:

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

a) Run the first three rounds of the outer loop on the following list. Write
   the minimum that each round finds and the list after the round.

$$10 \quad 12 \quad 1 \quad 8 \quad 4 \quad 7 \quad 33 \quad 54$$

b) The $k$-th smallest element of a list can be found by stopping repeated
   minimum search after $k$ rounds. Where is the $k$-th smallest element at
   that moment, and why? Which is the third smallest element of the list of
   (a)?

c) Suppose that you need the $k$-th smallest element of the same list for many
   different values of $k$. How would you change your approach, and why?

### A2. Quicksort

Consider the pseudocode of **quicksort** and of its `PARTITION` procedure:

```
Procedure QUICK-SORT(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: the elements of the subarray A[p..r] are sorted into
        nondecreasing order
If p ≥ r
      then return without doing anything
      else q ← PARTITION(A, p, r)
           QUICK-SORT(A, p, q - 1)
           QUICK-SORT(A, q + 1, r)
```

```
Procedure PARTITION(A, p, r)
Inputs:
      A: an array
      p, r: the starting and ending index of the subarray
Result: A[p..r] is rearranged so that every element in A[p..q - 1] is
        less than or equal to A[q] and every element in A[q + 1..r] is
        greater than A[q]. The index q is returned to the caller
q ← p
For u = p to r - 1:
      If A[u] ≤ A[r]
            then swap A[q] with A[u]
                 q ← q + 1
swap A[q] with A[r]
return q
```

a) Consider the following array:

$$[8,\; 2,\; 3,\; 4,\; 5,\; 6,\; 7,\; 1]$$

Show how quicksort reorders the array. Indicate each state of the array in
temporal sequence, marking which entries are swapped in each state. Clearly
identify the calls to `PARTITION` and to quicksort as the algorithm runs.

b) Run quicksort with pen and paper on the array $[4, 2, 3, 6, 8, 5, 1, 7]$,
   which is the example that we sorted with mergesort in the slides. How many
   calls to `PARTITION` do you need here, and how many in (a)?

### A3. Counting sort

Counting sort takes an array $A$ of $n$ integers between 0 and $k$ and stores
a sorted version of it in the array $B$:

```
Procedure COUNTING-SORT(A, B, n, k)
Inputs:
      A: an array of integers between 0 and k
      B: an array with positions 1 to n
      n: the number of elements in A
      k: the largest value allowed in A
Data: C, an array with positions 0 to k
Result: B contains the elements of A, sorted into nondecreasing order
For i = 0 to k:
      C[i] ← 0
For j = 1 to n:
      C[A[j]] ← C[A[j]] + 1
For i = 1 to k:
      C[i] ← C[i] + C[i - 1]
For j = n downto 1:
      B[C[A[j]]] ← A[j]
      C[A[j]] ← C[A[j]] - 1
```

a) Show how counting sort sorts the following array for $k = 4$. Write the
   changes that take place on the arrays $B$ and $C$.

$$[1,\; 3,\; 0,\; 3,\; 1]$$

b) What does $C[i]$ contain after the second loop, and what does it contain
   after the third loop?

c) Is counting sort stable? Which line of the pseudocode decides the answer?

### A4. Heaps and heapsort

A min-heap can be stored in an array $H$ with positions 1 to $N$, in which the
children of the node in position $x$ are in positions $2x$ and $2x + 1$ and its
parent is in position $\lfloor x/2 \rfloor$. Heapsort uses a min-heap as
follows:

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

`EXTRACT-MIN` returns the smallest element of the min-heap and leaves a
min-heap with the remaining elements:

```
Procedure EXTRACT-MIN(H, N)
Inputs:
      H: an array that holds a min-heap in positions 1 to N
      N: the number of elements of the heap
Result: returns the smallest element. The other N - 1 elements form
        a min-heap in positions 1 to N - 1
min ← H[1]
H[1] ← H[N]
x ← 1
While H[x] is larger than one of its children in H[1..N - 1]:
      c ← the position of the smaller child of x
      swap H[x] with H[c]
      x ← c
return min
```

The min-heap can be built by adding the elements one by one:

```
Procedure BUILD-MIN-HEAP(A, n)
Inputs:
      A: an array
      n: the number of elements in A
Result: the elements of A are rearranged so that A is a min-heap
For i = 2 to n:
      x ← i
      While x > 1 and A[x] < A[⌊x / 2⌋]:
            swap A[x] with A[⌊x / 2⌋]
            x ← ⌊x / 2⌋
```

a) Run `BUILD-MIN-HEAP` with pen and paper on the array
   $[10, 9, 6, 12, 3, 5]$. Write the swaps of each round of the outer loop
   and the array after the round, and draw the final min-heap as a tree.

b) Is $[3, 9, 5, 10, 12, 6]$ a valid min-heap? Draw it as a tree and check
   every node.

c) Show how `EXTRACT-MIN` extracts the minimum of the heap of (b). Draw the
   tree after each change.

d) Is heapsort stable? Explain your answer with a small example with two equal
   keys.

### A5. Insertion sort

Consider the pseudocode of **insertion sort**:

```
Procedure INSERTION-SORT(A, n)
Inputs:
      A: an array
      n: the number of elements in A to sort
Result: the elements of A are sorted into nondecreasing order
For i = 2 to n:
      key ← A[i]
      j ← i - 1
      While j > 0 and A[j] > key:
            A[j + 1] ← A[j]
            j ← j - 1
      A[j + 1] ← key
```

a) Show how it sorts the same array as in exercise 1. Write the array after
   each round of the outer loop and count how many times the comparison
   `A[j] > key` is evaluated in each round.

b) How many times is `A[j] > key` evaluated on an array of $n$ elements that
   is already sorted? Compare this with the number of comparisons of selection
   sort on the same array.

c) Is insertion sort stable? Which part of the pseudocode decides the answer?

### A6. Stability in practice

The following table contains six social media posts in the order in which
they were posted:

| post | user | time |
|:---:|:---|:---:|
| 1 | ben | 09:15 |
| 2 | ana | 09:20 |
| 3 | ben | 09:40 |
| 4 | cem | 10:05 |
| 5 | ana | 10:30 |
| 6 | ben | 11:00 |

a) You want the table ordered by user, and within each user chronologically.
   In which order do you sort, and which property must the sort have?

b) Sort the table by user with selection sort as written in exercise 1,
   comparing the user names alphabetically. Write the order of the posts after
   each swap. Are the posts of every user still in chronological order at the
   end?

c) Python's `sorted` is stable. Write the two lines that produce the ordering
   of (a) for a list `posts` of dictionaries with the keys `"user"` and
   `"time"`.

d) The sort function of your language is not stable. How can you still get the
   result that you want?

---

## Sources

- **Cormen, T. H. (2013).** *Algorithms Unlocked*, MIT Press, ch. 2–3. Reading
  for this session and source of the pseudocode of selection sort, insertion
  sort, mergesort, PARTITION and heapsort.
- **Cormen, T. H., Leiserson, C. E., Rivest, R. L. & Stein, C. (2009).**
  *Introduction to Algorithms*, 3rd ed., ch. 2 (bubblesort is problem 2-2),
  ch. 6 (heaps) and ch. 8.2 (counting sort).
