# Solutions to Exercise Sheet 9: Theoretical Computer Science

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

---

## Exercise 1: Finite-State Automata

a) We read the five elements from the diagram:

- $Q = \{Q_0, Q_1, Q_2, Q_3, Q_4\}$ is the set of states.
- $\Sigma = \{a, b, c\}$ is the input alphabet, i.e. the symbols on the arrows.
- $\delta$ is the transition function, which is given by the arrows:

  | $\delta$ | $a$ | $b$ | $c$ |
  |:---:|:---:|:---:|:---:|
  | $Q_0$ | - | - | $Q_1$ |
  | $Q_1$ | $Q_2$ | $Q_3$ | - |
  | $Q_2$ | $Q_2$ | - | $Q_4$ |
  | $Q_3$ | - | $Q_3$ | $Q_4$ |
  | $Q_4$ | - | - | - |

  A dash means that there is no arrow, and an input that needs one is rejected.
- $q_0 = Q_0$ is the start state, which is marked by the arrow coming from
  nowhere.
- $X = \{Q_4\}$ is the set of accept states, which are drawn with a double
  circle.

b) The first input, `caaac`, goes through the states $Q_0 \xrightarrow{c} Q_1 \xrightarrow{a} Q_2 \xrightarrow{a} Q_2 \xrightarrow{a} Q_2 \xrightarrow{c} Q_4$.
It ends in the accept state $Q_4$, so it is **accepted**. The second input, `cbbbbbbc`, goes through the states $Q_0 \xrightarrow{c} Q_1 \xrightarrow{b} Q_3 \xrightarrow{b} Q_3 \xrightarrow{b} Q_3 \xrightarrow{b} Q_3 \xrightarrow{b} Q_3 \xrightarrow{b} Q_3 \xrightarrow{c} Q_4$.
It also ends in $Q_4$, so it is **accepted**.

c) The language contains the strings that start with `c`, continue with one or more `a`s or with one or more `b`s, and end with `c`, i.e. $L = \{c\,a^n\,c \mid n \ge 1\} \cup \{c\,b^n\,c \mid n \ge 1\}$.
The second symbol decides the branch and it cannot be changed afterwards, so
for example `cc`, `cabc` and `caa` are rejected.

d) No, it is **deterministic**, because every state has at most one arrow per
symbol and there are no $\varepsilon$-transitions. Some pairs of state and
symbol have no arrow, but a missing arrow only means that the input is
rejected at that point, or equivalently that the automaton goes to a reject
state that is not drawn. An automaton with missing arrows can therefore still
be deterministic.

e) The automaton only has to remember how much of `ICSS` it has matched so
far. Five states are enough, with one state per length of the matched prefix.

| State | Meaning | `I` | `C` | `S` | `X` |
|:---:|:---|:---:|:---:|:---:|:---:|
| $q_0$ | nothing matched | $q_1$ | $q_0$ | $q_0$ | $q_0$ |
| $q_1$ | matched `I` | $q_1$ | $q_2$ | $q_0$ | $q_0$ |
| $q_2$ | matched `IC` | $q_1$ | $q_0$ | $q_3$ | $q_0$ |
| $q_3$ | matched `ICS` | $q_1$ | $q_0$ | $q_4$ | $q_0$ |
| $q_4$ | found `ICSS`, accepting | $q_4$ | $q_4$ | $q_4$ | $q_4$ |

![DFA that accepts the strings containing ICSS](../figures/sol-09-dfa-icss.svg)

The start state is $q_0$ and the set of accept states is $\{q_4\}$. Once
`ICSS` has appeared it cannot disappear, so $q_4$ loops on every symbol. The
arrows on `I` back to $q_1$ are easy to forget. They are needed because after
`II` or `ICI` the last `I` is again a matched first symbol.

## Exercise 2: Turing Machines

The machine is the example of Sipser (2012) that recognizes strings of `0`s
whose length is a power of two. Each row of the tables below gives the tape,
the position of the head and the state before the action of that step.

a) The machine processes `0000` as follows.

