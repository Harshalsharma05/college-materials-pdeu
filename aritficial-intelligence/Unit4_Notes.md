# UNIT 4 — Expert Systems

> **Syllabus coverage:** Introduction to Expert Systems, Architecture of expert systems, Roles of expert systems, Knowledge Acquisition, Meta-knowledge, Heuristics, Examples of expert systems (MYCIN, DART, XCON), Expert system shells, Introduction to Planning.

> **How to read this:** Each section starts with the **intuition** (why does this exist?), then formal definitions, then a worked example. Unit 4 is short but it ties together everything from earlier units — KR (Unit 2), inference, chaining — and shows how those pieces become a real-world product. The single most important sentence in this unit: *"An expert system is a knowledge base + inference engine packaged for non-experts."* Once you internalize that, everything else clicks.

---

## TABLE OF CONTENTS

1. [What is an Expert System? — the big picture](#1-what-is-an-es)
2. [How humans make decisions (the motivation)](#2-human-decision)
3. [Features and Rules — the semantics of decision-making](#3-features-rules)
4. [Outsourcing decisions to a machine — the basic ES code](#4-outsourcing)
5. [Limitations that motivate beyond-ES (i.e., ML/DL)](#5-limitations-motivate)
6. [Architecture of Expert Systems — 3 components](#6-architecture)
7. [Component 1: User Interface](#7-user-interface)
8. [Component 2: Inference Engine (the brain)](#8-inference-engine)
9. [Component 3: Knowledge Base](#9-knowledge-base)
10. [Interpreter / Inference Engine in detail](#10-interpreter)
11. [Forward Chaining (data-driven) — full coverage](#11-forward-chaining)
12. [Backward Chaining (goal-driven) — full coverage](#12-backward-chaining)
13. [Forward vs Backward Chaining — comparison](#13-fwd-vs-bwd)
14. [Development of an Expert System — 6 steps](#14-development)
15. [Characteristics of Expert Systems](#15-characteristics)
16. [Advantages and Disadvantages](#16-pros-cons)
17. [Applications of Expert Systems](#17-applications)
18. [Roles of Expert Systems — who uses them](#18-roles)
19. [Types of Expert Systems (6 types)](#19-types)
20. [Knowledge — Factual, Heuristic, Meta-knowledge](#20-knowledge-types)
21. [Heuristics in Expert Systems](#21-heuristics)
22. [Knowledge Acquisition — the bottleneck](#22-knowledge-acquisition)
23. [Knowledge Acquisition Techniques](#23-ka-techniques)
24. [Practical Considerations (operational goals, pre-training, etc.)](#24-practical)
25. [Validation Techniques](#25-validation)
26. [Famous Expert Systems — case studies](#26-famous-es)
27. [MYCIN — medical diagnosis](#27-mycin)
28. [DENDRAL — chemical structure analysis](#28-dendral)
29. [DART — equipment diagnosis](#29-dart)
30. [XCON / R1 — computer configuration](#30-xcon)
31. [PXDES & CaDeT (cancer diagnosis)](#31-pxdes-cadet)
32. [Expert System Shells](#32-shells)
33. [Introduction to Planning](#33-planning)
34. [Cheat Sheet — everything in one page](#34-cheat-sheet)

---

<a id="1-what-is-an-es"></a>
## 1. WHAT IS AN EXPERT SYSTEM? — the big picture

### Intuition
A specialist doctor knows things general doctors don't. A senior engineer knows things juniors don't. **An "expert" is just a person whose decisions are reliable in a narrow domain.** What if we could capture that expertise in software? That's an expert system.

### Definition
An **Expert System (ES)** is a computer program designed to **solve complex problems and provide decision-making ability like a human expert** in a specific domain. It does this by extracting knowledge from its **knowledge base** using **reasoning and inference rules** in response to user queries.

### Key facts
- **Part of AI** — first ES developed in 1970, first successful AI approach.
- Uses **both facts AND heuristics** (gut feel + experience), like a human expert.
- Designed for a **specific domain** — medicine, science, engineering, etc.
- **Performance scales with the knowledge base** — more knowledge → better.
- **Common example** you use daily: spell-check suggestions in Google search.

### What an ES is NOT
- Not a generic AI like ChatGPT — it's narrow and rule-based.
- Not a database — it doesn't just store; it **reasons**.
- Not a procedural program — instead of step-by-step instructions, it has rules + an engine that decides which rules to fire.

### One-line summary
> **Expert System = Knowledge Base + Inference Engine + User Interface, all packaged so a non-expert can ask a question and get an expert-level answer.**

---

<a id="2-human-decision"></a>
## 2. HOW HUMANS MAKE DECISIONS (the motivation for ES)

### The dengue example
A doctor diagnoses dengue by asking:
- Skin rash? ✓
- Fever? ✗
- Headache? ✓
- Cold cough? ✗
- Vomiting? ✓

Based on this combination of symptoms, the doctor decides: **"Likely dengue"**. Different combinations → different diagnoses.

### How humans make decisions from past experiences
A doctor has seen *many* past patients. From each case they remember:
- Which symptoms were present
- What the actual disease was

This pattern of experience builds a **decision table**:

| Rash | Fever | Headache | Cold cough | Vomiting | → Dengue? |
|------|-------|----------|------------|----------|-----------|
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 |

(1 = symptom present, 0 = absent.)

> **Key insight:** Humans implicitly learn **input → output mapping** by seeing many examples. Expert systems try to **encode this mapping explicitly** as if-then rules.

### Is this applicable in multiple domains? — Cricket LBW example
Same pattern works for an umpire deciding LBW (Leg Before Wicket):

| Pitching in line | Impact | Height | No ball | Shot attempted | → LBW out? |
|------------------|--------|--------|---------|----------------|-----------|
| 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 | 0 |

Same idea — features + rules → decision. **The pattern of "facts → rules → decision" is universal.**

---

<a id="3-features-rules"></a>
## 3. FEATURES AND RULES — the semantics of decision-making

### The mental picture
A doctor looks at the inputs (skin rash, fever, headache, cold cough, vomiting) → applies rules learned from experience → produces an output (dengue / not dengue).

```
Inputs (Features)  →  [Doctor's brain: Rules]  →  Output (Diagnosis)
    rash, fever,         "Fever ✓ + Rash ✓ + Cold ✗
    headache,             ⇒ probably dengue"
    cold, vomiting
```

The "thought bubble" of the expert is the **rule base**. Encoding *those rules* into software gives us an Expert System.

---

<a id="4-outsourcing"></a>
## 4. OUTSOURCING DECISIONS TO A MACHINE

We want to replace the doctor with a program that runs **the same rules**. In code:

```python
if HIGH_FEVER and COLD:
    return no_dengue
elif HIGH_FEVER and VOMITING and not RASH:
    return no_dengue
elif HIGH_FEVER and VOMITING and RASH:
    return dengue
```

That's literally an expert system in its simplest form. The machine takes the same 5 inputs, applies the same if-then rules, and produces the same output as the doctor.

> **Take-away:** An ES is essentially **the doctor's reasoning, written down as code**. The "intelligence" is purely in the rules — the engine just looks them up and applies them.

---

<a id="5-limitations-motivate"></a>
## 5. LIMITATIONS that motivate beyond-ES (i.e., ML/DL)

### The hiring example
Suppose we want an ES to decide **who gets hired**:

```python
if 10th > 90 and 12th > 90 and GRADUATE:
    return hired
elif 10th > 80 and 12th > 80 and CGPA > 7:
    return hired
elif 10th < 70 and 12th < 70:
    return not_hired
```

Looks fine for clean cases. But what about:
- Candidate has 78 in 10th, 82 in 12th, CGPA 7.6, no graduate degree, 0 projects, 0 awards?
- A senior engineer would *also* consider: confidence, honesty, body language, "fit".

### 3 main limitations of ES
1. **Huge amount of data** — when you have many features and edge cases, writing all the rules becomes infeasible.
2. **Subjective qualities** — hard to code things like honesty, confidence, facial expression — those need *interaction* (machine learning / deep learning).
3. **Sometimes the rules are unknown** — even experts can't explain *why* they decide what they decide.

> This is exactly why Machine Learning / Deep Learning came along — instead of explicitly writing rules, learn them from data. **ES = explicit rules. ML = learned rules.** Both have their place; ES wins in narrow, well-understood domains where rules are clear and explainable.

---

<a id="6-architecture"></a>
## 6. ARCHITECTURE OF EXPERT SYSTEMS — the 3 components

### The big picture
```
                 Knowledge from Expert User
                         ↓
[Non-Expert User] ↔ [User Interface] ↔ [Inference Engine] ↔ [Knowledge Base]
       Query →                           ←  applies rules ←  facts + rules
       Advice ←
```

**Workflow:** A human expert provides knowledge → a knowledge engineer encodes it into the KB → end-user (non-expert) queries via UI → inference engine reasons → returns advice.

### The 3 components
1. **User Interface** — the front end where users ask questions.
2. **Inference Engine** — the reasoning brain that applies rules.
3. **Knowledge Base** — the memory containing facts and rules.

We'll cover each in depth in §7–§9.

> **Mnemonic: "UIK"** — User interface, Inference engine, Knowledge base. The classic 3-tier architecture of any ES.

---

<a id="7-user-interface"></a>
## 7. COMPONENT 1: USER INTERFACE

### What it does
- The expert system **interacts with the user** through this component.
- Takes user queries as input in a **readable format**.
- Passes the query to the inference engine.
- Receives the result and **displays output** to the user.

### Why it matters
The whole *point* of an ES is to give non-experts access to expert advice. If the UI is hostile or technical, the system is useless. So the UI usually:
- Asks questions in plain English ("Do you have a fever?").
- Lets users say "I don't know."
- **Explains** the reasoning ("I'm asking about fever because rule R7 needs it").

> **Key role:** The UI is the *bridge* between a non-expert user and the underlying expertise.

---

<a id="8-inference-engine"></a>
## 8. COMPONENT 2: INFERENCE ENGINE (the brain)

### What it does
The **inference engine is the brain** of the ES — the main processing unit. It applies inference rules to the knowledge base to derive a conclusion or deduce new information.

> Without the inference engine, the knowledge base is just a static dictionary. The engine is what makes the system *active*.

### Two types of inference engines

| Type | Description |
|------|-------------|
| **Deterministic** | Conclusions are assumed to be true. Based on **facts and rules**. Used in classical rule-based systems. |
| **Probabilistic** | Conclusions contain **uncertainty**. Based on probability — Bayesian reasoning, fuzzy logic. Better for messy real-world problems. |

### Two reasoning modes
The inference engine uses two main modes:
- **Forward Chaining** — start from known facts, apply rules to derive conclusions (data-driven). See §11.
- **Backward Chaining** — start from a goal, work backward to find supporting facts (goal-driven). See §12.

> **Intuition:** The engine is the part that says *"given these facts, which rule fires next?"* It's like a chess engine but for if-then rules.

---

<a id="9-knowledge-base"></a>
## 9. COMPONENT 3: KNOWLEDGE BASE

### What it is
A **knowledge base (KB)** is a type of storage containing knowledge acquired from human experts in the particular domain. Think of it as a **specialized database** where each "row" is a fact or a rule.

> **The bigger the KB, the more precise the ES.** Performance depends on this directly.

### The KB ≈ "objects + their attributes"
You can view it as a collection of objects and their attributes:
- Object: Lion. Attributes: is mammal, not domestic, carnivore.
- Object: Apple. Attributes: is fruit, edible, has seeds.

### 4 components of a Knowledge Base

| Component | What it is |
|-----------|------------|
| **Factual Knowledge** | Knowledge based on facts, accepted by knowledge engineers. (e.g., "Water boils at 100 °C.") |
| **Heuristic Knowledge** | Based on **practice, ability to guess, evaluation, experience**. The "rule of thumb" knowledge — what makes humans experts. |
| **Knowledge Representation** | The format used to store knowledge — typically **if-else rules**. |
| **Knowledge Acquisition** | The *process* of extracting knowledge from experts and putting it into the KB. (See §22.) |

### Factual vs Heuristic — the crucial distinction
- **Factual:** "If patient temperature ≥ 100°F → fever." (Hard fact.)
- **Heuristic:** "If patient looks pale and tired AND has rash AND is from tropical region → consider dengue." (Experiential rule of thumb that no textbook spells out exactly.)

The heuristic knowledge is what truly makes an ES *expert* — anyone can look up facts, but heuristics come from years of practice.

---

<a id="10-interpreter"></a>
## 10. INTERPRETER / INFERENCE ENGINE in detail

### The interpreter
- The **interpreter** is the inference engine in code form — a processor or controller (a program).
- It **combines rules and facts** to produce conclusions.
- AI translators are an analogy: they don't just translate words, but the *meaning* and *sentiment*. The inference engine similarly doesn't just pattern-match — it *reasons*.

### Interpreters are of two types
1. **Forward chaining** — data-driven (§11).
2. **Backward chaining** — goal-driven (§12).

The choice between them depends on the problem.

---

<a id="11-forward-chaining"></a>
## 11. FORWARD CHAINING (data-driven)

### Definition
**Forward chaining** is a method where inference rules are applied to existing data to extract additional data, until an endpoint (goal) is achieved.

### How it works
The inference engine **starts by evaluating known facts**, **derivations**, and **conditions** — then **deduces new information**. The endpoint (conclusion) is reached by manipulating the knowledge already in the KB.

### Visual flow
```
[Facts in KB] → [Operations on facts] → [Decision]

Fact 1 ─┐
        ├─AND─→ Decision 1 ─┐
Fact 2 ─┘                    ├─AND─→ Decision 4
                             │
Fact 3 ─┐                    │
        ├─OR──→ Decision 2 ──┘
Fact 4 ─┘
```

### Worked example (the textbook one)
- Fact: **Tom is running** (A)
- Rule: **If a person is running, he will sweat** (A → B)
- Conclusion: **Therefore, Tom is sweating** (B)

We started with the fact A, applied the rule, and derived B. That's forward chaining.

### Properties of forward chaining
1. **Down-up approach (bottom-to-top)** — start at the bottom (facts), build up to a conclusion.
2. Starts from an **initial state** and uses facts to make a conclusion.
3. **Data-driven** — driven by what we know, not what we want to prove.
4. Employed in **expert systems** and **production rule systems** (§19).

> **When to use it:** When you have lots of data and want to discover *all* possible conclusions. Good for monitoring and diagnosis.

---

<a id="12-backward-chaining"></a>
## 12. BACKWARD CHAINING (goal-driven)

### Why backward chaining?
**Forward chaining is inefficient if you want to *prove a specific conclusion***. You'd derive lots of irrelevant facts. Better to start from the goal and work backward.

### Definition
**Backward chaining** = backtracking from the endpoint (goal) to the steps that led to it. Starts with what you want to prove, tries to find facts and rules that support it.

### Visual flow
```
[Decision] → [Operations on facts] → [Facts in KB]

Fact 1 ←┐
        ├─AND─ Decision 1 ←┐
Fact 2 ←┘                    ├─AND─ Decision 4
                             │
Fact 3 ←┐                    │
        ├─OR── Decision 2 ←──┘
Fact 4 ←┘
```

### Worked example
- Goal: **Tom is sweating** (B)
- Rule: **If a person is running, he will sweat** (A → B)
- Need to find: Is A true? → **Tom is running** (A) → ✓ → Goal proved.

We worked **backward** from the desired conclusion to find supporting facts.

### Properties of backward chaining
1. **Top-down approach** (goal → facts).
2. Goal-driven.
3. Used heavily in **Prolog**, theorem provers, **MYCIN** (the medical ES).

> **When to use it:** When you have a specific question and want to know if it's supportable. Used when the search space is huge but the goal is narrow.

---

<a id="13-fwd-vs-bwd"></a>
## 13. FORWARD vs BACKWARD CHAINING — comparison

| Aspect | Forward Chaining | Backward Chaining |
|--------|------------------|-------------------|
| **Direction** | Facts → Conclusions | Goal → Facts |
| **Approach** | Bottom-up, data-driven | Top-down, goal-driven |
| **Starting point** | What we know | What we want to prove |
| **Best when** | Lots of data, exploratory | Specific question, focused |
| **Examples** | Live monitoring, diagnosis with all symptoms known | Prolog, MYCIN, theorem proving |
| **Risk** | May derive lots of irrelevant facts | May fail if rules don't connect to the goal |

### Real-world example
- A patient walks in with symptoms: forward chaining is great — feed all symptoms, see all possible diagnoses.
- A patient asks "could I have malaria?": backward chaining is better — work backward from "malaria" to see if their facts support it.

---

<a id="14-development"></a>
## 14. DEVELOPMENT OF AN EXPERT SYSTEM — the 6 steps

### Step 1: Identify the Problem Domain
- The problem must be **suitable** for an ES (well-defined, narrow, expert-known).
- Find experts in the task domain.
- Establish **cost-effectiveness** — is building an ES cheaper than hiring experts?
- Design the system.

### Step 2: Identify the ES Technology
- Decide degree of integration with other systems and databases.
- Determine **how to best represent the domain knowledge** — which KR techniques (rules, frames, semantic networks)?

### Step 3: Develop the Prototype
- The **knowledge engineer** acquires domain knowledge from the expert.
- Represents it as **IF-THEN-ELSE rules** (or other formats).
- Builds a working prototype.

### Step 4: Test and Refine the Prototype
- Knowledge engineer uses **sample cases** to test for deficiencies.
- **End users** also test the prototype.
- Iterate based on findings.

### Step 5: Develop and Complete the ES
- Test the ES integrated with all environment elements (users, databases, other systems).
- **Document the project well.**
- **Train users** to use the system.

### Step 6: Maintain the System
- Keep the KB **up to date** through regular review.
- **Cater for new interfaces** with other systems as those evolve.

> **Key insight:** Building an ES is **iterative**. You don't get the rules right on the first try — you build a prototype, test, refine, repeat. Most of the work is in **knowledge acquisition** (Step 3).

---

<a id="15-characteristics"></a>
## 15. CHARACTERISTICS OF EXPERT SYSTEMS

| # | Characteristic | Why it matters |
|---|---------------|---------------|
| 1 | **Permanent** (humans are perishable) | A doctor retires; the ES doesn't |
| 2 | **Distributes expertise** | One ES can help thousands of users simultaneously |
| 3 | **Combines knowledge from multiple experts** | More efficient than any single human |
| 4 | **Reduces consultation cost** | E.g., free medical diagnosis at the click of a button |
| 5 | **Uses KB + Inference Engine** | The 2-part architecture |
| 6 | **Solves complex problems** by deducing new facts via if-then rules — **not procedural code** |
| 7 | **First successful AI software** | ES were the breakthrough that proved AI commercially |

> **Take-away:** ES are *consistent, scalable, and persistent* — properties that human experts can never match. The trade-off is they're narrow (only work in their specific domain).

---

<a id="16-pros-cons"></a>
## 16. ADVANTAGES AND DISADVANTAGES

### Advantages

| ✓ | Description |
|---|------|
| **Low accessibility cost** | One ES serves many; cheaper per consultation than hiring experts |
| **Fast response** | Decisions in seconds, not days |
| **Not affected by emotions** | Unlike humans — no fatigue, mood, bias |
| **Low error rate** | Once rules are correct, they apply consistently |
| **Capable of explaining how they reached a solution** | "I diagnosed dengue because rules R3 and R7 fired" — *transparent reasoning* |

### Disadvantages

| ✗ | Description |
|---|------|
| **No emotions** | Can't read patient distress, can't empathize |
| **Lacks common sense** | The classic "ES doesn't know that water is wet" problem |
| **Specific domain** | An ES for medicine can't help with cricket; reverse too |
| **Manual updates** | Doesn't learn from new cases on its own |
| **Sometimes can't explain logic** | Some rule chains become so deep that even the system struggles to summarize them |

### General limitations
- Don't have human-like decision-making power.
- Cannot possess full human capabilities.
- Cannot produce correct results from too little knowledge.
- Require **excessive training** to set up properly.

> **Bottom line:** ES win on **consistency, scale, and speed**; lose on **flexibility, common sense, and emotions**. Pick them when the domain is narrow and well-understood.

---

<a id="17-applications"></a>
## 17. APPLICATIONS OF EXPERT SYSTEMS

A non-exhaustive list:

- **Medical diagnosis** — internal medicine, blood diseases.
- **Diagnosis of complex electronic / electromechanical systems**.
- **Diagnosis of software development projects.**
- **Planning experiments** in biology, chemistry, molecular genetics.
- **Forecasting crop damage.**
- **Diagnosis of diesel-electric locomotive systems.**
- **Identification of chemical compound structure** (DENDRAL).
- **Scheduling** customer orders, computing resources, manufacturing tasks.
- **Geology** — assessing geologic structure from dipmeter logs.
- **Space** — assessing space structure via satellites/robots.
- **VLSI system design.**
- **Teaching** specialized tasks to students.
- **Legal** — civil case evaluation, product liability assessment.

> **Pattern:** ES thrive in **narrow, expertise-dependent, rule-heavy** domains where human experts are scarce or expensive.

---

<a id="18-roles"></a>
## 18. ROLES OF EXPERT SYSTEMS — who uses them

| Role | What they do |
|------|--------------|
| **Domain Expert** | Provides the actual knowledge. The doctor, engineer, lawyer whose brain we want to encode. |
| **Knowledge Engineer** | Translates the expert's knowledge into rules / KR. Acts as middleman. |
| **End User** | Non-expert who queries the ES for advice. (The patient, junior employee, student.) |
| **System** | The ES software itself — UI + inference engine + KB. |

### Why a knowledge engineer is needed
The expert often *can't* directly express their reasoning in formal rules — their expertise is intuitive. The knowledge engineer interviews them, observes them, and converts that tacit knowledge into explicit rules.

> **Important:** The knowledge engineer and the domain expert should usually be **different people**. The deeper an expert's knowledge, the *less able* they are to describe their own logic — they need an external observer.

---

<a id="19-types"></a>
## 19. TYPES OF EXPERT SYSTEMS (6 types)

### 1. Rule-Based Expert System
- Operates using **IF-THEN rules**.
- Structure: **Facts + Rules → Inference**.
- **Strength:** simplicity and **transparency** (you can read the rules).
- **Example:** MYCIN.

### 2. Frame-Based Expert System
- Uses **frames** (data structures) to represent **stereotypical knowledge** (Unit 2).
- Each frame = **slots** (attributes) + **values** (fillers).
- Supports **inheritance** and **default reasoning** (a "Bird" frame defaults to "can fly" — overridden for ostrich).
- **Example:** Automobile troubleshooting systems.

### 3. Fuzzy Expert System
- Uses **fuzzy logic** to handle vague or imprecise information.
- Allows **partial truth** — e.g., "temperature is somewhat high."
- Ideal for **real-world uncertainty**.
- **Example:** Air conditioning systems with fuzzy control (Mitsubishi, Sony).

### 4. Model-Based Expert System
- Uses a **model of the system** (a simulation) to predict outcomes.
- Diagnoses faults by **comparing expected vs actual behavior**.
- More accurate but **computationally intensive**.
- **Example:** NASA's space shuttle diagnostic systems.

### 5. Hybrid Expert System
- **Combines** two or more techniques (rule-based + model-based + fuzzy logic, etc.).
- Benefits from the strengths of each method.
- Suitable for complex, multi-domain problems.
- **Example:** Intelligent personal assistants like **Siri, Alexa**.

### 6. Knowledge-Based System
- **Emphasizes structured representation** of knowledge.
- Often used interchangeably with "expert system" but applies more broadly.
- May include **ontologies, semantic networks**, etc.
- **Example:** Semantic search engines.

> **Pick your tool:**
> - Rules clear & few exceptions → **Rule-Based**.
> - Hierarchical entities → **Frame-Based**.
> - Imprecise concepts → **Fuzzy**.
> - Physical system to simulate → **Model-Based**.
> - Multi-domain reasoning → **Hybrid**.

---

<a id="20-knowledge-types"></a>
## 20. KNOWLEDGE — Factual, Heuristic, Meta-knowledge

The KB stores 3 types of knowledge:

### 1. Factual Knowledge
Verifiable, accepted facts:
- "Water boils at 100 °C at sea level."
- "Penicillin is an antibiotic."

### 2. Heuristic Knowledge ("rules of thumb")
Experience-based reasoning:
- "If a child has high fever + rash + recent travel to tropical area → consider dengue first."
- "If a car won't start AND lights are dim → likely battery."

> Heuristics aren't *guaranteed* correct — they're "shortcut wisdom" that experts develop after solving thousands of cases.

### 3. Meta-knowledge (knowledge about knowledge)
Knowledge of how the KB is structured and how to use it:
- "Symptom-based rules are stored in module M3."
- "Use rule R7 only when temperature > 38."
- "Confidence in cardiology rules is high; rheumatology rules need a second opinion."

> **Why it matters:** Meta-knowledge lets the inference engine choose **which rules to apply when**, **how confident to be**, and **what to ask the user next**. Without it, the engine fires every applicable rule blindly.

### Quick summary table

| Type | Example | Source |
|------|---------|--------|
| Factual | "Water boils at 100°C" | Textbooks |
| Heuristic | "If pale + tired + tropical region → check dengue" | Years of practice |
| Meta-knowledge | "Use rules in module M3 first; confidence threshold 0.7" | KB design |

---

<a id="21-heuristics"></a>
## 21. HEURISTICS IN EXPERT SYSTEMS

### What's a heuristic?
A **heuristic** = a *strategy or rule of thumb* that produces a good-enough answer quickly, without guaranteeing optimality.

> *"A heuristic is a mental shortcut that allows people to solve problems and make judgments quickly and efficiently."*

### Why ES are called "heuristic" by definition
A pure database is fact-driven — give it a query, it returns matching rows. An ES goes further: it applies **expert heuristics** ("if you see X and Y but not Z, try treatment T1 first because it's usually faster"). The heuristic part is what distinguishes an ES from "just a database."

### Heuristics in Search (Unit 1 connection)
You've already seen heuristics in:
- **A\*** algorithm — `f(n) = g(n) + h(n)`, where h is a heuristic estimating distance to goal.
- **Greedy Best-First Search** — pick node with smallest h.
- **Hill Climbing** — pick the neighbor that looks best.

In ES, heuristics live in the *rules* themselves — "rules of thumb" derived from expert experience.

### Properties of good heuristics
- **Fast** — cheap to compute.
- **Reasonably accurate** — gives correct answer often.
- **Domain-specific** — works in *this* problem only.

> **Trade-off:** Heuristics give up guarantees for speed. An ES will sometimes be wrong — but on average, much faster than first-principles reasoning.

---

<a id="22-knowledge-acquisition"></a>
## 22. KNOWLEDGE ACQUISITION — the bottleneck

### Definition
**Knowledge acquisition** = the process of **extracting, structuring, and organizing** knowledge from one source (usually a human expert) so it can be used in software like an ES.

> **This is the major obstacle in building an ES** — extracting tacit expertise from a brain into rules is *hard*.

### 3 main considerations

1. **Domain suitability** — Is the type of knowledge in this domain even appropriate for an ES?
2. **Source identification** — Who has the expertise? Is the level of knowledge sufficient?
3. **Acquisition technique** — If a human is the source, which method (interviews, observation, etc.) best extracts the knowledge?

### Theoretical considerations

#### Domain
A domain is suitable for an ES if:
- **Bona fide experts exist** with acknowledged expertise.
- There's **general consensus** among experts about correct solutions.
- Experts can **communicate the details** of their problem-solving.
- Domain is **narrow and well-defined**, and solutions don't require **common sense**.

> If experts disagree wildly, or the problem requires general world knowledge, an ES likely won't work. Pick narrow, agreed-upon domains.

#### Experts
The KB can come from textbooks, manuals, simulations — but the **core** comes from human experts. An ideal ES is based on **a single expert's knowledge** (multiple experts can introduce inconsistencies). Caveats for picking a domain expert:
1. **Agrees with project goals** — buys in.
2. **Cooperative and easy to work with**.
3. **Good verbal communication skills**.
4. **Willing and able to commit time** (with managerial support).

---

<a id="23-ka-techniques"></a>
## 23. KNOWLEDGE ACQUISITION TECHNIQUES

### The interview — the heart of the process
The heuristic model of the domain is usually extracted through a series of **intense, systematic interviews** lasting **many months**.

> **Important:** The expert and the knowledge engineer should usually NOT be the same person. *The deeper an expert's knowledge, the less able they are to describe their logic.* Furthermore, when experts try to describe their procedures, they tend to **rationalize** their knowledge — which can mislead.

### General KA process (chronological)

1. **Observe the expert** solving real problems.
2. Through discussion, **identify the kinds of data, knowledge, and procedures** required.
3. **Build scenarios** with the expert covering different problem types.
4. Have the expert **solve a series of problems verbally**, asking the rationale at each step.
5. **Develop rules** based on interviews; solve problems with them.
6. Have the expert **review the rules** and the general problem-solving procedure.
7. **Compare** the responses of outside experts to scenarios from the project's expert and the ES.

### Other KA techniques

| Technique | Description |
|-----------|-------------|
| **Interviews** | Primary method — interview the expert systematically |
| **Questionnaires** | Used when **specific information** is needed, often in combination with interviews |
| **Decision Trees** | Useful in **prototyping**; experts often relate more easily to decision trees than to abstract rules |
| **Observation / Protocol Analysis** | Watch the expert work, record their thinking aloud |
| **Case studies / Scenarios** | Specific past cases that capture decision rationale |
| **Documentation review** | Textbooks, manuals, training material |

> **Decision trees vs rules:** Many experts find it easier to draw a decision tree ("if A → branch B → if C → answer D") than to write IF-THEN rules. The knowledge engineer can convert trees to rules later.

---

<a id="24-practical"></a>
## 24. PRACTICAL CONSIDERATIONS

### Operational Goals
After determining ES is feasible, set **realistic project goals** that define:
- **Level of expertise** the final product should deliver.
- **Who the expected user is.**
- **How the product is delivered.**

> If participants don't share a concept of operational goals, knowledge acquisition is hampered. Get alignment early.

### Pre-training the Knowledge Engineer
- The knowledge engineer should learn **basics of the domain** before serious KA begins.
- Past projects suffered greatly when knowledge engineers were unfamiliar with the domain.
- Pre-training significantly **boosts early development** of the ES.

### Knowledge Document
Once development starts on the KB, a **knowledge document** should be maintained:
- Describes the project's **current knowledge base**.
- Conventions: **quasi-English format**, **standard domain jargon**, **descriptive rule names**, **explanatory clauses** with each rule.
- Rules grouped into **natural subdivisions**.
- Document should be **kept current** continuously.

### Scenarios
- An early KA goal should be developing **well-described scenarios** showing how the expert solves different cases.
- If complete case studies don't exist, the knowledge engineer should pre-train enough to **compose realistic scenarios**.

### Questionnaires & Decision Trees
Already covered above — used as supplementary KA tools.

---

<a id="25-validation"></a>
## 25. VALIDATION TECHNIQUES

### Why validation is critical
Without validation an ES may make **costly errors** — imagine a medical ES recommending the wrong drug. Validation is non-negotiable.

### Methods
- Validate the **knowledge base** independently — are the rules correct, complete, consistent?
- Validate the **inference engine** independently — does it apply rules correctly?
- Validate the **system as a whole** — does it match expert behavior on held-out test cases?

### Common validation approaches
- **Cross-validation against expert** — give the ES test cases; compare its answers to multiple experts.
- **Black-box testing** — feed inputs, check outputs; ignore internal reasoning.
- **White-box testing** — trace through the rule firings; check intermediate states.
- **User acceptance testing** — let real users interact with the system and gather feedback.
- **Sensitivity analysis** — slightly change inputs, see if outputs change drastically (instability).

> **Validation is a continuous process** — rerun it whenever the KB is updated.

---

<a id="26-famous-es"></a>
## 26. FAMOUS EXPERT SYSTEMS — case studies

A short tour of historical ES that you should know by name:

| Name | Domain | Year | Distinction |
|------|--------|------|-------------|
| **DENDRAL** | Chemistry — identify molecular structure from mass spectra | 1965 | First major ES |
| **MYCIN** | Medicine — diagnose bacterial infections, suggest antibiotics | 1972 | Backward chaining; introduced certainty factors |
| **DART** | Computing — diagnose hardware faults in IBM systems | 1980s | Combined model-based + rule-based reasoning |
| **XCON / R1** | Computing — configure DEC VAX computers | 1980 | First commercially successful ES (saved DEC ~$40M/year) |
| **PXDES** | Medicine — determine type and level of lung cancer from images | — | Image-based diagnosis |
| **CaDeT** | Medicine — early-stage cancer detection (diagnostic support) | — | Early detection focus |

We'll cover the most exam-relevant ones below.

---

<a id="27-mycin"></a>
## 27. MYCIN — medical diagnosis

### Background
- Developed at **Stanford** in the early 1970s by Edward Shortliffe.
- Designed to **find the bacteria** causing infections like **bacteremia** (bloodstream infections) and **meningitis** (brain inflammation).
- Also recommended **antibiotics** with appropriate dosage.
- Used for **diagnosis of blood clotting diseases** as well.

### Why it's important
- One of the **earliest backward-chaining** expert systems.
- Achieved **expert-level performance** — sometimes outperforming junior doctors.
- Introduced **certainty factors (CF)** — a way to handle uncertainty (precursor to fuzzy logic and Bayesian reasoning).

### How it worked
- The user (doctor) entered **patient data** (symptoms, lab results).
- MYCIN asked questions in plain English to gather more info.
- Used **~600 rules** in IF-THEN form like:
  ```
  IF the infection is primary-bacteremia
     AND the site of culture is sterile
     AND the suspected portal of entry is gastrointestinal
  THEN there is suggestive evidence (0.7) that the bacteria is bacteroides.
  ```
- Used **backward chaining** to reach diagnoses, asking only relevant questions.
- Output: **probable diagnosis + recommended antibiotic + dosage**.

### Why MYCIN didn't see widespread use
- **Legal/ethical concerns** about machine-prescribed medicine.
- Had to be run on a mainframe (1970s technology).
- But its **technical success was massive** and inspired many later medical ES.

---

<a id="28-dendral"></a>
## 28. DENDRAL — chemical structure analysis

### Background
- Developed at **Stanford** in the mid-1960s. Among the **very first expert systems**.
- Focus: **organic chemistry** — identify the structure of unknown organic molecules.
- Used the molecule's **mass spectra** + **knowledge base of chemistry** to infer the structure.

### How it worked
- Input: **mass spectrum** (a chemistry measurement showing fragment masses).
- DENDRAL had a built-in chemistry KB plus rules from chemists.
- Output: **proposed molecular structure(s)** consistent with the spectrum.

### Significance
- **Proof-of-concept** that AI could match human experts in a real scientific domain.
- Pioneer of the **knowledge-engineering approach** (gathering rules from experts → encoding them).
- Inspired MYCIN, XCON, and the entire ES field.

---

<a id="29-dart"></a>
## 29. DART — equipment diagnosis

### Background
- **DART = Diagnostic Assistance Reference Tool** — also known as a diagnostic ES.
- Developed in the **1980s by IBM** (with Stanford collaboration).
- Used to **diagnose faults in IBM mainframe hardware** (DASD, channels, etc.).

### Why it's notable
- Combined **rule-based reasoning** with **model-based reasoning** (had a model of the hardware).
- Could diagnose problems by reasoning about the **structure and function** of the hardware (not just symptoms).
- Saved IBM significant service-call costs.

### How it worked (high level)
- Knew the **structure** (which components are connected) and **function** (what each component does) of the hardware.
- Compared **expected behavior vs observed behavior** to localize faults.
- This is the *model-based* approach — different from purely rule-based MYCIN.

---

<a id="30-xcon"></a>
## 30. XCON / R1 — computer configuration

### Background
- **XCON = eXpert CONfigurer**; also called **R1**.
- Developed by **John McDermott at Carnegie Mellon (1980)** for **Digital Equipment Corporation (DEC)**.
- Configured **VAX minicomputers** for individual customers.

### The problem it solved
- DEC's VAX had ~hundreds of components — disks, memory, cables, CPUs.
- Each customer wanted a custom configuration; configuring it was error-prone and slow.
- Pre-XCON: human technicians configured systems and frequently made mistakes — leading to back-orders, wrong shipments, customer complaints.

### How it worked
- Took customer order as input.
- Used ~10,000 rules to figure out:
  - Which components are needed.
  - Which cables connect what.
  - Whether the order is valid (no missing pieces, no incompatibilities).
- Output a **complete configuration** that technicians built.

### Impact
- **First commercially successful expert system.**
- Saved DEC roughly **$25–40 million per year** in the 1980s.
- Proved that ES were **profitable**, not just academic toys.

> **Why it succeeded:** narrow problem, clear rules, real cost savings, rules updated often as new VAX components shipped.

---

<a id="31-pxdes-cadet"></a>
## 31. PXDES & CaDeT (cancer diagnosis)

### PXDES
- ES used to **determine the type and level** of lung cancer.
- Takes a picture of the **upper body** (looks like a shadow image).
- The shadow identifies the **type and degree of harm**.

### CaDeT
- Diagnostic support system that detects **cancer at early stages**.
- Used to assist doctors in catching cancer before it progresses.

> Both illustrate how ES can serve as **decision support** in medicine — not replacing doctors but augmenting them.

---

<a id="32-shells"></a>
## 32. EXPERT SYSTEM SHELLS

### What's a shell?
An **Expert System Shell** is a **pre-built ES** with the inference engine, UI, and structure ready — but **without a specific knowledge base**. You bring your own KB; the shell handles the rest.

> Think of a shell as **"WordPress for expert systems"** — the framework is provided, you just fill in the content (rules).

### Why shells exist
Building an ES from scratch is expensive — you'd write your own inference engine, your own UI, your own KB format. A shell lets you skip all that and **focus only on encoding domain knowledge**.

### Components of a typical shell
- **Inference engine** (forward and/or backward chaining).
- **Knowledge representation** (rules, frames, etc.).
- **User interface** templates.
- **Explanation facility** ("why did you ask that?", "how did you conclude this?").
- **Knowledge editor** for adding/editing rules.

### Famous expert system shells

| Shell | Description |
|-------|-------------|
| **EMYCIN** | "Empty MYCIN" — MYCIN with the medical KB removed; reusable |
| **CLIPS** | C Language Integrated Production System — NASA's open-source shell, widely used |
| **JESS** | Java version of CLIPS |
| **DROOLS** | Modern Java rule engine, used in business apps |
| **OPS5** | Used by XCON; influential in production-rule systems |

### Advantages of using a shell
- Rapid prototyping.
- Less programming required.
- Built-in features (explanation, debugging tools).
- Standard, tested inference engine.

### Disadvantages
- Limited to the shell's representation choices (rules, frames).
- Less flexible than a custom-built system.
- Performance ceiling depends on the shell.

> **Modern context:** While dedicated ES shells are less popular today (replaced by ML), rule-based systems still power a lot of business logic — drools, IBM ODM, Pega — these are essentially modern ES shells.

---

<a id="33-planning"></a>
## 33. INTRODUCTION TO PLANNING

### What is planning?
**Planning** = the process of finding a **sequence of actions** that takes the agent from an **initial state** to a **goal state**. It's like search (Unit 1) but with a focus on **action sequences** rather than just states.

### A simple example
Goal: Make tea. Initial state: empty cup, water tap, kettle, tea bag.

Plan:
1. Pour water into kettle.
2. Boil water.
3. Put tea bag in cup.
4. Pour boiling water into cup.
5. Wait 3 minutes.
6. Remove tea bag.

The **planner** generates this action sequence automatically — given the goal, the available actions, and their effects.

### Planning vs Search

| Search (Unit 1) | Planning |
|-----------------|----------|
| Operate on **states** | Operate on **actions** |
| Output: **path of states** | Output: **plan (sequence of actions)** |
| Action effects often atomic | Actions have **preconditions and effects** |

### 3 components of a planning problem

1. **Initial state** — the world configuration at the start (cup empty, water available).
2. **Goal state** — what we want to achieve (tea ready in cup).
3. **Actions** — operators with **preconditions** (what must be true to apply) and **effects** (what changes after applying).

### STRIPS — the classic planning representation

**STRIPS** = **STanford Research Institute Problem Solver** (1971). The classic way to represent planning problems.

Each action has:
- **Preconditions**: list of facts that must be true.
- **Add list**: facts that become true after the action.
- **Delete list**: facts that become false after the action.

```
Action: PourWater
  Preconditions: have(kettle), have(water_tap)
  Add list: kettle_has_water
  Delete list: kettle_empty
```

The planner searches over **action sequences** to reach the goal.

### Types of planning

| Type | Description |
|------|-------------|
| **Forward (progression)** planning | Start at initial state, apply actions until goal reached |
| **Backward (regression)** planning | Start at goal, work backward to initial state |
| **Partial-order planning** | Don't commit to a strict sequence; only order actions when necessary |
| **Hierarchical planning (HTN)** | Decompose high-level tasks into sub-tasks recursively |

### Why planning matters in AI
- Robotics — robot plans how to navigate, pick up, assemble.
- Logistics — delivery routing, supply chains.
- Game playing — chess engines plan moves.
- Personal assistants — "book me a flight" → plan steps (search → compare → reserve → pay).

### Real-world planners
- **STRIPS** — foundational; basis for the field.
- **PDDL** (Planning Domain Definition Language) — the standard input format for modern planners.
- **GraphPlan, FF, Fast Downward** — modern algorithms.

> **The connection to expert systems:** A planner *is* a kind of ES — it has a knowledge base (actions, preconditions, effects), an inference engine (search), and produces a result (the plan). Planning is one of the **core problem types** ES are used for, alongside diagnosis and configuration.

---

<a id="34-cheat-sheet"></a>
## 34. CHEAT SHEET — everything in one page

### Definition
**ES = Knowledge Base + Inference Engine + User Interface** packaged for non-experts.

### Architecture (3 components)
1. **User Interface** — bridge to the user.
2. **Inference Engine** — applies rules to the KB.
3. **Knowledge Base** — stores facts + rules.

### Inference Engine types
- **Deterministic** (facts + rules; classical).
- **Probabilistic** (uncertainty; Bayesian / fuzzy).

### Inference modes
- **Forward chaining** = facts → conclusions (data-driven, bottom-up). Use when many facts and exploring all conclusions.
- **Backward chaining** = goal → facts (goal-driven, top-down). Use when proving a specific question (Prolog, MYCIN).

### Knowledge types
1. **Factual** — "Water boils at 100°C."
2. **Heuristic** — "If pale + tropical region → check dengue." (rule of thumb)
3. **Meta-knowledge** — knowledge about how to use other knowledge.

### Development steps (6)
1. Identify problem domain.
2. Identify ES technology.
3. Develop prototype.
4. Test and refine.
5. Develop and complete.
6. Maintain.

### Pros / Cons
| Pros | Cons |
|------|------|
| Permanent, fast, low cost, no emotions, low error, transparent reasoning | No emotions, no common sense, narrow domain, manual updates |

### 6 types of ES
1. **Rule-Based** (MYCIN)
2. **Frame-Based** (auto troubleshoot)
3. **Fuzzy** (AC systems)
4. **Model-Based** (NASA)
5. **Hybrid** (Siri)
6. **Knowledge-Based** (semantic search)

### Famous ES (memorize names + domains!)

| Name | Domain | Reasoning style |
|------|--------|-----------------|
| **DENDRAL** | Chemistry — molecular structure | Rule-based |
| **MYCIN** | Medicine — bacteria diagnosis | Backward chaining |
| **DART** | Hardware diagnosis (IBM) | Model + rule based |
| **XCON / R1** | Configure VAX computers (DEC) | Rule-based, ~10,000 rules |
| **PXDES** | Lung cancer detection | Image-based |
| **CaDeT** | Early cancer diagnosis | Decision support |

### Knowledge Acquisition
- The **bottleneck** of ES development.
- Done via **interviews**, **questionnaires**, **decision trees**, **observation**, **scenarios**.
- KE and expert should NOT be the same person.
- Document everything in a **knowledge document**.

### Heuristics
- Rules of thumb that produce *good-enough* answers fast.
- Trade optimality for speed.
- The "expert" part of an expert system.

### Expert System Shells
- Pre-built ES framework — bring your own KB.
- Examples: **CLIPS, JESS, DROOLS, EMYCIN**.

### Planning
- Find a **sequence of actions** from initial state to goal state.
- Components: **initial state, goal state, actions (preconditions + effects)**.
- Classic representation: **STRIPS**.
- Modern standard: **PDDL**.

### Roles
- **Domain Expert** — has the knowledge.
- **Knowledge Engineer** — encodes it.
- **End User** — queries the system.

### Validation
- Test KB and inference engine separately.
- Cross-validate with multiple experts.
- Sensitivity, black-box, white-box testing.

---

> **Final word on Unit 4:** Expert systems are AI's first commercial success. The pattern they pioneered — **encode expertise as rules + reason via inference** — is the same pattern that powers every if-then logic system, every rule-based business engine, every diagnostic tool today.
>
> Modern ML/DL has overtaken ES for problems with lots of data, but ES still win when:
> - Domain is **narrow and well-defined**.
> - Rules are **explicit and explainable** (regulated industries: medicine, law, aviation).
> - **No training data** is available — but human experts are.
>
> Remember the equation: **ES = KB + Inference Engine.** Everything in this unit is a variation on that theme. Master it, and the unit collapses into a small set of ideas you can recreate from scratch.
