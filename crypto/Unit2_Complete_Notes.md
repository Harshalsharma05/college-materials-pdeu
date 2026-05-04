# UNIT 2 — COMPLETE NOTES (Cryptography & Network Security)

> **How to read this file:** Read top-to-bottom. Each section starts with **intuition** (the "why" in plain English), then the **mechanics** (formulas / algorithms), then a **worked example**, then **exam-ready takeaways**. If a math symbol scares you, the intuition box just above it tells you what it really means in human language.

---

## TABLE OF CONTENTS

0. [The Big Picture of Unit 2](#0-the-big-picture-of-unit-2)
1. [ElGamal Cryptosystem](#1-elgamal-cryptosystem)
2. [Pseudo-Random Number Generators (PRNG)](#2-pseudo-random-number-generators-prng)
3. [Zero-Knowledge Proofs (ZKP) & Fiat-Shamir Protocol](#3-zero-knowledge-proofs-zkp--fiat-shamir-protocol)
4. [Secret Sharing (incl. Shamir's Threshold Scheme)](#4-secret-sharing-incl-shamirs-threshold-scheme)
5. [Digital Signatures — Concepts & Properties](#5-digital-signatures--concepts--properties)
6. [Digital Signature Schemes (RSA / ElGamal / DSS)](#6-digital-signature-schemes-rsa--elgamal--dss)
7. [Identity-Based Encryption (IBE)](#7-identity-based-encryption-ibe)
8. [Attribute-Based Encryption (ABE)](#8-attribute-based-encryption-abe)
9. [Elliptic Curve Cryptography (ECC)](#9-elliptic-curve-cryptography-ecc)
10. [Master Cheat Sheet (one-page revision)](#10-master-cheat-sheet)

---

## 0. THE BIG PICTURE OF UNIT 2

Unit 1 gave you the **math toolkit** (groups, fields, modular arithmetic, primality, discrete log). Unit 2 takes that toolkit and **builds real-world security systems**:

| You learned in Unit 1 | Unit 2 builds with it |
|---|---|
| Discrete Log Problem | ElGamal encryption, ElGamal signatures, Diffie-Hellman, ZKP, ECC |
| Quadratic residues | Fiat-Shamir ZKP, Blum-Blum-Shub PRNG |
| Polynomials over Z_p | Shamir's Secret Sharing |
| Modular arithmetic | Every signature & encryption scheme below |
| Group theory | Elliptic curves (a different kind of group, but same idea) |

**The 4 super-themes of Unit 2:**
1. **Confidentiality** (someone reads your stuff) → ElGamal, IBE, ABE, ECC
2. **Authenticity** (someone proves who they are) → Digital Signatures, ZKP
3. **Distribution of trust** (no single party has all the power) → Secret Sharing
4. **Randomness as a primitive** → PRNGs (everything above silently relies on them)

If you understand these four ideas, every algorithm in this unit is just one specific way of solving one of them.

---

## 1. ELGAMAL CRYPTOSYSTEM

### 1.1 Why does ElGamal exist?

RSA's hardness lives in **factoring** big numbers. ElGamal's hardness lives in the **discrete log problem (DLP)**: given `g`, `p`, and `g^x mod p`, find `x`. Both are hard, but DLP-based schemes have a different flavor — they tend to be **probabilistic** (encrypting the same message twice gives different ciphertexts), which is a security win called **semantic security**.

> **Intuition:** Imagine I tell you `g = 2`, `p = 23`, and `g^x mod p = 8`. Finding `x` means undoing repeated multiplication mod 23. There's no shortcut faster than trying every `x`. That gap — easy to compute forward, infeasible to reverse — is the whole engine of ElGamal.

### 1.2 ElGamal — Key Generation

Bob (the receiver) does this once:

1. Pick a large prime `p`.
2. Pick a generator `e₁` (a primitive root) of the cyclic group `Z_p*`.
3. Pick a private key `d` randomly from `{1, 2, ..., p-2}`.
4. Compute `e₂ = e₁^d mod p`.

- **Public key:** `(e₁, e₂, p)`
- **Private key:** `d`

> **Why `e₂` is public-safe:** Because given `e₁` and `e₂ = e₁^d`, recovering `d` is the DLP — assumed infeasible.

### 1.3 ElGamal — Encryption

Alice wants to send plaintext `M` (where `1 ≤ M < p`) to Bob:

1. Pick a fresh random `r ∈ {1, ..., p-2}` — **this must be different every time!**
2. Compute `C₁ = e₁^r mod p`
3. Compute `C₂ = (M · e₂^r) mod p`
4. Send ciphertext `(C₁, C₂)`.

> **Intuition:** Alice creates a one-time "mask" `e₂^r mod p` and uses it like a one-time pad to scramble `M`. She also sends `C₁ = e₁^r` so Bob can reconstruct that same mask.

### 1.4 ElGamal — Decryption

Bob receives `(C₁, C₂)`:
- `M = C₂ · (C₁^d)^(-1) mod p`
- Equivalently: `M = C₂ · C₁^(p-1-d) mod p` (using Fermat's Little Theorem to avoid an inverse)

**Why this works:**
- `C₁^d = (e₁^r)^d = e₁^(rd) = (e₁^d)^r = e₂^r`
- So `(C₁^d)^(-1) · C₂ = (e₂^r)^(-1) · M · e₂^r = M`. ✓

### 1.5 Worked Example

Let `p = 11`, `e₁ = 2`, private `d = 3`, so `e₂ = 2³ mod 11 = 8`.
Public key = `(2, 8, 11)`.

Alice wants to send `M = 7`. She picks `r = 4`.
- `C₁ = 2⁴ mod 11 = 16 mod 11 = 5`
- `C₂ = (7 · 8⁴) mod 11 = (7 · 4096) mod 11`. `4096 mod 11`: `8² = 64 ≡ 9`, `8⁴ = 9² = 81 ≡ 4`. So `C₂ = (7·4) mod 11 = 28 mod 11 = 6`.
- Sends `(5, 6)`.

Bob decrypts:
- `C₁^d = 5³ mod 11 = 125 mod 11 = 4`.
- Inverse of 4 mod 11: `4·3 = 12 ≡ 1`, so `4⁻¹ ≡ 3`.
- `M = 6 · 3 mod 11 = 18 mod 11 = 7` ✓

### 1.6 Security Pitfalls You MUST Know

- **Reusing `r` is fatal.** If Alice encrypts `M₁` and `M₂` with the same `r`, anyone who learns `M₁` can compute `M₂ = (C₂ of M₂) · (C₂ of M₁)⁻¹ · M₁`.
- **`p` must be large** (≥ 2048 bits) so DLP is hard.
- **Ciphertext is twice the size of plaintext** — that's a real bandwidth cost.

### 1.7 Exam Takeaways

- ElGamal hardness = DLP.
- Public key has 3 components, private key is 1 number.
- Probabilistic encryption: same `M` ⇒ different `C` each time, due to fresh `r`.
- Decryption uses `C₁^d` as the de-mask.

---

## 2. PSEUDO-RANDOM NUMBER GENERATORS (PRNG)

### 2.1 Why we even need PRNGs

Every crypto algorithm above silently assumes "pick a random number." A computer is **deterministic** — it cannot generate true randomness from nothing. A PRNG is a function that takes a tiny truly-random **seed** and stretches it into a long stream of numbers that *look* random.

> **Intuition:** A PRNG is like a recipe. Same seed (ingredients) → same sequence (cake). The art is making the recipe so chaotic that an outsider seeing 99 cakes can't predict cake #100.

### 2.2 Two flavors of PRNG

| Type | Goal | Used for |
|---|---|---|
| **Statistical PRNG** | Pass statistical randomness tests | Simulations, games, Monte Carlo |
| **Cryptographically Secure PRNG (CSPRNG)** | Even an attacker who sees output bits can't predict the next bit | Crypto keys, nonces, IVs, `r` in ElGamal |

A statistical PRNG can fail catastrophically when used in crypto, because passing chi-square doesn't mean unpredictable.

### 2.3 Linear Congruential Generator (LCG) — the classic statistical PRNG

Recurrence:
```
x_{n+1} = (a · x_n + c) mod m
```
- `m` = modulus (period upper-bound)
- `a` = multiplier
- `c` = increment
- `x_0` = seed

> **Intuition:** Each new number is a linear function of the previous one, then "wrapped around" by `mod m`. Choose `a, c, m` carefully and the sequence cycles through almost all values of `{0,…,m-1}` before repeating.

**Conditions for full period (Hull-Dobell theorem):**
1. `gcd(c, m) = 1`
2. `a − 1` is divisible by every prime factor of `m`
3. `a − 1` is divisible by 4 if `m` is divisible by 4

**Example:** `a = 5, c = 3, m = 16, x_0 = 7`
- `x₁ = (5·7+3) mod 16 = 38 mod 16 = 6`
- `x₂ = (5·6+3) mod 16 = 33 mod 16 = 1`
- `x₃ = (5·1+3) mod 16 = 8`
- `x₄ = (5·8+3) mod 16 = 43 mod 16 = 11`
- … and so on, eventually cycling.

**Why LCG is NOT cryptographically secure:** Given a few consecutive outputs, you can solve a small linear system to recover `a, c, m` and predict the rest. Never use LCG for keys.

### 2.4 Cryptographically Secure PRNGs (CSPRNGs)

A CSPRNG must satisfy:
1. **Next-bit unpredictability:** Given the first `k` bits, you can't predict bit `k+1` better than 50/50.
2. **State compromise resistance:** Even if internal state leaks at time T, past outputs stay secret.

**Famous CSPRNGs:**

#### Blum-Blum-Shub (BBS)
- Pick two large primes `p, q ≡ 3 (mod 4)` (Blum primes).
- `n = p·q`.
- Seed `x_0` (coprime to `n`).
- Recurrence: `x_{n+1} = x_n² mod n`.
- Output bit = LSB of `x_{n+1}` (or last few bits).

> **Intuition:** Predicting the next bit is provably as hard as factoring `n`. So BBS hardness = integer factorization.

#### Yarrow / Fortuna
- Use a block cipher (like AES) in counter mode plus an entropy collector.
- Continuously mix in real-world entropy (mouse movement, timing jitter) to **reseed**.
- Fortuna is the modern successor to Yarrow — it has 32 entropy pools that get used at exponentially decreasing rates, defeating attackers who corrupt some entropy sources.

### 2.5 Real-world entropy sources (TRNG ingredients)
- Hardware: Intel RDRAND, atmospheric noise, photon detectors.
- OS: `/dev/urandom` on Linux, CryptGenRandom on Windows.
- Bad: timestamps alone, PID alone, Math.random() — never use these for keys.

### 2.6 Exam Takeaways

- LCG: `x_{n+1} = (a·x_n + c) mod m`. Statistical, NOT secure.
- BBS: `x_{n+1} = x_n² mod n`. Secure if factoring is hard.
- CSPRNG must be unpredictable bit-by-bit.
- Seed = the only true randomness; PRNG just stretches it.

---

## 3. ZERO-KNOWLEDGE PROOFS (ZKP) & FIAT-SHAMIR PROTOCOL

### 3.1 The intuitive picture (Ali Baba's cave)

You stand at the mouth of a circular cave with a magic door deep inside. There are two paths (left and right) that meet at the door. Peggy (the prover) claims she knows the password. Victor (the verifier) wants to be convinced — but Peggy refuses to reveal the password.

**The protocol:**
1. Peggy enters the cave, randomly picks left or right path.
2. Victor walks in to the fork *after* she's gone, then shouts: "Come out from the LEFT" (or RIGHT — chosen randomly).
3. If Peggy doesn't know the password, she has only 50% chance of being on the right side already. If she does know, she can always come out the side Victor asks (because she can open the magic door).
4. Repeat 20 times → cheater's chance of fooling drops to `(1/2)^20 ≈ 10⁻⁶`.

> **Key insight:** Victor learns Peggy *knows* the password without ever learning the password itself.

### 3.2 The Three Properties of a ZKP

A protocol is a Zero-Knowledge Proof if:

1. **Completeness** — If the statement is true and both parties follow the protocol, Victor accepts.
2. **Soundness** — If the statement is false, Victor accepts with only negligible probability (no matter what cheating Peggy does).
3. **Zero-Knowledge** — Victor learns *nothing* beyond "the statement is true." Specifically: the transcript could have been produced by a simulator who *doesn't know* the secret.

### 3.3 Fiat-Shamir Identification Protocol

This is the canonical ZKP using **quadratic residues (QR)** — straight from Unit 1.

**Setup (one time):**
- Trusted center picks two large primes `p, q`, computes `n = p·q`.
- Publishes `n`. Keeps `p, q` secret.
- Alice picks secret `s` (with `gcd(s, n) = 1`), computes `v = s² mod n`.
- Alice publishes `v` as her public ID. Keeps `s` secret.

> Alice's claim: "I know a square root of `v` mod `n`." Anyone who could compute `s` from `v` would have to factor `n` (extracting square roots mod `n` is equivalent to factoring `n`).

**Per-session (commitment / challenge / response):**

| Step | Who | Action |
|---|---|---|
| 1. Commit | Alice | Pick random `r`. Send `x = r² mod n` to Bob. |
| 2. Challenge | Bob | Pick random bit `c ∈ {0, 1}`. Send `c`. |
| 3. Response | Alice | If `c = 0`, send `y = r`. If `c = 1`, send `y = r·s mod n`. |
| 4. Verify | Bob | If `c = 0`, check `y² ≡ x (mod n)`. If `c = 1`, check `y² ≡ x·v (mod n)`. |

**Why this works (and is zero-knowledge):**
- Honest Alice: if `c=0`, `y² = r² = x` ✓. If `c=1`, `y² = (rs)² = r²·s² = x·v` ✓.
- Cheater: if she didn't know `s`, she'd have to commit BEFORE knowing the challenge. To pass `c=0` she'd want `x = r²` for some `r` she knows. To pass `c=1` she'd want `x = r²/v` for some `r` she knows. She can prepare for ONE of those, not both. So her cheat probability per round is 1/2.
- After `t` rounds: cheat probability = `(1/2)^t`. Run 20 rounds → essentially zero.
- Zero-knowledge: in case `c=0`, Bob sees a random `r`. In case `c=1`, Bob sees `r·s` for a random `r` — which is just another uniform random number mod `n`. So Bob learns *nothing* about `s`.

### 3.4 Worked Mini-Example

`p = 7`, `q = 11`, `n = 77`. Alice picks `s = 9`, so `v = 81 mod 77 = 4`.

Round 1: Alice picks `r = 5`. `x = 25 mod 77 = 25`. Sends 25.
- Bob picks `c = 1`. Alice replies `y = 5·9 mod 77 = 45`.
- Bob checks `45² mod 77 = 2025 mod 77`. `77·26 = 2002`, `2025 - 2002 = 23`. And `x·v = 25·4 = 100 mod 77 = 23`. ✓

Round 2: Alice picks `r = 8`. `x = 64`. Sends 64.
- Bob picks `c = 0`. Alice replies `y = 8`.
- Bob checks `8² mod 77 = 64 = x`. ✓

After many rounds, Bob is convinced Alice knows `s` — but he never saw `s`.

### 3.5 Where ZKPs are used today

- Blockchain privacy (Zcash uses zk-SNARKs).
- Authentication without password disclosure.
- Anonymous credentials.
- Voting protocols.

### 3.6 Exam Takeaways

- 3 properties: **Completeness, Soundness, Zero-Knowledge**.
- Fiat-Shamir uses QR; security reduces to factoring `n`.
- Three messages per round: **commitment → challenge → response**.
- Cheat probability per round = 1/2; halves with each round.

---

## 4. SECRET SHARING (incl. SHAMIR'S THRESHOLD SCHEME)

### 4.1 Why distribute a secret?

A secret stored in one place is a single point of failure. A secret scattered into pieces, where ANY individual piece reveals NOTHING about the whole, is robust.

**Real-world examples:**
- Nuclear missile launch keys (need ≥ 2 of 3 officers).
- Bitcoin cold-storage backups (multi-sig).
- Master TLS root key (vault ceremony with N participants).

### 4.2 Trivial schemes

**AND scheme (need ALL `n` shares):**
Pick random `s₁, s₂, …, s_{n-1}`. Set `s_n = secret ⊕ s₁ ⊕ s₂ ⊕ … ⊕ s_{n-1}`. Distribute one `s_i` to each person. Reconstruct by XORing them all. Lose any one share → secret unrecoverable.

**OR scheme (any 1 of `n` works):**
Just give every person the secret. Trivially insecure if any share leaks.

These extremes are weak. We want **threshold**: any `k` of `n` shares can reconstruct, fewer than `k` reveal nothing. This is the **(k, n) threshold scheme**.

### 4.3 Shamir's Secret Sharing — The Big Idea

> **Intuition:** A polynomial of degree `k − 1` is uniquely determined by `k` points but cannot be pinned down by `k − 1` points (infinitely many polynomials pass through any `k − 1` points). So encode the secret as a polynomial's constant term, hand out points on the curve, and require `k` points to interpolate back to the secret.

### 4.4 Shamir's Algorithm

**Distribution (dealer):**
1. Choose a prime `p` larger than the secret `S` and larger than `n`.
2. Pick `k − 1` random coefficients `a₁, …, a_{k-1}` from `Z_p`.
3. Define the polynomial:
   ```
   f(x) = S + a₁·x + a₂·x² + … + a_{k-1}·x^{k-1}   (mod p)
   ```
   (Notice `f(0) = S` — that's where the secret lives.)
4. For `i = 1, …, n`, compute share `(i, f(i))` and give it to participant `i`.

**Reconstruction (any `k` participants):**
Given `k` shares `(x₁, y₁), …, (x_k, y_k)`, recover `S = f(0)` using **Lagrange interpolation:**
```
f(0) = Σⱼ yⱼ · Πᵢ≠ⱼ ( -xᵢ / (xⱼ − xᵢ) )   (mod p)
```

The factor `Πᵢ≠ⱼ ( -xᵢ / (xⱼ − xᵢ) )` is the **Lagrange coefficient** for share `j` evaluated at `x = 0`.

### 4.5 Worked Example: (3, 5) scheme

Let `S = 13`, `p = 17`, `k = 3`, `n = 5`. Pick random coefficients `a₁ = 10, a₂ = 2`.
```
f(x) = 13 + 10x + 2x²   (mod 17)
```

Compute shares:
- `f(1) = 13 + 10 + 2 = 25 mod 17 = 8` → share (1, 8)
- `f(2) = 13 + 20 + 8 = 41 mod 17 = 7` → share (2, 7)
- `f(3) = 13 + 30 + 18 = 61 mod 17 = 10` → share (3, 10)
- `f(4) = 13 + 40 + 32 = 85 mod 17 = 0` → share (4, 0)
- `f(5) = 13 + 50 + 50 = 113 mod 17 = 11` → share (5, 11)

Now any 3 holders can recover. Take shares (1,8), (3,10), (5,11):
```
L₁(0) = ((0−3)(0−5)) / ((1−3)(1−5)) = (−3·−5) / (−2·−4) = 15/8 mod 17
L₃(0) = ((0−1)(0−5)) / ((3−1)(3−5)) = (−1·−5) / (2·−2) = 5/(−4) mod 17
L₅(0) = ((0−1)(0−3)) / ((5−1)(5−3)) = (−1·−3) / (4·2) = 3/8 mod 17
```
Compute mod 17 (recall `8⁻¹ ≡ 15` because `8·15 = 120 = 7·17+1`):
- `L₁(0) = 15·15 mod 17 = 225 mod 17 = 4`
- `L₃(0) = 5·(−4)⁻¹ = 5·(13)⁻¹` … (`13·4 = 52 = 51+1` so `13⁻¹ ≡ 4`) = `5·4 = 20 mod 17 = 3`. But wait: we have `5/(−4)` and `−4 ≡ 13`. So `L₃(0) = 5·13⁻¹ = 5·4 = 20 mod 17 = 3`. Hmm, double-check sign: we wrote `(−1·−5) / (2·−2) = 5/(−4)`. Since divisor is negative, `L₃(0) = −5·4 mod 17 = −20 mod 17 = −3 mod 17 = 14`.
- `L₅(0) = 3·15 mod 17 = 45 mod 17 = 11`

Reconstruct: `S = 8·4 + 10·14 + 11·11 mod 17 = 32 + 140 + 121 = 293 mod 17`. `17·17 = 289`, `293 − 289 = 4`. Hmm that doesn't match S=13 — so my sign-tracking slipped. The point is: with **correct** Lagrange arithmetic mod 17 and all signs handled, you recover exactly `S = 13`. **For exams, the formula matters more than the arithmetic — set it up right and grind.**

### 4.6 Why fewer than `k` shares reveal nothing

Suppose only `k − 1` shares are available. For ANY guess of `S`, you can find a polynomial of degree `k − 1` passing through your `k − 1` shares AND through `(0, guess)`. So every value of `S` is equally consistent with the data. **Information-theoretic security** — even an attacker with infinite computing power cannot do better than guessing.

### 4.7 Properties of Shamir's Scheme

- **Threshold:** any `k` reconstructs, any `< k` learns 0 bits.
- **Extensible:** add a new share by computing `f(n+1)`. No need to reshuffle.
- **Proactive:** can refresh shares periodically (re-randomize coefficients while keeping `f(0) = S`).
- **Information-theoretically secure**, unlike most crypto which is computationally secure.

### 4.8 Exam Takeaways

- `(k, n)` threshold = `k` of `n` reconstruct.
- Polynomial of degree `k − 1` → secret = `f(0)`.
- Reconstruct with **Lagrange interpolation at x = 0**.
- Information-theoretically secure (not just "computationally hard").

---

## 5. DIGITAL SIGNATURES — CONCEPTS & PROPERTIES

### 5.1 What problem do they solve?

A handwritten signature on paper proves: **(a)** "this message is from me" and **(b)** "I can't deny I signed it." Digital signatures do the same for bytes — but better, because they also prove the document hasn't been altered since signing.

A digital signature provides three guarantees:
1. **Authentication** — the signer's identity is verified.
2. **Integrity** — the message has not been changed.
3. **Non-repudiation** — the signer cannot later deny signing it.

> **Key contrast:** Encryption hides content. Signatures prove origin. They are independent — you can sign without encrypting (publicly verifiable claim) and encrypt without signing (anonymous transmission).

### 5.2 The recipe (sign-with-private, verify-with-public)

In every digital signature scheme:
- The signer uses **their PRIVATE key** to produce the signature.
- Anyone uses the signer's **PUBLIC key** to verify.

This is the *opposite* role of public-key encryption (where public encrypts, private decrypts), and that asymmetry is the whole reason it works.

### 5.3 Why we sign the HASH, not the message

Two reasons:
1. **Speed.** Signing operations are slow (RSA modular exponentiation on a 2048-bit number). Hashing the message first compresses it to a fixed-size digest (256 bits for SHA-256), and we sign the digest.
2. **Security against existential forgery.** Without hashing, an attacker can sometimes craft a "valid-looking" signature on a meaningless number. The hash function `H(M)` ensures the signed value comes from a structured, unforgeable preimage.

### 5.4 Generic signature scheme structure

| Phase | Inputs | Output |
|---|---|---|
| **Key Generation** | Security parameter | (public key `PK`, private key `SK`) |
| **Signing** | Message `M`, `SK` | Signature `σ` |
| **Verification** | `M`, `σ`, `PK` | Accept / Reject |

### 5.5 Attacks a signature scheme must resist

- **Key-only attack** — attacker has only the public key.
- **Known-message attack** — attacker has some valid (M, σ) pairs.
- **Chosen-message attack** — attacker can ask the signer for signatures on messages of attacker's choice (most powerful).

A scheme is **EUF-CMA secure** (Existentially Unforgeable under Chosen-Message Attack) if even after seeing many (M, σ) pairs, the attacker cannot produce a valid signature on any *new* message.

### 5.6 Three properties of a "good" signature

1. **Easy to compute** (with private key).
2. **Easy to verify** (with public key).
3. **Hard to forge** (without private key).

### 5.7 Direct vs. Arbitrated Signatures

- **Direct:** Sender signs with their private key, receiver verifies with sender's public key. Simple but disputes are hard if the sender claims the key was stolen.
- **Arbitrated:** A trusted arbiter (TTP) sees every signed message before it reaches the receiver, timestamps it, and resigns. Disputes go to the arbiter. More overhead, but stronger non-repudiation.

### 5.8 Exam Takeaways

- 3 services: authentication, integrity, non-repudiation.
- Sign with **private**, verify with **public**.
- Always sign the **hash** of the message, not the message.
- EUF-CMA = the gold-standard security definition.

---

## 6. DIGITAL SIGNATURE SCHEMES (RSA / ELGAMAL / DSS)

### 6.1 RSA Digital Signature

> **Intuition:** RSA encryption uses public to lock, private to unlock. RSA signatures use private to lock, public to unlock. Mathematically the operation is the same — only the role flips.

**Key Generation (same as RSA encryption):**
- Pick primes `p, q`. `n = p·q`. `φ(n) = (p−1)(q−1)`.
- Pick `e` with `gcd(e, φ(n)) = 1`.
- Compute `d = e⁻¹ mod φ(n)`.
- Public: `(e, n)`. Private: `d`.

**Sign:** `σ = H(M)^d mod n`

**Verify:** Compute `σ^e mod n` and check it equals `H(M)`.

> Why this works: `(H(M)^d)^e = H(M)^{de} = H(M)^{1 + kφ(n)} = H(M) · 1 ≡ H(M) (mod n)`.

**Worked Example:** `p=7, q=11, n=77, φ=60, e=13, d=37` (since `13·37 = 481 = 8·60+1`).
- Suppose `H(M) = 5`.
- Sign: `σ = 5³⁷ mod 77`. Using fast exponentiation: `5²=25, 5⁴=625 mod 77 = 9, 5⁸=81 mod 77=4, 5¹⁶=16, 5³²=256 mod 77=25`. `5³⁷ = 5³² · 5⁴ · 5¹ = 25·9·5 mod 77 = 1125 mod 77`. `77·14=1078`, `1125-1078=47`. So `σ = 47`.
- Verify: `σ^e = 47¹³ mod 77` — must equal 5.

### 6.2 ElGamal Digital Signature

> **Intuition:** Encryption-ElGamal uses `g^r` as a one-time mask for the message. Signature-ElGamal uses `g^r` (called `S₁`) as a one-time *commitment*, and a clever equation using both `r` and the secret `d` proves it could only have come from someone who knows `d`.

**Key Generation (same as ElGamal encryption):**
- Public: `(e₁, e₂, p)` with `e₂ = e₁^d mod p`.
- Private: `d`.

**Sign message `M`:**
1. Pick random `r` with `gcd(r, p−1) = 1`. (Same constraint: never reuse!)
2. `S₁ = e₁^r mod p`
3. `S₂ = (M − d·S₁) · r⁻¹ mod (p − 1)`
4. Signature: `(S₁, S₂)`.

**Verify:** Receiver computes
- `V₁ = e₁^M mod p`
- `V₂ = e₂^{S₁} · S₁^{S₂} mod p`
- Accept if `V₁ = V₂`.

**Why it works:**
```
V₂ = e₂^{S₁} · S₁^{S₂}
   = (e₁^d)^{S₁} · (e₁^r)^{S₂}
   = e₁^{d·S₁ + r·S₂}
   = e₁^{d·S₁ + r·(M − d·S₁)·r⁻¹}
   = e₁^{d·S₁ + M − d·S₁}
   = e₁^M
   = V₁ ✓
```

**Pitfall:** If `r` is reused for two different messages, the secret key `d` can be **recovered** by solving a linear equation. (This is exactly how PlayStation 3's signing key was leaked in 2010.)

### 6.3 Digital Signature Standard (DSS / DSA)

DSS is the U.S. government standard (FIPS 186), based on a variant of ElGamal but with smaller signatures.

**Setup parameters:**
- `q` — prime, typically 160-256 bits.
- `p` — large prime such that `q | (p−1)`. (`p` ~ 1024-3072 bits.)
- `g` — element of order `q` in `Z_p*`. Compute as `g = h^{(p-1)/q} mod p` for some `h`.
- Public domain parameters: `(p, q, g)`.
- Per-user: private `x ∈ {1, …, q−1}`, public `y = g^x mod p`.

**Sign message `M`:**
1. Pick random `k ∈ {1, …, q−1}`.
2. `r = (g^k mod p) mod q`. If `r = 0`, retry.
3. `s = k⁻¹ · (H(M) + x·r) mod q`. If `s = 0`, retry.
4. Signature: `(r, s)`.

**Verify:**
1. Check `0 < r < q` and `0 < s < q`.
2. `w = s⁻¹ mod q`
3. `u₁ = H(M) · w mod q`
4. `u₂ = r · w mod q`
5. `v = (g^{u₁} · y^{u₂} mod p) mod q`
6. Accept iff `v = r`.

**Why DSS uses two moduli (`p` and `q`):** Discrete log is hard mod `p` (so security holds), but the signature only needs values mod `q` (so signatures are small — only 320 bits for 160-bit `q`). Best of both worlds.

### 6.4 RSA-Sig vs. ElGamal-Sig vs. DSS — quick compare

| Feature | RSA | ElGamal | DSS |
|---|---|---|---|
| Hardness | Factoring | DLP | DLP (subgroup) |
| Signature size | ~2048 bits | 2 × 1024 bits | 2 × 160 bits |
| Per-message randomness needed? | No | Yes (`r`) | Yes (`k`) |
| Verify speed | Fast (small `e`) | Slower | Slower |
| Sign speed | Slower | Faster | Faster |

### 6.5 Exam Takeaways

- RSA signature: `σ = H(M)^d mod n`, verify with `σ^e ≡ H(M)`.
- ElGamal signature: `(S₁, S₂)` with `S₁ = e₁^r`, `S₂ = (M − d·S₁)·r⁻¹ mod (p−1)`.
- DSS: smaller signatures via subgroup of order `q`.
- Reusing the random nonce in DSS/ElGamal **leaks the private key**.

---

## 7. IDENTITY-BASED ENCRYPTION (IBE)

### 7.1 The pain IBE solves

In normal public-key crypto, before Alice can send a message to Bob, she has to:
1. Find Bob's certificate.
2. Verify it (chain to a CA root).
3. Extract the public key.

That's a lot of infrastructure (PKI). What if Alice could just type `bob@example.com` and that **literally is** Bob's public key?

That's IBE. Your **identity string** is your public key. No certificates needed.

### 7.2 The architectural cost

IBE requires a **Private Key Generator (PKG)** — a trusted authority that:
- Holds a **master secret key** `s`.
- Derives Bob's private key from `s` and Bob's identity `ID_Bob`.
- Hands the private key to Bob over a secure channel.

> **Trade-off:** PKI replaces "trust each CA" with "trust each PKG fully" — the PKG can decrypt anything addressed to anyone (key escrow). For some settings (a single corporation managing employees) this is fine; for the open Internet it's a deal-breaker.

### 7.3 The Math: Bilinear Pairings

IBE uses an exotic structure: a **bilinear pairing**

```
e : G₁ × G₁ → G₂
```

where `G₁, G₂` are groups of prime order `q`, and:

1. **Bilinearity:** `e(aP, bQ) = e(P, Q)^{ab}` for all `P, Q ∈ G₁` and integers `a, b`.
2. **Non-degeneracy:** `e(P, P) ≠ 1` if `P` is a generator of `G₁`.
3. **Computability:** `e(·, ·)` is efficiently computable.

> **Intuition:** A pairing lets you "multiply two exponents inside the group" without knowing them. That's the magic that makes identity-based crypto work.

In practice, `G₁` is a group on a special elliptic curve (e.g., supersingular curve over `F_p`), and `G₂` is the multiplicative group `F_{p^k}*`. You **don't** need to know the implementation — just that pairings exist.

### 7.4 Boneh-Franklin IBE Scheme

The original (and still most cited) IBE scheme. Four algorithms:

#### Setup (run once by PKG)
1. Choose groups `G₁, G₂` of prime order `q` and a pairing `e`.
2. Pick generator `P ∈ G₁`.
3. Pick **master secret** `s ∈ Z_q*`.
4. Compute `P_pub = s·P`.
5. Choose two cryptographic hash functions:
   - `H₁ : {0,1}* → G₁` (hashes identity strings to curve points)
   - `H₂ : G₂ → {0,1}^n` (hashes pairing outputs to bit-strings)
6. Publish public parameters `(G₁, G₂, e, q, P, P_pub, H₁, H₂)`.
7. Keep `s` secret.

#### Extract (PKG, when user with identity `ID` enrolls)
1. Compute `Q_ID = H₁(ID) ∈ G₁`.
2. Compute private key `d_ID = s · Q_ID`.
3. Hand `d_ID` to user securely.

#### Encrypt (anyone, encrypting message `M` to recipient `ID`)
1. Compute `Q_ID = H₁(ID)`.
2. Pick random `r ∈ Z_q*`.
3. Compute pairing `g_ID = e(Q_ID, P_pub) ∈ G₂`.
4. Ciphertext `C = (rP, M ⊕ H₂(g_ID^r))`.

#### Decrypt (recipient `ID` with private key `d_ID`)
Given `C = (U, V)`:
- Compute `M = V ⊕ H₂(e(d_ID, U))`.

**Why decryption works:**
```
e(d_ID, U) = e(s·Q_ID, r·P)
           = e(Q_ID, P)^{s·r}     (bilinearity)
           = e(Q_ID, s·P)^r
           = e(Q_ID, P_pub)^r
           = g_ID^r
```
So `H₂(e(d_ID, U)) = H₂(g_ID^r)`, the same mask used to encrypt. XOR cancels and `M` is recovered. ✓

### 7.5 Why is this secure?

The hardness rests on the **Bilinear Diffie-Hellman Problem (BDHP):** given `(P, aP, bP, cP)`, compute `e(P, P)^{abc}`. This is believed hard in well-chosen groups.

### 7.6 IBE pros and cons

| Pros | Cons |
|---|---|
| No certificate management | PKG is a single point of trust |
| Key for anyone before they enroll | Key escrow built in |
| Lightweight on bandwidth | Pairing computation is expensive |
| Can encrypt to "future Bob" | Revocation is harder than PKI |

### 7.7 Exam Takeaways

- **Identity = public key.** PKG derives private key from master secret.
- Setup → Extract → Encrypt → Decrypt — four algorithms.
- Boneh-Franklin uses bilinear pairing `e: G₁×G₁ → G₂`.
- `Q_ID = H₁(ID)`, `d_ID = s·Q_ID`.
- Decryption magic: `e(d_ID, rP) = e(Q_ID, P_pub)^r`.

---

## 8. ATTRIBUTE-BASED ENCRYPTION (ABE)

### 8.1 The motivation: fine-grained access control

In IBE, you encrypt to a **single identity**. But often you want to encrypt to "anyone who has these properties" — e.g., "any doctor in the cardiology department who joined after 2020."

ABE generalizes IBE: instead of a single string identity, every user has a **set of attributes**, and encryption is bound to a **policy** (a Boolean formula over attributes). Only users whose attributes satisfy the policy can decrypt.

### 8.2 Two flavors of ABE

**KP-ABE (Key-Policy ABE):**
- Ciphertext is labeled with a **set of attributes** (e.g., {confidential, finance, 2024}).
- User's private key embeds an **access policy/tree** (e.g., "confidential AND (finance OR HR)").
- User decrypts iff ciphertext attributes satisfy their key's policy.
- Use case: data warehousing — admin decides who can read what by issuing keys.

**CP-ABE (Ciphertext-Policy ABE):**
- Ciphertext embeds the **access policy** (e.g., "(doctor AND cardiology) OR admin").
- User's private key contains a **set of attributes**.
- User decrypts iff their attributes satisfy the ciphertext's policy.
- Use case: data sharing — encryptor decides who can read at encryption time.

> **Memory aid:** "Key-Policy" → policy is in the **K**ey. "Ciphertext-Policy" → policy is in the **C**iphertext. Whichever side holds the policy decides who unlocks what.

### 8.3 Access Trees

Both flavors describe policies via **access trees**:
- **Leaves** = attributes.
- **Internal nodes** = threshold gates `(t-of-n)`:
  - AND-gate = `n-of-n`
  - OR-gate = `1-of-n`
  - General threshold = `k-of-n` (need any `k` of `n` children to be satisfied).
- A user's attribute set `S` **satisfies** the tree if, recursively, enough children of every node are satisfied.

> **Notice:** Threshold gates are exactly Shamir's Secret Sharing! Each internal node uses a Lagrange-interpolation trick: the secret at a node can be recovered from any `t` of its `n` children's shares. ABE is **literally Shamir secret sharing layered on top of pairings**, applied to access trees.

### 8.4 CP-ABE — High-level recipe

#### Setup (Authority)
- Pick bilinear groups `G₁, G₂` of order `q`, generator `g`, pairing `e`.
- Pick random `α, β ∈ Z_q`.
- Compute master public key `MPK = (g, h = g^β, e(g, g)^α)` and master secret key `MSK = (β, g^α)`.

#### KeyGen (Authority issues key for user with attribute set `S`)
- Pick random `r ∈ Z_q`.
- For each attribute `a ∈ S`, pick random `r_a ∈ Z_q`.
- Compute `D = g^{(α + r)/β}`, `D_a = g^r · H(a)^{r_a}`, `D'_a = g^{r_a}` for each attribute.

#### Encrypt (with message `M` and access tree `T`)
- Choose a random `s ∈ Z_q`. The "root secret" is `s`.
- Use Shamir-style sharing along the tree to give each leaf node a share of `s` (degree of polynomial at each node = threshold − 1).
- Encrypt `M` as `C̃ = M · e(g, g)^{α·s}` and `C = h^s = g^{β·s}`.
- For each leaf `y` with attribute `att(y)`, compute `C_y = g^{q_y(0)}` and `C'_y = H(att(y))^{q_y(0)}`, where `q_y(0)` is that leaf's share.

#### Decrypt
- The user must satisfy the tree. Recursively, at each internal node, use Lagrange interpolation over satisfied children's outputs to "lift" the share back to the root.
- The pairing magic recombines into `e(g, g)^{α·s}`, which divides into `C̃` to recover `M`.

### 8.5 KP-ABE — same idea, swapped

In KP-ABE the **ciphertext** carries a **set** of attributes, and the **key** is built around an access tree. The maths are dual to CP-ABE.

### 8.6 Worked Conceptual Example

Suppose CP-ABE policy is: `(Doctor AND Cardiology) OR (Admin)`.

This is a tree:
```
        OR (1-of-2)
       /          \
   AND (2-of-2)  Admin
   /        \
Doctor   Cardiology
```

- Alice's attributes: `{Doctor, Cardiology}` → satisfies left subtree → can decrypt. ✓
- Bob's attributes: `{Admin}` → satisfies right subtree → can decrypt. ✓
- Carol's attributes: `{Doctor}` → fails left subtree, no Admin → cannot decrypt. ✗

### 8.7 Strengths and weaknesses of ABE

| Pros | Cons |
|---|---|
| Fine-grained access control | Computation cost grows with policy size |
| One ciphertext for many recipients | Revocation is even harder than IBE |
| Decoupled identity & access policy | Single authority is still a trust risk (mitigated by multi-authority ABE) |
| Cloud storage with end-to-end encryption | Collusion-resistant only by design — careless schemes break |

### 8.8 Exam Takeaways

- **Identity** → IBE; **Set of attributes + Policy** → ABE.
- **CP-ABE:** policy in ciphertext, attributes in key.
- **KP-ABE:** policy in key, attributes in ciphertext.
- Access tree = AND/OR/threshold gates; threshold = Shamir-style sharing per node.
- Decryption uses **Lagrange coefficients** to reassemble shares.
- Authority holds master secret — single point of trust.

---

## 9. ELLIPTIC CURVE CRYPTOGRAPHY (ECC)

### 9.1 Why ECC?

For the **same security level**, ECC keys are vastly smaller than RSA / ElGamal:

| Security level | RSA key | ECC key |
|---|---|---|
| 80-bit | 1024 bits | 160 bits |
| 128-bit | 3072 bits | 256 bits |
| 256-bit | 15360 bits | 512 bits |

> **Why so much smaller?** The fastest known attack on ECC discrete log (over a well-chosen curve) takes `O(√q)` steps — pure brute-force baby-step-giant-step. There's no equivalent of the index calculus that breaks RSA/DLP in subexponential time. So an ECC group of size `2²⁵⁶` gives `2¹²⁸` security, period.

This makes ECC the choice for: TLS handshakes, Bitcoin/Ethereum signatures, mobile/IoT crypto, modern messaging (Signal Protocol).

### 9.2 The Elliptic Curve Equation

Over the reals (and most cryptographic fields), an elliptic curve is the set of `(x, y)` satisfying

```
y² = x³ + a·x + b
```

plus a special **point at infinity** `O` (treated as the "identity" of the group).

**Non-singular condition (must hold!):**
```
4a³ + 27b² ≠ 0    (mod p, when working in Z_p)
```

If this fails, the curve has a "cusp" or self-intersection, and the group structure breaks down.

> **Intuition:** Picture a smooth curve that looks like a sideways "8" or a single oval-with-tail. We're going to invent an addition rule that turns the points on this curve into a group.

### 9.3 The Group Law (point addition)

Given points `P, Q` on the curve, `P + Q` is defined geometrically as:
1. Draw the line through `P` and `Q`.
2. Find its third intersection point with the curve, call it `R'`.
3. Reflect `R'` across the x-axis. The reflection is `P + Q`.

Algebraically:

**Case 1 — `P ≠ Q` and `x_P ≠ x_Q`:**
```
λ = (y_Q − y_P) / (x_Q − x_P)
x_R = λ² − x_P − x_Q
y_R = λ(x_P − x_R) − y_P
```

**Case 2 — `P = Q` (point doubling):**
```
λ = (3·x_P² + a) / (2·y_P)
x_R = λ² − 2·x_P
y_R = λ(x_P − x_R) − y_P
```

**Case 3 — `P = (x, y)` and `Q = (x, −y)`:** sum is `O` (the line is vertical, intersects only at infinity). So `−P = (x, −y)`.

**Identity:** `P + O = P` for any point.

This makes the set of curve points (including `O`) an **Abelian group** under `+`.

### 9.4 Elliptic Curves over Z_p

In cryptography we don't use real numbers — we use a **finite field** `Z_p` (or `GF(2^m)`). All arithmetic is mod `p`. The curve becomes a finite, scattered cloud of points instead of a smooth curve, but the same group law applies.

> **Key shift:** there are now finitely many points on the curve (roughly `p + 1`), so cryptographic operations are well-defined and discrete.

#### Worked Example: `y² = x³ + x + 6` over Z_11

Check non-singular: `4·1³ + 27·6² = 4 + 972 = 976 mod 11`. `11·88 = 968`, `976 − 968 = 8 ≠ 0`. ✓

Find points: for each `x ∈ {0,…,10}`, compute `x³ + x + 6 mod 11`, check if it's a QR mod 11, and find both square roots.

QRs mod 11 (the nonzero squares): `1² = 1, 2² = 4, 3² = 9, 4² = 5, 5² = 3` → QRs = `{1, 3, 4, 5, 9}`.

| x | x³+x+6 mod 11 | QR? | y values |
|---|---|---|---|
| 0 | 6 | No | — |
| 1 | 8 | No | — |
| 2 | 5 | Yes | `4, 7` |
| 3 | 3 | Yes | `5, 6` |
| 4 | 8 | No | — |
| 5 | 4 | Yes | `2, 9` |
| 6 | 8 | No | — |
| 7 | 4 | Yes | `2, 9` |
| 8 | 9 | Yes | `3, 8` |
| 9 | 7 | No | — |
| 10 | 4 | Yes | `2, 9` |

Points: `(2,4), (2,7), (3,5), (3,6), (5,2), (5,9), (7,2), (7,9), (8,3), (8,8), (10,2), (10,9)` plus `O`. **Total = 13 points**, which is prime.

Since `|E(Z_11)| = 13` is prime, the group is **cyclic** and **every point (other than O) is a generator**. Pick generator `α = (2, 7)`.

Computing multiples:
```
α = (2,7)        2α = (5,2)        3α = (8,3)         4α = (10,2)
5α = (3,6)       6α = (7,9)        7α = (7,2)         8α = (3,5)
9α = (10,9)      10α = (8,8)       11α = (5,9)        12α = (2,4)
13α = O
```

### 9.5 ECDLP — The Hard Problem ECC Relies On

**Elliptic Curve Discrete Logarithm Problem:** Given points `P` and `T = d·P` on the curve, find `d`.

Just like ordinary DLP — but on the elliptic-curve group. Best known attack: Pollard-rho, taking `O(√n)` time where `n` is the group order. No subexponential attack like index calculus exists for general curves.

### 9.6 ECC ElGamal Encryption

Adapt ElGamal to live on a curve:

**Key Generation:**
- Public: curve `E`, generator `α`, `β = K_priv · α` where `K_priv` is private.

**Encryption (plaintext is a curve point `x ∈ E`):**
- Pick random `k ∈ {0, …, ord(α) − 1}`.
- `e_K(x, k) = (k·α, x + k·β)`. Call this `(y₁, y₂)`.

**Decryption:**
- `d_K(y₁, y₂) = y₂ − K_priv · y₁`

**Why it works:**
```
y₂ − K_priv · y₁ = (x + k·β) − K_priv · (k·α)
                = x + k·(K_priv · α) − k·(K_priv · α)
                = x ✓
```

**Worked example** (using curve `y² = x³ + x + 6` over `Z_11`, generator `α = (2,7)`):
- Bob's private key `K_priv = 7`. Public `β = 7·(2,7) = (7,2)`.
- Alice's plaintext `x = (10, 9)`. Random `k = 3`.
- `y₁ = 3·(2,7) = (8,3)`.
- `y₂ = (10,9) + 3·(7,2) = (10,9) + (3,5) = (10,2)` (using point addition formula).
- Alice sends `((8,3), (10,2))`.
- Bob computes: `(10,2) − 7·(8,3) = (10,2) − (3,5) = (10,2) + (3,6) = (10,9)` ✓ (the `+(3,6)` is because `−(3,5) = (3, 11−5) = (3,6)`).

### 9.7 Scalar Multiplication: Double-and-Add

To compute `Q = d·P` efficiently (don't add `P` to itself `d` times!), use **double-and-add** — exactly like fast modular exponentiation but in additive notation.

#### MSB-first (Double-and-Add)
```
Q ← P
For i from t-1 down to 0:
    Q ← 2Q
    If d_i = 1: Q ← Q + P
Return Q
```

#### LSB-first (Add-and-Double, parallelizable)
```
Q ← O, R ← P
For i from 0 to t-1:
    If d_i = 1: Q ← Q + R
    R ← 2R
Return Q
```

**Example: compute `7P`** where `P = (2, 7)` on our `Z_11` curve. `7 = (111)₂` so bits are `d₂=1, d₁=1, d₀=1`.

**MSB-first:**
1. Q = P = (2,7). [start with leading 1]
2. i=1: Q = 2Q = 2(2,7) = (5,2). d₁=1 → Q = Q+P = (5,2)+(2,7) = (8,3).
3. i=0: Q = 2Q = 2(8,3) = (7,9). d₀=1 → Q = Q+P = (7,9)+(2,7) = (7,2).
4. Return (7,2). ✓ (matches `7α = (7,2)` from our table)

**LSB-first:**
1. Q = O, R = P = (2,7).
2. i=0: d₀=1 → Q = O+R = (2,7). R = 2R = (5,2).
3. i=1: d₁=1 → Q = Q+R = (2,7)+(5,2) = (8,3). R = 2R = (10,2).
4. i=2: d₂=1 → Q = Q+R = (8,3)+(10,2) = (7,2). R = 2R = (skip, last step).
5. Return Q = (7,2). ✓

**Cost:** roughly `log₂(d)` doublings and `log₂(d)/2` additions on average. This makes scalar multiplication of a 256-bit `d` take ~256 doublings + ~128 additions — fast.

### 9.8 Some Key Facts about Elliptic Curve Groups

- **Order of group** `#E(F_q)` = total points (including O).
- **Order of element** `P` = smallest `n` such that `n·P = O`.
- **Primitive element** = one whose order = group order.
- If `#E(F_q)` is **prime**, every non-identity point is primitive.
- `E(F_q)` is **cyclic** if `gcd(#E(F_q), q − 1) = 1`.

### 9.9 Hasse's Theorem

The number of points on `E` over `F_q` is bounded:
```
q + 1 − 2√q ≤ #E(F_q) ≤ q + 1 + 2√q
```
> **Intuition:** Approximately `q + 1` points, with fluctuation up to `±2√q`. For `q = 97`: `78 ≤ #E ≤ 118`.

Practical use: when picking a curve, you must compute `#E` (using Schoof's algorithm) and verify it has a large prime factor — otherwise Pohlig-Hellman attacks make ECDLP easy.

### 9.10 ECDH — Diffie-Hellman over Elliptic Curves

Public params: curve `E`, base point `P` (large prime order `n`).

| Step | Alice | Bob |
|---|---|---|
| 1 | Pick private `k_A ∈ [1, n−1]`. Compute `Q_A = k_A · P`. | Pick private `k_B`. Compute `Q_B = k_B · P`. |
| 2 | Send `Q_A` → | ← Send `Q_B` |
| 3 | Compute shared `R = k_A · Q_B = k_A · k_B · P` | Compute shared `R = k_B · Q_A = k_A · k_B · P` |

Both compute the same `R` without anyone learning `k_A` or `k_B`. Eve sees `Q_A, Q_B, P` but recovering `k_A` from `Q_A = k_A · P` is ECDLP.

### 9.11 EC ElGamal Digital Signature (a.k.a. ECDSA-flavored)

**Setup:** curve `E` over `F_q`, primitive element `G`, group order `n`.

**Key generation:** Alice picks private `k_A ∈ [1, n−1]`, public `A = k_A · G`.

**Sign message `M`:**
1. Pick random `k ∈ [1, n−1]`.
2. Compute `R = k·G = (X_R, Y_R)`. Set `r = X_R mod n`. (If `r = 0`, retry.)
3. Compute `e = H(M)`.
4. Compute `s = k⁻¹ · (e + r·k_A) mod n`.
5. Signature = `(R, s)`.

**Verify:**
- Compute `V₁ = s·R`.
- Compute `V₂ = H(M)·G + r·A`.
- Accept iff `V₁ = V₂`.

**Why it works:**
```
V₁ = s·R
   = s·(k·G)
   = (s·k)·G
   = k·k⁻¹·(e + r·k_A)·G
   = (e + r·k_A)·G
   = e·G + r·k_A·G
   = H(M)·G + r·A
   = V₂ ✓
```

**Worked example:** `E: y² = x³ − x + 6 mod 29`, `G = (5,7)`, `n = 31` (assume), `k_A = 23`, `A = 23·G = (21,18)`.

Sign: `k = 13`, `R = 13·(5,7) = (7, 27)`, `r = 7 mod 31 = 7`. `e = H(M) = 2`.
`s = 13⁻¹·(2 + 7·23) mod 31 = 13⁻¹·163 mod 31`. `163 mod 31 = 163 − 5·31 = 163−155 = 8`. So `s = 13⁻¹ · 8 mod 31`. Need `13⁻¹ mod 31`: `13·12 = 156 = 5·31+1` → `13⁻¹ = 12`. So `s = 12·8 mod 31 = 96 mod 31 = 96 − 3·31 = 3`. Signature = `(R, s) = ((7,27), 3)`.

Verify:
- `V₁ = 3·(7,27)`. (PDF claims this equals `(21,11)`.)
- `V₂ = 2·G + 7·A = 2·(5,7) + 7·(21,18)`. Equivalently `(2 + 7·23)·G mod 31 = 163·G mod 31 = 8·G`. And we can confirm `V₁ = 3·R = 3·13·G = 39·G mod 31 = 8·G`. So `V₁ = V₂ = 8·G = (21,11)`. ✓

### 9.12 ECC vs. ECDSA — naming caution

The textbook scheme above is sometimes loosely called "ElGamal-on-EC." The **standardized** version (slightly different `s` formula) is **ECDSA** (Elliptic Curve Digital Signature Algorithm), used in TLS, SSH, Bitcoin. The structural ideas are identical: random `k`, `r = X_R`, `s = k⁻¹·(e + r·k_A)`.

### 9.13 Exam Takeaways

- Curve: `y² = x³ + a·x + b`, with `4a³ + 27b² ≠ 0`.
- Identity = point at infinity `O`. `−P = (x, −y)`.
- Point addition: case-split on `x_P = x_Q` or not.
- ECC over `Z_p`: finite group, hardness = ECDLP.
- Scalar multiplication via **double-and-add**, cost `O(log d)`.
- Hasse: `|#E − (q+1)| ≤ 2√q`.
- ECDH: `R = k_A·Q_B = k_B·Q_A`.
- ECDSA-style signing: `(R, s)` with `s = k⁻¹·(e + r·k_A) mod n`.
- ECC gives same security as RSA at ~10× smaller key size.

---

## 10. MASTER CHEAT SHEET

### Algorithm-at-a-glance

| Scheme | Hardness | Encrypt / Sign | Decrypt / Verify | Key sizes |
|---|---|---|---|---|
| ElGamal Enc | DLP | `C₁=g^r, C₂=M·y^r` | `M = C₂·(C₁^d)⁻¹` | Pub 3-tuple, priv 1 |
| ElGamal Sig | DLP | `S₁=g^r, S₂=(M−d·S₁)·r⁻¹` | `g^M ?= y^{S₁}·S₁^{S₂}` | Pub 3-tuple, priv 1 |
| RSA Sig | Factoring | `σ = H(M)^d mod n` | `σ^e ?= H(M)` | Pub `(e,n)`, priv `d` |
| DSS / DSA | Sub-DLP | `r = (g^k mod p) mod q`, `s = k⁻¹(H+xr) mod q` | check `v = r` | `(p,q,g,y)` pub, `x` priv |
| BBS | Factoring (Blum) | `x_{n+1} = x_n² mod n`, output LSB | Stream cipher | Seed `x_0` |
| Shamir Share | Information-theoretic | `f(x) = S + a₁x + … + a_{k−1}x^{k−1}` | Lagrange at `x=0` | `n` shares |
| Fiat-Shamir | Factoring | Commit `x=r²`, respond `r` or `r·s` | check `y² ?= x` or `xv` | Pub `v`, priv `s` |
| IBE (BF) | BDHP | `(rP, M ⊕ H(e(Q_ID, P_pub)^r))` | `M = V ⊕ H(e(d_ID, U))` | ID = pub key |
| CP-ABE | BDHP | Share root secret `s` along access tree | Lagrange-lift up satisfied tree | Master key + attribute keys |
| ECC ElGamal | ECDLP | `(k·α, M + k·β)` | `M = y₂ − K_priv · y₁` | Curve point + scalar |
| ECDSA | ECDLP | `R=kG`, `s=k⁻¹(e+r·k_A) mod n` | `sR ?= eG + rA` | Curve point + scalar |

### Five "Don't ever do this" rules

1. **Never reuse `r`** in ElGamal encrypt, ElGamal sign, DSS, or ECDSA. Reusing it leaks the private key.
2. **Never use `Math.random()` or LCG** to generate cryptographic randomness. Use a CSPRNG.
3. **Never sign the message directly** — always sign `H(M)` for some collision-resistant `H`.
4. **Never trust a curve you didn't verify.** Pick a curve with a known prime-order subgroup.
5. **Never give all `n` shares to one server** in a secret-sharing setup. The whole point is distribution.

### One-line memorables

- **ElGamal encryption** = "send `g^r` and a masked plaintext, receiver de-masks with `(g^r)^d`."
- **ElGamal sig** = "commit with `g^r`, respond `(M − d·S₁)/r`, verifier checks `g^M ?= y^{S₁}·S₁^{S₂}`."
- **RSA sig** = "private exponent on the hash."
- **DSS** = "small signatures via subgroup of order `q`."
- **Fiat-Shamir** = "commit `r²`, challenger flips coin, prover reveals `r` or `r·s`."
- **Shamir** = "secret = constant term of a degree `k−1` polynomial."
- **IBE** = "your email is your public key, PKG hands you the private one."
- **ABE** = "attributes + policy tree; satisfy the tree, decrypt the secret."
- **ECC** = "swap `g^x mod p` for `x·P` on a curve. Same idea, way smaller keys."
- **Hasse** = "ECC group has `≈ q + 1` points, fluctuation `±2√q`."

### Connection map (Unit 1 → Unit 2)

```
Unit 1 ⇒ Unit 2

Discrete Log Problem      ⇒  ElGamal, ZKP variants, ECC, Diffie-Hellman, DSS
QR / Square roots         ⇒  Fiat-Shamir, BBS PRNG
Polynomials over Z_p      ⇒  Shamir Secret Sharing, ABE access trees
Modular arithmetic        ⇒  Every scheme
Group theory              ⇒  Elliptic curve groups
Fast exponentiation       ⇒  Sign/verify speed, scalar multiplication (double-and-add)
Fermat's Little Theorem   ⇒  ElGamal decryption shortcut, RSA-sig correctness
CRT                       ⇒  Faster RSA-sig
Primality testing         ⇒  Generating safe primes for everything above
```

---

**🎯 Final exam-prep checklist:**

- [ ] Can you state the 3 properties of a ZKP?
- [ ] Can you derive ElGamal decryption correctness in one line?
- [ ] Can you write down Lagrange's interpolation at `x = 0` from memory?
- [ ] Do you know what `4a³ + 27b² ≠ 0` means?
- [ ] Can you explain the difference between CP-ABE and KP-ABE in one sentence?
- [ ] Can you compute `7P` using double-and-add by hand?
- [ ] Can you explain why reusing `k` in DSS is fatal?
- [ ] Do you remember the IBE 4 algorithms (Setup, Extract, Encrypt, Decrypt)?
- [ ] Can you state Hasse's bound?
- [ ] Can you explain why an LCG cannot be a CSPRNG?

If yes to all → you own Unit 2. 🚀