| Step | Tape | Head | State | Action |
|:--------:|:--------:|:--------:|:-----:|:---------------------------------------------|
| 0 | `0000␣` | 1 | $q_1$ | read `0`, write `␣`, move R |
| 1 | `␣000␣` | 2 | $q_2$ | read `0`, write `x`, move R |
| 2 | `␣x00␣` | 3 | $q_3$ | read `0`, move R (this 0 is skipped) |
| 3 | `␣x00␣` | 4 | $q_4$ | read `0`, write `x`, move R |
| 4 | `␣x0x␣` | 5 | $q_3$ | read `␣`, move L |
| 5 to 8 | `␣x0x␣` | 4 → 1 | $q_5$ | move left over `x`, `0`, `x` to the first `␣` |
| 9 | `␣x0x␣` | 2 | $q_2$ | read `x`, move R |
| 10 | `␣x0x␣` | 3 | $q_2$ | read `0`, write `x`, move R |
| 11 | `␣xxx␣` | 4 | $q_3$ | read `x`, move R |
| 12 | `␣xxx␣` | 5 | $q_3$ | read `␣`, move L |
| 13 to 16 | `␣xxx␣` | 4 → 1 | $q_5$ | move left to the first `␣` |
| 17 to 19 | `␣xxx␣` | 2 → 4 | $q_2$ | skip the three `x` |
| 20 | `␣xxx␣` | 5 | $q_2$ | read `␣`, move R and **accept** |

b) The machine processes `000` as follows.

| Step | Tape | Head | State | Action |
|:--------:|:--------:|:--------:|:-----:|:---------------------------------------------|
| 0 | `000␣` | 1 | $q_1$ | read `0`, write `␣`, move R |
| 1 | `␣00␣` | 2 | $q_2$ | read `0`, write `x`, move R |
| 2 | `␣x0␣` | 3 | $q_3$ | read `0`, move R (this 0 is skipped) |
| 3 | `␣x0␣` | 4 | $q_4$ | read `␣`, move R and **reject** |

Reaching a blank in $q_4$ means that an odd number of unmarked `0`s was left,
so the count could not be halved evenly.

c) The machine recognizes the strings of `0`s whose length is a power of two,
i.e.

$$L = \{\, 0^{2^n} \mid n \ge 0 \,\} = \{\texttt{0}, \texttt{00}, \texttt{0000}, \texttt{00000000}, \ldots\}.$$

Every sweep from left to right crosses off every second remaining `0`,
alternating between $q_3$ and $q_4$. We count the first `0`, which $q_1$
replaced by a blank, as one of the remaining `0`s. A sweep that finds an odd
number of `0`s greater than one ends in $q_4$ on the blank and rejects, while
a sweep that finds only that first `0`, in which $q_2$ reads only `x`s and
then the blank, accepts. A number can be halved down to
1 without remainder exactly when it is a power of two. The language is not
regular, because the halving rereads and rewrites the tape many times, which
a finite-state automaton cannot do.

## Exercise 3: Computability

a) A verifier is given the candidate clique and only has to check it:

```
Procedure VERIFY-CLIQUE(G, k, c)
Inputs:
      G = (V, E): a graph
      k: the size of the clique looked for
      c: a candidate set of vertices
Result: TRUE if c is a k-clique of G, FALSE otherwise
If |c| ≠ k
      then return FALSE
For each vertex v in c:
      If v ∉ V
            then return FALSE
For each pair of distinct vertices u, v in c:
      If {u, v} ∉ E
            then return FALSE
return TRUE
```

On the graph of the figure with $k = 5$ and $c = \{B, C, D, F, G\}$ it checks the ten pairs, all of which are edges, and returns TRUE.
With $c = \{A, B, C, D, E\}$ it fails at the first missing edge, which is $\{A, C\}$.

b) The verifier checks $\binom{k}{2} = k(k-1)/2$ pairs. If each check takes constant time, it runs in $O(k^2)$, which is polynomial in the size of the input since $k \le |V|$.
A problem whose instances with answer TRUE have a certificate that can be
checked in polynomial time is by definition in **NP**, so CLIQUE is in NP.
This says nothing about **P**, because finding a clique is a different
problem from checking one, and the obvious search tries all $\binom{|V|}{k}$
subsets. CLIQUE is in fact NP-complete, but proving that needs a reduction
from a known NP-complete problem such as SAT, which the verifier does not
provide.

c) The first formula is **satisfiable**. One witness is enough, for example $x_1 = \text{F}$, $x_3 = \text{F}$ and $x_6 = \text{T}$ with the rest arbitrary.
The three clauses are true through $\bar{x}_1$, $\bar{x}_3$ and $x_6$. One
assignment is a complete proof, which is much cheaper than a truth table with
$2^6 = 64$ rows. The second formula is **unsatisfiable**. First, $\bar{x}_1$ forces $x_1 = \text{F}$. Then $(x_1 \vee x_2)$ forces $x_2 = \text{T}$ and $(x_1 \vee \bar{x}_2)$ forces $x_2 = \text{F}$, which cannot both hold.
The two cases are asymmetric, because satisfiability needs one witness while
unsatisfiability needs an argument that rules out every assignment.

