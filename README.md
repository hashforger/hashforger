<div align="center">

<img src="assets/header.svg" alt="Hash Forger" width="100%" />

</div>

## Abstract

**Hash Forger** studies the mathematics behind modern computation: the linear algebra of quantum states, the number theory that secures public-key cryptography, and the lattice problems expected to survive the quantum era. The work here is reading foundational papers, deriving results by hand, and verifying them in code.

---

## Research Interests

| Field | Core objects of study |
| :--- | :--- |
| **Quantum Computing** | Hilbert spaces, unitary evolution, quantum algorithms, error correction |
| **Number Theory & Cryptography** | Modular arithmetic, finite fields, elliptic curves, discrete logarithms |
| **Post-Quantum Cryptography** | Lattices, Learning With Errors, hash-based signatures |
| **Information Theory** | Entropy, channel capacity, randomness |
| **Distributed Consensus** | Byzantine fault tolerance, cryptographic commitments |

---

## I. Quantum Mechanics & Computation

<div align="center">
<img src="assets/bloch-sphere.svg" alt="Bloch sphere" width="320" />
</div>

A single qubit is a unit vector in $\mathbb{C}^2$, parameterised on the Bloch sphere:

```math
|\psi\rangle = \cos\frac{\theta}{2}\,|0\rangle + e^{i\varphi}\sin\frac{\theta}{2}\,|1\rangle,
\qquad \theta \in [0,\pi],\ \varphi \in [0, 2\pi)
```

Its evolution is governed by the Schrödinger equation:

```math
i\hbar\,\frac{\partial}{\partial t}\,|\psi(t)\rangle = \hat{H}\,|\psi(t)\rangle
\quad\Longrightarrow\quad
|\psi(t)\rangle = e^{-i\hat{H}t/\hbar}\,|\psi(0)\rangle
```

The Hadamard gate creates uniform superposition, the starting point of most quantum algorithms:

```math
H = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix},
\qquad
H^{\otimes n}|0\rangle^{\otimes n} = \frac{1}{\sqrt{2^n}}\sum_{x=0}^{2^n-1}|x\rangle
```

**Grover search** finds a marked item among $N$ in $O(\sqrt{N})$ queries, versus $O(N)$ classically.
**Shor's algorithm** reduces factoring $N$ to finding the period $r$ of

```math
f(x) = a^x \bmod N, \qquad a^r \equiv 1 \pmod N
```

which the Quantum Fourier Transform solves in polynomial time:

```math
\mathrm{QFT}\,|x\rangle = \frac{1}{\sqrt{N}}\sum_{k=0}^{N-1} e^{2\pi i\,xk/N}\,|k\rangle
```

---

## II. Number Theory & Public-Key Cryptography

<div align="center">
<img src="assets/elliptic-curve.svg" alt="Elliptic curve point addition" width="420" />
</div>

**RSA** rests on the hardness of factoring $n = pq$:

```math
c \equiv m^{e} \pmod n,\qquad m \equiv c^{d} \pmod n,\qquad ed \equiv 1 \pmod{\varphi(n)}
```

**Elliptic curves** over a finite field $\mathbb{F}_p$:

```math
E(\mathbb{F}_p) : y^2 \equiv x^3 + ax + b \pmod p,\qquad 4a^3 + 27b^2 \not\equiv 0 \pmod p
```

For $P \neq Q$, point addition $R = P + Q$ is given by

```math
\lambda = \frac{y_Q - y_P}{x_Q - x_P},\qquad
x_R = \lambda^2 - x_P - x_Q,\qquad
y_R = \lambda\,(x_P - x_R) - y_P
```

Security comes from the **Elliptic Curve Discrete Logarithm Problem**: given $P$ and $Q = kP$, recovering $k$ is believed infeasible classically.

**Diffie–Hellman key exchange**:

```math
A = g^{a} \bmod p,\quad B = g^{b} \bmod p,\quad K = B^{a} = A^{b} = g^{ab} \bmod p
```

