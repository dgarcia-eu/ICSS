# Exercise Sheet 9: Theoretical Computer Science

<style>
table { width: auto !important; margin: 1.2em auto 1.8em auto; }
table th, table td { padding: 0.35em 1.1em !important; }
</style>

*Introduction to Computing for the Social Sciences · Prof. Dr. David Garcia*

Exercises 1 to 3 will be covered in the exercise session. The *Additional practice* section is for self-study and to be covered if time allows.

---

## Exercise 1: Finite-State Automata

Consider the following finite-state automaton.

![A finite-state automaton](figures/ex09-fsa.svg)

a) A finite state automaton is defined by the 5-tuple
   $(Q, \Sigma, \delta, q_0, X)$. For the automaton depicted above, describe what
   each element of the 5-tuple consists of.

b) Which of the following input sequences are accepted by the above finite state
   automaton? Show the sequence of states that justifies your answer.

   i) `caaac`
   ii) `cbbbbbbc`

c) What language is accepted by the finite state automaton depicted above?
   *(Hint: you do not have to give a formal definition. Describing the language
   in your own words is enough.)*

d) Is the automaton above a **non-deterministic** finite state automaton? Explain
   your answer.

e) Design a **deterministic** finite state automaton that recognizes strings
   containing the substring `ICSS` in an alphabet composed of `{I, C, S, X}`.
   Show a diagram with its states and transitions. *(Hint: the automaton cannot
   store the input, because it can only be in one of finitely many states.
   Think about the minimum that it has to remember at each point.)*

---

## Exercise 2: Turing Machines

Consider the Turing machine defined by
$M = (Q, \Sigma, \Gamma, \delta, q_1, q_{accept}, q_{reject})$, where:

- $Q = \{q_1, q_2, q_3, q_4, q_5, q_{accept}, q_{reject}\}$
- $\Sigma = \{\texttt{0}\}$
- $\Gamma = \{\texttt{0}, \texttt{x}, \texttt{␣}\}$
- $\delta$ is depicted in the figure below
- $q_1$ is the start state
- $q_{accept}$ is the accept state
- $q_{reject}$ is the reject state

![Transition diagram of the Turing machine](figures/ex09-turing-machine.svg){width=70%}

In the notation on the arrows, `0→␣,R` means "on reading `0`, write `␣` and
move right" and `x→R` means "on reading `x`, leave it and move right" without
writing.

a) Show how the Turing machine processes the string `0000`. Write one line per
   step with the tape contents, the position of the head and the current
   state.

b) Show how the Turing machine processes the string `000`.

c) Describe in your own words what language is recognized by the Turing machine.

---

## Exercise 3: Computability

A **$k$-clique** is a fully connected graph of $k$ vertices, i.e. there is an
edge between each pair of vertices. Consider the **CLIQUE** problem, which is the
decision problem of determining whether a graph $G$ contains a $k$-clique of a
given size $k$. The example below (Sipser, 2012) is a graph that contains a
5-clique but not a 6-clique, and the edges of the 5-clique are drawn thick.

![A graph with a 5-clique](figures/ex09-clique.svg){width=45%}

a) Write the pseudocode of an algorithm to **verify** that a given solution $c$
   is a proof that a given graph $G$ contains a $k$-clique of a given size $k$.
   *(Hint: a verifier is not a solver. You are given the candidate clique and
   only have to check it.)*

b) Based on your algorithm above, what can you say about the complexity classes
   that the CLIQUE problem belongs to?

c) Determine the satisfiability of the following formulas and reason your
   answers:

   i) $(\bar{x}_1 \vee \bar{x}_2 \vee x_3 \vee \bar{x}_4) \wedge (\bar{x}_3 \vee x_5 \vee \bar{x}_6) \wedge (x_3 \vee x_6)$

   ii) $\bar{x}_1 \wedge (x_1 \vee x_2) \wedge (x_1 \vee \bar{x}_2)$

---

## Additional practice

### A1. Building automata

Design a DFA over the alphabet $\{0, 1\}$ for each language. Give the diagram and
say how many states you needed.