## Additional practice

### A1. Building automata

The figure below shows one automaton for each language.

![The four automata of A1](../figures/sol-09-a1-dfas.svg)

a) We need **2 states**, namely $q_0$ for *"the last symbol was 1 or nothing
was read"* and the accept state $q_1$ for *"the last symbol was 0"*. On `0`
the automaton goes to $q_1$ and on `1` it goes to $q_0$.

b) We need **2 states**, namely *even*, which is the start state and the
accept state, and *odd*. Reading `1` changes the state and reading `0` keeps
it.

c) We need **4 states**, which track how much of `101` has been matched, i.e.
nothing, `1`, `10` and `101`. The last one is the accept state and the
automaton stays there. Be careful with the transitions that go back. From
state `10`, reading `0` returns to the start state while reading `1` goes to
`101`, and from state `1`, reading `1` stays in `1`.

d) We need **3 states**, one per remainder 0, 1 and 2. Reading a bit $b$ takes the remainder $r$ to $(2r + b) \bmod 3$, and the automaton accepts in state 0.
This automaton does arithmetic with only three states, because the remainder
modulo 3 is all that it needs to remember.

### A2. A nondeterministic automaton

a) The automaton has five states in a row. The nondeterminism is in $q_1$,
which on input `1` can stay in $q_1$ or move to $q_2$.

![The nondeterministic automaton of A2](../figures/sol-09-a2-nfa.svg)

b) An input is accepted if at least one path ends in $q_4$. The automaton can
stay in $q_1$ for a while, then take a `1` to $q_2$, and then it must read
exactly two more symbols to end in $q_4$. Therefore an input is accepted if
its third symbol from the end is a `1`.

| Input | Third symbol from the end | Accepted | A path |
|:--------|:----------:|:--------:|:--------------------------------------------------|
| `000111` | `1` | yes | $q_1 \xrightarrow{0} q_1 \xrightarrow{0} q_1 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{1} q_3 \xrightarrow{1} q_4$ |
| `0101` | `1` | yes | $q_1 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{0} q_3 \xrightarrow{1} q_4$ |
| `11000` | `0` | no | every path stays in $q_1$ or ends in $q_2$, $q_3$ or $q_r$ |

c) The language is the set of strings of `0`s and `1`s whose third symbol from the end is a `1`, i.e. the strings of the form $w\,1\,x\,y$ with $w \in \{0,1\}^*$ and $x, y \in \{0,1\}$.

d) A deterministic automaton cannot guess which `1` is the third symbol from
the end, so it has to remember the last three symbols that it has read. This
needs $2^3 = 8$ states. In the figure below, each state is named after the
last three symbols, the start state is `000`, and reading a symbol $c$ in the
state $b_1 b_2 b_3$ leads to the state $b_2 b_3 c$. The accept states are the
four states with $b_1 = 1$. Starting in `000` is correct because an input
with fewer than three symbols is then rejected.

![The deterministic automaton of A2 with eight states](../figures/sol-09-a2-dfa.svg)

The five states of the NFA became eight states of the DFA. In general, an NFA
with $|Q|$ states can need up to $2^{|Q|}$ states as a DFA. The subset
construction gives the same automaton with states that are named as sets of
states of the NFA.

e) Yes. A language is regular if a finite-state automaton recognizes it, and
the nondeterministic automaton of this exercise is a finite-state automaton.
The nondeterminism does not change the answer, because the deterministic
automaton of (d) recognizes the same language.

### A3. A Turing machine from its definition

a) The arrows use the notation of exercise 2, so `1→R` means "on reading `1`,
leave it and move right".

![State diagram of the Turing machine of A3](../figures/sol-09-a4-tm.svg)

b) Each row gives the tape, the position of the head and the state before
the action of that step. The machine processes `1010` as follows.

