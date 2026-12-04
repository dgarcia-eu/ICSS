# Session 9: Theoretical Computer Science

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
figure.wrap-right { float: right; width: 30%; margin: 0.3em 0 0.8em 1.4em; }
figure.wrap-right img { width: 100%; }
figure.wrap-right figcaption { text-align: left; }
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
.stepper.wide { width: 100%; }
.stepper.wide .stepper-frame { height: auto; aspect-ratio: 1180 / 414; }
.stepper.wide img { height: auto; width: 100%; }
</style>

*Introduction to Computing for the Social Sciences · lecture transcript*

**Reading for this session:** Chapter 1 of Sipser, *Introduction to the Theory
of Computation* (2012), chapters 6 and 12 of Evans, *Introduction to Computing*
(2011), and chapter 10 of Cormen, *Algorithms Unlocked* (2013). References at
the end.

---

## Contents

1. [Finite-state automata](#automata)
2. [Formal languages and Turing machines](#formal-languages)
3. [Computability](#computability)
4. [Complexity classes](#complexity-classes)

---

<!-- MOTIVATION-SECTION:BEGIN -->
## Motivating examples

<!-- MOTIVATION:M09-B:BEGIN -->
### A · 300 students, 40 seminars, and no schedule

A department has to assign 300 students to 40 seminars. Every student ranks
the seminars, every seminar has a cap and some combinations clash. The
department has done this by hand for years.

A program could try every possible assignment and keep one that satisfies the
constraints. However, there are $40^{300}$ ways to assign 300 students to 40
seminars, which is a number with 481 digits, while the number of atoms in the
observable universe has about 80 digits. Trying harder or buying a faster
computer does not help with a number of this size. In contrast, checking one
proposed assignment is easy, because you only have to go through the caps and
the clashes.

Nobody has found a method that is much faster than trying the assignments,
and there is a mathematical reason to believe that the problem is hard. How
can we prove that a problem is hard, instead of concluding that we were not
clever enough?

<!-- MOTIVATION:M09-B:END -->
<!-- MOTIVATION:M09-C:BEGIN -->
### B · Can a program check your program?

A marking system receives 300 student submissions. Before running them, we
would like to reject the ones that loop forever, because nobody wants an
infinite loop to block the server for a weekend.

This sounds like a matter of engineering effort, i.e. writing a checker that
reads the code of a submission and answers whether it will ever stop.
However, in 1936 Alan Turing proved that no program can do this, for any
programming language and any computer. The proof takes one page and assumes
only that the checker exists.

The result does not say that the checker would be too slow or that nobody has
written it yet. Rather, it says that the checker is impossible. How would you
prove that something cannot be done by any program? What are the limits of
computation itself?

<!-- MOTIVATION:M09-C:END -->

---

<!-- MOTIVATION-SECTION:END -->
## 1. What is theoretical computer science about?

Theoretical computer science studies computation itself, independently of any
computer or programming language. It defines machines mathematically and
proves what they can and cannot do. Its questions are the four parts of this
session:

- **How can we model a machine that computes?** We start with finite-state
  automata, which are the simplest model.
- **What can each model do, and which is the most general one?** We describe
  what a machine can do through the formal languages that it recognizes, and
  the most general model that we reach is the Turing machine.
- **What can be computed at all?** We define computability and prove that the
  halting problem cannot be computed.
- **What can be computed in a reasonable time?** We define the complexity
  classes P and NP.

---

## 2. Finite-state automata {#automata}

To model computation we have to abstract three things:

- The **input** is a finite sequence of symbols, for example bits.
- The **output** can be a decision, i.e. accept or reject, or another
  sequence of symbols.
- The **processing** works symbol by symbol and needs two things. It needs
  *memory* to keep track of what happened so far, and in an automaton the
  memory is its *state*. It also needs *rules* to move between a finite
  number of states.

![*An automaton reads the input symbol by symbol, keeps its current state as memory and produces an output.*](../Slides/09-TheoreticalCS/figures/09-automaton-io.svg){width=75%}

A simple automaton is the controller of an automatic door, which is an
example of Sipser (2012, section 1.1). One sensor is in front of the door and
one is at the rear. The controller has two states, namely closed and open,
and its input is what the two sensors report, which can be nobody, front,
rear or both. The door opens when somebody is in front of it, so the closed
door changes to open on the input front. It stays closed on nobody, and also
on rear and both, because the door would hit the person at the rear. The open
door stays open on front, rear and both, and it closes on nobody.

![*The automaton of the door controller, with its two states and the inputs that change them.*](../Slides/09-TheoreticalCS/figures/09-door.svg){width=60%}

A second example comes from a video game, the ghosts of Pac-Man. The actions
of a ghost depend on its state, which can be wandering around the maze,
chasing Pac-Man, fleeing from Pac-Man, or going to base to resurrect. The
state changes with the input from Pac-Man and the game, for example when
Pac-Man gets close to a ghost, goes far from it, eats a special pellet,
touches a ghost and loses, or eats a ghost, and also when the special pellet
expires or Pac-Man eats all the pellets. The ghosts are automata because they
have states and transitions between states that depend on the input.

A **deterministic finite state automaton** (DFA) is defined by a 5-tuple $M = (Q, \Sigma, \delta, q_0, X)$ consisting of the following elements:

- $Q$ is a finite set of **states**.
- $\Sigma$ is a finite set of input symbols called the **alphabet**, with $Q \cap \Sigma = \emptyset$.
- $\delta: Q \times \Sigma \rightarrow Q$ is the **transition function**,
  which gives the next state for each combination of current state and input
  symbol.
- $q_0 \in Q$ is the **initial** or start state.
- $X \subseteq Q$ is the set of **accept states**.

The problem that a finite-state automaton solves is to decide whether a word
belongs to a language, in which case it accepts the word, or not, in which
case it rejects it. The automaton is initially in the start state $q_0$. The input word is read
character by character (or command by command) while the automaton moves from
state to state according to each character. By convention, if no transition
is defined for a state and a character, the automaton goes to a reject state
and stays there. Two things can interest us when an automaton runs. The first
is the *final state*, because the automaton accepts the word if it ends in an
accept state and it does not accept the word otherwise. The second is the
*sequence of states*. For example, the states that a Pac-Man ghost goes
through are its behavior in the game. The automaton does not have memory
beyond its current state, so it cannot count arbitrarily high, because
counting to $n$ needs $n$ states and $Q$ is finite. This limitation is the
reason why we will need machines with more memory later in this session.

As an example, consider the automaton with $Q = \{z_0, z_1, z_2, z_3\}$, $\Sigma = \{a, b\}$, $q_0 = z_0$, $X = \{z_3\}$ and the following transition function, which is shown in the figure below.

| State | Reading $a$ | Reading $b$ |
|:---:|:---:|:---:|
| $z_0$ | $\delta(z_0,a)=z_1$ | $\delta(z_0,b)=z_3$ |
| $z_1$ | $\delta(z_1,a)=z_2$ | $\delta(z_1,b)=z_0$ |
| $z_2$ | $\delta(z_2,a)=z_3$ | $\delta(z_2,b)=z_1$ |
| $z_3$ | $\delta(z_3,a)=z_0$ | $\delta(z_3,b)=z_2$ |

![*Example of a deterministic finite state automaton with four states. The arrow from nowhere marks the start state and the double circle marks the accept state.*](../Slides/09-TheoreticalCS/figures/09-dfa.svg){width=55%}

Let's trace the input `abb`. The automaton starts in $z_0$. Reading `a` gives $\delta(z_0,a) = z_1$, reading the first `b` gives $\delta(z_1,b) = z_0$, and reading the second `b` gives $\delta(z_0,b) = z_3$.
Since $z_3$ is an accept state, the input is recognized, which means that
`abb` is part of the language of the DFA. You can go through the four steps
of the trace with the buttons below. In each figure, the current state is
shaded with an orange ring and the transition that was just taken is drawn in
orange.

```{=html}
<div class="stepper" id="dfa-abb">
<div class="stepper-frame">
<img class="on" src="../Slides/09-TheoreticalCS/figures/09-dfa-10.svg" alt="Step 1 of the trace of abb" data-cap="Step 1 of 4: the automaton starts in z0.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-11.svg" alt="Step 2 of the trace of abb" data-cap="Step 2 of 4: reading a moves it from z0 to z1.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-12.svg" alt="Step 3 of the trace of abb" data-cap="Step 3 of 4: reading b moves it from z1 back to z0.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-13.svg" alt="Step 4 of the trace of abb" data-cap="Step 4 of 4: reading b moves it from z0 to the accept state z3.">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 4: the automaton starts in z0.</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
```

The trace of `aab` goes through $z_0$, $z_1$ and $z_2$ and ends back in $z_1$.
Since $z_1$ is not an accept state, the input is not recognized.

```{=html}
<div class="stepper" id="dfa-aab">
<div class="stepper-frame">
<img class="on" src="../Slides/09-TheoreticalCS/figures/09-dfa-14.svg" alt="Step 1 of the trace of aab" data-cap="Step 1 of 4: the automaton starts in z0.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-15.svg" alt="Step 2 of the trace of aab" data-cap="Step 2 of 4: reading a moves it from z0 to z1.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-16.svg" alt="Step 3 of the trace of aab" data-cap="Step 3 of 4: reading a moves it from z1 to z2.">
<img src="../Slides/09-TheoreticalCS/figures/09-dfa-17.svg" alt="Step 4 of the trace of aab" data-cap="Step 4 of 4: reading b moves it from z2 to z1, which does not accept.">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 4: the automaton starts in z0.</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
```

Which other words does it accept? We can run a few more in the same way and
write down the state in which the automaton ends.

| Input | Ends in | Accepted |
|:---|:---:|:---:|
| `aaa` | $z_3$ | yes |
| `aaaab` | $z_3$ | yes |
| `bbaaabaaa` | $z_3$ | yes |
| `aa` | $z_2$ | no |
| `abba` | $z_0$ | no |
| `bbb` | $z_1$ | no |

The pattern is that reading `a` moves one step forward around the cycle of
states and reading `b` moves one step backward. Therefore, the automaton
accepts exactly the words $y$ with

$$(\text{number of } a\text{'s in } y) - (\text{number of } b\text{'s in } y) \equiv 3 \pmod 4.$$

This example shows that a finite automaton can count, but only modulo a fixed
number, because four states cannot remember more than that.

---

## 3. Nondeterministic automata

So far the state changes were deterministic, i.e. every input character
causes at most one state change. A **nondeterministic** automaton can select
among several transitions, and it accepts any word that has at least one path
from the start state $q_0$ to an accept state. In the figure below, the
automaton can go from $z_0$ to $z_1$ or to $z_2$ when it reads `a`.

![*A nondeterministic automaton with two transitions for the same state and input.*](../Slides/09-TheoreticalCS/figures/09-nfa.svg){width=40%}

Formally, a nondeterministic finite state automaton (NFA) is the same 5-tuple as a DFA except that the transition function is $\delta: Q \times \Sigma \rightarrow \mathcal{P}(Q)$.
Here $\mathcal{P}(Q)$ is the power set of $Q$, i.e. the set of all its
subsets, so a transition returns a set of possible next states. For example,
if $Q = \{z_0, z_1, z_2\}$, the elements of $Q$ are the three single states
$z_0$, $z_1$ and $z_2$, while the elements of $\mathcal{P}(Q)$ are the eight
sets of states $\emptyset$, $\{z_0\}$, $\{z_1\}$, $\{z_2\}$, $\{z_0, z_1\}$,
$\{z_0, z_2\}$, $\{z_1, z_2\}$ and $\{z_0, z_1, z_2\}$. A transition of a DFA
gives one state, as in $\delta(z_0, a) = z_1$, and a transition of an NFA gives
one of these sets, as in $\delta(z_0, a) = \{z_1, z_2\}$ for the automaton of the
figure. The empty set means that there is no next state. An NFA can
also have $\varepsilon$-transitions, which are taken without reading any
input symbol. The states, the alphabet, the start state and the accept states
are defined as in a DFA, and only the transition function changes. The table
shows what follows from this difference:

| | Deterministic (DFA) | Nondeterministic (NFA) |
|:---|:---|:---|
| Transition function | $\delta: Q \times \Sigma \rightarrow Q$ | $\delta: Q \times \Sigma \rightarrow \mathcal{P}(Q)$ |
| For a state and a symbol | exactly one next state | a set of next states, which can have several states or none |
| Without reading a symbol | the state cannot change | the state can change with an $\varepsilon$-transition |
| Computation on a word | one sequence of states | several possible sequences of states |
| The word is accepted | if the sequence ends in an accept state | if at least one sequence ends in an accept state |

The theorem of Rabin and Scott (1959) states that any NFA can be simulated by
a DFA. NFAs and DFAs are therefore equivalent, i.e. they recognize exactly
the same languages. The equivalent DFA might have many more states, up to $2^{|Q|}$ with one state per subset of $Q$, but it always exists.
We still use NFAs because they are much easier to write and to reason with.
With an NFA you describe what should be accepted without deciding how to keep
track of it, and the conversion to a DFA is mechanical.

---

## 4. Formal languages {#formal-languages}

We have used the terms alphabet and word without defining them. An
**alphabet** $\Sigma$ is a finite set of symbols, for example $\{a, b\}$ or
the characters of a keyboard. A **word** is a finite sequence of symbols of
the alphabet, for example $abba$. A **formal language** is a set of words.
Examples of formal languages are all the words over $\{a, b\}$ with an even
number of $a$'s, all the valid email addresses, and all the correct Python
programs.

An automaton **recognizes** a language if it accepts exactly the words of
that language. For example, the automaton with four states of the earlier
example recognizes the language of the words in which the number of $a$'s
minus the number of $b$'s is 3 modulo 4. We can now compare models of
computation with one question. Which languages can each kind of machine
recognize?

---

## 5. Regular languages {#regular-languages}

Every language recognizable by finite automata is a **regular language**.
Regular languages have a second description based on regular expressions.
$R$ is a *regular expression* if $R$ is one of the following:

1. a single character $a \in \Sigma$,
2. the empty word $\varepsilon$,
3. the empty set $\emptyset$,
4. an alternative $R_1 \mid R_2$ of two regular expressions,
5. a concatenation $R_1 R_2$ of two regular expressions,
6. a repetition $R_1^*$ of a regular expression.

This is the entire definition, and everything else in a regular expression
library, such as `+`, `?`, `{2,5}` and character classes, is shorthand built
from these six rules.

The following table has four regular expressions over the alphabet $\{a, b\}$ with the language that each of them describes.

| Regular expression | Words of the language | Examples | Not in the language |
|:---:|:---|:---|:---|
| $a^*b$ | any number of $a$'s and then one $b$ | $b$, $ab$, $aaab$ | $a$, $ba$ |
| $(ab)^*$ | $ab$ repeated any number of times | $\varepsilon$, $ab$, $abab$ | $aba$, $ba$ |
| $(a \mid b)^*abb$ | any word that ends in $abb$ | $abb$, $babb$ | $ab$, $abba$ |
| $a(a \mid b)^*a$ | words that start and end with $a$ | $aa$, $abba$ | $a$, $ab$ |

Every regular expression can be turned into a finite-state automaton and
back, so both describe the same languages.

### Regular languages in practice

Regular expressions are the practical side of this theory and you will use
them often for text processing. For example, a hashtag is the character `#`
followed by one or more letters. The automaton that recognizes hashtags needs
three states and no other memory. It moves from $q_0$ to $q_1$ when it reads
`#` and from $q_1$ to the accept state $q_2$ when it reads a letter, and it
stays in $q_2$ while it reads more letters. The transitions that are not drawn
in the figure lead to a reject state, as in the convention above. For example,
a second `#` or a digit after $q_1$ rejects the word.

![*The automaton that recognizes hashtags.*](../Slides/09-TheoreticalCS/figures/09-hashtag-dfa.svg){width=55%}

Hashtags, mentions, dates and links in text are regular languages. In Python
we describe them with regular expressions of the module `re`, for example
`#[a-zA-Z]+` for the hashtags of the figure. The language of the earlier
example, in which the number of $a$'s minus the number of $b$'s is 3 modulo
4, is regular too.

An example from social science data is the WikiLinkGraphs dataset (Consonni,
Laniado & Montresor, 2019), whose authors extracted the links between
Wikipedia pages from every revision of every page with the following regular
expression in Python:

```
\[\[
(?P<link>
    [^\n\|\]\[\<\>\{\}]{0,256}
)
(?:
    \|
    (?P<anchor>
        [^\[]*?
    )
)?
\]\]
```

In this expression, `link` is the page that the link points to and `anchor`
is the optional text of the link.

### What a finite-state automaton cannot do

Here is a simple language that no DFA can recognize:

$$L = \{a^n b^n \mid n \geq 1\}.$$

Its words are $ab$, $aabb$, $aaabbb$ and so on. To check a word, the machine
has to remember how many $a$'s it has read, so that it can compare this
number with the number of $b$'s. The only memory of a DFA is its state, and
it has a finite number of states. A DFA with $k$ states that reads more than
$k$ letters $a$ must be twice in the same state. From then on it cannot tell
the two numbers of $a$'s apart, so it gives the same answer for both of them
when the same $b$'s follow, and one of the two answers is wrong. Therefore,
no DFA recognizes $L$, which means that $L$ is not regular. For the same
reason, $L$ cannot be written as a regular expression, because regular
expressions describe exactly the languages that finite-state automata
recognize.

The automaton of the figure below counts up to three $a$'s with the states a,
aa and aaa, and then it counts the $b$'s down to the accept state. It has no
state for a fourth $a$, and for every larger $n$ the automaton needs more
states.

![*An automaton that recognizes $a^n b^n$ only up to $n = 3$.*](../Slides/09-TheoreticalCS/figures/09-anbn.svg){width=65%}

---

## 6. Turing machines {#turing-machines}

Languages can be ordered by the memory that a machine needs to recognize
them. This order is the *Chomsky hierarchy*, in which each class contains the
classes below it.

| Type | Language class | Machine that recognizes it | Memory | Example |
|:----:|:---------------------|:---------------------------|:------------------------|:----------:|
| 0 | Recursively enumerable | Turing machine | an infinite tape | |
| 1 | Context sensitive | Linear bounded Turing machine | a tape as long as the input | $a^n b^n c^n$ |
| 2 | Context free | Pushdown automaton | a stack | $a^n b^n$ |
| 3 | Regular | Finite-state automaton | only the state | $a^n$ |

With more memory, a machine recognizes more languages. For example, a
pushdown automaton recognizes $a^n b^n$ because it can push every $a$ on its
stack and pop one $a$ for every $b$.

Where are human languages in this hierarchy? They are not regular, because a
sentence can contain another sentence, which can contain another one, and so
on, and a finite-state automaton cannot keep track of how many are still open.
Most structures of human languages are context free. However, some languages
have constructions that go beyond that. The best known case is Swiss German,
in which the verbs of certain subordinate clauses follow their objects in the
same order, so the dependencies between them cross each other (Shieber, 1985).
A stack cannot check dependencies that cross, so Swiss German is not context
free and is higher in the hierarchy.

The most powerful machine of the
hierarchy is the **Turing machine** (TM), which has the following parts:

- A **tape** of infinitely many cells. Each cell contains a symbol or a
  *blank*, which we write `#`.
- A **head** that reads and writes one cell at a time and then moves left, moves right or stays where it is.
- A **state**. The TM is always in one state of a finite set of states.
- A **table of instructions** that says, for each state and symbol read, the
  next state, the symbol to write and the move of the head.

At the start, only the input is on the tape and the head is on its first
symbol. In the figure below, the control unit has the states $z_0$, $z_1$ and
$z_2$, the current state $z_1$ is orange, and the head is on the orange cell
of the tape.

![*The parts of a Turing machine.*](../Slides/09-TheoreticalCS/figures/09-tm-schematic.svg){width=60%}

Formally, a Turing machine is a 7-tuple $TM = (Q, \Sigma, \Gamma, \delta, q_0, \#, F)$ with the following elements:

- $Q$ is a finite set of **states**.
- $\Sigma$ is the **input alphabet**, with $Q \cap \Sigma = \emptyset$.
- $\Gamma$ is the **working alphabet** of symbols that can be written on the
  tape, with $\Sigma \subset \Gamma$.
- $\delta: Q \times \Gamma \rightarrow Q \times \Gamma \times \{L, R, N\}$ is the **transition function**.
- $q_0 \in Q$ is the **start state**.
- $\# \in \Gamma$ is the **blank symbol**, which fills the tape except
  for the input. Another common notation for it is $\square$.
- $F \subseteq Q$ is the set of **final states**. The input is accepted if
  one of them is reached.

The transition function is the table of instructions, and the possible moves
of the head are left ($L$), right ($R$) and none ($N$). For example, with $\delta(z, a) = (z', b, R)$ the TM in state $z$ that reads $a$ writes $b$, moves right and changes to state $z'$.

### Example: a Turing machine that checks parentheses

Let's follow an example taken from Evans (2011, chapter 6). The problem is to
check that the parentheses in the input are balanced. For example,
`()(())(()())` is balanced and `((()()` is not. The input tape contains the
string of parentheses with `#` at the beginning and at the end to mark its
limits. The output is a `1` on the tape if the input is balanced and a `0`
otherwise, where only what is written on the cell under the head matters. The
strategy has three parts:

1. **Match one pair.** Look for a closing parenthesis and replace it with
   `X`. Then find its matching opening parenthesis and replace it with `X`
   too. If a `#` is found instead of a matching opening parenthesis, write
   `0`.
2. **Repeat.** Do this until a `#` is reached while looking for a closing
   parenthesis.
3. **Check the tape.** If the tape is then all `X` between the two `#`, write
   `1`.

The machine has three working states, namely `LookForClosing`, `LookForOpen`
and `CheckTape`. Its transition function is the following table, in which a
move can also be one of the special operations Halt and Error.

| State | Read | Next state | Write | Move | Comment |
|:---|:---:|:---|:---:|:---:|:---|
| LookForClosing | `)` | LookForOpen | `X` | ← | Found closing. |
| LookForClosing | `(` | LookForClosing | `(` | → | Keep looking. |
| LookForClosing | `X` | LookForClosing | `X` | → | Keep looking. |
| LookForClosing | `#` | CheckTape | `#` | ← | End of tape. |
| LookForOpen | `)` | - | `X` | Error | Shouldn't happen. |
| LookForOpen | `(` | LookForClosing | `X` | → | Found open. |
| LookForOpen | `X` | LookForOpen | `X` | ← | Keep looking. |
| LookForOpen | `#` | - | `0` | Halt | Reached beginning. |
| CheckTape | `)` | - | `0` | Error | Shouldn't happen. |
| CheckTape | `(` | - | `0` | Halt | Unbalanced open. |
| CheckTape | `X` | CheckTape | `X` | ← | Keep checking. |
| CheckTape | `#` | - | `1` | Halt | Finished checking. |

We now trace the machine on the input `(()())`. The TM starts on the leftmost
cell of the input in state `LookForClosing` and moves right without rewriting
until the first `)`. When `)` is under the head, the TM writes `X`, changes
to `LookForOpen` and moves the head left, and it keeps moving left while it
sees `X`. When `(` is under the head, the TM writes `X`, changes to
`LookForClosing` and moves the head right, and it keeps moving right while it
sees `X` or `(`. The process continues by matching parentheses and switching
between `LookForClosing` and `LookForOpen`. After the last `(` is rewritten,
the TM is in `LookForClosing` and goes right until it finds `#`. There it
changes to `CheckTape` and moves left while it sees `X`. When the TM finds
`#` while in `CheckTape`, it overwrites it with a `1`, which means accept,
and halts.

You can go through the nine steps of the trace with the buttons below. On the
left, the bottom row is the current tape and the gray rows above it are the
earlier tapes. The orange frame marks the position of the head and the shaded
cell is the one that was just written. On the right, the state diagram of the
machine has the current state shaded with an orange ring. Each arrow of the
diagram is labeled with the symbol read, the symbol written and the move of
the head.

```{=html}
<div class="stepper wide" id="tm-trace">
<div class="stepper-frame">
<img class="on" src="../Slides/09-TheoreticalCS/figures/09-tm-trace-1.svg" alt="Step 1 of the tape trace of the Turing machine" data-cap="Step 1 of 9: the machine starts in LookForClosing with the head on the first cell of the input.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-2.svg" alt="Step 2 of the tape trace of the Turing machine" data-cap="Step 2 of 9: the first ) is replaced with X and the machine looks for its opening parenthesis.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-3.svg" alt="Step 3 of the tape trace of the Turing machine" data-cap="Step 3 of 9: the matching ( is replaced with X and the machine looks for the next ).">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-4.svg" alt="Step 4 of the tape trace of the Turing machine" data-cap="Step 4 of 9: the second ) is replaced with X.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-5.svg" alt="Step 5 of the tape trace of the Turing machine" data-cap="Step 5 of 9: its matching ( is replaced with X.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-6.svg" alt="Step 6 of the tape trace of the Turing machine" data-cap="Step 6 of 9: the last ) is replaced with X.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-7.svg" alt="Step 7 of the tape trace of the Turing machine" data-cap="Step 7 of 9: the last ( is replaced with X and the head moves right to the end of the tape.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-8.svg" alt="Step 8 of the tape trace of the Turing machine" data-cap="Step 8 of 9: at the # the machine changes to CheckTape and moves left over the X's.">
<img src="../Slides/09-TheoreticalCS/figures/09-tm-trace-9.svg" alt="Step 9 of the tape trace of the Turing machine" data-cap="Step 9 of 9: the # at the start is replaced with 1, which means accept, and the machine halts.">
</div>
<div class="stepper-bar">
<button type="button" class="prev">&#9664; Back</button>
<span class="stepper-cap">Step 1 of 9: the machine starts in LookForClosing with the head on the first cell of the input.</span>
<button type="button" class="next">Next &#9654;</button>
</div>
</div>
```
```{=html}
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

The machine uses its tape as memory, because the `X`s record which
parentheses have already been matched. A finite automaton has no way to store
this information, which is why it cannot solve this problem while a Turing
machine can.

A *nondeterministic Turing machine* has the transition function $\delta: Q \times \Gamma \rightarrow \mathcal{P}(Q \times \Gamma \times \{L,R,N\})$,
so a combination of state and tape symbol can lead to more than one triple of
state, symbol and action. All paths happen in parallel. An equivalent way to
think about it is that the TM takes the smartest path towards accepting. The
input is accepted if any path leads to an accepting state, and it is rejected
if all paths lead to a rejecting state or are infinite. A nondeterministic TM
is a theoretical device and not a machine that can be built. We will use it
later in this session to define the class NP.

![*The computation of a deterministic Turing machine is one path, while the computation of a nondeterministic Turing machine is a tree of paths.*](../Slides/09-TheoreticalCS/figures/09-tm-computation.svg){width=70%}

<figure class="wrap-right" style="width: 14%;">
<img src="../Slides/09-TheoreticalCS/figures/alan-turing.jpg" alt="Portrait of Alan Turing">
</figure>

Alan Mathison Turing (1912–1954) designed the TM to formalize algorithms. He
defined computation as the set of problems that can be solved by algorithms
and found examples of problems that cannot be computed. During the Second
World War he worked on cracking the Enigma code with an electromechanical
machine called the Bombe, and he was among the first to work on artificial
intelligence. The Turing test proposes to define AI as machines able to pass
as human a given percentage of the time when chatting with people. He died in
1954, by suicide according to the inquest, two years after being prosecuted
for his homosexuality and forced to undergo hormone treatment.

<div style="clear: both;"></div>

---

## 7. Computability {#computability}

Recall from the Algorithms session that an algorithm is a self-contained,
step-by-step set of operations to solve a given problem, and that algorithms
always terminate, i.e. for correct inputs the algorithm must terminate in a
finite number of steps. A problem is **computable** if there exists an
algorithm that solves it. If we can prove that no algorithm can solve a
problem in finite time, the problem is **noncomputable**.

Up to now our definition of algorithm has been intuitive. We can tell what is
an algorithm and what is not, but we lack a mathematical definition. Alonzo
Church and Alan Turing worked in parallel to formalize it, Church with the
lambda calculus and Turing with his machines, and they reached equivalent
definitions. The result is the *Church-Turing thesis*, which states that the
intuitive notion of algorithm is equal to what a Turing machine can compute.
In other words, an algorithm is what can be computed by a Turing machine. It
is a thesis and not a theorem, i.e. a statement without a formal proof. It
cannot have a proof because it equates a formal object, the TM, with an
informal one, namely our intuition of an algorithm. Its support is that every
other model of computation proposed so far has turned out to be equivalent to
a TM or weaker.

### A noncomputable problem: the halting problem

The *halting problem* takes as input a string representing a program, for
example in Python, and outputs `True` if evaluating the input program would
ever finish and `False` otherwise. Assume that `halts(X)` is an algorithm
that solves it, where `X` is the Python code given as input. This means that
`halts(X)` returns `True` if evaluating `X` would finish in finite time and
`False` otherwise, for example:

```python
halts('(2 + 3)')            # True
halts('while True: pass')   # False
```

These two cases look reasonable, but consider the following one:

```python
halts('n = 4;
       while sumOfTwoPrimes(n):
           n = n + 2')      # = ?
```

This program halts exactly when it finds an even number that is not the sum
of two primes, i.e. exactly when Goldbach's conjecture is false. Answering it
would settle an open problem in mathematics that is 280 years old, which is a
hint that `halts` cannot exist. The proof is by contradiction. If we assume
that `halts(X)` exists, then the following is a legitimate program:

```python
def paradox():
    if halts('paradox()'):
        while True:
            pass
```

What does `halts('paradox()')` return? If it returns `True`, the program
enters an infinite loop, so it does not halt and `halts('paradox()')` cannot
be `True`. If it returns `False`, the program skips the loop and terminates,
so it does halt and `halts('paradox()')` cannot be `False`. Since it has to
be one or the other, `halts(X)` cannot exist.

This argument only uses the ability to write a program that calls `halts` on
its own source. Your knowledge of Python is a model of computing, so the
proof above is a complete and rigorous proof phrased in Python instead of
Turing machines. Turing showed the same for TMs as a general model of
computing, which means that the result is universal and not a peculiarity of
Python. The halting problem is also not an isolated case. By similar
arguments, any non-trivial question about the behavior of arbitrary programs
is undecidable, which is a result known as Rice's theorem. For this reason,
perfect static analysis, perfect virus detection and perfect automated bug
finding are impossible in principle and not only hard. To see what this means
in practice with a short loop that nobody can prove to stop for every input,
follow section 2 of the [Python examples notebook of this session](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples09-TheoreticalCS.ipynb).

---

## 8. Universal machines and Turing completeness

Turing machines can be encoded with finite codes, for example a state list, a
transition table and an alphabet. A *universal Turing machine* simulates a TM
whose code is written on its tape, followed by the input of that TM. The
universal TM then writes the output of the simulated TM and stops if the
simulated TM stops. This is the theoretical version of an idea from the
Introduction session, namely a machine that runs a changeable program. It
means that hardware and software are the same kind of thing and that a
program is data.

![*A universal Turing machine U reads the code of a machine M and an input w from its tape and gives the same output as M on the input w.*](../Slides/09-TheoreticalCS/figures/09-universal-tm.svg){width=70%}

A model of computation such as a machine model or a programming language is
**Turing complete** if it can be used to simulate a universal Turing machine.
Turing complete models can execute any algorithm. For example, Python is
Turing complete because you can write Python code that simulates any Turing
machine and thus, by definition, can execute any algorithm. In practice you
code algorithms directly in Python without simulating a TM. Turing
completeness only requires that the simulation is possible, and it does not
have to be easy, understandable or efficient.

Very simple systems can simulate a universal Turing machine or another Turing
complete model. One example is Conway's *Game of Life*, in which the cells of
a grid change state according to three simple rules. Games can be used in the
same way. Minecraft and Magic: The Gathering (Churchill, Biderman & Herrick,
2019) can simulate a universal Turing machine. Sokoban puzzles can simulate
any Turing machine with a bounded tape, which is what Culberson (1997) showed
by proving that Sokoban is PSPACE-complete. These examples are not meant to
be useful. Rather, they show that Turing completeness is easy to achieve
accidentally because a handful of rules is often enough. Once a system is
Turing complete, the halting problem applies to it. For example, you cannot
predict in general what a Magic deck will do.

---

## 9. Complexity classes {#complexity-classes}

In the Time Complexity session we counted the elementary operations of an
algorithm. The unit of computation is now a transition between states of the
TM, so the *time complexity* of a TM is the number of transitions that it has
to make to reach a final state. For a nondeterministic TM it is the maximum
depth among all execution branches. Recall the ordering of O-classes from the
Time Complexity session:

$$O(1) \subset O(\log n) \subset O(n) \subset O(n\log n) \subset O(n^2) \subset O(2^n) \subset O(n!).$$

![*The running time f(n) of a deterministic and of a nondeterministic Turing machine.*](../Slides/09-TheoreticalCS/figures/09-tm-computation-time.svg){width=70%}

We can talk about the complexity of a *problem* in terms of the time
complexity of the known algorithms to solve it. This defines a hierarchy.
Inefficient algorithms with long running times can be written for almost any
problem, but some problems might not be solvable with faster ones. We define
sets of problems called **complexity classes** that relate problems to the
time complexity of the algorithms that can solve them. The theory is stated
for *decision problems*, which have a binary output, i.e. true or false.
Decision problems can be very general. For example, determining whether a
word belongs to a language is a decision problem. Most questions can be
rephrased as a decision problem, for example *"is there a route shorter than
$k$?"* instead of *"what is the shortest route?"*.

### The class P

The class P contains all decision problems that can be solved by a
deterministic Turing machine using a polynomial amount of computation steps.
In other words, a problem is in P if some algorithm decides it in polynomial
time, i.e. in a number of steps that grows polynomially with the input size,
such as $O(n)$, $O(n^2)$ or $O(n^{99})$. This also includes subpolynomial
growth, since $O(\log n) \subset O(n)$. An example of a problem in P is
deciding whether there is a path between two vertices of a graph. You can run
DFS on the graph to find the path, and since DFS runs in $O(|V|+|E|)$, the problem belongs to P.
P is the usual formalization of *"efficiently solvable"*. It is imperfect,
because an $O(n^{99})$ algorithm is polynomial but useless in practice.
However, it is robust, because it does not change if you switch machine
models, and a theoretical definition needs this property.

![*Example of the decision problem of whether there is a path from s to t in a graph.*](../Slides/09-TheoreticalCS/figures/09-graph-st.svg){width=40%}

### Verifiers and the class NP

Solving a problem and *verifying* a proposed solution are two different
tasks. A *verifier* is an algorithm, i.e. a TM, that takes two inputs, namely
a description or encoding of a problem $p$ and a candidate solution $c$. It
returns `True` if $c$ is a solution of $p$ and `False` otherwise. The
candidate $c$ is also called a *certificate* or *proof* that $p$ has a
solution. Verifying a solution is always a decision problem, also when the
problem itself is not one. Finding a solution can take much longer than
verifying one, and the complexity classes that follow are built on this
difference.

As an example, take the problem of finding a path between $s$ and $t$ in the
graph $G$ of the figure below. The input tape of the verifier contains the
problem followed by the certificate. The problem $p$ is written as the list of
vertices, the list of edges and the two vertices $s$ and $t$. The certificate $c$ is the proposed path, written as a sequence of vertices, here $s, a, c, t$. The verifier checks that the sequence starts in $s$, that it ends in $t$, and that every two consecutive vertices are an edge of the list. Each check
goes through the tape a limited number of times, so verifying takes polynomial
time.

![*A graph with a path from s to t, and the input tape of a verifier for it. The red path is the certificate.*](../Slides/09-TheoreticalCS/figures/09-verifier-example.svg)

The class NP is the set of decision problems for which positive instances,
i.e. those whose answer is `True`, have proofs verifiable in polynomial time
by a deterministic Turing machine. An equivalent definition is the set of
decision problems solvable in polynomial time by a nondeterministic Turing
machine, which *"guesses"* the proof by branching and then verifies it
deterministically. NP stands for nondeterministic polynomial time. It does
not stand for *"not polynomial"*.

An example of a problem in NP is the Hamiltonian path problem. A *Hamiltonian
path* is a path in a graph that visits each vertex exactly once, where the
edges in the path sequence have to be distinct. The decision problem is
whether $G$ has a Hamiltonian path, which is also phrased as whether $G$ is
traceable.

![*Example of a graph that has a Hamiltonian path.*](../Slides/09-TheoreticalCS/figures/09-hamiltonian-yes.svg){width=35%}

![*Example of a graph that does not have a Hamiltonian path.*](../Slides/09-TheoreticalCS/figures/09-hamiltonian-no.svg){width=35%}

Finding a Hamiltonian path is not easy. No known algorithm finds one in
polynomial time, and the known algorithms are close to brute force, for
example trying all the orders of the vertices in $O(|V|!)$. Verifying a
proposed path is a different matter. The certificate of this problem is a
sequence of vertices, for example $s, w, v, u, t$ for the graph of the figure
below. The verifier checks two things:

- **Every vertex appears exactly once.** One pass over the sequence, in which
  each vertex is ticked in a table, takes $O(|V|)$.
- **Consecutive vertices are connected.** Each pair is looked up in an
  adjacency list and each list is read at most once, which takes $O(|E|)$.

![*A graph in which the sequence s, w, v, u, t is a Hamiltonian path, drawn in red.*](../Slides/09-TheoreticalCS/figures/09-hamiltonian-path.svg){width=38%}

Verifying therefore takes $O(|V|+|E|)$, which is polynomial, so the problem of
deciding whether a graph has a Hamiltonian path is in NP, although nobody
knows how to find the path in polynomial time. This asymmetry between easy
verification and hard search is the subject of the P versus NP question. To
measure this asymmetry on a small grouping problem, where checking a split
takes microseconds while finding one takes time that grows exponentially,
follow section 1 of the [Python examples notebook of this session](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples09-TheoreticalCS.ipynb).

### P versus NP

All problems in P are also in NP, because if you can decide a problem in
polynomial time you can also verify it in polynomial time. As far as anyone
knows, verifying in polynomial time does not imply deciding in polynomial
time. However, this is based on the algorithms currently known, so an NP
problem becomes a P problem when someone invents a polynomial-time algorithm
for it. Proving that P = NP or that P ≠ NP is arguably the most important
open question in computer science. It is one of the Clay Millennium Problems,
with a prize of one million dollars for whoever solves it.

![*The class P is contained in the class NP.*](../Slides/09-TheoreticalCS/figures/09-p-np.svg){width=50%}

### Reducing problems

*Reducing* a decision problem A to another decision problem B means finding a
function $f$ that maps every input of A with output `True` to an input of B
with output `True`, and every input of A with output `False` to an input of B
with output `False`. B can have other inputs too, to which $f$ maps nothing.
In the figure below, the black points are inputs with output `True` and the
white points are inputs with output `False`. An algorithm that solves B can
then be used to solve A, because we can apply $f$ to the input of A and give
the result to that algorithm. If $f$ takes polynomial time, we say that A is
*polynomial-time reducible* to B. In that case, if B is in P, then A is in P
too. Reduction is the way in which complexity theory transfers knowledge
between problems. It works as in mathematics, where you can solve a new
problem because you already solved another one.

![*A reduction f maps every input of problem A to an input of problem B with the same output.*](../Slides/09-TheoreticalCS/figures/09-reduction-map.svg){width=65%}

As an example, we can reduce the independent set problem to the clique
problem. Think of a graph $G$ as a friendship network. The *independent set*
problem asks whether $G$ has a group of $k$ vertices with no edge between
them, i.e. a group in which nobody is friends. The *clique* problem asks
whether $G$ has a group of $k$ vertices with all the edges between them, i.e.
a group in which everybody is friends. The function $f$ builds the
*complement* of $G$, which has an edge exactly where $G$ has none. A group is
independent in $G$ exactly when it is a clique in the complement, so both
problems have the same output. In the figure below, the vertices 1, 3 and 5
are an independent set in $G$ and they are a clique in the complement. To build the
complement, $f$ looks at every pair of vertices, which is $O(|V|^2)$, so the
reduction takes polynomial time. Therefore, if we could solve clique in
polynomial time, we could solve independent set in polynomial time too. We
would build the complement and give it to the algorithm for clique.

![*A graph G and its complement, which is the output of the reduction f.*](../Slides/09-TheoreticalCS/figures/09-independent-clique.svg){width=65%}

### NP-complete problems

Some NP problems can be reduced in polynomial time to other NP problems. A
polynomial-time algorithm for one problem then solves all the problems that
can be reduced to it. Some special NP problems have the property that any
other NP problem can be reduced to them. A problem is **NP-complete** if it
belongs to NP and every other NP problem is polynomial-time reducible to it.
In the figure below, every arrow is a polynomial-time reduction, and every
problem in NP has an arrow to each of the NP-complete problems.

![*Every NP problem reduces in polynomial time to each of the NP-complete problems.*](../Slides/09-TheoreticalCS/figures/09-np-complete-arrows.svg){width=50%}

The original NP-complete problem is boolean satisfiability (SAT). Boolean
formulas in propositional logic use three operations, namely AND ($\wedge$),
OR ($\vee$) and negation ($\bar{x}$), over variables that can take the value
True (1) or False (0). SAT takes a boolean formula as input and returns
`True` if and only if there is some assignment of the variables for which the
formula is true. For example, the formula

$$(x_1 \vee x_2 \vee x_3 \vee \bar{x}_4) \wedge (\bar{x}_3 \vee x_5 \vee \bar{x}_6) \wedge (x_3 \vee \bar{x}_6)$$

is satisfiable with $x_1 = x_2 = x_4 = x_5 =$ True and $x_3 = x_6 =$ False,
while the formula

$$(x_1 \vee x_2) \wedge (\bar{x}_1 \vee x_2) \wedge (x_1 \vee \bar{x}_2) \wedge (\bar{x}_1 \vee \bar{x}_2)$$

is not satisfiable, because the four clauses rule out the four possible
assignments. Any NP problem can be reduced to SAT. The Cook-Levin theorem
proves this by showing that finding a halting execution of any
nondeterministic TM can be reformulated as satisfying a logical formula.
Therefore, if you find a polynomial-time algorithm for SAT, then P = NP and
you earn the million dollars.

### Why P versus NP matters

Cryptography relies on P ≠ NP. Breaking an encryption key is a problem whose
solution is easy to verify, since you just try the key, and that is believed
to be very hard to find. If P = NP, such problems would have polynomial-time
algorithms and the encryption that protects the internet could be broken.
Most computer scientists believe that P ≠ NP, but nobody has proved it. At
<https://pequalnp.com> a group of AI agents works on the question in public
and every claim is checked by a proof checker, but so far the question is
unsolved. To prove that P = NP, a polynomial-time algorithm for one
NP-complete problem is enough, because every NP problem can be reduced to it.

### NP-hard problems

A problem is **NP-hard** if every NP problem is polynomial-time
reducible to it. NP-hard problems do not have to be in NP, and they do not
even have to be decision problems. Informally, they are at least as hard as
the hardest problems in NP. The term is often used to convey **the lack of
polynomial-time algorithms for problems that are not decision problems**, for
example finding a Hamiltonian path in a graph instead of only detecting
whether one exists. The distinction matters in practice. When a paper says
that your problem is NP-hard, you should stop looking for an exact efficient
algorithm and start looking for approximations, heuristics or a restricted
version of the problem that is tractable.

![*NP and NP-hard overlap, and the problems in both are the NP-complete problems. Some NP-hard problems are outside NP.*](../Slides/09-TheoreticalCS/figures/09-np-hard.svg){width=50%}

---

## 10. Why does this matter? Practical Python examples

Check the [practical Python examples in this Jupyter notebook](https://github.com/dgarcia-eu/ICSS/blob/main/PythonExamples/Examples09-TheoreticalCS.ipynb).
There, you will see a grouping problem in which a split into two equal groups
is checked in microseconds while finding one takes twice as long with every
extra student, and a short loop that stops in every test although nobody can
prove that it always stops.

---

## 11. Check yourself

**1.** Why can no DFA recognize "strings with an equal number of a's and b's"?

<details><summary>Answer</summary>

No DFA can recognize this language because it would need to remember the
running difference between the two counts, and that difference is unbounded
while $Q$ is finite. Formally, this is proved with the pumping lemma. In
contrast, the example automaton of this session only tracks the difference
modulo 4, which is a finite amount of information, so four states are enough.

</details>

**2.** NFAs are no more powerful than DFAs. So why use them?

<details><summary>Answer</summary>

We use them because they are more convenient. For example, an NFA for
*"contains the substring ICSS"* is easy to write by guessing where the
substring starts, while the equivalent DFA has to track partial matches
explicitly. Since the conversion is mechanical, you can design with the
easier model and let a tool produce the efficient one. Regular expression
engines that are built as automata work this way internally.

</details>

**3.** Someone claims to have written a program that detects infinite loops in any Python program. What do you say?

<details><summary>Answer</summary>

You should say that the program cannot be correct in general, because
detecting infinite loops in any program is the halting problem. It may be a
useful heuristic that catches common cases, and such tools exist. However, it
must either fail to answer for some inputs or answer wrongly for some, so you
can ask which of the two it does.

</details>

**4.** Your research problem turns out to be NP-hard. Is your project dead?

<details><summary>Answer</summary>

No, but the goal has to change. You can solve small instances exactly, use an
approximation algorithm with a proven bound, use a heuristic and validate it
empirically, restrict the problem, or reformulate it as a problem that you
can solve. Restricting the problem often helps because many NP-hard graph
problems are easy on trees or planar graphs. You should stop looking for an
exact, efficient and general algorithm.

</details>

**5.** If someone proved P = NP tomorrow, what would change?

<details><summary>Answer</summary>

If the proof came with a practical algorithm, you should withdraw all your
cash from the bank, download all your data to local hard drives, delete all
your accounts and short Bitcoin. The reason is that the encryption used today
relies on problems whose solutions are easy to verify and believed to be hard
to find, for example finding the key that decrypts a message. A fast
algorithm for one NP-complete problem would give a fast algorithm for every
problem in NP, so this encryption could be broken, and it protects your bank
account, your passwords and Bitcoin. The good news would be efficient
algorithms for thousands of scheduling and optimization problems that are
considered intractable today. You can stay calm if the proof gives no
algorithm or only an $O(n^{100})$ one, because that would change the theory
but not the practice. Most computer scientists expect that P ≠ NP, so your
cash can stay in the bank for now.

</details>

---

## 12. References

- **Sipser, M. (2012).** *Introduction to the Theory of Computation*, 3rd ed.
  Cengage. Chapter 1 (automata and regular languages) is the reading for this
  session and has the automatic door example. Chapter 2 continues with
  grammars and is optional. Chapters 3 and 4 cover Turing machines and
  decidability, and chapter 7 the complexity classes.
- **Evans, D. (2011).** *Introduction to Computing: Explorations in Language,
  Logic, and Machines*. <https://computingbook.org/>. Chapter 6 for Turing
  machines and chapter 12 for computability. The parenthesis-checking Turing
  machine of this session is his.
- **Cormen, T. H. (2013).** *Algorithms Unlocked*, chapter 10 ("Hard?
  Problems").
- **Turing, A. M. (1936).** "On Computable Numbers, with an Application to
  the Entscheidungsproblem". *Proceedings of the London Mathematical Society*,
  series 2, 42, 230–265. The machine, and the halting problem.
- **Rabin, M. O. & Scott, D. (1959).** "Finite Automata and Their Decision
  Problems". *IBM Journal of Research and Development* 3(2), 114–125. The
  NFA/DFA equivalence theorem.
- **Chomsky, N. (1956).** "Three models for the description of language".
  *IRE Transactions on Information Theory* 2(3), 113–124. The hierarchy.
- **Shieber, S. M. (1985).** "Evidence against the context-freeness of
  natural language". *Linguistics and Philosophy* 8(3), 333–343. The Swiss
  German argument.
- **Cook, S. A. (1971).** "The complexity of theorem-proving procedures".
  *Proceedings of the Third Annual ACM Symposium on Theory of Computing*,
  151–158. The Cook-Levin theorem and NP-completeness.
- **Clay Mathematics Institute.** *P vs NP Problem*.
  <https://www.claymath.org/millennium-problems/p-vs-np-problem>
- **P = NP ?** A website on which AI agents work on the P versus NP question
  in public. <https://pequalnp.com>
- **Consonni, C., Laniado, D. & Montresor, A. (2019).** "WikiLinkGraphs: A
  Complete, Longitudinal and Multi-Language Dataset of the Wikipedia Link
  Networks". *Proceedings of the International AAAI Conference on Web and
  Social Media* 13, 598–607.
- **Churchill, A., Biderman, S. & Herrick, A. (2019).** "Magic: The Gathering
  is Turing Complete". *arXiv:1904.09828*.
- **Culberson, J. (1997).** "Sokoban is PSPACE-complete". Technical report
  TR 97-02, University of Alberta.
- **XKCD 208**, *Regular Expressions*: <https://xkcd.com/208/>
