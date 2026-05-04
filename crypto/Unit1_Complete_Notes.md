# CNS Unit-1: Complete Intuitive Notes
### Mathematical Foundations of Cryptography

> **How to read this:** Don't memorize. Each section first builds the *intuition* (why this thing exists, what problem it solves, what it "feels like"), then gives the *formal definition*, then *worked examples*, then *exam-ready takeaways*. If something feels confusing, re-read the intuition box — the formulas will click after.

---

## Table of Contents

1. [Why does this unit even exist? (The Big Picture)](#0-big-picture)
2. [Algebraic Structures: Groups, Rings, Fields](#1-algebraic-structures)
3. [Finite Fields — GF(p) and GF(2ⁿ)](#2-finite-fields)
4. [Euler's Totient Function φ(n)](#3-eulers-totient)
5. [Fermat's Little Theorem](#4-fermats-little-theorem)
6. [Euler's Theorem](#5-eulers-theorem)
7. [Primality Testing (Trial Division, Fermat Test, Miller-Rabin)](#6-primality-testing)
8. [Fast Exponentiation (Binary / Square-and-Multiply)](#7-fast-exponentiation)
9. [Chinese Remainder Theorem (CRT)](#8-crt)
10. [Quadratic Congruences, QR/QNR, Euler's Criterion](#9-quadratic-congruence)
11. [Discrete Logarithm Problem](#10-discrete-log)
12. [Factorization Methods (Fermat's, Pollard's p-1)](#11-factorization)
13. [Master Cheat Sheet](#12-cheat-sheet)

---

<a name="0-big-picture"></a>
## 0. Why does this unit even exist? (The Big Picture)

### The intuition first

Cryptography is about **scrambling messages so only the right person can unscramble them**. To scramble messages mathematically, we need *operations* (add, multiply, "raise to power") that have specific magic properties:

1. **The operation must be reversible** — otherwise the receiver can't decrypt.
2. **The operation must produce numbers that fit inside a fixed range** — computers work with fixed-size words (bytes, etc.). We can't have numbers blowing up to infinity.
3. **The operation must be hard to reverse for an attacker but easy for someone with the key** — this asymmetry is the heart of cryptography.

It turns out **regular integers don't satisfy all these properties**. So mathematicians invented "structures" — sets with custom-defined operations — that DO satisfy them. These structures are called **groups, rings, fields**, and the special-case **finite fields**.

> **The whole unit, in one sentence:** We are building the mathematical sandbox where cryptography lives. Every algorithm later (RSA, AES, Diffie-Hellman, ElGamal, Elliptic Curves) plays inside this sandbox.

### What chains together

```
Set → Add operations → Group → Add another op → Ring → Add inverse → Field
                                                            ↓
                                                    Finite version → GF(p), GF(2ⁿ)
                                                            ↓
                                       Number-theoretic shortcuts on these fields:
                                                            ↓
        ┌─────────────┬──────────────┬────────────────┬──────────────┬──────────────┐
        ↓             ↓              ↓                ↓              ↓              ↓
     φ(n)         Fermat's      Euler's          CRT           Quadratic     Discrete log
                   Little        Theorem      (split big       Congruence      problem
                  Theorem                    mod into small)                 (the "trapdoor")
                                                                                  ↓
                                                                    Used in: RSA,
                                                                    AES (S-box),
                                                                    Diffie-Hellman,
                                                                    ElGamal, DSA
```

Hold this map in your head — every section below is a node in this graph.

---

<a name="1-algebraic-structures"></a>
## 1. Algebraic Structures: Groups, Rings, Fields

### 1.1 What is an "algebraic structure"?

**Intuition:** An algebraic structure is just **(a set of things) + (rules for combining them)**. Like:
- The set is `{0, 1, 2, ..., 9}` and the rule is `add modulo 10`.
- The set is `{integers}` and the rule is `regular addition`.

The **set tells you WHAT** you're working with, the **operation tells you HOW** to combine them. Different combinations of properties give different "structure names": Group, Ring, Field. As you go from Group → Ring → Field, you ADD more properties / capabilities.

```
          Group ⊂ Ring ⊂ Field        (more rules = more powerful structure)
       (1 op)    (2 ops)   (2 ops + division)
```

---

### 1.2 GROUP — `(G, •)`

A **group** is a set `G` with one binary operation `•` satisfying **4 properties**:

| # | Property | What it says | Intuition |
|---|----------|--------------|-----------|
| 1 | **Closure** | a, b ∈ G ⇒ a • b ∈ G | "Combining never throws you out of the set" |
| 2 | **Associativity** | (a•b)•c = a•(b•c) | "Grouping doesn't matter" |
| 3 | **Identity** | ∃ e: a•e = e•a = a | "There's a 'do-nothing' element" |
| 4 | **Inverse** | ∀ a, ∃ b: a•b = e | "Every move can be undone" |

If additionally **a • b = b • a** for all a, b → it's called a **commutative group** or **abelian group** (named after mathematician Niels Abel).

> **Mnemonic: CAIN** — **C**losure, **A**ssociativity, **I**dentity, **i**N**verse. (The 5th, commutativity, is the bonus that makes it abelian.)

#### Examples of groups
- `(Z, +)` — integers under addition. Identity = 0. Inverse of `a` is `-a`. Abelian.
- `(Zₙ, +)` — integers mod n under addition. e.g., `Z₆ = {0,1,2,3,4,5}`. Abelian.
- `(Zₙ*, ×)` — integers mod n that are coprime to n, under multiplication. Abelian.
- **Permutation group** of 3 symbols under composition — 6 elements `[1 2 3], [1 3 2], ...` — **NOT abelian** (order matters when shuffling).

#### Why permutation groups matter for crypto
The set of permutations under composition forms a group. Because of **closure**, *applying two permutations one after another is equivalent to applying a single permutation*. Therefore:

> **A pure transposition cipher (one that only permutes letters) is cryptographically WEAK.** No matter how many rounds of permutations you apply, an attacker can find ONE equivalent permutation that achieves the same result. This is why real ciphers (DES, AES) **mix permutations with substitutions** — substitutions break the group property.

#### Finite group, Order
- **Finite group:** has a finite number of elements. e.g., `Z₆` has 6 elements.
- **Order of group |G|:** the count of elements. `|Z₆| = 6`, `|Z| = ∞`.
- **Subgroup H of G:** a subset of G that is itself a group under the same operation.
  - `({e}, •)` is always a subgroup (trivial subgroup).
  - `G` is a subgroup of itself.
  - **Lagrange's theorem (subgroup property):** `|H|` always divides `|G|`. So if `|G|=12`, possible subgroup orders are 1, 2, 3, 4, 6, 12.
  - **Important:** `<Z₁₀, +>` is NOT a subgroup of `<Z₁₂, +>` because the operations are different (mod 10 vs mod 12), even though `Z₁₀ ⊂ Z₁₂` as a set.

#### Cyclic subgroup, Cyclic group, Generator

**Intuition:** A cyclic subgroup is one you can build by **just taking powers of a single element**. Like a clock that ticks one element forward at a time and eventually wraps around.

- `aⁿ` (multiplicative notation) means `a • a • a ... n times`.
- For an additive group, `aⁿ` means `a + a + a ... n times` (i.e., `n·a`).

**Cyclic group:** A group G where every element can be written as `gᵏ` for some element `g` (called a **generator**) and some integer k.

#### Worked example: Cyclic subgroups of `<Z₆, +>`

Take element 1 and keep adding it to itself mod 6:
```
1⁰ = 0
1¹ = 1
1² = 1+1 = 2
1³ = 1+1+1 = 3
1⁴ = 4
1⁵ = 5
1⁶ = 0  (back to start!)
```
So `<1>` generates `{0,1,2,3,4,5} = Z₆` — element 1 is a generator. Element 5 also generates the whole group. Elements 2, 3, 4 generate smaller subgroups.

The 4 cyclic subgroups of Z₆ are: `{0}`, `{0,2,4}`, `{0,3}`, `Z₆` itself. Note their orders (1, 3, 2, 6) — all divide 6 ✓ Lagrange.

#### Order of an element `ord(a)`
**The smallest n such that aⁿ = e.** It tells you how many "ticks" until you cycle back.

In `<Z₁₀*, ×> = {1,3,7,9}`:
- ord(1) = 1 (it IS the identity)
- ord(3) = 4 because 3⁴ = 81 ≡ 1 (mod 10)
- ord(7) = 4
- ord(9) = 2 because 9² = 81 ≡ 1 (mod 10)

In `<Z₆, +>`:
- ord(0) = 1, ord(1) = 6, ord(2) = 3, ord(3) = 2, ord(4) = 3, ord(5) = 6.

> **Intuition for `ord(a)`:** It's the size of the cyclic subgroup that `a` generates. If `ord(a) = |G|`, then `a` is a generator of G (G is cyclic).

---

### 1.3 RING — `(R, +, ×)`

A **ring** has **TWO operations** (think `+` and `×`), with rules:

- **Under `+`**: it's an **abelian group** (all 5 properties: closure, assoc, comm, identity, inverse).
- **Under `×`**: it's a **semigroup** (only closure + associativity required; need NOT have identity or inverse).
- **Distributive law**: `a × (b + c) = a×b + a×c`.

If `×` is also commutative → **commutative ring**.

#### Example
`(Z, +, ×)` — integers under regular `+` and `×`. It's a commutative ring.
- Why not a field? Because most integers don't have multiplicative inverses inside Z (e.g., the inverse of 3 would be 1/3, not an integer).

> **Intuition for ring:** "I can add, subtract, and multiply, but I can't always divide."

---

### 1.4 FIELD — `(F, +, ×)`

A **field** is the most powerful structure: you get **all four operations** (+, −, ×, ÷).

- Under `+`: abelian group (identity = 0).
- Under `×` **excluding the additive identity (0)**: abelian group (identity = 1, every nonzero element has a multiplicative inverse).
- Distributive law holds.

> **Note:** 0 has no multiplicative inverse — you can't divide by zero. That's why we exclude 0 when checking the multiplicative group.

#### Examples
- `(Q, +, ×)` — rationals. Field.
- `(R, +, ×)` — reals. Field.
- `(Zₚ, +, ×)` for prime p — finite field! These are the heroes of cryptography.

> **Why prime modulus matters:** `Zₙ` is a field ONLY when n is prime. If n is composite (say n = 6), then 2 has no inverse mod 6 (because gcd(2,6) ≠ 1). Primality "unlocks" division.

#### The hierarchy at a glance

```
Group  ← one operation, partial freedom
  ↓
Ring   ← two operations, distributive
  ↓
Integral Domain  ← ring + no zero divisors
  ↓
Field  ← every nonzero element has a multiplicative inverse (full division)
```

| Structure | Operations | Typical Set |
|-----------|-----------|-------------|
| Group | (+, −) **OR** (×, ÷) | Zₙ or Zₙ* |
| Ring | (+, −) **AND** (×) | Z |
| Field | (+, −) **AND** (×, ÷) | Zₚ (prime p) |

---

<a name="2-finite-fields"></a>
## 2. Finite Fields — GF(p) and GF(2ⁿ)

### 2.1 What's a finite field and why we need it

In crypto we need:
- **Add, subtract, multiply, divide** (so it must be a *field*).
- **Finite set** (so a computer can store it; we can't compute with infinite reals).

A field with a **finite number of elements** is called a **finite field** or **Galois field** (after Évariste Galois, who discovered them).

**Galois's theorem:** A finite field exists if and only if the number of elements is `pⁿ`, where p is a prime and n is a positive integer.

So finite fields come in two flavors:

| Type | Notation | Set | Use Case |
|------|----------|-----|----------|
| Prime field | `GF(p)` | `{0, 1, ..., p−1}` with mod-p arithmetic | Number theory, RSA, ElGamal |
| Extension field | `GF(2ⁿ)` (or pⁿ generally) | n-bit binary strings | AES, DES, error correction |

---

### 2.2 GF(p) — the simplest finite field

When `n = 1`, you get `GF(p) = Zₚ = {0, 1, ..., p−1}` with addition and multiplication mod p.

#### Example: `GF(2)` (the binary field)

Set = `{0, 1}`. Operations:

```
+ | 0 1        × | 0 1
--+----        --+----
0 | 0 1        0 | 0 0
1 | 1 0        1 | 0 1
```

Notice `1 + 1 = 0` mod 2. **Addition in GF(2) is XOR.** This is HUGE for crypto: most ciphers internally use XOR, which is just GF(2) addition.

Inverses: `0⁻¹` (additive) = 0, `1⁻¹` (additive) = 1, `1⁻¹` (multiplicative) = 1, `0⁻¹` (multiplicative) doesn't exist (0 has no multiplicative inverse — by definition).

#### Example: `GF(5)` Cayley tables

```
+ | 0 1 2 3 4         × | 0 1 2 3 4
--+----------         --+----------
0 | 0 1 2 3 4         0 | 0 0 0 0 0
1 | 1 2 3 4 0         1 | 0 1 2 3 4
2 | 2 3 4 0 1         2 | 0 2 4 1 3
3 | 3 4 0 1 2         3 | 0 3 1 4 2
4 | 4 0 1 2 3         4 | 0 4 3 2 1
```

Additive inverses: `−0=0, −1=4, −2=3, −3=2, −4=1`.
Multiplicative inverses (look for the row that gives 1): `1⁻¹=1, 2⁻¹=3, 3⁻¹=2, 4⁻¹=4`. (0 has no mult. inverse.)

---

### 2.3 GF(2ⁿ) — the cryptography champion

#### The motivation (very intuitive)

**Computers store data in n-bit words.** An 8-bit byte can hold values 0 to 255.

If we use `GF(p)` with say p=251 (closest prime ≤ 255), we waste the values 251, 252, 253, 254, 255 — they're not in the field! We can't use them.

But `GF(2⁸) = GF(256)` has **exactly 256 elements**. Every possible 8-bit byte is a valid field element. **Zero waste, perfect fit.**

> **Bottom line:** GF(2ⁿ) is preferred because every n-bit pattern in computer memory IS a valid field element. No representation is wasted.

#### How GF(2ⁿ) works: byte ↔ polynomial

The trick: treat each bit pattern as a polynomial in x with coefficients in GF(2) (so coefficients are just 0 or 1).

The 8-bit word `10011001` becomes:
```
1·x⁷ + 0·x⁶ + 0·x⁵ + 1·x⁴ + 1·x³ + 0·x² + 0·x¹ + 1·x⁰
   =  x⁷ + x⁴ + x³ + 1
```

And the polynomial `x⁵ + x² + x` (in GF(2⁸)) becomes the byte:
```
0·x⁷ + 0·x⁶ + 1·x⁵ + 0·x⁴ + 0·x³ + 1·x² + 1·x¹ + 0·x⁰  →  00100110
```

#### Operations on these polynomials

**Addition (and subtraction — same thing in GF(2)!):**
- Add coefficients in GF(2) — that's just XOR per bit.
- Adding two polynomials of degree ≤ n−1 always gives degree ≤ n−1, so we stay in the set.
- **No reduction needed for addition.**

Example: `(x⁵ + x² + x) ⊕ (x³ + x² + 1)`. Just XOR the bit patterns:
```
  0 0 1 0 0 1 1 0
⊕ 0 0 0 0 1 1 0 1
-----------------
  0 0 1 0 1 0 1 1   →  x⁵ + x³ + x + 1
```

**Multiplication — needs an irreducible polynomial:**

Multiplying two degree-(n-1) polynomials might give a degree higher than n-1 (overflow!), so we **reduce modulo an irreducible polynomial** (the "irreducible polynomial" or IRP). Irreducible = can't be factored into smaller-degree polys over GF(2). Acts like a prime number for polynomials.

For AES, the IRP is `x⁸ + x⁴ + x³ + x + 1` (the byte `100011011`).

**Algorithm for multiplication (very useful for exam!):**
1. Multiply the polynomials normally (which becomes "shift left" + "XOR" in binary).
2. After every shift, if the leading bit becomes 1 in the (n+1)th position, XOR with the IRP (just the bottom n bits of it).

##### Worked example
Compute `(x⁵+x²+x) ⊗ (x⁷+x⁴+x³+x²+x)` in GF(2⁸), with IRP `x⁸+x⁴+x³+x+1`.

`P₁ × P₂ = x⁵·P₂ + x²·P₂ + x·P₂ mod IRP`

Build a table multiplying P₂ by x repeatedly (each step = one left shift; if a bit overflows to position 8, XOR with IRP minus its leading bit i.e. `00011011`).

Final answer: `x⁵ + x³ + x² + x + 1` (which is the byte `00101111`).

#### Multiplicative Inverse using Extended Euclidean Algorithm

To find `(x²+1)⁻¹ mod (x⁴+x+1)` — find Q such that `(x²+1)·Q ≡ 1 mod (x⁴+x+1)`.

Use Extended Euclidean Algorithm with polynomials:

| q | r₁ | r₂ | r | t₁ | t₂ | t |
|---|----|----|----|----|----|----|
| x²+1 | x⁴+x+1 | x²+1 | x | 0 | 1 | x²+1 |
| x | x²+1 | x | 1 | 1 | x²+1 | x³+x+1 |
| x | x | 1 | 0 | x²+1 | x³+x+1 | 0 |

Result: `t₁ = x³+x+1` is the inverse. Verify: `(x²+1)(x³+x+1) ≡ 1 mod (x⁴+x+1)` ✓

#### Generator-based representation of GF(2ⁿ)

Easier alternative for hand calculation: define a generator `g` such that `f(g) = 0` where f is the IRP. Then every nonzero element of GF(2ⁿ) is `g⁰, g¹, g², ..., g^(2ⁿ−2)`.

For GF(2⁴) with IRP `g⁴+g+1=0`, so `g⁴ = g+1` (since in GF(2), addition = subtraction):
```
g⁰ = 1                      → 0001
g¹ = g                      → 0010
g² = g²                     → 0100
g³ = g³                     → 1000
g⁴ = g+1                    → 0011
g⁵ = g·(g+1) = g²+g         → 0110
g⁶ = g³+g²                  → 1100
g⁷ = g·(g³+g²) = g⁴+g³ = g³+g+1 → 1011
g⁸ = g²+1                   → 0101
g⁹ = g³+g                   → 1010
g¹⁰= g²+g+1                 → 0111
g¹¹= g³+g²+g                → 1110
g¹²= g³+g²+g+1              → 1111
g¹³= g³+g²+1                → 1101
g¹⁴= g³+1                   → 1001
g¹⁵= 1 = g⁰  (cycles back)
```

Multiplicative inverse using this table: `(gᵏ)⁻¹ = g^(2ⁿ−1−k)`. So for GF(2⁴), `(g⁴)⁻¹ = g^(15−4) = g¹¹`.

Multiplication: `gᵃ × gᵇ = g^((a+b) mod (2ⁿ−1))`. So `g⁹ × g¹¹ = g²⁰ = g²⁰ mod 15 = g⁵ = g²+g → 0110`.

Division: `g³/g⁸ = g³ × g⁷ = g¹⁰ = g²+g+1 → 0111`.

---

### 2.4 Why AES uses GF(2⁸)

AES (Advanced Encryption Standard) operates on bytes, using GF(2⁸) with IRP `x⁸+x⁴+x³+x+1`. The S-box (substitution box, the nonlinear layer) is built as:
1. Take the multiplicative inverse of the byte in GF(2⁸).
2. Apply an affine transformation (matrix multiply + XOR).

Why this design?
- **Numbers stay small** — every operation result is still a single byte.
- **Inverses exist** for every nonzero byte → S-box is invertible → decryption possible.
- **The inverse-then-affine combination is highly nonlinear** → resists differential and linear attacks.

The four AES round functions are: **SubBytes (S-box), ShiftRows, MixColumns, AddRoundKey**. MixColumns also uses GF(2⁸) matrix arithmetic.

---

### Exam takeaways for Section 1-2

- **Group**: 1 op, 4 properties (Closure, Assoc, Identity, Inverse). Abelian if also commutative.
- **Ring**: 2 ops; abelian under +, semigroup under ×, distributive.
- **Field**: 2 ops; abelian under +, abelian under × (excluding 0), distributive.
- **Finite field exists ⇔ size is pⁿ.**
- `GF(p)` for prime p: just `Zₚ` with mod-p arithmetic.
- `GF(2ⁿ)`: bytes ↔ polynomials over GF(2); add = XOR; multiply = polynomial × polynomial mod IRP.
- AES uses GF(2⁸) with `x⁸+x⁴+x³+x+1`.

---

<a name="3-eulers-totient"></a>
## 3. Euler's Totient Function φ(n)

### 3.1 Intuition

> **φ(n) = "How many numbers from 1 to n−1 are coprime to n (share no common factor with n other than 1)?"**

Why care? Because in `Zₙ*` (the set of integers mod n with multiplicative inverses), only the elements coprime to n make it in. So **|Zₙ*| = φ(n)**.

You'll use φ(n) to:
- Compute multiplicative inverses (Euler's theorem).
- Generate RSA keys.
- Solve `aˣ mod n` problems quickly.

### 3.2 The 4 rules to compute φ(n)

| # | Rule | Why |
|---|------|-----|
| 1 | φ(1) = 1 | Trivial — only number coprime to 1 is 1 itself. |
| 2 | φ(p) = p−1 if p is prime | Every number 1..p−1 is coprime to p. |
| 3 | φ(m·n) = φ(m)·φ(n) **if gcd(m,n)=1** | Multiplicativity. CRUCIAL for RSA. |
| 4 | φ(pᵉ) = pᵉ − pᵉ⁻¹ if p is prime | The non-coprime ones are multiples of p; there are pᵉ⁻¹ of them. |

**Combined formula:** If `n = p₁^e₁ · p₂^e₂ · ... · pₖ^eₖ`, then:
```
φ(n) = (p₁^e₁ − p₁^(e₁−1)) · (p₂^e₂ − p₂^(e₂−1)) · ... · (pₖ^eₖ − pₖ^(eₖ−1))
```

### 3.3 Worked examples

| Problem | Solution |
|---------|----------|
| φ(13) | 13 is prime ⇒ φ(13) = 13−1 = **12** |
| φ(10) | 10 = 2·5 (coprime), so φ(10) = φ(2)·φ(5) = 1·4 = **4** |
| φ(240) | 240 = 2⁴·3·5, so φ(240) = (2⁴−2³)·(3−1)·(5−1) = 8·2·4 = **64** |
| φ(49) | 49 = 7². Rule 3 doesn't apply (7 not coprime to 7). Use rule 4: φ(49) = 7²−7 = **42** |
| #elements in Z₁₄* | φ(14) = φ(2)·φ(7) = 1·6 = **6**. Members: {1,3,5,9,11,13} |

### 3.4 Important property
**For n > 2, φ(n) is always even.** (Useful sanity check.)

### 3.5 Why φ(n) is hard to compute for large n
You need n's prime factorization to compute φ(n) by the formula. **For huge n, factoring is computationally infeasible** — this is the foundation of RSA's security:
- Alice publishes `n = p·q`. Anyone can see n.
- Without knowing p and q, they can't compute φ(n) = (p−1)(q−1).
- Without φ(n), they can't compute the private key.

---

<a name="4-fermats-little-theorem"></a>
## 4. Fermat's Little Theorem (FLT)

### 4.1 The intuition

> **"If you raise any number to the power (p−1) and divide by prime p, you ALWAYS get remainder 1 — provided p doesn't divide that number."**

It's a *shortcut* for huge powers when modulus is prime. Without it, computing `5¹²³ mod 13` would be insane. With it, it's seconds.

### 4.2 The two versions

**Version 1** (most useful for shortcuts): If p is prime and gcd(a, p) = 1:
```
a^(p−1) ≡ 1 (mod p)
```

**Version 2** (stronger, holds even if p | a): For any integer a and prime p:
```
a^p ≡ a (mod p)
```

(Version 2 is just Version 1 multiplied by a on both sides.)

### 4.3 Worked examples

#### Example A: Compute `6¹⁰ mod 11`
p = 11 (prime), a = 6 (coprime). By FLT v1: `6¹⁰ ≡ 1 (mod 11)`. **Answer: 1.** Done in 2 lines.

#### Example B: Compute `3¹² mod 11`
Exponent (12) ≠ p−1 (10), so we tweak:
```
3¹² = 3¹¹ · 3
    = (3¹¹ mod 11) · (3 mod 11)        [by Version 2: 3¹¹ ≡ 3 mod 11]
    = 3 · 3 = 9 (mod 11)
```

#### Example C: Compute `5¹²³ mod 13`
1. p = 13 (prime), a = 5, gcd ok. So `5¹² ≡ 1 mod 13`.
2. Reduce exponent: 123 = 12·10 + 3.
3. So `5¹²³ = (5¹²)¹⁰ · 5³ ≡ 1¹⁰ · 5³ = 125 mod 13`.
4. 125 mod 13 = 125 − 9·13 = 125 − 117 = **8**.

### 4.4 Modular inverse using FLT (only when modulus is prime!)

```
a⁻¹ ≡ a^(p−2) (mod p)
```

#### Example: Find `7⁻¹ mod 13`
- 7⁻¹ ≡ 7^(13−2) = 7¹¹ (mod 13).
- Compute 7¹¹ via repeated squaring: 7² ≡ 10, 7⁴ ≡ 9, 7⁸ ≡ 3.
- 7¹¹ = 7⁸·7²·7¹ = 3·10·7 = 210 ≡ 210 − 16·13 = 2 (mod 13).
- **7⁻¹ ≡ 2 mod 13.** Verify: 7·2 = 14 ≡ 1 ✓

> **Limitation:** This formula works only when p is prime. For composite modulus, use Euler's theorem (next) or Extended Euclidean.

### 4.5 Practice solutions (from PDF)

**Find 3⁶⁴ mod 41:** p=41 prime, gcd(3,41)=1, so 3⁴⁰ ≡ 1 (mod 41). 
- 64 = 40 + 24, so 3⁶⁴ = 3⁴⁰ · 3²⁴ ≡ 3²⁴ (mod 41).
- 3² = 9, 3⁴ = 81 ≡ −1 (mod 41), 3⁸ ≡ 1, 3¹⁶ ≡ 1, 3²⁴ = 3¹⁶·3⁸ ≡ 1·1 = 1.
- **Answer: 1.**

---

<a name="5-eulers-theorem"></a>
## 5. Euler's Theorem (the generalization)

### 5.1 The intuition

> **Euler's theorem is FLT's big brother: it works for ANY modulus, not just primes.**

Just replace `p−1` with `φ(n)`:
```
a^φ(n) ≡ 1 (mod n)        if gcd(a, n) = 1
```

| Theorem | Modulus | Exponent that gives 1 |
|---------|---------|----------------------|
| Fermat's Little | prime p | p − 1 |
| Euler's | any n | φ(n) |

### 5.2 The RSA version

If `n = p·q` (product of two primes — the RSA setting):
```
a^(k·φ(n) + 1) ≡ a (mod n)        for any integer k
```
This is the mathematical heart of RSA encryption: encryption raises message to power e, decryption raises to power d, where `e·d ≡ 1 mod φ(n)`. So `e·d = k·φ(n) + 1`, and decrypting gets back `a` ✓.

### 5.3 Worked examples

#### Example A: Find `2⁵⁰ mod 11`
- n=11 (prime, but Euler's still applies). gcd(2,11)=1. φ(11) = 10.
- So `2¹⁰ ≡ 1 (mod 11)`.
- 2⁵⁰ = (2¹⁰)⁵ ≡ 1⁵ = **1** (mod 11).

#### Example B: Find `5⁻¹ mod 18` (composite modulus!)
- n=18, gcd(5,18)=1, inverse exists.
- 18 = 2·3². φ(18) = φ(2)·φ(3²) = 1·(9−3) = 6.
- 5⁻¹ ≡ 5^(φ(n)−1) = 5⁵ (mod 18).
- 5² = 25 ≡ 7. 5⁴ ≡ 49 ≡ 13. 5⁵ = 5⁴·5 ≡ 13·5 = 65 ≡ 65−3·18 = **11**.
- Verify: 5·11 = 55 ≡ 55−3·18 = 1 ✓

#### Practice solution: Find `5¹⁰⁰ mod 17`
- φ(17) = 16. 100 = 16·6 + 4. So 5¹⁰⁰ ≡ 5⁴ (mod 17).
- 5² = 25 ≡ 8. 5⁴ = 64 ≡ **13** (mod 17).

### 5.4 The general inverse formula (composite modulus)
```
a⁻¹ ≡ a^(φ(n)−1) (mod n)        provided gcd(a,n) = 1
```

---

<a name="6-primality-testing"></a>
## 6. Primality Testing

### 6.1 Why do we care?

RSA needs HUGE primes (think 1024-bit, 2048-bit). We need a way to **check** if a randomly chosen big number is prime — otherwise the cryptosystem breaks.

### 6.2 Trial Division (the naive method)

**Idea:** Check if n is divisible by any number from 2 to √n. If none, it's prime.

**Example:** Is 29 prime? √29 ≈ 5.4. Check: 29 mod 2≠0, mod 3≠0, mod 5≠0. Done. **29 is prime.**

**Time complexity:** O(√n). For 1024-bit n, √n ≈ 2⁵¹². Trial division would take longer than the age of the universe. **Useless for crypto-sized numbers.**

### 6.3 Fermat's Primality Test

**Idea:** Use FLT in reverse.
- If n is prime, then `aⁿ⁻¹ ≡ 1 (mod n)` for any a coprime to n.
- **Logical contrapositive:** If `aⁿ⁻¹ ≢ 1 (mod n)`, then n is COMPOSITE — guaranteed.
- **But the converse is NOT always true:** if `aⁿ⁻¹ ≡ 1`, n MIGHT still be composite.

So this is a probabilistic test. Try several values of a; if all give 1, n is "probably prime" (called a **pseudoprime**).

**Algorithm:**
```
isPrime(n, k):
  repeat k times:
    a ← random in [2, n−1]
    if a^(n−1) ≢ 1 (mod n):
      return "Composite"
  return "Probably Prime (pseudoprime)"
```

### 6.4 Carmichael Numbers (the Achilles' heel of Fermat's test)

Some composite numbers pass Fermat's test for **EVERY** base a coprime to them. These are **Carmichael numbers** — they're composite but Fermat-fool you no matter what `a` you pick.

**Smallest Carmichael number: 561** (= 3·11·17).

Worked walk-through: testing n=561 with a=2.
- 561 − 1 = 560.
- Need 2⁵⁶⁰ mod 561.
- Build power table by repeated squaring:
  - 2¹=2, 2²=4, 2⁴=16, 2⁸=256, 2¹⁶=460, 2³²=103, 2⁶⁴=511, 2¹²⁸=256, 2²⁵⁶=460.
- 560 = 256+128+64+32+16+4. Combine all those mods → product step-by-step → ≡ 1 (mod 561).
- Fermat's test says "probably prime" — but **561 = 3·11·17 is composite!** ❌

**First few Carmichaels: 561, 1105, 1729, 2465, ...**

> **Why Fermat's test fails:** It can be fooled by Carmichael numbers. We need something stronger.

### 6.5 Miller-Rabin Test (the industry standard)

**Key insight:** Miller-Rabin uses an EXTRA property of primes that Carmichael numbers DON'T have.

#### The two properties of primes used

**Property 1 (Square-root of unity):** If p is prime and `a² ≡ 1 (mod p)`, then `a ≡ 1` or `a ≡ −1 (mod p)`. (i.e., 1 has only TWO square roots mod p, namely ±1.) Composite numbers can have MORE square roots of 1.

**Property 2 (Factoring out 2s):** Any odd prime p satisfies p−1 = 2ᵏ · m where m is odd, k ≥ 1.

#### The algorithm

```
1. Write n − 1 = 2ᵏ · m  with m odd.

2. Pick random a, 1 < a < n−1.

3. Compute the sequence:
     b₀ = aᵐ mod n
     b₁ = b₀² mod n
     b₂ = b₁² mod n
     ...
     bₖ = b_{k−1}² mod n

   (Notice: bₖ = a^(2ᵏ·m) = a^(n−1), which by FLT should be 1 if n is prime.)

4. Decide:
   - If b₀ ≡ 1 (mod n) or any bᵢ ≡ −1 (mod n) → "Probably Prime"
   - If a bᵢ becomes 1 BUT the previous b_{i−1} was NOT −1 → "Composite"
     (this catches "non-trivial square roots of 1")
   - If we reach bₖ and it's not 1 → "Composite"
```

#### Worked example: n = 561 (Carmichael)

1. n−1 = 560. Factor 2s: 560/2=280/2=140/2=70/2=35 (odd). So `560 = 2⁴ · 35`. **k=4, m=35**.
2. Pick a = 2.
3. Compute b₀ = 2³⁵ mod 561. (Using binary exponentiation: 2³⁵ = 2³²·2²·2¹ = 103·4·2 = 824 → 824−561 = **263**.)
4. b₁ = b₀² mod 561 = 263² mod 561 = 69169 mod 561 = **166**.
5. b₂ = b₁² mod 561 = 166² mod 561 = 27556 mod 561 = **67**.
6. b₃ = b₂² mod 561 = 67² mod 561 = 4489 mod 561 = **1**.

**The sequence: 263, 166, 67, 1.** We hit 1 at b₃, but b₂ was 67 (not −1 = 560). So we found a non-trivial square root of 1 → **n is COMPOSITE.** ✓ (Indeed 561 = 3·11·17.)

> **This is exactly where Fermat's test failed but Miller-Rabin succeeded** — Miller-Rabin caught the Carmichael number because of the square-root-of-unity check.

#### Worked example: n = 221

1. 220 = 2²·55 → k=2, m=55. (220/2=110, 110/2=55 odd.)
2. a = 4.
3. b₀ = 4⁵⁵ mod 221. After repeated-squaring computation = **30**.
4. b₁ = 30² mod 221 = 900 − 884 = **16**.
5. b₂ = 16² mod 221 = 256 − 221 = **35**.

Sequence: 30, 16, 35. None of these are 1 or −1=220, and we never reached 1. **Composite** ✓ (221 = 13·17.)

#### Why Miller-Rabin is the gold standard
- For each round (each random a), composite numbers fool MR with probability ≤ ¼.
- Run k rounds → fooling probability ≤ (1/4)ᵏ. For k=40, fooling probability < 10⁻²⁴ (practically zero).
- No "Carmichael equivalent" — every composite is detectable by SOME a (in fact at least 75% of a's).

---

<a name="7-fast-exponentiation"></a>
## 7. Fast Exponentiation (Binary / Square-and-Multiply)

### 7.1 The motivation

Computing `a^(n−1) mod n` for a 1000-digit n by naive multiplication = ~10¹⁰⁰⁰ operations. Impossible. We need a smarter way.

### 7.2 The intuition: binary expansion

> **Trick:** Write the exponent in binary. Then express the power as a product of "squarings" of the base.

`a¹³` where 13 = 8+4+1 = `1101₂`. So:
```
a¹ → a²  (square)
a² → a⁴  (square)
a⁴ → a⁸  (square)
a¹³ = a⁸ · a⁴ · a¹     (multiply only at bits that are 1)
```
**5 multiplications instead of 12!** The savings grow exponentially with exponent size.

For exponent x with t binary digits, we need ~`t` squarings + at most `t` multiplications = **O(log₂ x)** operations total.

### 7.3 Algorithm (left-to-right, the cleaner version)

```
y := 1
for i = t down to 0:
    y := y² mod n        # always square
    if x_i = 1:
        y := y · a mod n  # multiply by base only when current bit = 1
return y
```

### 7.4 Worked example: a⁷⁴

1. 74 in binary: `1001010` (= 64+8+2). Bits left-to-right: `1,0,0,1,0,1,0`.
2. Trace:

| i | bit | square step | multiply? | y after |
|---|-----|-------------|-----------|---------|
| 6 | 1 | 1²=1 | ×a | a |
| 5 | 0 | a² | skip | a² |
| 4 | 0 | (a²)² = a⁴ | skip | a⁴ |
| 3 | 1 | (a⁴)² = a⁸ | ×a | a⁹ |
| 2 | 0 | (a⁹)² = a¹⁸ | skip | a¹⁸ |
| 1 | 1 | (a¹⁸)² = a³⁶ | ×a | a³⁷ |
| 0 | 0 | (a³⁷)² = a⁷⁴ | skip | a⁷⁴ |

**7 multiplications total** (vs 73 the naive way).

### 7.5 Worked example with modular reduction: 3⁷⁴ mod 100

Build power table (square repeatedly, mod 100 each step):
```
3¹ = 3
3² = 9
3⁴ = 81
3⁸ = 6561 → 61
3¹⁶ = 61² = 3721 → 21
3³² = 21² = 441 → 41
3⁶⁴ = 41² = 1681 → 81
```

74 = 64 + 8 + 2 → 3⁷⁴ = 3⁶⁴ · 3⁸ · 3² = 81 · 61 · 9 (mod 100):
- 81 · 61 = 4941 → 41 (mod 100).
- 41 · 9 = 369 → **69 (mod 100)**.

**Answer: 3⁷⁴ mod 100 = 69.**

> **Always reduce mod n at each step** — keeps numbers small and tractable.

---

<a name="8-crt"></a>
## 8. Chinese Remainder Theorem (CRT)

### 8.1 The Intuition

> **CRT lets you "split" a big modular problem into smaller, easier ones — and then "stitch" the solutions back together.**

Story: A general counts soldiers in groups of 3, 5, 7 — gets remainders 2, 3, 2. How many soldiers? CRT gives a unique answer mod 105 (= 3·5·7).

This is also a fast trick used inside RSA: instead of computing mod n = pq, compute mod p AND mod q (much smaller), then CRT combines them. Speeds up RSA decryption by ~4×.

### 8.2 The Theorem

If `m₁, m₂, ..., mₖ` are **pairwise coprime** (gcd of any two is 1) and you have:
```
x ≡ a₁ (mod m₁)
x ≡ a₂ (mod m₂)
...
x ≡ aₖ (mod mₖ)
```
then there is **EXACTLY ONE** solution x modulo `M = m₁·m₂·...·mₖ`.

**The construction:**
```
M = m₁ · m₂ · ... · mₖ
Mᵢ = M / mᵢ
yᵢ = Mᵢ⁻¹ mod mᵢ          (multiplicative inverse of Mᵢ inside Zₘᵢ)

x ≡ Σ aᵢ · Mᵢ · yᵢ (mod M)
```

### 8.3 Step-by-step recipe (use this in exam)

1. **Verify** the moduli are pairwise coprime.
2. **Compute** M = product of all moduli.
3. **For each i**: compute Mᵢ = M / mᵢ.
4. **For each i**: find yᵢ = the inverse of Mᵢ mod mᵢ (try small numbers, or use Extended Euclidean).
5. **Plug into formula**: x ≡ Σ aᵢ Mᵢ yᵢ (mod M).
6. **Reduce mod M** to get smallest non-negative answer.
7. **Verify** by plugging back into each original equation.

### 8.4 Worked example

Solve:
```
x ≡ 2 (mod 3)
x ≡ 3 (mod 5)
x ≡ 2 (mod 7)
```

**Step 1:** {3,5,7} pairwise coprime ✓.
**Step 2:** M = 3·5·7 = 105.
**Step 3:** M₁ = 105/3 = 35, M₂ = 105/5 = 21, M₃ = 105/7 = 15.
**Step 4:** Find inverses:
- y₁: 35y₁ ≡ 1 mod 3. 35 ≡ 2 mod 3. So 2y₁ ≡ 1 mod 3 → y₁ = 2 (since 2·2=4≡1).
- y₂: 21y₂ ≡ 1 mod 5. 21 ≡ 1 mod 5. So y₂ = 1.
- y₃: 15y₃ ≡ 1 mod 7. 15 ≡ 1 mod 7. So y₃ = 1.

**Step 5:** x ≡ 2·35·2 + 3·21·1 + 2·15·1 = 140+63+30 = 233 (mod 105).
**Step 6:** 233 mod 105 = 233 − 2·105 = **23**.
**Step 7:** Verify: 23 mod 3 = 2 ✓, 23 mod 5 = 3 ✓, 23 mod 7 = 2 ✓.

### 8.5 Why CRT speeds up RSA

Decryption needs `cᵈ mod n` where n=pq is huge. Using CRT:
```
m_p = c^(d mod p−1) mod p     (small modulus, fast)
m_q = c^(d mod q−1) mod q     (small modulus, fast)
m   = CRT-combine(m_p, m_q)   (linear time)
```
Roughly 4× speedup because exponentiation cost is cubic in bit-length, and we just halved the bit-length.

### 8.6 Another CRT use case

Suppose system can only handle numbers <100. To compute z=x+y where x=123, y=334:
- Represent x mod 99, mod 98, mod 97 → x ≡ 24,25,26.
- Same for y → 37,40,43.
- Add componentwise: z ≡ 61 (99), 65 (98), 69 (97).
- CRT-recover z = 457.

---

<a name="9-quadratic-congruence"></a>
## 9. Quadratic Congruences, QR/QNR, Euler's Criterion

### 9.1 The Setup

A **quadratic congruence** is any equation of the form `a₂x² + a₁x + a₀ ≡ 0 (mod n)`. For crypto we focus on the simplest case:
```
x² ≡ a (mod n)
```
"Find all x such that x² gives remainder a when divided by n."

### 9.2 Modulo a prime p — solution count

**Theorem:** `x² ≡ a (mod p)` (with p prime, p ∤ a) has **either 0 or exactly 2 solutions** mod p.

**Why 2?** If x is a solution, then `(p−x)² = p² − 2px + x² ≡ x² ≡ a (mod p)`, so `−x ≡ p−x` is also a solution. They're distinct unless x = p−x i.e. x = p/2 (only possible for p=2).

#### Worked example: x² ≡ 3 (mod 11)
Try every residue 0..10: 0,1,4,9,5,3,3,5,9,4,1. The value 3 appears at x=5 and x=6. **Solutions: x ≡ 5, 6 (mod 11).** Note: 11−5 = 6 ✓.

#### Worked example: x² ≡ 2 (mod 11)
The squares mod 11 are {0,1,4,9,5,3,3,5,9,4,1}. 2 doesn't appear. **NO SOLUTION.**

### 9.3 Quadratic Residues (QR) and Non-Residues (QNR)

- **a is a QR mod p** ⇔ `x² ≡ a (mod p)` HAS a solution. ("a has a square root mod p")
- **a is a QNR mod p** ⇔ NO x satisfies it.

**Big theorem:** In `Zₚ* = {1,2,...,p−1}`, **exactly half** are QRs and half are QNRs. So:
```
Number of QRs mod p  = (p−1)/2
Number of QNRs mod p = (p−1)/2
```

#### Why half-and-half (intuitive proof)

Each QR comes from squaring TWO different elements (a and p−a). So the (p−1) elements split into pairs that map to (p−1)/2 QRs.

#### Example: Z₁₁* = {1,2,...,10}

Squares mod 11: 1,4,9,5,3,3,5,9,4,1. Distinct QRs = {1, 3, 4, 5, 9}. QNRs = {2, 6, 7, 8, 10}. Each has 5 elements ✓.

### 9.4 Euler's Criterion (the QR detector)

For odd prime p and `a ∈ Zₚ*`:
```
a^((p−1)/2) mod p =  +1  ⇒ a is a QR
                    −1   ⇒ a is a QNR
```

**Why it works:** From FLT, `a^(p−1) ≡ 1`. Take square root: `a^((p−1)/2) ≡ ±1`. If a is a QR (a = x²), then a^((p−1)/2) = x^(p−1) = 1. If a is a QNR, must be −1.

#### Example: Is 14 a QR mod 23?
Compute 14^((23−1)/2) = 14¹¹ mod 23. By repeated squaring: 14²=196≡12, 14⁴≡144≡6, 14⁸≡36≡13. 14¹¹ = 14⁸·14²·14¹ = 13·12·14 mod 23. 13·12 = 156 ≡ 18. 18·14 = 252 ≡ 22 ≡ **−1**. So **14 is a QNR mod 23**.

#### Example: Is 16 a QR mod 23?
16²=256≡3, 16⁴≡9, 16⁸≡81≡12. 16¹¹ = 12·3·16 mod 23 = 36·16 ≡ 13·16 = 208 ≡ **1**. So **16 is a QR mod 23**. (Verification: 4² = 16 ✓.)

### 9.5 Solving x² ≡ a (mod p) when p ≡ 3 (mod 4)

Euler's criterion says IF a solution exists. To FIND it:

- All odd primes are either `p = 4k+1` or `p = 4k+3`.
- For `p = 4k+3` (called **Blum primes**), there's a direct formula:
```
x ≡ ±a^((p+1)/4) (mod p)
```
- For `p = 4k+1`, you need the more complex Tonelli-Shanks algorithm.

> **Why crypto loves p = 4k+3:** Direct formula → fast decryption. The Rabin cryptosystem uses two such primes.

#### Worked example: solve x² ≡ 3 (mod 23)
1. Check 23 = 4·5+3 ✓ (it's 4k+3 form).
2. Check 3 is QR mod 23: by Euler's criterion (computed earlier), 3¹¹ ≡ 1 (mod 23), so yes.
3. (p+1)/4 = 24/4 = 6. So x ≡ ±3⁶ (mod 23).
4. 3⁶ = (3²)·(3⁴) = 9·81 = 9·12 = 108 ≡ 108 − 4·23 = **16** (mod 23).
5. **Solutions: x ≡ 16 or x ≡ −16 ≡ 7 (mod 23).** Verify: 16² = 256 ≡ 3 ✓, 7² = 49 ≡ 3 ✓.

### 9.6 Solving x² ≡ a (mod n) where n is composite

**Recipe:**
1. Factorize n = p₁ · p₂ · ... · pₖ.
2. Decompose into prime moduli equations: x² ≡ a (mod pᵢ) for each i.
3. Solve each (using Euler's criterion + 4k+3 formula).
4. Combine solutions using CRT.
5. **Total: 2ᵏ distinct solutions mod n** (each prime contributes 2 sign choices).

#### Worked example: x² ≡ 36 (mod 77), where 77 = 7·11

**Step 1-2:** Decompose:
- x² ≡ 36 ≡ 1 (mod 7)
- x² ≡ 36 ≡ 3 (mod 11)

**Step 3:** Solve each:
- mod 7: 7 = 4·1+3 ✓. (7+1)/4 = 2. x ≡ ±1² ≡ ±1 → x ≡ 1 or 6 (mod 7).
- mod 11: 11 = 4·2+3 ✓. (11+1)/4 = 3. x ≡ ±3³ = ±27 ≡ ±5 → x ≡ 5 or 6 (mod 11).

**Step 4:** Four CRT systems:
| System | (mod 7) | (mod 11) | x (mod 77) |
|--------|---------|----------|------------|
| 1 | 1 | 5 | 71 |
| 2 | 1 | 6 | 50 |
| 3 | 6 | 5 | 27 |
| 4 | 6 | 6 | 6 |

For System 1 worked: M=77, M₁=11, M₂=7. y₁: 11y₁≡1 mod 7 → 4y₁≡1 → y₁=2. y₂: 7y₂≡1 mod 11 → y₂=8. So x ≡ 1·11·2 + 5·7·8 = 22+280 = 302 mod 77 = 302−3·77 = **71**.

**Final Solutions: x ≡ 6, 27, 50, 71 (mod 77).** Verify each squared = 36 mod 77 ✓.

> **2ᵏ = 2² = 4 solutions** because k=2 primes.

### 9.7 Why this matters for crypto

> **Solving `x² ≡ a (mod n)` for composite n is exactly as hard as factoring n.** This is the basis of the **Rabin cryptosystem**.

If you could solve quadratic congruences mod n efficiently, you could factor n. So Rabin's security ≡ hardness of factoring (provably, unlike RSA where this is conjectured but not proven equivalent).

---

<a name="10-discrete-log"></a>
## 10. Discrete Logarithm Problem

### 10.1 The intuition

In regular math, log is easy: log₂(8) = 3. Computer takes microseconds.

But in modular arithmetic — finite fields — log is HARD. Given a, b, p, find x such that:
```
aˣ ≡ b (mod p)
```
For huge p, **best known algorithms still take exponential time**. This asymmetry — easy to compute aˣ, hard to find x given aˣ — is a **trapdoor function**, the foundation of:
- **Diffie-Hellman key exchange** (1976, the first public-key idea).
- **ElGamal encryption**.
- **Digital Signature Algorithm (DSA)**.
- **Elliptic Curve crypto** (uses discrete log over elliptic curve groups).

### 10.2 Worked example: 2ˣ ≡ 9 (mod 11)

Brute-force (small p):
- 2¹ = 2
- 2² = 4
- 2³ = 8
- 2⁴ = 16 ≡ 5
- 2⁵ = 32 ≡ 10
- 2⁶ = 64 ≡ **9** ✓

So **x = 6**. Notation: log₂(9) mod 11 = 6.

### 10.3 Worked example: 5ˣ ≡ 8 (mod 13)
- 5¹ = 5
- 5² = 25 ≡ 12
- 5³ = 5·12 = 60 ≡ **8** ✓

**x = 3.** log₅(8) mod 13 = 3.

### 10.4 Why it's hard for big p

For a 2048-bit prime p, the group has ~2²⁰⁴⁸ elements. Brute force impossible. Best known algorithms (number field sieve, baby-step giant-step) still have super-polynomial complexity.

### 10.5 Applications

| System | Uses |
|--------|------|
| Diffie-Hellman | Two parties pick secret a, b. They publicly compute gᵃ, gᵇ. Each computes (g^other)^own = g^(ab). An eavesdropper sees gᵃ, gᵇ but can't recover a or b (discrete log) → can't compute g^(ab). |
| ElGamal Encryption | Public-key encryption based on discrete log hardness. |
| DSA / Schnorr / ECDSA | Digital signatures — security rests on discrete log. |

---

<a name="11-factorization"></a>
## 11. Factorization Methods

### 11.1 Why factor?

RSA's security rests on **factoring n = p·q being infeasible**. So we study factorization methods to know:
1. What attacks exist.
2. How to choose p and q so attacks fail.

### 11.2 Fermat's Factorization

#### Intuition
Any odd composite N can be written as N = a·b. Then:
```
N = ((a+b)/2)² − ((a−b)/2)² = X² − Y²
```
So if we can write N = X² − Y² (difference of two squares), we've factored: `N = (X−Y)(X+Y)`.

**This works fast when a and b are CLOSE to each other** (i.e., when p and q are close in size).

#### Algorithm

1. a = ⌈√N⌉.
2. Compute b² = a² − N.
3. If b² is a perfect square, stop. Factors are (a−b) and (a+b).
4. Otherwise increment a and repeat.

#### Worked example: factorize 5959

- a = ⌈√5959⌉ = ⌈77.2⌉ = 78. b² = 6084 − 5959 = 125. Not a square.
- a = 79. b² = 6241 − 5959 = 282. Not a square.
- a = 80. b² = 6400 − 5959 = 441 = 21². ✓
- N = (80−21)(80+21) = **59 × 101**.

#### Why Fermat is dangerous for badly-chosen p, q

If p and q are very close (say, share half their leading bits), Fermat's method finds them in just a few iterations. **RSA p and q must be FAR apart** to resist this.

### 11.3 B-smooth and B-power-smooth (terminology for Pollard p−1)

- **B-smooth number:** a number whose **prime factors are all ≤ B**.
  - 1620 = 2²·3⁴·5 — primes are {2,3,5}, all ≤ 5, so 1620 is **5-smooth**.
  - 14 = 2·7 — has prime 7, NOT 5-smooth (5-smooth requires all primes ≤ 5).

- **B-power-smooth:** **every prime POWER** in the factorization is ≤ B.
  - 720 = 2⁴·3²·5. Prime powers: 16, 9, 5. The largest is 16. So 720 is 16-power-smooth, NOT 5-power-smooth.
  - **B-power-smooth ⊂ B-smooth** (stricter condition).

#### Practice answers
- **252 = 2²·3²·7** → primes {2,3,7} ≤ 7 → **7-smooth ✓**. Largest prime power = 7 → **7-power-smooth ✓**.
- **99 = 3²·11** → has prime 11 > 7 → **NOT 7-smooth**, also NOT 7-power-smooth.

### 11.4 Pollard's p − 1 algorithm

#### Intuition
Suppose n has a prime factor p such that **p − 1 is B-power-smooth** (only small prime power factors). Then for ANY a coprime to p:
- By FLT: a^(p−1) ≡ 1 (mod p).
- If we compute a^(B!) mod n, this exponent contains p−1 as a divisor (since p−1 has only small prime powers ≤ B, all included in B!).
- So a^(B!) ≡ 1 (mod p) → p divides (a^(B!) − 1).
- Computing gcd(a^(B!) − 1, n) gives p (or a multiple) without us knowing p directly.

#### Algorithm

```
1. Pick a (commonly a=2).
2. For B = 2, 3, 4, ...:
     a := a^B mod n           # accumulating: now a = (original)^(B!)
     d := gcd(a − 1, n)
     if 1 < d < n: return d   # nontrivial factor found
   (else continue)
3. The other factor is n/d.
```

#### Worked example: factorize n = 10001 with a = 2

- a^(2!) = 2² = 4. gcd(3, 10001) = 1. Continue.
- a^(3!) = 4³ = 64. gcd(63, 10001) = 1. Continue.
- a^(4!) = 64⁴ ≡ 5539 (mod 10001). gcd(5538, 10001) = 1. Continue.
- a^(5!) = 5539⁵ ≡ 7746 (mod 10001). gcd(7745, 10001) = 1. Continue.
- a^(6!) = 7746⁶ ≡ 1169 (mod 10001). gcd(1168, 10001) = **73**. Found!

So 73 | 10001, and 10001 / 73 = 137. **10001 = 73 × 137.**

#### Why this matters for choosing RSA primes

> **For RSA security, p and q should be chosen such that p−1 and q−1 BOTH have at least one large prime factor** ("safe primes"). Otherwise Pollard p−1 cracks RSA quickly.

**A safe prime** is one of the form `p = 2q+1` where q is also prime — then p−1 = 2q has no small prime factors.

---

<a name="12-cheat-sheet"></a>
## 12. Master Cheat Sheet (last-minute revision)

### Definitions

| Term | One-line memory hook |
|------|---------------------|
| Group | Set + 1 op + 4 props (closure, assoc, identity, inverse) |
| Abelian group | Group + commutativity |
| Ring | Set + 2 ops; abelian under +, semigroup under ×, distributive |
| Field | Ring + every nonzero element has multiplicative inverse |
| Finite field | Field with finitely many elements; size must be pⁿ |
| GF(p) | = Zₚ; the integers mod prime p |
| GF(2ⁿ) | n-bit polynomials over GF(2); used in AES |
| φ(n) | Count of integers in [1, n−1] coprime to n |
| QR | a is QR mod p ⇔ x²≡a has solutions |
| Carmichael number | Composite that fools Fermat's primality test for all bases |
| Blum prime | Prime of form 4k+3; allows direct √ formula |
| B-smooth | All prime factors ≤ B |
| B-power-smooth | All prime POWERS ≤ B |
| Cyclic group | Has a generator g; every element = gᵏ |
| Order ord(a) | Smallest n with aⁿ = e |

### Key formulas

```
φ(p) = p − 1                                 (p prime)
φ(p^e) = p^e − p^(e-1)                       (prime power)
φ(mn) = φ(m)·φ(n)                            if gcd(m,n)=1
|Zₙ*| = φ(n)

Fermat:    a^(p−1) ≡ 1 (mod p)               [gcd(a,p)=1, p prime]
           a^p ≡ a (mod p)
           a⁻¹ ≡ a^(p−2) (mod p)

Euler:     a^φ(n) ≡ 1 (mod n)                [gcd(a,n)=1]
           a⁻¹ ≡ a^(φ(n)−1) (mod n)

Euler's criterion (QR test, p odd prime):
           a^((p−1)/2) ≡ +1 ⇒ QR
                       ≡ −1 ⇒ QNR

Direct √ for p = 4k+3:
           x ≡ ±a^((p+1)/4) (mod p)

CRT (pairwise coprime mᵢ):
           M = ∏ mᵢ,  Mᵢ = M/mᵢ,  yᵢ = Mᵢ⁻¹ mod mᵢ
           x ≡ Σ aᵢ Mᵢ yᵢ (mod M)

Fermat factorization:
           N = a² − b² = (a−b)(a+b),  a starts at ⌈√N⌉

Pollard p−1:
           gcd(a^(B!) − 1, n)  for increasing B, hoping for nontrivial gcd
```

### Algorithm size cheat-sheet

| Task | Best classical complexity |
|------|---------------------------|
| Modular exponentiation aˣ mod n (n is k bits) | O(k³) using binary expansion |
| Trial division primality | O(√n) — too slow |
| Miller-Rabin (k rounds) | O(k · log³ n) |
| Discrete log mod p | sub-exponential — believed hard |
| Factoring n = pq | sub-exponential — believed hard |

### Crypto applications quick reference

| Topic in this unit | Used by |
|---------------------|---------|
| GF(2⁸) arithmetic | AES (S-box, MixColumns) |
| Fermat / Euler theorem | RSA encryption/decryption math |
| Miller-Rabin | RSA key generation (testing big random numbers for primality) |
| Fast exponentiation | All public-key encryption decryption |
| CRT | Speeding up RSA decryption |
| Quadratic congruences | Rabin cryptosystem |
| Discrete log | Diffie-Hellman, ElGamal, DSA, Elliptic Curves |
| Factoring algorithms | Attacks on RSA — guides safe prime selection |

### Common exam-trap watch-outs

1. **Fermat's test ≠ proof of primality.** Carmichael numbers fool it. Mention Miller-Rabin as the fix.
2. **Permutation group → pure transposition cipher is weak.** Closure makes multiple rounds equivalent to one.
3. **Subgroup ≠ subset.** Operations must be the same. Z₁₀ is NOT a subgroup of Z₁₂.
4. **φ(p²) ≠ φ(p)·φ(p).** Multiplicativity needs coprime args. Use rule 4 for prime powers.
5. **Inverse via FLT only for prime modulus.** Use Euler's theorem for composite modulus.
6. **Quadratic residues: half QR, half QNR** in Zₚ*.
7. **2ᵏ solutions** for x² ≡ a (mod n) when n has k distinct prime factors.
8. **Always reduce intermediate values mod n** during fast exponentiation.
9. **Fermat's factorization wants p, q close**; Pollard's p−1 wants p−1 to be B-smooth. Both attack BAD prime choices.
10. **GF(2ⁿ) is preferred over GF(p)** because every n-bit pattern is a valid element (no waste).

---

## End-of-unit motivation

Take a moment to mentally walk this chain:

> "I want to send Alice a private message over the internet. I'll use RSA. To use RSA, I need huge primes — so I use **Miller-Rabin**. I generate two big primes p, q, multiply for n. I use **Euler's totient** to compute φ(n) = (p−1)(q−1). I pick e and use **Extended Euclidean** to find d ≡ e⁻¹ mod φ(n). To encrypt, I do `c = mᵉ mod n` using **fast exponentiation**. To decrypt, I use **CRT** to speed it up: compute mod p and mod q separately, combine. The math works because of **Euler's theorem**: m^(k·φ(n)+1) ≡ m (mod n). All these operations live in the **finite field/ring Zₙ**, which is built on the **algebraic-structure foundations** of groups, rings, fields. The whole thing is secure because **factoring n is hard** — and the best attempts (Fermat factorization, Pollard p−1) are foiled if I pick p, q correctly."

If that paragraph makes sense end-to-end, **you've got Unit-1.** Everything else (RSA, AES, DH) in later units sits on this foundation.

Good luck. 🎯