a) Strings that end in `0`.
b) Strings with an even number of `1`s.
c) Strings that contain `101` as a substring.
d) Strings whose value read as a binary number is divisible by 3.

### A2. A nondeterministic automaton

Consider the following nondeterministic finite-state automaton with the states $Q = \{q_1, q_2, q_3, q_4, q_r\}$ and the alphabet $\Sigma = \{0, 1\}$.
The start state is $q_1$, the set of accept states is $X = \{q_4\}$ and the
transition function is the following.

| State | Reading 0 | Reading 1 |
|:---:|:---:|:---:|
| $q_1$ | $\{q_1\}$ | $\{q_1, q_2\}$ |
| $q_2$ | $\{q_3\}$ | $\{q_3\}$ |
| $q_3$ | $\{q_4\}$ | $\{q_4\}$ |
| $q_4$ | $\{q_r\}$ | $\{q_r\}$ |
| $q_r$ | $\{q_r\}$ | $\{q_r\}$ |

a) Draw a diagram of its states and transitions.

b) Determine whether it recognizes the inputs `000111`, `0101` and `11000`.
   Explain your answers.

c) Describe in your own words the language recognized by this automaton.

d) Draw the transition diagram of a **deterministic** version of this
   automaton.

e) Is the language recognized by this automaton a regular language?
   Explain why.

### A3. A Turing machine from its definition

Consider the Turing machine $TM = (Q, \Sigma, \Gamma, \delta, q_0, \texttt{␣}, F)$ with the states $Q = \{q_0, q_1, q_2, q_f\}$, the input alphabet $\Sigma = \{\texttt{0}, \texttt{1}\}$, the working alphabet $\Gamma = \{\texttt{0}, \texttt{1}, \texttt{␣}\}$,
the blank symbol `␣`, the final states $F = \{q_f\}$ and the following
transition function. If no transition is defined for a state and a symbol, the
machine stops and rejects the input.

| State | Read | Next state | Write | Move |
|:---:|:---:|:---:|:---:|:---:|
| $q_0$ | `1` | $q_1$ | `1` | R |
| $q_1$ | `0` | $q_1$ | `0` | R |
| $q_1$ | `1` | $q_1$ | `1` | R |
| $q_1$ | `␣` | $q_2$ | `␣` | L |
| $q_2$ | `0` | $q_f$ | `0` | R |

a) Draw the state diagram of this Turing machine.

b) Show how the Turing machine processes the inputs `1010` and `101`. Write one
   line per step with the tape contents, the position of the head and the
   current state.

c) What language does this Turing machine accept?

d) Draw a deterministic finite-state automaton that recognizes the same
   language.

### A4. Computability

Decide whether each problem is computable. Justify.

a) Given a Python program, does it contain a syntax error?
b) Given a Python program, will it ever print the word "hello"?
c) Given a Python program and an input, will it terminate within 1,000 steps?
d) Given two Python programs, do they compute the same function?

### A5. NP-completeness and P vs NP

The 3-SAT problem is the satisfiability problem for boolean formulas in which
every clause combines three variables or their negations, for example
$(x_1 \vee \bar{x}_2 \vee x_3) \wedge (\bar{x}_1 \vee x_2 \vee x_4)$. It is an
NP-complete problem.

a) Explain the **NP-complete** problem class and how it is related to the P vs
   NP problem.

b) Let $N$ be the number of clauses to check for satisfiability. If you
   discover an algorithm that can solve 3-SAT with a complexity of
   $O(N^{1.001})$, can you say that 3-SAT is a problem in P? Justify your
   answer and explain how it relates to the problem of P vs NP.

c) Answer the same question for an algorithm with a complexity of
   $O(1.0001^N)$.

---

## Sources

- **Sipser, M. (2012).** *Introduction to the Theory of Computation*, 3rd ed.,
  Cengage. Ch. 1 is the reading for this session. Source of the Turing machine
  in exercise 2 and of the graph in exercise 3.
- **Evans, D. (2011).** *Introduction to Computing*, ch. 6 and 12.
  <https://computingbook.org/>. Reading for this session.
- **Cormen, T. H. (2013).** *Algorithms Unlocked*, ch. 10. Reading for this
  session.
