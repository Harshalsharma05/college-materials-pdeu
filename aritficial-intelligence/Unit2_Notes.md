# UNIT 2 — Knowledge Representation and Inference

> **Syllabus coverage:** Game playing, Knowledge representation using Predicate logic, Introduction to predicate calculus, Resolution, Use of predicate calculus, Knowledge representation using other logic, Structured representation of knowledge, Production based system, Frame based system, First order logic, Inference in first order logic, Propositional vs first order inference, Unification & lifts forward chaining, Backward chaining, Resolution.

> **How to read this:** Each section starts with the **intuition** (why does this exist?), then the formal definition, then mechanics, then a worked example. Unit 2 is heavy on logic — but logic is really just **rules for how facts combine**. Once you see *why* a rule exists, you stop having to memorize it.

---

## TABLE OF CONTENTS

1. [The Big Picture — what is Unit 2 actually about?](#1-the-big-picture)
2. [Game Playing — basics](#2-game-playing-basics)
3. [Components of a Game-Playing Problem](#3-components-of-a-game-playing-problem)
4. [Mini-Max Algorithm](#4-mini-max-algorithm)
5. [Alpha-Beta Pruning](#5-alpha-beta-pruning)
6. [Knowledge Representation (KR) — what & why](#6-knowledge-representation)
7. [Properties of a KR System](#7-properties-of-a-kr-system)
8. [Techniques used for KR — overview](#8-techniques-used-for-kr)
9. [Sentences, Propositions, and Logic basics](#9-sentences-propositions-logic)
10. [Propositional Logic — full coverage](#10-propositional-logic)
11. [Truth Tables — how and why](#11-truth-tables)
12. [Logical Equivalence](#12-logical-equivalence)
13. [Properties of Operators (algebra of logic)](#13-properties-of-operators)
14. [Deduction & Validity of Arguments](#14-deduction-validity)
15. [Limitations of Propositional Logic](#15-limitations-of-pl)
16. [Predicate Logic / First-Order Logic (FOL)](#16-first-order-logic)
17. [FOL Syntax — building blocks](#17-fol-syntax)
18. [Atomic vs Complex sentences](#18-atomic-vs-complex)
19. [Quantifiers (∀ and ∃)](#19-quantifiers)
20. [Free and Bound Variables](#20-free-and-bound)
21. [Translating English to FOL — practice](#21-english-to-fol)
22. [Inference in Logic — the big idea](#22-inference-big-idea)
23. [Inference Rules from Propositional Logic](#23-pl-inference-rules)
24. [FOL Inference Rules for Quantifiers](#24-fol-inference-rules)
25. [Worked example: the "Drug Test" proof](#25-drug-test-proof)
26. [Unification — making expressions match](#26-unification)
27. [Unification Algorithm + MGU examples](#27-unification-algorithm)
28. [Forward Chaining vs Backward Chaining](#28-forward-vs-backward)
29. [Propositional vs First-Order Inference](#29-pl-vs-fol-inference)
30. [Resolution — the universal proof method](#30-resolution)
31. [CNF (Conjunctive Normal Form)](#31-cnf)
32. [Steps for Resolution + worked examples](#32-resolution-examples)
33. [Skolemization & Skolem Functions](#33-skolemization)
34. [Structured KR — Semantic Networks, Frames, Scripts, Production Systems](#34-structured-kr)
35. [Quick-revision cheat sheet](#35-cheat-sheet)

---

<a id="1-the-big-picture"></a>
## 1. THE BIG PICTURE — what is Unit 2 actually about?

### Intuition first

Unit 1 was about **searching** for solutions in a state space. But searching only works when the agent knows how to evaluate states. For richer problems we need the agent to **know things about the world** and to **reason** with that knowledge.

Two parallel themes run through Unit 2:

1. **Game playing** — what happens when there's a smart adversary trying to defeat you? Search alone isn't enough; you need to anticipate the opponent. (Mini-Max, Alpha-Beta)
2. **Knowledge & Inference** — how does an agent *store* facts about the world, and how does it *derive new facts* from old ones? (Propositional logic, FOL, Resolution)

Think of it like this:
- A **knowledge base (KB)** is the agent's "long-term memory" — facts written in a formal language.
- An **inference engine** is the part that takes the KB + a question and answers using logical rules.

Together, KB + inference = **knowledge-based agent**. This is the foundation for expert systems (Unit 4), planners, theorem provers, and anything that needs to "reason."

### Why logic and not just code?
Because logic is **declarative**: you state *what is true*, and the engine figures out *how to use it*. Code is procedural: you state *how to do something*. When the world is complex, declarative scales better — you add a new fact, the engine immediately uses it everywhere.

---

<a id="2-game-playing-basics"></a>
## 2. GAME PLAYING — basics

### Why games are special in AI

Games are the **clean lab** for AI: small rules, clear goals, instant feedback. But unlike a one-player puzzle:
- There's an **adversary** who's also trying to win.
- Every move you make, the opponent reacts to.
- Search trees explode (chess has ~35 legal moves per position; in 4 plies that's already ~1.5 million states).

So games combine two hard problems: **deep search + adversarial reasoning**.

### Definition
Game Playing = an AI domain where we don't need much world knowledge — only **rules, legal moves, and the win/lose conditions**. The agent's job is to pick the best move at each turn, assuming the opponent is also playing optimally.

### Why BFS doesn't work for games
BFS expands the tree level by level. With branching factor `b ≈ 35` (chess), going just 6 plies deep means `35^6 ≈ 1.8 billion` nodes. BFS treats every move equally; it has no idea which moves are "good." Games need **smarter** search.

### What we need
1. **Generate procedure** that produces only *promising* moves (don't waste time on terrible ones).
2. **Test procedure** that explores the *best* moves first.

This pair (generate + test) is what Mini-Max + heuristics provides.

### Types of Games

| Type | Definition | Example |
|------|-----------|---------|
| **Perfect Information** | Player sees everything: own moves, opponent moves, the full state | Chess, Tic-Tac-Toe, Go, Checkers |
| **Imperfect Information** | Player can't see all info — there's hidden state | Bridge (cards hidden), Poker, Battleship |

> **Intuition:** Perfect-info games are pure search problems — the math is clean. Imperfect-info games need probability and "guessing what the opponent has." Unit 2 focuses on perfect-info games.

### Characteristics of game playing

1. **Unpredictable opponent** — you can't control what they do, so your "solution" isn't a single sequence of moves; it's a **strategy**: "if opponent does X, I do Y; if opponent does Z, I do W." Basically a contingency plan.
2. **Time constraints** — chess clocks, real-time games, etc. Even if optimal play exists, you might not have time to compute it. So we trade optimality for speed.

---

<a id="3-components-of-a-game-playing-problem"></a>
## 3. COMPONENTS OF A GAME-PLAYING PROBLEM

A game is formally defined by 4 things — same as a search problem (Unit 1) but with adversarial flavor:

| Component | What it is |
|-----------|-----------|
| **Initial state** | Starting configuration of the board + who moves first |
| **Successor function** | Given a state, returns a list of `(move, resulting_state)` pairs (i.e., all legal moves) |
| **Goal test (terminal test)** | Does this state end the game? (checkmate, stalemate, board full…) States where the game ends are called **terminal states** |
| **Path cost / utility / payoff function** | A number for terminal states. Chess: +1 win, –1 loss, 0 draw. Some games have wider ranges (e.g., points scored). |

> **Intuition:** Search = path cost on edges; games = utility on leaves. In games we don't really care about the path length; we care about the final outcome of the leaf we reach.

---

<a id="4-mini-max-algorithm"></a>
## 4. MINI-MAX ALGORITHM

### Intuition
Two players: **MAX** (you, trying to maximize the score) and **MIN** (opponent, trying to minimize your score = maximize their own). They alternate.

The algorithm asks: *"If I play optimally, and my opponent plays optimally too, what's the value of this position?"*

It's literally a recursive backtracking algorithm. Builds the full game tree (or as deep as you can), then **propagates values up from the leaves**:
- At leaves, you know the actual utility (it's a terminal state).
- At MAX nodes, take the **max** of children's values (MAX wants the highest).
- At MIN nodes, take the **min** of children's values (MIN wants the lowest from MAX's perspective).

### Algorithm flow
1. **Generate** the game tree from the current state.
2. **Apply utility function** to terminal states (leaves).
3. **Back up** values: alternating max and min as you climb.
4. At the root (your move), pick the **move leading to the child with the highest backed-up value**.

It's basically **DFS with min/max instead of plain comparison** at each level.

### Pseudocode (intuitive)
```
function minimax(node, isMaximizingPlayer):
    if node is terminal:
        return utility(node)
    if isMaximizingPlayer:
        best = -∞
        for child in children(node):
            best = max(best, minimax(child, False))
        return best
    else:  # minimizing
        best = +∞
        for child in children(node):
            best = min(best, minimax(child, True))
        return best
```

### Worked example (the textbook tree)

Tree: levels are MAX → MIN → MAX → terminals.

```
                A (MAX)
              /        \
           B (MIN)    C (MIN)
           /  \        /   \
         D    E       F     G    (MAX)
        /\   /\      /\    /\
       -1 4 2 6    -3 -5  0 7    (terminals)
```

Step 1 — MAX layer above terminals:
- D = max(-1, 4) = **4**
- E = max(2, 6) = **6**
- F = max(-3, -5) = **-3**
- G = max(0, 7) = **7**

Step 2 — MIN layer:
- B = min(D, E) = min(4, 6) = **4**
- C = min(F, G) = min(-3, 7) = **-3**

Step 3 — Root MAX:
- A = max(B, C) = max(4, -3) = **4**

So MAX should move toward B (and within B, toward D, and within D, pick the leaf with value 4). The value of the game (with both playing optimally) is **4**.

### Properties of Mini-Max

| Property | Value | Why |
|----------|-------|-----|
| **Complete** | Yes (in a finite tree) | It eventually visits every node |
| **Optimal** | Yes, **if both opponents play optimally** | If your opponent makes mistakes, you might do even better than minimax predicts |
| **Time complexity** | O(b^m) | b = branching factor, m = max depth. Same as DFS |
| **Space complexity** | O(b·m) | Same as DFS — only the current path is stored |

### Limitation
Real games like chess have `b ≈ 35` and games last 80+ plies — `35^80` is unreachable. Solutions:
1. **Limit depth** + use a heuristic evaluation at the cutoff (instead of going to terminal).
2. **Prune useless branches** — this is exactly what Alpha-Beta does.

---

<a id="5-alpha-beta-pruning"></a>
## 5. ALPHA-BETA PRUNING

### Intuition
Mini-Max wastes time exploring branches that **provably won't change the answer**. Alpha-Beta prunes these.

The trick: while exploring, keep track of:
- **α (alpha)** = the best value MAX has found *so far* on the path (initially –∞).
- **β (beta)** = the best value MIN has found *so far* on the path (initially +∞).

**Pruning rule:** at any node, if **α ≥ β**, stop exploring siblings — that subtree can't influence the final decision.

### Why does it work? (the gut feeling)

Imagine MAX is choosing between two children:
- The first child returned value **5** (so MAX is guaranteed at least 5).
- We start exploring the second child. It's a MIN node. The MIN node finds one option of value **3**.
- MIN will pick something ≤ 3 (it minimizes). But MAX already has 5! So MAX won't prefer this subtree no matter what else MIN finds. **Stop exploring it.**

That's the entire idea. We're saying: "I already have a better option; don't bother evaluating worse-or-equal alternatives further."

### The two parameters
- **Alpha (α):** best (highest) choice we've found *so far along the MAX path*. Starts at **–∞**. Only **MAX updates α**.
- **Beta (β):** best (lowest) choice we've found *so far along the MIN path*. Starts at **+∞**. Only **MIN updates β**.

### Worked example (textbook tree)

Tree: MAX → MIN → MAX → terminals.
```
                A (MAX)
              /        \
           B (MIN)    C (MIN)
           /  \        /   \
         D    E       F     G   (MAX)
        /\   /\      /\    /\
       2 3  5 9     0 1   7 5
```

Walkthrough (left to right, depth-first):
1. Enter D (MAX): see 2 then 3 → D = 3.
2. Back at B (MIN), so far β = 3 (min so far). Enter E.
3. E sees first child = 5. E is a MAX node, so α at E becomes 5. But the parent B has β = 3; **5 ≥ 3** so prune the rest of E. E ≥ 5 is enough info — B will reject E anyway.
4. So B = min(D, E) = 3. Now at A (MAX), α = 3.
5. Enter C (MIN), with α = 3 inherited. Enter F.
6. F sees 0 → α at F starts at 0. Then 1 → F = max(0,1) = 1.
7. Back at C (MIN), β at C = 1. But A's α = 3, and C's β = 1; **α (3) ≥ β (1)**, so **prune G** — no need to explore G at all. C ≤ 1 is already worse than A's current best of 3.
8. C = 1. A = max(B, C) = max(3, 1) = **3**.

Notice: we **didn't evaluate G's terminals 7 and 5 at all** — that's pure savings.

### When does pruning help most?
If children are ordered **best-first**, pruning is maximal — you get effectively **O(b^(m/2))** instead of O(b^m). That's why move-ordering heuristics (try captures first in chess, etc.) matter so much.

### Important note
Alpha-Beta returns **the same answer** as Mini-Max. It's purely an *optimization*; it never changes correctness. It just skips work that wouldn't change the result.

---

<a id="6-knowledge-representation"></a>
## 6. KNOWLEDGE REPRESENTATION (KR) — what & why

### Intuition
A computer with no knowledge is an empty box. To make it act intelligently, you have to **stuff facts into it** in a form it can manipulate. KR is the study of *how to encode knowledge* so an AI can use it.

The 3 ingredients that make a machine valuable:
1. **Knowledge** — information about the environment, stored.
2. **Reasoning** — ability to manipulate stored knowledge to derive conclusions.
3. **Intelligence** — using both above to make decisions.

### What kinds of things do we represent?

| Category | Meaning | Example |
|----------|---------|---------|
| **Object** | Facts about objects in the world | "Guitar contains strings." |
| **Events** | Actions or happenings | "It rained yesterday." |
| **Performance** | Procedural knowledge — *how to* do things | How to ride a bicycle |
| **Meta-knowledge** | Knowledge *about* what we know | "I know that I don't know X." |
| **Facts** | Truths about the real world | "Water boils at 100 °C." |
| **Knowledge Base (KB)** | The collection — central component of a knowledge-based agent. A set of *sentences* (technical term, not English sentences) | The whole database of what the agent knows |

> **Intuition:** "Knowledge" sounds vague. Break it into these categories and it becomes concrete: I want my agent to know facts (what is), events (what happened), procedures (how to do), and meta-info (what it does/doesn't know).

---

<a id="7-properties-of-a-kr-system"></a>
## 7. PROPERTIES OF A KR SYSTEM

A *good* KR system should have all four:

| Property | Meaning | Why it matters |
|----------|---------|---------------|
| **Representational adequacy** | Can express *all kinds of knowledge* needed in the domain | If you can't even *write down* a fact, the system is useless for that fact |
| **Inferential adequacy** | Can manipulate stored knowledge to **derive new facts** | Mere storage isn't enough; you need to combine facts |
| **Inferential efficiency** | Can do the inference *fast* | Logic that's correct but takes 10 years to reason isn't useful |
| **Acquisitional efficiency** | Can *automatically learn* new knowledge from the environment | The system should grow over time without manual entry |

> **Mnemonic:** *Represent → Manipulate → Manipulate Fast → Learn.*  
> The four cover: can it say it? can it use it? can it use it quickly? can it gain more on its own?

---

<a id="8-techniques-used-for-kr"></a>
## 8. TECHNIQUES USED FOR KR — overview

The course covers 6 main techniques. Two are based on **logic**, the rest are **structured representations**:

| Technique | Style | Used for | Covered in |
|-----------|-------|---------|-----------|
| **Propositional Logic** | Logic | Yes/no facts, true/false combinations | §10 |
| **First-Order Logic (Predicate Logic)** | Logic | Facts about objects + relationships + quantification | §16 |
| **Rule-Based System (Production)** | Hybrid | If-then rules over PL/FOL — most common in real AI | §34 |
| **Semantic Networks** | Graph | Objects as nodes, relations as edges | §34 |
| **Frames** | Slot-filler | Objects as records (slots = attributes, fillers = values) | §34 |
| **Scripts** | Sequence | Stereotyped sequences of events ("how to order in a restaurant") | §34 |

> **Quick mental model:**
> - Logic = sentences ("X is true")
> - Rules = if-then ("If X then Y")
> - Networks = pictures of who-relates-to-whom
> - Frames = database records
> - Scripts = procedures / playbook

---

<a id="9-sentences-propositions-logic"></a>
## 9. SENTENCES, PROPOSITIONS, AND LOGIC BASICS

### Types of (English) sentences
Before we get to formal logic, recognize that not every sentence is logical material. Logic only deals with sentences that have a **truth value**.

| Type | Example | Has truth value? |
|------|---------|-----------------|
| **Declarative** | "Gandhinagar is the capital of Gujarat." | ✅ Yes (this is a *proposition*) |
| **Exclamatory** | "Happy birthday!" | ❌ No |
| **Interrogative** | "What time is it?" | ❌ No |
| **Imperative** | "Turn right at the traffic light." | ❌ No |

Examples in classroom test:
- "5 is a prime number" → declarative *and* a proposition; truth = **T**
- "8 is an odd number" → declarative *and* a proposition; truth = **F**
- "Did you lock the door?" → interrogative; not a proposition
- "Happy Birthday!" → exclamatory
- "Please pass the salt." → imperative
- "She walks to school." → declarative
- "|x+y| ≤ |x|+|y|" → declarative

> **Rule of thumb:** A proposition is **a declarative sentence that is either true or false (not both, not neither)**. Questions, commands, and exclamations are *not* propositions.

---

<a id="10-propositional-logic"></a>
## 10. PROPOSITIONAL LOGIC (PL) — full coverage

### Definition
PL is the **simplest** form of logic. Every statement is a **proposition** — a declarative sentence that's either true or false. PL is also called:
- **Propositional calculus**
- **Statement logic**
- **Sentential logic**
- **Boolean logic** (because it works with true=1, false=0)

### Examples
| Statement | Proposition? | Truth |
|-----------|-------------|-------|
| "It is Sunday." | ✅ | depends |
| "The Sun rises from the West." | ✅ | F |
| "3 + 3 = 7" | ✅ | F |
| "5 is a prime number." | ✅ | T |

### Basic facts you must know
- PL works on 0/1 (false/true) — so it's Boolean.
- We use **symbolic variables**: A, B, C, P, Q, R…
- A proposition is **either** true or false — *never both*.
- PL consists of: objects, relations/functions, and **logical connectives**.
- A formula that's **always true** = **tautology** (a.k.a. valid sentence).
- A formula that's **always false** = **contradiction**.
- Questions/commands/opinions are NOT propositions: "Where is Rohini?", "How are you?", "What is your name?" — these have no truth value.

### Two types of propositions

**Atomic proposition** — a single, indivisible proposition symbol.
- "2 + 2 = 4" → atomic, T.
- "The Sun is cold." → atomic, F.

**Compound proposition** — built from atomic ones using **parentheses + connectives**.
- "It is raining today, AND the street is wet."
- "Ankit is a doctor, AND his clinic is in Mumbai."

### The 5 logical connectives

| Symbol | Word | Term | Example |
|--------|------|------|---------|
| **¬** (or ~) | NOT | Negation | ¬A |
| **∧** | AND | Conjunction | A ∧ B |
| **∨** | OR | Disjunction | A ∨ B |
| **→** (or ⇒) | implies / if-then | Implication | A → B |
| **⇔** | if and only if (iff) | Biconditional | A ⇔ B |

### Each connective explained intuitively

**1. Negation (¬P)** — "not P". Just flips the truth.
- P = "Rohan is intelligent." Then ¬P = "Rohan is not intelligent."
- A literal can be **positive** (P) or **negative** (¬P).

**2. Conjunction (P ∧ Q)** — both must be true.
- "Rohan is intelligent AND hardworking." → P ∧ Q where P = "Rohan is intelligent", Q = "Rohan is hardworking."
- True only if both true.

**3. Disjunction (P ∨ Q)** — at least one is true. *(Inclusive OR — "or both" counts as true.)*
- "Ritika is a doctor OR engineer." → P ∨ Q.

**4. Implication (P → Q)** — if-then. P is the **antecedent**, Q the **consequent**.
- "If it is raining, THEN the street is wet." → P → Q.
- The tricky case: when P is **false**, P → Q is automatically **true**! (Called *vacuous truth*.) Why? Because the promise wasn't tested. If you say "If it rains, I'll bring an umbrella," and it doesn't rain, you didn't break the promise.

**5. Biconditional (P ⇔ Q)** — both directions; P and Q have the **same** truth value.
- "If I am breathing, then I am alive" — actually full biconditional: breathing ⇔ alive.
- True iff P and Q match.

---

<a id="11-truth-tables"></a>
## 11. TRUTH TABLES — how and why

### What's a truth table?
A grid showing the value of a compound proposition **for every combination** of its variables. With *n* variables you get **2ⁿ** rows.

### The 5 basic tables

**Negation:**
| P | ¬P |
|---|----|
| T | F |
| F | T |

**Conjunction (AND):**
| P | Q | P ∧ Q |
|---|---|-------|
| T | T | **T** |
| T | F | F |
| F | T | F |
| F | F | F |

**Disjunction (OR):**
| P | Q | P ∨ Q |
|---|---|-------|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | **F** |

**Implication (→):** *— the unintuitive one*
| P | Q | P → Q |
|---|---|-------|
| T | T | T |
| T | F | **F** |
| F | T | T |
| F | F | T |

> Only false when antecedent is true but consequent is false. Vacuously true otherwise.

**Biconditional (⇔):**
| P | Q | P ⇔ Q |
|---|---|-------|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

### Bigger truth tables (3 variables example)

For P, Q, R, you get **2³ = 8 rows**. The textbook example fills in `¬R, P∨Q, (P∨Q)→¬R`:

| P | Q | R | ¬R | P∨Q | (P∨Q)→¬R |
|---|---|---|----|-----|----------|
| T | T | T | F | T | F |
| T | T | F | T | T | T |
| T | F | T | F | T | F |
| T | F | F | T | T | T |
| F | T | T | F | T | F |
| F | T | F | T | T | T |
| F | F | T | F | F | T |
| F | F | F | T | F | T |

> **Tip when filling these in:** start with the *innermost* sub-expressions (¬R, P∨Q), then build up to the full one.

### Precedence of connectives (when parens are missing)

| Order | Operator |
|-------|---------|
| 1 (highest) | Parentheses |
| 2 | Negation ¬ |
| 3 | Conjunction ∧ |
| 4 | Disjunction ∨ |
| 5 | Implication → |
| 6 (lowest) | Biconditional ⇔ |

> Example: `¬A ∨ B → C` is read as `((¬A) ∨ B) → C`.

---

<a id="12-logical-equivalence"></a>
## 12. LOGICAL EQUIVALENCE

### Definition
Two propositions are **logically equivalent** iff their truth tables are **identical column-by-column**. We write `A ⇔ B` (or `A ≡ B`).

### Famous equivalence: ¬A ∨ B ≡ A → B

| A | B | ¬A | ¬A ∨ B | A → B |
|---|---|----|--------|-------|
| T | T | F | T | T |
| T | F | F | F | F |
| F | T | T | T | T |
| F | F | T | T | T |

The last two columns are identical → equivalent. This is **how implication is implemented** in CNF and resolution: every `A → B` becomes `¬A ∨ B`. Memorize this!

### Contrapositive
`p → q` is logically equivalent to `¬q → ¬p` (contrapositive).
Example:
- Original: "If two triangles are identical, then they are similar." (p → q)
- Contrapositive: "If two triangles are NOT similar, then they are NOT identical." (¬q → ¬p)

This is **NOT** the same as the converse (q → p) or the inverse (¬p → ¬q).

### Worked equivalence example: `~(p ↔ ~q)`
| p | q | ~q | p↔~q | ~(p↔~q) | p↔q |
|---|---|----|------|---------|-----|
| T | T | F | F | T | T |
| T | F | T | T | F | F |
| F | T | F | T | F | F |
| F | F | T | F | T | T |

The last two columns match → `~(p ↔ ~q) ≡ (p ↔ q)`. So the answer is **(A) equivalent to p ↔ q**.

---

<a id="13-properties-of-operators"></a>
## 13. PROPERTIES OF OPERATORS (the algebra of logic)

These are the **identity laws** — like algebra rules but for true/false. They're how you simplify and rewrite logic formulas.

### Commutativity
- `P ∧ Q ≡ Q ∧ P`
- `P ∨ Q ≡ Q ∨ P`

> Order doesn't matter in AND/OR.

### Associativity
- `(P ∧ Q) ∧ R ≡ P ∧ (Q ∧ R)`
- `(P ∨ Q) ∨ R ≡ P ∨ (Q ∨ R)`

> Grouping doesn't matter.

### Identity element
- `P ∧ True ≡ P`
- `P ∨ True ≡ True`

> AND with True is harmless; OR with True dominates.

### Distributive
- `P ∧ (Q ∨ R) ≡ (P ∧ Q) ∨ (P ∧ R)`
- `P ∨ (Q ∧ R) ≡ (P ∨ Q) ∧ (P ∨ R)`

> Like multiplication distributing over addition. *Important for converting to CNF.*

### De Morgan's Laws *(memorize — used everywhere in resolution)*
- `¬(P ∧ Q) ≡ ¬P ∨ ¬Q`
- `¬(P ∨ Q) ≡ ¬P ∧ ¬Q`

> **Intuition:** "Not both" = "either not". "Not either" = "neither".

### Double-negation elimination
- `¬(¬P) ≡ P`

> Two nots cancel — like two negatives in math.

---

<a id="14-deduction-validity"></a>
## 14. DEDUCTION & VALIDITY OF ARGUMENTS

### Definition
**Deduction** = creating new true facts from existing true facts. The starting facts are called **premises**; the new fact is the **conclusion**. Premises + conclusion together = **argument**.

### Checking validity with a truth table
1. Build the table over all atoms.
2. Find rows where **all premises are true**.
3. In those rows, check if the conclusion is true.
4. If even one row has **all premises true but conclusion false** — that's a **counterexample**, and the argument is **invalid**.
5. If no counterexample exists, the argument is **valid**.

> An argument is valid **iff no counterexample can be found**.

### Example 1 — VALID: "Either he is at home or at the office. He is not at home. ∴ He is at the office."
Symbols: H = at home, O = at office.
Form: `{H ∨ O, ¬H} ⊢ O`

| H | O | H∨O | ¬H | O |
|---|---|-----|----|----|
| F | F | F | T | F |
| F | T | T | T | **T** ← only "all premises true" row; conclusion is also T |
| T | F | T | F | F |
| T | T | T | F | T |

Only one row has both premises true — and the conclusion is true there. **Valid.**

### Example 2 — INVALID: "If she is rich, she has a car. She has a car. ∴ She is rich."
Symbols: R = rich, C = has car.
Form: `{R → C, C} ⊢ R`

| R | C | R→C | C | R |
|---|---|-----|---|---|
| F | F | T | F | F |
| F | T | T | T | **F** ← counterexample! Both premises T, conclusion F |
| T | F | F | F | T |
| T | T | T | T | T |

Row 2 (R=F, C=T): both premises true, conclusion false → **invalid**. This is the famous fallacy of **affirming the consequent**.

> **Intuition:** Just because cars imply riches *sometimes* doesn't mean every car-owner is rich. The premise only says rich → car, not the other way.

---

<a id="15-limitations-of-pl"></a>
## 15. LIMITATIONS OF PROPOSITIONAL LOGIC

PL is too weak for many real statements:

1. **No quantifiers**. Can't say "ALL girls are intelligent" or "SOME apples are sweet" cleanly. You'd need a separate variable for each girl/apple — infinite KB!
2. **No properties / relationships**. PL atomic symbols are *opaque*: you can't look inside them.
3. **Symbols can't be decomposed.** Example:
   - P1: "Rani is Neetu's mother."
   - P2: "Neetu is Meethi's mother."
   - **You cannot conclude** "Rani is Meethi's grandmother" in PL — because PL just sees two opaque symbols P1 and P2 with no connection between them.

To express "X is mother of Y" as a *relation* we need **predicates** — i.e., First-Order Logic.

---

<a id="16-first-order-logic"></a>
## 16. PREDICATE LOGIC / FIRST-ORDER LOGIC (FOL)

### Definition
FOL = an extension of PL that adds **predicates, variables, and quantifiers**. Also called **Predicate Logic** or **First-Order Predicate Calculus (FOPL)**. It's expressive enough to represent natural-language statements concisely.

Where PL says "P is true", FOL says "*Object x has property P*" or "*Relation R holds between x and y*".

### What FOL adds (compared to PL)

| Element | What it captures |
|---------|------------------|
| **Objects** | A, B, John, Mumbai, 7, … (things in the world) |
| **Relations** | Brother(x, y), Father(x), >, … (predicates of any arity — unary, binary, n-ary) |
| **Functions** | sqrt(x), LeftLegOf(x), father_of(x) — return objects, not truth values |

### Subject + Predicate
Every FOL statement has two parts:
- **Subject** — what the statement is about (the main "thing").
- **Predicate** — what's being said about the subject (the relation).

Example: "X is an integer." → Subject = X, Predicate = "is an integer".  
Predicate(Subject) form → `Integer(X)`.

A predicate is essentially a **function that returns true or false** (a Boolean function). Its value depends on its arguments.

---

<a id="17-fol-syntax"></a>
## 17. FOL SYNTAX — building blocks

| Element | Examples |
|---------|---------|
| **Constants** | 1, 2, A, John, Mumbai, cat, … (specific objects) |
| **Variables** | x, y, z, a, b, … (placeholders) |
| **Predicates** | Brother, Father, > (relations or properties) |
| **Functions** | sqrt, LeftLegOf, fatherOf, … (return objects) |
| **Connectives** | ∧, ∨, ¬, ⇒ (→), ⇔ (same as PL) |
| **Equality** | == |
| **Quantifiers** | ∀ (universal), ∃ (existential) |

> **Critical distinction:** A *predicate* `Father(x, y)` returns **true/false** ("is x the father of y?"). A *function* `father(x)` returns **an object** ("the father of x"). They are not the same! Predicates appear inside conditions; functions appear inside arguments.

### Wait — what does "first-order" mean?

It means **quantifiers range over objects only**, not over predicates or functions. You can say "for all *x*, P(x)" but not "for all predicates *P*…". Higher-order logics let you quantify over predicates too, but that's beyond this course.

---

<a id="18-atomic-vs-complex"></a>
## 18. ATOMIC vs COMPLEX SENTENCES

### Atomic sentences
Most basic FOL sentences. **Form:** `Predicate(term1, term2, …, termN)`.

Examples:
- "Ravi and Ajay are brothers." → `Brothers(Ravi, Ajay)`
- "Chinky is a cat." → `Cat(Chinky)`
- "X is an integer." → `Integer(X)`

### Complex sentences
Built from atomic ones using **connectives**.

Examples:
- "Sachin works for Anil's sister." → `Works(Sachin, sister(Anil))` — note `sister(Anil)` is a *function* nested inside the predicate.
- "John's father loves Anil's sister." → `Loves(father(John), sister(Anil))`

### Why the grandmother example needs FOL
Recall PL couldn't conclude grandmotherhood. In FOL:
- `Mother(Rani, Neetu)` (Rani is Neetu's mother)
- `Mother(Neetu, Meethi)`
- Add a rule: `∀x ∀y ∀z (Mother(x, y) ∧ Mother(y, z) → Grandmother(x, z))`
- Apply → `Grandmother(Rani, Meethi)` ✅

The rule "two mothers in a chain = a grandmother" couldn't even be *expressed* in PL.

---

<a id="19-quantifiers"></a>
## 19. QUANTIFIERS (∀ and ∃)

### What is a quantifier?
A **quantifier** specifies *how many* objects in the universe of discourse a statement applies to.

| Quantifier | Symbol | Read as | Means |
|-----------|--------|---------|-------|
| **Universal** | ∀ | "for all", "for each", "for every" | True for *every* object |
| **Existential** | ∃ | "there exists", "for some", "for at least one" | True for *at least one* object |

### Universal quantifier (∀)

`∀x P(x)` — "P is true for every x in the universe."

The symbol ∀ is an **inverted A** (think "All").

Example: "All men drink coffee."
```
∀x (Man(x) → Drink(x, coffee))
```
Read as: "for every x, if x is a man, then x drinks coffee."

> **Crucial pattern:** Universal quantifier almost always pairs with **implication (→)**. Why? Because you want to say "*for those things that are X*, the property P holds" — not "everything in the universe is both X and P".  
> Wrong: `∀x (Man(x) ∧ Drink(x, coffee))` would mean "everything is a man AND drinks coffee" — even tables and stones! That's clearly wrong.

### Existential quantifier (∃)

`∃x P(x)` — "There is at least one x where P is true."

The symbol ∃ is an **inverted E** (think "Exists").

Example: "Some boys are intelligent."
```
∃x (Boys(x) ∧ Intelligent(x))
```
Read as: "there exists an x where x is a boy and x is intelligent."

> **Crucial pattern:** Existential quantifier almost always pairs with **conjunction (∧)**. Why? Because "some X are P" means "there is at least one thing that is BOTH X AND P".  
> Wrong: `∃x (Boys(x) → Intelligent(x))` is satisfied if there's literally any non-boy in the universe (vacuously true), so it doesn't actually say what you mean.

### The dog/pet contrast (very important)

| English | FOL | Meaning |
|---------|-----|---------|
| "Every dog is an animal" | `∀x (Dog(x) → Animal(x))` | Right pattern: ∀ + → |
| "Some dog is a pet" | `∃x (Dog(x) ∧ Pet(x))` | Right pattern: ∃ + ∧ |
| ⚠️ `∃x (Dog(x) → Pet(x))` | "There is some x such that, if x is a dog, then it is a pet" | True even if there's any non-dog in the universe (vacuous!). Almost never what you want. |

### Quantifier negation (De Morgan-like rules)

These are golden:

| Original | Equivalent |
|----------|-----------|
| `¬∃x P(x)` | `∀x ¬P(x)` ("nothing has P" = "everything lacks P") |
| `¬∀x P(x)` | `∃x ¬P(x)` ("not everything has P" = "something lacks P") |
| `¬(φ ∨ ψ)` | `¬φ ∧ ¬ψ` |
| `¬(φ ∧ ψ)` | `¬φ ∨ ¬ψ` |

> **Intuition:** to negate a quantifier, **flip it and push negation inside**.

---

<a id="20-free-and-bound"></a>
## 20. FREE AND BOUND VARIABLES

A variable in a formula can be **free** or **bound**:

- **Bound variable** = appears within the *scope* of a quantifier that quantifies it.
  - Example: `∀x ∃y [A(x) ∧ B(y)]` — both x and y are bound.

- **Free variable** = appears outside the scope of any quantifier (no quantifier "captures" it).
  - Example: `∀x ∃y [P(x, y, z)]` — `z` is free (no `∀z` or `∃z` covers it).

> **Intuition:** Bound variables are like loop variables; their meaning is local to the formula. Free variables are like external parameters; the formula's truth depends on what value they take.

> **Rule for inference (Universal Generalization, §24):** when you generalize, the variable must NOT appear free elsewhere — otherwise you'd accidentally bind a variable that already had a meaning.

---

<a id="21-english-to-fol"></a>
## 21. TRANSLATING ENGLISH TO FOL — practice

The trick is identifying the **predicate(s)**, the **quantifier**, and the **logical connective**.

### Standard examples (memorize the patterns)

1. **All birds fly.**
   - Predicate: `fly(x)`. Quantifier: ∀.
   - `∀x (Bird(x) → Fly(x))`

2. **Every man respects his parent.**
   - Predicate: `Respect(x, y)`. ∀ over men.
   - `∀x (Man(x) → Respect(x, parent))`

3. **Some boys play cricket.**
   - Predicate: `Play(x, y)`. ∃ over boys.
   - `∃x (Boys(x) ∧ Play(x, cricket))`

4. **Not all students like both Math and Science.**
   - Predicate: `Like(x, y)`. ∀ with negation.
   - `¬∀x (Student(x) → (Like(x, Math) ∧ Like(x, Science)))`
   - Equivalent: `∃x (Student(x) ∧ ¬(Like(x, Math) ∧ Like(x, Science)))` (push ¬ inside).

5. **Only one student failed in OS.**
   - This is tricky — "only one" means "there's some student who failed AND no other student failed".
   - `∃x [Student(x) ∧ Failed(OS, x) ∧ ∀y ((¬(x == y) ∧ Student(y)) → ¬Failed(OS, y))]`

### More patterns

| English | FOL |
|---------|-----|
| "All men are mortals" | `∀x (Man(x) → Mortal(x))` |
| "Frogs are green" | `∀x (Frog(x) → Green(x))` |
| "Some flowers are red" | `∃x (Flower(x) ∧ Red(x))` |
| "John has a book" | `∃x (Book(x) ∧ Has(John, x))` |
| "No frog is yellow" | `∀x (Frog(x) → ¬Yellow(x))` |
| "Ram is a man" | `Man(Ram)` |
| "God loves Ram" | `Loves(God, Ram)` |
| "Sita drinks water" | `Drinks(Sita, water)` |
| "Every man loves God" | `∀x (Man(x) → Loves(x, God))` |
| "Nobody likes taxes" | `¬∃x Likes(x, taxes)` ≡ `∀x ¬Likes(x, taxes)` |
| "Everyone loves someone" | `∀x ∃y Loves(x, y)` |
| "There is one person everyone loves" | `∃y ∀x Loves(x, y)` *(stronger!)* |
| "All birds have feathers" | `∀x (Bird(x) → Feathers(x))` |
| "Every dog is an animal" | `∀x (Dog(x) → Animal(x))` |

> **Note the order matters!** `∀x ∃y Loves(x, y)` says everyone has someone they love — it can be different. `∃y ∀x Loves(x, y)` says there's *one specific* person everyone loves — much stronger.

### Worked translation: 4-statement scenario

> 1. Coconut-crunchy is a biscuit.  
> 2. Marry is a child who takes Coconut-crunchy.  
> 3. John loves children who take biscuits.  
> 4. John loves Marry.  *(this is what we want to derive)*

```
1. Biscuit(CoconutCrunchy)
2. Child(Marry) ∧ Takes(Marry, CoconutCrunchy)
3. ∀x (Child(x) ∧ ∃y (Biscuit(y) ∧ Takes(x, y)) → Loves(John, x))
4. Loves(John, Marry)
```

By applying rule (3) with x = Marry and y = CoconutCrunchy, we **derive** statement (4). That's inference in action.

---

<a id="22-inference-big-idea"></a>
## 22. INFERENCE IN LOGIC — the big idea

### What is inference?
**Inference** = deriving new sentences from old ones using a set of **inference rules**. Given a KB and a query "is α true?", an inference engine answers by mechanically combining sentences.

For PL we use truth tables (§14) — guaranteed correct but exponential. For FOL, truth tables are infeasible (variables range over potentially infinite domains). Instead we use **inference rules** like:
- Modus Ponens
- Universal Instantiation
- Resolution
- etc.

### Inference rule format

Inference rules are written like fractions:

```
Premises (top)
─────────────
Conclusion (bottom)
```

Read as: "from these premises, you may derive this conclusion."

---

<a id="23-pl-inference-rules"></a>
## 23. INFERENCE RULES FROM PROPOSITIONAL LOGIC

### 1. Modus Ponens (Implication Elimination) — the most fundamental

```
A ⇒ B,    A
─────────────
     B
```

If you know `A → B` and you know `A`, you can conclude `B`.

Example:
- Premise 1: "If I am sleepy, I go to bed." (P → Q)
- Premise 2: "I am sleepy." (P)
- Conclusion: "I go to bed." (Q)

### 2. Modus Tollens (the contrapositive form)
```
A → B,   ¬B
────────────
    ¬A
```
Example:
- "If I am sleepy, I go to bed." (P → Q)
- "I do not go to bed." (¬Q)
- ∴ "I am not sleepy." (¬P)

### 3. Resolution
```
A ∨ B,    ¬B ∨ C
─────────────────
       A ∨ C
```
You "cancel" complementary literals (B and ¬B) and keep what's left. **This is the basis of automated theorem proving.** See §30 for full coverage.

### 4. And-introduction / And-elimination
- And-intro: from `A` and `B`, conclude `A ∧ B`.
- And-elim: from `A ∧ B`, conclude `A` (or `B`).

### 5. Or-introduction
- From `A`, conclude `A ∨ B` (B can be anything; OR weakens the claim).

### 6. Negation elimination (double negation)
- From `¬¬A`, conclude `A`.

### Examples to internalize

> "Today is Sunday or Monday. Today is not Sunday. ∴ Today is Monday."
> Form: `P ∨ Q`, `¬P` ⊢ `Q`. This is **disjunctive syllogism**, a special case of resolution.

> "I have a vanilla ice-cream. ∴ I have vanilla or chocolate." (P ⊢ P ∨ Q) — Or-introduction.

---

<a id="24-fol-inference-rules"></a>
## 24. FOL INFERENCE RULES FOR QUANTIFIERS

PL rules still apply — but FOL adds rules to handle quantifiers. The key idea: **substitution**. Write `F[a/x]` for "replace variable x with constant a in formula F".

### 1. Universal Generalization (UG)
```
P(c)
─────────
∀x P(x)
```
If a property P holds for an *arbitrary* element c, then it holds for all x.

> **Restriction:** x must not appear as a free variable in the conclusion (otherwise you'd capture a variable that already has meaning).

Example: "A byte contains 8 bits." → For an arbitrary byte c, P(c). So `∀x (Byte(x) → Contains8Bits(x))`.

### 2. Universal Instantiation (UI) — also called "universal elimination"
```
∀x P(x)
─────────
 P(c)
```
If P holds for everything, it holds for a specific c. Can be applied **multiple times** with different constants.

Example: "Every person likes ice-cream." (`∀x P(x)`) ⇒ "John likes ice-cream." (`P(John)`).

KB: `∀x (King(x) ∧ Greedy(x) → Evil(x))`.  
Apply UI with various x → derive: `King(John) ∧ Greedy(John) → Evil(John)`, `King(Richard) ∧ Greedy(Richard) → Evil(Richard)`, `King(father(John)) ∧ Greedy(father(John)) → Evil(father(John))`, etc.

### 3. Existential Instantiation (EI) — also called "existential elimination"
```
∃x P(x)
─────────
  P(c)
```
where `c` is a **brand new constant** (called a *Skolem constant*). Can only be applied **ONCE** per existential.

> **Why a new constant?** ∃x just says "*something* satisfies P". You don't know which thing — so you give that anonymous thing a fresh name `c` to talk about it. If you reused an existing name, you'd be assuming the existential refers to that specific object, which it doesn't.

### 4. Existential Introduction (Existential Generalization)
```
P(c)
─────────
∃x P(x)
```
If a *specific* c has property P, then *something* has property P.

Example: "Priyanka got good marks in English" → "*Someone* got good marks in English."

---

<a id="25-drug-test-proof"></a>
## 25. WORKED EXAMPLE: the "Drug Test" proof

### Problem
> If there is any woman who uses any medication, then that woman may participate in our drug test. There is a woman who uses some medication. Therefore, someone may participate in our drug test.

### Define predicates
- `W(x)`: x is a Woman.
- `U(x, y)`: x Uses medication y.
- `P(x)`: x may Participate in our drug test.

### Premises
- **Conditional**: `∀x (∀y ((W(x) ∧ U(x, y)) → P(x)))`  
  Reading: For every person x, if x is a woman and uses some medication y, then x may participate.
- **Existential**: `∃p (∃q (W(p) ∧ U(p, q)))`  
  Reading: There exists a woman p who uses some medication q.

### Conclusion to prove
`∃z P(z)` — Someone may participate.

### Step-by-step proof

| Step | Expression | Rule | Derived from |
|------|-----------|------|------|
| 1 | `∃p ∃q (W(p) ∧ U(p, q))` | Premise | given |
| 2 | `∃q (W(a*) ∧ U(a*, q))` | **Existential Instantiation** | from (1), pick a* as the specific person |
| 3 | `W(a*) ∧ U(a*, b*)` | **Existential Instantiation** | from (2), pick b* as the specific medication |
| 4 | `∀x ∀y ((W(x) ∧ U(x, y)) → P(x))` | Premise | given |
| 5 | `∀y ((W(a*) ∧ U(a*, y)) → P(a*))` | **Universal Instantiation** | from (4), x = a* |
| 6 | `(W(a*) ∧ U(a*, b*)) → P(a*)` | **Universal Instantiation** | from (5), y = b* |
| 7 | `P(a*)` | **Modus Ponens** | from (3) and (6) |
| 8 | `∃z P(z)` | **Existential Generalization** | from (7) |

Done — we proved someone participates. Notice we used:
- EI twice (to give names a* and b* to the existential witnesses)
- UI twice (to plug a* and b* into the universal rule)
- Modus Ponens (to fire the implication)
- Existential Generalization (to weaken to ∃z)

---

<a id="26-unification"></a>
## 26. UNIFICATION — making expressions match

### Intuition
When you have `∀x King(x)` and a fact `King(John)`, you want to combine them. To do that you must **make the expressions look the same** — substitute x = John. That's unification.

Unification = **finding substitutions that make two logical expressions identical**. It's used everywhere in FOL inference (Modus Ponens, Resolution, Forward/Backward chaining).

### Definition
**Unification** = the process of finding substitution(s) such that two expressions become identical. Substitution = replacing one variable with a *term* (constant, another variable, or a function on terms).

Notation: `[a/x, f(z)/y]` means "replace x with a, and y with f(z)".

If unification succeeds, the result is called a **unifier**, and the smallest one is the **MGU (Most General Unifier)**.

### Two flavors
- **First-order unification** — substitute simple variables. (the standard case)
- **Higher-order unification** — substitute for variables representing functions. (more complex; not in our scope)

### Conditions for unification (must hold)

1. **Predicate symbols must match.** `P(x)` and `Q(a)` cannot unify — different predicate names.
2. **Arity must match.** `P(x, y)` and `P(a)` cannot unify — different number of args.
3. **Same variable can't be unified with two different terms in same expression.** Causes failure.

### Tiny example
Unify `P(x, y)` with `P(a, f(z))`:  
- x must become a → `[a/x]`.  
- y must become f(z) → `[f(z)/y]`.  
Combined unifier: `[a/x, f(z)/y]`. Both expressions become `P(a, f(z))`. ✅

### The UNIFY algorithm returns either:
- a **unifier** (the substitution), or
- **failure** (expressions can't be made identical).

---

<a id="27-unification-algorithm"></a>
## 27. UNIFICATION ALGORITHM + MGU EXAMPLES

### Algorithm (recursive)

```
UNIFY(Ψ1, Ψ2):
  Step 1: If Ψ1 or Ψ2 is a variable or constant:
    a) If they're identical → return NIL (no substitution needed)
    b) Else if Ψ1 is a variable:
       - if Ψ1 occurs inside Ψ2 → return FAILURE  (occurs check)
       - else return {Ψ2 / Ψ1}  (replace Ψ1 with Ψ2)
    c) Else if Ψ2 is a variable:
       - if Ψ2 occurs inside Ψ1 → return FAILURE
       - else return {Ψ1 / Ψ2}
    d) Else → return FAILURE
  Step 2: If predicate symbols differ → FAILURE.
  Step 3: If number of arguments differs → FAILURE.
  Step 4: Set SUBST = NIL.
  Step 5: For each i from 1 to |args of Ψ1|:
    a) S = UNIFY(arg_i of Ψ1, arg_i of Ψ2)
    b) If S = failure → FAILURE.
    c) Else apply S to remaining args of both, and append S to SUBST.
  Step 6: Return SUBST.
```

> **Occurs check** = preventing `Z = f(Z)` — that creates infinite recursion `Z = f(f(f(...)))`. Most real systems have this guard.

### Example 1: Unify `p(b, X, f(g(Z)))` and `p(Z, f(Y), f(Y))`

| Step | Action | Substitution | After substitution |
|------|--------|--------------|--------------------|
| Compare 1st arg | b vs Z (Z is variable) | `{b/Z}` | `p(b, X, f(g(b)))` and `p(b, f(Y), f(Y))` |
| Compare 2nd arg | X vs f(Y) (X is variable) | `{f(Y)/X}` | `p(b, f(Y), f(g(b)))` and `p(b, f(Y), f(Y))` |
| Compare 3rd arg | f(g(b)) vs f(Y) — same f, recurse on g(b) vs Y | `{g(b)/Y}` | `p(b, f(g(b)), f(g(b)))` (both!) ✅ |

**MGU = `{b/Z, f(Y)/X, g(b)/Y}`**.

### Example 2: Unify `p(f(a), g(Y))` and `p(X, X)` — FAILS

- 1st arg: f(a) vs X → `{f(a)/X}`. Now expression 2 becomes `p(f(a), f(a))`.
- 2nd arg: g(Y) vs f(a) — predicate symbols **g vs f differ** → **FAILURE**.

### Example 3: Unify `p(X, X)` and `p(Z, f(Z))` — FAILS

- 1st arg: X vs Z → `{X/Z}` (replace Z with X). Now expression 2 becomes `p(X, f(X))`.
- 2nd arg: X vs f(X) — but X occurs inside f(X) → **occurs check fails** → FAILURE.

### Example 4: Unify `prime(11)` and `prime(y)` — succeeds

- 1st arg: 11 vs y → `{11/y}`. Both become `prime(11)`. ✅
- **MGU = `{11/y}`**.

### Example 5: `Q(a, g(x, a), f(y))` and `Q(a, g(f(b), a), x)` — succeeds

- 1st arg: a = a ✅
- 2nd arg: g(x, a) vs g(f(b), a) → recurse → x vs f(b): `{f(b)/x}`. Then a = a ✅.
- 3rd arg: f(y) vs x — but we already set x = f(b), so x is now f(b). So unify f(y) with f(b) → y vs b: `{b/y}`.
- **MGU = `{f(b)/x, b/y}`** (a/a is identical, no substitution needed).

### Example 6: Unify `knows(Richard, X)` and `knows(Richard, John)` — succeeds

- 1st arg: Richard = Richard ✅
- 2nd arg: X vs John → `{John/X}`.
- **MGU = `{John/X}`**.

### Why "Most General"?

A unifier is "most general" if it's the simplest substitution that works — no extras. E.g., for `P(x, y)` vs `P(z, w)`:
- `{x/z, y/w}` is the MGU.
- `{a/x, a/z, b/y, b/w}` *also* unifies but it's more specific — substitutes everything to specific constants.
- The MGU keeps things as variable as possible.

---

<a id="28-forward-vs-backward"></a>
## 28. FORWARD CHAINING vs BACKWARD CHAINING

These are two strategies for using rules in a knowledge base. Both rely on Modus Ponens + Unification. They differ in **direction**.

### Forward Chaining (data-driven)
- **Start with the known facts** in the KB.
- Find rules whose **antecedent (LHS) matches** the facts (using unification).
- Fire the rule → add the consequent (RHS) as a new fact.
- Repeat until either the goal appears or no new facts can be derived.

> Like watering a plant from the roots up. Useful when you have lots of data and want to **derive everything that follows**.

### Backward Chaining (goal-driven)
- **Start with the goal** you want to prove.
- Find rules whose **consequent (RHS) matches** the goal.
- The antecedents become **subgoals**. Recurse.
- If all subgoals reduce to known facts → goal is proved.

> Like working backward from "what do I need" to "what do I have". Used in **Prolog**, expert systems, and most query engines. Usually more efficient when KB is large but goal is specific.

### Quick comparison

| Aspect | Forward chaining | Backward chaining |
|--------|------------------|-------------------|
| Direction | facts → conclusions | goal → facts |
| Style | bottom-up, data-driven | top-down, goal-driven |
| Best when | many facts, exploratory | specific query |
| Example use | live monitoring, expert systems with many sensors | Prolog, theorem proving, diagnosis |

### "Lifted" inference
"Forward chaining lifted" / "backward chaining lifted" = the same rules **but with unification**, so you can match patterns instead of exact facts. PL chaining matches symbols literally; FOL chaining unifies variables. The "lifting" is taking PL inference rules and upgrading them to FOL.

---

<a id="29-pl-vs-fol-inference"></a>
## 29. PROPOSITIONAL vs FIRST-ORDER INFERENCE

| Aspect | Propositional | First-Order |
|--------|---------------|-------------|
| Atoms are | symbols (P, Q) | predicates over objects (`Mother(x, y)`) |
| Variables | none | yes |
| Quantifiers | none | ∀, ∃ |
| Inference machine | truth tables (always works but exponential) | rule-based (UI, EI, UG, EG, MP, Resolution) |
| Substitution / Unification | not needed | essential |
| Decidability | decidable (always halts) | semi-decidable (may not halt for "no") |

### Why FOL inference is harder
- The universe of objects can be **infinite** (e.g., all integers). You can't enumerate them.
- Multiple substitutions to consider — branching from each rule.
- Unification has to be done at every match.

### Strategies for FOL inference
1. **Propositionalization** — turn the FOL KB into a (huge) PL KB by enumerating substitutions, then use PL inference. Works in principle but blows up in practice.
2. **Lifted inference** — use UI/EI/UG/EG plus unification directly, without grounding everything. (The practical approach.)
3. **Resolution** — combine all PL+FOL inference into a single rule, then convert KB to CNF and resolve. (See §30.)

---

<a id="30-resolution"></a>
## 30. RESOLUTION — the universal proof method

### Definition
**Resolution** is a theorem-proving technique invented by **John Alan Robinson (1965)**. It works by **refutation** (proof by contradiction).

The idea:
1. To prove conclusion Q from KB, **negate Q**.
2. Add `¬Q` to the KB.
3. If you can derive a **contradiction** (the empty clause `□`), then Q must be true.

> **Why it works:** if KB ∧ ¬Q is unsatisfiable (gives a contradiction), then KB ⊨ Q. Because for the implication to be invalid, you'd need a model where KB is true and Q is false; we just showed no such model exists.

### Why it's powerful
Resolution is a **single inference rule** that's *complete* for FOL — meaning if something is logically entailed by the KB, resolution can prove it (eventually). The catch: it requires the KB to be in **Conjunctive Normal Form** (CNF).

### The resolution rule (FOL version)

```
ℓ₁ ∨ ℓ₂ ∨ … ∨ ℓₖ        m₁ ∨ … ∨ mₙ
─────────────────────────────────────────
SUBST(θ, ℓ₁ ∨ … ∨ ℓᵢ₋₁ ∨ ℓᵢ₊₁ ∨ … ∨ ℓₖ ∨ m₁ ∨ … ∨ mⱼ₋₁ ∨ mⱼ₊₁ ∨ … ∨ mₙ)
```

In English: take two clauses; if one has literal ℓᵢ and the other has its complement (after unifying via substitution θ), **drop both** and combine the rest. This is also called the **binary resolution rule** because it resolves two literals at a time.

### Clause and CNF
- **Clause** = a disjunction of literals (an OR of true/false-things or their negations). Also called a "unit clause" if it has just one literal.
- **CNF** = a **conjunction of clauses** (i.e., AND of ORs). It's the canonical form for resolution.

### A small example
Resolve `[Animal(g(x)) ∨ Loves(f(x), x)]` and `[¬Loves(a, b) ∨ ¬Kills(a, b)]`.

Complementary literals: `Loves(f(x), x)` and `¬Loves(a, b)`.
Unify `Loves(f(x), x)` with `Loves(a, b)`: θ = `{a/f(x), b/x}`.

After dropping the matched literals and applying θ:
`[Animal(g(x)) ∨ ¬Kills(f(x), x)]`.

That's the resolvent.

---

<a id="31-cnf"></a>
## 31. CONVERTING TO CNF — the recipe

To use resolution, convert all KB sentences to CNF. Steps:

### CNF conversion algorithm

1. **Eliminate implications and biconditionals**:
   - `A → B` ≡ `¬A ∨ B`
   - `A ⇔ B` ≡ `(A → B) ∧ (B → A)` ≡ `(¬A ∨ B) ∧ (¬B ∨ A)`

2. **Move negations inward** (push ¬ all the way down to literals) using De Morgan's + quantifier-negation:
   - `¬(A ∧ B)` → `¬A ∨ ¬B`
   - `¬(A ∨ B)` → `¬A ∧ ¬B`
   - `¬¬A` → `A`
   - `¬∀x P(x)` → `∃x ¬P(x)`
   - `¬∃x P(x)` → `∀x ¬P(x)`

3. **Standardize variables** (rename so each quantifier uses a fresh variable):
   - e.g., `∀x P(x) ∧ ∀x Q(x)` → `∀x P(x) ∧ ∀y Q(y)`. Avoids accidental capture.

4. **Skolemize** (eliminate ∃) — see §33.

5. **Drop universal quantifiers** (everything left is implicitly ∀, so we just drop them).

6. **Distribute ∨ over ∧** to get pure CNF:
   - `A ∨ (B ∧ C)` → `(A ∨ B) ∧ (A ∨ C)`.

After these steps you have a list of clauses (ANDed together), each clause being a disjunction of literals.

---

<a id="32-resolution-examples"></a>
## 32. STEPS FOR RESOLUTION + WORKED EXAMPLES

### The 4-step procedure

1. **Convert facts into FOL.**
2. **Convert FOL into CNF.**
3. **Negate the statement to be proved.**
4. **Draw the resolution graph** (apply the resolution rule until you get the empty clause `□`).

### Worked Example A: "John likes peanuts"

**Original facts:**
1. John likes all kinds of food.
2. Apple and vegetable are food.
3. Anything anyone eats and is not killed by is food.
4. Anil eats peanuts and is still alive.
5. Harry eats everything that Anil eats.

**Goal to prove (by resolution):** "John likes peanuts."

#### Step 1 — Convert facts into FOL

a. `∀x: food(x) → likes(John, x)`  
b. `food(Apple) ∧ food(vegetables)`  
c. `∀x ∀y: eats(x, y) ∧ ¬killed(x) → food(y)`  
d. `eats(Anil, Peanuts) ∧ alive(Anil)`  
e. `∀x: eats(Anil, x) → eats(Harry, x)`  
f. `∀x: ¬killed(x) → alive(x)`  *(added background)*  
g. `∀x: alive(x) → ¬killed(x)`  *(added background)*  
h. `likes(John, Peanuts)`  *(this is what we want to prove)*

#### Step 2 — Convert to CNF

After eliminating →, pushing ¬ in, standardizing, dropping ∀:

1. `¬food(x) ∨ likes(John, x)`
2. `food(Apple)`
3. `food(vegetables)`
4. `¬eats(y, z) ∨ killed(y) ∨ food(z)`
5. `eats(Anil, Peanuts)`
6. `alive(Anil)`
7. `¬eats(Anil, w) ∨ eats(Harry, w)`
8. `killed(g) ∨ alive(g)`
9. `¬alive(k) ∨ ¬killed(k)`

#### Step 3 — Negate the conclusion
Add: `¬likes(John, Peanuts)`.

#### Step 4 — Resolution graph (working toward `□`)

```
¬likes(John, Peanuts)            ¬food(x) ∨ likes(John, x)
                \                /
                 \  {Peanuts/x} /
                  \            /
                   ¬food(Peanuts)        ¬eats(y, z) ∨ killed(y) ∨ food(z)
                              \         /
                               \  {Peanuts/z} /
                                \            /
                                 ¬eats(y, Peanuts) ∨ killed(y)        eats(Anil, Peanuts)
                                                  \                  /
                                                   \   {Anil/y}      /
                                                    \               /
                                                     killed(Anil)         ¬alive(k) ∨ ¬killed(k)
                                                                \         /
                                                                 \ {Anil/k}/
                                                                  \       /
                                                                   ¬alive(Anil)        alive(Anil)
                                                                              \         /
                                                                               \       /
                                                                                {} (empty clause!)
```

Empty clause = contradiction → original conclusion proved. **John likes peanuts.** ✅

### Worked Example B: "Marcus hates Caesar" (the classic)

**Premises:**
1. Marcus was a man.
2. Marcus was a Pompeian.
3. All Pompeians were Romans.
4. Caesar was a ruler.
5. All Romans were either loyal to Caesar or hated him.
6. Everyone is loyal to someone.
7. People only try to assassinate rulers they aren't loyal to.
8. Marcus tried to assassinate Caesar.

**Prove:** Marcus hates Caesar.

#### Original FOL
1. `man(Marcus)`
2. `pompeian(Marcus)`
3. `∀x (pompeian(x) → roman(x))`
4. `ruler(Caesar)`
5. `∀x (roman(x) → loyalto(x, Caesar) ∨ hate(x, Caesar))`
6. `∀x ∃y loyalto(x, y)`
7. `∀x ∀y (man(x) ∧ ruler(y) ∧ trykill(x, y) → ¬loyalto(x, y))`
8. `trykill(Marcus, Caesar)`

#### CNF (after eliminating →, Skolemizing 6, dropping ∀)
1. `man(Marcus)`
2. `pompeian(Marcus)`
3. `¬pompeian(x1) ∨ roman(x1)`
4. `ruler(Caesar)`
5. `¬roman(x2) ∨ loyalto(x2, Caesar) ∨ hate(x2, Caesar)`
6. `loyalto(x3, S1(x3))` ← Skolem function S1 for the ∃y in the original
7. `¬man(x4) ∨ ¬ruler(y1) ∨ ¬trykill(x4, y1) ∨ ¬loyalto(x4, y1)`
8. `trykill(Marcus, Caesar)`
9. `¬hate(Marcus, Caesar)` ← negated conclusion

#### Resolution

- Resolve **9** (`¬hate(Marcus, Caesar)`) with **5** using `{Marcus/x2}`:  
  → `¬roman(Marcus) ∨ loyalto(Marcus, Caesar)`
- Resolve with **3** using `{Marcus/x1}`:  
  → `¬pompeian(Marcus) ∨ loyalto(Marcus, Caesar)`
- Resolve with **2**:  
  → `loyalto(Marcus, Caesar)`
- Resolve with **7** using `{Marcus/x4, Caesar/y1}`:  
  → `¬man(Marcus) ∨ ¬ruler(Caesar) ∨ ¬trykill(Marcus, Caesar)`
- Resolve with **1**: → `¬ruler(Caesar) ∨ ¬trykill(Marcus, Caesar)`
- Resolve with **4**: → `¬trykill(Marcus, Caesar)`
- Resolve with **8**: → **`□`** (empty clause). 

Marcus hates Caesar. ✅

### Worked Example C: "Someone is smiling"

**Premises:**
1. All people who are graduating are happy.
2. All happy people smile.
3. Someone is graduating.

**Prove:** Someone is smiling.

#### FOL
1. `∀x (graduating(x) → happy(x))`
2. `∀x (happy(x) → smile(x))`
3. `∃x graduating(x)`
4. (Goal) `∃x smile(x)`

#### Convert to clausal form
(i) Eliminate →:
1. `∀x (¬graduating(x) ∨ happy(x))`
2. `∀x (¬happy(x) ∨ smile(x))`
3. `∃x graduating(x)`
4. `¬∃x smile(x)` *(negated goal)*

(ii) Reduce ¬ scope (last line):
4. `∀x ¬smile(x)`

(iii) Standardize variables apart:
1. `∀x (¬graduating(x) ∨ happy(x))`
2. `∀y (¬happy(y) ∨ smile(y))`
3. `∃z graduating(z)`
4. `∀w ¬smile(w)`

(iv) Move all quantifiers left (already done).

(v) Eliminate ∃ (Skolemize): `graduating(z)` becomes `graduating(name1)` where name1 is a Skolem constant.

(vi) Drop ∀:
1. `¬graduating(x) ∨ happy(x)`
2. `¬happy(y) ∨ smile(y)`
3. `graduating(name1)`
4. `¬smile(w)`

#### Resolution
- Resolve 2 and 4 using `{w/y}`: → `¬happy(y)` (after canceling smile(y) and ¬smile(w)=¬smile(y))
- Resolve with 1 using `{y/x}`: → `¬graduating(x)`
- Resolve with 3 using `{name1/x}`: → **`□`**.  ✅

Someone is smiling.

### Worked Example D: "Mani eats fish"

**Premises:**
1. Cats like fish.
2. Cats eat everything they like.
3. Manin is a cat.

**Prove:** Mani eats fish.

#### FOL
1. `cat(x) → likes(x, Fish)`
2. `cat(x) ∧ likes(x, y) → eats(x, y)`
3. `cat(Manin)`

#### From rule 1 + rule 3: `likes(Manin, Fish)`. Then rule 2 with x = Manin, y = Fish: `cat(Manin) ∧ likes(Manin, Fish) → eats(Manin, Fish)`. Both antecedents hold ⇒ `eats(Manin, Fish)`. ✅

---

<a id="33-skolemization"></a>
## 33. SKOLEMIZATION & SKOLEM FUNCTIONS

### The problem
Resolution requires CNF, and CNF is purely a conjunction of disjunctions of literals — **no quantifiers**. After we drop ∀, that's fine. But what about ∃? Just dropping ∃ would be wrong; it changes the meaning.

**Skolemization** = the process of *eliminating* existential quantifiers by replacing the existentially-quantified variable with a fresh **Skolem term**.

### How it works

**Case 1: ∃ has no ∀ before it.**
- Replace the variable with a brand-new constant (Skolem constant).
- Example: `∃x P(x)` → `P(c)` where c is a fresh symbol.

**Case 2: ∃ is inside one or more ∀.**
- Replace the variable with a function of the surrounding ∀-variables (Skolem function).
- Example: `∀x ∃y P(x, y)` → `∀x P(x, f(x))` where f is fresh.

> **Intuition:** The original `∀x ∃y P(x, y)` says: "for each x there is *some* y depending on x." Skolemization names this y as `f(x)` — "the witness y for input x". The function captures the dependency.

### Why this preserves satisfiability
The Skolemized formula is **satisfiable iff** the original is. We're just naming the witness function explicitly. We're not asserting it has any special properties beyond what's needed.

### Worked Skolemization
**Original:** `∀x (Person(x) → ∃y Mother(x, y))`

After eliminating →: `∀x (¬Person(x) ∨ ∃y Mother(x, y))`  
After Skolemizing y: `∀x (¬Person(x) ∨ Mother(x, f(x)))`  

Here `f(x)` is the **mother of x** — a Skolem function that picks the y for each x.

### Skolem function example: "Mother is a woman"

**Problem:** If every person has a mother, and every mother is a woman, then every person has a woman as a mother.

We want to prove: `∀x (Person(x) → ∃y (Mother(x, y) ∧ Woman(y)))`.

Premises:
- G1: `∀x (Person(x) → ∃y Mother(x, y))`
- G2: `∀x ∀y (Mother(x, y) → Woman(y))`

Skolemize G1: `∀x (¬Person(x) ∨ Mother(x, f(x)))`.  
G2 in CNF: `∀x ∀y (¬Mother(x, y) ∨ Woman(y))`.

**Negate the conclusion:** `∃x (Person(x) ∧ ∀y (Mother(x, y) → ¬Woman(y)))`.  
Skolemize: `Person(a) ∧ ∀y (¬Mother(a, y) ∨ ¬Woman(y))` where `a` is a Skolem constant.

Now we have:
- C1: `¬Person(x) ∨ Mother(x, f(x))`
- C2: `¬Mother(x, y) ∨ Woman(y)`
- C3: `Person(a)`
- C4: `¬Mother(a, y) ∨ ¬Woman(y)`

Resolve C1 with C3 using `{a/x}` → `Mother(a, f(a))`.  
Resolve with C4 using `{f(a)/y}` → `¬Woman(f(a))`.  
Resolve with C2 using `{a/x, f(a)/y}` and the just-derived `Mother(a, f(a))` → `Woman(f(a))`.  
Combine `Woman(f(a))` and `¬Woman(f(a))` → **`□`**. Proved.

> **Note about a vs f(x):**
> - **Skolem constant** = used when ∃ has *no* ∀ before it. Just a fresh symbol like `a`.
> - **Skolem function** = used when ∃ comes *after* ∀(s). It's a function of those ∀-variables, like `f(x)`.

---

<a id="34-structured-kr"></a>
## 34. STRUCTURED KR — Semantic Networks, Frames, Scripts, Production Systems

The 4 non-logic techniques for representing knowledge.

### A. Production-based Systems (Rule-based Systems)

**Idea:** represent knowledge as a set of **if-then rules** ("productions"), plus a **working memory** of facts. An **inference engine** matches rules against memory and fires applicable ones.

Form: `IF (condition) THEN (action)`.

Example:
- `IF temperature > 100 THEN water_is_boiling`.
- `IF (A is True) AND (B is True) THEN result_is True`.

This is essentially imposing rules over PL or FOL — "if these facts hold, this new fact holds." It's the most common representation in real-world expert systems (think MYCIN, Unit 4).

### B. Semantic Networks

**Idea:** represent knowledge as a **graph**:
- **Nodes** = objects (real-world entities).
- **Edges** = relationships between them (with labels like "is-a", "has", "owns", "lives-in").

Example knowledge:
- Ram has a cycle.
- Ram is a boy.
- Cycle has a bell.
- Ram is 12 years old.
- Cycle has two paddles.

Semantic network:
```
        is              has-a
   Boy ←── Ram ────────────────→ Cycle
            │                       │ has
       is │ "12 years old"          ↓
            ↓                     Bell
                                    │ has-two
                                    ↓
                                 Paddle
```

> **Intuition:** A semantic network is what your brain probably looks like — a web of concepts connected by labeled relationships. Reasoning = following edges.

### C. Frames

**Idea:** an object is a **record** with **slots** (attributes) and **fillers** (values). Just like a database row. Whenever something needs to be inferred, the system looks up slots in the relevant frame.

Example:
```
Frame: Tomy
  type:        Dog
  num_tails:   1
  owner:       (unfilled)
  color:       Brown
```

Slots are entities; fillers are their attributes/values. Frames support **inheritance** (a "Dog" frame inherits from "Animal" — saving repeated knowledge).

### D. Scripts

**Idea:** a **script** is a frame *generalized to a sequence of events* — a stereotyped scenario.

Classic example: "Restaurant script". The script knows:
- Roles: customer, waiter, chef.
- Props: menu, food, money, table.
- Sequence: enter → sit → order → eat → pay → leave.

Given any partial mention ("John ate at a restaurant"), the system can fill in the rest using the script.

> **Intuition:** Frames = static facts. Scripts = playbooks for repeating situations. A frame says "what is this thing"; a script says "what happens next".

### Comparison — when to use what

| Need | Use |
|------|-----|
| Boolean facts and combinations | Propositional Logic |
| Quantified facts about objects + relations | First-Order Logic |
| Domain expertise as if-then rules | Production / Rule-based |
| Conceptual relationships, inheritance | Semantic Networks |
| Object-attribute storage | Frames |
| Stereotyped event sequences | Scripts |

---

<a id="35-cheat-sheet"></a>
## 35. QUICK-REVISION CHEAT SHEET

### Game playing
- 2 players: MAX, MIN.
- Mini-Max: DFS, propagate max/min up. Time O(b^m), space O(bm). Optimal if both play optimally.
- Alpha-Beta: same answer as Mini-Max but prunes when α ≥ β. Best case O(b^(m/2)). α (MAX), β (MIN).

### Propositional logic
- Connectives: ¬ ∧ ∨ → ⇔.
- Implication trick: `A → B ≡ ¬A ∨ B`.
- De Morgan: `¬(A∧B) ≡ ¬A∨¬B`; `¬(A∨B) ≡ ¬A∧¬B`.
- Tautology = always T. Contradiction = always F.
- Argument valid iff no row has all premises T but conclusion F.

### First-order logic
- Adds: variables, predicates, functions, quantifiers (∀, ∃).
- ∀x P(x) usually with → ; ∃x P(x) usually with ∧.
- Quantifier negation: `¬∀x P ≡ ∃x ¬P`; `¬∃x P ≡ ∀x ¬P`.
- Free vs bound: free = no quantifier captures it.

### Inference rules
- Modus Ponens: `A → B`, `A` ⊢ `B`.
- Modus Tollens: `A → B`, `¬B` ⊢ `¬A`.
- UI: `∀x P(x)` ⊢ `P(c)` (any c). Apply many times.
- EI: `∃x P(x)` ⊢ `P(c)` (fresh c). Apply once.
- UG: `P(c)` for arbitrary c ⊢ `∀x P(x)`.
- EG: `P(c)` ⊢ `∃x P(x)`.

### Unification
- Goal: make two expressions identical via substitution.
- MGU = simplest such substitution.
- Fails if: predicate mismatch, arity mismatch, occurs check (Z = f(Z)).

### Resolution / CNF / Skolemization
1. Convert facts to FOL.
2. Eliminate →, push ¬ in, standardize, Skolemize ∃, drop ∀, distribute → CNF.
3. Negate the goal.
4. Resolve clauses (cancel complementary literals after unifying) until empty clause `□`.
- Skolem **constant** for ∃ with no ∀ before it; Skolem **function** of the ∀-variables otherwise.

### Forward vs Backward chaining
- Forward = data-driven (facts → conclusions).
- Backward = goal-driven (goal → facts) — used in Prolog.

### Structured KR
- **Production system** = if-then rules.
- **Semantic network** = graph (nodes = objects, edges = relations).
- **Frames** = slots & fillers (records).
- **Scripts** = sequences of events / stereotyped scenarios.

---

> **Final word on Unit 2:** if you remember **only one thing**, remember this — *logic is just a language for facts, and inference rules are the grammar that lets new facts come out of old ones*. Resolution + CNF is the universal hammer; everything else (Mini-Max, semantic nets, frames) is a specialized tool for a specialized situation. Once you see this, the unit collapses into a small set of patterns.
