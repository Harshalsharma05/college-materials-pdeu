# UNIT 3 — Neural Networks

> **Syllabus coverage:** Characteristics of Neural Networks, Historical Development of Neural Networks Principles. Artificial Neural Networks: Terminology, Models of Neuron, Topology, Basic Learning Laws, Pattern Recognition Problem, Basic Functional Units, Pattern Recognition Tasks by the Functional Units.

> **How to read this:** Each section starts with the **intuition** ("why does this exist?"), then the math, then a worked example. Neural networks look complex but everything boils down to **3 ideas**: (1) take inputs, multiply by weights, add a bias, pass through a non-linear function. (2) Compare output to truth → loss. (3) Tweak weights using gradients to reduce loss. Repeat. That's it. Everything else is engineering on top of these three.

---

## TABLE OF CONTENTS

1. [The Big Picture — AI ⊃ ML ⊃ DL ⊃ Neural Networks](#1-big-picture)
2. [Biological Neural Networks (BNN)](#2-bnn)
3. [Characteristics of Biological Neurons](#3-bnn-characteristics)
4. [Artificial Neural Networks (ANN) — basics](#4-ann-basics)
5. [BNN vs ANN — the mapping](#5-bnn-vs-ann)
6. [History of Neural Networks](#6-history)
7. [The Six Jars of Deep Learning — your master framework](#7-six-jars)
8. [Jar 1: Data](#8-data)
9. [Jar 2: Task](#9-task)
10. [Jar 3: Model](#10-model)
11. [Jar 4: Loss Function](#11-loss)
12. [Jar 5: Learning Algorithm](#12-learning)
13. [Jar 6: Evaluation](#13-evaluation)
14. [Common ANN Terminology](#14-terminology)
15. [Effect of Weights and Bias — what they actually do](#15-weights-bias)
16. [McCulloch-Pitts (MP) Neuron — the very first model](#16-mp-neuron)
17. [Problems with MP Neuron](#17-mp-problems)
18. [Perceptron — adding weights](#18-perceptron)
19. [MP Neuron vs Perceptron](#19-mp-vs-perceptron)
20. [Linearly Separable problems (and XOR)](#20-linearly-separable)
21. [Network Topologies / Connections](#21-topologies)
22. [5 types of network architectures](#22-architectures)
23. [Learning Rules — overview](#23-learning-rules)
24. [Hebbian Learning Rule + AND-gate worked example](#24-hebbian)
25. [Perceptron Learning Rule + worked example](#25-perceptron-learning)
26. [Gradient Descent — intuition](#26-gradient-descent)
27. [Delta Learning Rule (Widrow–Hoff)](#27-delta)
28. [Backpropagation Network](#28-backprop)
29. [Activation Functions — full coverage](#29-activations)
30. [Loss Functions — full coverage](#30-loss-functions)
31. [Optimization Algorithms (GD, SGD, MB-SGD, Momentum, NAG, Adagrad, RMSProp, Adam)](#31-optimizers)
32. [Parameter Tuning — the engineering knobs](#32-tuning)
33. [Pattern Recognition Problem](#33-pattern-recognition)
34. [Components of a Pattern Recognition System](#34-pr-components)
35. [Good vs Bad Features + Feature Properties](#35-features)
36. [Cheat Sheet — everything in one page](#36-cheat-sheet)

---

<a id="1-big-picture"></a>
## 1. THE BIG PICTURE — AI ⊃ ML ⊃ DL ⊃ Neural Networks

### Intuition first

Three nested circles:
- **Artificial Intelligence (AI)** — the largest circle. Programs that learn and reason like humans (broad goal).
- **Machine Learning (ML)** — algorithms that learn from data without being explicitly programmed.
- **Deep Learning (DL)** — a subset of ML that uses **artificial neural networks** with many layers ("deep" = many layers).

Neural networks are the **engine** that powers most modern DL.

> **Key insight:** Traditional programming = `Program (rules) + Data → Output`. Machine learning **flips this**: `Data + Output (examples) → Program (rules)`. Deep learning is just ML where the "rules" are encoded in a deep neural net.

---

<a id="2-bnn"></a>
## 2. BIOLOGICAL NEURAL NETWORKS (BNN)

### The biological neuron

A **neuron** is a special biological cell that processes information. There are ~86 billion neurons in your brain, each connected to thousands of others. The neural network in your head is the inspiration for ANNs.

### 4 key parts of a biological neuron

| Part | What it does | Analogy |
|------|--------------|---------|
| **Dendrites** | Tree-like branches that **receive** information from other neurons | The "ears" of the neuron |
| **Soma** (cell body) | **Processes** information from dendrites | The "brain" of the neuron |
| **Axon** | Long cable that **sends** information out | The "wire" carrying the signal |
| **Synapse** | Connection between an axon and another neuron's dendrites | The "junction" |

### The flow
Other neurons → **Dendrites** (receive) → **Soma** (process) → **Axon** (send) → **Synapse** (transmit) → next neuron.

> **Intuition:** A neuron is essentially a tiny decision-making cell. It collects signals from many others, processes them, decides whether to "fire," and if so, sends its own signal forward.

---

<a id="3-bnn-characteristics"></a>
## 3. CHARACTERISTICS OF BIOLOGICAL NEURONS

These 6 properties motivated the ANN design:

| # | Characteristic | Meaning |
|---|---------------|---------|
| 1 | **Non-linearity** | Neuron's response is non-linear — small change in input can cause big change in output (firing) |
| 2 | **Input-output Mapping** | Maps a set of inputs to a corresponding output |
| 3 | **Adaptability** | Can adapt connection strengths over time → **learning** |
| 4 | **Evidential Response** | Doesn't give a binary yes/no — gives a *degree of confidence* |
| 5 | **Fault Tolerance** | If some neurons die, the network still works (graceful degradation) |
| 6 | **Massively Parallel Computing** | All neurons can fire simultaneously — not sequential |

> **Why it matters:** ANNs aim to capture all 6 properties — that's what makes them powerful. Even though we're nowhere near brain-level performance, these are the design goals.

---

<a id="4-ann-basics"></a>
## 4. ARTIFICIAL NEURAL NETWORKS (ANN) — basics

### Definition
**ANNs** = computing systems (mathematical functions) inspired by biological neural networks. The basic unit is the **artificial neuron** — also called a "node" or "unit."

### A single artificial neuron has 3 parts

```
Inputs → [Σ Sum] → [f Activation] → Output
```

1. **Input transformation** — usually multiply each input by its weight, then sum.  
   `z = Σᵢ wᵢ·xᵢ + b`
2. **Activation function** — applies a non-linear transformation to z.  
   `a = f(z)` — examples: Threshold, Linear, Saturated linear, Sigmoid, Tanh, ReLU.
3. **Output transformation** — usually just linear (passes a forward).

### Weights — what they do
Weights amplify or dampen inputs:
- If input = 1 and weight = 0.2 → contribution = 0.2 (dampened).
- If input = 1 and weight = 5 → contribution = 5 (amplified).
- A negative weight inverts the signal's effect.

### A multi-layer ANN
```
[Input layer] → [Hidden layer 1] → [Hidden layer 2] → ... → [Output layer]
```
- **Input layer:** just receives raw data; no computation.
- **Hidden layers:** do the heavy lifting (feature transformations).
- **Output layer:** produces the final answer.

> **Intuition:** Each hidden layer learns a more abstract representation of the input. Layer 1 might detect edges in an image; layer 2 → corners; layer 3 → shapes; etc. "Deep" learning is about *stacking* many such transformations.

---

<a id="5-bnn-vs-ann"></a>
## 5. BNN vs ANN — the mapping

| Biological NN | Artificial NN |
|---------------|---------------|
| Soma | Node |
| Dendrites | Input |
| Synapse | Weights / Interconnections |
| Axon | Output |

ANNs *abstract* the biology — they're not literal simulations of brains. They borrow the architecture (interconnected processing units) but use mathematics, not chemistry, to make decisions.

---

<a id="6-history"></a>
## 6. HISTORY OF NEURAL NETWORKS — quick timeline

| Year | Milestone |
|------|-----------|
| **1943** | McCulloch & Pitts publish the first mathematical neuron model (using electrical circuits). |
| **1949** | Donald Hebb, *The Organization of Behavior* — neural pathways strengthen each time used (Hebbian learning). |
| **1950s** | Nathaniel Rochester (IBM) leads first attempt to simulate a neural network. |
| **1956** | Dartmouth Summer Research Project — coined "Artificial Intelligence." |
| **1957** | John von Neumann suggests imitating neurons via telegraph relays / vacuum tubes. |
| **1958** | Frank Rosenblatt invents the **Perceptron** — oldest neural network still in use today. |
| **1959** | Bernard Widrow & Marcian Hoff develop ADALINE & MADALINE — first NN applied to a real-world problem (echo cancellation in phones). |
| **1969** | Marvin Minsky & Seymour Papert publish *Perceptrons* — show that perceptrons can't solve XOR → caused first "AI winter." |
| **1981** | Progress halted due to unfulfilled fears, lost funding. |
| **1982** | John Hopfield presents the **Hopfield network** — revives interest. US-Japan Joint Conference on Cooperative Neural Networks; Japan announces 5th-Generation effort, restarting US funding. |
| **1985** | American Institute of Physics begins annual *Neural Networks for Computing* meeting. |
| **1997** | Schmidhuber & Hochreiter propose **LSTM** (recurrent NN with memory). |
| **1998** | Yann LeCun publishes *Gradient-Based Learning Applied to Document Recognition* — applies CNNs at scale. |
| **NOW** | NNs are everywhere: Google, Tesla, ChatGPT, every smartphone. |

> **Lesson:** The field has had several boom-and-bust cycles. The 1969 perceptron limitation winter ended only when **multi-layer networks + backpropagation** showed up in the 1980s. We're in the 4th boom now (deep learning since ~2012).

---

<a id="7-six-jars"></a>
## 7. THE SIX JARS OF DEEP LEARNING — your master framework

This is the **most important framework** in this unit. Every deep learning problem can be broken into 6 ingredients ("jars"):

| Jar | What it answers | Example |
|-----|-----------------|---------|
| 🍯 **Data** | What data do we have? | Images of dogs, scans, reviews |
| 🍯 **Task** | What do we want to do? | Classify, regress, generate, cluster |
| 🍯 **Model** | What's the mathematical formula approximating the task? | Linear, polynomial, neural net |
| 🍯 **Loss** | How wrong is our model? | MSE, Cross-entropy |
| 🍯 **Learning** | How do we adjust the model to reduce loss? | Gradient descent, Adam |
| 🍯 **Evaluation** | How well did we do? | Accuracy, Precision, Recall |

> **Intuition:** Whenever you face a DL problem, ask: *"What do I have for each jar?"* If you can fill all six, you have a complete pipeline.

The 3 mathematical foundations behind all of these are: **Linear Algebra, Probability, Calculus**.

---

<a id="8-data"></a>
## 8. JAR 1: DATA

### What is "data"?
Anything you can encode as **numbers**. Images, text, audio, video — everything becomes a vector (or matrix) of numbers. Real-world data is typically **high-dimensional** (in ℝⁿ).

```
Image  → [1.3, -4.3, 2.1, ..., 8.9]   (each pixel is a number)
Text   → [2.6,  7.9, -0.3, ..., 9.4]  (each word/char is encoded)
Audio  → [8.5,  2.1, -6.3, ..., 11.8]
```

### Data Curation
You can get data from:
- Pre-built sources (Google AI, Kaggle, UCI ML Repository, data.gov.in)
- Crowdsourcing (Amazon Mechanical Turk, Dataturks, Figure Eight)
- Custom collection (your own labeling)

### Data Augmentation — making more from less

**Problem:** DL needs *huge* amounts of data, but collecting millions of images is often infeasible.

**Solution: Data Augmentation** — transform existing data to create variations.

> Crucially, you don't collect new data — you **transform** what you have.

#### 5 common augmentation operations
| Operation | What it does |
|-----------|--------------|
| **Rotation** | Rotate the image by a chosen angle |
| **Zooming** | Zoom in or out |
| **Cropping** | Take a sub-region |
| **Flipping** | Horizontal or vertical flip |
| **Brightness change** | Lighter / darker — handles different lighting conditions |

> **Intuition:** A cat is still a cat whether it's flipped or rotated. Augmentation forces the model to learn the *concept* "cat" rather than memorize specific pixel arrangements. This dramatically reduces overfitting.

---

<a id="9-task"></a>
## 9. JAR 2: TASK

### What's a task?
A specific input → output mapping you want the model to learn.

### Common tasks (with examples)

| Task type | Description | Example |
|-----------|------------|---------|
| **Classification** | Map input to a discrete label | Image → "dog" / "cat" / "bird" |
| **Regression** | Map input to a real-valued number | House features → price |
| **Clustering** | Group similar inputs (no labels) | Group similar customers |
| **Generation** | Create new data | Generate a face that doesn't exist |
| **Description-to-spec** | Convert free text to structured data | Phone listing → tech spec table |
| **Image identification** | Identify people / activities | "This is Shahrukh Khan eating" |

### Supervised vs Unsupervised
- **Supervised:** data has labels (x, y). Used for classification, regression.
- **Unsupervised:** data has no labels (just x). Used for clustering, generation.

> **Rule of thumb:** Discrete output → classification. Continuous output → regression. No output (just patterns) → unsupervised.

---

<a id="10-model"></a>
## 10. JAR 3: MODEL

### Definition
A **model** is the mathematical formula `ŷ = f̂(x)` that approximates the true (unknown) relation `y = f(x)`. The hat (^) means "approximation."

### Choosing the model
The choice depends on how complex the data is. As you add complexity, you can fit more wiggly patterns.

```
ŷ = mx + c               (linear — straight line)
ŷ = ax² + bx + c         (quadratic — parabola)
ŷ = ax³ + bx² + cx + d   (cubic)
…
ŷ = ax²⁵ + bx²⁴ + … + cx + d  (very high-degree polynomial)
```

The textbook example shows: with **linear**, the line totally misses the wavy pattern; with **quadratic**, you get the bowl shape; with **degree-25 polynomial**, you can hug the data closely.

### Bias-Variance trade-off (intuition)
- **Too simple model:** underfits (high bias). Linear line on a sine curve.
- **Too complex model:** overfits (high variance). Wiggly degree-25 polynomial on noise.
- **Sweet spot:** generalizes — captures the pattern without memorizing noise.

> Neural networks are essentially **very flexible function approximators**. With enough neurons and layers, they can approximate *any* continuous function (Universal Approximation Theorem).

---

<a id="11-loss"></a>
## 11. JAR 4: LOSS FUNCTION

### Why we need loss
We have multiple candidate models. How do we pick the best? **Loss** = a number that measures how wrong the model is.

### Common loss functions

| Loss | Formula | When to use |
|------|---------|-------------|
| **Squared Error (MSE)** | `L = Σᵢ (yᵢ − ŷᵢ)²` | Regression (continuous output) |
| **Cross-Entropy** | `L = −Σᵢ yᵢ log(ŷᵢ)` | Classification |
| **KL Divergence** | similar to cross-entropy | Distribution comparison |

### Worked example
Three models predict y = 0.24, 0.08, 0.12, 0.36 for some xs.

```
ℒ₁ = Σ(yᵢ − f̂₁(xᵢ))² = 1.38
ℒ₂ = Σ(yᵢ − f̂₂(xᵢ))² = 2.02
ℒ₃ = Σ(yᵢ − f̂₃(xᵢ))² = 2.34
```

Lower is better → model 1 wins.

> **Intuition:** Loss is your model's report card. Lower = better student. The whole point of training is to **drive loss → 0** (or as low as possible while still generalizing).

---

<a id="12-learning"></a>
## 12. JAR 5: LEARNING ALGORITHM

### The challenge
Given:
- A model `ŷ = ax₁² + bx₂³ + cx₃²`
- A loss `ℒ = Σ(yᵢ − f̂(xᵢ))²`

How do we **find the values of a, b, c** that minimize ℒ?

**Brute force search:** try all combinations. Infeasible — for even 3 parameters with 100 values each, that's 1 million tries. With millions of parameters (real NNs), forget it.

### Solution: optimization solvers
- **Gradient Descent (GD)** — the foundational one (§26)
- **Adagrad, RMSProp, Adam** — smarter modern variants (§31)

These all use **gradients** (calculus derivatives) to figure out which direction to nudge parameters to reduce loss.

---

<a id="13-evaluation"></a>
## 13. JAR 6: EVALUATION

### Evaluation vs Loss — they're different!

| Aspect | Loss | Evaluation |
|--------|------|-----------|
| What | Internal — how the model trains | External — how good is the final model |
| Differentiable? | Must be (so we can compute gradients) | Doesn't have to be |
| Examples | MSE, cross-entropy | Accuracy, Precision, Recall, F1 |

> Example: a self-driving car predicts "Brake/Go" + "is it a Dog?". Loss tells the model how to adjust weights; **evaluation** is "did we hit the brake correctly when there's a dog in the road?" — that's what humans care about.

### Common evaluation metrics

#### Top-1 Accuracy
You predict ONE class per sample. Compare to truth.
```
Sample     True   Predicted   Correct?
1          1      1           ✓
2          2      3           ✗
3          3      1           ✗
4          4      4           ✓
5          5      5           ✓
6          3      2           ✗
7          5      5           ✓

Accuracy = 4/7 = 0.55 → 55%
```

#### Top-3 Accuracy
You predict the top 3 most likely classes. Correct if true class appears anywhere in top 3.
```
Top-3 Accuracy = 6/7 = 0.86 → 86%
```

> Top-K is useful when there's a "next-best guess" tolerance — e.g., recommending products: if your top recommendation is wrong but #2 is right, that's still a win.

### Other metrics
- **(Top-K) Accuracy**
- **Precision, Recall, F1-score** (for imbalanced classes)
- (more in advanced sections)

---

<a id="14-terminology"></a>
## 14. COMMON ANN TERMINOLOGY (memorize these!)

| Term | Meaning |
|------|---------|
| **Sample** | A single row of a dataset (one input + label) |
| **Epoch** | One full pass through the entire training set |
| **Batch** | The number of samples used to compute one parameter update |
| **Learning rate (η)** | A small number ∈ (0, 1] controlling how big a step we take when updating weights |
| **Cost / Loss function** | Difference between predicted and actual value |
| **Weights / Bias** | The learnable parameters; weights scale inputs, bias shifts the activation |

### Quick comparison: the 3 batch sizes

| Algorithm | Steps per epoch | Pros | Cons |
|-----------|-----------------|------|------|
| **Batch GD** | 1 | Most stable | Slow; lots of memory |
| **SGD** | N (every sample) | Fast updates | Very noisy |
| **Mini-Batch GD** | N/B | Best of both | Need to tune B |

(N = total points, B = mini-batch size)

---

<a id="15-weights-bias"></a>
## 15. EFFECT OF WEIGHTS AND BIAS — what they actually do

These two concepts confuse most beginners. Here's the intuition.

### Weight (w)
- **Controls the steepness/slope** of the activation curve.
- Small |w| → gradual transition (smoother).
- Large |w| → sharp transition (more like a step).
- **Negative w** → flips the curve horizontally (mirrored S-shape).

For a sigmoid `y = 1/(1+e^(-(wx+b)))`:
- w = -5 → very sharp drop (mirrored)
- w = -1 → smooth mirrored S
- w = -0.3 → almost flat slope (mirrored)
- w = 1 → smooth normal S
- w = 1.4 → slightly sharper S
- w = 3.5 → very sharp S

### Bias (b)
- **Controls the midpoint** (horizontal shift).
- Increasing b → shifts the curve to the **left**.
- Decreasing b → shifts the curve to the **right**.
- Without bias, the curve is forced to pass through origin — too restrictive for real-world data.

### Why we need both
Compare `Y = mx` (no bias) vs `Y = mx + c` (with bias):
- Without bias, all lines pass through (0, 0). You can't fit data that doesn't pass through origin.
- Bias adds **flexibility** — the model can shift independently of where inputs sit.

> **Mnemonic:** **Weight = how steep**, **Bias = where centered**. Together they give a neuron complete control over its activation curve.

---

<a id="16-mp-neuron"></a>
## 16. McCULLOCH-PITTS (MP) NEURON — the very first model (1943)

### Background
Proposed by **Warren McCulloch** (neuroscientist) and **Walter Pitts** (logician) in 1943. Also called a **linear threshold gate**. It's the *grandfather* of all neural networks.

### Architecture
Two parts:
- **g**: aggregates inputs (just sums them — no weights!).
- **f**: makes a decision based on whether g exceeds a threshold.

```
y = 0 if any xᵢ is inhibitory (special override input)
g(x₁, x₂, ..., xₙ) = Σᵢ xᵢ
y = f(g(x)) = 1 if g(x) ≥ b
            = 0 if g(x) < b
```

### Key features
- **Inputs:** Boolean only (0 or 1).
- **Output:** Boolean (0 or 1).
- **Weights:** All weights = 1 (effectively no weights — just sums).
- **One parameter:** the threshold b.
- **Inhibitory inputs:** a special signal that *overrides* everything. If any inhibitory input is active, the neuron does NOT fire (outputs 0), regardless of others. *Avoided in modern DL.*

### Worked example: LBW (cricket)
Predict if a delivery is LBW based on:
- Pitch in line (Boolean)
- Impact in line (Boolean)
- Missing stumps (Boolean)

```
y = (Σᵢ xᵢ ≥ b)  → fire if total ≥ threshold
```

### MP Neuron with the Six Jars

| Jar | MP Neuron |
|-----|-----------|
| Data | {0, 1} (Boolean) |
| Task | Classification |
| Model | `ŷ = 1 if Σxᵢ ≥ b else 0` |
| Loss | `loss = Σᵢ (yᵢ − ŷᵢ)²` |
| Learning | Brute-force search over b (only 1 parameter!) |
| Evaluation | Accuracy = correct / total |

### Implementing AND with MP Neuron
For AND function with x₁, x₂ ∈ {0, 1} and weights = 1:
- (1,1): yin = 2 ≥ b
- (1,0): yin = 1
- (0,1): yin = 1
- (0,0): yin = 0

Set threshold b = 2: only (1,1) fires → matches AND.

---

<a id="17-mp-problems"></a>
## 17. PROBLEMS WITH MP NEURON

| # | Problem |
|---|---------|
| 1 | Boolean inputs only — can't handle real numbers like 0.7 |
| 2 | Boolean outputs only — can't give probabilities or confidence |
| 3 | Linear — can't capture non-linear relationships |
| 4 | Fixed slope — can't tune sharpness of decision |
| 5 | Threshold b takes only a few possible discrete values |
| 6 | All inputs have **equal weights** — every feature contributes equally, even if some are clearly more important |

The biggest limitation: **no weights**. Real problems have features of varying importance — that's what motivated the **Perceptron**.

---

<a id="18-perceptron"></a>
## 18. PERCEPTRON — adding weights (1958)

### The improvement
Frank Rosenblatt's **Perceptron** (1958) extends the MP neuron by giving each input its own learnable **weight**. So now:
```
ŷ = 1 if Σᵢ wᵢxᵢ ≥ b
    0 otherwise
```
And initially the perceptron took binary inputs, but it was extended to **real-valued** inputs.

### Architecture
```
Inputs (x₁, x₂, ..., xₙ)  +  bias (1, w₀)
        ↓ multiply by w
        ↓ Σ → "Net input"
        ↓ activation function (step / sign / sigmoid)
        ↓ output
```

The activation can be:
- **Step function** — outputs 0/1 sharp threshold.
- **Sign function** — outputs −1/+1.
- **Sigmoid function** — outputs smooth 0–1 (modern version).

### The big idea
Different weights = different *importance* for each input. Sum the values → if total exceeds a threshold, output 1 (true), else 0 (false).

### Single vs Multi-Layered Perceptron

| Type | Capability |
|------|-----------|
| **Single-Layer Perceptron** | Linear classifier — uses **one hyperplane line** to separate classes |
| **Multi-Layer Perceptron (MLP)** | Multiple layers → **non-linear** boundaries possible |

### Net-input worked examples

**Example A:** No bias.
- x = [0.3, 0.5, 0.6], w = [0.2, 0.1, -0.3]
- yin = 0.3·0.2 + 0.5·0.1 + 0.6·(-0.3) = 0.06 + 0.05 − 0.18 = **−0.07**

**Example B:** With bias.
- x = [0.2, 0.6], w = [0.3, 0.7], b = 0.45
- yin = 0.45 + 0.2·0.3 + 0.6·0.7 = 0.45 + 0.06 + 0.42 = **0.93**

**Example C:** Apply sigmoid activations.
- x = [0.8, 0.6, 0.4], w = [0.1, 0.3, -0.2], b = 0.35
- yin = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**
- Binary sigmoid: y = 1/(1+e^(-0.53)) = **0.625**
- Bipolar sigmoid: y = 2/(1+e^(-0.53)) − 1 = **0.259**

### Worked example: 3 inputs, with step activation
Given w₁=2, w₂=−4, w₃=1 and step φ(v) = 1 if v≥0 else 0.

| Pattern | x₁ | x₂ | x₃ | v = 2x₁ − 4x₂ + x₃ | y = φ(v) |
|---------|-----|-----|-----|---|---|
| P1 | 1 | 0 | 0 | 2 | **1** |
| P2 | 0 | 1 | 1 | −3 | **0** |
| P3 | 1 | 0 | 1 | 3 | **1** |
| P4 | 1 | 1 | 1 | −1 | **0** |

---

<a id="19-mp-vs-perceptron"></a>
## 19. MP NEURON vs PERCEPTRON — direct comparison

| Aspect | MP Neuron | Perceptron |
|--------|-----------|-----------|
| Input type | Boolean only ❌ | Real numbers ✅ |
| Linearity | Linear ❌ | Linear ❌ (only fixed in MLP) |
| Weighted? | No (all wᵢ = 1) ❌ | Yes ✅ |
| Threshold | Adjustable ✅ | Adjustable ✅ |

> **Take-away:** Perceptron strictly improves on MP by adding weights and accepting real inputs. But both are still **linear** — they can't solve XOR. That's where multi-layer networks come in.

---

<a id="20-linearly-separable"></a>
## 20. LINEARLY SEPARABLE PROBLEMS (and why XOR matters)

### Definition
Two sets of points are **linearly separable** if you can draw **one straight line** in the plane such that all points of one class are on one side and all of the other class on the other side.

### The classic test cases

| Function | Linearly separable? | Why? |
|----------|---------------------|------|
| **AND** | ✅ Yes | A line easily separates (1,1) from the others |
| **OR** | ✅ Yes | A line separates (0,0) from the rest |
| **XOR** | ❌ NO | (0,0) and (1,1) want one class; (0,1) and (1,0) want the other → no single line works |

This is the famous **XOR problem** that killed the first AI boom in 1969 (Minsky & Papert's *Perceptrons* book).

### XOR with a hidden layer (the rescue)

Add ONE hidden layer with 2 neurons → XOR becomes solvable!

```
                      y
                      ↑
        [σ(20·h₁ + 20·h₂ − 30)]    (output node)
                  ↗  ↖
                 h₁   h₂              (hidden layer with 2 neurons)
   σ(20x₁+20x₂−10)   σ(−20x₁−20x₂+30)
                  ↗  ↖
                 x₁   x₂
```

Hidden node h₁ fires when both x are 1; hidden node h₂ fires when neither is 1; output y fires when h₁ XOR h₂ is the right pattern.

> **Take-away:** Adding hidden layers turns linear classifiers into **non-linear** ones. This is the entire reason "deep" learning is so powerful.

---

<a id="21-topologies"></a>
## 21. NETWORK TOPOLOGIES / CONNECTIONS

### Definition
**Topology** = the arrangement of neurons into layers and the connection pattern between them. Also called the **architecture**.

### 4 connection types

| Type | Description | Example |
|------|-------------|---------|
| **Feedforward** | Info flows in **one direction** only — input → hidden → output. No cycles. | ANN, CNN |
| **Feedback** | Some outputs are routed **back as inputs** to processing elements. Introduces *memory*. | RNN |
| **Lateral feedback** | Output of a neuron in a layer is fed back to **other neurons in the same layer**. | Kohonen Self-Organizing Maps (SOMs) |
| **Recurrent** | Has feedback connections forming a **closed loop**, maintains internal state — good for sequences. | LSTM, GRU |

> **Intuition:** Feedforward = pure mathematical function. Feedback/Recurrent = function with memory of the past. Choose based on whether your task has **sequential structure** (text, audio, time series).

---

<a id="22-architectures"></a>
## 22. 5 BASIC NETWORK ARCHITECTURES

These are the canonical neuron-connection patterns:

### 1. Single-Layer Feedforward Network
- Only an input layer + an output layer.
- Input layer has no computation — it just passes values.
- Output layer applies weights and produces results.
- **Example:** Perceptron (used for AND, OR — basic logic gates).

### 2. Multilayer Feedforward Network
- Input → one or more hidden layers → output.
- Each layer applies transformations → can model complex problems.
- **Example:** Multi-Layer Perceptron (MLP), Convolutional Neural Networks (CNNs).

### 3. Single Node with its Own Feedback
- A single neuron loops its output back as its own input.
- Useful in adaptive learning, self-tuning systems.
- **Example:** Adaptive filters.

### 4. Single-Layer Recurrent Network
- Has feedback connections within the same layer.
- Helps the network retain information over time.
- **Example:** Hopfield networks, basic RNNs.

### 5. Multilayer Recurrent Network
- Recurrent + multiple hidden layers.
- Used for sequential dependencies (time-series, text).
- **Example:** LSTMs, GRUs.

---

<a id="23-learning-rules"></a>
## 23. LEARNING RULES — overview

A **learning rule** is the algorithm that updates weights and biases so the network performs better on its task.

### 5 classical learning rules

| Rule | Type | Big idea |
|------|------|----------|
| **Hebbian** | Unsupervised | "Neurons that fire together, wire together" |
| **Perceptron** | Supervised, error-correcting | If wrong, nudge weights toward correct answer |
| **Delta (Widrow–Hoff)** | Supervised, gradient-based | Use derivative of error to update weights |
| **Correlation** | Supervised | Weight ∝ correlation between input and target |
| **Outstar** | Supervised | Weights from one neuron → many adjusted toward target |

We'll cover the first three in depth (the most exam-relevant).

---

<a id="24-hebbian"></a>
## 24. HEBBIAN LEARNING RULE (Donald Hebb, 1949)

### Intuition: "Cells that fire together, wire together"
When two neighbouring neurons activate **at the same time**, the connection between them gets stronger. If they fire in opposite directions, the connection weakens. If there's no correlation, no change.

### The rule (mathematically)
```
wᵢ(new) = wᵢ(old) + xᵢ · y
b(new)  = b(old) + y
```

(Sometimes a learning rate η is included: `Δw = η·xᵢ·y`)

### Properties
- **Unsupervised** (in original form) — no target needed; just correlation.
- **Inputs of same sign** → strong **positive** weight.
- **Inputs of opposite signs** → strong **negative** weight.
- **No correlation** → weight unchanged.
- **Initially:** all weights = 0.
- Works for soft and hard activation functions.
- Best with **bipolar data** (−1/+1) — binary (0/1) doesn't distinguish "input on, target off" from "both off".

### Algorithm

```
1. Set all wᵢ = 0 and b = 0.
2. For each input vector S(input) : t(target output) pair:
   3. xᵢ = sᵢ for i = 1 to n   (activate input units)
   4. y = t                     (set output)
   5. Update:
      wᵢ(new) = wᵢ(old) + xᵢ·y
      b(new)  = b(old) + y
```

### Worked example: AND gate with bipolar inputs (−1/+1)

| Sample | x₁ | x₂ | b | Target y |
|--------|-----|-----|---|----------|
| X₁ | −1 | −1 | 1 | −1 |
| X₂ | −1 | 1 | 1 | −1 |
| X₃ | 1 | −1 | 1 | −1 |
| X₄ | 1 | 1 | 1 | 1 |

Start: w = [0, 0, 0]ᵀ.

**Iteration 1:** w(new) = [0,0,0] + [−1,−1,1]·(−1) = **[1, 1, −1]**ᵀ  
**Iteration 2:** w(new) = [1,1,−1] + [−1,1,1]·(−1) = **[2, 0, −2]**ᵀ  
**Iteration 3:** w(new) = [2,0,−2] + [1,−1,1]·(−1) = **[1, 1, −3]**ᵀ  
**Iteration 4:** w(new) = [1,1,−3] + [1,1,1]·(1) = **[2, 2, −2]**ᵀ

Final weights: **w₁ = 2, w₂ = 2, b = −2**.

#### Testing
- (−1,−1): Y = (−1)(2) + (−1)(2) + (1)(−2) = **−6** → −1 ✓
- (−1, 1): Y = (−1)(2) + (1)(2) + (1)(−2) = **−2** → −1 ✓
- (1,−1): Y = (1)(2) + (−1)(2) + (1)(−2) = **−2** → −1 ✓
- (1, 1): Y = (1)(2) + (1)(2) + (1)(−2) = **2** → +1 ✓

All match! The decision boundary: 2x₁ + 2x₂ − 2 = 0 → **x₂ = −x₁ + 1**.

### Python skeleton
```python
import numpy as np
weights = np.array([0.0, 0.0])
bias = 0.0
inputs = np.array([[-1,-1],[-1,1],[1,-1],[1,1]])
targets = np.array([-1, -1, -1, 1])
for i in range(len(inputs)):
    weights += inputs[i] * targets[i]
    bias    += targets[i]
def predict(x):
    return 1 if np.dot(weights, x) + bias > 0 else -1
```
Output: `Trained Weights: [2. 2.]`, `Trained Bias: -2.0`. Predictions match all 4 inputs. ✅

---

<a id="25-perceptron-learning"></a>
## 25. PERCEPTRON LEARNING RULE — error correction

### Definition
**Supervised, error-correcting** learning rule for **single-layer feedforward networks** with linear activation. Compares predicted vs target — if wrong, update weights.

### Architecture
The perceptron has 3 units:
- **Sensory unit (S)** = input.
- **Associator unit (A)** = hidden layer (fixed weights of 1, 0, or −1, randomly assigned). Uses binary activation.
- **Response unit (R)** = output. Activation: 1, 0, or −1.

### Output equation
```
y = f(yin)
where f(yin) = 1   if yin > θ
              0   if -θ ≤ yin ≤ θ
             -1   if yin < -θ
```

### Update rule
- If `y ≠ t` (we got it wrong):  
  `wᵢ(new) = wᵢ(old) + α·t·xᵢ`  
  `b(new) = b(old) + α·t`
- If `y = t` (correct): no change.

Where t = +1 or −1 (target), α = learning rate.

### Algorithm

```
Step 0: Initialize wᵢ = 0, b = 0, learning rate α (0 < α ≤ 1, often α = 1).
Step 1: While stopping condition is false:
Step 2:   For each training pair s:t:
Step 3:     xᵢ = sᵢ
Step 4:     Compute yin = b + Σᵢ xᵢwᵢ
            Apply activation:
              y = 1 if yin > θ
                  0 if -θ ≤ yin ≤ θ
                 -1 if yin < -θ
Step 5:     If y ≠ t:
              wᵢ(new) = wᵢ(old) + α·t·xᵢ
              b(new) = b(old) + α·t
            else: no change
Step 6: Stop when weights don't change (convergence).
```

### Properties
- Requires **random initial weights** (not all zero in modern variants).
- **Supervised** (needs labels).
- **Guarantees convergence** in finite iterations *if data is linearly separable*.
- Used in **feedforward networks**.

### Worked example: AND with bipolar inputs (α = 1, θ = 0)

Initial: w₁ = w₂ = b = 0.

For input (1,1) with target 1:
- yin = 0 + 1·0 + 1·0 = 0 → y = 0 (since −θ ≤ 0 ≤ θ)
- y ≠ t (0 ≠ 1), so update:
  - w₁(new) = 0 + 1·1·1 = **1**
  - w₂(new) = 0 + 1·1·1 = **1**
  - b(new) = 0 + 1·1 = **1**

After Epoch 1, weights become (1, 1, −1) (after some adjustments through all 4 patterns).

After Epoch 2 (no further changes), final weights:
**w₁ = 1, w₂ = 1, b = −1**.

Decision boundary: x₁ + x₂ − 1 > 0 → x₂ = −x₁ + 1.

Same line as Hebbian! Both rules find a separating line; just via different update math.

### Perceptron Summary
- Supervised learning.
- Random initial weights.
- Guaranteed to converge (for linearly separable data).
- Used in **feedforward networks**.
- The **convergence theorem** (Rosenblatt, 1958) was a major early result.

---

<a id="26-gradient-descent"></a>
## 26. GRADIENT DESCENT — the intuition behind modern learning

### Intuition: hiking down a mountain
Imagine you're a hiker on a foggy mountain trying to reach the **lowest valley** (the global minimum of the loss). You can't see far; you can only feel **which way is steeper**. The strategy:
- Look at your feet → take a **step in the steepest downhill direction**.
- Big step where it's steep, small step where it's flat.
- Repeat until you reach the bottom.

This is **gradient descent**: an iterative optimization algorithm that finds the minimum of a function by following the negative gradient.

### Mathematically
For a loss `ℒ(w, b)`:
```
w(new) = w(old) − η · ∂ℒ/∂w
b(new) = b(old) − η · ∂ℒ/∂b
```
where η = learning rate (step size).

### The role of η (learning rate)

| η too LARGE | η too SMALL |
|-------------|-------------|
| Overshoots minimum, oscillates, may diverge | Converges very slowly, takes forever |

> **Slope-based intuition:**  
> - If slope is +ve: θ decreases (we move left).  
> - If slope is −ve: θ increases (we move right).  
> Either way, we move **opposite** to the gradient direction — that's why there's a minus sign.

### Gradient Descent Update Rule
```
w = w − η · ∂ℒ(w)/∂w
```

The whole point: **GD is a first-order optimization** — it only uses the first derivative.

### Advantages
1. Very simple to implement.

### Disadvantages
1. Takes the **entire dataset** at once — memory-heavy.
2. Slow to converge (needs many iterations).
3. Can get **stuck at local minima** (a valley that's not the lowest).

These motivate SGD, mini-batch GD, momentum, Adam, etc. (See §31.)

---

<a id="27-delta"></a>
## 27. DELTA LEARNING RULE (Widrow–Hoff Rule)

### Intuition
The **Perceptron rule** uses brute correction (`Δw = α·t·x`). The **Delta rule** is smarter — it uses the **gradient of the error** to update weights. It's gradient descent applied to a single neuron's error.

### Definition
Aim: **minimize the difference between net input and target value** across all training patterns. Uses gradient descent (calculus).

### Update rule
For each weight:
```
Δwᵢ = η · (t − y) · xᵢ
```
Where:
- η = learning rate
- t = target value
- y = perceptron output
- xᵢ = input

So `w(new) = w(old) + Δw`.

### Mathematical derivation (for the curious)

Define error: `E(wᵢⱼ) = ½ (y_target − yⱼ)²`  
With output: `yⱼ = f(aⱼ) = Σᵢ wᵢⱼ xᵢ`

Then by chain rule:
```
∂E/∂wᵢⱼ = ∂E/∂yⱼ · ∂yⱼ/∂wᵢⱼ = −(y_target − yⱼ) · xᵢ = −δ · xᵢ
```

Update: `wᵢ(new) = wᵢ(old) + α(t − yin)·xᵢ`, `b(new) = b(old) + α(t − yin)`.

### Two cases
- **Case I:** t ≠ y → `w(new) = w(old) + Δw`.
- **Case II:** t = y → no change in weight.

### Delta vs Perceptron — what's different

| Aspect | Perceptron Rule | Delta Rule |
|--------|-----------------|------------|
| Error δ | restricted to {0, 1, −1} | Any real value (continuous) |
| Activation needed | Threshold (step) only | Any **differentiable** function |
| Origin | Hebbian-style | Gradient descent |

> **Key insight:** Because Delta rule allows continuous errors and any differentiable activation, it scales to multi-layer networks via **backpropagation** — that's how deep learning works today.

---

<a id="28-backprop"></a>
## 28. BACKPROPAGATION NETWORK (BPN)

### Why backpropagation
Once we have multi-layer networks, how do we update *hidden-layer* weights? We can't directly compare hidden outputs to a target — we don't know what they "should" be.

**Backpropagation** = an algorithm that propagates the **error backward** from the output layer to hidden layers, using the chain rule of calculus.

### Definition
Backprop is the most important development in neural networks. It's a learning algorithm for **multilayer feedforward networks** with **continuous, differentiable activation functions**.

The basic concept: **gradient descent**, with errors *propagated backward*.

### 3 phases
1. **Feedforward:** input → hidden → output.
2. **Back-propagation of error:** compute output error, propagate backward to hidden units.
3. **Update weights & biases.**

### Architecture
- Input layer → hidden layer(s) → output layer.
- Hidden and output neurons have **biases** (always = 1, treated like an extra input with weight = bias).
- Inputs/outputs can be binary (0,1) or bipolar (−1,+1).
- Activation must be **monotonically increasing and differentiable** (sigmoid, tanh).

### Variables
- x = (x₁, …, xₙ) input vector
- t = (t₁, …, tₘ) target output vector
- α = learning rate
- v_{ij} = weight from input i to hidden j; v_{0j} = bias on hidden j
- w_{jk} = weight from hidden j to output k; w_{0k} = bias on output k
- z_j = activation of hidden unit j; y_k = activation of output unit k

### Training algorithm

#### Phase I: Feedforward
```
Step 3: input layer xᵢ = sᵢ
Step 4: each hidden unit zⱼ:
  z_inj = v_{0j} + Σᵢ xᵢ v_{ij}
  zⱼ = f(z_inj)             ← apply activation (e.g., sigmoid)
Step 5: each output unit yₖ:
  y_ink = w_{0k} + Σⱼ zⱼ w_{jk}
  yₖ = f(y_ink)
```

#### Phase II: Back-propagation of error
```
Step 6: output unit error:
  δₖ = (tₖ − yₖ) · f'(y_ink)
  Δw_{jk} = α · δₖ · zⱼ
  Δw_{0k} = α · δₖ
  send δₖ backward to hidden layer

Step 7: hidden unit error:
  δ_inj = Σₖ δₖ · w_{jk}
  δⱼ = δ_inj · f'(z_inj)
  Δv_{ij} = α · δⱼ · xᵢ
  Δv_{0j} = α · δⱼ
```

#### Phase III: Update weights
```
Step 8:
  w_{jk}(new) = w_{jk}(old) + Δw_{jk}
  w_{0k}(new) = w_{0k}(old) + Δw_{0k}
  v_{ij}(new) = v_{ij}(old) + Δv_{ij}
  v_{0j}(new) = v_{0j}(old) + Δv_{0j}

Step 9: stop if convergence (output ≈ target) or epoch limit reached.
```

### The chain rule applied (for one weight w₂₂₂)

Suppose we want to update weight w₂₂₂ deep in the network. By chain rule:
```
∂L/∂w₂₂₂ = (∂L/∂ŷ) · (∂ŷ/∂a₃₁) · (∂a₃₁/∂h₂₂) · (∂h₂₂/∂a₂₂) · (∂a₂₂/∂w₂₂₂)
```

Each piece is a derivative we can compute. Multiply them all → gradient. Subtract η × gradient → updated weight.

> **Intuition:** Backprop is just the chain rule applied systematically to a deep network. Each layer "passes back" its share of the blame, which is then used to update its incoming weights.

### Numerical example (simplified)
For a simple 2-layer net with x = [2, 5, 3, 3], y = [1, 0]:
```
a₁ = W₁·x + b₁ = [2.9, 1.4, 2.1, 2.3]
h₁ = sigmoid(a₁) = [0.95, 0.80, 0.89, 0.91]
a₂ = W₂·h₁ + b₂ = [1.66, 0.45]
ŷ  = softmax(a₂) = [0.77, 0.23]
```

Then for w₂₁₂:
- ∂L/∂ŷ₁ = −2(y₁ − ŷ₁) = −0.46
- ∂ŷ₁/∂a₂₁ = ŷ₁(1 − ŷ₁)(−a₂₂) = −0.079
- ∂a₂₁/∂w₂₁₂ = h₁₂ = 0.80
- ∴ ∂L/∂w₂₁₂ = (−0.46)·(−0.079)·(0.80) = **−0.029**

Update: w₂₁₂ ← w₂₁₂ − η·(−0.029) = w₂₁₂ + 0.029η.

> Backprop is just **lots of these calculations** done in one organized backward pass.

---

<a id="29-activations"></a>
## 29. ACTIVATION FUNCTIONS — full coverage

### Why we need activations
Without activations, every neuron just computes `wx + b` — a linear function. Stacking linear functions gives... another linear function! No matter how deep your network, it would collapse into a single linear layer. **Activation functions add non-linearity** — that's what lets NNs solve XOR, image classification, etc.

> **Key principle:** Activation = the "decision-maker" that decides whether and how strongly the neuron fires.

### Three categories
1. **Linear** (a.k.a. Identity)
2. **Binary Step** (Threshold)
3. **Non-linear** (Sigmoid, Tanh, ReLU, Leaky ReLU, Softmax)

### 1. Linear / Identity Function
```
f(x) = x        (graph is a straight line)
f'(x) = 1
range: (−∞, +∞)
```

**Two BIG problems:**
1. The derivative is constant — backprop can't tell which weights to adjust.
2. Stacking linear layers collapses into one linear function. **All hidden layers become useless.**

> **Conclusion:** Don't use linear in hidden layers. Sometimes used in the output of regression models.

### 2. Binary Step (Threshold) Function
```
f(x) = 0 for x < 0
f(x) = 1 for x ≥ 0
```

**Pros:**
- Best with **binary classification** (yes/no).

**Cons:**
- Real-life isn't black-and-white.
- Can only be used at end of a network.
- Best for perceptrons / one-layer nets.
- Can't do multi-class.
- **Gradient is zero** everywhere except at the jump → backprop fails.

### 3. Non-linear: Sigmoid (Logistic)
```
f(x) = 1 / (1 + e^(-x))
f'(x) = f(x)·(1 − f(x))
```
- **Range:** (0, 1) — useful for probability-like outputs.
- **S-shape**, smooth, differentiable.

**Pros:**
- Smooth gradient.
- Outputs probabilities → great for output layer of binary classifiers.

**Cons:**
- **Vanishing gradient:** for |x| > 3, gradient ≈ 0 → network stops learning in deep layers. The gradient is significant only for −3 < x < 3.
- **Saturation:** when f(x) = 0 or 1, derivative = 0.
- **Not zero-centered** (always positive output).
- **Computationally expensive** (eˣ is slow).

### 4. Non-linear: Tanh (Hyperbolic Tangent)
```
f(x) = (eˣ − e^(-x)) / (eˣ + e^(-x))
f'(x) = 1 − (f(x))²
```
- **Range:** (−1, +1) — same S-shape but centered at 0.
- Larger input → closer to +1; smaller (negative) → closer to −1.

**Pros:**
- **Zero-centered** — easier for optimization than sigmoid.
- Steeper gradient → learns faster than sigmoid.

**Cons:**
- Still has vanishing gradient for large |x|.
- Computationally expensive.

> Used mostly in **RNNs** for natural language and speech.

### 5. ReLU (Rectified Linear Unit) — the modern default
```
f(x) = max(0, x)
f'(x) = 0 if x < 0
        1 if x > 0
```

**Pros:**
- **Doesn't saturate** in the positive region → no vanishing gradient there.
- **Easy to compute** — no eˣ.
- Sparse activations: only some neurons fire at a time.

**Cons:**
- **Not zero-centered.**
- **Dying ReLU:** if a neuron's pre-activation is always ≤ 0, gradient is always 0 → neuron is permanently dead. Can kill 30%+ of neurons in some networks.

### 6. Leaky ReLU — fix for Dying ReLU
```
f(x) = max(0.01x, x)
f'(x) = 0.01 if x < 0
        1    if x > 0
```

The trick: instead of `max(0, x)`, add a tiny slope (0.01) for negative inputs. Now even "dead" neurons can recover via small gradients.

**Pros:**
- Doesn't saturate (positive or negative).
- **Won't die** (0.01x ensures small gradient flow).
- Easy to compute.
- Close to zero-centered.

### 7. Softmax — for multi-class output
```
σ(z⃗)ᵢ = e^(zᵢ) / Σⱼ e^(zⱼ)
```
Turns a vector of K real values into a probability distribution (each output ∈ [0,1], sum = 1).

**Worked example:** input z = [8, 5, 0]
- e⁸ = 2981.0, e⁵ = 148.4, e⁰ = 1.0
- Sum = 3130.4
- σ(z)₁ = 2981.0 / 3130.4 = **0.9523** (95%)
- σ(z)₂ = 148.4 / 3130.4 = **0.0474** (5%)
- σ(z)₃ = 1.0 / 3130.4 = **0.0003** (negligible)

> **Key use:** Final layer of multi-class classifiers (e.g., classify image into 1000 classes). Each output represents the **probability** of that class.

### Summary: which activation to use?

| Layer | Recommendation |
|-------|---------------|
| **Hidden layers** (general) | **ReLU** or **Leaky ReLU** |
| Hidden layers in **RNN** | **Tanh** |
| **Output: binary classification** | **Sigmoid** |
| **Output: multi-class classification** | **Softmax** |
| **Output: regression** | **Linear** (identity) |

> **Avoid:** Sigmoid/Tanh in hidden layers of deep networks (vanishing gradient).

---

<a id="30-loss-functions"></a>
## 30. LOSS FUNCTIONS — full coverage

### Definition
**Loss function** quantifies the difference between the expected output and the model's predicted output. It's what we **minimize** during training.

> **Loss → Gradients → Weight updates.** This is the entire learning loop.

### 4 main loss functions

#### 1. Mean Squared Error (MSE)
```
MSE = (1/N) · Σᵢ (yᵢ − ŷᵢ)²
```

**Used for:** Regression tasks (continuous output).

**Example:** Predict house price from size, rooms, bathrooms.

> **Why squared?** Penalizes big errors more than small ones. Also makes the function differentiable everywhere (no kinks).

#### 2. Binary Cross-Entropy (BCE)
```
Loss = −(1/N) Σᵢ [yᵢ · log(ŷᵢ) + (1−yᵢ) · log(1−ŷᵢ)]
```

**Used for:** Binary classification (2 classes).

- Need **one output node** (0 to 1, via sigmoid).
- If output > 0.5 → class A; else class B.

**Example:** Predict rain / no-rain.

#### 3. Categorical Cross-Entropy (CCE)
```
Loss = −Σᵢ yᵢ · log(ŷᵢ)
```

**Used for:** Multi-class classification (>2 classes).

- Need **as many output nodes as classes** (with softmax activation).
- Targets must be **one-hot encoded**: e.g., class 2 of 5 → [0, 1, 0, 0, 0].

**Example:** Classify image into dog/cat/bird/horse/cow.

#### 4. Sparse Categorical Cross-Entropy (SCCE)

Same as CCE but **doesn't need one-hot encoded targets** — just pass the index directly. E.g., class 2 → just pass `2`.

> **When to use?** Same as CCE, but more memory-efficient for many classes (no one-hot vector).

### Quick decision table

| Task | Output activation | Loss |
|------|------------------|------|
| Regression | Linear | MSE |
| Binary classification | Sigmoid | BCE |
| Multi-class (one-hot labels) | Softmax | CCE |
| Multi-class (integer labels) | Softmax | SCCE |

### Perceptron Loss vs Squared Error Loss

| Loss | Formula |
|------|---------|
| **Perceptron loss** | `L = 1` if y ≠ ŷ else 0 (indicator) |
| **Squared Error loss** | `L = (y − ŷ)²` |

For Boolean outputs they're equivalent. For real-valued outputs only Squared Error makes sense.

---

<a id="31-optimizers"></a>
## 31. OPTIMIZATION ALGORITHMS

**Optimizer** = an algorithm that adjusts weights and learning rate to minimize loss. Modern DL has many — each fixes a problem with the previous.

### The full lineage (8 optimizers)

```
GD → SGD → MB-SGD → SGD+Momentum → NAG
                    │
                    ▼
        Adagrad → RMSProp → Adam (combines NAG + RMSProp)
```

### 1. Vanilla Gradient Descent (GD) / Batch GD
- Use **entire dataset** to compute gradient, then update once.
- Update rule: `w = w − η · ∂ℒ/∂w`
- ✅ Simple. ❌ Lots of memory, slow, can stuck in local minima.

### 2. Stochastic Gradient Descent (SGD)
- Update **for each training example** xⁱ, yⁱ.
- `θ = θ − η · ∇θ J(θ; xⁱ; yⁱ)`
- ✅ Less memory; faster updates. ❌ Noisy updates, may not converge to true minimum, slow per epoch.

### 3. Mini-Batch Gradient Descent (MB-SGD)
- Use a **subset** (batch) of points to compute gradient.
- ✅ Less noisy than SGD, less memory than GD. ❌ Updates still somewhat noisy, can stuck at local minima.

> Common batch sizes: 32, 64, 128. **This is what almost everyone actually uses.**

### Comparison — steps per epoch

| Algorithm | # steps per epoch |
|-----------|--------------------|
| Batch GD | 1 |
| SGD | N |
| Mini-Batch GD | N/B |

### 4. SGD with Momentum
- **Problem:** SGD's noisy gradient causes zig-zag updates.
- **Solution:** **Denoise** the gradient using **exponentially weighted average** of past gradients ("momentum").

```
vₜ = γ · vₜ₋₁ + η∇wₜ
wₜ₊₁ = wₜ − vₜ
```

Where γ ≈ 0.9 is the momentum coefficient.

> **Intuition:** Like a ball rolling downhill — it carries momentum, smoothing out small bumps. In gentle slopes, momentum carries you faster than vanilla GD. But it can **overshoot** the minimum (oscillate, U-turns).

### 5. Nesterov Accelerated Gradient (NAG)
- Improvement on momentum: **look ahead** before stepping.

```
w_temp = wₜ − γ · vₜ₋₁
wₜ₊₁ = w_temp − η∇w_temp
vₜ = γ · vₜ₋₁ + η∇w_temp
```

> **Intuition:** Instead of "first apply momentum, then check gradient", NAG says "first peek where momentum *would* take you, *then* compute gradient there." This anticipatory step **corrects course faster**, reducing oscillations.

### 6. Adagrad (Adaptive Gradient Descent)

**Problem:** Standard learning rate is the same for all parameters and all iterations. But sparse features should update faster than dense ones.

**Solution:** Per-parameter, history-aware learning rate.
```
vₜ = vₜ₋₁ + (∇wₜ)²
wₜ₊₁ = wₜ − (η / (√vₜ + ε)) · ∇wₜ
```

> **Intuition:** Decay the learning rate based on how often a parameter has been updated. Sparse features (few updates) → keep lr high. Dense features → lr decays.

✅ Handles sparse data well, no manual lr tuning.  
❌ Learning rate decays *too aggressively* — eventually too small to learn.

### 7. RMSProp (Root Mean Square Propagation)

**Fix Adagrad's runaway decay** by using an **exponentially decayed average** of squared gradients:
```
vₜ = β · vₜ₋₁ + (1−β)(∇wₜ)²
wₜ₊₁ = wₜ − (η / (√vₜ + ε)) · ∇wₜ
```

✅ Doesn't decay lr too aggressively. ✅ Works on noisy gradients well.

### 8. Adam (Adaptive Moment Estimation) — the modern default

Combines **momentum (NAG)** + **RMSProp**.

```
mₜ = β₁ · mₜ₋₁ + (1−β₁)(∇wₜ)        ← momentum (1st moment)
vₜ = β₂ · vₜ₋₁ + (1−β₂)(∇wₜ)²       ← RMSProp (2nd moment)
wₜ₊₁ = wₜ − (η / (√vₜ + ε)) · mₜ
```

Defaults: **β₁ = 0.9, β₂ = 0.99, ε = 10⁻⁸**.

> **Intuition:** Adam is the "best of both worlds." Momentum gives you stable velocity; RMSProp gives you per-parameter learning rates. **In practice: when in doubt, use Adam.**

### Quick comparison

| Optimizer | Speed | Stability | Memory | When to use |
|-----------|-------|-----------|--------|-------------|
| GD | slow | high | high | small datasets |
| SGD | fast | low | low | online learning |
| MB-SGD | medium | medium | medium | most real apps |
| Momentum | faster | medium | medium | flat regions |
| NAG | faster | better | medium | when momentum oscillates |
| Adagrad | medium | good | medium | sparse data |
| RMSProp | fast | high | medium | noisy gradients |
| **Adam** | **fast** | **high** | **medium** | **default for most things** |

---

<a id="32-tuning"></a>
## 32. PARAMETER TUNING — the engineering knobs

Building a real NN involves *many* design decisions:

| Knob | Choices |
|------|---------|
| **Algorithm (optimizer)** | Vanilla / Momentum / Nesterov GD, AdaGrad, RMSProp, Adam |
| **Network architecture** | Number of layers, number of neurons per layer |
| **Activation functions** | tanh (RNNs), ReLU (CNNs/DNNs), Leaky ReLU (CNNs) |
| **Strategy** | Batch / Mini-Batch (32, 64, 128) / Stochastic / Learning rate schedule |
| **Initialization methods** | Xavier, He |
| **Regularization** | L2, Early stopping, Dataset augmentation, Dropout, Batch Normalization |

> **The art of DL** is finding the right combination for your problem. There's no one-size-fits-all — start with reasonable defaults (Adam optimizer, ReLU activation, batch size 32, He initialization, dropout 0.5) and tune from there.

---

<a id="33-pattern-recognition"></a>
## 33. PATTERN RECOGNITION PROBLEM

### Definition
**Pattern recognition** = the process of finding **regularities and similarities** in data using machine learning. Similarities can be detected via:
- Statistical analysis
- Historical data
- Already gained knowledge

### Real-world examples
- Speech recognition (Alexa, Siri)
- Speaker identification (voice unlock)
- Multimedia document recognition (MDR)
- Automatic medical diagnosis
- YouTube recommendations: if you watch lots of cricket, you won't get chess tutorials.

### 3 algorithms in pattern recognition

| Algorithm | Type | Description |
|-----------|------|-------------|
| **Classification** | Supervised | Assigns labels to data based on predefined features |
| **Clustering** | Unsupervised | Splits data into clusters based on feature similarity |
| **Regression** | Supervised | Predicts unknown dependent variables from known data |

### How does it work? (high-level pipeline)
```
Real World → Sensor captures data → Preprocessing/Noise filtering → Feature extraction
   ↓
   ├─→ Exploratory Analysis (Clustering)
   ├─→ Qualitative Analysis (Classification)
   └─→ Quantitative Analysis (Regression)
   ↓
Implementation on the problem → (feedback loop back to Real World)
```

---

<a id="34-pr-components"></a>
## 34. COMPONENTS OF A PATTERN RECOGNITION SYSTEM

The 5-stage pipeline:

```
Input → Sensing → Segmentation → Feature Extraction → Classification → Post-Processing → Decision
```

### Stage 1 — Sensing
- **Gathers information** to be classified.
- Sensors are usually transducers — camera, microphone, etc.
- Converts physical signals (light, sound) into digital data.
- Eliminates noise (filtering).

### Stage 2 — Segmentation
- After sensing, **separate** the different patterns in the input.
- Partition the measurement data into small pieces, each representing **exactly one object** to classify.
- The "segmentor" isolates sensed objects from background or other objects.
- **Examples:**
  - Cyclist photo → outline cyclist's body and bike.
  - Sheep-dog scene → outline each sheep, the dog, the shepherd, separately.

### Stage 3 — Feature Extraction
- Two related operations:
  - **Feature selection** = picking a subset of existing variables (e.g., choose 5 out of 100 columns).
  - **Feature extraction** = creating *new*, smaller features that capture most information (e.g., combining "plot length" + "plot width" → "plot area").
- Domain-dependent — needs domain expertise.

> **Example:** for a house dataset with `Plot Length, Plot Width, No. of Rooms, Build-up Area (sq ft), Build-up Area (sq m), Purchase (Y/N)`:
> - Feature *selection* drops the redundant `Build-up Area (sq m)`.
> - Feature *extraction* creates `Plot Area = Length × Width` and removes the originals.

### Stage 4 — Classification
- Apply ML algorithm (CNN, MLP, SVM, etc.) to assign a label.

### Stage 5 — Post-Processing
- Refine output: handle confidence thresholds, ensemble outputs, smooth across time, etc.
- Final decision is produced.

---

<a id="35-features"></a>
## 35. GOOD vs BAD FEATURES

### What makes a "good" feature?
A feature is *good* if it can **discriminate** between classes:
- Examples from the **same class** should have **similar feature values**.
- Examples from **different classes** should have **different feature values**.

> **Visual test:** plot 2D points by feature values. If classes form clean, well-separated clusters → good feature. If they're mixed/scattered → bad feature.

### Feature properties (the 4 patterns)

| Property | Description |
|----------|-------------|
| **Linear separability** | Classes can be separated by a straight line — easiest case |
| **Non-linear separability** | Need a curve to separate classes |
| **Multi-modal** | Each class has multiple "blobs" — needs multiple decision boundaries |
| **Highly correlated** | Features tend to vary together — redundant info, may need only one |

> **Implication:** if your data is **non-linearly separable** or **multi-modal**, you need a multi-layer NN (or kernel methods like SVM with RBF kernel). Simple linear models won't work.

---

<a id="36-cheat-sheet"></a>
## 36. CHEAT SHEET — everything in one page

### Big picture
- AI ⊃ ML ⊃ DL ⊃ NN.
- BNN inspired ANN: dendrites→inputs, soma→node, axon→output, synapse→weight.

### Six Jars (memorize!)
**Data, Task, Model, Loss, Learning, Evaluation.**

### Core neuron formula
```
z = Σ wᵢxᵢ + b      (net input)
a = f(z)             (activation)
```

### Weights vs Bias
- **Weight** = controls **steepness** of activation curve.
- **Bias** = controls **midpoint** (horizontal shift).

### MP Neuron vs Perceptron
- MP: Boolean inputs, no weights, all wᵢ = 1.
- Perceptron: real inputs, weighted, learnable threshold.

### Linear separability
- ✅ AND, OR (separable).
- ❌ XOR (need hidden layer).

### Network types
- Feedforward (one direction) → ANN, CNN.
- Recurrent (loop, memory) → RNN, LSTM.
- Lateral feedback → SOM.

### Learning rules
- **Hebbian:** unsupervised, `Δw = x·y`. "Fire together, wire together."
- **Perceptron:** supervised, `Δw = α(t−y)·x`, threshold activation only.
- **Delta:** gradient-based, any differentiable activation.

### Backpropagation
3 phases: feedforward → backward error propagation → weight update. Uses chain rule.

### Activation functions (quick choices)
- Hidden layer → **ReLU** / **Leaky ReLU**.
- RNN hidden → **Tanh**.
- Output binary classification → **Sigmoid**.
- Output multi-class → **Softmax**.
- Output regression → **Linear**.

### Loss functions
- Regression → **MSE**.
- Binary classification → **BCE**.
- Multi-class (one-hot) → **CCE**.
- Multi-class (integer) → **SCCE**.

### Optimizers
- Default: **Adam** (combines momentum + RMSProp).
- Memory-light, online: **SGD** / **Mini-Batch GD**.

### Common terms
- **Epoch** = one pass through data.
- **Batch** = subset of samples per update.
- **Learning rate (η)** = step size.

### Activation function pros/cons table

| Function | Range | Pros | Cons |
|----------|-------|------|------|
| **Linear** | (−∞, ∞) | Simple | Collapses layers |
| **Step** | {0,1} | Binary classification | No gradient |
| **Sigmoid** | (0, 1) | Probability output | Vanishing gradient, not zero-centered |
| **Tanh** | (−1, 1) | Zero-centered | Vanishing gradient |
| **ReLU** | [0, ∞) | Fast, no saturation in +ve | Dying ReLU, not zero-centered |
| **Leaky ReLU** | (−∞, ∞) | Fixes Dying ReLU | Small extra param |
| **Softmax** | (0, 1), Σ=1 | Probabilities for multi-class | Computationally heavy |

### Pattern recognition pipeline
**Sensing → Segmentation → Feature Extraction → Classification → Post-Processing.**

### Good features
- Same class → similar values.
- Different class → different values.
- Watch for: linearly separable, non-linear, multi-modal, correlated.

---

> **Final word on Unit 3:** If you understand **the Six Jars + the neuron equation `a = f(Σwx + b)` + the chain rule**, you understand neural networks. Everything else (architectures, optimizers, regularization) is engineering on top of these foundations. The history of NN is a series of clever fixes to specific problems: vanishing gradient → ReLU; sparse features → Adagrad; noisy SGD → Momentum; aggressive lr decay → RMSProp; both → Adam. See the *pattern* — it's always: *find a problem, propose a fix, get a new method*. That's how you'll need to think when you build models in practice.
