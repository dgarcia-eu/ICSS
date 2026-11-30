# Exercise Sheet 8: Time Complexity

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

Exercises 1 to 3 will be covered in the exercise session. The *Additional practice* section is for self-study and to be covered if time allows.

---

## Exercise 1: Algorithmic complexity

a) What is the time complexity of **repeated minimum search** in O-notation?
   Explain how you reach your answer from the pseudocode of the algorithm.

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

b) Using O-notation, describe the time complexity of **Bellman-Ford**. Explain
   your answer based on its pseudocode. The algorithm calculates the weighted
   shortest paths from a source node $s$ in a graph $G$, where `G.V` are its
   vertices, `G.E` its edges, and $w(u,v)$ the weight of the edge from $u$ to $v$.

```
 1  BELLMAN-FORD(G, s, w)
 2      For each vertex v in G.V:
 3            v.distance ← INFINITY
 4            v.parent ← NIL
 5      s.distance ← 0
 6      For i = 1 to |G.V| - 1:
 7            For each (u,v) in G.E:
 8                  If v.distance > u.distance + w(u,v)
 9                        then v.distance ← u.distance + w(u,v)
10                             v.parent ← u
```

---

## Exercise 2: A complexity example

a) Write the pseudocode of an algorithm that finds the $k$-th smallest element in
   any list by doing $k$ searches for the smallest element.

b) Assuming that $k = 1$ and $N$ is the length of the list, is the runtime of the
   above algorithm $O(N^2)$? Explain your answer **formally**.

c) Consider a situation in which the possible values of $k$ tend to grow with $N^{0.5}$, where $N$ is the length of the list. Explain in your own words how
   you would modify your pseudocode to make it more time-efficient, and explain
   your rationale for the improvement.

For (b), remember that $O$ is an **upper** bound. The question is whether this
bound is valid and not what the tightest bound is. Answering it formally means
giving the constants $c$ and $n_0$ from the definition.

---

## Exercise 3: O-notation

a) We have an algorithm whose running time grows with the size of the problem $n$ following the function $f(n) = 200n + 1{,}000{,}000$. Is this function in $O(n^3)$? Explain your answer formally.

b) We have an algorithm whose running time grows with the size of the problem $n$ following the function $f(n) = e^n$. Is this function in $O(n^n)$? Explain
   your answer formally.

---

## Additional practice

### A1. Counting time units

The procedure below calculates the $n$-th Fibonacci number with a loop.

```
Procedure FIBONACCI(n)
Inputs:
      n: the position of the desired number in the sequence, with n ≥ 1
Result: the n-th number of the sequence
preprevious ← 0
previous ← 0
current ← 1
For i = 1 to n - 1:
      preprevious ← previous
      previous ← current
      current ← preprevious + previous
return current
```

a) Determine the exact runtime of the procedure as a function of $n$. Count 1
   time unit for every assignment and 1 for every arithmetic operation, as we
   did for selection sort.

b) Write the runtime in O-notation.

c) Do the best case, the average case and the worst case of this procedure
   differ? Explain your answer.

### A2. Best, average and worst case

a) Determine the time complexity of binary search in the best case, in the
   average case and in the worst case. Say which inputs produce the best and
   the worst case.

```
Procedure BINARY-SEARCH(A, n, x)
Inputs:
      A: a sorted array
      n: the number of elements in A
      x: the value to find
Result: an index i with A[i] = x, or NOT-FOUND if x is not in A
p ← 1
r ← n
While p ≤ r:
      q ← ⌊(p + r)/2⌋
      If A[q] = x
            then return q
            else If A[q] > x
                  then r ← q - 1
                  else p ← q + 1
return NOT-FOUND
```

b) What is the time complexity of quicksort in its worst-case scenario, and
   what is it in the best case? Explain the rationale of your answer and give
   an input that produces the worst case.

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

### A3. Formal proofs

Is each function in the given class? Explain your answers formally, i.e. give
constants $c$ and $n_0$ if it is, and show that no such constants exist if it
is not.

a) Is $f(n) = 345\,n^3$ in $O(n^2 \log n)$?
b) Is $f(n) = 345\,n^2 \log n$ in $O(n^5)$?
c) Is $f(n) = 345\,n$ in $O(n^3)$?
d) Is $f(n) = 2^{n+1}$ in $O(2^n)$?
e) Is $f(n) = 2^{2n}$ in $O(2^n)$?

### A4. Posts and users

As part of a new research project, you have gathered data from millions of
posts, comments and users. The data is stored in three lists and it is **not
sorted by any criteria**:

| List | Fields of each element | Number of elements |
|:---|:---|:---:|
| `posts` | `id`, `text`, `timestamp`, `tags`, `uid` | $P$ |
| `comments` | `id`, `text`, `timestamp`, `uid`, `post_id` | $C$ |
| `users` | `uid`, `name` | $U$ |

The field `uid` is the unique id of a user. In a post or a comment it is the
id of the user who wrote it. The field `post_id` of a comment is the unique id
of the post that it comments on.

a) Write the pseudocode of an algorithm that returns only the posts that were
   created by users that are in your `users` list.

b) Is the runtime of your algorithm in $O(U^2 P^3 + C^4)$? Explain your answer
   in your own words.

c) Is there an algorithm to solve the above problem with complexity $O(P + U)$?
   If yes, explain in your own words how it achieves that runtime.

### A5. The h-index

The **h-index** of a scientist is a number that summarizes their scientific
impact based on the number of citations to their published articles. The
h-index is defined as the maximum value of $h$ such that the given researcher
has published at least $h$ articles that have each been cited at least $h$ times. For example, Prof. Garcia has an h-index of 52 in Google Scholar
because he has at least 52 articles there with at least 52 citations, but not
53 articles with at least 53 citations.

a) Write the pseudocode of an algorithm that calculates the h-index of a
   scientist. The algorithm receives as input an array of length $N$ with the
   number of citations of each of the articles of the scientist **in any
   order**.

b) Based on your pseudocode, describe the time complexity of your algorithm
   using O-notation.

c) Describe in your own words the memory requirements of your algorithm as a
   function of the size of the input.

### A6. Recurrences

Solve each recurrence by unrolling it, as we did for mergesort, and write the
result in O-notation.

a) $T(n) = T(n/2) + c$, with $T(1) = c$. This is the running time of binary search.
b) $T(n) = 2\,T(n/2) + c\,n$, with $T(1) = c$. This is the running time of mergesort.
c) $T(n) = T(n-1) + c\,n$, with $T(1) = c$. This is the worst case of quicksort.
d) $T(n) = 2\,T(n-1) + c$, with $T(1) = c$. This is a recursion that calls itself twice on a problem that is one element smaller.

---

## Sources

- **Guttag, J. V. (2016).** *Introduction to Computation and Programming Using
  Python*, 2nd ed., MIT Press, ch. 9–10. Reading for this session.
- **Cormen, T. H., Leiserson, C. E., Rivest, R. L. & Stein, C. (2009).**
  *Introduction to Algorithms*, 3rd ed., ch. 3 (asymptotic notation, the
  formal definitions used in exercises 2 and 3 and in A3), ch. 4 (recurrences,
  A6) and section 24.1 (the Bellman-Ford algorithm of exercise 1).
- **Cormen, T. H. (2013).** *Algorithms Unlocked*, ch. 3 (binary search and
  quicksort). Source of the pseudocode in A2.
- **Hirsch, J. E. (2005).** "An index to quantify an individual's scientific
  research output". *Proceedings of the National Academy of Sciences* 102(46),
  16569–16572. The definition of the h-index in A5.