| Step | Tape | Head | State | Action |
|:--------:|:--------:|:--------:|:-----:|:---------------------------------------------|
| 0 | `1010␣` | 1 | $q_0$ | read `1`, move R |
| 1 | `1010␣` | 2 | $q_1$ | read `0`, move R |
| 2 | `1010␣` | 3 | $q_1$ | read `1`, move R |
| 3 | `1010␣` | 4 | $q_1$ | read `0`, move R |
| 4 | `1010␣` | 5 | $q_1$ | read `␣`, move L |
| 5 | `1010␣` | 4 | $q_2$ | read `0`, move R |
| 6 | `1010␣` | 5 | $q_f$ | final state, so the input is **accepted** |

The machine processes `101` as follows.

| Step | Tape | Head | State | Action |
|:--------:|:--------:|:--------:|:-----:|:---------------------------------------------|
| 0 | `101␣` | 1 | $q_0$ | read `1`, move R |
| 1 | `101␣` | 2 | $q_1$ | read `0`, move R |
| 2 | `101␣` | 3 | $q_1$ | read `1`, move R |
| 3 | `101␣` | 4 | $q_1$ | read `␣`, move L |
| 4 | `101␣` | 3 | $q_2$ | read `1`, no transition, so the input is **rejected** |

c) The machine checks in $q_0$ that the first symbol is `1`, moves in $q_1$
to the end of the input, and checks in $q_2$ that the last symbol is `0`. It
accepts the strings of `0`s and `1`s that start with `1` and end with `0`,
i.e. the even binary numbers from 2 on, written without leading zeros.

d) The machine never changes the tape, so it does not need it as memory, and
a finite automaton with four states recognizes the same language. After a
first `1`, the automaton only has to remember whether the last symbol was a
`1` or a `0`, and an input that starts with `0` leads to a state that it
never leaves.

![A deterministic automaton for the language of A3](../figures/sol-09-a4-dfa.svg)

### A4. Computability

a) This problem is **computable**, because a parser reads the program once
and decides in finite time whether it follows the syntax rules of Python.

b) This problem is **not computable**, because we can reduce the halting
problem to it. Given a program $X$, build a program $X'$ that runs $X$
without showing its output and then prints "hello". Then $X'$ prints "hello"
exactly when $X$ halts, so an algorithm for (b) would solve the halting
problem.

c) This problem is **computable**. We can simulate the program for 1,000
steps and check whether it has stopped. The bound makes the problem
decidable, and in general the bounded versions of undecidable problems are
decidable, although they are often still expensive.

d) This problem is **not computable**. The equivalence of programs is
undecidable, again by reduction from the halting problem. For this reason, no
compiler can verify in general that an optimized program computes the same
function as the original one.

### A5. NP-completeness and P vs NP

a) P is the class of decision problems that can be **solved** in polynomial
time by a deterministic Turing machine. NP is the class of decision problems
whose positive answers can be **verified** in polynomial time given a
certificate. Every problem in P is also in NP. A problem is **NP-complete**
if it satisfies two conditions:

1. It is in NP, i.e. a candidate solution can be checked in polynomial time.
2. Every problem in NP is polynomial-time reducible to it.

The second condition makes the NP-complete problems the hardest problems in
NP, because a polynomial-time algorithm for one of them, combined with the
reductions, solves every problem in NP in polynomial time. Examples are SAT,
3-SAT, CLIQUE and the Hamiltonian path problem. The P vs NP problem asks
whether P = NP, i.e. whether every problem whose solutions can be checked in
polynomial time can also be solved in polynomial time. The NP-complete
problems decide this question in both directions. If one NP-complete problem
is shown to be in P, then P = NP. If one problem in NP is shown not to be in
P, then P ≠ NP and no NP-complete problem is in P.

b) Yes. $N^{1.001}$ is a polynomial in $N$, because the exponent only has to be a constant and not an integer, so an algorithm in $O(N^{1.001})$ places 3-SAT in P.
Since 3-SAT is NP-complete, every problem in NP reduces to it in polynomial
time. Combining that reduction with the new algorithm solves every problem in
NP in polynomial time, because a polynomial of a polynomial is a polynomial.
Therefore the algorithm would prove that P = NP.

c) No. $1.0001^N$ is an exponential function of $N$, and an exponential function eventually grows faster than any polynomial, however small its base is.
This algorithm does not place 3-SAT in P and it says nothing about P vs NP.
It would still be useful in practice, because $1.0001^N$ is about 2.7 for
$N = 10{,}000$ clauses and about 22,000 for $N = 100{,}000$ clauses. The
complexity class of an algorithm and its usefulness for inputs of a given
size are two different questions.