---

## III. Post-Quantum Cryptography

Shor's algorithm breaks RSA and ECC. Lattice problems are the leading replacement. **Learning With Errors (LWE)**:

```math
\mathbf{b} = \mathbf{A}\mathbf{s} + \mathbf{e} \pmod q,
\qquad \mathbf{A} \in \mathbb{Z}_q^{m \times n},\ \ \mathbf{e} \leftarrow \chi^m
```

Recovering $\mathbf{s}$ from $(\mathbf{A}, \mathbf{b})$ is conjectured hard even for quantum computers. Its structured variant over the ring

```math
R_q = \mathbb{Z}_q[X]\,/\,(X^n + 1)
```

underpins **ML-KEM** (FIPS 203) and **ML-DSA** (FIPS 204).

---

## IV. Information Theory & Hash Functions

Shannon entropy measures uncertainty:

```math
H(X) = -\sum_{x \in \mathcal{X}} p(x)\,\log_2 p(x)
```

For an $n$-bit hash function, the **birthday bound** gives a collision after about

```math
P(\text{collision}) \approx 1 - e^{-k^2 / 2^{n+1}}
\quad\Longrightarrow\quad k \approx 2^{n/2}
```

so SHA-256 offers roughly $2^{128}$ collision resistance.

---

## V. Distributed Consensus

A system tolerating $f$ Byzantine faults requires

```math
n \;\geq\; 3f + 1
```

```mermaid
flowchart LR
    A[Number Theory] --> B[Public-Key Cryptography]
    C[Linear Algebra] --> D[Quantum Computing]
    D -->|Shor's algorithm| E((Breaks RSA / ECC))
    E --> F[Post-Quantum Cryptography]
    G[Lattice Theory] --> F
    B --> H[Distributed Consensus]
    F --> H
```

---

## Foundational Literature

<details>
<summary><b>Quantum Computing</b></summary>

- P. W. Shor (1994). *Polynomial-Time Algorithms for Prime Factorization and Discrete Logarithms on a Quantum Computer.* [arXiv:quant-ph/9508027](https://arxiv.org/abs/quant-ph/9508027)
- L. K. Grover (1996). *A Fast Quantum Mechanical Algorithm for Database Search.* [arXiv:quant-ph/9605043](https://arxiv.org/abs/quant-ph/9605043)
- J. Preskill (2018). *Quantum Computing in the NISQ Era and Beyond.* [arXiv:1801.00862](https://arxiv.org/abs/1801.00862)
- M. A. Nielsen & I. L. Chuang. *Quantum Computation and Quantum Information.*

</details>

<details>
<summary><b>Cryptography</b></summary>

- W. Diffie & M. Hellman (1976). *New Directions in Cryptography.*
- R. Rivest, A. Shamir & L. Adleman (1978). *A Method for Obtaining Digital Signatures and Public-Key Cryptosystems.*
- N. Koblitz (1987). *Elliptic Curve Cryptosystems.*
- S. Goldwasser, S. Micali & C. Rackoff (1985). *The Knowledge Complexity of Interactive Proof Systems.*
- O. Regev (2005). *On Lattices, Learning with Errors, Random Linear Codes, and Cryptography.*
- NIST (2024). *FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard.* [csrc.nist.gov](https://csrc.nist.gov/pubs/fips/203/final)

</details>

<details>
<summary><b>Information Theory & Distributed Systems</b></summary>

- C. E. Shannon (1948). *A Mathematical Theory of Communication.*
- L. Lamport, R. Shostak & M. Pease (1982). *The Byzantine Generals Problem.*
- M. Castro & B. Liskov (1999). *Practical Byzantine Fault Tolerance.*
- S. Nakamoto (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* [bitcoin.org](https://bitcoin.org/bitcoin.pdf)

</details>

---

<div align="center">

```math
e^{i\pi} + 1 = 0
```

<sub><i>Hash Forger: deriving, proving, implementing.</i></sub>

</div>
