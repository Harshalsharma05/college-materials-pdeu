# UNIT 1 — Introduction to AI & Searching

> **Syllabus coverage:** AI Problems, Intelligent Agents, Problem Formulation, Basic Problem Solving Methods, Search Strategies, Uninformed Search Strategies, State-Space Search, Bi-Directional Search, BFS, DFS, Heuristic Search Strategies, Local Search Algorithms, Hill Climbing, Greedy Best First Search, A* Search, Simulated Annealing, Measure of performance and analysis of search algorithms.

> **How to read this:** Every section starts with the **intuition** ("why does this even exist?"), then the formal definition, then how it works, then where it shines/fails. If you understand the *why*, you don't need to memorize the *what* — it follows naturally.

---

## TABLE OF CONTENTS

1. [What is AI? — building the mental model](#1-what-is-ai)
2. [What is "intelligence"? — 5 capabilities](#2-what-is-intelligence)
3. [History of AI — quick timeline](#3-history-of-ai)
4. [Levels of AI: Narrow / General / Super](#4-levels-of-ai)
5. [AI vs ML vs DL — the nesting dolls](#5-ai-vs-ml-vs-dl)
6. [Types of Machine Learning](#6-types-of-machine-learning)
7. [Underfitting & Overfitting](#7-underfitting-and-overfitting)
8. [Expert Systems (intro — full coverage in Unit 4)](#8-expert-systems-intro)
9. [AI Agents — the heart of Unit 1](#9-ai-agents)
10. [PEAS Framework](#10-peas-framework)
11. [Types of Agents (5 kinds)](#11-types-of-agents)
12. [Intelligent vs Rational Agent](#12-intelligent-vs-rational-agent)
13. [Problem Formulation & State-Space Search](#13-problem-formulation--state-space-search)
14. [Properties of Search Algorithms (4 metrics)](#14-properties-of-search-algorithms)
15. [Uninformed (Blind) Search](#15-uninformed-search)
    - 15.1 BFS (Breadth-First Search)
    - 15.2 DFS (Depth-First Search)
    - 15.3 Depth-Limited Search (DLS)
    - 15.4 Uniform-Cost Search (UCS)
    - 15.5 Iterative Deepening DFS (IDDFS)
    - 15.6 Bidirectional Search
16. [Informed (Heuristic) Search](#16-informed-search)
    - 16.1 Heuristic function intuition
    - 16.2 Greedy Best-First Search
    - 16.3 A* Search
17. [Local Search — Hill Climbing](#17-hill-climbing)
18. [Simulated Annealing](#18-simulated-annealing)
19. [AO* Algorithm (AND-OR graphs)](#19-ao-algorithm)
20. [Means-Ends Analysis (MEA)](#20-means-ends-analysis)
21. [Comparison summary table — all algorithms](#21-comparison-summary-table)

---

## 1. WHAT IS AI?

### Intuition first
Before AI, we wrote programs the **traditional way**:

```
Program (rules) + Data → Computer → Output
```

Example: To convert °C to °F, we hardcode `f = c * 9/5 + 32`. The programmer writes the rule.

**Problem:** Real-world problems are too messy to write rules for. How do you write rules for "Is this email spam?", "Is this a cat photo?", "Should this car brake now?". You can't enumerate every case.

So we flipped it. **Machine Learning** says:

```
Input + Output (examples) → Computer → Program (rules)
```

The machine *figures out the rules itself* from examples. AI is the umbrella over all such "machines that mimic human intelligent behaviour".

### Formal definition
- **Artificial Intelligence (AI)**: the ability of a digital computer or computer-controlled robot to perform tasks commonly associated with intelligent beings.
- **Coined by:** John McCarthy, **1956**, at the **Dartmouth Conference**.
- AI = machines that can do tasks similar to human intelligence — perceive, reason, learn, decide, act.

### Why we need AI (the limits of "expert systems")
Even rule-based systems (write all if/else rules manually) hit walls:
1. **Huge data** — too many rules to write.
2. **Hard-to-code things** — honesty, confidence, facial expression are not easy to capture in if/else.
3. **Rules can be unknown** — sometimes humans themselves can't articulate the rule (intuition, creativity).

→ This is why we shifted from **rule-based** to **data-driven** (ML) approaches.

---

## 2. WHAT IS INTELLIGENCE?

Intelligence is composed of 5 capabilities. AI tries to replicate each.

### 2.1 Learning
- **Rote learning** — simplest. Memorize. Computer plays chess randomly until mate, stores the winning move. Easy to implement.
- **Generalization** — much harder. Apply *past experience* to *new situations*. (Recognizing a cat in a never-seen-before photo.) This is the hard problem.

### 2.2 Problem Solving
- A **systematic search** through possible actions to reach a goal.
- Two flavours:
  - **Special-purpose** — tailored to one specific problem, exploits its structure.
  - **General-purpose** — works on a wide variety of problems.

### 2.3 Reasoning
Drawing inferences. Two kinds:
- **Deductive reasoning** — premises *guarantee* the conclusion. Common in math/logic.
  - *Example:* "Sachin must be in the museum or the café. He's not in the café. ∴ He's in the museum."
- **Inductive reasoning** — premises *support* the conclusion but don't guarantee it. Common in science.
  - *Example:* "Previous accidents of this sort were caused by instrument failure; therefore this one was too." (Could be wrong!)

> **Intuition:** Deductive = certain (math). Inductive = probable (science). When new data contradicts an inductive theory, the theory is revised.

### 2.4 Perception
- Scanning the environment with sensors (eyes, cameras, mics).
- Decomposing the scene into objects with spatial relationships.
- **Why hard?** Same object looks different from different angles, different lighting, different contrast.

### 2.5 Language
- A system of **signs with meaning by convention**.
- Not just speech — traffic signs are a "mini-language" too (a triangle = hazard ahead, by convention).

---

## 3. HISTORY OF AI

| Year | Event |
|------|-------|
| **1943** | McCulloch & Pitts — first model of **artificial neurons**. |
| **1949** | Donald Hebb — **Hebbian learning** rule (update connection strength between neurons). |
| **1950** | Alan Turing — paper *"Computing Machinery and Intelligence"* → **Turing Test**. |
| **1955** | Newell & Simon — first AI program **"Logic Theorist"** (proved 38 of 52 math theorems). |
| **1956** | **John McCarthy** coins "Artificial Intelligence" at the **Dartmouth Conference**. |
| **1966** | First chatbot **ELIZA** (Joseph Weizenbaum). |
| **1972** | First intelligent robot **WABOT-1**. |
| **1974–1980** | **First AI Winter** — funding dries up. |
| **1980** | AI revival via **Expert Systems** (e.g., XCON). First AAAI conf at Stanford. |
| **1987–1993** | **Second AI Winter** — Expert systems too costly. |
| **1997** | **IBM Deep Blue** beats world chess champion Garry Kasparov. |
| **2002** | First home AI: **Roomba** vacuum cleaner. |
| **2006** | AI in business — Facebook, Twitter, Netflix start using it. |
| **2011** | IBM **Watson** wins Jeopardy. |
| **2012** | Google launches **Google Now**. |
| **2014** | Chatbot **Eugene Goostman** wins a Turing Test competition. |
| **2015** | **Amazon Echo** (Alexa). |
| **2018** | IBM **Project Debater** debates master debaters; Google **Duplex** books appointments. |

> **Intuition:** AI doesn't progress smoothly — it goes through **booms and winters**, driven by hype, funding, and unmet expectations. The current boom (2011 onwards) is driven by **deep learning + big data**.

---

## 4. LEVELS OF AI

Three (sometimes four) levels of AI capability:

| Level | Meaning | Where we are |
|-------|---------|--------------|
| **Narrow / Weak AI (ANI)** | Better than humans at one specific task (chess, image recognition, Go). | **Current state** — all real AI today. |
| **General AI (AGI)** | Can do any intellectual task at human level. | Hypothetical. |
| **Active / Super AI (ASI)** | Beats humans across many tasks. | Hypothetical / future. |

> **Intuition:** A chess engine that crushes Magnus Carlsen but can't tie its shoelaces is **narrow AI**. We don't have AGI. Most "AI" you hear about (ChatGPT, Tesla autopilot, Siri) is narrow.

---

## 5. AI vs ML vs DL

These are **nested concentric circles** (not separate things):

```
┌────────────────────────────────────────────────┐
│  AI = Programs that learn/reason like humans   │
│  ┌──────────────────────────────────────────┐  │
│  │  Machine Learning = learn without being  │  │
│  │   explicitly programmed (Arthur Samuel)  │  │
│  │  ┌────────────────────────────────────┐  │  │
│  │  │  Deep Learning = ML using deep     │  │  │
│  │  │  neural networks (many layers)     │  │  │
│  │  └────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────┘  │
└────────────────────────────────────────────────┘
```

### ML vs DL — when to use which?

| Aspect | Machine Learning | Deep Learning |
|--------|------------------|---------------|
| Training dataset | Small | Large |
| Choose features | **Yes** (manual feature engineering) | **No** (network learns features automatically) |
| Number of algorithms | Many | Few |
| Training time | Short | Long |

### Performance vs data
- Traditional ML **plateaus** quickly with more data.
- Deep neural nets keep improving as data grows — that's why DL won when big data arrived.

### Popular languages for ML
**Python** (dominant), R, MATLAB, SAS, Scala, JAVA, C++, Hadoop.

---

## 6. TYPES OF MACHINE LEARNING

```
              Machine Learning
       ┌───────────┼─────────────────┐
   Supervised   Unsupervised     Reinforcement
   ┌────┴────┐  ┌─────┴─────┐
Regression Classification  Clustering  Dim. Reduction
```

### 6.1 Supervised Learning
- Data is **labeled** — every input has the correct output.
- Algorithm learns a function `y = f(x)` from examples.
- Like a student studying with an answer key.
- **Two types:**

#### Regression
- Output is a **continuous value** (number).
- *Examples:* House price prediction, stock prediction, age prediction, music album sales.

#### Classification
- Output is a **discrete class/category** (label).
- **Linear models:** Logistic Regression, SVM (Support Vector Machines).
- **Non-linear models:** K-Nearest Neighbours (KNN), Kernel SVM, Naïve Bayes, Decision Trees, Random Forest.

> **Intuition:** Regression draws a line/curve through the points. Classification draws a boundary that separates the points into groups.

### 6.2 Unsupervised Learning
- Data is **NOT labeled** — only inputs, no targets.
- The algorithm finds **hidden patterns / structure** itself.
- **Data-driven** — outcomes are entirely controlled by the data shape.

#### Clustering
- Group similar items together.
- *Definition:* "Process of organizing objects into groups whose members are similar in some way."
- *Example:* Group customers with similar purchasing habits (Netflix recommendations, market segmentation).

#### Dimensionality Reduction
- Reduce the number of features while keeping the important info.
- *Example:* **Principal Component Analysis (PCA)**.
- **Advantages:** data compression, faster computation, removes redundant features.
- **Disadvantage:** some data loss.

### Why do we need unsupervised learning?
1. **Annotating data is costly** — can only label a few examples manually (e.g., speech recognition).
2. **Don't know how many classes exist** — e.g., data mining, exploring data.

### 6.3 Reinforcement Learning (RL)
- Agent takes actions in an environment to **maximize cumulative reward**.
- Learns by **trial and error**, not labeled data.
- *Example:* Robot in a grid world avoiding fire to reach a diamond. Each correct step → reward. Falling in fire → penalty.

> **Intuition:** Supervised = teacher tells you the answer. Unsupervised = no teacher, find patterns. Reinforcement = no teacher, but environment slaps/rewards you so you learn.

### Supervised vs Unsupervised — quick table

| Parameter | Supervised | Unsupervised |
|-----------|------------|--------------|
| Dataset | Labelled | Unlabelled |
| Method | Guided learning | Self-discovery |
| Complexity | Simpler | More complex |
| Accuracy | Higher | Lower |

### Classification vs Clustering — easy to confuse!
- **Classification (supervised):** classes are *known in advance*, model learns to assign new points to known classes. Boundary line.
- **Clustering (unsupervised):** classes are *discovered*, group similar points without knowing what the groups are. Circles around groups.

### Pattern Recognition
- *Definition:* Automated recognition of patterns and regularities in data.
- Two phases: **Learning** (train) and **Detection** (predict).
- ML is "training machines to recognize patterns" — pattern recognition is an integral part of ML.

### Evaluation Metrics — how we judge models

| Type of Model | Metrics |
|---------------|---------|
| **Regression** | RMSE, MSE, R-Square, Adjusted R-Square |
| **Classification** | Precision-Recall, ROC-AUC, Accuracy, Log-Loss |
| **Unsupervised** | Rand Index, Mutual Information |
| **Others** | CV Error (cross-validation), Heuristic methods to find K, BLEU Score (NLP) |

---

## 7. UNDERFITTING AND OVERFITTING

> **The goldilocks problem of ML:** model must be "just right" — not too simple, not too complex.

| State | Training accuracy | Test accuracy | Symptom |
|-------|-------------------|---------------|---------|
| **Underfitting** | Low | Low | Model too simple, missed the pattern. |
| **Good Fit (Goldilocks zone)** | High | High | Generalizes well. |
| **Overfitting** | **Very high** | Low | Memorized training data, fails on new data. |

### Visually
- **Underfit:** straight line trying to capture a curvy pattern → lots of error.
- **Good fit:** smooth curve close to most points.
- **Overfit:** wiggly curve passing through every training point but going crazy between them.

### Error vs model complexity (key graph)
- As complexity ↑: training error always ↓.
- Test error ↓ then ↑ — minimum is the **best fit**.
- Left of minimum = underfitting, right = overfitting.

> **Intuition:** A student who memorizes past exams word-for-word (overfit) fails the new exam. A student who only learned the alphabet (underfit) also fails. You want one who *understood the concepts* (good fit).

---

## 8. EXPERT SYSTEMS (Intro)

> Full coverage in **Unit 4**. Brief intro here because Unit 1 PDFs cover them.

- A computer system that **emulates human expert decision-making**.
- Uses **if-then rules** (not procedural code) to reason through bodies of knowledge.
- First built in **1950s**, boomed in **1980s**.
- *Examples:*
  - **MYCIN** — identifies bacteria causing infections, recommends drugs based on weight.
  - **CaDet** — clinical support system to identify cancer in early stages.

### How a doctor decides (and how an expert system mimics it)
Doctor sees: skin rash ✓, fever ✗, headache ✓, cold cough ✗, vomiting ✓ → diagnoses dengue.
Expert system encodes this as:
```python
if HIGH_FEVER and COLD: return no_dengue
elif HIGH_FEVER and VOMITING and not RASH: return no_dengue
elif HIGH_FEVER and VOMITING and RASH: return dengue
```

### Limitations (why we moved to ML)
1. Huge amount of data → too many rules.
2. Some things are hard to encode (honesty, confidence, expressions).
3. Sometimes the rule itself is unknown.

---

## 9. AI AGENTS

### Intuition
An agent is **anything that perceives → thinks → acts** in an environment. You are an agent. A thermostat is an agent. A self-driving car is an agent. A chess program is an agent.

### Anatomy of an agent

```
                    ┌──────── Sensors ────────┐
                    │  (perceive percepts)    │
                    ▼                         │
                 Agent ←──── Agent Program ───┤
                    │                         │
                    ▼                         │
                Actuators ──────► Environment │
                (perform actions)             │
                    └─────────────────────────┘
```

### Core terminology

| Term | Meaning |
|------|---------|
| **Agent** | Anything that perceives env via **sensors** and acts on it via **actuators/effectors**. |
| **Environment** | The external world where the agent operates. |
| **Sensors** | Devices to observe the env (cameras, mics, temperature sensors, GPS). |
| **Actuators** | Hardware that converts internal decisions to physical motion (motors, gears, servos, rails). |
| **Effectors** | The end-component performing the action (wheels, legs, robotic arms, fins, display screen). |
| **Percept** | Snapshot of input the agent receives at a given moment. |
| **Percept history** | Full sequence of percepts so far. |

> **Sensors vs actuators vs effectors:** Sensors = input. Actuators = the *converters* (motors). Effectors = the *output devices* (wheels). A motor is an actuator that drives a wheel (effector).

### AI Agent vs AI Assistant

| | AI Agent | AI Assistant |
|--|----------|--------------|
| Autonomy | **Autonomous** — no human in the loop | Helps a human, requires interaction |
| Goal | Pre-defined objective, acts on its own | Answers user queries, recommends |
| Example | Self-driving car | Siri, Alexa, Google Assistant |

---

## 10. PEAS FRAMEWORK

To **specify an agent**, define 4 things — **PEAS**:

| Letter | Stands for | Meaning |
|--------|-----------|---------|
| **P** | **Performance measure** | The criteria for evaluating success. |
| **E** | **Environment** | Surroundings the agent operates in. |
| **A** | **Actuators** | Mechanisms used to act. |
| **S** | **Sensors** | Tools used to perceive. |

### Example: self-driving car

| | Self-driving car |
|--|---|
| **P** | Safety, time efficiency, legal adherence, passenger comfort |
| **E** | Roads, vehicles, traffic signs, pedestrians |
| **A** | Steering, accelerator, brakes, signals, horn |
| **S** | Cameras, GPS, speedometer, odometer, sonar, accelerometer |

> **Intuition:** PEAS is a "design checklist". Before building any agent, write down its PEAS — otherwise you don't even know what success looks like.

---

## 11. TYPES OF AGENTS

Five kinds, ordered from simple to complex. Each one **adds something** the previous lacked.

### 11.1 Simple Reflex Agent
- Takes decisions **only on the current percept** — ignores history.
- Works on **condition-action rules** (`IF condition THEN action`).
- Only succeeds in a **fully observable** environment.
- *Example:* Room cleaner — if dirt → suck.

**Diagram (mental):**
```
Percept → "What world is like now" → Condition-action rules → Action
```

**Problems:**
- Very limited intelligence.
- No knowledge of non-perceptual state.
- Rule table can be enormous.
- Not adaptive to change.

### 11.2 Model-Based Reflex Agent
- Adds an **internal state (model)** to handle **partially observable** environments.
- Two new components:
  - **Model** = knowledge about *"how the world works"*.
  - **Internal state** = representation of current state, derived from percept history.
- Updates state using:
  - How the **world evolves** (independent of agent).
  - How the **agent's actions** affect the world.

**Diagram:**
```
Percept ─► [State + How world evolves + What my actions do] ─►
              "What world is like now" ─►
              Condition-action rules ─► Action
```

> **Intuition:** Drives in fog. Even if it can't see everything *now*, it remembers what it saw and reasons about what's probably there.

### 11.3 Goal-Based Agent
- Adds **goals** (desirable situations) on top of model-based.
- Chooses actions that **achieve the goal**.
- May consider **long sequences of actions** before deciding — this is **searching and planning**.
- Makes the agent **proactive**, not just reactive.

**Diagram:**
```
... model-based stuff ... ─►
"What it will be like if I do action A" ─►
[Goals] ─► "What action I should do" ─► Action
```

> **Intuition:** "I want to be at the airport. Which action gets me closer?" Goal-based agent simulates futures before picking.

### 11.4 Utility-Based Agent
- Goal-based tells you *whether* you'll reach the goal. Utility tells you *how good* a state is.
- **Utility function** maps each state → a real number (happiness/value).
- Picks action that maximizes expected utility — finds the **best way** to achieve the goal.
- Useful when **multiple alternatives** exist (cheap+slow route vs expensive+fast).

**Diagram:**
```
... ─► "How happy I will be in such a state" (Utility) ─►
"What action I should do" ─► Action
```

> **Intuition:** Goal = "get to airport". Utility = "get to airport with minimum cost, max comfort, min time". Real-life decisions are utility-based.

### 11.5 Learning Agent
- Can **learn from experience** and improve over time.
- Starts with basic knowledge → adapts automatically.
- Has **4 conceptual components**:

| Component | Job |
|-----------|-----|
| **Learning element** | Makes improvements by learning from environment. |
| **Critic** | Gives feedback to learning element by comparing performance to a fixed standard. |
| **Performance element** | Selects external actions (the "doer"). |
| **Problem generator** | Suggests actions for *new and informative* experiences (exploration). |

**Diagram:**
```
Percepts → Sensors → Critic ─feedback─►
Learning element ◄changes► Performance element → Effectors → Actions
                ↓
           Problem Generator → experiments
```

> **Intuition:** A baby agent. Critic = parent saying "good/bad". Learning element = the baby's brain updating. Performance element = baby's actions. Problem generator = baby trying weird things to learn (sticking finger in nose).

---

## 12. INTELLIGENT vs RATIONAL AGENT

Don't confuse these terms — they overlap but emphasize different things.

### Intelligent Agent
A **goal-directed entity** that perceives, processes info using observations + knowledge, and acts.
- Operates based on observations.
- Uses built-in knowledge.
- Goal-oriented.

### Rational Agent
An agent that performs the **right actions** to **maximize performance measure**.
- **Rationality** = reasonable, sensible, good judgement.
- **Decision-making** = pick action with best outcome.
- Characterized by **PEAS**.

> **Intuition:** Intelligent ≈ has knowledge + goals. Rational = does the *right thing* given what it knows. A rational agent might not always succeed (env is uncertain), but it always picks the action that *should* succeed given its info.

---

## 13. PROBLEM FORMULATION & STATE-SPACE SEARCH

Problem-solving agents are **goal-based agents** that use **atomic representation** (state = single thing). To solve a problem, formulate it as:

### Search algorithm terminology

| Term | Meaning |
|------|---------|
| **Search** | Step-by-step procedure to solve a search problem in a given search space. |
| **Search Space** | Set of all possible solutions/states. |
| **Start State** | State where the agent begins. |
| **Goal Test** | Function that checks: are we at the goal? |
| **Search Tree** | Tree representation of the search problem. Root = initial state. |
| **Actions** | Description of all available actions to the agent. |
| **Transition Model** | Description of what each action does (state + action → new state). |
| **Path Cost** | Function assigning numeric cost to each path. |
| **Solution** | Action sequence from start state to goal state. |
| **Optimal Solution** | Solution with the **lowest cost**. |

### State-space example: Romania map
You're in Arad, want to reach Bucharest. State = current city. Actions = drive to neighbouring city. Cost = km between cities. Goal test = is current city Bucharest? Solution = sequence of cities. Optimal = shortest km path.

> **Intuition:** Once you've defined `(states, actions, transitions, start, goal, cost)` — the rest is just **picking which state to expand next**. That choice IS the search algorithm.

---

## 14. PROPERTIES OF SEARCH ALGORITHMS

Four metrics to compare any search algorithm:

| Property | Question it answers |
|----------|---------------------|
| **Completeness** | If a solution exists, is the algorithm *guaranteed* to find one? |
| **Optimality** | Does it always find the *cheapest* (lowest-cost) solution? |
| **Time Complexity** | How long does it take? |
| **Space Complexity** | How much memory does it use? |

Common notation:
- `b` = **branching factor** (max children per node).
- `d` = **depth of shallowest goal** (minimum solution depth).
- `m` = **maximum depth** of the search tree (could be ∞).
- `ℓ` = **depth limit** (for depth-limited search).
- `C*` = **cost of optimal solution**.
- `ε` = step cost (each action's cost).

> **Intuition:** Time = how many nodes you expand. Space = how many nodes you keep in memory. They blow up exponentially because trees branch.

### Classification of search algorithms

```
                 Search Algorithms
                  /              \
         Uninformed              Informed
         (Blind)                 (Heuristic)
        /              \         /         \
   BFS, DFS,       UCS, IDDFS,   Greedy    A*
   DLS,           Bidirectional  Best-First
```

- **Uninformed (Blind)** — no domain knowledge, no idea where the goal is. Brute force.
- **Informed (Heuristic)** — uses problem-specific knowledge to guide search. Smart.

---

## 15. UNINFORMED SEARCH

> "I have no idea which direction the goal is in. I'll just explore systematically."

### 15.1 BREADTH-FIRST SEARCH (BFS)

#### Intuition
Like ripples in a pond — explore **level by level** from the root. All depth-1 nodes, then all depth-2, etc.

#### How it works
- Data structure: **FIFO queue** (First In, First Out).
- Starts at root, expands all children, then all grandchildren, ...

```
Example tree (goal = K):
            S (level 0)
           / \
          A   B          (level 1)
         /|   |\
        C D   G H        (level 2)
       /|     |
      E F     I          (level 3)
     /
    K                    (level 4)

BFS order: S → A → B → C → D → G → H → E → F → I → K
```

#### Properties
- **Completeness:** ✓ Yes (if shallowest goal is at finite depth).
- **Optimality:** ✓ Yes — *if* path cost is non-decreasing with depth (e.g., uniform step costs).
- **Time Complexity:** `T(b) = 1 + b² + b³ + ... + bᵈ = O(bᵈ)`.
- **Space Complexity:** `O(bᵈ)` — must store entire frontier.

#### Advantages / Disadvantages
- ✓ Will find a solution if one exists.
- ✓ Finds the shallowest (fewest-step) solution.
- ✗ **Massive memory** — every level of the tree must be in memory.
- ✗ Slow if solution is deep.

> **Intuition:** BFS is *guaranteed correct* but *memory-hungry*. It's the safe but expensive choice.

---

### 15.2 DEPTH-FIRST SEARCH (DFS)

#### Intuition
Opposite of BFS. **Dive deep first**, then backtrack. Explore one path to its end before trying another.

#### How it works
- Data structure: **Stack** (LIFO) — recursive.
- Goes Root → Left → Right (or Root → first child → first grandchild → ... → backtrack).

```
Example tree (goal = G):
                S
              /   \
             A     H
            / \   / \
           B   C I   J
          /|   |  |
         D E   G  K

DFS order: S → A → B → D → E → (backtrack) → C → G ✓
(stops at G, never explores H subtree)
```

#### Properties
- **Completeness:** ✓ Within finite state space (will expand every node). ✗ In infinite/cyclic spaces — can loop forever.
- **Optimality:** ✗ NO — may find a deep, expensive goal before a shallow cheap one.
- **Time Complexity:** `O(nᵐ)` where m = max depth (can be much larger than d).
- **Space Complexity:** `O(b·m)` — only stores the current path.

#### Advantages / Disadvantages
- ✓ **Very low memory** — only the current path in stack.
- ✓ Faster than BFS *if it luckily picks the right path*.
- ✗ States can re-occur, no guarantee of finding solution.
- ✗ Can go into **infinite loop** in deep/cyclic graphs.

> **Intuition:** DFS is *memory-cheap* but *risky*. Like a maze where you commit to a wall and follow it — you might escape fast or get stuck forever.

---

### 15.3 DEPTH-LIMITED SEARCH (DLS)

#### Intuition
DFS's infinite-loop problem? Just **set a depth limit** `ℓ`. Treat any node at depth `ℓ` as having no children.

#### Two failure conditions
1. **Standard failure** — no solution exists at all.
2. **Cutoff failure** — no solution found within the depth limit (might exist deeper).

#### Properties
- **Completeness:** ✓ Only if solution is above depth limit. ✗ Otherwise.
- **Optimality:** ✗ Even if `ℓ > d`.
- **Time Complexity:** `O(b^ℓ)`.
- **Space Complexity:** `O(b·ℓ)`.

#### Trade-off
- ✓ Memory efficient.
- ✗ Incomplete — if you set the limit too shallow, you miss the solution.
- ✗ Not optimal even if `ℓ > d`.

---

### 15.4 UNIFORM-COST SEARCH (UCS)

#### Intuition
BFS treats every step equally. But what if some edges cost more than others? **UCS expands the path with the lowest total cost so far** — it's BFS, but smarter when costs differ.

#### How it works
- Data structure: **Priority queue** ordered by **cumulative path cost** `g(n)`.
- Always expands the cheapest known path.
- **UCS = BFS when all edge costs are equal.**

```
Example:
       S
     1/ \4
     A   B
    /|   |
   3 2   5
   C D   G
       3↘  ↙(goal)
        G
```
UCS expands cheapest paths first, finds optimal G via S→A→D→G with cost 1+2+3 = 6.

#### Properties
- **Completeness:** ✓ Yes.
- **Optimality:** ✓ Yes — always picks lowest cost.
- **Time Complexity:** `O(b^(1 + ⌈C*/ε⌉))`.
- **Space Complexity:** `O(b^(1 + ⌈C*/ε⌉))`.

#### Advantages / Disadvantages
- ✓ Optimal — picks lowest cost.
- ✗ Doesn't care about *number of steps*, only cost. Can get stuck in loops with zero-cost edges.

> **Intuition:** UCS is the "Dijkstra's algorithm" of AI search.

---

### 15.5 ITERATIVE DEEPENING DEPTH-FIRST SEARCH (IDDFS / IDS)

#### Intuition
**Best of both worlds.** Combines:
- **DFS's low memory**, and
- **BFS's completeness/optimality (for uniform costs)**.

How? Run DLS with limit 0, then 1, then 2, ... until you find the goal.

#### How it works
- Start depth limit = 0.
- Do DFS up to that limit.
- If goal not found, increment limit, repeat.

```
Tree:
        A
       / \
      B   C
     /|  /|
    D E F G  (goal)
   /| |
  H I K

Iter 1 (limit 0): A
Iter 2 (limit 1): A B C
Iter 3 (limit 2): A B D E C F G ✓ (found G!)
Iter 4 (limit 3): A B D H I E C F K G
```

#### Why isn't repeating wasteful?
Surprising fact: it's **not** that bad. The deepest level has the most nodes, and you do it once. The shallow levels you redo are tiny. Total work ≈ same as BFS.

#### Properties
- **Completeness:** ✓ Yes (finds solution if exists).
- **Optimality:** ✓ Yes — *if* step cost is uniform.
- **Time:** `O(bᵈ)`.
- **Space:** `O(b·d)`.

> **Intuition:** Pay a small repeat cost in time to save *huge* memory. The default uninformed search choice when memory matters.

---

### 15.6 BIDIRECTIONAL SEARCH

#### Intuition
Why search from start → goal, when you can search **from both ends simultaneously**? When the two searches **meet in the middle**, you have your path.

#### How it works
- **Forward search** from start vertex toward goal.
- **Backward search** from goal vertex toward start.
- Search terminates when the two frontiers **intersect**.

```
0 - 4         11
 \  |          |
  6 - 7 - 8 - 9
 /            |
2 - 5 - ...   12
                                               13
                                              /
                                          10 -
                                              \
                                               14
```
Search from 0 forward (0→4→6→7) and from 14 backward (14→10→8→7). They meet at 7 → path found.

#### Why is this faster?
- Single search: explores `bᵈ` nodes.
- Bidirectional: each side explores `b^(d/2)` nodes → total `2·b^(d/2)` ≪ `bᵈ`.

> **Intuition:** Two small searches beat one giant search. The catch: you must be able to search backward from the goal (need a "predecessor function"), and you need the two frontiers to actually meet.

---

## 16. INFORMED SEARCH

> "I have a *clue* about which direction the goal is. Use it!"

### 16.1 Heuristic Function — the key idea

A **heuristic function** `h(n)`:
- Takes a state n.
- Returns an **estimate** of the cost from n to the goal.
- **Always positive.** **`h(goal) = 0`**.

#### Admissibility
A heuristic is **admissible** if `h(n) ≤ h*(n)` — i.e., it **never overestimates** the true remaining cost. It's "optimistic".

> **Intuition:** GPS uses heuristics. Straight-line distance to destination = `h(n)`. It's a lower bound on the actual driving distance (driving is never shorter than straight-line). That's why it's admissible.

#### Pure Heuristic Search
Maintains:
- **OPEN list** — nodes yet to be expanded.
- **CLOSED list** — nodes already expanded.

Each iteration: expand the OPEN node with lowest `h(n)`, generate successors, move it to CLOSED. Repeat until goal.

The two main informed algorithms:
1. **Best-First Search (Greedy)** — uses `f(n) = h(n)`.
2. **A\* Search** — uses `f(n) = g(n) + h(n)`.

---

### 16.2 GREEDY BEST-FIRST SEARCH

#### Intuition
"Always go toward whichever node looks closest to the goal **right now**."

Combines:
- DFS's pursuit of one path,
- BFS's flexibility to switch.

Picks the node with **lowest `h(n)`** at every step. **Doesn't care about the cost so far.**

#### Algorithm
1. Place starting node into OPEN.
2. If OPEN is empty → return failure.
3. Remove the node n with lowest `h(n)` from OPEN; place in CLOSED.
4. Expand n, generate successors.
5. If any successor is the goal → return success.
6. For each successor: compute `f(n) = h(n)`; if not already in OPEN/CLOSED, add to OPEN.
7. Go to step 2.

#### Worked example

```
Graph (numbers on edges = step cost; numbers in table = h(n))
    A --7-- D
   /|       |25
  11|14    10
   B  C ---- F
   |\  \8  / 20
   15  9  / 10
    \  E - G (goal)
     \  9
      H

Heuristic h(n):
A→G = 40, B→G = 32, C→G = 25, D→G = 35,
E→G = 19, F→G = 17, H→G = 10, G→G = 0

Step 1: OPEN={A}, CLOSED={}
Step 2: A's children: C(25), B(32), D(35). OPEN={C,B,D}. Best = C. Expand C.
Step 3: C's children: E(19), F(17). OPEN={F,E,B,D}. Best = F. Expand F.
Step 4: F's child: G(0). G is goal → DONE.

Path: A → C → F → G, cost = 7+10+10+... but Greedy doesn't care about path cost!
```

#### Properties
- **Completeness:** ✗ Not always (can get stuck in loops).
- **Optimality:** ✗ NO — only chases the heuristic.
- **Time:** `O(bᵐ)` worst case.
- **Space:** `O(bᵐ)` worst case.

#### Advantages / Disadvantages
- ✓ Switches between BFS/DFS — flexible.
- ✓ More efficient than uninformed.
- ✗ Can behave like an unguided DFS in worst case.
- ✗ Can get stuck in a loop.
- ✗ **Not optimal** — h(n) might mislead it.

> **Intuition:** Greedy goes "as the crow flies" but the road might wind. It picks the apparently-closest next move, ignoring how far it's already come.

---

### 16.3 A* SEARCH ⭐ (the most important one!)

#### Intuition
Greedy ignores `g(n)` (cost so far) → can take expensive shortcuts. UCS ignores `h(n)` → wanders blindly. **A\* combines both:**

```
       f(n)        =        g(n)        +        h(n)
   ↑                  ↑                       ↑
Estimated       Actual cost              Heuristic estimate
total cost      from start to n          from n to goal
of cheapest     (so far)                 (the optimism)
solution
```

A\* expands the node with the lowest `f(n)`. It's the **best-known path-finding algorithm** — used in maps, games, robotics, EVERYWHERE.

#### Algorithm
1. Place starting node in OPEN.
2. If OPEN is empty → return failure.
3. Pick node n with smallest `f(n) = g(n) + h(n)`. If goal → return success.
4. Otherwise: expand n, push n to CLOSED. For each successor n':
   - If n' not in OPEN/CLOSED: compute f(n'), add to OPEN.
   - If n' already in OPEN/CLOSED with worse g: update via back-pointer.
5. Goto step 2.

#### Worked example

```
Graph:
                S
              /   \
            1/     \10
            A       G(goal)
          /  \
        2/    \1
        B      C
      5/        3\        4
      D          D  ─→  G
     /          /
   2/         2/
   G         G

Heuristic h(n):  S=5, A=3, B=4, C=2, D=6, G=0

Init: OPEN={(S, f=5)}
Iter1: expand S → A(g=1,h=3,f=4), G(g=10,h=0,f=10). OPEN={A:4, G:10}.
Iter2: expand A (lowest f=4) → C(g=2,h=2,f=4), B(g=3,h=4,f=7).
       OPEN={C:4, B:7, G:10}.
Iter3: expand C → G via C: g=2+3=5,f=5. D via C: g=2+3=5,h=6,f=11.
       OPEN={G(via C):5, B:7, D:11, G:10 (via S)}.
Iter4: expand G (via S→A→C→G, f=5) → goal! Path = S→A→C→G, cost = 6.
```

#### Properties

| Property | Status |
|----------|--------|
| Completeness | ✓ Yes — if branching factor finite and step cost positive |
| Optimality | ✓ Yes — **iff h is admissible (tree search) or consistent (graph search)** |
| Time | `O(b^d)` |
| Space | `O(b^d)` ← the main weakness |

#### Two conditions for A* optimality
1. **Admissible** — `h(n) ≤ h*(n)` (never overestimates). Required for tree-search optimality.
2. **Consistency** (also called *monotonicity*) — for every edge n → n' with cost c: `h(n) ≤ c + h(n')`. Required for **graph-search** optimality. (Triangle-inequality-like.)

#### A\* points to remember
- Returns the path that occurs first.
- Efficiency depends on **quality of heuristic**.
- Expands all nodes with `f(n) < C*` (cost of optimal solution).

#### Advantages / Disadvantages
- ✓ The best general-purpose algorithm.
- ✓ Optimal and complete.
- ✓ Solves complex problems.
- ✗ Doesn't always produce the shortest path if h isn't admissible.
- ✗ **Memory hog** — keeps all generated nodes.
- ✗ Some complexity issues.

#### Larger A* example (showing back-propagation)

```
Find optimal cost path from A to J.
Edge labels = step costs. Node labels = h(n).
                A(10)
               / | \
              6  3  ...
            B(8) F(6)
           /  \    /  \
          2    3 ...
        ...

Step1: From A, B has f = 6+8=14, F has f = 3+6=9. Pick F. Path: A→F.
Step2: From F, G has f=(3+1)+5=9, H has f=(3+7)+5=13. Pick G. Path: A→F→G.
Step3: From G, I has f=(3+1+3)+1=8. Pick I. Path: A→F→G→I.
Step4: From I, options: E(15), H(12), J(10). J is least → goal!
        Final path: A→F→G→I→J, total cost = 3+1+3+3 = 10.
```

> **Intuition (mantra):** *"A\* is what you get when you give UCS a sense of direction."* It's optimal because:
> - `g(n)` keeps it honest about what's been spent,
> - `h(n)` (admissible) keeps it from overcommitting to bad paths.

#### Comparing UCS, Greedy, A*

| Algorithm | Uses | Behaviour |
|-----------|------|-----------|
| UCS | g(n) only | Optimal but blind — explores in all directions equally |
| Greedy | h(n) only | Fast but can be wrong — chases the heuristic |
| **A\*** | g(n) + h(n) | Optimal AND directed — best of both worlds |

---

## 17. HILL CLIMBING (LOCAL SEARCH)

> Step away from BFS/DFS/A*. **Local search** doesn't keep a tree — only the current state.

### Intuition
Imagine you're hiking blindfolded. You can feel the slope. **You always step uphill.** Stop when no neighbour is higher. Simple, memory-efficient.

### Definition
- A **local search** algorithm.
- Continuously moves in direction of **increasing value/elevation** to find the **peak** (best solution).
- Terminates when no neighbor has a higher value.
- Used for **optimization** problems (e.g., **Traveling Salesman**).
- Also called **greedy local search** — only looks at immediate neighbour, not beyond.
- A node has **state** + **value**.
- **Doesn't maintain a search tree** — only one current state.

### Features
- **Generate-and-test variant** — produces feedback to decide direction.
- **Greedy approach** — always move where it optimizes cost.
- **No backtracking** — doesn't remember previous states.

### State-Space Diagram (the famous "landscape")

```
   Objective function
         ^
         |     /\  Global Maximum
         |    /  \
shoulder___  /    \
         |  /      \      Local maximum
         | /        \    /\   __ flat local max
         |/          \  /  \_/
         |        ^   \/      \
         |   Current state            
         +─────────────────────────► State space
```

Key terms:
| Term | Meaning |
|------|---------|
| **Local Maximum** | Better than neighbors but lower than global max |
| **Global Maximum** | Best state in entire space (highest objective) |
| **Current state** | Where the agent is now |
| **Flat local maximum** | Plateau where all neighbors equal current |
| **Shoulder** | Plateau region with an uphill edge |

### Three types of Hill Climbing

#### 1. Simple Hill Climbing
- Evaluate **one neighbor at a time**, accept the first better one.
- Less time-consuming, less optimal, no guarantee.

**Algorithm:**
```
Step 1: Evaluate initial state. If goal → return success.
Step 2: Loop until solution or no operators left:
Step 3:   Apply an operator → new state.
Step 4:   If new state is goal → return success.
          Else if better → set as current state.
          Else → return to step 2 (try another).
Step 5: Exit.
```

#### 2. Steepest-Ascent Hill Climbing
- Evaluate **ALL neighbors**, move to the **best** one.
- More time-consuming, better solution.

**Algorithm:**
```
Step 1: Evaluate initial state. If goal → return.
Step 2: Loop until solution or current state stops changing:
        Let SUCC = best successor found so far.
        For each operator applicable to current:
            Apply → new state. Evaluate.
            If goal → return.
            Else if better than SUCC → set SUCC = new state.
        If SUCC > current → set current = SUCC.
Step 3: Exit.
```

#### 3. Stochastic Hill Climbing
- Pick a **random** neighbor.
- Decide whether to accept it as new state.
- Doesn't examine all neighbors.

### Three problems with Hill Climbing

#### 1. Local Maximum
- A peak that's better than neighbors but worse than the global max.
- **Solution:** **Backtracking** — keep a list of promising paths so the algorithm can backtrack and explore alternatives.

#### 2. Plateau
- Flat region where all neighbors are equal — no clear direction to move.
- **Solution:** Take **big or very small steps** to escape — randomly jump to a far-away state to find a non-plateau region.

#### 3. Ridges
- A region higher than its surroundings but with a slope (can't reach in one move; you'd have to move diagonally).
- **Solution:** **Bidirectional search**, or moving in different directions.

> **Intuition:** Hill climbing is fast and memory-cheap, but it's myopic. It will happily settle on the first hill it finds even if Mt. Everest is right next door.

---

## 18. SIMULATED ANNEALING

### Intuition (the genius idea)
Hill climbing gets stuck on local maxima. Pure random search is complete but inefficient. **What if we mostly go uphill, but sometimes accept a downhill move?**

That "sometimes" is the trick. By **occasionally going downhill**, we escape local maxima — and the catch is we do it less often as time goes on, so we eventually settle on a high peak.

### The metallurgy origin
**Annealing** = a metallurgy process. Heat metal/glass to a high temperature, then **cool gradually** to allow atoms to settle into a low-energy crystalline state.

Why gradual cooling? At high temp, atoms move freely (escape bad configurations). As temp drops, they're forced to settle into stable, low-energy positions.

Simulated annealing applies the same idea to optimization.

### How it works
1. At each step, pick a **random move** (not the best, like in hill climbing).
2. If the random move **improves** the state → accept it.
3. If it **worsens** the state → **accept with some probability** (less than 1).
4. The probability of accepting a bad move **decreases over time** (as "temperature" cools).
5. End up at a high-quality solution.

### Why it works
- Initially: high temp → accept bad moves easily → explore freely.
- Later: low temp → only accept good moves → converge.
- This combination yields **both efficiency and completeness** — what plain hill climbing lacked.

> **Intuition mantra:** "Be exploratory when young, refined when old." Simulated annealing literally implements this.

---

## 19. AO* ALGORITHM (AND-OR Graphs)

### Intuition
Until now: every node had ONE goal. Reaching the goal = reaching it via *one* path.

But many real problems are **divide-and-conquer** — you decompose them into sub-problems that **all** must be solved. Example: To "Get a bike", you can:
- **OR option 1:** Steal a bike.
- **OR option 2:** Get money **AND** Buy a bike. ← BOTH must succeed!

This is an **AND-OR graph**:
- **OR node** — choice between alternatives (need only one to succeed).
- **AND node** — decomposition (ALL children must succeed).

The arc connecting AND-children is drawn with a **curved line** (the "AND arc").

### What AO* solves
A search graph where some arcs are AND-arcs. Useful for:
- **Planning** (sub-goals depend on each other).
- **Game strategy**.
- **Automated reasoning** (proof by combining lemmas).

### A* vs AO*

| | A* | AO* |
|--|-----|-----|
| Best for | Pathfinding, shortest path | Sub-goal decomposition |
| Graph type | OR graph | AND-OR graph |
| Use case | Maps, navigation | Planning, game trees, proofs |

### How AO* works
- Has AND nodes (need all children solved) and OR nodes (need any one solved).
- Uses heuristic `h(n)` — minimum cost to solve from n.
- Edge cost `g(n) = 1` (often).
- For OR node: pick the child with minimum cost.
- For AND node: include cost of ALL children.
- After expanding deeper, **back-propagate** revised costs upward (correct upper-level estimates).

### Worked example 1

```
                S
            1 / 1 \ 1
             A   B   C
        1 / 1\         1/ 1\
         D   E         F   G
         |
         H
h: A=7, B=12, C=13, D=5, E=6, F=5, G=7
```

**Forward propagation:**
- Path 1: f(S→A→B's path through A): not directly clear; given OR/AND.
- Path 1: f(S-A-B) = 1 + 1 + 7 + 12 = 21 (going S→A then S→B costs that combined? Actually here path is via A having children... we go with given lecture):
  - f(S-A-B) = 1+1+7+12 = 21
  - f(S-C) = 1+13 = 14
- min(21, 14) = 14 → pick C.

**C is an AND node** → must include both successors:
- f(C-F-G) = 1+1+5+7 = 14 → revised cost of C = 14 → revised cost f(S-C) = 1+14 = 15.

**Now explore A:**
- f(A-D) = 1+5 = 6, f(A-E) = 1+6 = 7. A is OR → pick min = D, cost 6. So h(A) revised to 6.
- D has only child H: f(D-H) = 1+2 = 3. So h(D) revised to 3 → h(A) revised to f(A-D-H) = 1+3 = 4.
- Now f(S-A-B) = 1+1+4+12 = 18 (revised).

**Compare:** f(S-A-B) = 18 vs f(S-C) = 15.
**Optimal cost = 15** via S-C-F-G.

### Worked example 2

```
                A
        1 / 1 \ 1
        B(5)  C(3)   D(4)        ← B is OR, (C-D) is AND
       /  \      |\        |
     E(10) F(11) G(3) H(0) I(0)  J(1)
```

**Forward propagation:**
- OR side P(A-B) = g(B) + h(B) = 1 + 5 = 6.
- AND side P(A-C-D) = g(C)+h(C)+g(D)+h(D) = 1+3+1+4 = 9.

**Reaching last level + back-propagation:**
- B's successors: P(B-E) = 1+10 = 11, P(B-F) = 1+11 = 12 → pick E.
- Updated h(B) = 11. Updated P(A-B) = 1+11 = 12.

**Compare updated:** P(A-C-D) = 9 < P(A-B) = 12 → continue on A-C-D path.

**Explore C-side:**
- C is OR: P(C-G) = 1+3 = 4, AND P(C-H-I) = 1+0+1+0 = 2. Updated h(C) = 2.
- D's only successor: P(D-J) = 1+1 = 2. Updated h(D) = 2.
- Updated P(A-C-D) = 1+2+1+2 = 6.

**Final:** P(A-C-D) = 6 < P(A-B) = 12. **Optimal cost = 6** via path A→C→{H,I} AND A→D→J.

> **Intuition:** AO* = A* but with the ability to say "this node requires *all* its children to be solved". Used heavily in **planning systems**.

---

## 20. MEANS-ENDS ANALYSIS (MEA)

### Intuition
Forward search starts at start, works toward goal. Backward search does the opposite. **MEA mixes both** — for big problems, it's smarter to:
1. Solve the **major part** of the problem (close the big gap).
2. Then **come back** and solve the smaller sub-problems that arise.

This is how *humans* actually solve problems. ("First make a rough outline, then fill in the details.")

### Definition
- **Means-Ends Analysis** = problem-solving technique used in AI for **limiting search**.
- A **mixture of forward and backward** search.
- Centered on **evaluating the difference between current state and goal state**, then applying operators that reduce that difference.

### How MEA works
1. **Evaluate the difference** between Initial and Final states.
2. **Select operators** that can be applied for each difference.
3. **Apply operator** at each difference → reduces difference between current and goal.
4. Repeat until no difference (goal achieved).

### Operator Subgoaling
Sometimes the operator we want to apply has **preconditions** that aren't satisfied in the current state. Solution: create a **sub-problem** to first satisfy those preconditions. This kind of **backward chaining** — operators chosen first, then sub-goals set up to enable them — is called **Operator Subgoaling**.

### MEA Algorithm
Let `CURRENT` = current state, `GOAL` = goal state.

```
Step 1: Compare CURRENT to GOAL.
        If no differences → return Success and Exit.

Step 2: Else, select the most significant difference and reduce it:
        a) Select a new operator O applicable to current difference.
           If no such operator → signal Failure.
        b) Attempt to apply O to CURRENT. Describe two states:
             O-Start  : state in which O's preconditions are satisfied.
             O-Result : state that would result if O were applied at O-Start.
        c) If both:
             FIRST-PART  ← MEA(CURRENT, O-Start)   (recursive)
             LAST-PART   ← MEA(O-Result, GOAL)     (recursive)
           are successful → Signal Success.
           Return result of combining FIRST-PART, O, LAST-PART.
```

### Visual Example
**Operators available:** Move, Delete, Expand.

```
INITIAL STATE          GOAL STATE
┌─────────┐            ┌─────────┐
│   ●     │            │      ◆  │  ← big diamond outside
│  ◯◆     │            │  ◯      │
│  (small)│            │         │
└─────────┘            └─────────┘
   small ◆ inside ○      empty ○, big ◆ outside
```

**Step 1:** Differences:
- Initial has a black dot (●), goal doesn't.
- In initial, ◆ is *inside* the circle. In goal, ◆ is *outside*.
- ◆ is small in initial, big in goal.

**Step 2:** Apply **Delete** operator → remove the dot.
**Step 3:** Apply **Move** operator → move ◆ outside the circle.
**Step 4:** Apply **Expand** operator → make ◆ bigger.

Final state matches goal. ✓

> **Intuition:** MEA = "What's the biggest difference between where I am and where I want to be? Pick the action that shrinks that difference. Repeat."

---

## 21. COMPARISON SUMMARY TABLE — ALL ALGORITHMS

| Algorithm | Type | Data Structure | Complete? | Optimal? | Time | Space |
|-----------|------|----------------|-----------|----------|------|-------|
| **BFS** | Uninformed | FIFO Queue | ✓ | ✓ (uniform cost) | O(bᵈ) | O(bᵈ) |
| **DFS** | Uninformed | Stack | ✓ (finite) | ✗ | O(bᵐ) | O(b·m) |
| **DLS** | Uninformed | Stack | ✓ (if soln ≤ ℓ) | ✗ | O(b^ℓ) | O(b·ℓ) |
| **UCS** | Uninformed | Priority queue (g) | ✓ | ✓ | O(b^(1+C*/ε)) | O(b^(1+C*/ε)) |
| **IDDFS** | Uninformed | Stack | ✓ | ✓ (uniform) | O(bᵈ) | O(b·d) |
| **Bidirectional** | Uninformed | Two frontiers | ✓ | ✓ (BFS-based) | O(b^(d/2)) | O(b^(d/2)) |
| **Greedy Best-First** | Informed | Priority queue (h) | ✗ | ✗ | O(bᵐ) | O(bᵐ) |
| **A\*** | Informed | Priority queue (g+h) | ✓ | ✓ (admissible h) | O(b^d) | O(b^d) |
| **Hill Climbing** | Local | Current state only | ✗ | ✗ | O(∞) worst | O(1) |
| **Simulated Annealing** | Local | Current state only | ✓ (in limit) | ✓ (in limit) | depends | O(1) |
| **AO\*** | Informed (AND-OR) | Tree with AND/OR nodes | ✓ | ✓ (admissible h) | varies | varies |
| **MEA** | Hybrid | Recursive | depends | depends | depends | depends |

### Memory anchor (mnemonic)
- **BFS** = Big memory, Best (shallowest) Solution.
- **DFS** = Down (deep) Fast, Skinny memory, no guarantee.
- **UCS** = Use Costs.
- **IDDFS** = Iteratively Deepening = "BFS quality at DFS memory cost".
- **Greedy** = Goes by gut feeling (h) — fast but myopic.
- **A\*** = All-star — uses g + h, is the king.
- **Hill Climbing** = Always Higher, always greedy. Stuck easily.
- **Simulated Annealing** = Sometimes downhill. Escapes traps.
- **AO\*** = AND-OR graphs. Decomposition.
- **MEA** = Means-Ends — like a human, fix biggest gap first.

---

## QUICK REVISION — ONE-LINER PER TOPIC

1. **AI** = machines doing tasks normally needing human intelligence (McCarthy, 1956).
2. **Intelligence** = learning + problem-solving + reasoning + perception + language.
3. **Reasoning**: deductive (certain, math) vs inductive (probable, science).
4. **AI levels**: Narrow (now), General (theoretical), Super (sci-fi).
5. **AI ⊃ ML ⊃ DL**.
6. **Supervised** (labels), **Unsupervised** (no labels), **Reinforcement** (rewards).
7. **Regression** = continuous output. **Classification** = discrete classes.
8. **Clustering** = group similar (unsupervised). **Classification** = assign known label (supervised).
9. **Underfit** = too simple. **Overfit** = memorized noise. **Goldilocks** = right complexity.
10. **Agent** = perceives via sensors, acts via actuators/effectors.
11. **PEAS** = Performance, Environment, Actuators, Sensors.
12. **Agent types**: Simple Reflex → Model-based → Goal-based → Utility-based → Learning.
13. **Rational agent** = does the right action to maximize performance measure.
14. **Search problem** = (states, actions, transitions, start, goal-test, path-cost).
15. **Search properties** = completeness, optimality, time, space.
16. **BFS** = level by level (queue). Complete, optimal (uniform cost), memory-heavy.
17. **DFS** = goes deep first (stack). Memory-cheap, can loop, not optimal.
18. **DLS** = DFS with depth limit. Cures DFS's loop problem.
19. **UCS** = expand cheapest path so far. Optimal.
20. **IDDFS** = repeated DLS with growing limit. Best of BFS+DFS.
21. **Bidirectional** = search from both ends, meet in middle. Way fewer nodes.
22. **Heuristic h(n)** = estimate of cost to goal. **Admissible** if h ≤ true cost.
23. **Greedy Best-First** = lowest h(n). Fast, NOT optimal.
24. **A\*** = lowest g(n)+h(n). Optimal if h admissible. The king.
25. **Hill Climbing** = always step uphill. Gets stuck on local maxima, plateaus, ridges.
26. **Simulated Annealing** = sometimes accept bad moves; less often as time passes. Escapes traps.
27. **AO\*** = A\* but for AND-OR graphs. AND = all children needed; OR = any one.
28. **MEA** = pick biggest difference between current and goal, apply operator that shrinks it. Mix of forward + backward.

---

## EXAM-READY TIPS

- **A\* questions:** practice computing f(n) = g(n) + h(n) at every node. List OPEN/CLOSED at each step.
- **Greedy questions:** identical structure to A* but only use h(n).
- **BFS/DFS questions:** show the queue/stack contents at each step.
- **Hill Climbing questions:** state-space landscape — identify global vs local max, plateau, ridge.
- **AO\* questions:** clearly distinguish AND nodes (sum all children) from OR nodes (pick min child). Always do **back-propagation** of revised costs.
- **MEA questions:** list operators, list differences in priority order, show how each operator removes a specific difference.
- **Comparison questions:** memorize the big table at section 21.

---

*End of Unit 1. Tell me when you're ready for Unit 2 (Knowledge Representation & Inference) and I'll do the same treatment.*
