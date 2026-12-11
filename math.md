# Foundations of Pure Mathematics: Set Theory, Number Systems, Abstract Algebra, and Real Analysis

> *A formal, graduate-level exposition progressing from the Zermelo–Fraenkel axioms of set theory through the set-theoretic construction of the classical number systems ($\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}$) to the core theorems of abstract algebra and real analysis.*

---

## Preface and Conventions

This monograph develops four foundational pillars of modern pure mathematics in a unified, self-contained logical order:

1. **Part I** formulates Zermelo–Fraenkel set theory with the Axiom of Choice ($\mathsf{ZFC}$) as a rigorous foundation for mathematical objects, relations, functions, orderings, and cardinality.
2. **Part II** executes the classical set-theoretic construction of the number systems—passing successively from von Neumann natural numbers $\mathbb{N}$, to integers $\mathbb{Z}$ via the Grothendieck group construction, to rationals $\mathbb{Q}$ via the field of fractions, to reals $\mathbb{R}$ via Dedekind cuts (with comparison to Cauchy completion), and to complex numbers $\mathbb{C}$ via ordered pairs of reals.
3. **Part III** introduces abstract algebra—groups, rings, modules, linear algebra, fields, and Galois theory—establishing their structural classification theorems.
4. **Part IV** develops real analysis from metric space topology through one-variable and multivariable calculus to Lebesgue measure theory, $L^p$ spaces, and differentiation of measures.

Throughout the text, every axiom, definition, lemma, proposition, theorem, and corollary is accompanied by citations to standard reference works listed in the **Bibliography** at the end of the document. First-order logical symbols ($\forall, \exists, \exists!, \land, \lor, \neg, \implies, \iff$) are used in their standard mathematical sense. When a proof is omitted or abbreviated in the interest of space, a precise proof sketch or structural argument is provided alongside references to complete proofs.

---

## Contents

- **Part I: Axiomatic Set Theory**
  - [Chapter 1. The Axioms of Zermelo–Fraenkel Set Theory ($\mathsf{ZFC}$)](#chapter-1-the-axioms-of-zermelofraenkel-set-theory-mathsfzfc)
  - [Chapter 2. Relations, Functions, Orderings, and Cardinality](#chapter-2-relations-functions-orderings-and-cardinality)
- **Part II: Set-Theoretic Construction of the Number Systems**
  - [Chapter 3. The Natural Numbers ($\mathbb{N}$)](#chapter-3-the-natural-numbers-mathbbn)
  - [Chapter 4. The Integers ($\mathbb{Z}$)](#chapter-4-the-integers-mathbbz)
  - [Chapter 5. The Rational Numbers ($\mathbb{Q}$)](#chapter-5-the-rational-numbers-mathbbq)
  - [Chapter 6. The Real Numbers ($\mathbb{R}$)](#chapter-6-the-real-numbers-mathbbr)
  - [Chapter 7. The Complex Numbers ($\mathbb{C}$)](#chapter-7-the-complex-numbers-mathbbc)
- **Part III: Abstract Algebra**
  - [Chapter 8. Group Theory](#chapter-8-group-theory)
  - [Chapter 9. Ring Theory](#chapter-9-ring-theory)
  - [Chapter 10. Modules and Linear Algebra](#chapter-10-modules-and-linear-algebra)
  - [Chapter 11. Field Theory and Galois Theory](#chapter-11-field-theory-and-galois-theory)
- **Part IV: Real Analysis**
  - [Chapter 12. Metric Space Topology](#chapter-12-metric-space-topology)
  - [Chapter 13. Real Sequences, Infinite Series, and Continuity](#chapter-13-real-sequences-infinite-series-and-continuity)
  - [Chapter 14. Differential Calculus of One Variable](#chapter-14-differential-calculus-of-one-variable)
  - [Chapter 15. Riemann and Riemann–Stieltjes Integration](#chapter-15-riemann-and-riemannstieltjes-integration)
  - [Chapter 16. Sequences and Series of Functions](#chapter-16-sequences-and-series-of-functions)
  - [Chapter 17. Multivariable Differential Calculus in $\mathbb{R}^n$](#chapter-17-multivariable-differential-calculus-in-mathbbrn)
  - [Chapter 18. Measure Theory and Lebesgue Integration](#chapter-18-measure-theory-and-lebesgue-integration)
- [Bibliography](#bibliography)

---

# Part I: Axiomatic Set Theory

## Chapter 1. The Axioms of Zermelo–Fraenkel Set Theory ($\mathsf{ZFC}$)

Zermelo–Fraenkel set theory with the Axiom of Choice ($\mathsf{ZFC}$) is formulated in first-order predicate logic with equality ($=$) and a single non-logical binary predicate symbol $\in$ (membership). Every object in the universe of discourse is a *set*. We write $x \notin y$ for $\neg(x \in y)$.

### 1.1 The Axioms of $\mathsf{ZFC}$

**Axiom 1.1 (Axiom of Extensionality).** *Two sets are equal if and only if they have the same elements:*
$$\forall A\,\forall B\;\bigl(\forall x\,(x \in A \iff x \in B) \implies A = B\bigr).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §1]; [Jech 2003, Ch. 1, (1.1)]; [Kunen 1980, Ch. I, §1].

**Definition 1.2 (Inclusion and Subset).** *Let $A$ and $B$ be sets. We say $A$ is a **subset** of $B$, written $A \subseteq B$, if $\forall x\,(x \in A \implies x \in B)$. We say $A$ is a **proper subset** of $B$, written $A \subsetneq B$, if $A \subseteq B$ and $A \neq B$.*
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §1].

By Extensionality, $A = B$ if and only if $A \subseteq B$ and $B \subseteq A$.

**Axiom 1.3 (Axiom of the Empty Set).** *There exists a set with no elements:*
$$\exists E\,\forall x\,(x \notin E).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §2]; [Kunen 1980, Ch. I, §2].

By Axiom 1.1, this set is unique; we denote it by $\emptyset$.

**Axiom 1.4 (Axiom of Pairing).** *For any two sets $a$ and $b$, there exists a set whose elements are precisely $a$ and $b$:*
$$\forall a\,\forall b\,\exists P\,\forall x\;\bigl(x \in P \iff (x = a \lor x = b)\bigr).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §3]; [Jech 2003, Ch. 1, (1.2)].

By Extensionality, $P$ is unique and is denoted $\{a, b\}$. When $a = b$, we write $\{a\} := \{a, a\}$ for the *singleton* containing $a$.

**Axiom 1.5 (Axiom Schema of Separation / Specification).** *For every formula $\varphi(x, p_1, \dots, p_n)$ in the language of set theory (with $B$ not free in $\varphi$):*
$$\forall A\,\forall p_1\cdots\forall p_n\,\exists B\,\forall x\;\bigl(x \in B \iff (x \in A \land \varphi(x, p_1, \dots, p_n))\bigr).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §2]; [Jech 2003, Ch. 1, (1.3)]; [Kunen 1980, Ch. I, §3].

By Extensionality, $B$ is unique and is denoted $\{x \in A : \varphi(x, p_1, \dots, p_n)\}$.

**Theorem 1.6 (Russell's Paradox / Non-existence of a Universal Set).** *There is no set $U$ such that $\forall x\,(x \in U)$.*

*Proof.* Suppose for contradiction that such a set $U$ exists. By Separation (Axiom 1.5), $R := \{x \in U : x \notin x\}$ is a set. Then $R \in U$, so $R \in R \iff (R \in U \land R \notin R) \iff R \notin R$, a contradiction. $\square$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §2]; [Jech 2003, Ch. 1].

**Axiom 1.7 (Axiom of Union).** *For every set $\mathcal{F}$, there exists a set whose elements are precisely the elements of elements of $\mathcal{F}$:*
$$\forall \mathcal{F}\,\exists U\,\forall x\;\bigl(x \in U \iff \exists A\,(A \in \mathcal{F} \land x \in A)\bigr).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §4]; [Jech 2003, Ch. 1, (1.4)].

We denote this unique set by $\bigcup \mathcal{F}$. For two sets $A, B$, we define the *binary union* $A \cup B := \bigcup \{A, B\}$.

**Axiom 1.8 (Axiom of Power Set).** *For every set $A$, there exists a set whose elements are precisely the subsets of $A$:*
$$\forall A\,\exists P\,\forall X\;\bigl(X \in P \iff X \subseteq A\bigr).$$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §5]; [Jech 2003, Ch. 1, (1.5)].

This unique set is denoted $\mathcal{P}(A)$.

**Axiom 1.9 (Axiom of Infinity).** *There exists a set $I$ containing $\emptyset$ and closed under the successor operation $x \mapsto x \cup \{x\}$:*
$$\exists I\;\bigl(\emptyset \in I \land \forall x\,(x \in I \implies x \cup \{x\} \in I)\bigr).$$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §11]; [Jech 2003, Ch. 1, (1.6)].

**Axiom 1.10 (Axiom Schema of Replacement).** *For every formula $\psi(x, y, p_1, \dots, p_n)$ defining a class function on $A$ (with $B$ not free in $\psi$):*
$$\forall A\,\forall p_1\cdots\forall p_n\;\Bigl(\forall x \in A\,\exists! y\,\psi(x, y, \vec{p}) \implies \exists B\,\forall y\,\bigl(y \in B \iff \exists x \in A\,\psi(x, y, \vec{p})\bigr)\Bigr).$$
*References:* [Enderton 1977, Ch. 7]; [Halmos 1960, §19]; [Jech 2003, Ch. 1, (1.7)]; [Kunen 1980, Ch. I, §6].

**Axiom 1.11 (Axiom of Foundation / Regularity).** *Every nonempty set contains an element disjoint from itself:*
$$\forall A\;\bigl(A \neq \emptyset \implies \exists x \in A\,(x \cap A = \emptyset)\bigr).$$
*References:* [Enderton 1977, Ch. 7]; [Jech 2003, Ch. 1, (1.8)]; [Kunen 1980, Ch. I, §4].

As immediate consequences of Foundation, no set satisfies $A \in A$, and there is no infinite descending membership chain $\cdots \in A_2 \in A_1 \in A_0$.

**Axiom 1.12 (Axiom of Choice, $\mathsf{AC}$).** *For every family $\mathcal{F}$ of pairwise disjoint nonempty sets, there exists a set $C$ (a **choice set**) such that $C \cap A$ is a singleton for every $A \in \mathcal{F}$. Equivalently (using functions defined in Chapter 2), for every set $I$ and every indexed family $\{A_i\}_{i \in I}$ of nonempty sets, the Cartesian product $\prod_{i \in I} A_i$ is nonempty.*
*References:* [Enderton 1977, Ch. 6]; [Halmos 1960, §15]; [Jech 2003, Ch. 1, (1.9) & Ch. 5]; [Kunen 1980, Ch. I, §10].

### 1.2 Elementary Set Operations

**Definition 1.13 (Intersection, Relative Complement, and Symmetric Difference).** *Let $A, B$ be sets and let $\mathcal{F}$ be a nonempty set of sets.*
1. *The **intersection** of $\mathcal{F}$ is $\bigcap \mathcal{F} := \{x \in A_0 : \forall A \in \mathcal{F}\,(x \in A)\}$ for any fixed $A_0 \in \mathcal{F}$ (independent of $A_0$ by Extensionality). For two sets, $A \cap B := \bigcap \{A, B\} = \{x \in A : x \in B\}$.*
2. *The **relative complement** (set difference) of $B$ in $A$ is $A \setminus B := \{x \in A : x \notin B\}$.*
3. *The **symmetric difference** of $A$ and $B$ is $A \triangle B := (A \setminus B) \cup (B \setminus A)$.*
4. *Two sets $A$ and $B$ are **disjoint** if $A \cap B = \emptyset$.*
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §§4–5].

**Proposition 1.14 (Boolean Algebra Laws and De Morgan's Laws).** *For all sets $A, B, C$ and every nonempty family $\mathcal{F}$:*
1. *(Distributivity)* $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ *and* $A \cup (B \cap C) = (A \cup B) \cap (A \cup C)$.
2. *(Generalized De Morgan's Laws)*
   $$C \setminus \bigcup_{A \in \mathcal{F}} A = \bigcap_{A \in \mathcal{F}} (C \setminus A), \qquad C \setminus \bigcap_{A \in \mathcal{F}} A = \bigcup_{A \in \mathcal{F}} (C \setminus A).$$

*Proof.* Each identity follows directly from Extensionality (Axiom 1.1) and the propositional/first-order tautologies governing $\land$, $\lor$, $\neg$, $\forall$, and $\exists$. $\square$
*References:* [Enderton 1977, Ch. 2]; [Halmos 1960, §5].

---

## Chapter 2. Relations, Functions, Orderings, and Cardinality

### 2.1 Ordered Pairs and Cartesian Products

**Definition 2.1 (Kuratowski Ordered Pair).** *For any sets $a$ and $b$, the **ordered pair** $(a, b)$ is defined by*
$$(a, b) := \bigl\{\{a\}, \{a, b\}\bigr\}.$$
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §6]; [Kunen 1980, Ch. I, §7].

**Theorem 2.2 (Characteristic Property of Ordered Pairs).** *For all sets $a, b, c, d$,*
$$(a, b) = (c, d) \iff (a = c \land b = d).$$

*Proof.* The reverse implication is immediate. Conversely, suppose $\{\{a\}, \{a, b\}\} = \{\{c\}, \{c, d\}\}$. If $a = b$, then $\{\{a\}\} = \{\{c\}, \{c, d\}\}$, forcing $\{c\} = \{c, d\} = \{a\}$ and hence $a = b = c = d$. If $a \neq b$, then $\{a\}$ is the unique singleton in the set, so $\{a\} = \{c\}$ (hence $a = c$) and the remaining doubletons must coincide: $\{a, b\} = \{c, d\} = \{a, d\}$, forcing $b = d$. $\square$
*References:* [Enderton 1977, Ch. 3, Theorem 3A]; [Halmos 1960, §6].

**Definition 2.3 (Cartesian Product).** *For sets $A$ and $B$, the **Cartesian product** $A \times B$ is the set*
$$A \times B := \bigl\{p \in \mathcal{P}(\mathcal{P}(A \cup B)) : \exists a \in A\,\exists b \in B\,(p = (a, b))\bigr\},$$
*which exists by Pairing, Union, Power Set, and Separation. Inductively, for $n \ge 2$, $A_1 \times \dots \times A_n := (A_1 \times \dots \times A_{n-1}) \times A_n$, and $A^n := A \times \dots \times A$ ($n$ factors).*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §6].

### 2.2 Relations and Equivalence Relations

**Definition 2.4 (Binary Relation).** *A **binary relation** from $A$ to $B$ is a subset $R \subseteq A \times B$. When $A = B$, $R$ is a binary relation on $A$. We write $a \mathrel{R} b$ for $(a, b) \in R$. The **domain** of $R$ is $\operatorname{dom}(R) := \{a \in A : \exists b \in B\,(a \mathrel{R} b)\}$, the **range** is $\operatorname{ran}(R) := \{b \in B : \exists a \in A\,(a \mathrel{R} b)\}$, and the **inverse relation** is $R^{-1} := \{(b, a) \in B \times A : (a, b) \in R\}$.*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §7].

**Definition 2.5 (Equivalence Relation, Equivalence Class, and Quotient Set).** *A binary relation $\sim$ on a set $A$ is an **equivalence relation** if for all $a, b, c \in A$:*
1. *(Reflexivity)* $a \sim a$;
2. *(Symmetry)* $a \sim b \implies b \sim a$;
3. *(Transitivity)* $(a \sim b \land b \sim c) \implies a \sim c$.

*For $a \in A$, the **equivalence class** of $a$ is $[a]_\sim := \{x \in A : x \sim a\} \in \mathcal{P}(A)$. The **quotient set** is $A / {\sim} := \{[a]_\sim : a \in A\} \subseteq \mathcal{P}(A)$.*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §7]; [Dummit–Foote 2004, §0.1].

**Definition 2.6 (Partition).** *A **partition** of a set $A$ is a set $\Pi \subseteq \mathcal{P}(A)$ of nonempty, pairwise disjoint subsets of $A$ such that $\bigcup \Pi = A$.*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §7].

**Theorem 2.7 (Fundamental Theorem of Equivalence Relations).** *Let $A$ be a set. The assignment $\sim \;\mapsto\; A/{\sim}$ establishes a bijection between the set of all equivalence relations on $A$ and the set of all partitions of $A$. Its inverse sends a partition $\Pi$ to the relation $a \sim_\Pi b \iff \exists P \in \Pi\,(a \in P \land b \in P)$.*

*Proof.* Reflexivity ensures $a \in [a]_\sim$, so classes are nonempty and cover $A$. If $z \in [a]_\sim \cap [b]_\sim$, symmetry and transitivity yield $a \sim b$ and hence $[a]_\sim = [b]_\sim$; thus $A/{\sim}$ is a partition. Conversely, for any partition $\Pi$, $\sim_\Pi$ is readily seen to be an equivalence relation whose classes are precisely the blocks of $\Pi$, and the two assignments are mutual inverses. $\square$
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §7]; [Dummit–Foote 2004, §0.1, Proposition 2].

### 2.3 Functions

**Definition 2.8 (Function).** *A **function** (or **map**) $f : A \to B$ is a binary relation $f \subseteq A \times B$ such that for every $a \in A$ there exists a unique $b \in B$ with $(a, b) \in f$; this unique $b$ is denoted $f(a)$. The set $A$ is the **domain**, $B$ is the **codomain**, and $f(A) := \{f(a) : a \in A\}$ is the **image** (or **range**) of $f$. The set of all functions from $A$ to $B$ is denoted $B^A \subseteq \mathcal{P}(A \times B)$.*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §8]; [Lang 2002, Ch. I, §1].

**Definition 2.9 (Composition, Identity, Injectivity, Surjectivity, Bijectivity).** *Let $f : A \to B$ and $g : B \to C$ be functions.*
1. *The **composition** $g \circ f : A \to C$ is defined by $(g \circ f)(a) := g(f(a))$.*
2. *The **identity map** $\operatorname{id}_A : A \to A$ is defined by $\operatorname{id}_A(a) := a$.*
3. *$f$ is **injective** (one-to-one) if $\forall a_1, a_2 \in A\,(f(a_1) = f(a_2) \implies a_1 = a_2)$.*
4. *$f$ is **surjective** (onto) if $\forall b \in B\,\exists a \in A\,(f(a) = b)$.*
5. *$f$ is **bijective** if it is both injective and surjective.*
6. *For $S \subseteq A$ and $T \subseteq B$, the **direct image** is $f[S] := \{f(s) : s \in S\}$ and the **preimage** is $f^{-1}[T] := \{a \in A : f(a) \in T\}$.*
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §§8–10]; [Dummit–Foote 2004, §0.1].

**Proposition 2.10 (Characterization of Inverses).** *Let $f : A \to B$ be a function with $A \neq \emptyset$.*
1. *$f$ is injective if and only if $f$ has a left inverse $g : B \to A$ satisfying $g \circ f = \operatorname{id}_A$.*
2. *(Assuming $\mathsf{AC}$) $f$ is surjective if and only if $f$ has a right inverse $h : B \to A$ satisfying $f \circ h = \operatorname{id}_B$.*
3. *$f$ is bijective if and only if $f$ has a unique two-sided inverse $f^{-1} : B \to A$ satisfying $f^{-1} \circ f = \operatorname{id}_A$ and $f \circ f^{-1} = \operatorname{id}_B$ (and no choice axiom is needed for (3)).*

*Proof.* (1) Fix $a_0 \in A$; if $f$ is injective, define $g(b) = a$ when $b = f(a)$ and $g(b) = a_0$ otherwise. (2) If $f$ is surjective, the fibers $\{f^{-1}[\{b\}]\}_{b \in B}$ are nonempty; $\mathsf{AC}$ yields a choice function $h(b) \in f^{-1}[\{b\}]$. (3) If $f$ is bijective, its inverse relation $f^{-1}$ is itself a function satisfying both identities; uniqueness follows from $g = g \circ (f \circ h) = (g \circ f) \circ h = h$. $\square$
*References:* [Enderton 1977, Ch. 3 & Ch. 6]; [Bourbaki 1989, Set Theory Ch. II]; [Dummit–Foote 2004, §0.1, Proposition 1].

**Definition 2.11 (Indexed Product).** *Given an index set $I$ and a family of sets $\{A_i\}_{i \in I}$, the **generalized Cartesian product** is*
$$\prod_{i \in I} A_i := \Bigl\{f : I \to \bigcup_{i \in I} A_i \;\Big|\; \forall i \in I\,(f(i) \in A_i)\Bigr\}.$$
*References:* [Enderton 1977, Ch. 3]; [Halmos 1960, §9].

### 2.4 Orderings, Well-Orderings, and Equivalences of Choice

**Definition 2.12 (Partial Order, Total Order, Well-Order).** *Let $\le$ be a binary relation on a set $P$.*
1. *$\le$ is a **partial order** (making $(P, \le)$ a **poset**) if it is reflexive, **antisymmetric** ($x \le y \land y \le x \implies x = y$), and transitive. Its associated strict order is $x < y \iff (x \le y \land x \neq y)$.*
2. *$\le$ is a **total** (or **linear**) **order** if it is a partial order such that $\forall x, y \in P\,(x \le y \lor y \le x)$.*
3. *A **chain** in a poset $(P, \le)$ is a totally ordered subset $C \subseteq P$.*
4. *An element $u \in P$ is an **upper bound** of $S \subseteq P$ if $\forall s \in S\,(s \le u)$. It is the **least upper bound** (or **supremum**, $\sup S$) if $u$ is an upper bound of $S$ and $u \le v$ for every upper bound $v$ of $S$. Lower bounds and **infimum** ($\inf S$) are defined dually.*
5. *An element $m \in P$ is **maximal** if $\forall x \in P\,(m \le x \implies x = m)$.*
6. *A total order $\le$ on $W$ is a **well-ordering** if every nonempty subset $S \subseteq W$ has a least element $\min S \in S$.*
*References:* [Enderton 1977, Ch. 3 & Ch. 7]; [Halmos 1960, §§14, 17]; [Jech 2003, Ch. 2].

**Theorem 2.13 (Principle of Transfinite Induction).** *Let $(W, \le)$ be a well-ordered set and let $S \subseteq W$. If for every $w \in W$,*
$$\bigl(\forall v \in W\,(v < w \implies v \in S)\bigr) \implies w \in S,$$
*then $S = W$.*

*Proof.* If $W \setminus S \neq \emptyset$, it has a least element $w_0$. Every $v < w_0$ lies in $S$, so by hypothesis $w_0 \in S$, a contradiction. $\square$
*References:* [Enderton 1977, Ch. 7]; [Halmos 1960, §17]; [Jech 2003, Theorem 2.14].

**Theorem 2.14 (Principle of Transfinite Recursion).** *Let $(W, \le)$ be a well-ordered set, let $X$ be a set, and for each $w \in W$ let $W_{<w} := \{v \in W : v < w\}$. Given a class function $G$ assigning to every function $h : W_{<w} \to X$ an element $G(h) \in X$, there exists a unique function $f : W \to X$ such that $f(w) = G(f|_{W_{<w}})$ for all $w \in W$.*
*References:* [Enderton 1977, Ch. 7]; [Halmos 1960, §18]; [Jech 2003, Ch. 2].

**Theorem 2.15 (Equivalences of the Axiom of Choice).** *Over $\mathsf{ZF}$, the following statements are logically equivalent:*
1. *(Axiom of Choice)* *Every indexed product of nonempty sets is nonempty.*
2. *(Zorn's Lemma)* *If $(P, \le)$ is a nonempty poset in which every nonempty chain has an upper bound in $P$, then $P$ possesses at least one maximal element.*
3. *(Well-Ordering Theorem, Zermelo)* *Every set admits a well-ordering.*
4. *(Hausdorff Maximal Principle)* *Every poset contains a maximal chain (with respect to inclusion).*

*Proof outline.* $(1) \implies (2)$: Suppose $P$ has no maximal element; $\mathsf{AC}$ selects a strict upper bound $g(C) \in P$ for every chain $C \subseteq P$. By transfinite recursion, one constructs an injective strictly increasing sequence from the class of ordinals into $P$, contradicting Hartogs' Lemma / Replacement. $(2) \implies (3)$: Apply Zorn's Lemma to the poset of well-orderings on subsets of $A$, ordered by initial-segment extension. $(3) \implies (1)$: Well-order $\bigcup_{i \in I} A_i$ and choose the least element of each $A_i$. Equivalence with (4) follows directly from Zorn's Lemma applied to the poset of chains ordered by $\subseteq$. $\square$
*References:* [Enderton 1977, Ch. 6 & Ch. 7]; [Halmos 1960, §§15–17]; [Jech 2003, Theorem 5.1]; [Lang 2002, Appendix 2, §2].

### 2.5 Cardinality

**Definition 2.16 (Equinumerosity and Cardinal Domination).** *Let $A$ and $B$ be sets.*
1. *$A$ and $B$ are **equinumerous** (have the same cardinality), written $|A| = |B|$ (or $A \approx B$), if there exists a bijection $f : A \to B$.*
2. *$|A| \le |B|$ if there exists an injection $f : A \to B$, and $|A| < |B|$ if $|A| \le |B|$ and $|A| \neq |B|$.*
*References:* [Enderton 1977, Ch. 6]; [Halmos 1960, §22]; [Jech 2003, Ch. 3].

**Theorem 2.17 (Cantor–Schröder–Bernstein Theorem).** *If $|A| \le |B|$ and $|B| \le |A|$, then $|A| = |B|$.*

*Proof.* Let $f : A \to B$ and $g : B \to A$ be injections. Define $T : \mathcal{P}(A) \to \mathcal{P}(A)$ by $T(X) := A \setminus g[B \setminus f[X]]$. Note that $T$ is monotone: $X \subseteq Y \implies T(X) \subseteq T(Y)$. By the Knaster–Tarski fixed-point argument, let $\mathcal{C} := \{X \subseteq A : X \subseteq T(X)\}$ and $X_0 := \bigcup \mathcal{C}$. Since $X \subseteq X_0 \implies X \subseteq T(X) \subseteq T(X_0)$ for all $X \in \mathcal{C}$, we have $X_0 \subseteq T(X_0)$, whence $T(X_0) \subseteq T(T(X_0))$, so $T(X_0) \in \mathcal{C}$ and $T(X_0) \subseteq X_0$. Thus $X_0 = T(X_0)$, i.e., $A \setminus X_0 = g[B \setminus f[X_0]]$. Defining $h : A \to B$ by $h(a) = f(a)$ for $a \in X_0$ and $h(a) = g^{-1}(a)$ for $a \in A \setminus X_0$ yields a bijection $A \to B$. $\square$
*References:* [Enderton 1977, Ch. 6]; [Halmos 1960, §22]; [Jech 2003, Theorem 3.2].

**Theorem 2.18 (Cantor's Theorem).** *For every set $A$, $|A| < |\mathcal{P}(A)|$.*

*Proof.* The map $a \mapsto \{a\}$ is an injection $A \hookrightarrow \mathcal{P}(A)$, so $|A| \le |\mathcal{P}(A)|$. Suppose $f : A \to \mathcal{P}(A)$ is any function, and let $D := \{a \in A : a \notin f(a)\} \in \mathcal{P}(A)$. If $D = f(a_0)$ for some $a_0 \in A$, then $a_0 \in D \iff a_0 \notin f(a_0) = D$, a contradiction. Thus no surjection $A \to \mathcal{P}(A)$ exists. $\square$
*References:* [Enderton 1977, Ch. 6]; [Halmos 1960, §23]; [Jech 2003, Theorem 3.1].

**Definition 2.19 (Finite, Countable, and Uncountable Sets).** *Using the set $\mathbb{N}$ of natural numbers constructed in Chapter 3, a set $A$ is **finite** if $|A| = |n|$ for some $n \in \mathbb{N}$ (where $n = \{0, 1, \dots, n-1\}$), **infinite** otherwise, **countably infinite** if $|A| = |\mathbb{N}|$, **countable** if it is finite or countably infinite (equivalently $|A| \le |\mathbb{N}|$), and **uncountable** otherwise.*
*References:* [Enderton 1977, Ch. 6]; [Rudin 1976, Ch. 2, Definition 2.4].

**Proposition 2.20 (Countable Unions).** *(Assuming $\mathsf{AC}$ / Countable Choice) A countable union of countable sets is countable. Moreover, $\mathbb{N} \times \mathbb{N}$ is countably infinite.*
*References:* [Enderton 1977, Ch. 6]; [Rudin 1976, Theorem 2.12]; [Jech 2003, Ch. 3].

---


# Part II: Set-Theoretic Construction of the Number Systems

Having established the axiomatic foundations of $\mathsf{ZFC}$, we now construct the classical hierarchy of number systems
$$\mathbb{N} \hookrightarrow \mathbb{Z} \hookrightarrow \mathbb{Q} \hookrightarrow \mathbb{R} \hookrightarrow \mathbb{C}$$
entirely inside set theory, without introducing new primitive objects. Each stage remedies an algebraic or order-theoretic deficiency of the previous one: $\mathbb{Z}$ adjoins additive inverses, $\mathbb{Q}$ adjoins multiplicative inverses, $\mathbb{R}$ enforces Dedekind/Cauchy completeness, and $\mathbb{C}$ achieves algebraic closure.

---

## Chapter 3. The Natural Numbers ($\mathbb{N}$)

### 3.1 Von Neumann Construction and the Peano Axioms

**Definition 3.1 (Successor and Inductive Set).** *For any set $x$, the **successor** of $x$ is the set*
$$x^+ := x \cup \{x\}.$$
*A set $I$ is **inductive** if $\emptyset \in I$ and $\forall x\,(x \in I \implies x^+ \in I)$.*
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §11]; [Jech 2003, Ch. 1].

By the Axiom of Infinity (Axiom 1.9), at least one inductive set $I_0$ exists.

**Definition 3.2 (The Set of Natural Numbers $\mathbb{N}$).** *Fix an inductive set $I_0$. The set of **natural numbers** (also denoted $\omega$ in set theory) is the intersection of all inductive subsets of $I_0$:*
$$\mathbb{N} := \bigl\{n \in I_0 : \forall I\,(I \text{ is inductive} \implies n \in I)\bigr\}.$$
*This set exists by Separation (Axiom 1.5) and is independent of the choice of $I_0$: for any inductive set $J$, $I_0 \cap J$ is inductive and contained in $I_0$, so $\mathbb{N} \subseteq J$. We denote the initial von Neumann numerals by*
$$0 := \emptyset, \quad 1 := 0^+ = \{0\}, \quad 2 := 1^+ = \{0, 1\}, \quad 3 := 2^+ = \{0, 1, 2\}, \quad \dots$$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §11]; [Kunen 1980, Ch. I, §7].

By construction, $\mathbb{N}$ is the unique smallest inductive set: it is inductive, and any inductive subset $S \subseteq \mathbb{N}$ satisfies $S = \mathbb{N}$.

**Lemma 3.3 (Transitivity of Natural Numbers).** *A set $T$ is **transitive** if $\forall x\,\forall y\,(x \in y \land y \in T \implies x \in T)$ (equivalently, $\forall y \in T\,(y \subseteq T)$). Every natural number $n \in \mathbb{N}$ is a transitive set, and $\mathbb{N}$ itself is transitive.*

*Proof.* Let $S := \{n \in \mathbb{N} : n \text{ is transitive}\}$. Vacuously $0 = \emptyset \in S$. If $n \in S$ and $y \in n^+ = n \cup \{n\}$, then either $y \in n$ (so $y \subseteq n \subseteq n^+$ by hypothesis) or $y = n$ (so $y \subseteq n^+$); hence $n^+ \in S$. Because $S$ is inductive, $S = \mathbb{N}$. Similarly, $\{n \in \mathbb{N} : n \subseteq \mathbb{N}\}$ contains $0$ and is closed under successor, so $\mathbb{N}$ is transitive. $\square$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §12].

**Theorem 3.4 (Peano Axioms).** *Let $S : \mathbb{N} \to \mathbb{N}$ denote the successor function $S(n) := n^+$. Then the triple $(\mathbb{N}, 0, S)$ satisfies the Peano Axioms:*
1. *(P1)* $0 \in \mathbb{N}$.
2. *(P2)* $\forall n \in \mathbb{N}\,(S(n) \in \mathbb{N})$.
3. *(P3)* $\forall n \in \mathbb{N}\,(S(n) \neq 0)$.
4. *(P4)* *(Injectivity of Successor)* $\forall m, n \in \mathbb{N}\,(S(m) = S(n) \implies m = n)$.
5. *(P5)* *(Principle of Mathematical Induction)* *For every subset $A \subseteq \mathbb{N}$, if $0 \in A$ and $\forall n \in \mathbb{N}\,(n \in A \implies S(n) \in A)$, then $A = \mathbb{N}$.*

*Proof.* (P1), (P2), and (P5) hold immediately because $\mathbb{N}$ is the smallest inductive set. For (P3), $n \in n \cup \{n\} = S(n)$, whereas $0 = \emptyset$ has no elements. For (P4), suppose $m \cup \{m\} = n \cup \{n\}$. If $m \neq n$, then $m \in n \cup \{n\}$ forces $m \in n$, and symmetrically $n \in m$. Then $\{m, n\}$ has no element disjoint from $\{m, n\}$, contradicting the Axiom of Foundation (Axiom 1.11) (alternatively, one proves directly by induction without Foundation that no $n \in \mathbb{N}$ satisfies $n \in n$, and transitivity of $n$ gives $m \in n \in m \implies m \in m$, a contradiction). Hence $m = n$. $\square$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §12]; [Landau 1960, Ch. 1, §1].

**Theorem 3.5 (Recursion Theorem on $\mathbb{N}$).** *Let $A$ be a set, let $a \in A$, and let $F : A \to A$ be a function. Then there exists a unique function $h : \mathbb{N} \to A$ such that*
$$h(0) = a \qquad \text{and} \qquad \forall n \in \mathbb{N},\; h(S(n)) = F(h(n)).$$
*More generally, given $G : A \times \mathbb{N} \to A$, there exists a unique $h : \mathbb{N} \to A$ such that $h(0) = a$ and $h(S(n)) = G(h(n), n)$ for all $n \in \mathbb{N}$.*

*Proof outline.* Call a relation $R \subseteq \mathbb{N} \times A$ *closed* if $(0, a) \in R$ and $\forall (n, y) \in R\,((S(n), F(y)) \in R)$. Let $h$ be the intersection of all closed subsets of $\mathbb{N} \times A$ (note $\mathbb{N} \times A$ is closed). Then $h$ is the smallest closed relation. By induction on $n \in \mathbb{N}$, using (P3) and (P4), one verifies that $\{n \in \mathbb{N} : \exists! y \in A\,((n, y) \in h)\}$ is inductive and hence equals $\mathbb{N}$; thus $h : \mathbb{N} \to A$ is a function satisfying the recursion equations. Uniqueness follows immediately by induction on $n$. The parametric version follows by applying the simple version to $A \times \mathbb{N}$ with initial value $(a, 0)$ and step map $(y, n) \mapsto (G(y, n), S(n))$. $\square$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §12]; [Jech 2003, Ch. 1].

### 3.2 Arithmetic on $\mathbb{N}$

**Definition 3.6 (Addition, Multiplication, and Exponentiation on $\mathbb{N}$).** *For each fixed $m \in \mathbb{N}$, applying the Recursion Theorem (Theorem 3.5) yields unique functions $A_m, M_m, E_m : \mathbb{N} \to \mathbb{N}$, written $m + n := A_m(n)$, $m \cdot n := M_m(n)$, and $m^n := E_m(n)$, characterized by:*
1. *(Addition)* $m + 0 := m$ and $m + S(n) := S(m + n)$.
2. *(Multiplication)* $m \cdot 0 := 0$ and $m \cdot S(n) := (m \cdot n) + m$.
3. *(Exponentiation)* $m^0 := 1$ and $m^{S(n)} := m^n \cdot m$.
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §13]; [Landau 1960, Ch. 1, §§2–3].

**Theorem 3.7 (Algebraic Laws of $\mathbb{N}$).** *For all $k, m, n \in \mathbb{N}$:*
1. *(Associativity)* $(k + m) + n = k + (m + n)$ *and* $(k \cdot m) \cdot n = k \cdot (m \cdot n)$.
2. *(Commutativity)* $m + n = n + m$ *and* $m \cdot n = n \cdot m$.
3. *(Identities)* $m + 0 = 0 + m = m$ *and* $m \cdot 1 = 1 \cdot m = m$.
4. *(Distributivity)* $k \cdot (m + n) = (k \cdot m) + (k \cdot n)$.
5. *(Cancellation)* $m + k = n + k \implies m = n$, *and if $k \neq 0$, then* $m \cdot k = n \cdot k \implies m = n$.
6. *(Absence of Zero Divisors)* $m \cdot n = 0 \iff (m = 0 \lor n = 0)$.

*Proof outline.* Each identity is established by induction on one variable (e.g., on $n$ for associativity of $+$ and distributivity). Commutativity of $+$ uses the lemmas $0 + n = n$ and $S(m) + n = S(m + n)$, proved by induction on $n$. Additive cancellation follows by induction on $k$ using (P4). Multiplicative cancellation uses the ordering established in Theorem 3.9 below (or induction on $m$ together with additive cancellation). $\square$
*References:* [Enderton 1977, Ch. 4]; [Landau 1960, Ch. 1, §§2–3].

### 3.3 Order and Well-Ordering on $\mathbb{N}$

**Definition 3.8 (Order on $\mathbb{N}$).** *For $m, n \in \mathbb{N}$, define the strict order $m < n \iff m \in n$, and the non-strict order $m \le n \iff (m \in n \lor m = n)$.*
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §13].

**Theorem 3.9 (Order Properties of $\mathbb{N}$).** *For all $k, m, n \in \mathbb{N}$:*
1. *$\le$ is a total order on $\mathbb{N}$ (equivalently, trichotomy holds: exactly one of $m < n$, $m = n$, or $n < m$ holds).*
2. *(Additive Characterization)* $m < n \iff \exists p \in \mathbb{N} \setminus \{0\}\,(m + p = n)$, *and* $m \le n \iff \exists p \in \mathbb{N}\,(m + p = n)$.
3. *(Order Compatibility)* $m < n \iff m + k < n + k$; *and for $k \neq 0$,* $m < n \iff m \cdot k < n \cdot k$.
4. *(Discreteness)* *There is no $p \in \mathbb{N}$ with $n < p < S(n)$; equivalently, $m < n \iff S(m) \le n$.*

*Proof outline.* Transitivity of $<$ follows directly from Lemma 3.3. Irreflexivity ($n \notin n$) follows by Foundation or induction. Trichotomy is proved by double induction on $m$ and $n$ using $n^+ = n \cup \{n\}$. The additive characterization follows by induction on $n$ (using $m + S(p) = S(m + p)$), from which compatibility with $+$ and $\cdot$ follows via Theorem 3.7. $\square$
*References:* [Enderton 1977, Ch. 4]; [Landau 1960, Ch. 1, §4].

**Theorem 3.10 (Well-Ordering Principle and Strong Induction).** *The relation $\le$ well-orders $\mathbb{N}$: every nonempty subset $A \subseteq \mathbb{N}$ possesses a unique least element $\min A \in A$. Equivalently, **Strong (Complete) Induction** holds: if $S \subseteq \mathbb{N}$ satisfies*
$$\forall n \in \mathbb{N}\;\bigl((\forall k \in \mathbb{N}\,(k < n \implies k \in S)) \implies n \in S\bigr),$$
*then $S = \mathbb{N}$.*

*Proof.* To prove well-ordering, suppose $A \subseteq \mathbb{N}$ has no least element, and set $B := \{n \in \mathbb{N} : \forall k \le n\,(k \notin A)\}$. Clearly $0 \in B$ (else $0 = \min A$). If $n \in B$, then every $k < S(n)$ satisfies $k \le n$, hence $k \notin A$; thus $S(n) \notin A$ (else $S(n) = \min A$), giving $S(n) \in B$. By (P5), $B = \mathbb{N}$, so $A = \emptyset$. Strong Induction is then the special case of Transfinite Induction (Theorem 2.13) on $(\mathbb{N}, \le)$. $\square$
*References:* [Enderton 1977, Ch. 4]; [Halmos 1960, §13]; [Landau 1960, Ch. 1, §4].

---

## Chapter 4. The Integers ($\mathbb{Z}$)

The semiring $(\mathbb{N}, +, \cdot)$ lacks additive inverses: the equation $m + x = n$ is solvable in $\mathbb{N}$ only when $m \le n$. We resolve this by formally introducing differences $a - b$ as equivalence classes of ordered pairs $(a, b) \in \mathbb{N} \times \mathbb{N}$.

### 4.1 Set-Theoretic Construction of $\mathbb{Z}$

**Definition 4.1 (The Set of Integers $\mathbb{Z}$).** *Define a binary relation $\sim_{\mathbb{Z}}$ on $\mathbb{N} \times \mathbb{N}$ by*
$$(a, b) \sim_{\mathbb{Z}} (c, d) \iff a + d = b + c.$$
*Then $\sim_{\mathbb{Z}}$ is an equivalence relation on $\mathbb{N} \times \mathbb{N}$. The set of **integers** is the quotient set*
$$\mathbb{Z} := (\mathbb{N} \times \mathbb{N}) / {\sim_{\mathbb{Z}}}.$$
*We denote the equivalence class of $(a, b)$ by $[(a, b)]$ (intuitively representing $a - b$), and define distinguished constants $0_{\mathbb{Z}} := [(0, 0)]$ and $1_{\mathbb{Z}} := [(1, 0)]$.*

*Proof that $\sim_{\mathbb{Z}}$ is an equivalence relation.* Reflexivity and symmetry follow immediately from commutativity of addition in $\mathbb{N}$. For transitivity, if $a + d = b + c$ and $c + f = d + e$, then $(a + f) + (c + d) = (a + d) + (c + f) = (b + c) + (d + e) = (b + e) + (c + d)$; additive cancellation (Theorem 3.7(5)) yields $a + f = b + e$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 2]; [Bourbaki 1989, Ch. I, §2.4].

**Proposition 4.2 (Well-Definedness of Operations and Order on $\mathbb{Z}$).** *The operations of addition, negation, and multiplication, and the order relation $\le$, are well-defined on $\mathbb{Z}$ by:*
1. $[(a, b)] + [(c, d)] := [(a + c, b + d)]$;
2. $-[(a, b)] := [(b, a)]$;
3. $[(a, b)] \cdot [(c, d)] := [(ac + bd, ad + bc)]$;
4. $[(a, b)] \le [(c, d)] \iff a + d \le b + c$.

*Proof.* Suppose $(a, b) \sim_{\mathbb{Z}} (a', b')$ and $(c, d) \sim_{\mathbb{Z}} (c', d')$, so $a + b' = b + a'$ and $c + d' = d + c'$.
- *Addition:* $(a + c) + (b' + d') = (a + b') + (c + d') = (b + a') + (d + c') = (b + d) + (a' + c')$, so $(a+c, b+d) \sim_{\mathbb{Z}} (a'+c', b'+d')$.
- *Negation:* $b + a' = a + b'$ directly gives $(b, a) \sim_{\mathbb{Z}} (b', a')$.
- *Multiplication:* First verify invariance in the first factor: multiplying $a + b' = b + a'$ by $c$ and $b + a' = a + b'$ by $d$ and adding yields
  $$(ac + bd) + (a'd + b'c) = (ad + bc) + (a'c + b'd),$$
  so $(ac + bd, ad + bc) \sim_{\mathbb{Z}} (a'c + b'd, a'd + b'c)$. By symmetry of the formula in $(a, b)$ and $(c, d)$, invariance in the second factor follows identically, and transitivity gives joint invariance.
- *Order:* Assume $a + d \le b + c$. Using $a + b' = b + a'$ and $c + d' = d + c'$, we obtain
  $$(a' + d') + (b + c) = (a' + b) + (c + d') = (a + b') + (c' + d) = (a + d) + (b' + c') \le (b + c) + (b' + c'),$$
  and cancellation of $b + c$ yields $a' + d' \le b' + c'$. The converse holds by symmetry. $\square$
*References:* [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 2].

**Theorem 4.3 (Ordered Integral Domain Structure and Canonical Embedding of $\mathbb{N}$).** *Under the operations and order of Proposition 4.2:*
1. *$(\mathbb{Z}, +, 0_{\mathbb{Z}})$ is an abelian group, and $(\mathbb{Z}, +, \cdot, 0_{\mathbb{Z}}, 1_{\mathbb{Z}})$ is a commutative ring with unity $1_{\mathbb{Z}} \neq 0_{\mathbb{Z}}$ having no zero divisors ($xy = 0_{\mathbb{Z}} \implies x = 0_{\mathbb{Z}} \lor y = 0_{\mathbb{Z}}$), i.e., an **integral domain**.*
2. *$\le$ is a total order compatible with the ring operations: for all $x, y, z \in \mathbb{Z}$, $x \le y \implies x + z \le y + z$, and $(x \le y \land 0_{\mathbb{Z}} \le z) \implies xz \le yz$.*
3. *The canonical map $\iota_{\mathbb{N}} : \mathbb{N} \to \mathbb{Z}$ defined by $\iota_{\mathbb{N}}(n) := [(n, 0)]$ is an injective, order-preserving homomorphism respecting $0, 1, +, \cdot$. Every $x \in \mathbb{Z}$ can be written as $x = \iota_{\mathbb{N}}(a) - \iota_{\mathbb{N}}(b)$ for some $a, b \in \mathbb{N}$.*
4. *(Universal Property)* *For any abelian group $(G, +_G)$ and monoid homomorphism $f : (\mathbb{N}, +) \to (G, +_G)$, there exists a unique group homomorphism $\tilde{f} : (\mathbb{Z}, +) \to (G, +_G)$ such that $\tilde{f} \circ \iota_{\mathbb{N}} = f$.*

*Proof outline.* The ring and order axioms reduce directly to Theorem 3.7 and Theorem 3.9 on representatives; for additive inverses, $[(a, b)] + [(b, a)] = [(a+b, a+b)] = [(0, 0)] = 0_{\mathbb{Z}}$. Absence of zero divisors follows from trichotomy: every nonzero $x \in \mathbb{Z}$ equals either $\iota_{\mathbb{N}}(m)$ or $-\iota_{\mathbb{N}}(m)$ for a unique $m \in \mathbb{N} \setminus \{0\}$, and the product of two positive elements is positive by Theorem 3.7(6). For (4), define $\tilde{f}([(a, b)]) := f(a) -_G f(b)$ and verify well-definedness. $\square$
*References:* [Enderton 1977, Ch. 5]; [Bourbaki 1989, Ch. I, §2.4]; [Lang 2002, Ch. I, §9].

Henceforth we identify $n \in \mathbb{N}$ with $\iota_{\mathbb{N}}(n) \in \mathbb{Z}$, write $0, 1$ for $0_{\mathbb{Z}}, 1_{\mathbb{Z}}$, and define subtraction by $x - y := x + (-y)$.

**Definition 4.4 (Absolute Value).** *The **absolute value** $|\cdot| : \mathbb{Z} \to \mathbb{N}$ is defined by $|x| := x$ if $x \ge 0$, and $|x| := -x$ if $x < 0$. It satisfies $|x| \ge 0$ (with equality iff $x = 0$), $|xy| = |x||y|$, and the **triangle inequality** $|x + y| \le |x| + |y|$.*
*References:* [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 2].

### 4.2 Divisibility and Elementary Number Theory in $\mathbb{Z}$

**Theorem 4.5 (Division Algorithm).** *For all $a, b \in \mathbb{Z}$ with $b > 0$, there exist unique integers $q, r \in \mathbb{Z}$ such that*
$$a = bq + r \qquad \text{and} \qquad 0 \le r < b.$$

*Proof.* Consider $S := \{a - bq : q \in \mathbb{Z}\} \cap \mathbb{N}$. Choosing $q = -|a|$ gives $a - bq = a + b|a| \ge a + |a| \ge 0$, so $S \neq \emptyset$. By the Well-Ordering Principle (Theorem 3.10), $S$ has a least element $r = a - bq \ge 0$. If $r \ge b$, then $r - b = a - b(q + 1) \in S$ contradicts minimality of $r$; hence $0 \le r < b$. For uniqueness, if $bq + r = bq' + r'$ with $0 \le r, r' < b$, then $b|q - q'| = |r' - r| < b$, forcing $|q - q'| = 0$ and thus $q = q'$ and $r = r'$. $\square$
*References:* [Dummit–Foote 2004, §0.2]; [Hardy–Wright 2008, Ch. 1]; [Lang 2002, Ch. II, §1].

**Definition 4.6 (Divisibility, Greatest Common Divisor, and Primes).** *Let $a, b \in \mathbb{Z}$.*
1. *$a$ **divides** $b$, written $a \mid b$, if $\exists k \in \mathbb{Z}\,(b = ak)$.*
2. *If $a, b$ are not both $0$, their **greatest common divisor** $\gcd(a, b) \in \mathbb{N}_{>0}$ is the unique positive integer $d$ such that $d \mid a$, $d \mid b$, and $\forall c \in \mathbb{Z}\,((c \mid a \land c \mid b) \implies c \mid d)$. We say $a$ and $b$ are **coprime** (or **relatively prime**) if $\gcd(a, b) = 1$.*
3. *An integer $p > 1$ is **prime** if its only positive divisors are $1$ and $p$.*
*References:* [Dummit–Foote 2004, §0.2]; [Hardy–Wright 2008, Ch. 1–2].

**Theorem 4.7 (Bézout's Identity).** *For any $a, b \in \mathbb{Z}$ not both zero, $d := \gcd(a, b)$ exists and equals the least positive integer of the form $ax + by$ ($x, y \in \mathbb{Z}$). In particular, there exist $x, y \in \mathbb{Z}$ such that*
$$ax + by = \gcd(a, b).$$

*Proof.* The set $I^+ := \{ax + by : x, y \in \mathbb{Z}\} \cap \mathbb{N}_{>0}$ is nonempty (it contains $|a|$ or $|b|$), so it has a least element $d = ax_0 + by_0 > 0$. By the Division Algorithm, write $a = dq + r$ with $0 \le r < d$. Then $r = a(1 - qx_0) + b(-qy_0)$; minimality of $d$ forces $r = 0$, so $d \mid a$, and symmetrically $d \mid b$. If $c \mid a$ and $c \mid b$, then $c \mid (ax_0 + by_0) = d$. Thus $d = \gcd(a, b)$. $\square$
*References:* [Dummit–Foote 2004, §0.2]; [Hardy–Wright 2008, Ch. 2].

**Lemma 4.8 (Euclid's Lemma).** *If $p \in \mathbb{Z}$ is prime and $p \mid ab$, then $p \mid a$ or $p \mid b$.*

*Proof.* If $p \nmid a$, then $\gcd(p, a) = 1$, so by Bézout's Identity $px + ay = 1$ for some $x, y \in \mathbb{Z}$. Multiplying by $b$ gives $p(bx) + (ab)y = b$; since $p$ divides both summands on the left, $p \mid b$. $\square$
*References:* [Dummit–Foote 2004, §0.2]; [Hardy–Wright 2008, Ch. 1].

**Theorem 4.9 (Fundamental Theorem of Arithmetic).** *Every integer $n \ge 2$ can be expressed as a finite product of primes $n = p_1 p_2 \cdots p_k$, and this factorization is unique up to permutation of the factors.*

*Proof.* Existence follows by Strong Induction (Theorem 3.10): if $n$ is prime we are done; otherwise $n = ab$ with $2 \le a, b < n$, and both $a, b$ factor into primes by hypothesis. Uniqueness also follows by Strong Induction: if $p_1 \cdots p_k = q_1 \cdots q_\ell$, then $p_1 \mid q_1 \cdots q_\ell$, so by repeated application of Euclid's Lemma (Lemma 4.8), $p_1 \mid q_j$ for some $j$, forcing $p_1 = q_j$ since $q_j$ is prime. Cancelling $p_1$ reduces the problem to $n / p_1 < n$. $\square$
*References:* [Dummit–Foote 2004, §0.2]; [Hardy–Wright 2008, Ch. 1, Theorem 2].

---

## Chapter 5. The Rational Numbers ($\mathbb{Q}$)

The integral domain $\mathbb{Z}$ lacks multiplicative inverses for nonzero elements other than $\pm 1$. We adjoin formal quotients $p/q$ with $q \neq 0$, a construction that generalizes in Chapter 9 to the field of fractions of any integral domain.

### 5.1 Set-Theoretic Construction of $\mathbb{Q}$

**Definition 5.1 (The Set of Rational Numbers $\mathbb{Q}$).** *Let $\mathbb{Z}^* := \mathbb{Z} \setminus \{0\}$. Define a binary relation $\sim_{\mathbb{Q}}$ on $\mathbb{Z} \times \mathbb{Z}^*$ by*
$$(p, q) \sim_{\mathbb{Q}} (r, s) \iff ps = qr.$$
*Then $\sim_{\mathbb{Q}}$ is an equivalence relation on $\mathbb{Z} \times \mathbb{Z}^*$. The set of **rational numbers** is the quotient set*
$$\mathbb{Q} := (\mathbb{Z} \times \mathbb{Z}^*) / {\sim_{\mathbb{Q}}}.$$
*We write $p/q$ or $\frac{p}{q}$ for the equivalence class $[(p, q)]$, and set $0_{\mathbb{Q}} := [(0, 1)]$ and $1_{\mathbb{Q}} := [(1, 1)]$.*

*Proof that $\sim_{\mathbb{Q}}$ is an equivalence relation.* Reflexivity and symmetry are immediate. For transitivity, if $ps = qr$ and $ru = st$ with $q, s, u \neq 0$, then $(pu)s = (ps)u = q(ru) = q(st) = (qt)s$. Because $\mathbb{Z}$ has no zero divisors (Theorem 4.3(1)) and $s \neq 0$, cancellation yields $pu = qt$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 3]; [Dummit–Foote 2004, §7.5].

Note that every $x \in \mathbb{Q}$ has a representative $(p, q)$ with $q > 0$, since $(p, q) \sim_{\mathbb{Q}} (-p, -q)$.

**Proposition 5.2 (Well-Definedness of Field Operations and Order on $\mathbb{Q}$).** *Addition, negation, multiplication, multiplicative inversion, and the total order $\le$ are well-defined on $\mathbb{Q}$ by:*
1. $[(p, q)] + [(r, s)] := [(ps + qr, qs)]$;
2. $-[(p, q)] := [(-p, q)]$;
3. $[(p, q)] \cdot [(r, s)] := [(pr, qs)]$;
4. *For $[(p, q)] \neq 0_{\mathbb{Q}}$ (so $p \neq 0$),* $[(p, q)]^{-1} := [(q, p)]$;
5. *Choosing representatives with $q > 0$ and $s > 0$,* $[(p, q)] \le [(r, s)] \iff ps \le qr$.

*Proof.* Since $\mathbb{Z}$ has no zero divisors, $q, s \in \mathbb{Z}^* \implies qs \in \mathbb{Z}^*$. Suppose $(p, q) \sim_{\mathbb{Q}} (p', q')$ and $(r, s) \sim_{\mathbb{Q}} (r', s')$, i.e., $pq' = qp'$ and $rs' = sr'$.
- *Addition:* $(ps + qr)q's' = (pq')ss' + (rs')qq' = (qp')ss' + (sr')qq' = (p's' + q'r')qs$.
- *Multiplication:* $(pr)(q's') = (pq')(rs') = (qp')(sr') = (p'r')(qs)$.
- *Negation and Inversion:* $(-p)q' = q(-p')$, and $p \neq 0 \iff p' \neq 0$ with $qp' = pq'$.
- *Order:* Assuming $q, q', s, s' > 0$ and $ps \le qr$, multiplying by $q's' > 0$ gives $(p's')qs = (pq')ss' \le (qr)q's' = (q'r')qs$; since $qs > 0$, order compatibility in $\mathbb{Z}$ yields $p's' \le q'r'$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 3].

**Theorem 5.3 (Ordered Field Structure and Canonical Embedding of $\mathbb{Z}$).** *With the operations and order of Proposition 5.2:*
1. *$(\mathbb{Q}, +, \cdot, 0_{\mathbb{Q}}, 1_{\mathbb{Q}}, \le)$ is an **ordered field**: $(\mathbb{Q}, +, \cdot)$ is a commutative ring with $1_{\mathbb{Q}} \neq 0_{\mathbb{Q}}$ in which every nonzero element has a multiplicative inverse, and $\le$ is a total order compatible with addition and positive multiplication.*
2. *The map $\iota_{\mathbb{Z}} : \mathbb{Z} \to \mathbb{Q}$ defined by $\iota_{\mathbb{Z}}(n) := [(n, 1)]$ is an injective, order-preserving ring homomorphism, and every $x \in \mathbb{Q}$ equals $\iota_{\mathbb{Z}}(p)\iota_{\mathbb{Z}}(q)^{-1}$ for some $p \in \mathbb{Z}, q \in \mathbb{Z}^*$.*
3. *(Universal Property)* *For any field $K$ and injective ring homomorphism $\varphi : \mathbb{Z} \to K$, there exists a unique ring homomorphism $\tilde{\varphi} : \mathbb{Q} \to K$ such that $\tilde{\varphi} \circ \iota_{\mathbb{Z}} = \varphi$.*

*Proof outline.* The field and order axioms follow directly by computing on representatives using Theorem 4.3; for nonzero $[(p, q)]$, $[(p, q)] \cdot [(q, p)] = [(pq, pq)] = [(1, 1)] = 1_{\mathbb{Q}}$. For (3), set $\tilde{\varphi}([(p, q)]) := \varphi(p)\varphi(q)^{-1}$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Dummit–Foote 2004, §7.5]; [Rudin 1976, Ch. 1].

### 5.2 Order, Countability, and Incompleteness of $\mathbb{Q}$

Identifying $\mathbb{Z}$ with $\iota_{\mathbb{Z}}(\mathbb{Z}) \subseteq \mathbb{Q}$, every $x \in \mathbb{Q}$ has a unique reduced representation $x = p/q$ with $q > 0$ and $\gcd(|p|, q) = 1$.

**Proposition 5.4 (Archimedean Property and Order-Density of $\mathbb{Q}$).**
1. *(Archimedean Property)* *For every $x \in \mathbb{Q}$, there exists $n \in \mathbb{N}$ such that $n > x$. Equivalently, for all $x, y \in \mathbb{Q}$ with $x > 0$, there exists $n \in \mathbb{N}$ with $nx > y$.*
2. *(Density)* *For all $x, y \in \mathbb{Q}$ with $x < y$, there exists $z \in \mathbb{Q}$ such that $x < z < y$ (for instance, $z = (x + y)/2$).*

*Proof.* (1) Write $x = p/q$ with $q \ge 1$; if $p \le 0$, take $n = 1$, and if $p > 0$, take $n = p + 1 > p \ge p/q$. (2) Since $x < y$, $2x < x + y < 2y$, and multiplying by $1/2 > 0$ gives $x < (x+y)/2 < y$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Rudin 1976, Ch. 1].

**Theorem 5.5 (Countability of $\mathbb{Q}$).** *The set $\mathbb{Q}$ is countably infinite: $|\mathbb{Q}| = |\mathbb{N}|$.*

*Proof.* The embedding $\mathbb{N} \hookrightarrow \mathbb{Q}$ gives $|\mathbb{N}| \le |\mathbb{Q}|$. Conversely, sending each $x \in \mathbb{Q}$ to the unique reduced pair $(p, q) \in \mathbb{Z} \times \mathbb{N}_{>0}$ with $x = p/q$, $q > 0$, and $\gcd(|p|, q) = 1$ defines an injection $\mathbb{Q} \hookrightarrow \mathbb{Z} \times \mathbb{N}_{>0}$. Since $|\mathbb{Z}| = |\mathbb{N}|$ and $|\mathbb{N} \times \mathbb{N}| = |\mathbb{N}|$ (Proposition 2.20), we have $|\mathbb{Q}| \le |\mathbb{N}|$. By the Cantor–Schröder–Bernstein Theorem (Theorem 2.17), $|\mathbb{Q}| = |\mathbb{N}|$. $\square$
*References:* [Enderton 1977, Ch. 6]; [Rudin 1976, Ch. 2, Theorem 2.13 & Corollary].

**Theorem 5.6 (Order-Incompleteness of $\mathbb{Q}$).** *There is no $r \in \mathbb{Q}$ satisfying $r^2 = 2$. Moreover, the nonempty subset $S := \{q \in \mathbb{Q} : q > 0 \land q^2 < 2\}$ is bounded above in $\mathbb{Q}$ (e.g., by $2$), yet has no least upper bound in $\mathbb{Q}$.*

*Proof.* Suppose $r = p/q \in \mathbb{Q}$ with $\gcd(|p|, q) = 1$ satisfies $r^2 = 2$. Then $p^2 = 2q^2$, so $2 \mid p^2$, hence $2 \mid p$ by Euclid's Lemma (Lemma 4.8). Writing $p = 2k$ gives $4k^2 = 2q^2$, i.e., $q^2 = 2k^2$, so $2 \mid q$, contradicting $\gcd(|p|, q) = 1$.

Now let $p \in \mathbb{Q}$ be positive, and define
$$q := p - \frac{p^2 - 2}{p + 2} = \frac{2p + 2}{p + 2} \in \mathbb{Q}, \qquad \text{so} \qquad q^2 - 2 = \frac{2(p^2 - 2)}{(p + 2)^2}.$$
If $p \in S$, then $p^2 < 2$, so $q > p$ and $q^2 < 2$, hence $q \in S$ and $p$ is not an upper bound of $S$. If $p > 0$ is an upper bound of $S$, then $p^2 > 2$ (as $p^2 \neq 2$), so $0 < q < p$ and $q^2 > 2$; hence $q$ is a strictly smaller upper bound of $S$. Thus $\sup_{\mathbb{Q}} S$ does not exist. $\square$
*References:* [Rudin 1976, Ch. 1, Example 1.1]; [Apostol 1974, Ch. 1].

---

## Chapter 6. The Real Numbers ($\mathbb{R}$)

To fill the order-theoretic gaps in $\mathbb{Q}$ witnessed by Theorem 5.6, we construct the real numbers via **Dedekind cuts** (following Dedekind 1872 and Rudin's appendix to Chapter 1), and then establish equivalence with Cantor's **Cauchy sequence completion** and prove categorical uniqueness.

### 6.1 Construction of $\mathbb{R}$ via Dedekind Cuts

**Definition 6.1 (Dedekind Cut and the Set $\mathbb{R}$).** *A subset $\alpha \subseteq \mathbb{Q}$ is a **Dedekind cut** if:*
1. *(Nontriviality)* $\alpha \neq \emptyset$ *and* $\alpha \neq \mathbb{Q}$;
2. *(Downward Closure)* *If $p \in \alpha$ and $q \in \mathbb{Q}$ with $q < p$, then $q \in \alpha$;*
3. *(No Greatest Element)* *If $p \in \alpha$, then there exists $r \in \alpha$ such that $p < r$.*

*The set of **real numbers** is the set of all Dedekind cuts:*
$$\mathbb{R} := \bigl\{\alpha \in \mathcal{P}(\mathbb{Q}) : \alpha \text{ is a Dedekind cut}\bigr\}.$$
*References:* [Rudin 1976, Ch. 1, Appendix]; [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 3].

Notice immediately that if $\alpha \in \mathbb{R}$, $p \in \alpha$, and $q \in \mathbb{Q} \setminus \alpha$, then $p < q$ (otherwise $q \le p \in \alpha$ would force $q \in \alpha$).

**Definition 6.2 (Rational Embedding and Order on $\mathbb{R}$).** *For each $q \in \mathbb{Q}$, define the **rational cut** $q^* := \{r \in \mathbb{Q} : r < q\} \in \mathbb{R}$. For $\alpha, \beta \in \mathbb{R}$, define*
$$\alpha < \beta \iff \alpha \subsetneq \beta, \qquad \alpha \le \beta \iff \alpha \subseteq \beta.$$
*References:* [Rudin 1976, Ch. 1, Appendix]; [Enderton 1977, Ch. 5].

**Theorem 6.3 (Total Order and Least Upper Bound Property of $\mathbb{R}$).** *$(\mathbb{R}, \le)$ is a totally ordered set satisfying the **Least Upper Bound (Order-Completeness) Property**: every nonempty subset $A \subseteq \mathbb{R}$ that is bounded above in $\mathbb{R}$ has a supremum $\sup A \in \mathbb{R}$, given explicitly by*
$$\sup A = \bigcup A = \bigcup_{\alpha \in A} \alpha.$$
*Dually, every nonempty subset bounded below has an infimum in $\mathbb{R}$.*

*Proof.* Reflexivity, antisymmetry, and transitivity of $\subseteq$ are immediate. For totality, suppose $\alpha \not\subseteq \beta$ and pick $p \in \alpha \setminus \beta$. For any $q \in \beta$, we cannot have $p \le q$ (else $p \in \beta$), so $q < p \in \alpha$, giving $q \in \alpha$; thus $\beta \subsetneq \alpha$.

Now let $A \subseteq \mathbb{R}$ be nonempty and bounded above by $\beta \in \mathbb{R}$, and set $\gamma := \bigcup A \subseteq \mathbb{Q}$. Since $A \neq \emptyset$, choose $\alpha_0 \in A$; then $\emptyset \neq \alpha_0 \subseteq \gamma$. Since $\alpha \subseteq \beta$ for all $\alpha \in A$, we have $\gamma \subseteq \beta \neq \mathbb{Q}$, so $\gamma \neq \mathbb{Q}$. If $p \in \gamma$, then $p \in \alpha$ for some $\alpha \in A$; hence every $q < p$ lies in $\alpha \subseteq \gamma$, and there exists $r \in \alpha \subseteq \gamma$ with $p < r$. Thus $\gamma \in \mathbb{R}$. Clearly $\alpha \subseteq \gamma$ for all $\alpha \in A$, and if $\delta \in \mathbb{R}$ is any upper bound of $A$ ($\alpha \subseteq \delta$ for all $\alpha \in A$), then $\gamma = \bigcup A \subseteq \delta$. Hence $\gamma = \sup A$. The greatest lower bound property follows by considering the set of all lower bounds of a bounded-below set $B$. $\square$
*References:* [Rudin 1976, Ch. 1, Appendix, Steps 2–3]; [Enderton 1977, Ch. 5].

**Definition 6.4 (Addition and Negation of Dedekind Cuts).** *For $\alpha, \beta \in \mathbb{R}$, define:*
$$\alpha + \beta := \{p + q : p \in \alpha,\; q \in \beta\},$$
$$-\alpha := \bigl\{p \in \mathbb{Q} : \exists r \in \mathbb{Q}\,(r > 0 \land -p - r \notin \alpha)\bigr\}.$$
*References:* [Rudin 1976, Ch. 1, Appendix, Steps 4–5]; [Enderton 1977, Ch. 5].

**Proposition 6.5 (Ordered Abelian Group Structure of $(\mathbb{R}, +, 0^*, \le)$).** *For all $\alpha, \beta \in \mathbb{R}$, both $\alpha + \beta$ and $-\alpha$ belong to $\mathbb{R}$, and $(\mathbb{R}, +, 0^*, \le)$ is a totally ordered abelian group.*

*Proof.* Check $\alpha + \beta \in \mathbb{R}$: it is nonempty because $\alpha, \beta$ are; picking $r \notin \alpha, s \notin \beta$ ensures $r + s \notin \alpha + \beta$ (since $p \in \alpha \implies p < r$ and $q \in \beta \implies q < s$). Downward closure follows because $t < p + q \implies t - p < q \in \beta \implies t = p + (t - p) \in \alpha + \beta$. Absence of a maximum follows immediately from that of $\alpha$. Associativity and commutativity inherit from $\mathbb{Q}$. That $\alpha + 0^* = \alpha$ follows because $p \in \alpha, q < 0 \implies p + q < p \implies p + q \in \alpha$, while conversely for $p \in \alpha$ choosing $r \in \alpha$ with $p < r$ gives $p = r + (p - r) \in \alpha + 0^*$.

For $-\alpha$, nontriviality, downward closure, and absence of a maximum (if $-p - r \notin \alpha$, then $p' := p + r/2 > p$ satisfies $-p' - r/2 = -p - r \notin \alpha$) are straightforward. To see $\alpha + (-\alpha) = 0^*$: if $p \in \alpha$ and $q \in -\alpha$ with $-q - r \notin \alpha$ ($r > 0$), then $p < -q - r < -q$, so $p + q < 0$, proving $\alpha + (-\alpha) \subseteq 0^*$. Conversely, let $w \in 0^*$ ($w < 0$) and set $r := -w/2 > 0$. By the Archimedean property of $\mathbb{Q}$, there exists $n \in \mathbb{Z}$ such that $nr \in \alpha$ and $(n + 1)r \notin \alpha$ (since $\alpha \neq \emptyset, \mathbb{Q}$). Take $p := nr \in \alpha$ and $q := -(n + 2)r$; then $-q - r = (n + 1)r \notin \alpha$, so $q \in -\alpha$, and $p + q = -2r = w \in \alpha + (-\alpha)$. Order compatibility $\alpha \le \beta \implies \alpha + \gamma \le \beta + \gamma$ is immediate from the definition of $+$. $\square$
*References:* [Rudin 1976, Ch. 1, Appendix, Steps 4–5]; [Enderton 1977, Ch. 5].

**Definition 6.6 (Multiplication and Multiplicative Inverses of Cuts).** *First, for positive cuts $\alpha > 0^*$ and $\beta > 0^*$, define*
$$\alpha \cdot \beta := \bigl\{r \in \mathbb{Q} : \exists p \in \alpha\,\exists q \in \beta\,(p > 0 \land q > 0 \land r \le pq)\bigr\},$$
$$\alpha^{-1} := \{r \in \mathbb{Q} : r \le 0\} \cup \bigl\{r \in \mathbb{Q} : r > 0 \land \exists s \in \mathbb{Q}\,(s > r \land s^{-1} \notin \alpha)\bigr\}.$$
*Extend multiplication to all of $\mathbb{R}$ by setting $\alpha \cdot 0^* = 0^* \cdot \alpha := 0^*$, and for $\alpha, \beta$ of arbitrary signs:*
$$\alpha \cdot \beta := \begin{cases} (-\alpha)(-\beta) & \text{if } \alpha < 0^*,\; \beta < 0^*, \\ -\bigl((-\alpha)\beta\bigr) & \text{if } \alpha < 0^*,\; \beta > 0^*, \\ -\bigl(\alpha(-\beta)\bigr) & \text{if } \alpha > 0^*,\; \beta < 0^*. \end{cases}$$
*For $\alpha < 0^*$, define $\alpha^{-1} := -((-\alpha)^{-1})$.*
*References:* [Rudin 1976, Ch. 1, Appendix, Steps 6–7]; [Enderton 1977, Ch. 5].

**Theorem 6.7 (Complete Ordered Field Structure of $\mathbb{R}$).** *With the operations of Definitions 6.4 and 6.6 and the order of Definition 6.2, $(\mathbb{R}, +, \cdot, 0^*, 1^*, \le)$ is a **complete ordered field** (an ordered field satisfying the Least Upper Bound Property). Moreover, the map $\iota_{\mathbb{Q}} : \mathbb{Q} \to \mathbb{R}$, $q \mapsto q^*$, is an injective, order-preserving field homomorphism.*

*Proof outline.* For $\alpha, \beta > 0^*$, one checks directly that $\alpha \cdot \beta \in \mathbb{R}$ and $\alpha^{-1} \in \mathbb{R}$, that multiplication is associative, commutative, has identity $1^*$, distributes over addition on $\mathbb{R}_{>0}$, and satisfies $\alpha \cdot \alpha^{-1} = 1^*$ (analogously to Proposition 6.5 using a geometric ladder $(1 + \varepsilon)^n$ via Bernoulli's inequality). Extending associativity and distributivity to all signs is a routine case analysis. Finally, $p < q \iff p^* \subsetneq q^*$, $(p + q)^* = p^* + q^*$, and $(pq)^* = p^* q^*$, showing $\iota_{\mathbb{Q}}$ is an order-preserving field embedding. $\square$
*References:* [Rudin 1976, Ch. 1, Appendix, Steps 6–8]; [Enderton 1977, Ch. 5]; [Landau 1960, Ch. 3].

### 6.2 Equivalent Construction via Cauchy Sequences

**Definition 6.8 (Cauchy and Null Sequences in $\mathbb{Q}$).** *A sequence $(q_n)_{n \in \mathbb{N}} \in \mathbb{Q}^{\mathbb{N}}$ is a **Cauchy sequence** if*
$$\forall \varepsilon \in \mathbb{Q}_{>0}\,\exists N \in \mathbb{N}\,\forall m, n \ge N,\quad |q_m - q_n| < \varepsilon.$$
*Let $\mathcal{C}(\mathbb{Q})$ denote the set of all Cauchy sequences in $\mathbb{Q}$, equipped with termwise addition and multiplication. A sequence $(q_n) \in \mathcal{C}(\mathbb{Q})$ is **null** if $\forall \varepsilon \in \mathbb{Q}_{>0}\,\exists N \in \mathbb{N}\,\forall n \ge N\,(|q_n| < \varepsilon)$; let $\mathcal{N} \subseteq \mathcal{C}(\mathbb{Q})$ denote the set of null sequences.*
*References:* [Enderton 1977, Ch. 5]; [Hewitt–Stromberg 1965, Ch. I]; [Lang 2002, Ch. XII].

**Theorem 6.9 (Cantor's Construction of $\mathbb{R}$).** *The ring $\mathcal{C}(\mathbb{Q})$ is a commutative ring with unity, $\mathcal{N}$ is a maximal ideal of $\mathcal{C}(\mathbb{Q})$, and the quotient field $\mathbb{R}_C := \mathcal{C}(\mathbb{Q}) / \mathcal{N}$—ordered by declaring $[(q_n)] > 0 \iff \exists \delta \in \mathbb{Q}_{>0}\,\exists N \in \mathbb{N}\,\forall n \ge N\,(q_n \ge \delta)$—is a complete ordered field. By Theorem 6.12 below, $\mathbb{R}_C$ is canonically isomorphic to the Dedekind reals $\mathbb{R}$.*

*Proof outline.* Every Cauchy sequence in $\mathbb{Q}$ is bounded, so $\mathcal{C}(\mathbb{Q})$ is closed under termwise products and $\mathcal{N}$ is an ideal. If $(q_n) \in \mathcal{C}(\mathbb{Q}) \setminus \mathcal{N}$, then $|q_n|$ is eventually bounded below by some $\delta \in \mathbb{Q}_{>0}$, so modifying finitely many terms produces a Cauchy sequence $(r_n)$ with $(q_n)(r_n) - (1) \in \mathcal{N}$; thus $\mathcal{N}$ is maximal and $\mathcal{C}(\mathbb{Q})/\mathcal{N}$ is a field. Order compatibility and Archimedean completeness (every Cauchy sequence of equivalence classes converges, and bounded monotone sequences converge) follow by diagonal extraction of rational approximations. $\square$
*References:* [Enderton 1977, Ch. 5]; [Apostol 1974, Ch. 1]; [Rudin 1976, Ch. 3].

### 6.3 Fundamental Properties and Uniqueness of $\mathbb{R}$

Henceforth we identify $\mathbb{Q}$ with $\iota_{\mathbb{Q}}(\mathbb{Q}) \subseteq \mathbb{R}$, and define $|x| := \max\{x, -x\}$ for $x \in \mathbb{R}$.

**Theorem 6.10 (Archimedean Property, Density, and Existence of $n$-th Roots).**
1. *(Archimedean Property)* *For all $x, y \in \mathbb{R}$ with $x > 0$, there exists $n \in \mathbb{N}$ such that $nx > y$.*
2. *(Density of $\mathbb{Q}$ and $\mathbb{R} \setminus \mathbb{Q}$)* *For all $x, y \in \mathbb{R}$ with $x < y$, there exist $q \in \mathbb{Q}$ and $\xi \in \mathbb{R} \setminus \mathbb{Q}$ such that $x < q < y$ and $x < \xi < y$.*
3. *(Existence of $n$-th Roots)* *For every real number $x > 0$ and every integer $n \ge 1$, there exists a unique real number $y > 0$ (denoted $x^{1/n}$ or $\sqrt[n]{x}$) such that $y^n = x$.*

*Proof.* (1) If $A := \{nx : n \in \mathbb{N}\}$ were bounded above by $y$, then $\alpha := \sup A \in \mathbb{R}$ would exist; since $x > 0$, $\alpha - x < \alpha$, so $mx > \alpha - x$ for some $m \in \mathbb{N}$, giving $(m+1)x > \alpha$, a contradiction.
(2) By (1), pick $n \in \mathbb{N}_{>0}$ with $n(y - x) > 1$. Let $m$ be the least integer exceeding $nx$ (by Well-Ordering and (1)); then $m - 1 \le nx < m$, so $nx < m \le nx + 1 < ny$, giving $x < m/n < y$. For an irrational, apply density of $\mathbb{Q}$ to $x/\sqrt{2} < y/\sqrt{2}$ (using $\sqrt{2} \notin \mathbb{Q}$ from Theorem 5.6 and existence of $\sqrt{2}$ from (3)) to get nonzero $r \in \mathbb{Q}$ with $x < r\sqrt{2} < y$.
(3) Let $E := \{t \in \mathbb{R}_{>0} : t^n < x\}$. Choosing $t_1 = \frac{x}{1+x} \in E$ and noting $1 + x$ is an upper bound of $E$, set $y := \sup E > 0$. Using the identity $b^n - a^n = (b - a)\sum_{k=0}^{n-1} b^{n-1-k}a^k < (b - a)nb^{n-1}$ for $0 < a < b$, one rules out both $y^n < x$ (by finding $h > 0$ with $(y+h)^n < x$) and $y^n > x$ (by finding $k > 0$ with $(y-k)^n > x$). Hence $y^n = x$. Uniqueness follows from strict monotonicity of $t \mapsto t^n$ on $\mathbb{R}_{>0}$. $\square$
*References:* [Rudin 1976, Ch. 1, Theorems 1.20–1.21]; [Apostol 1974, Ch. 1].

**Theorem 6.11 (Nested Intervals Theorem).** *Let $(I_n)_{n=1}^{\infty}$ be a sequence of nonempty closed bounded intervals $I_n = [a_n, b_n] \subseteq \mathbb{R}$ such that $I_{n+1} \subseteq I_n$ for all $n \ge 1$. Then $\bigcap_{n=1}^{\infty} I_n \neq \emptyset$. If in addition $\inf_{n \ge 1}(b_n - a_n) = 0$, then $\bigcap_{n=1}^{\infty} I_n$ consists of a single point.*

*Proof.* For all $m, n \ge 1$, $a_m \le a_{\max(m,n)} \le b_{\max(m,n)} \le b_n$, so $\{a_m\}$ is bounded above by every $b_n$. Set $\alpha := \sup\{a_m : m \ge 1\}$ and $\beta := \inf\{b_n : n \ge 1\}$. Then $a_n \le \alpha \le \beta \le b_n$ for every $n$, so $[\alpha, \beta] = \bigcap_{n=1}^{\infty} I_n \neq \emptyset$. If $\inf_n(b_n - a_n) = 0$, then $0 \le \beta - \alpha \le b_n - a_n$ for all $n$, forcing $\alpha = \beta$. $\square$
*References:* [Rudin 1976, Ch. 2, Theorem 2.38]; [Apostol 1974, Ch. 3].

**Theorem 6.12 (Uniqueness / Categoricity of Complete Ordered Fields).** *Let $(F, +_F, \cdot_F, \le_F)$ and $(K, +_K, \cdot_K, \le_K)$ be any two complete ordered fields. Then there exists a unique order-preserving field isomorphism $\Phi : F \to K$.*

*Proof.* Any ordered field contains a unique copy of $\mathbb{Q}$ (its prime subfield), and any field homomorphism fixes $\mathbb{Q}$ pointwise. Thus there is a unique order-preserving field isomorphism $\varphi_0 : \mathbb{Q}_F \to \mathbb{Q}_K$. Because both $F$ and $K$ satisfy the Archimedean property and density of $\mathbb{Q}$ (Theorem 6.10, which used only the complete ordered field axioms), for each $x \in F$ the set $L_x := \{\varphi_0(q) : q \in \mathbb{Q}_F,\; q < x\} \subseteq K$ is nonempty and bounded above in $K$. Define $\Phi(x) := \sup_K L_x$. Density of $\mathbb{Q}$ ensures $\Phi$ is strictly increasing (hence injective) and surjective (with inverse defined symmetrically via $\varphi_0^{-1}$). For any $x, y \in F$, $L_{x+y} = L_x + L_y$, giving $\Phi(x + y) = \Phi(x) + \Phi(y)$, and similarly $\Phi(xy) = \Phi(x)\Phi(y)$ for $x, y > 0$ and thence for all $x, y \in F$. Any order-preserving field isomorphism $\Psi : F \to K$ must agree with $\varphi_0$ on $\mathbb{Q}_F$ and preserve suprema, forcing $\Psi(x) = \sup_K L_x = \Phi(x)$. $\square$
*References:* [Enderton 1977, Ch. 5]; [Apostol 1974, Ch. 1]; [Rudin 1976, Ch. 1].

**Theorem 6.13 (Uncountability of $\mathbb{R}$).** *The set $\mathbb{R}$ is uncountable. More precisely, $|\mathbb{R}| = |\mathcal{P}(\mathbb{N})| = 2^{\aleph_0} > |\mathbb{N}|$.*

*Proof.* Suppose for contradiction that $\mathbb{R}$ is countable, and enumerate $\mathbb{R} = \{x_1, x_2, x_3, \dots\}$. Construct nested closed intervals $I_n = [a_n, b_n]$ inductively with $a_n < b_n$ and $x_n \notin I_n$: start with any $[a_1, b_1]$ not containing $x_1$; given $I_n = [a_n, b_n]$, partition $I_n$ into three closed subintervals of equal length and let $I_{n+1}$ be one of them not containing $x_{n+1}$. By the Nested Intervals Theorem (Theorem 6.11), there exists $x \in \bigcap_{n=1}^{\infty} I_n$. Then $x \neq x_n$ for every $n \ge 1$, contradicting surjectivity of the enumeration. Furthermore, the map $\alpha \mapsto \alpha$ embeds $\mathbb{R} \hookrightarrow \mathcal{P}(\mathbb{Q})$ so $|\mathbb{R}| \le |\mathcal{P}(\mathbb{Q})| = |\mathcal{P}(\mathbb{N})|$, while $S \mapsto \sum_{n \in S} 3^{-n-1}$ injects $\mathcal{P}(\mathbb{N}) \hookrightarrow \mathbb{R}$, giving $|\mathbb{R}| = |\mathcal{P}(\mathbb{N})|$ by Theorem 2.17. $\square$
*References:* [Rudin 1976, Ch. 2, Theorems 2.14 & 2.43]; [Enderton 1977, Ch. 6]; [Jech 2003, Ch. 4].

---

## Chapter 7. The Complex Numbers ($\mathbb{C}$)

While $\mathbb{R}$ is order-complete, it is not algebraically closed: the polynomial $x^2 + 1$ has no real root because $x^2 \ge 0$ for all $x \in \mathbb{R}$. Following Hamilton (1833), we construct $\mathbb{C}$ on $\mathbb{R} \times \mathbb{R}$.

### 7.1 Set-Theoretic Construction and Field Structure

**Definition 7.1 (The Set of Complex Numbers $\mathbb{C}$).** *Define $\mathbb{C} := \mathbb{R} \times \mathbb{R}$, equipped with binary operations of addition and multiplication:*
$$(a, b) + (c, d) := (a + c,\; b + d),$$
$$(a, b) \cdot (c, d) := (ac - bd,\; ad + bc),$$
*and distinguished constants $0_{\mathbb{C}} := (0, 0)$, $1_{\mathbb{C}} := (1, 0)$, and $i := (0, 1)$.*
*References:* [Rudin 1976, Ch. 1, Definition 1.24]; [Ahlfors 1979, Ch. 1, §1]; [Landau 1960, Ch. 5].

**Theorem 7.2 (Field Structure and Algebraic Realization of $\mathbb{C}$).**
1. *$(\mathbb{C}, +, \cdot, 0_{\mathbb{C}}, 1_{\mathbb{C}})$ is a field. For every nonzero $(a, b) \in \mathbb{C}$, its multiplicative inverse is*
   $$(a, b)^{-1} = \left(\frac{a}{a^2 + b^2},\; \frac{-b}{a^2 + b^2}\right).$$
2. *The map $\iota_{\mathbb{R}} : \mathbb{R} \to \mathbb{C}$, $a \mapsto (a, 0)$, is an injective field homomorphism. Identifying $a \in \mathbb{R}$ with $(a, 0)$, we have $i^2 = -1$, and every $z \in \mathbb{C}$ has a unique representation $z = a + bi$ with $a =: \operatorname{Re}(z) \in \mathbb{R}$ and $b =: \operatorname{Im}(z) \in \mathbb{R}$.*
3. *As an $\mathbb{R}$-algebra (see Chapter 9), the evaluation map $\mathbb{R}[x] \to \mathbb{C}$, $f(x) \mapsto f(i)$, induces a canonical isomorphism $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$.*

*Proof.* Associativity, commutativity, and distributivity follow directly from the field axioms of $\mathbb{R}$ by expanding coordinates; for $(a, b) \neq (0, 0)$, $a^2 + b^2 > 0$ in $\mathbb{R}$, and direct multiplication verifies $(a, b) \cdot \bigl(\frac{a}{a^2+b^2}, \frac{-b}{a^2+b^2}\bigr) = (1, 0)$. Clearly $(a, b) = (a, 0) + (b, 0)(0, 1) = a + bi$, and $i^2 = (0, 1)(0, 1) = (-1, 0) = -1$. Part (3) follows from the First Isomorphism Theorem for Rings (Chapter 9) since $x^2 + 1$ is irreducible over $\mathbb{R}$. $\square$
*References:* [Rudin 1976, Ch. 1, Theorem 1.25]; [Ahlfors 1979, Ch. 1, §1]; [Dummit–Foote 2004, §13.1].

**Proposition 7.3 (Non-Orderability of $\mathbb{C}$).** *There does not exist a total order $\le$ on $\mathbb{C}$ making $(\mathbb{C}, +, \cdot, \le)$ an ordered field.*

*Proof.* In any ordered field, $x \neq 0 \implies x^2 > 0$ (if $x > 0$ then $x^2 > 0$; if $x < 0$ then $-x > 0$ and $x^2 = (-x)^2 > 0$). Thus $1 = 1^2 > 0$ and $-1 = i^2 > 0$, whence $0 = 1 + (-1) > 0$, a contradiction. $\square$
*References:* [Rudin 1976, Ch. 1]; [Ahlfors 1979, Ch. 1, §1].

### 7.2 Conjugation, Modulus, Geometry, and Algebraic Closure

**Definition 7.4 (Complex Conjugation and Modulus).** *For $z = a + bi \in \mathbb{C}$ ($a, b \in \mathbb{R}$), its **complex conjugate** is $\bar{z} := a - bi$, and its **modulus** (or **absolute value**) is $|z| := \sqrt{z\bar{z}} = \sqrt{a^2 + b^2} \in \mathbb{R}_{\ge 0}$.*
*References:* [Rudin 1976, Ch. 1, Definitions 1.30 & 1.32]; [Ahlfors 1979, Ch. 1, §1.2].

**Proposition 7.5 (Algebraic and Metric Properties of Conjugation and Modulus).** *For all $z, w \in \mathbb{C}$ and $z_1, \dots, z_n, w_1, \dots, w_n \in \mathbb{C}$:*
1. *$\overline{z + w} = \bar{z} + \bar{w}$, $\overline{zw} = \bar{z}\bar{w}$, $\overline{\bar{z}} = z$, $\operatorname{Re}(z) = \frac{z + \bar{z}}{2}$, and $\operatorname{Im}(z) = \frac{z - \bar{z}}{2i}$.*
2. *$|z| \ge 0$ with $|z| = 0 \iff z = 0$; $|\bar{z}| = |z|$; $|zw| = |z||w|$; and $|\operatorname{Re}(z)| \le |z|$, $|\operatorname{Im}(z)| \le |z|$.*
3. *(Triangle and Reverse Triangle Inequalities)* $\bigl||z| - |w|\bigr| \le |z + w| \le |z| + |w|$.
4. *(Parallelogram Law)* $|z + w|^2 + |z - w|^2 = 2(|z|^2 + |w|^2)$.
5. *(Cauchy–Schwarz Inequality)* $\left|\sum_{k=1}^{n} z_k \overline{w_k}\right|^2 \le \left(\sum_{k=1}^{n} |z_k|^2\right)\left(\sum_{k=1}^{n} |w_k|^2\right)$.

*Proof.* (1) and (2) are immediate computations. For (3), $|z + w|^2 = (z+w)(\bar{z}+\bar{w}) = |z|^2 + 2\operatorname{Re}(z\bar{w}) + |w|^2 \le |z|^2 + 2|z||w| + |w|^2 = (|z| + |w|)^2$; taking square roots gives the triangle inequality, and the reverse inequality follows by applying it to $z = (z+w) + (-w)$. (4) follows by adding the expansions of $|z \pm w|^2$. For (5), set $A = \sum |z_k|^2$, $B = \sum |w_k|^2$, $C = \sum z_k \overline{w_k}$; if $B = 0$ the inequality is trivial, and otherwise $0 \le \sum_{k=1}^n |B z_k - C w_k|^2 = B(AB - |C|^2)$, yielding $|C|^2 \le AB$. $\square$
*References:* [Rudin 1976, Ch. 1, Theorems 1.31, 1.33, 1.35]; [Ahlfors 1979, Ch. 1, §1.3].

**Theorem 7.6 (Polar Form, De Moivre's Formula, and $n$-th Roots).** *Using the complex exponential $e^{i\theta} := \cos\theta + i\sin\theta$ (constructed analytically via power series in Chapter 16):*
1. *Every nonzero $z \in \mathbb{C}$ admits a **polar representation** $z = r e^{i\theta}$ with $r = |z| > 0$ and $\theta \in \mathbb{R}$ (the **argument** of $z$, unique modulo $2\pi\mathbb{Z}$).*
2. *(De Moivre's Theorem)* *For every $\theta \in \mathbb{R}$ and $n \in \mathbb{Z}$, $(\cos\theta + i\sin\theta)^n = \cos(n\theta) + i\sin(n\theta)$.*
3. *(Existence of $n$-th Roots)* *For every $w = r e^{i\theta} \in \mathbb{C} \setminus \{0\}$ and every integer $n \ge 1$, the equation $z^n = w$ has exactly $n$ distinct solutions in $\mathbb{C}$, given by*
   $$z_k = r^{1/n} \exp\!\left(i\,\frac{\theta + 2\pi k}{n}\right), \qquad k = 0, 1, \dots, n - 1.$$
*References:* [Ahlfors 1979, Ch. 1, §1.4 & Ch. 2, §3]; [Rudin 1976, Ch. 8].

**Theorem 7.7 (Fundamental Theorem of Algebra, Gauss–d'Alembert).** *Every non-constant polynomial $P(z) = a_n z^n + a_{n-1} z^{n-1} + \dots + a_0 \in \mathbb{C}[z]$ ($n \ge 1$, $a_n \neq 0$) has at least one root $z_0 \in \mathbb{C}$. Consequently, $\mathbb{C}$ is **algebraically closed**: $P(z)$ factors uniquely (up to ordering) into linear factors $P(z) = a_n \prod_{k=1}^{n} (z - \alpha_k)$ over $\mathbb{C}$.*

*Proof outline.* Two classical proofs illuminate the interplay between analysis and algebra:
- *Analytic proof (Argand–Cauchy):* Since $\lim_{|z| \to \infty} |P(z)| = \infty$ and $|P|$ is continuous on $\mathbb{C} \cong \mathbb{R}^2$, by the Extreme Value Theorem (Theorem 13.10) $|P|$ attains a global minimum at some $z_0 \in \mathbb{C}$. If $P(z_0) \neq 0$, expanding $P(z_0 + h) / P(z_0) = 1 + c_m h^m + \dots + c_n h^n$ (with $m \ge 1$ least such that $c_m \neq 0$) and choosing $h = \rho e^{i\theta}$ with $\rho > 0$ small and $c_m e^{im\theta} = -|c_m|$ yields $|P(z_0 + h)| < |P(z_0)|$, a contradiction.
- *Algebraic proof (Artin–Laplace):* Using only the Intermediate Value Theorem (real odd-degree polynomials have real roots, and positive reals have square roots), Galois theory and Sylow's First Theorem (Chapters 8 and 11) show that any finite Galois extension $E/\mathbb{R}$ containing $\mathbb{C}$ has degree a power of $2$, forcing $[E:\mathbb{C}] = 1$. $\square$
*References:* [Rudin 1976, Ch. 8, Theorem 8.8]; [Ahlfors 1979, Ch. 1, §1.5 & Ch. 4, §2.3]; [Dummit–Foote 2004, §14.6]; [Lang 2002, Ch. VI, §2].

---


# Part III: Abstract Algebra

Abstract algebra distills the operational structures encountered in the classical number systems into general axiomatic frameworks—groups, rings, modules, vector spaces, and fields—and classifies their internal anatomy via homomorphisms, quotients, actions, and universal constructions.

---

## Chapter 8. Group Theory

### 8.1 Groups, Subgroups, and Cyclic Groups

**Definition 8.1 (Group, Abelian Group, Order).** *A **group** is a pair $(G, \cdot)$ consisting of a set $G$ and a binary operation $\cdot : G \times G \to G$ satisfying:*
1. *(Associativity)* $\forall a, b, c \in G,\; (ab)c = a(bc)$;
2. *(Identity)* $\exists e \in G\,\forall a \in G,\; ea = ae = a$;
3. *(Inverses)* $\forall a \in G\,\exists a^{-1} \in G,\; aa^{-1} = a^{-1}a = e$.

*A group $G$ is **abelian** (or **commutative**) if $ab = ba$ for all $a, b \in G$. The **order** of $G$ is its cardinality $|G|$. For $g \in G$, the **order of the element $g$**, denoted $|g|$ or $\operatorname{ord}(g)$, is the smallest positive integer $n$ such that $g^n = e$, or $\infty$ if no such $n$ exists.*
*References:* [Dummit–Foote 2004, §1.1]; [Lang 2002, Ch. I, §2]; [Bourbaki 1989, Ch. I, §4].

By standard uniqueness arguments, the identity $e$ and each inverse $a^{-1}$ are unique, and $(ab)^{-1} = b^{-1}a^{-1}$.

**Definition 8.2 (Subgroup, Generated Subgroup, Cyclic Group).** *A subset $H \subseteq G$ is a **subgroup** of $G$, written $H \le G$, if $H$ is nonempty and forms a group under the restriction of $G$'s operation. For any subset $S \subseteq G$, the **subgroup generated by $S$**, denoted $\langle S \rangle$, is the intersection of all subgroups of $G$ containing $S$. A group $G$ is **cyclic** if $G = \langle x \rangle = \{x^k : k \in \mathbb{Z}\}$ for some $x \in G$.*
*References:* [Dummit–Foote 2004, §§2.1, 2.3–2.4]; [Lang 2002, Ch. I, §2].

**Proposition 8.3 (Subgroup Criterion).** *A subset $H \subseteq G$ is a subgroup of $G$ if and only if $H \neq \emptyset$ and $\forall x, y \in H\,(xy^{-1} \in H)$.*

*Proof.* Necessity is immediate. Conversely, pick $x \in H$; then $e = xx^{-1} \in H$, hence $y^{-1} = ey^{-1} \in H$ for all $y \in H$, and thus $xy = x(y^{-1})^{-1} \in H$ for all $x, y \in H$. $\square$
*References:* [Dummit–Foote 2004, §2.1, Proposition 1]; [Lang 2002, Ch. I, §2].

**Theorem 8.4 (Classification of Subgroups of Cyclic Groups).** *Let $G = \langle x \rangle$ be a cyclic group.*
1. *Every subgroup $H \le G$ is cyclic.*
2. *If $|G| = \infty$, then $G \cong (\mathbb{Z}, +)$, and its distinct subgroups are precisely $n\mathbb{Z} = \langle x^n \rangle$ for $n \in \mathbb{N}$.*
3. *If $|G| = n < \infty$, then $G \cong \mathbb{Z}/n\mathbb{Z}$, and for every positive divisor $d \mid n$ there is a unique subgroup of $G$ of order $d$, namely $\langle x^{n/d} \rangle$; moreover, $|x^k| = n / \gcd(n, k)$.*

*Proof.* If $H = \{e\}$, $H = \langle e \rangle$. Otherwise let $m$ be the least positive integer with $x^m \in H$ (by Theorem 3.10). For any $x^k \in H$, write $k = qm + r$ with $0 \le r < m$ (Theorem 4.5); then $x^r = x^k (x^m)^{-q} \in H$, forcing $r = 0$, so $H = \langle x^m \rangle$. Parts (2) and (3) follow immediately from divisibility in $\mathbb{Z}$. $\square$
*References:* [Dummit–Foote 2004, §2.3]; [Lang 2002, Ch. I, §4].

### 8.2 Cosets, Lagrange's Theorem, Normal Subgroups, and Quotients

**Definition 8.5 (Cosets and Index).** *Let $H \le G$ and $g \in G$. The **left coset** of $H$ represented by $g$ is $gH := \{gh : h \in H\}$, and the **right coset** is $Hg := \{hg : h \in H\}$. The set of left cosets is denoted $G/H$, and the **index** of $H$ in $G$ is $[G : H] := |G/H|$.*
*References:* [Dummit–Foote 2004, §3.2]; [Lang 2002, Ch. I, §2].

**Theorem 8.6 (Lagrange's Theorem).** *If $G$ is a finite group and $H \le G$, then $|H|$ divides $|G|$; specifically,*
$$|G| = [G : H] \cdot |H|.$$
*More generally, if $K \le H \le G$, then $[G : K] = [G : H][H : K]$. In particular, for any $g \in G$, $|g|$ divides $|G|$ and $g^{|G|} = e$.*

*Proof.* The relation $x \sim y \iff x^{-1}y \in H$ is an equivalence relation on $G$ whose equivalence classes are the left cosets $gH$. By Theorem 2.7, the distinct left cosets partition $G$. For every $g \in G$, left multiplication $h \mapsto gh$ is a bijection $H \to gH$, so every coset has cardinality $|H|$. Summing over the $[G:H]$ disjoint cosets yields $|G| = [G:H]|H|$. Taking $H = \langle g \rangle$ gives $|g| \mid |G|$. $\square$
*References:* [Dummit–Foote 2004, §3.2, Theorem 8]; [Lang 2002, Ch. I, §2]; [Bourbaki 1989, Ch. I, §4].

**Corollary 8.7 (Euler's Theorem and Fermat's Little Theorem).** *Let $n \ge 1$ be an integer and let $\varphi(n) := |(\mathbb{Z}/n\mathbb{Z})^\times|$ denote Euler's totient function.*
1. *(Euler's Theorem)* *For every $a \in \mathbb{Z}$ with $\gcd(a, n) = 1$, $a^{\varphi(n)} \equiv 1 \pmod{n}$.*
2. *(Fermat's Little Theorem)* *If $p$ is prime, then $a^p \equiv a \pmod{p}$ for all $a \in \mathbb{Z}$, and $a^{p-1} \equiv 1 \pmod{p}$ whenever $p \nmid a$.*

*Proof.* Apply Theorem 8.6 to the residue class $\bar{a}$ in the multiplicative group of units $(\mathbb{Z}/n\mathbb{Z})^\times$ of order $\varphi(n)$, noting $\varphi(p) = p - 1$ for prime $p$. $\square$
*References:* [Dummit–Foote 2004, §3.2]; [Hardy–Wright 2008, Ch. 6].

**Definition 8.8 (Normal Subgroups and Simple Groups).** *A subgroup $N \le G$ is **normal** in $G$, written $N \trianglelefteq G$, if $gNg^{-1} = N$ for all $g \in G$ (equivalently, $gN = Ng$ for all $g \in G$). A nontrivial group $G \neq \{e\}$ is **simple** if its only normal subgroups are $\{e\}$ and $G$.*
*References:* [Dummit–Foote 2004, §§3.1, 3.4]; [Lang 2002, Ch. I, §2].

**Proposition 8.9 (Quotient Group).** *Let $N \trianglelefteq G$. The operation $(aN)(bN) := (ab)N$ is well-defined on the set of cosets $G/N$ and makes $G/N$ into a group (the **quotient** or **factor group**), with identity $1N = N$ and $(aN)^{-1} = a^{-1}N$. Conversely, if coset multiplication $(aH)(bH) = (ab)H$ is well-defined for $H \le G$, then $H \trianglelefteq G$.*

*Proof.* If $a' \in aN$ and $b' \in bN$, write $a' = an_1, b' = bn_2$ with $n_1, n_2 \in N$. Since $N \trianglelefteq G$, $b^{-1}n_1b \in N$, so $a'b' = ab(b^{-1}n_1b)n_2 \in abN$. Group axioms follow directly from those of $G$. Conversely, well-definedness gives $(gN)(g^{-1}N) = N$, hence $gng^{-1} \in N$ for all $n \in N$. $\square$
*References:* [Dummit–Foote 2004, §3.1, Proposition 5 & Theorem 6]; [Lang 2002, Ch. I, §2].

### 8.3 Homomorphisms and the Isomorphism Theorems

**Definition 8.10 (Group Homomorphism, Kernel, Image, Automorphism).** *A function $\varphi : G \to H$ between groups is a **group homomorphism** if $\varphi(xy) = \varphi(x)\varphi(y)$ for all $x, y \in G$. Its **kernel** is $\ker(\varphi) := \{g \in G : \varphi(g) = e_H\} \trianglelefteq G$, and its **image** is $\operatorname{im}(\varphi) := \varphi(G) \le H$. A bijective homomorphism is an **isomorphism** (written $G \cong H$). An isomorphism $G \to G$ is an **automorphism**, and the set of all automorphisms of $G$ forms a group $\operatorname{Aut}(G)$ under composition.*
*References:* [Dummit–Foote 2004, §§1.6, 3.1, 4.4]; [Lang 2002, Ch. I, §2].

**Theorem 8.11 (First Isomorphism Theorem for Groups).** *Let $\varphi : G \to H$ be a group homomorphism. Then $\ker(\varphi) \trianglelefteq G$, and the induced map $\bar{\varphi} : G/\ker(\varphi) \to \operatorname{im}(\varphi)$ defined by $\bar{\varphi}(g\ker(\varphi)) := \varphi(g)$ is a group isomorphism:*
$$G / \ker(\varphi) \cong \operatorname{im}(\varphi).$$

*Proof.* Setting $K := \ker(\varphi)$, we have $g_1 K = g_2 K \iff g_2^{-1}g_1 \in K \iff \varphi(g_1) = \varphi(g_2)$, showing simultaneously that $\bar{\varphi}$ is well-defined and injective. Surjectivity onto $\operatorname{im}(\varphi)$ and the homomorphism property are immediate. $\square$
*References:* [Dummit–Foote 2004, §3.3, Theorem 16]; [Lang 2002, Ch. I, §2]; [Bourbaki 1989, Ch. I, §4].

**Theorem 8.12 (Second, Third, and Fourth / Lattice Isomorphism Theorems).** *Let $G$ be a group.*
1. *(Second / Diamond Isomorphism Theorem)* *If $A \le G$ and $B \le G$ with $A \le N_G(B) := \{g \in G : gBg^{-1} = B\}$, then $AB := \{ab : a \in A, b \in B\}$ is a subgroup of $G$, $B \trianglelefteq AB$, $A \cap B \trianglelefteq A$, and*
   $$AB / B \cong A / (A \cap B).$$
2. *(Third Isomorphism Theorem)* *If $H, K \trianglelefteq G$ with $H \le K$, then $K/H \trianglelefteq G/H$ and*
   $$(G/H) / (K/H) \cong G/K.$$
3. *(Fourth / Correspondence / Lattice Isomorphism Theorem)* *If $N \trianglelefteq G$ and $\pi : G \to G/N$ is the canonical projection, then $A \mapsto A/N = \pi(A)$ defines an inclusion-preserving bijection between the set of subgroups $A$ of $G$ containing $N$ and the set of all subgroups of $G/N$. This bijection preserves indices ($[B:A] = [B/N : A/N]$), joins, intersections, and normality ($A \trianglelefteq G \iff A/N \trianglelefteq G/N$).*

*Proof outline.* (1) Apply Theorem 8.11 to the restriction $\pi|_A : A \to AB/B$, which is surjective with kernel $A \cap B$. (2) Apply Theorem 8.11 to $G/H \to G/K$, $gH \mapsto gK$, which is well-defined because $H \le K$, surjective, and has kernel $K/H$. (3) The inverse bijection sends $\bar{A} \le G/N$ to $\pi^{-1}(\bar{A})$. $\square$
*References:* [Dummit–Foote 2004, §3.3, Theorems 18–20]; [Lang 2002, Ch. I, §2].

**Theorem 8.13 (Cayley's Theorem).** *Every group $G$ is isomorphic to a subgroup of the symmetric group $\operatorname{Sym}(G)$ of all bijections $G \to G$. In particular, every finite group of order $n$ embeds into $S_n$.*

*Proof.* Define $\lambda : G \to \operatorname{Sym}(G)$ by $\lambda(g)(x) := gx$ (left translation). Associativity gives $\lambda(gh) = \lambda(g) \circ \lambda(h)$, each $\lambda(g)$ is bijective with inverse $\lambda(g^{-1})$, and $\lambda(g) = \operatorname{id}_G \implies g = ge = e$, so $\lambda$ is injective. $\square$
*References:* [Dummit–Foote 2004, §4.2, Corollary 4]; [Lang 2002, Ch. I, §5].

### 8.4 Group Actions, the Class Equation, and Sylow Theory

**Definition 8.14 (Group Action, Orbits, and Stabilizers).** *A **(left) group action** of $G$ on a set $X$ is a map $G \times X \to X$, $(g, x) \mapsto g \cdot x$, satisfying $e \cdot x = x$ and $(gh) \cdot x = g \cdot (h \cdot x)$ for all $g, h \in G$ and $x \in X$ (equivalently, a group homomorphism $G \to \operatorname{Sym}(X)$). For $x \in X$:*
- *The **orbit** of $x$ is $\mathcal{O}_x := G \cdot x = \{g \cdot x : g \in G\}$.*
- *The **stabilizer** of $x$ is $G_x := \{g \in G : g \cdot x = x\} \le G$.*
- *The **fixed-point set** of $g \in G$ is $X^g := \{x \in X : g \cdot x = x\}$.*

*The action is **transitive** if it has a single orbit, and **faithful** if its kernel $\bigcap_{x \in X} G_x$ is trivial.*
*References:* [Dummit–Foote 2004, §§1.7, 4.1]; [Lang 2002, Ch. I, §5].

**Theorem 8.15 (Orbit–Stabilizer Theorem).** *Let $G$ act on a set $X$. The orbits partition $X$, and for every $x \in X$, the map $gG_x \mapsto g \cdot x$ is a bijection $G/G_x \xrightarrow{\;\sim\;} \mathcal{O}_x$. Consequently,*
$$|\mathcal{O}_x| = [G : G_x],$$
*and when $G$ is finite, $|G| = |\mathcal{O}_x| \cdot |G_x|$.*

*Proof.* $g_1 \cdot x = g_2 \cdot x \iff g_2^{-1}g_1 \cdot x = x \iff g_1 G_x = g_2 G_x$, establishing well-definedness and injectivity; surjectivity onto $\mathcal{O}_x$ is immediate. $\square$
*References:* [Dummit–Foote 2004, §4.1, Proposition 2]; [Lang 2002, Ch. I, §5].

**Corollary 8.16 (The Class Equation and Burnside's Lemma).** *Let $G$ be a finite group.*
1. *(Class Equation)* *Let $Z(G) := \{z \in G : \forall g \in G\,(zg = gz)\}$ be the **center** of $G$, and for $x \in G$ let $C_G(x) := \{g \in G : gx = xg\}$ be its **centralizer**. If $x_1, \dots, x_r$ are representatives of the distinct conjugacy classes of size $> 1$, then*
   $$|G| = |Z(G)| + \sum_{i=1}^{r} [G : C_G(x_i)].$$
   *In particular, if $|G| = p^k$ for a prime $p$ and $k \ge 1$ (a finite **$p$-group**), then $Z(G) \neq \{e\}$.*
2. *(Burnside's Lemma / Cauchy–Frobenius Formula)* *If a finite group $G$ acts on a finite set $X$, the number of distinct orbits $|X/G|$ equals the average number of fixed points:*
   $$|X/G| = \frac{1}{|G|} \sum_{g \in G} |X^g|.$$

*Proof.* (1) Apply Theorem 8.15 to the conjugation action $g \cdot x := gxg^{-1}$, noting that $|\mathcal{O}_x| = 1 \iff x \in Z(G)$ and $G_x = C_G(x)$. For a $p$-group, every $[G : C_G(x_i)]$ is divisible by $p$, so $p \mid |Z(G)|$, forcing $|Z(G)| \ge p$. (2) Count pairs $\{(g, x) \in G \times X : g \cdot x = x\}$ in two ways: $\sum_{g \in G} |X^g| = \sum_{x \in X} |G_x| = \sum_{x \in X} |G|/|\mathcal{O}_x| = |G|\cdot |X/G|$. $\square$
*References:* [Dummit–Foote 2004, §§4.1, 4.3]; [Lang 2002, Ch. I, §5].

**Theorem 8.17 (Cauchy's Theorem).** *If $G$ is a finite group and $p$ is a prime dividing $|G|$, then $G$ contains an element of order $p$.*

*Proof (McKay).* Consider $X := \{(g_1, \dots, g_p) \in G^p : g_1 g_2 \cdots g_p = e\}$. Since $g_p = (g_1 \cdots g_{p-1})^{-1}$ is uniquely determined by $(g_1, \dots, g_{p-1})$, $|X| = |G|^{p-1} \equiv 0 \pmod{p}$. Let $\mathbb{Z}/p\mathbb{Z}$ act on $X$ by cyclic shifts $(g_1, g_2, \dots, g_p) \mapsto (g_2, \dots, g_p, g_1)$ (valid since $g_1 \cdots g_p = e \implies g_2 \cdots g_p g_1 = g_1^{-1} e g_1 = e$). Every orbit has size $1$ or $p$. The fixed points are tuples $(g, g, \dots, g)$ with $g^p = e$. Since $|X|$ is divisible by $p$ and $(e, \dots, e)$ is one fixed point, the number of fixed points is a positive multiple of $p$, hence $\ge p$; any fixed point other than $(e, \dots, e)$ yields $g \neq e$ with $g^p = e$, so $|g| = p$. $\square$
*References:* [Dummit–Foote 2004, §3.2, Proposition 9 & §4.3]; [Lang 2002, Ch. I, §6].

**Theorem 8.18 (Sylow Theorems).** *Let $G$ be a finite group of order $|G| = p^\alpha m$, where $p$ is prime, $\alpha \ge 1$, and $p \nmid m$. A subgroup of $G$ of order $p^\alpha$ is called a **Sylow $p$-subgroup** of $G$, and we denote by $\operatorname{Syl}_p(G)$ the set of all Sylow $p$-subgroups and $n_p := |\operatorname{Syl}_p(G)|$. Then:*
1. *(First Sylow Theorem — Existence)* $\operatorname{Syl}_p(G) \neq \emptyset$. *More generally, $G$ possesses subgroups of order $p^k$ for every $0 \le k \le \alpha$.*
2. *(Second Sylow Theorem — Conjugacy)* *If $P \in \operatorname{Syl}_p(G)$ and $Q \le G$ is any $p$-subgroup, then $Q \le gPg^{-1}$ for some $g \in G$. In particular, any two Sylow $p$-subgroups are conjugate in $G$.*
3. *(Third Sylow Theorem — Counting)* $n_p \equiv 1 \pmod{p}$ *and* $n_p = [G : N_G(P)] \mid m$. *In particular, $P \in \operatorname{Syl}_p(G)$ is normal in $G$ if and only if $n_p = 1$.*

*Proof outline.* (1) *Wielandt's proof:* Let $G$ act by left multiplication on the set $\Omega$ of all subsets of $G$ of cardinality $p^\alpha$. By Lucas's theorem / $p$-adic valuation, $|\Omega| = \binom{p^\alpha m}{p^\alpha} \equiv m \not\equiv 0 \pmod{p}$. Hence some orbit $\mathcal{O}_S$ has size not divisible by $p$, so $p^\alpha \mid |G_S|$. Since $G_S s \subseteq S$ for any $s \in S$, $|G_S| \le |S| = p^\alpha$, forcing $|G_S| = p^\alpha$, i.e., $G_S \in \operatorname{Syl}_p(G)$.
(2) Let $Q$ act by left multiplication on $G/P$. Since $|G/P| = m$ is coprime to $p$ and every $Q$-orbit has size a power of $p$, there must exist a fixed point $gP \in G/P$, giving $QgP = gP \implies g^{-1}Qg \le P \implies Q \le gPg^{-1}$.
(3) By (2), conjugation acts transitively on $\operatorname{Syl}_p(G)$, so $n_p = [G : N_G(P)] \mid m$. Restricting the conjugation action to $P \in \operatorname{Syl}_p(G)$, if $Q \in \operatorname{Syl}_p(G)$ is fixed by $P$, then $P, Q \in \operatorname{Syl}_p(N_G(Q))$ with $Q \trianglelefteq N_G(Q)$, so (2) forces $P = Q$. Thus $\{P\}$ is the unique orbit of size $1$, and all other $P$-orbits have size divisible by $p$, yielding $n_p \equiv 1 \pmod{p}$. $\square$
*References:* [Dummit–Foote 2004, §4.5, Theorem 18]; [Lang 2002, Ch. I, §6, Theorems 6.2–6.4].

### 8.5 Products, Abelian Groups, Symmetric Groups, and Composition Series

**Definition 8.19 (Direct and Semidirect Products).** *Let $H, K$ be groups.*
1. *The **direct product** $H \times K$ is the Cartesian product with componentwise operation $(h_1, k_1)(h_2, k_2) := (h_1h_2, k_1k_2)$. Internally, $G \cong H \times K$ iff $H, K \trianglelefteq G$, $H \cap K = \{e\}$, and $HK = G$.*
2. *Given a group homomorphism $\varphi : K \to \operatorname{Aut}(H)$, the **semidirect product** $H \rtimes_\varphi K$ is the set $H \times K$ with multiplication $(h_1, k_1)(h_2, k_2) := (h_1 \varphi(k_1)(h_2),\, k_1k_2)$. Internally, $G \cong H \rtimes K$ iff $H \trianglelefteq G$, $K \le G$, $H \cap K = \{e\}$, and $HK = G$.*
*References:* [Dummit–Foote 2004, §§5.1, 5.4–5.5]; [Lang 2002, Ch. I, §4].

**Theorem 8.20 (Fundamental Theorem of Finitely Generated Abelian Groups).** *Every finitely generated abelian group $A$ is isomorphic to a finite direct product of cyclic groups:*
1. *(Invariant Factor Form)* $A \cong \mathbb{Z}^r \times \mathbb{Z}/n_1\mathbb{Z} \times \mathbb{Z}/n_2\mathbb{Z} \times \dots \times \mathbb{Z}/n_s\mathbb{Z}$, *where $r \in \mathbb{N}$ (the **free rank** or **Betti number**) and integers $n_1, \dots, n_s \ge 2$ satisfy $n_1 \mid n_2 \mid \dots \mid n_s$; the integer $r$ and list $(n_1, \dots, n_s)$ are uniquely determined by $A$.*
2. *(Elementary Divisor Form)* $A \cong \mathbb{Z}^r \times \mathbb{Z}/p_1^{\alpha_1}\mathbb{Z} \times \dots \times \mathbb{Z}/p_t^{\alpha_t}\mathbb{Z}$, *where $p_1^{\alpha_1}, \dots, p_t^{\alpha_t}$ are prime powers, uniquely determined up to reordering.*

*Proof.* This is the special case $R = \mathbb{Z}$ of the Structure Theorem for Finitely Generated Modules over a PID (Theorem 10.6), since abelian groups are precisely $\mathbb{Z}$-modules. $\square$
*References:* [Dummit–Foote 2004, §5.2, Theorem 3 & §12.1]; [Lang 2002, Ch. I, §8].

**Definition 8.21 (Symmetric and Alternating Groups).** *For $n \ge 1$, the **symmetric group** $S_n := \operatorname{Sym}(\{1, \dots, n\})$ has order $n!$. Every permutation $\sigma \in S_n$ factors uniquely (up to order) into disjoint cycles and can be written as a product of transpositions ($2$-cycles). The **sign homomorphism** $\operatorname{sgn} : S_n \to \{\pm 1\}$ sends $\sigma$ to $(-1)^k$ whenever $\sigma$ is a product of $k$ transpositions (well-defined via $\operatorname{sgn}(\sigma) = \prod_{1 \le i < j \le n} \frac{\sigma(j) - \sigma(i)}{j - i}$). Its kernel is the **alternating group** $A_n := \ker(\operatorname{sgn}) \trianglelefteq S_n$, of order $n!/2$ for $n \ge 2$.*
*References:* [Dummit–Foote 2004, §§1.3, 3.5, 4.3]; [Lang 2002, Ch. I, §5].

**Theorem 8.22 (Simplicity of $A_n$ for $n \ge 5$).** *For every integer $n \ge 5$, the alternating group $A_n$ is simple.*

*Proof outline.* First, $A_n$ is generated by $3$-cycles, and for $n \ge 5$ all $3$-cycles are conjugate in $A_n$ (if $\sigma \in S_n$ conjugates one $3$-cycle to another and $\sigma \notin A_n$, multiply $\sigma$ by a transposition on two elements outside the $3$-cycle's support, which exists since $n \ge 5$). Hence it suffices to show any nontrivial normal subgroup $N \trianglelefteq A_n$ contains a $3$-cycle. For $n = 5$, the conjugacy classes of $A_5$ have sizes $1, 12, 12, 15, 20$, and no sum containing $1$ properly divides $60$, so $A_5$ is simple. For $n > 5$, proceed by induction: pick $1 \neq \sigma \in N$ fixing a maximal number of points (or analyze its cycle type) and take commutators with $3$-cycles to produce a nontrivial element in $N$ fixing at least one point $k$, so $N \cap \operatorname{Stab}_{A_n}(k) \trianglelefteq A_{n-1}$ is nontrivial and hence equals $\operatorname{Stab}_{A_n}(k) \cong A_{n-1}$, which contains a $3$-cycle. $\square$
*References:* [Dummit–Foote 2004, §4.6, Theorem 24]; [Lang 2002, Ch. I, §5, Theorem 5.5].

**Definition 8.23 (Composition Series, Solvable Groups, Nilpotent Groups).** *Let $G$ be a group.*
1. *A **subnormal series** is a finite chain $\{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \dots \trianglelefteq G_k = G$; it is a **composition series** if each **composition factor** $G_{i+1}/G_i$ is simple.*
2. *$G$ is **solvable** if it admits a subnormal series whose factors $G_{i+1}/G_i$ are all abelian—equivalently, its **derived series** $G^{(0)} := G$, $G^{(i+1)} := [G^{(i)}, G^{(i)}]$ (where $[A, B] := \langle aba^{-1}b^{-1} : a \in A, b \in B \rangle$) terminates at $\{e\}$.*
3. *$G$ is **nilpotent** if its **lower central series** $\gamma_1(G) := G$, $\gamma_{i+1}(G) := [G, \gamma_i(G)]$ terminates at $\{e\}$ (equivalently, its upper central series reaches $G$). Every finite $p$-group is nilpotent, and every nilpotent group is solvable.*
*References:* [Dummit–Foote 2004, §§3.4, 6.1]; [Lang 2002, Ch. I, §§3, 6].

**Theorem 8.24 (Jordan–Hölder Theorem).** *Every finite nontrivial group $G$ possesses a composition series. Moreover, if $\{e\} = G_0 \trianglelefteq \dots \trianglelefteq G_r = G$ and $\{e\} = H_0 \trianglelefteq \dots \trianglelefteq H_s = G$ are any two composition series of $G$, then $r = s$ and there exists a permutation $\pi \in S_r$ such that $G_i / G_{i-1} \cong H_{\pi(i)} / H_{\pi(i)-1}$ for all $1 \le i \le r$.*

*Proof outline.* Existence follows by strong induction on $|G|$ by choosing a maximal proper normal subgroup $M \trianglelefteq G$ (so $G/M$ is simple by Theorem 8.12(3)). Uniqueness follows from the **Schreier Refinement Theorem** (proved via the Zassenhaus Butterfly Lemma): any two subnormal series admit equivalent refinements; since a composition series cannot be strictly refined without trivial factors, the two composition series are already equivalent. $\square$
*References:* [Dummit–Foote 2004, §3.4, Theorem 22]; [Lang 2002, Ch. I, §3, Theorem 3.7]; [Bourbaki 1989, Ch. I, §4.7].

---

## Chapter 9. Ring Theory

### 9.1 Rings, Ideals, and Isomorphism Theorems

**Definition 9.1 (Ring, Integral Domain, Division Ring, Field).** *A **ring** $(R, +, \cdot)$ is a set $R$ with two binary operations such that:*
1. *$(R, +, 0)$ is an abelian group;*
2. *Multiplication is associative: $(ab)c = a(bc)$ for all $a, b, c \in R$;*
3. *Distributivity holds: $a(b + c) = ab + ac$ and $(a + b)c = ac + bc$ for all $a, b, c \in R$.*

*Unless explicitly noted otherwise, we assume rings are **unital** (possessing a multiplicative identity $1 \in R$ with $1a = a1 = a$). A ring is **commutative** if $ab = ba$ for all $a, b \in R$. For a unital ring $R$ with $1 \neq 0$:*
- *An element $u \in R$ is a **unit** if $\exists v \in R\,(uv = vu = 1)$; the units form a group $R^\times$.*
- *A nonzero element $a \in R$ is a **zero divisor** if $\exists b \in R \setminus \{0\}\,(ab = 0 \lor ba = 0)$.*
- *$R$ is an **integral domain** if it is commutative, $1 \neq 0$, and it has no zero divisors.*
- *$R$ is a **division ring** (or **skew field**) if $R^\times = R \setminus \{0\}$, and a **field** if it is a commutative division ring.*
- *The **characteristic** $\operatorname{char}(R)$ is the nonnegative generator of $\ker(\mathbb{Z} \to R,\, n \mapsto n \cdot 1_R)$; for an integral domain, $\operatorname{char}(R)$ is either $0$ or a prime $p$.*
*References:* [Dummit–Foote 2004, §7.1]; [Lang 2002, Ch. II, §1]; [Bourbaki 1989, Ch. I, §8].

**Definition 9.2 (Subring, Ideal, Quotient Ring, Ring Homomorphism).** *Let $R$ and $S$ be rings.*
1. *A **subring** of $R$ is a subgroup of $(R, +)$ closed under multiplication (and containing $1_R$ in the unital convention).*
2. *A **(two-sided) ideal** $I \trianglelefteq R$ is an additive subgroup of $R$ satisfying $rI \subseteq I$ and $Ir \subseteq I$ for all $r \in R$. The ideal generated by $X \subseteq R$ in a commutative unital ring is $(X) := \{\sum_{i=1}^k r_i x_i : k \in \mathbb{N},\, r_i \in R,\, x_i \in X\}$; an ideal $(a) = Ra$ generated by one element is **principal**.*
3. *For $I \trianglelefteq R$, the **quotient ring** $R/I$ is the additive quotient group with well-defined multiplication $(a + I)(b + I) := ab + I$.*
4. *A **ring homomorphism** $\varphi : R \to S$ satisfies $\varphi(a + b) = \varphi(a) + \varphi(b)$, $\varphi(ab) = \varphi(a)\varphi(b)$ (and $\varphi(1_R) = 1_S$ for unital homomorphisms). Its kernel $\ker(\varphi) = \{r \in R : \varphi(r) = 0\}$ is an ideal of $R$.*
*References:* [Dummit–Foote 2004, §7.3]; [Lang 2002, Ch. II, §§1–2].

**Theorem 9.3 (Isomorphism Theorems for Rings).** *Let $\varphi : R \to S$ be a ring homomorphism, $A$ a subring of $R$, and $I, J \trianglelefteq R$.*
1. *(First)* $R / \ker(\varphi) \cong \operatorname{im}(\varphi)$.
2. *(Second)* $A + I$ *is a subring of $R$, $A \cap I \trianglelefteq A$, and* $(A + I)/I \cong A/(A \cap I)$.
3. *(Third)* *If $I \subseteq J$, then $J/I \trianglelefteq R/I$ and* $(R/I)/(J/I) \cong R/J$.
4. *(Fourth / Correspondence)* *The projection $R \to R/I$ induces an inclusion-preserving bijection between subrings (resp. ideals) of $R$ containing $I$ and subrings (resp. ideals) of $R/I$.*

*Proof.* Identical in structure to Theorems 8.11–8.12, checking compatibility with multiplication at each step. $\square$
*References:* [Dummit–Foote 2004, §7.3, Theorems 7–8]; [Lang 2002, Ch. II, §2].

**Theorem 9.4 (Chinese Remainder Theorem).** *Let $R$ be a commutative ring with unity, and let $I_1, \dots, I_k \trianglelefteq R$ be pairwise **comaximal** ideals, meaning $I_i + I_j = R$ for all $i \neq j$. Then the canonical homomorphism*
$$\Phi : R \longrightarrow R/I_1 \times \dots \times R/I_k, \qquad r \longmapsto (r + I_1, \dots, r + I_k)$$
*is surjective with kernel $\bigcap_{i=1}^k I_i = I_1 I_2 \cdots I_k$, yielding a ring isomorphism*
$$R / (I_1 \cdots I_k) \cong R/I_1 \times \dots \times R/I_k.$$

*Proof.* Induct on $k$. For $k = 2$, $I_1 + I_2 = R$ gives $a_1 \in I_1, a_2 \in I_2$ with $a_1 + a_2 = 1$; then for any $(r_1, r_2) \in R^2$, $r := r_2 a_1 + r_1 a_2$ satisfies $r \equiv r_1 \pmod{I_1}$ and $r \equiv r_2 \pmod{I_2}$, proving surjectivity. Moreover, $I_1 I_2 \subseteq I_1 \cap I_2$, and for $x \in I_1 \cap I_2$, $x = x(a_1 + a_2) = x a_1 + x a_2 \in I_2 I_1 + I_1 I_2 = I_1 I_2$. For the inductive step, $I_1 + I_j = R$ for $j \ge 2$ implies $I_1 + \prod_{j=2}^k I_j = R$. $\square$
*References:* [Dummit–Foote 2004, §7.6, Theorem 17]; [Lang 2002, Ch. II, §2, Theorem 2.1].

### 9.2 Prime Ideals, Maximal Ideals, and Localization

**Definition 9.5 (Prime and Maximal Ideals).** *Let $R$ be a commutative unital ring and $I \subsetneq R$ a proper ideal.*
1. *$I$ is a **prime ideal** if $\forall a, b \in R\,(ab \in I \implies a \in I \lor b \in I)$.*
2. *$I$ is a **maximal ideal** if there is no ideal $J$ with $I \subsetneq J \subsetneq R$.*
*References:* [Dummit–Foote 2004, §7.4]; [Lang 2002, Ch. II, §2].

**Proposition 9.6 (Quotient Characterization of Prime and Maximal Ideals).** *Let $R$ be a commutative ring with $1 \neq 0$ and $I \subsetneq R$ an ideal.*
1. *$I$ is prime if and only if $R/I$ is an integral domain.*
2. *$I$ is maximal if and only if $R/I$ is a field.*
*In particular, every maximal ideal is prime.*

*Proof.* (1) $(a + I)(b + I) = 0 + I \iff ab \in I$, which directly translates to absence of zero divisors in $R/I$. (2) By the Correspondence Theorem (Theorem 9.3(4)), $I$ is maximal iff $R/I$ has exactly two ideals ($\{0\}$ and $R/I$). A nonzero commutative ring $S$ has only trivial ideals iff every nonzero $x \in S$ satisfies $(x) = S$, i.e., $x$ is a unit—precisely the definition of a field. $\square$
*References:* [Dummit–Foote 2004, §7.4, Propositions 12–13]; [Lang 2002, Ch. II, §2].

**Theorem 9.7 (Krull's Theorem).** *In any nonzero ring $R$ with unity, every proper ideal $I \subsetneq R$ is contained in at least one maximal ideal of $R$.*

*Proof.* Let $\mathcal{P}$ be the poset of all proper ideals $J \trianglelefteq R$ containing $I$, ordered by $\subseteq$. Since $I \in \mathcal{P}$, $\mathcal{P} \neq \emptyset$. For any nonempty chain $\mathcal{C} \subseteq \mathcal{P}$, the union $U := \bigcup \mathcal{C}$ is an ideal containing $I$, and $1 \notin U$ because $1 \notin J$ for every $J \in \mathcal{C}$; hence $U \in \mathcal{P}$ is an upper bound of $\mathcal{C}$. By Zorn's Lemma (Theorem 2.15), $\mathcal{P}$ has a maximal element, which is a maximal ideal of $R$ containing $I$. $\square$
*References:* [Dummit–Foote 2004, §7.4, Proposition 11]; [Lang 2002, Ch. II, §2, Theorem 2.2].

**Theorem 9.8 (Localization and Field of Fractions).** *Let $R$ be a commutative unital ring and $S \subseteq R$ a **multiplicatively closed subset** ($1 \in S$ and $s, t \in S \implies st \in S$). Define $(r, s) \sim (r', s') \iff \exists u \in S\,(u(rs' - r's) = 0)$ on $R \times S$. The quotient $S^{-1}R := (R \times S)/{\sim}$ is a commutative unital ring (the **localization** of $R$ at $S$) with canonical homomorphism $\iota : R \to S^{-1}R$, $r \mapsto r/1$, satisfying the universal property that any ring homomorphism $\varphi : R \to T$ with $\varphi(S) \subseteq T^\times$ factors uniquely through $\iota$. When $R$ is an integral domain and $S = R \setminus \{0\}$, $S^{-1}R =: \operatorname{Frac}(R)$ is a field into which $R$ embeds—the **field of fractions** of $R$ (generalizing $\mathbb{Q} = \operatorname{Frac}(\mathbb{Z})$ in Chapter 5).*
*References:* [Dummit–Foote 2004, §§7.5, 15.4]; [Lang 2002, Ch. II, §4].

### 9.3 Polynomial Rings and Unique Factorization Domains

**Definition 9.9 (Polynomial Ring $R[x]$).** *For a commutative unital ring $R$, the **polynomial ring** $R[x]$ consists of all formal sequences $(a_0, a_1, a_2, \dots) \in R^{\mathbb{N}}$ with $a_n = 0$ for all but finitely many $n$, written $\sum_{k=0}^d a_k x^k$, with termwise addition and Cauchy convolution product $(\sum a_i x^i)(\sum b_j x^j) := \sum_k (\sum_{i+j=k} a_i b_j)x^k$. The **degree** of a nonzero $f = \sum_{k=0}^d a_k x^k$ ($a_d \neq 0$) is $\deg(f) := d$ (and $\deg(0) := -\infty$). For any ring homomorphism $\varphi : R \to S$ and element $\alpha \in S$, there is a unique ring homomorphism $\operatorname{ev}_\alpha : R[x] \to S$ extending $\varphi$ with $\operatorname{ev}_\alpha(x) = \alpha$.*
*References:* [Dummit–Foote 2004, §9.1]; [Lang 2002, Ch. IV, §1].

**Theorem 9.10 (Division Algorithm in $R[x]$).** *Let $R$ be a commutative unital ring and $f, g \in R[x]$ with $g$ **monic** (or having a unit leading coefficient, e.g., any nonzero $g$ when $R$ is a field). Then there exist unique $q, r \in R[x]$ such that $f = gq + r$ and $\deg(r) < \deg(g)$. In particular, if $R$ is a field, $\alpha \in R$ is a root of $f$ iff $(x - \alpha) \mid f$, and a nonzero polynomial of degree $d$ over an integral domain has at most $d$ roots.*
*References:* [Dummit–Foote 2004, §9.2]; [Lang 2002, Ch. IV, §1, Theorem 1.1].

**Definition 9.11 (Irreducibles, Primes, ED, PID, UFD).** *Let $R$ be an integral domain, and let $a \in R \setminus (R^\times \cup \{0\})$.*
- *$a$ is **irreducible** if $a = bc \implies (b \in R^\times \lor c \in R^\times)$.*
- *$a$ is **prime** if $(a)$ is a prime ideal, i.e., $a \mid bc \implies (a \mid b \lor a \mid c)$. Every prime element is irreducible.*
- *$R$ is a **Euclidean Domain (ED)** if there exists a norm $N : R \setminus \{0\} \to \mathbb{N}$ such that $\forall a \in R\,\forall b \in R \setminus \{0\}\,\exists q, r \in R\,(a = bq + r \land (r = 0 \lor N(r) < N(b)))$.*
- *$R$ is a **Principal Ideal Domain (PID)** if every ideal of $R$ is principal.*
- *$R$ is a **Unique Factorization Domain (UFD)** if every nonzero non-unit $a \in R$ factors into finitely many irreducibles $a = p_1 \cdots p_k$, uniquely up to ordering and multiplication by units (associates).*
*References:* [Dummit–Foote 2004, §§8.1–8.3]; [Lang 2002, Ch. II, §5].

**Theorem 9.12 (Hierarchy of Factorization Domains).** *For integral domains, the strict inclusions of classes hold:*
$$\text{Field} \implies \text{Euclidean Domain} \implies \text{PID} \implies \text{UFD}.$$
*Moreover, in a UFD an element is irreducible if and only if it is prime; in a PID, every nonzero prime ideal is maximal, and $F[x]$ is a Euclidean domain (hence PID and UFD) for every field $F$.*

*Proof outline.* (ED $\implies$ PID): Given a nonzero ideal $I \trianglelefteq R$, choose $d \in I \setminus \{0\}$ minimizing $N(d)$; Euclidean division forces $I = (d)$. (PID $\implies$ UFD): First, every ascending chain of ideals $(a_1) \subseteq (a_2) \subseteq \dots$ stabilizes because $\bigcup_n (a_n) = (a)$ for some $a \in (a_N)$; this yields existence of irreducible factorizations (if $a$ had no factorization, one builds a strictly ascending chain of principal ideals). Second, if $p$ is irreducible in a PID, then $(p)$ is maximal (hence prime), so every irreducible is prime, which yields uniqueness identically to Theorem 4.9. Strictness is witnessed by $\mathbb{Z}$ (ED, not field), $\mathbb{Z}[\frac{1+\sqrt{-19}}{2}]$ (PID, not ED), $\mathbb{Z}[x]$ (UFD, not PID), and $\mathbb{Z}[\sqrt{-5}]$ (domain, not UFD: $6 = 2\cdot 3 = (1+\sqrt{-5})(1-\sqrt{-5})$). $\square$
*References:* [Dummit–Foote 2004, §§8.1–8.3]; [Lang 2002, Ch. II, §5].

**Theorem 9.13 (Gauss's Lemma and Persistence of UFD to $R[x]$).** *Let $R$ be a UFD with field of fractions $F = \operatorname{Frac}(R)$.*
1. *(Gauss's Lemma)* *If $f \in R[x]$ is reducible in $F[x]$, then $f$ factors in $R[x]$ into two polynomials of the same degrees. Equivalently, a **primitive** polynomial (one whose coefficients have $\gcd = 1$) in $R[x]$ is irreducible in $R[x]$ iff it is irreducible in $F[x]$.*
2. *(Gauss's Theorem)* *If $R$ is a UFD, then $R[x]$ is a UFD (and inductively $R[x_1, \dots, x_n]$ is a UFD).*

*Proof outline.* Define the *content* $c(f) \in R$ (up to units) as the $\gcd$ of the coefficients of $f \in R[x]$. If $g, h \in R[x]$ are primitive, then $gh$ is primitive: otherwise some prime $p \in R$ divides all coefficients of $gh$, so $\bar{g}\bar{h} = 0$ in $(R/(p))[x]$, contradicting that $R/(p)$ is an integral domain. Hence $c(gh) = c(g)c(h)$ up to units, which yields (1) and lifts unique factorization from $F[x]$ and $R$ to $R[x]$. $\square$
*References:* [Dummit–Foote 2004, §9.3, Proposition 5 & Theorem 7]; [Lang 2002, Ch. IV, §2, Theorems 2.1–2.3].

**Theorem 9.14 (Eisenstein's Irreducibility Criterion).** *Let $R$ be an integral domain, $P \trianglelefteq R$ a prime ideal, and $f(x) = a_n x^n + a_{n-1}x^{n-1} + \dots + a_0 \in R[x]$ ($n \ge 1$) such that $a_n \notin P$, $a_i \in P$ for all $0 \le i < n$, and $a_0 \notin P^2$. Then $f(x)$ cannot factor as $f(x) = g(x)h(x)$ in $R[x]$ with $\deg g, \deg h \ge 1$. In particular, if $R$ is a UFD and $f$ is primitive (e.g., monic), then $f$ is irreducible in both $R[x]$ and $\operatorname{Frac}(R)[x]$.*

*Proof.* Suppose $f = gh$ with $\deg g = r \ge 1, \deg h = s \ge 1$. Reducing modulo $P$ in the integral domain $(R/P)[x]$ yields $\bar{a}_n x^n = \bar{g}(x)\bar{h}(x)$ with $\bar{a}_n \neq 0$. Since $R/P$ is a domain, $\bar{g}(x) = \bar{b}_r x^r$ and $\bar{h}(x) = \bar{c}_s x^s$, so the constant terms $b_0, c_0$ of $g, h$ both lie in $P$. Thus $a_0 = b_0 c_0 \in P^2$, a contradiction. $\square$
*References:* [Dummit–Foote 2004, §9.4, Proposition 13]; [Lang 2002, Ch. IV, §3, Theorem 3.1].

### 9.4 Noetherian Rings

**Definition 9.15 (Noetherian Ring).** *A commutative unital ring $R$ is **Noetherian** if it satisfies any of the following three equivalent conditions:*
1. *(Ascending Chain Condition, ACC)* *Every chain of ideals $I_1 \subseteq I_2 \subseteq \dots$ in $R$ stabilizes ($I_N = I_{N+1} = \dots$ for some $N$);*
2. *(Finite Generation)* *Every ideal of $R$ is finitely generated;*
3. *(Maximal Condition)* *Every nonempty family of ideals of $R$ contains a maximal element under $\subseteq$.*
*References:* [Dummit–Foote 2004, §12.1 & §15.1]; [Lang 2002, Ch. X, §1].

**Theorem 9.16 (Hilbert's Basis Theorem).** *If $R$ is a Noetherian ring, then the polynomial ring $R[x]$ is Noetherian. Inductively, for any field $F$ (or Noetherian ring $R$), $F[x_1, \dots, x_n]$ is Noetherian.*

*Proof.* Let $I \trianglelefteq R[x]$ be a nonzero ideal, and let $L \subseteq R$ be the set of leading coefficients of all polynomials in $I$ together with $0$. One checks readily that $L$ is an ideal of $R$. Since $R$ is Noetherian, $L = (a_1, \dots, a_m)$ is finitely generated; choose $f_1, \dots, f_m \in I$ with leading coefficients $a_1, \dots, a_m$, and let $N := \max_i \deg(f_i)$. For each $0 \le d < N$, the ideal $L_d \trianglelefteq R$ of leading coefficients of polynomials in $I$ of degree $\le d$ (plus $0$) is also finitely generated, giving finitely many polynomials $g_{d,1}, \dots, g_{d,k_d} \in I$ of degree $d$. Let $I' \subseteq I$ be the ideal generated by all $f_i$ and $g_{d,j}$. If $I' \subsetneq I$, let $h \in I \setminus I'$ have minimal degree $e$. If $e \ge N$, write its leading coefficient as $\sum r_i a_i$ and subtract $\sum r_i x^{e - \deg(f_i)} f_i \in I'$ to obtain an element of $I \setminus I'$ of strictly smaller degree; if $e < N$, subtract an $R$-linear combination of $g_{e,j}$ similarly. Both cases contradict minimality of $\deg(h)$, so $I = I'$ is finitely generated. $\square$
*References:* [Dummit–Foote 2004, §9.6, Theorem 21]; [Lang 2002, Ch. IV, §4, Theorem 4.1].

---

## Chapter 10. Modules and Linear Algebra

### 10.1 Modules, Exact Sequences, and Tensor Products

**Definition 10.1 ($R$-Module, Submodule, Homomorphism).** *Let $R$ be a unital ring. A **(left) $R$-module** is an abelian group $(M, +)$ together with a scalar multiplication $R \times M \to M$, $(r, m) \mapsto rm$, such that for all $r, s \in R$ and $m, n \in M$: $r(m+n) = rm+rn$, $(r+s)m = rm+sm$, $(rs)m = r(sm)$, and $1_R m = m$. A **submodule** $N \le M$ is an additive subgroup closed under scalar multiplication; the **quotient module** $M/N$ carries scalar multiplication $r(m+N) := rm + N$. An **$R$-module homomorphism** (or **$R$-linear map**) $\varphi : M \to M'$ satisfies $\varphi(rm + sn) = r\varphi(m) + s\varphi(n)$.*
*References:* [Dummit–Foote 2004, §§10.1–10.2]; [Lang 2002, Ch. III, §§1–2]; [Bourbaki 1989, Ch. II, §1].

When $R = \mathbb{Z}$, $R$-modules are precisely abelian groups; when $R = F$ is a field, $F$-modules are **vector spaces**; when $R = F[x]$, an $F[x]$-module is precisely an $F$-vector space $V$ equipped with a linear operator $T : V \to V$ via $x \cdot v := T(v)$.

**Theorem 10.2 (Isomorphism Theorems and Direct Sums for Modules).** *The First, Second, Third, and Fourth Isomorphism Theorems hold verbatim for $R$-modules (replacing subgroups/ideals by submodules). For an indexed family $\{M_i\}_{i \in I}$ of $R$-modules, the **direct product** $\prod_{i \in I} M_i$ and **direct sum** $\bigoplus_{i \in I} M_i := \{(m_i) \in \prod_i M_i : m_i = 0 \text{ for almost all } i\}$ are $R$-modules characterized by their respective universal properties (products receive unique maps from compatible families; direct sums emit unique maps to compatible families).*
*References:* [Dummit–Foote 2004, §§10.2–10.3]; [Lang 2002, Ch. III, §§2, 4].

**Definition 10.3 (Free Modules and Exact Sequences).** *An $R$-module $F$ is **free** on a subset $B \subseteq F$ (a **basis**) if every $x \in F$ has a unique expression as a finite $R$-linear combination $x = \sum_{b \in B} r_b b$; equivalently, $F \cong \bigoplus_{b \in B} R$, satisfying the universal property that every set map $B \to M$ extends uniquely to an $R$-module homomorphism $F \to M$. A sequence of $R$-modules and homomorphisms $\cdots \to A \xrightarrow{f} B \xrightarrow{g} C \to \cdots$ is **exact** at $B$ if $\operatorname{im}(f) = \ker(g)$. A **short exact sequence** is an exact sequence $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ (meaning $f$ is injective, $g$ is surjective, and $\operatorname{im}(f) = \ker(g)$).*
*References:* [Dummit–Foote 2004, §§10.3, 10.5]; [Lang 2002, Ch. III, §§1, 4].

**Proposition 10.4 (Splitting Lemma).** *For a short exact sequence $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ of $R$-modules, the following are equivalent:*
1. *There exists a retraction $r : B \to A$ with $r \circ f = \operatorname{id}_A$;*
2. *There exists a section $s : C \to B$ with $g \circ s = \operatorname{id}_C$;*
3. *There is an isomorphism $B \cong A \oplus C$ intertwining $f$ with $a \mapsto (a, 0)$ and $g$ with $(a, c) \mapsto c$.*
*References:* [Dummit–Foote 2004, §10.5]; [Lang 2002, Ch. III, §3].

**Definition 10.5 (Tensor Product of Modules).** *Let $R$ be a commutative unital ring and $M, N$ be $R$-modules. The **tensor product** $M \otimes_R N$ is the $R$-module constructed as the quotient of the free $R$-module on $M \times N$ by the submodule generated by all bilinearity relations $(m_1+m_2, n) - (m_1, n) - (m_2, n)$, $(m, n_1+n_2) - (m, n_1) - (m, n_2)$, $(rm, n) - r(m, n)$, and $(m, rn) - r(m, n)$, writing $m \otimes n$ for the coset of $(m, n)$. It satisfies the **universal property**: for every $R$-bilinear map $\beta : M \times N \to P$ into an $R$-module $P$, there exists a unique $R$-linear map $\tilde{\beta} : M \otimes_R N \to P$ with $\tilde{\beta}(m \otimes n) = \beta(m, n)$.*
*References:* [Dummit–Foote 2004, §10.4, Theorem 10]; [Lang 2002, Ch. XVI, §1]; [Bourbaki 1989, Ch. II, §3].

### 10.2 Finitely Generated Modules over a PID

**Theorem 10.6 (Structure Theorem for Finitely Generated Modules over a PID).** *Let $R$ be a PID and $M$ a finitely generated $R$-module.*
1. *(Invariant Factor Form)* *There exist a unique integer $r \ge 0$ (the **free rank** of $M$) and nonzero non-unit elements $a_1, \dots, a_m \in R$, unique up to associates, satisfying $a_1 \mid a_2 \mid \dots \mid a_m$, such that*
   $$M \cong R^r \oplus R/(a_1) \oplus R/(a_2) \oplus \dots \oplus R/(a_m).$$
2. *(Elementary Divisor Form)* *Equivalently, $M$ decomposes uniquely (up to ordering and associates) as*
   $$M \cong R^r \oplus R/(p_1^{\alpha_1}) \oplus \dots \oplus R/(p_t^{\alpha_t}),$$
   *where each $p_i \in R$ is prime (irreducible) and $\alpha_i \ge 1$.*

*Proof outline.* Since $M$ is finitely generated, there is a surjection $R^n \twoheadrightarrow M$ with kernel $K \le R^n$. Over a PID, any submodule $K$ of a free module $R^n$ is free of rank $k \le n$, and by the **Aligned Basis Theorem** (equivalently, **Smith Normal Form** of a presentation matrix via elementary row/column operations and the Euclidean/PID ideal algorithm), there exist a basis $y_1, \dots, y_n$ of $R^n$ and nonzero $d_1 \mid d_2 \mid \dots \mid d_k$ in $R$ such that $d_1 y_1, \dots, d_k y_k$ is a basis of $K$. Thus $M \cong R^n / K \cong R/(d_1) \oplus \dots \oplus R/(d_k) \oplus R^{n-k}$; discarding unit factors $d_i \in R^\times$ yields (1). Applying the Chinese Remainder Theorem (Theorem 9.4) to the prime factorizations of each $a_j$ gives (2). Uniqueness follows by analyzing the torsion submodule $T(M)$, the $p$-primary components, and the $R/(p)$-vector space dimensions of $p^j M / p^{j+1} M$. $\square$
*References:* [Dummit–Foote 2004, §12.1, Theorems 5–6]; [Lang 2002, Ch. III, §7, Theorem 7.3].

### 10.3 Vector Spaces, Dimension, and Linear Transformations

**Definition 10.7 (Vector Space, Linear Independence, Basis, Dimension).** *Let $V$ be a vector space over a field $F$. A subset $S \subseteq V$ is **linearly independent** if every finite linear combination $\sum_{i=1}^k c_i v_i = 0$ ($c_i \in F$, distinct $v_i \in S$) forces $c_1 = \dots = c_k = 0$. The **span** $\operatorname{span}_F(S)$ is the set of all finite $F$-linear combinations of elements of $S$. A **(Hamel) basis** of $V$ is a linearly independent spanning set.*
*References:* [Hoffman–Kunze 1971, Ch. 2]; [Axler 2015, Ch. 2]; [Dummit–Foote 2004, §11.1].

**Theorem 10.8 (Existence of Bases and Invariance of Dimension).** *Every vector space $V$ over a field $F$ admits a basis (assuming $\mathsf{AC}$ / Zorn's Lemma). More precisely, every linearly independent subset $I \subseteq V$ can be extended to a basis contained in any spanning set $S \supseteq I$. Moreover, any two bases of $V$ have the same cardinality, called the **dimension** $\dim_F(V)$.*

*Proof outline.* Apply Zorn's Lemma (Theorem 2.15) to the poset of linearly independent subsets $B$ with $I \subseteq B \subseteq S$ ordered by $\subseteq$: a maximal such set necessarily spans $S$ and hence $V$. For finite-dimensional spaces, the **Steinitz Exchange Lemma** shows that if $S$ spans $V$ with $|S| = n$ and $I$ is linearly independent, then $|I| \le n$, yielding invariance of dimension. For infinite bases $B_1, B_2$, each $b \in B_1$ uses a finite subset $S_b \subseteq B_2$, and $\bigcup_{b \in B_1} S_b = B_2$, giving $|B_2| \le |B_1| \cdot \aleph_0 = |B_1|$ and symmetrically $|B_1| \le |B_2|$. $\square$
*References:* [Lang 2002, Ch. III, §5]; [Hoffman–Kunze 1971, Ch. 2, §2.3]; [Dummit–Foote 2004, §11.1].

**Theorem 10.9 (Rank–Nullity Theorem).** *Let $T : V \to W$ be a linear transformation between $F$-vector spaces with $\dim_F(V) < \infty$. Then*
$$\dim_F(V) = \dim_F(\ker T) + \dim_F(\operatorname{im} T).$$

*Proof.* Let $\{u_1, \dots, u_k\}$ be a basis of $\ker T$, and extend it to a basis $\{u_1, \dots, u_k, v_1, \dots, v_r\}$ of $V$. One immediately verifies that $\{T(v_1), \dots, T(v_r)\}$ is a basis of $\operatorname{im} T$, whence $\dim V = k + r = \dim(\ker T) + \dim(\operatorname{im} T)$. (More generally, by the First Isomorphism Theorem, $V/\ker T \cong \operatorname{im} T$.) $\square$
*References:* [Hoffman–Kunze 1971, Ch. 3, Theorem 2]; [Axler 2015, Ch. 3, Theorem 3.22]; [Dummit–Foote 2004, §11.1].

**Definition 10.10 (Dual Space and Inner Product Space).** *For an $F$-vector space $V$, its **dual space** is $V^* := \operatorname{Hom}_F(V, F)$; when $\dim V < \infty$, $\dim V^* = \dim V$ and the evaluation map $V \to V^{**}$, $v \mapsto (\varphi \mapsto \varphi(v))$, is a canonical isomorphism. Over $F \in \{\mathbb{R}, \mathbb{C}\}$, an **inner product** on $V$ is a map $\langle \cdot, \cdot \rangle : V \times V \to F$ that is linear in the first argument, conjugate-symmetric ($\langle y, x \rangle = \overline{\langle x, y \rangle}$), and positive-definite ($\langle x, x \rangle > 0$ for $x \neq 0$), inducing the norm $\|x\| := \sqrt{\langle x, x \rangle}$.*
*References:* [Hoffman–Kunze 1971, Ch. 3, §3.5 & Ch. 8]; [Axler 2015, Ch. 3 & Ch. 6].

**Theorem 10.11 (Gram–Schmidt Orthonormalization and Finite-Dimensional Riesz Representation).** *Let $V$ be a finite-dimensional inner product space over $\mathbb{R}$ or $\mathbb{C}$.*
1. *(Gram–Schmidt)* *Every linearly independent tuple $(v_1, \dots, v_k)$ in $V$ can be transformed inductively into an orthonormal tuple $(e_1, \dots, e_k)$ with $\operatorname{span}(e_1, \dots, e_j) = \operatorname{span}(v_1, \dots, v_j)$ for all $1 \le j \le k$. In particular, $V$ admits an orthonormal basis.*
2. *(Riesz Representation)* *For every linear functional $\varphi \in V^*$, there exists a unique $w \in V$ such that $\varphi(v) = \langle v, w \rangle$ for all $v \in V$. Consequently, every linear operator $T : V \to V$ has a unique **adjoint** $T^* : V \to V$ satisfying $\langle Tv, w \rangle = \langle v, T^*w \rangle$.*
*References:* [Hoffman–Kunze 1971, Ch. 8, §§8.2–8.3]; [Axler 2015, Ch. 6, Theorems 6.31 & 6.42].

### 10.4 Canonical Forms and Spectral Theory

**Definition 10.12 (Characteristic and Minimal Polynomials, Eigenvalues).** *Let $T : V \to V$ be a linear operator on a finite-dimensional $F$-vector space $V$ ($\dim V = n$) with matrix $A$ in some basis. Its **characteristic polynomial** is $p_T(x) := \det(xI - A) \in F[x]$ (independent of the basis). Its **minimal polynomial** $m_T(x) \in F[x]$ is the unique monic generator of the annihilator ideal $\{f \in F[x] : f(T) = 0\}$. A scalar $\lambda \in F$ is an **eigenvalue** of $T$ if $\ker(T - \lambda I) \neq \{0\}$—equivalently, $p_T(\lambda) = 0$.*
*References:* [Hoffman–Kunze 1971, Ch. 6 & Ch. 7]; [Dummit–Foote 2004, §12.2]; [Axler 2015, Ch. 5].

**Theorem 10.13 (Cayley–Hamilton Theorem).** *Every linear operator $T$ on a finite-dimensional vector space $V$ satisfies its own characteristic equation: $p_T(T) = 0$. Consequently, $m_T(x) \mid p_T(x)$, and $m_T$ and $p_T$ share the same irreducible factors (and eigenvalues in any extension field).*

*Proof.* Endow $V$ with the $F[x]$-module structure $x \cdot v := T(v)$. Since $V$ is finite-dimensional over $F$, it is a finitely generated torsion $F[x]$-module. By Theorem 10.6, $V \cong F[x]/(a_1) \oplus \dots \oplus F[x]/(a_m)$ with monic $a_1 \mid \dots \mid a_m$. In a basis adapted to the companion matrices of each summand $F[x]/(a_i)$, one directly checks $p_T(x) = a_1(x) \cdots a_m(x)$, while the annihilator of $V$ is generated by $m_T(x) = a_m(x)$. Clearly $m_T \mid p_T$ (giving $p_T(T) = 0$) and $p_T \mid m_T^m$, so $m_T$ and $p_T$ have identical irreducible factors. $\square$
*References:* [Dummit–Foote 2004, §12.2]; [Hoffman–Kunze 1971, Ch. 6, §6.4]; [Lang 2002, Ch. XIV, §3].

**Theorem 10.14 (Rational Canonical Form and Jordan Canonical Form).** *Let $T : V \to V$ be a linear operator on a finite-dimensional $F$-vector space $V$, viewed as a torsion $F[x]$-module via $x \cdot v := T(v)$.*
1. *(Rational Canonical Form)* *By Theorem 10.6(1), $V \cong \bigoplus_{i=1}^m F[x]/(a_i)$ with unique monic invariant factors $a_1 \mid \dots \mid a_m$. In the corresponding basis, $T$ is represented by the block-diagonal matrix of **companion matrices** $\operatorname{diag}(C(a_1), \dots, C(a_m))$. Two matrices $A, B \in M_n(F)$ are similar over $F$ iff they have the same invariant factors.*
2. *(Jordan Canonical Form)* *If $p_T(x)$ splits completely into linear factors over $F$ (in particular, whenever $F$ is algebraically closed, such as $F = \mathbb{C}$), then Theorem 10.6(2) gives $V \cong \bigoplus_{j=1}^t F[x]/((x - \lambda_j)^{k_j})$, and $T$ is represented in a suitable basis by a block-diagonal matrix of **Jordan blocks** $J_{k_j}(\lambda_j)$ (with $\lambda_j$ on the diagonal and $1$'s on the superdiagonal), unique up to permutation of the blocks.*
*References:* [Dummit–Foote 2004, §§12.2–12.3]; [Hoffman–Kunze 1971, Ch. 7]; [Lang 2002, Ch. XIV, §2].

**Theorem 10.15 (Finite-Dimensional Spectral Theorem).** *Let $V$ be a finite-dimensional inner product space and $T : V \to V$ a linear operator.*
1. *(Complex Spectral Theorem)* *Over $\mathbb{C}$, $V$ admits an orthonormal basis of eigenvectors of $T$ if and only if $T$ is **normal** ($T^*T = TT^*$). In particular, every **self-adjoint** ($T^* = T$, having real eigenvalues) and every **unitary** ($T^*T = I$, having eigenvalues on $S^1$) operator is unitarily diagonalizable.*
2. *(Real Spectral Theorem)* *Over $\mathbb{R}$, $V$ admits an orthonormal basis of eigenvectors of $T$ if and only if $T$ is **self-adjoint** (symmetric, $T^* = T$).*

*Proof outline.* Over $\mathbb{C}$, by the Fundamental Theorem of Algebra (Theorem 7.7), $T$ has an eigenvalue $\lambda$ with unit eigenvector $e_1$. Normality implies $T^* e_1 = \bar{\lambda} e_1$ (since $\|(T - \lambda I)^* e_1\| = \|(T - \lambda I) e_1\| = 0$), so $e_1^\perp$ is both $T$- and $T^*$-invariant; induction on $\dim V$ finishes (1). Over $\mathbb{R}$, a symmetric matrix viewed over $\mathbb{C}$ has all real eigenvalues (since $\lambda \|v\|^2 = \langle Tv, v \rangle = \langle v, Tv \rangle = \bar{\lambda}\|v\|^2$), hence a real eigenvector, and $e_1^\perp$ is again $T$-invariant. $\square$
*References:* [Axler 2015, Ch. 7, Theorems 7.24 & 7.29]; [Hoffman–Kunze 1971, Ch. 8, §8.5]; [Lang 2002, Ch. XV, §6].

---

## Chapter 11. Field Theory and Galois Theory

### 11.1 Field Extensions, Degree, and Algebraic Elements

**Definition 11.1 (Field Extension and Degree).** *A **field extension** $E/F$ consists of fields $F \subseteq E$ (or an embedding $F \hookrightarrow E$). Viewing $E$ as an $F$-vector space, its **degree** is $[E : F] := \dim_F(E)$; the extension is **finite** if $[E : F] < \infty$. For $S \subseteq E$, $F(S)$ denotes the smallest subfield of $E$ containing $F \cup S$. An extension of the form $F(\alpha)$ is called **simple**.*
*References:* [Dummit–Foote 2004, §13.1]; [Lang 2002, Ch. V, §1].

**Theorem 11.2 (Tower Law).** *For a tower of field extensions $F \subseteq K \subseteq E$,*
$$[E : F] = [E : K] \cdot [K : F]$$
*(valid both as integers when finite and as cardinalities in general).*

*Proof.* If $\{u_i\}_{i \in I}$ is an $F$-basis of $K$ and $\{v_j\}_{j \in J}$ is a $K$-basis of $E$, one directly verifies that $\{u_i v_j\}_{(i, j) \in I \times J}$ is an $F$-basis of $E$. $\square$
*References:* [Dummit–Foote 2004, §13.2, Theorem 14]; [Lang 2002, Ch. V, §1, Proposition 1.2].

**Definition 11.3 (Algebraic Elements and Minimal Polynomials).** *Let $E/F$ be a field extension and $\alpha \in E$. Then $\alpha$ is **algebraic** over $F$ if there exists a nonzero polynomial $f \in F[x]$ with $f(\alpha) = 0$, and **transcendental** otherwise. If $\alpha$ is algebraic over $F$, the **minimal polynomial** $m_{\alpha, F}(x) \in F[x]$ is the unique monic generator of $\ker(\operatorname{ev}_\alpha : F[x] \to E)$ (which is automatically irreducible over $F$). An extension $E/F$ is **algebraic** if every element of $E$ is algebraic over $F$.*
*References:* [Dummit–Foote 2004, §13.2]; [Lang 2002, Ch. V, §1].

**Proposition 11.4 (Structure of Simple Algebraic Extensions).** *If $\alpha \in E$ is algebraic over $F$ with minimal polynomial $m(x)$ of degree $n$, then the evaluation map induces an $F$-algebra isomorphism*
$$F[x]/(m(x)) \cong F[\alpha] = F(\alpha),$$
*so $[F(\alpha) : F] = n$ with $F$-basis $\{1, \alpha, \dots, \alpha^{n-1}\}$. Every finite extension is algebraic, and a composite/tower of algebraic extensions is algebraic.*

*Proof.* Since $m(x)$ is irreducible in the PID $F[x]$, $(m(x))$ is maximal, so $F[x]/(m(x)) \cong F[\alpha]$ is a field (Proposition 9.6), forcing $F[\alpha] = F(\alpha)$. Every finite extension $E/F$ of degree $n$ is algebraic because $\{1, \alpha, \dots, \alpha^n\}$ is $F$-linearly dependent for any $\alpha \in E$. $\square$
*References:* [Dummit–Foote 2004, §13.2, Theorems 8, 11, 15, 17]; [Lang 2002, Ch. V, §1].

### 11.2 Splitting Fields and Algebraic Closures

**Theorem 11.5 (Kronecker's Theorem).** *For any field $F$ and any non-constant polynomial $f(x) \in F[x]$, there exists a finite field extension $E/F$ in which $f(x)$ has a root.*

*Proof.* Let $p(x) \in F[x]$ be an irreducible factor of $f(x)$, and set $E := F[x]/(p(x))$. By Proposition 9.6, $E$ is a field containing $F$ (via constant polynomials), and the coset $\bar{x} = x + (p(x)) \in E$ satisfies $p(\bar{x}) = 0$, hence $f(\bar{x}) = 0$. $\square$
*References:* [Dummit–Foote 2004, §13.1, Theorem 3]; [Lang 2002, Ch. V, §2].

**Definition 11.6 (Splitting Field).** *Let $f(x) \in F[x]$ be non-constant. An extension $E/F$ is a **splitting field** for $f$ over $F$ if $f$ factors completely into linear factors $f(x) = c \prod_{i=1}^n (x - \alpha_i)$ in $E[x]$ and $E = F(\alpha_1, \dots, \alpha_n)$.*
*References:* [Dummit–Foote 2004, §13.4]; [Lang 2002, Ch. V, §3].

**Theorem 11.7 (Existence and Uniqueness of Splitting Fields).** *Every non-constant polynomial $f \in F[x]$ has a splitting field $E/F$ of degree $[E : F] \le (\deg f)!$. Moreover, splitting fields are unique up to isomorphism: if $\sigma : F \xrightarrow{\sim} F'$ is a field isomorphism and $E$ (resp. $E'$) is a splitting field of $f \in F[x]$ (resp. $\sigma(f) \in F'[x]$), then $\sigma$ extends to a field isomorphism $\tilde{\sigma} : E \xrightarrow{\sim} E'$.*

*Proof outline.* Existence follows by induction on $\deg f$ via Theorem 11.5. For uniqueness, induct on $[E : F]$: pick an irreducible factor $p \mid f$ with $\deg p \ge 2$, a root $\alpha \in E$ of $p$, and a root $\alpha' \in E'$ of $\sigma(p)$; then $\sigma$ extends to $F(\alpha) \cong F[x]/(p) \xrightarrow{\sim} F'[x]/(\sigma(p)) \cong F'(\alpha')$ sending $\alpha \mapsto \alpha'$, and $E, E'$ are splitting fields of $f$ over $F(\alpha), F'(\alpha')$ of strictly smaller degree. $\square$
*References:* [Dummit–Foote 2004, §13.4, Theorems 25 & 27]; [Lang 2002, Ch. V, §3, Theorems 3.1 & 3.4].

**Definition 11.8 (Algebraically Closed Field and Algebraic Closure).** *A field $K$ is **algebraically closed** if every non-constant polynomial in $K[x]$ has a root in $K$ (equivalently, splits into linear factors over $K$). An **algebraic closure** $\overline{F}$ of $F$ is an algebraic extension of $F$ that is algebraically closed.*
*References:* [Dummit–Foote 2004, §13.4]; [Lang 2002, Ch. V, §2].

**Theorem 11.9 (Steinitz's Theorem).** *Every field $F$ possesses an algebraic closure $\overline{F}$, which is unique up to $F$-isomorphism.*

*Proof outline (Artin).* Introduce an indeterminate $x_f$ for every non-constant monic polynomial $f \in F[x]$ and form the polynomial ring $R = F[\{x_f\}]$. The ideal $I = (\{f(x_f)\}) \trianglelefteq R$ is proper (if $1 = \sum_{i=1}^k g_i f_i(x_{f_i})$, evaluate in a common splitting field of $f_1 \cdots f_k$, giving $1 = 0$). By Krull's Theorem (Theorem 9.7), $I$ lies in a maximal ideal $M$, so $F_1 := R/M$ is an extension of $F$ in which every polynomial in $F[x]$ has a root. Iterating $F = F_0 \subseteq F_1 \subseteq F_2 \subseteq \dots$ and setting $K := \bigcup_{n=0}^{\infty} F_n$ yields an algebraically closed extension; the subfield $\overline{F}$ of elements of $K$ algebraic over $F$ is an algebraic closure of $F$. Uniqueness follows from Zorn's Lemma applied to partial $F$-embeddings between two algebraic closures. $\square$
*References:* [Lang 2002, Ch. V, §2, Theorems 2.5 & 2.8]; [Dummit–Foote 2004, §13.4, Proposition 30].

### 11.3 Separability, Normality, Primitive Elements, and Finite Fields

**Definition 11.10 (Separability and Perfect Fields).** *A polynomial $f \in F[x]$ is **separable** if it has no repeated roots in an algebraic closure $\overline{F}$—equivalently, $\gcd(f, f') = 1$ in $F[x]$ where $f'$ is the formal derivative. An algebraic element $\alpha$ over $F$ is **separable** if $m_{\alpha, F}$ is separable, and an algebraic extension $E/F$ is **separable** if every $\alpha \in E$ is separable over $F$. A field $F$ is **perfect** if every algebraic extension of $F$ is separable (every field of characteristic $0$ and every finite field is perfect; in characteristic $p > 0$, $F$ is perfect iff $F^p = F$).*
*References:* [Dummit–Foote 2004, §13.5]; [Lang 2002, Ch. V, §§4, 6].

**Definition 11.11 (Normal Extension).** *An algebraic extension $E/F$ is **normal** if every irreducible polynomial in $F[x]$ having at least one root in $E$ splits completely into linear factors over $E$. A finite extension $E/F$ is normal if and only if $E$ is the splitting field over $F$ of some polynomial $f \in F[x]$.*
*References:* [Lang 2002, Ch. V, §3, Theorem 3.3]; [Dummit–Foote 2004, §14.9].

**Theorem 11.12 (Primitive Element Theorem).** *Every finite separable field extension $E/F$ is simple: there exists $\gamma \in E$ (a **primitive element**) such that $E = F(\gamma)$. More generally, a finite extension $E/F$ is simple if and only if there are only finitely many intermediate fields $F \subseteq K \subseteq E$.*

*Proof outline.* If $F$ is finite, $E^\times$ is cyclic (Theorem 11.13 below), so any generator of $E^\times$ is a primitive element. If $F$ is infinite, by induction it suffices to show $F(\alpha, \beta) = F(\gamma)$ for separable $\alpha, \beta$. Let $\alpha = \alpha_1, \dots, \alpha_r$ and $\beta = \beta_1, \dots, \beta_s$ be the distinct roots of $m_{\alpha, F}$ and $m_{\beta, F}$ in $\overline{F}$. Since $F$ is infinite, choose $c \in F$ avoiding the finitely many slopes $(\alpha_i - \alpha_1)/(\beta_1 - \beta_j)$ ($j \ge 2$), and set $\gamma := \alpha + c\beta$. Then $m_{\alpha, F}(\gamma - cx)$ and $m_{\beta, F}(x)$ share $\beta$ as their unique common root in $\overline{F}$, so their $\gcd$ in $F(\gamma)[x]$ is $x - \beta$; hence $\beta \in F(\gamma)$ and $\alpha = \gamma - c\beta \in F(\gamma)$. $\square$
*References:* [Dummit–Foote 2004, §14.4, Theorem 25]; [Lang 2002, Ch. V, §4, Theorem 4.6].

**Theorem 11.13 (Classification of Finite Fields).**
1. *The cardinality of any finite field $F$ is a prime power $p^n$ ($p = \operatorname{char}(F)$, $n = [F : \mathbb{F}_p] \ge 1$).*
2. *For every prime $p$ and integer $n \ge 1$, there exists a finite field $\mathbb{F}_{p^n}$ of order $p^n$, unique up to isomorphism, realized as the splitting field of $x^{p^n} - x$ over $\mathbb{F}_p$.*
3. *The multiplicative group $\mathbb{F}_{p^n}^\times$ is cyclic of order $p^n - 1$.*
4. *The subfields of $\mathbb{F}_{p^n}$ are in bijection with the positive divisors $d \mid n$ (each $\mathbb{F}_{p^d}$ unique), and $\operatorname{Aut}(\mathbb{F}_{p^n} / \mathbb{F}_p)$ is cyclic of order $n$ generated by the **Frobenius automorphism** $\operatorname{Frob}_p(x) := x^p$.*

*Proof outline.* (1) $F$ is a finite-dimensional vector space over its prime subfield $\mathbb{F}_p \cong \mathbb{Z}/p\mathbb{Z}$. (2) The derivative of $f(x) = x^{p^n} - x$ is $-1$, so $f$ has $p^n$ distinct roots in its splitting field, and by Freshman's Dream $(a + b)^p = a^p + b^p$ the roots form a subfield of order $p^n$; conversely, Lagrange's Theorem on $F^\times$ implies every element of a field of order $p^n$ satisfies $x^{p^n} - x = 0$. (3) Any finite subgroup $G$ of the multiplicative group of a field is cyclic, since for each $d \mid |G|$ the polynomial $x^d - 1$ has at most $d$ roots, forcing the invariant factors of $G$ to reduce to a single cyclic factor. (4) Direct verification via the cyclic order of $\operatorname{Frob}_p$. $\square$
*References:* [Dummit–Foote 2004, §13.5 & §14.3]; [Lang 2002, Ch. V, §5, Theorem 5.1].

### 11.4 Galois Theory and Solvability by Radicals

**Definition 11.14 (Automorphism Group, Fixed Field, Galois Extension).** *For a field extension $E/F$, $\operatorname{Aut}(E/F)$ is the group of field automorphisms of $E$ fixing $F$ pointwise. For $H \le \operatorname{Aut}(E)$, the **fixed field** is $E^H := \{x \in E : \forall \sigma \in H\,(\sigma(x) = x)\}$. A finite extension $E/F$ is **Galois** if $|\operatorname{Aut}(E/F)| = [E : F]$—equivalently, $E/F$ is both normal and separable, or $E^{\operatorname{Aut}(E/F)} = F$. In this case we write $\operatorname{Gal}(E/F) := \operatorname{Aut}(E/F)$, the **Galois group** of $E/F$.*
*References:* [Dummit–Foote 2004, §14.1]; [Lang 2002, Ch. VI, §1].

**Lemma 11.15 (Dedekind's Lemma and Artin's Lemma).**
1. *(Dedekind's Lemma)* *Distinct field homomorphisms $\sigma_1, \dots, \sigma_n : K \to L$ (more generally, group homomorphisms $G \to L^\times$) are linearly independent over $L$.*
2. *(Artin's Lemma)* *If $H \le \operatorname{Aut}(E)$ is a finite group of automorphisms of a field $E$, then $E / E^H$ is a finite Galois extension with $[E : E^H] = |H|$ and $\operatorname{Gal}(E / E^H) = H$.*

*Proof outline.* (1) Suppose a minimal nontrivial dependence $\sum_{i=1}^r c_i \sigma_i = 0$ exists ($r \ge 2$); choose $x \in K$ with $\sigma_1(x) \neq \sigma_2(x)$, substitute $xy$ and subtract $\sigma_1(x)\sum c_i \sigma_i(y)$ to obtain a shorter nontrivial dependence, a contradiction. (2) Suppose $|H| = n$ and pick $n + 1$ elements $u_1, \dots, u_{n+1} \in E$; a minimal nontrivial solution $(c_1, \dots, c_{n+1}) \in E^{n+1}$ to the homogeneous system $\sum_j \sigma_i(u_j) c_j = 0$ ($\sigma_i \in H$) is forced to lie in $E^H$ by applying any $\tau \in H$ and subtracting, proving $[E : E^H] \le |H|$. Conversely, $|H| \le |\operatorname{Aut}(E/E^H)| \le [E : E^H]$ (using extension counts of embeddings), forcing equality throughout. $\square$
*References:* [Dummit–Foote 2004, §14.2]; [Lang 2002, Ch. VI, §§1, 4].

**Theorem 11.16 (Fundamental Theorem of Galois Theory).** *Let $E/F$ be a finite Galois extension with Galois group $G := \operatorname{Gal}(E/F)$. There is an inclusion-reversing bijection between the lattice of intermediate fields $F \subseteq K \subseteq E$ and the lattice of subgroups $H \le G$, given by*
$$K \longmapsto \operatorname{Gal}(E/K) \qquad \text{and} \qquad H \longmapsto E^H.$$
*Moreover, under this Galois correspondence:*
1. *$[E : K] = |\operatorname{Gal}(E/K)|$ and $[K : F] = [G : \operatorname{Gal}(E/K)]$.*
2. *$K/F$ is a normal (hence Galois) extension if and only if $H := \operatorname{Gal}(E/K) \trianglelefteq G$, in which case restriction $\sigma \mapsto \sigma|_K$ induces a canonical isomorphism*
   $$\operatorname{Gal}(K/F) \cong G / H = \operatorname{Gal}(E/F) / \operatorname{Gal}(E/K).$$
3. *For conjugate subgroups $gHg^{-1}$ ($g \in G$), $E^{gHg^{-1}} = g(E^H)$.*

*Proof outline.* If $E/F$ is Galois, then $E/K$ is also Galois for any intermediate field $K$, so $E^{\operatorname{Gal}(E/K)} = K$. Conversely, for any $H \le G$, Artin's Lemma (Lemma 11.15(2)) gives $\operatorname{Gal}(E / E^H) = H$ and $[E : E^H] = |H|$, establishing the bijection and (1). For (2), $K/F$ is normal iff $\sigma(K) = K$ for all $\sigma \in G$, iff $\sigma H \sigma^{-1} = \operatorname{Gal}(E/\sigma(K)) = H$ for all $\sigma \in G$, i.e., $H \trianglelefteq G$; the restriction homomorphism $G \to \operatorname{Gal}(K/F)$ then has kernel $H$ and is surjective by cardinality ($|G/H| = [K:F] = |\operatorname{Gal}(K/F)|$), applying Theorem 8.11. $\square$
*References:* [Dummit–Foote 2004, §14.2, Theorem 14]; [Lang 2002, Ch. VI, §1, Theorem 1.1].

**Definition 11.17 (Radical Extension and Solvability by Radicals).** *A finite extension $L/F$ is a **radical extension** if there exists a tower $F = K_0 \subseteq K_1 \subseteq \dots \subseteq K_m = L$ such that each $K_{i+1} = K_i(\alpha_i)$ where $\alpha_i^{n_i} \in K_i$ for some integer $n_i \ge 1$. A polynomial $f \in F[x]$ is **solvable by radicals** over $F$ if its splitting field is contained in some radical extension of $F$.*
*References:* [Dummit–Foote 2004, §14.7]; [Lang 2002, Ch. VI, §7].

**Theorem 11.18 (Galois's Criterion for Solvability by Radicals).** *Let $F$ be a field of characteristic $0$ and $f \in F[x]$ a non-constant polynomial with splitting field $E/F$. Then $f$ is solvable by radicals over $F$ if and only if its Galois group $\operatorname{Gal}(E/F)$ is a solvable group.*

*Proof outline.* ($\Rightarrow$) Enlarge the radical tower to a Galois radical tower $F = L_0 \subseteq L_1 \subseteq \dots \subseteq L_r$ over $F$ containing a primitive $N$-th root of unity $\zeta_N$ (where $N$ is the product of all radical exponents). Cyclotomic extensions $F(\zeta_N)/F$ have abelian Galois groups (subgroups of $(\mathbb{Z}/N\mathbb{Z})^\times$), and Kummer extensions $L_i(\sqrt[n_i]{a})/L_i$ (with $\zeta_{n_i} \in L_i$) are cyclic (hence abelian). By Theorem 11.16(2), $\operatorname{Gal}(L_r/F)$ is solvable, so its quotient $\operatorname{Gal}(E/F)$ is solvable.
($\Leftarrow$) Adjoin a primitive $n$-th root of unity $\zeta_n$ ($n = [E:F]$) to $F$; then $G' = \operatorname{Gal}(E(\zeta_n)/F(\zeta_n))$ embeds into the solvable group $\operatorname{Gal}(E/F)$, hence is solvable with a composition series of cyclic prime-order quotients. By **Kummer Theory** (Hilbert's Theorem 90), every cyclic extension of degree $p$ over a field containing $\zeta_p$ is of the form $K(\sqrt[p]{a})$, yielding a radical tower containing $E$. $\square$
*References:* [Dummit–Foote 2004, §14.7, Theorem 39]; [Lang 2002, Ch. VI, §7, Theorem 7.2].

**Corollary 11.19 (Abel–Ruffini Theorem).** *For every integer $n \ge 5$, the general polynomial of degree $n$ is not solvable by radicals, and there exist explicit polynomials in $\mathbb{Q}[x]$ of degree $n$ (for example, $f(x) = x^5 - 6x + 3$, or $x^5 - 4x + 2$) whose roots cannot be expressed in terms of rational numbers using field operations and nested radicals.*

*Proof.* By Eisenstein's Criterion at $p = 2$, $f(x) = x^5 - 4x + 2 \in \mathbb{Q}[x]$ is irreducible over $\mathbb{Q}$. Elementary calculus (Chapter 14) shows $f$ has exactly $3$ real roots and $1$ pair of complex conjugate roots. Thus $\operatorname{Gal}(f/\mathbb{Q}) \le S_5$ contains a $5$-cycle (since $5 \mid |\operatorname{Gal}|$) and a transposition (complex conjugation). A transposition and a $5$-cycle generate all of $S_5$. Because $A_5$ is non-abelian and simple (Theorem 8.22), $S_5$ is not solvable; by Theorem 11.18, $f$ is not solvable by radicals. $\square$
*References:* [Dummit–Foote 2004, §14.7]; [Lang 2002, Ch. VI, §7].

---


# Part IV: Real Analysis

Real analysis builds upon the order-completeness of $\mathbb{R}$ and the metric geometry of $\mathbb{R}^n$ to develop the rigorous theory of limits, continuity, differentiation, integration, function spaces, and measure theory.

---

## Chapter 12. Metric Space Topology

### 12.1 Metric Spaces, Open Sets, and Closed Sets

**Definition 12.1 (Metric Space and Open Balls).** *A **metric space** is a pair $(X, d)$ consisting of a set $X$ and a function $d : X \times X \to \mathbb{R}_{\ge 0}$ (a **metric**) satisfying, for all $x, y, z \in X$:*
1. *(Positive-Definiteness)* $d(x, y) = 0 \iff x = y$;
2. *(Symmetry)* $d(x, y) = d(y, x)$;
3. *(Triangle Inequality)* $d(x, z) \le d(x, y) + d(y, z)$.

*For $x \in X$ and $r > 0$, the **open ball** of radius $r$ centered at $x$ is $B_r(x) := \{y \in X : d(x, y) < r\}$, and the **closed ball** is $\overline{B}_r(x) := \{y \in X : d(x, y) \le r\}$. On $\mathbb{R}^n$, the standard **Euclidean metric** is $d_2(x, y) := \|x - y\|_2 = \bigl(\sum_{i=1}^n (x_i - y_i)^2\bigr)^{1/2}$.*
*References:* [Rudin 1976, Ch. 2, Definition 2.15]; [Folland 1999, Ch. 0, §0.6]; [Apostol 1974, Ch. 3].

**Definition 12.2 (Open Sets, Closed Sets, Interior, Closure, Limit Points, Separability).** *Let $(X, d)$ be a metric space and $E \subseteq X$.*
1. *$E$ is **open** if $\forall x \in E\,\exists r > 0\,(B_r(x) \subseteq E)$.*
2. *$E$ is **closed** if its complement $X \setminus E$ is open.*
3. *A point $x \in X$ is a **limit point** (or **accumulation point**) of $E$ if $\forall r > 0\,((B_r(x) \setminus \{x\}) \cap E \neq \emptyset)$; the set of all limit points of $E$ is denoted $E'$.*
4. *The **interior** $E^\circ := \bigcup \{U \subseteq E : U \text{ open}\}$ is the largest open subset of $E$; the **closure** $\overline{E} := E \cup E' = \bigcap \{F \supseteq E : F \text{ closed}\}$ is the smallest closed superset of $E$; and the **boundary** is $\partial E := \overline{E} \setminus E^\circ = \overline{E} \cap \overline{X \setminus E}$.*
5. *$E$ is **dense** in $X$ if $\overline{E} = X$. The space $X$ is **separable** if it contains a countable dense subset (e.g., $\mathbb{Q}^n$ is countable and dense in $\mathbb{R}^n$).*
*References:* [Rudin 1976, Ch. 2, Definitions 2.18 & 2.26]; [Folland 1999, Ch. 0, §0.6].

**Proposition 12.3 (Topological Axioms for Metric Spaces).** *In any metric space $(X, d)$:*
1. *$\emptyset$ and $X$ are both open and closed.*
2. *Arbitrary unions of open sets are open, and finite intersections of open sets are open.*
3. *Arbitrary intersections of closed sets are closed, and finite unions of closed sets are closed.*
4. *$E \subseteq X$ is closed if and only if $E' \subseteq E$.*

*Proof.* Immediate from Definition 12.2 and De Morgan's Laws (Proposition 1.14(2)): for a finite intersection $\bigcap_{i=1}^k U_i$ containing $x$, choose $r_i > 0$ with $B_{r_i}(x) \subseteq U_i$ and set $r := \min_{1 \le i \le k} r_i > 0$. $\square$
*References:* [Rudin 1976, Ch. 2, Theorems 2.20, 2.24, 2.27]; [Apostol 1974, Ch. 3].

### 12.2 Convergence, Completeness, and Baire Category

**Definition 12.4 (Convergent Sequences, Cauchy Sequences, Completeness).** *Let $(x_n)_{n=1}^{\infty}$ be a sequence in a metric space $(X, d)$.*
1. *$(x_n)$ **converges** to $x \in X$ (written $x_n \to x$ or $\lim_{n \to \infty} x_n = x$) if $\forall \varepsilon > 0\,\exists N \in \mathbb{N}\,\forall n \ge N\,(d(x_n, x) < \varepsilon)$.*
2. *$(x_n)$ is a **Cauchy sequence** if $\forall \varepsilon > 0\,\exists N \in \mathbb{N}\,\forall m, n \ge N\,(d(x_m, x_n) < \varepsilon)$.*
3. *$(X, d)$ is **complete** if every Cauchy sequence in $X$ converges to a point in $X$.*
*References:* [Rudin 1976, Ch. 3, Definitions 3.1, 3.8, 3.12]; [Folland 1999, Ch. 0, §0.6].

Every convergent sequence in a metric space has a unique limit and is Cauchy; a subset $F \subseteq X$ is closed iff every sequence in $F$ converging in $X$ has its limit in $F$.

**Theorem 12.5 (Cantor's Intersection Theorem).** *A metric space $(X, d)$ is complete if and only if every nested sequence $F_1 \supseteq F_2 \supseteq \dots$ of nonempty closed subsets of $X$ whose diameters $\operatorname{diam}(F_n) := \sup\{d(x, y) : x, y \in F_n\}$ satisfy $\lim_{n \to \infty} \operatorname{diam}(F_n) = 0$ has a unique point in $\bigcap_{n=1}^{\infty} F_n$.*

*Proof.* ($\Rightarrow$) Choose $x_n \in F_n$ for each $n$. For $m, n \ge N$, $x_m, x_n \in F_N$, so $d(x_m, x_n) \le \operatorname{diam}(F_N) \to 0$; thus $(x_n)$ is Cauchy and converges to $x \in X$. Since $x_k \in F_n$ for all $k \ge n$ and $F_n$ is closed, $x \in F_n$ for every $n$. Uniqueness holds because $x, y \in \bigcap F_n \implies d(x, y) \le \operatorname{diam}(F_n) \to 0$. ($\Leftarrow$) Given a Cauchy sequence $(x_n)$, set $F_n := \overline{\{x_k : k \ge n\}}$; then $\operatorname{diam}(F_n) \to 0$, so the unique point in $\bigcap F_n$ is $\lim x_n$. $\square$
*References:* [Rudin 1976, Ch. 3, Theorem 3.10]; [Folland 1999, Ch. 0, §0.6]; [Apostol 1974, Ch. 4].

**Theorem 12.6 (Completion of a Metric Space).** *Every metric space $(X, d)$ embeds isometrically as a dense subset of a complete metric space $(\widehat{X}, \widehat{d})$, unique up to unique isometry fixing $X$.*

*Proof outline.* Define $\widehat{X}$ as the quotient of the set of all Cauchy sequences in $X$ by the equivalence relation $(x_n) \sim (y_n) \iff \lim_{n \to \infty} d(x_n, y_n) = 0$, with metric $\widehat{d}([(x_n)], [(y_n)]) := \lim_{n \to \infty} d(x_n, y_n)$ (which exists because $|d(x_n, y_n) - d(x_m, y_m)| \le d(x_n, x_m) + d(y_n, y_m)$ makes $(d(x_n, y_n))$ Cauchy in $\mathbb{R}$). Constant sequences embed $X$ densely and isometrically into $\widehat{X}$, and completeness follows by diagonal extraction. $\square$
*References:* [Rudin 1976, Ch. 3, Exercise 24]; [Folland 1999, Ch. 0, §0.6]; [Apostol 1974, Ch. 4].

**Theorem 12.7 (Baire Category Theorem).** *Let $(X, d)$ be a complete metric space.*
1. *If $\{U_n\}_{n=1}^{\infty}$ is a countable family of dense open subsets of $X$, then $\bigcap_{n=1}^{\infty} U_n$ is dense in $X$.*
2. *Equivalently, if $X = \bigcup_{n=1}^{\infty} F_n$ with each $F_n$ closed, then at least one $F_n$ has nonempty interior (i.e., $X$ is not a countable union of nowhere dense sets).*

*Proof.* Let $W \subseteq X$ be any nonempty open set. Since $U_1$ is open and dense, $W \cap U_1 \neq \emptyset$, so there exist $x_1 \in X$ and $0 < r_1 < 1$ with $\overline{B}_{r_1}(x_1) \subseteq W \cap U_1$. Inductively, given $x_n$ and $r_n$, since $B_{r_n}(x_n) \cap U_{n+1} \neq \emptyset$, choose $x_{n+1}$ and $0 < r_{n+1} < 2^{-n}$ such that $\overline{B}_{r_{n+1}}(x_{n+1}) \subseteq B_{r_n}(x_n) \cap U_{n+1}$. By Cantor's Intersection Theorem (Theorem 12.5), there exists $x \in \bigcap_{n=1}^{\infty} \overline{B}_{r_n}(x_n) \subseteq W \cap \bigcap_{n=1}^{\infty} U_n$, showing $\bigcap U_n$ meets every nonempty open $W$. Statement (2) follows by taking complements $U_n := X \setminus F_n$. $\square$
*References:* [Folland 1999, Ch. 5, Theorem 5.9]; [Rudin 1987, Ch. 5, Theorem 5.6]; [Rudin 1976, Ch. 2, Exercise 30].

### 12.3 Compactness

**Definition 12.8 (Compactness, Sequential Compactness, Total Boundedness).** *Let $(X, d)$ be a metric space and $K \subseteq X$.*
1. *$K$ is **compact** if every open cover $\{U_\alpha\}_{\alpha \in I}$ of $K$ (meaning $K \subseteq \bigcup_{\alpha \in I} U_\alpha$ with each $U_\alpha$ open) admits a finite subcover $K \subseteq U_{\alpha_1} \cup \dots \cup U_{\alpha_m}$.*
2. *$K$ is **sequentially compact** if every sequence in $K$ has a subsequence converging to a point in $K$.*
3. *$K$ is **totally bounded** if for every $\varepsilon > 0$, $K$ can be covered by finitely many open balls of radius $\varepsilon$.*
*References:* [Rudin 1976, Ch. 2, Definition 2.32]; [Folland 1999, Ch. 0, §0.6]; [Apostol 1974, Ch. 3].

**Theorem 12.9 (Equivalence of Compactness Criteria in Metric Spaces).** *For a metric space $(K, d)$, the following are equivalent:*
1. *$K$ is compact;*
2. *$K$ is sequentially compact (equivalently, every infinite subset of $K$ has a limit point in $K$);*
3. *$K$ is complete and totally bounded.*

*Proof outline.* $(1) \implies (2)$: If $(x_n)$ had no convergent subsequence, every $x \in K$ would have a ball $B_{r_x}(x)$ containing $x_n$ for only finitely many $n$; compactness gives a finite subcover, forcing the sequence to have finitely many terms, a contradiction. $(2) \implies (3)$: A Cauchy sequence with a convergent subsequence converges to that same limit (completeness); if $K$ failed to be totally bounded for some $\varepsilon > 0$, inductively choosing $x_{n+1} \notin \bigcup_{i=1}^n B_\varepsilon(x_i)$ yields a sequence with $d(x_i, x_j) \ge \varepsilon$ having no convergent subsequence. $(3) \implies (2)$: Given $(x_n)$, extract nested subsequences lying in balls of radii $1, 1/2, 1/3, \dots$ using total boundedness; the diagonal subsequence is Cauchy and hence converges by completeness. $(2) \implies (1)$: Total boundedness yields a countable dense subset (hence a countable base of open balls), reducing any open cover to a countable subcover $\{U_k\}_{k=1}^\infty$; if no finite subcover existed, picking $x_n \in K \setminus \bigcup_{k=1}^n U_k$ would yield a convergent subsequence with limit $x \in U_{k_0}$, contradicting $x_n \notin U_{k_0}$ for $n \ge k_0$. $\square$
*References:* [Folland 1999, Ch. 0, Theorem 0.25]; [Rudin 1976, Ch. 2, Theorem 2.37 & Ch. 3, Theorem 3.6]; [Apostol 1974, Ch. 4].

**Lemma 12.10 (Lebesgue Number Lemma).** *If $(K, d)$ is a compact metric space and $\{U_\alpha\}_{\alpha \in I}$ is an open cover of $K$, then there exists $\delta > 0$ (a **Lebesgue number**) such that every subset $S \subseteq K$ with $\operatorname{diam}(S) < \delta$ is contained in $U_\alpha$ for some $\alpha \in I$.*

*Proof.* If not, for each $n \ge 1$ choose $x_n \in K$ such that $B_{1/n}(x_n)$ is contained in no $U_\alpha$. By Theorem 12.9, a subsequence $x_{n_k}$ converges to some $x \in K$. Pick $\alpha$ and $r > 0$ with $B_r(x) \subseteq U_\alpha$. For $k$ large enough that $d(x_{n_k}, x) < r/2$ and $1/n_k < r/2$, we have $B_{1/n_k}(x_{n_k}) \subseteq B_r(x) \subseteq U_\alpha$, a contradiction. $\square$
*References:* [Folland 1999, Ch. 0]; [Apostol 1974, Ch. 4].

**Theorem 12.11 (Heine–Borel Theorem).** *A subset $K \subseteq \mathbb{R}^n$ is compact if and only if $K$ is closed and bounded.*

*Proof.* ($\Rightarrow$) Compact sets in any metric space are closed (if $x \notin K$, disjoint balls separate $x$ from each $y \in K$; finitely many cover $K$, yielding a ball around $x$ disjoint from $K$) and bounded (cover by $\{B_1(y)\}_{y \in K}$ and take a finite subcover). ($\Leftarrow$) If $K$ is bounded, $K \subseteq [-M, M]^n$ for some $M > 0$. Subdividing $[-M, M]^n$ into $2^n$ closed subcubes shows $[-M, M]^n$ is totally bounded (and complete as a closed subset of the complete space $\mathbb{R}^n$); since $K$ is closed in $[-M, M]^n$, $K$ is complete and totally bounded, hence compact by Theorem 12.9. $\square$
*References:* [Rudin 1976, Ch. 2, Theorem 2.41]; [Apostol 1974, Ch. 3, Theorem 3.31]; [Folland 1999, Ch. 0].

**Corollary 12.12 (Bolzano–Weierstrass Theorem).** *Every bounded sequence in $\mathbb{R}^n$ possesses a convergent subsequence; equivalently, every bounded infinite subset of $\mathbb{R}^n$ has at least one limit point in $\mathbb{R}^n$.*

*Proof.* A bounded sequence lies in a closed box $[-M, M]^n$, which is compact by Theorem 12.11 and hence sequentially compact by Theorem 12.9. $\square$
*References:* [Rudin 1976, Ch. 2, Theorem 2.42 & Ch. 3, Theorem 3.6]; [Apostol 1974, Ch. 3].

### 12.4 Connectedness

**Definition 12.13 (Connectedness and Path-Connectedness).** *A metric space $X$ is **disconnected** if $X = U \cup V$ for disjoint nonempty open sets $U, V \subseteq X$, and **connected** otherwise. A subset $E \subseteq X$ is connected if it is connected in the subspace metric. A space $X$ is **path-connected** if for every $x, y \in X$ there exists a continuous map $\gamma : [0, 1] \to X$ with $\gamma(0) = x$ and $\gamma(1) = y$. Every path-connected space is connected.*
*References:* [Rudin 1976, Ch. 2, Definition 2.45]; [Apostol 1974, Ch. 4].

**Theorem 12.14 (Connected Subsets of $\mathbb{R}$).** *A subset $E \subseteq \mathbb{R}$ is connected if and only if $E$ is an **interval**, meaning $\forall x, y \in E\,\forall z \in \mathbb{R}\,(x < z < y \implies z \in E)$.*

*Proof.* ($\Rightarrow$) If $x, y \in E$ and $z \notin E$ with $x < z < y$, then $E \cap (-\infty, z)$ and $E \cap (z, \infty)$ disconnect $E$. ($\Leftarrow$) Suppose $E$ is an interval and $E = A \cup B$ is a separation into disjoint nonempty open sets in $E$. Pick $a \in A, b \in B$ with (say) $a < b$, and set $c := \sup(A \cap [a, b]) \in [a, b] \subseteq E$. If $c \in A$, openness of $A$ in $E$ gives $c < b$ and $(c - \delta, c + \delta) \cap E \subseteq A$, contradicting $c = \sup(A \cap [a, b])$. If $c \in B$, openness of $B$ in $E$ gives $(c - \delta, c + \delta) \cap E \subseteq B$, contradicting that $c$ is the *least* upper bound of $A \cap [a, b]$. $\square$
*References:* [Rudin 1976, Ch. 2, Theorem 2.47]; [Apostol 1974, Ch. 4].

---

## Chapter 13. Real Sequences, Infinite Series, and Continuity

### 13.1 Sequences in $\mathbb{R}$

**Theorem 13.1 (Monotone Convergence Theorem and Cauchy Criterion in $\mathbb{R}$).**
1. *(Monotone Convergence)* *Every monotonically increasing (resp. decreasing) sequence $(a_n)$ in $\mathbb{R}$ converges if and only if it is bounded above (resp. below), in which case $\lim_{n \to \infty} a_n = \sup_n a_n$ (resp. $\inf_n a_n$).*
2. *(Completeness / Cauchy Criterion)* *A sequence $(a_n)$ in $\mathbb{R}$ (or $\mathbb{R}^k$, or $\mathbb{C}$) converges if and only if it is a Cauchy sequence.*

*Proof.* (1) If $(a_n)$ is increasing and bounded above, let $L := \sup_n a_n \in \mathbb{R}$. For any $\varepsilon > 0$, there exists $N$ with $L - \varepsilon < a_N$; monotonicity then gives $L - \varepsilon < a_n \le L$ for all $n \ge N$. (2) Every Cauchy sequence is bounded, hence has a convergent subsequence by Bolzano–Weierstrass (Corollary 12.12), and a Cauchy sequence with a convergent subsequence converges to the same limit. $\square$
*References:* [Rudin 1976, Ch. 3, Theorems 3.11 & 3.14]; [Apostol 1974, Ch. 3].

**Definition 13.2 (Limit Superior and Limit Inferior).** *For a sequence $(a_n)$ in $\mathbb{R}$, working in the extended real line $\overline{\mathbb{R}} := \mathbb{R} \cup \{-\infty, +\infty\}$, define*
$$\limsup_{n \to \infty} a_n := \inf_{N \ge 1} \sup_{n \ge N} a_n = \lim_{N \to \infty} \sup_{n \ge N} a_n, \qquad \liminf_{n \to \infty} a_n := \sup_{N \ge 1} \inf_{n \ge N} a_n = \lim_{N \to \infty} \inf_{n \ge N} a_n.$$
*References:* [Rudin 1976, Ch. 3, Definition 3.16]; [Folland 1999, Ch. 0, §0.5].

**Proposition 13.3 (Properties of $\limsup$ and $\liminf$).** *For any real sequence $(a_n)$:*
1. *$\liminf_{n \to \infty} a_n \le \limsup_{n \to \infty} a_n$, with equality iff $\lim_{n \to \infty} a_n$ exists in $\overline{\mathbb{R}}$.*
2. *$\limsup_{n \to \infty} a_n$ (resp. $\liminf_{n \to \infty} a_n$) is the greatest (resp. least) subsequential limit of $(a_n)$ in $\overline{\mathbb{R}}$.*
3. *$\limsup (a_n + b_n) \le \limsup a_n + \limsup b_n$ whenever the right-hand side is not of the indeterminate form $\infty - \infty$.*
*References:* [Rudin 1976, Ch. 3, Theorems 3.17 & 3.19]; [Folland 1999, Ch. 0, §0.5].

### 13.2 Infinite Series

**Definition 13.4 (Infinite Series, Absolute and Conditional Convergence).** *Given a sequence $(a_n)_{n=1}^{\infty}$ in $\mathbb{R}$ (or $\mathbb{C}$), the **infinite series** $\sum_{n=1}^{\infty} a_n$ is associated with its sequence of **partial sums** $s_N := \sum_{n=1}^{N} a_n$. The series **converges** to $s$ if $\lim_{N \to \infty} s_N = s$, and **diverges** otherwise. It **converges absolutely** if $\sum_{n=1}^{\infty} |a_n| < \infty$, and **converges conditionally** if it converges while $\sum_{n=1}^{\infty} |a_n| = \infty$. By the Cauchy Criterion, every absolutely convergent series converges, and convergence implies $\lim_{n \to \infty} a_n = 0$.*
*References:* [Rudin 1976, Ch. 3, Definitions 3.21 & 3.45]; [Apostol 1974, Ch. 8].

**Theorem 13.5 (Classical Convergence Tests for Series).**
1. *(Comparison and Limit Comparison)* *If $0 \le |a_n| \le b_n$ eventually and $\sum b_n < \infty$, then $\sum a_n$ converges absolutely. If $a_n, b_n > 0$ and $\lim_{n \to \infty} a_n / b_n = c \in (0, \infty)$, then $\sum a_n$ converges iff $\sum b_n$ converges.*
2. *(Cauchy Condensation Test)* *If $a_1 \ge a_2 \ge \dots \ge 0$, then $\sum_{n=1}^{\infty} a_n < \infty \iff \sum_{k=0}^{\infty} 2^k a_{2^k} < \infty$. (In particular, $\sum n^{-p} < \infty \iff p > 1$.)*
3. *(Cauchy's Root Test)* *Set $\alpha := \limsup_{n \to \infty} |a_n|^{1/n}$. Then $\sum a_n$ converges absolutely if $\alpha < 1$ and diverges if $\alpha > 1$.*
4. *(d'Alembert's Ratio Test)* *If $\limsup |a_{n+1}/a_n| < 1$, then $\sum a_n$ converges absolutely; if $|a_{n+1}/a_n| \ge 1$ eventually, then $\sum a_n$ diverges.*
5. *(Dirichlet's and Abel's Tests, via Summation by Parts)* *For sequences $(a_n), (b_n)$ in $\mathbb{C}$ with partial sums $A_N := \sum_{n=1}^N a_n$, **Abel's summation by parts** gives $\sum_{n=p}^q a_n b_n = \sum_{n=p}^{q-1} A_n(b_n - b_{n+1}) + A_q b_q - A_{p-1}b_p$. Consequently:*
   - *(Dirichlet's Test)* *If $(A_N)$ is bounded and $(b_n)$ decreases monotonically to $0$, then $\sum a_n b_n$ converges.*
   - *(Leibniz Alternating Series Test)* *If $b_n \downarrow 0$, then $\sum (-1)^{n-1} b_n$ converges (taking $a_n = (-1)^{n-1}$ in Dirichlet's Test).*
   - *(Abel's Test)* *If $\sum a_n$ converges and $(b_n)$ is real, monotone, and bounded, then $\sum a_n b_n$ converges.*
*References:* [Rudin 1976, Ch. 3, Theorems 3.25, 3.27, 3.33, 3.34, 3.41–3.43]; [Apostol 1974, Ch. 8].

**Theorem 13.6 (Riemann Rearrangement Theorem).** *Let $\sum_{n=1}^{\infty} a_n$ be a series of real numbers.*
1. *If $\sum a_n$ converges absolutely to $s$, then every **rearrangement** $\sum_{n=1}^{\infty} a_{\pi(n)}$ (for any bijection $\pi : \mathbb{N}_{>0} \to \mathbb{N}_{>0}$) converges absolutely to the same sum $s$.*
2. *If $\sum a_n$ converges conditionally, then for every $-\infty \le \alpha \le \beta \le +\infty$, there exists a bijection $\pi : \mathbb{N}_{>0} \to \mathbb{N}_{>0}$ whose rearranged partial sums $s_N' := \sum_{n=1}^N a_{\pi(n)}$ satisfy $\liminf_{N \to \infty} s_N' = \alpha$ and $\limsup_{N \to \infty} s_N' = \beta$. In particular, for any $L \in \mathbb{R}$, some rearrangement converges to $L$.*

*Proof outline.* For (2), split $(a_n)$ into nonnegative terms $(p_k)$ and negative terms $(-q_k)$. Conditional convergence implies $\sum p_k = +\infty$ and $\sum q_k = +\infty$ while $p_k \to 0, q_k \to 0$. Choosing sequences $(\alpha_m) \to \alpha$ and $(\beta_m) \to \beta$, greedily add unused $p_k$'s until the partial sum first exceeds $\beta_1$, then subtract unused $q_k$'s until it drops below $\alpha_1$, then exceed $\beta_2$, and so on; since $p_k, q_k \to 0$, the overshoots vanish as $m \to \infty$. $\square$
*References:* [Rudin 1976, Ch. 3, Theorems 3.54–3.55]; [Apostol 1974, Ch. 8, Theorem 8.33].

**Theorem 13.7 (Mertens' Theorem on Cauchy Products).** *If $\sum_{n=0}^{\infty} a_n = A$ converges absolutely and $\sum_{n=0}^{\infty} b_n = B$ converges, then their **Cauchy product** $\sum_{n=0}^{\infty} c_n$, where $c_n := \sum_{k=0}^n a_k b_{n-k}$, converges to $AB$.*
*References:* [Rudin 1976, Ch. 3, Theorem 3.50]; [Apostol 1974, Ch. 8, Theorem 8.46].

### 13.3 Continuity and Metric Contractions

**Definition 13.8 (Continuity).** *Let $(X, d_X)$ and $(Y, d_Y)$ be metric spaces and $f : X \to Y$ a function. We say $f$ is **continuous at $x_0 \in X$** if*
$$\forall \varepsilon > 0\,\exists \delta > 0\,\forall x \in X,\quad d_X(x, x_0) < \delta \implies d_Y(f(x), f(x_0)) < \varepsilon.$$
*We say $f$ is **continuous** on $X$ if it is continuous at every point of $X$.*
*References:* [Rudin 1976, Ch. 4, Definition 4.5]; [Folland 1999, Ch. 0, §0.6].

**Proposition 13.9 (Topological and Sequential Characterizations of Continuity).** *For $f : X \to Y$ between metric spaces, the following are equivalent:*
1. *$f$ is continuous on $X$;*
2. *For every open set $V \subseteq Y$, $f^{-1}[V]$ is open in $X$;*
3. *For every closed set $F \subseteq Y$, $f^{-1}[F]$ is closed in $X$;*
4. *For every sequence $x_n \to x$ in $X$, $f(x_n) \to f(x)$ in $Y$.*
*References:* [Rudin 1976, Ch. 4, Theorems 4.2 & 4.8]; [Apostol 1974, Ch. 4].

**Theorem 13.10 (Extreme Value Theorem, Weierstrass).** *Let $f : X \to Y$ be continuous between metric spaces. If $K \subseteq X$ is compact, then $f(K)$ is compact in $Y$. In particular, if $K \neq \emptyset$ is compact and $f : K \to \mathbb{R}$ is continuous, then $f$ is bounded and attains its global maximum and minimum on $K$: there exist $p, q \in K$ with $f(p) = \inf_{x \in K} f(x)$ and $f(q) = \sup_{x \in K} f(x)$.*

*Proof.* If $\{V_\alpha\}$ is an open cover of $f(K)$, then $\{f^{-1}[V_\alpha]\}$ is an open cover of $K$ by Proposition 13.9(2); compactness yields a finite subcover whose images cover $f(K)$. For $Y = \mathbb{R}$, $f(K)$ is compact, hence closed and bounded by Heine–Borel (Theorem 12.11), so $\sup f(K)$ and $\inf f(K)$ lie in $f(K)$. $\square$
*References:* [Rudin 1976, Ch. 4, Theorems 4.14 & 4.16]; [Apostol 1974, Ch. 4, Theorems 4.25 & 4.28].

**Theorem 13.11 (Intermediate Value Theorem, Bolzano).** *If $f : X \to Y$ is continuous and $E \subseteq X$ is connected, then $f(E)$ is connected in $Y$. In particular, if $f : [a, b] \to \mathbb{R}$ is continuous and $y$ lies strictly between $f(a)$ and $f(b)$, then there exists $c \in (a, b)$ with $f(c) = y$.*

*Proof.* If $f(E) \subseteq U \cup V$ were a disconnection, then $f^{-1}[U]$ and $f^{-1}[V]$ would disconnect $E$. For $E = [a, b]$, $f([a, b])$ is a connected subset of $\mathbb{R}$, hence an interval by Theorem 12.14. $\square$
*References:* [Rudin 1976, Ch. 4, Theorems 4.22–4.23]; [Apostol 1974, Ch. 4, Theorem 4.38].

**Definition 13.12 (Uniform Continuity and Lipschitz Continuity).** *A map $f : (X, d_X) \to (Y, d_Y)$ is **uniformly continuous** if $\forall \varepsilon > 0\,\exists \delta > 0\,\forall x, y \in X\,(d_X(x, y) < \delta \implies d_Y(f(x), f(y)) < \varepsilon)$. It is **Lipschitz continuous** with constant $L \ge 0$ if $d_Y(f(x), f(y)) \le L \, d_X(x, y)$ for all $x, y \in X$. Every Lipschitz map is uniformly continuous, and every uniformly continuous map sends Cauchy sequences to Cauchy sequences.*
*References:* [Rudin 1976, Ch. 4, Definition 4.18]; [Apostol 1974, Ch. 4].

**Theorem 13.13 (Heine–Cantor Theorem).** *Every continuous function $f : K \to Y$ on a compact metric space $K$ is uniformly continuous.*

*Proof.* Given $\varepsilon > 0$, for each $x \in K$ choose $r_x > 0$ such that $f[B_{r_x}(x)] \subseteq B_{\varepsilon/2}(f(x))$. Let $\delta > 0$ be a Lebesgue number (Lemma 12.10) for the open cover $\{B_{r_x}(x)\}_{x \in K}$. Whenever $d_K(p, q) < \delta$, both $p, q$ lie in a single ball $B_{r_x}(x)$, whence $d_Y(f(p), f(q)) \le d_Y(f(p), f(x)) + d_Y(f(x), f(q)) < \varepsilon$. $\square$
*References:* [Rudin 1976, Ch. 4, Theorem 4.19]; [Apostol 1974, Ch. 4, Theorem 4.47].

**Theorem 13.14 (Banach Fixed-Point / Contraction Mapping Theorem).** *Let $(X, d)$ be a nonempty complete metric space and let $T : X \to X$ be a **contraction**, meaning there exists $c \in [0, 1)$ such that $d(Tx, Ty) \le c \, d(x, y)$ for all $x, y \in X$. Then $T$ has a unique fixed point $x^* \in X$ ($Tx^* = x^*$). Moreover, for any $x_0 \in X$, the iterates $x_{n+1} := T(x_n)$ converge to $x^*$ with error estimate $d(x_n, x^*) \le \frac{c^n}{1 - c} d(x_1, x_0)$.*

*Proof.* By induction, $d(x_{k+1}, x_k) \le c^k d(x_1, x_0)$, so for $m > n$,
$$d(x_m, x_n) \le \sum_{k=n}^{m-1} c^k d(x_1, x_0) \le \frac{c^n}{1 - c} d(x_1, x_0) \xrightarrow{n \to \infty} 0.$$
Thus $(x_n)$ is Cauchy and converges to $x^* \in X$ by completeness. Continuity of $T$ gives $Tx^* = \lim Tx_n = \lim x_{n+1} = x^*$. If $Ty^* = y^*$, then $d(x^*, y^*) = d(Tx^*, Ty^*) \le c\, d(x^*, y^*)$, forcing $d(x^*, y^*) = 0$. $\square$
*References:* [Rudin 1976, Ch. 9, Theorem 9.23]; [Apostol 1974, Ch. 4]; [Folland 1999, Ch. 0].

**Theorem 13.15 (Froda's Theorem on Discontinuities of Monotone Functions).** *If $f : (a, b) \to \mathbb{R}$ is monotone, then both one-sided limits $f(x^-)$ and $f(x^+)$ exist at every $x \in (a, b)$ (so $f$ has only jump discontinuities), and the set of points where $f$ is discontinuous is at most countable.*

*Proof.* Assuming $f$ is increasing, $f(x^-) = \sup_{t < x} f(t) \le f(x) \le \inf_{t > x} f(t) = f(x^+)$. At every point $x$ of discontinuity, the open interval $(f(x^-), f(x^+))$ is nonempty and contains a rational number $q(x) \in \mathbb{Q}$. For distinct discontinuities $x_1 < x_2$, $f(x_1^+) \le f(x_2^-)$, so the intervals are disjoint, giving an injection from the set of discontinuities into the countable set $\mathbb{Q}$. $\square$
*References:* [Rudin 1976, Ch. 4, Theorems 4.29–4.30]; [Apostol 1974, Ch. 4, Theorem 4.55].

---

## Chapter 14. Differential Calculus of One Variable

### 14.1 Derivatives, Chain Rule, and Inverse Function Theorem

**Definition 14.1 (Derivative).** *Let $I \subseteq \mathbb{R}$ be an interval, $f : I \to \mathbb{R}$, and $x_0 \in I$. The function $f$ is **differentiable at $x_0$** with **derivative** $f'(x_0) \in \mathbb{R}$ if the limit*
$$f'(x_0) := \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0} = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}$$
*exists finitely. Higher derivatives $f^{(n)}$ are defined inductively by $f^{(n)} := (f^{(n-1)})'$. We write $C^k(I)$ for the space of $k$-times continuously differentiable functions on $I$, and $C^\infty(I) := \bigcap_{k \ge 0} C^k(I)$.*
*References:* [Rudin 1976, Ch. 5, Definition 5.1]; [Apostol 1974, Ch. 5].

**Proposition 14.2 (Continuity and Algebraic Rules of Differentiation).** *If $f, g : I \to \mathbb{R}$ are differentiable at $x_0 \in I$, then $f$ is continuous at $x_0$, and for $\alpha, \beta \in \mathbb{R}$:*
1. $(\alpha f + \beta g)'(x_0) = \alpha f'(x_0) + \beta g'(x_0)$;
2. *(Leibniz / Product Rule)* $(fg)'(x_0) = f'(x_0)g(x_0) + f(x_0)g'(x_0)$;
3. *(Quotient Rule)* *If $g(x_0) \neq 0$, $(f/g)'(x_0) = \frac{f'(x_0)g(x_0) - f(x_0)g'(x_0)}{g(x_0)^2}$.*
*References:* [Rudin 1976, Ch. 5, Theorems 5.2–5.3]; [Apostol 1974, Ch. 5].

**Theorem 14.3 (Chain Rule).** *Suppose $f : I \to J$ is differentiable at $x_0 \in I$ and $g : J \to \mathbb{R}$ is differentiable at $y_0 := f(x_0) \in J$. Then $g \circ f$ is differentiable at $x_0$ and*
$$(g \circ f)'(x_0) = g'(f(x_0)) \cdot f'(x_0).$$

*Proof.* Define $\psi : J \to \mathbb{R}$ by $\psi(y) := \frac{g(y) - g(y_0)}{y - y_0}$ for $y \neq y_0$ and $\psi(y_0) := g'(y_0)$. Then $\psi$ is continuous at $y_0$ and $g(y) - g(y_0) = \psi(y)(y - y_0)$ for all $y \in J$ (avoiding division by zero when $f(x) = y_0$). Thus for $x \neq x_0$,
$$\frac{g(f(x)) - g(f(x_0))}{x - x_0} = \psi(f(x)) \cdot \frac{f(x) - f(x_0)}{x - x_0} \xrightarrow{x \to x_0} g'(f(x_0)) f'(x_0). \quad \square$$
*References:* [Rudin 1976, Ch. 5, Theorem 5.5]; [Apostol 1974, Ch. 5, Theorem 5.5].

**Theorem 14.4 (One-Dimensional Inverse Function Theorem).** *Let $f : I \to \mathbb{R}$ be continuous and strictly monotone on an interval $I$, so $J := f(I)$ is an interval and $f^{-1} : J \to I$ is continuous. If $f$ is differentiable at $x_0 \in I$ with $f'(x_0) \neq 0$, then $f^{-1}$ is differentiable at $y_0 := f(x_0)$ with*
$$(f^{-1})'(y_0) = \frac{1}{f'(x_0)} = \frac{1}{f'(f^{-1}(y_0))}.$$
*References:* [Apostol 1974, Ch. 5, Theorem 5.14]; [Rudin 1976, Ch. 5].

### 14.2 Mean Value Theorems, Darboux's Theorem, and L'Hôpital's Rule

**Theorem 14.5 (Fermat's Interior Extremum Theorem).** *If $f : [a, b] \to \mathbb{R}$ attains a local maximum or minimum at an interior point $c \in (a, b)$ and $f'(c)$ exists, then $f'(c) = 0$.*

*Proof.* If $c$ is a local maximum, then $\frac{f(c+h) - f(c)}{h} \le 0$ for small $h > 0$ and $\ge 0$ for small $h < 0$; letting $h \to 0^\pm$ forces $0 \le f'(c) \le 0$. $\square$
*References:* [Rudin 1976, Ch. 5, Theorem 5.8]; [Apostol 1974, Ch. 5, Theorem 5.9].

**Theorem 14.6 (Rolle's Theorem).** *If $f : [a, b] \to \mathbb{R}$ is continuous on $[a, b]$, differentiable on $(a, b)$, and satisfies $f(a) = f(b)$, then there exists $c \in (a, b)$ such that $f'(c) = 0$.*

*Proof.* By the Extreme Value Theorem (Theorem 13.10), $f$ attains both a maximum $M$ and minimum $m$ on $[a, b]$. If $M = m$, $f$ is constant and $f' \equiv 0$. Otherwise at least one of $M, m$ differs from $f(a) = f(b)$, hence is attained at an interior point $c \in (a, b)$, where $f'(c) = 0$ by Theorem 14.5. $\square$
*References:* [Apostol 1974, Ch. 5, Theorem 5.10]; [Rudin 1976, Ch. 5].

**Theorem 14.7 (Cauchy's and Lagrange's Mean Value Theorems).** *Let $f, g : [a, b] \to \mathbb{R}$ be continuous on $[a, b]$ and differentiable on $(a, b)$.*
1. *(Cauchy's Generalized Mean Value Theorem)* *There exists $c \in (a, b)$ such that*
   $$\bigl(f(b) - f(a)\bigr) g'(c) = \bigl(g(b) - g(a)\bigr) f'(c).$$
2. *(Lagrange's Mean Value Theorem)* *Taking $g(x) = x$, there exists $c \in (a, b)$ such that*
   $$f(b) - f(a) = f'(c)(b - a).$$
*In particular, if $f' \equiv 0$ on $(a, b)$ then $f$ is constant, and if $f' \ge 0$ (resp. $f' > 0$) on $(a, b)$ then $f$ is nondecreasing (resp. strictly increasing).*

*Proof.* Apply Rolle's Theorem (Theorem 14.6) to $h(x) := (f(b) - f(a))g(x) - (g(b) - g(a))f(x)$, which satisfies $h(a) = f(b)g(a) - g(b)f(a) = h(b)$. $\square$
*References:* [Rudin 1976, Ch. 5, Theorems 5.9–5.11]; [Apostol 1974, Ch. 5, Theorems 5.11–5.12].

**Theorem 14.8 (Darboux's Theorem).** *If $f : [a, b] \to \mathbb{R}$ is differentiable on $[a, b]$ and $\lambda$ lies strictly between $f'(a)$ and $f'(b)$, then there exists $c \in (a, b)$ such that $f'(c) = \lambda$. (Thus derivatives satisfy the intermediate value property even when not continuous.)*

*Proof.* Assuming without loss of generality $f'(a) < \lambda < f'(b)$, set $g(x) := f(x) - \lambda x$. Then $g'(a) < 0$ and $g'(b) > 0$, so $g$ decreases immediately to the right of $a$ and increases immediately to the left of $b$. Hence the global minimum of the continuous function $g$ on $[a, b]$ occurs at an interior point $c \in (a, b)$, where $0 = g'(c) = f'(c) - \lambda$ by Theorem 14.5. $\square$
*References:* [Rudin 1976, Ch. 5, Theorem 5.12]; [Apostol 1974, Ch. 5, Theorem 5.16].

**Theorem 14.9 (L'Hôpital's Rule).** *Let $f, g$ be differentiable on $(a, b)$ ($-\infty \le a < b \le +\infty$) with $g'(x) \neq 0$ for all $x \in (a, b)$, and suppose $\lim_{x \to a^+} \frac{f'(x)}{g'(x)} = L \in \overline{\mathbb{R}}$. If either:*
- *(Case $0/0$)* $\lim_{x \to a^+} f(x) = 0$ *and* $\lim_{x \to a^+} g(x) = 0$, *or*
- *(Case $\cdot / \infty$)* $\lim_{x \to a^+} |g(x)| = \infty$,

*then $\lim_{x \to a^+} \frac{f(x)}{g(x)} = L$. (Analogous statements hold for $x \to b^-$ and $x \to \pm\infty$.)*

*Proof outline.* For any $q > L$, choose $c \in (a, b)$ so $f'(t)/g'(t) < q$ on $(a, c)$. For $a < x < y < c$, Cauchy's Mean Value Theorem (Theorem 14.7(1)) yields $t \in (x, y)$ with $\frac{f(x) - f(y)}{g(x) - g(y)} = \frac{f'(t)}{g'(t)} < q$. In Case $0/0$, let $x \to a^+$ (or $y \to a^+$) directly; in Case $\cdot/\infty$, divide numerator and denominator by $g(x)$ and let $x \to a^+$ with $y$ fixed to obtain $\limsup_{x \to a^+} f(x)/g(x) \le q$. Applying the symmetric bound for $p < L$ gives $\lim f/g = L$. $\square$
*References:* [Rudin 1976, Ch. 5, Theorem 5.13]; [Apostol 1974, Ch. 5].

### 14.3 Taylor's Theorem and Convexity

**Theorem 14.10 (Taylor's Theorem).** *Let $n \in \mathbb{N}$ and let $f : [a, b] \to \mathbb{R}$ be $n$-times differentiable at $x_0 \in [a, b]$. Define the $n$-th **Taylor polynomial** of $f$ at $x_0$ and its **remainder** by*
$$P_n(x) := \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k, \qquad R_n(x) := f(x) - P_n(x).$$
1. *(Peano Remainder)* *If $f^{(n)}(x_0)$ exists, then $R_n(x) = o\bigl((x - x_0)^n\bigr)$ as $x \to x_0$, i.e., $\lim_{x \to x_0} \frac{R_n(x)}{(x - x_0)^n} = 0$.*
2. *(Lagrange and Cauchy Remainders)* *If $f \in C^n([a, b])$ and $f^{(n+1)}$ exists on $(a, b)$, then for every $x \in [a, b] \setminus \{x_0\}$ there exists $\xi$ strictly between $x_0$ and $x$ such that*
   $$R_n(x) = \frac{f^{(n+1)}(\xi)}{(n + 1)!}(x - x_0)^{n+1} \qquad (\text{Lagrange form}),$$
   *and there exists $\eta$ strictly between $x_0$ and $x$ such that $R_n(x) = \frac{f^{(n+1)}(\eta)}{n!}(x - \eta)^n (x - x_0)$ (Cauchy form).*
3. *(Integral Remainder)* *If $f \in C^{n+1}([a, b])$, then*
   $$R_n(x) = \frac{1}{n!} \int_{x_0}^{x} f^{(n+1)}(t)(x - t)^n \, dt.$$

*Proof outline.* (1) Follows by $n - 1$ applications of L'Hôpital's Rule and the definition of $f^{(n)}(x_0)$. (2) Fix $x \neq x_0$, define $g(t) := f(x) - \sum_{k=0}^n \frac{f^{(k)}(t)}{k!}(x - t)^k$, and apply Cauchy's MVT (Theorem 14.7(1)) on the interval between $x_0$ and $x$ to $g(t)$ and $h(t) := (x - t)^{n+1}$ (for Lagrange) or $h(t) := x - t$ (for Cauchy), noting $g'(t) = -\frac{f^{(n+1)}(t)}{n!}(x - t)^n$. (3) Follows by induction on $n$ via integration by parts (Theorem 15.7). $\square$
*References:* [Rudin 1976, Ch. 5, Theorem 5.15]; [Apostol 1974, Ch. 5, Theorem 5.19 & Ch. 7].

**Definition 14.11 (Convex Function).** *A function $\varphi : I \to \mathbb{R}$ on an interval $I$ is **convex** if for all $x, y \in I$ and all $t \in [0, 1]$,*
$$\varphi\bigl((1 - t)x + ty\bigr) \le (1 - t)\varphi(x) + t\varphi(y).$$
*References:* [Rudin 1987, Ch. 3, §3.1]; [Folland 1999, Ch. 3, §3.5].

**Theorem 14.12 (Properties of Convex Functions and Jensen's Inequality).** *Let $\varphi : (a, b) \to \mathbb{R}$ be convex.*
1. *$\varphi$ is continuous on $(a, b)$ (in fact locally Lipschitz), has nondecreasing left and right derivatives $\varphi'_-(x) \le \varphi'_+(x)$ everywhere, and is differentiable at all but at most countably many points. If $\varphi$ is twice differentiable on $(a, b)$, then $\varphi$ is convex iff $\varphi'' \ge 0$ on $(a, b)$.*
2. *(Discrete Jensen's Inequality)* *For all $x_1, \dots, x_n \in (a, b)$ and weights $\lambda_1, \dots, \lambda_n \ge 0$ with $\sum_{i=1}^n \lambda_i = 1$,*
   $$\varphi\!\left(\sum_{i=1}^{n} \lambda_i x_i\right) \le \sum_{i=1}^{n} \lambda_i \varphi(x_i).$$
3. *(Integral Jensen's Inequality)* *If $(X, \mathcal{M}, \mu)$ is a probability measure space ($\mu(X) = 1$, Chapter 18) and $f \in L^1(\mu)$ takes values in $(a, b)$, then $\varphi\bigl(\int_X f \, d\mu\bigr) \le \int_X (\varphi \circ f) \, d\mu$.*

*Proof outline.* Convexity is equivalent to monotonicity of difference quotients $\frac{\varphi(y) - \varphi(x)}{y - x}$, which gives (1) and existence of a supporting affine line $\varphi(t) \ge \varphi(x_0) + m(t - x_0)$ at $x_0 = \int_X f \, d\mu$ for any $m \in [\varphi'_-(x_0), \varphi'_+(x_0)]$. Integrating $\varphi(f(x)) \ge \varphi(x_0) + m(f(x) - x_0)$ against $\mu$ yields (3), and (2) is the discrete case (or induction on $n$). $\square$
*References:* [Rudin 1987, Ch. 3, Theorem 3.3]; [Folland 1999, Ch. 3, Exercise 42]; [Rudin 1976, Ch. 4, Exercise 23].

---

## Chapter 15. Riemann and Riemann–Stieltjes Integration

### 15.1 Darboux and Riemann Integration

**Definition 15.1 (Partitions, Darboux Sums, and Riemann Integrability).** *A **partition** of a compact interval $[a, b]$ ($a < b$) is a finite set $P = \{x_0, x_1, \dots, x_n\}$ with $a = x_0 < x_1 < \dots < x_n = b$; we write $\Delta x_i := x_i - x_{i-1}$ and the **mesh** $\|P\| := \max_{1 \le i \le n} \Delta x_i$. For a bounded function $f : [a, b] \to \mathbb{R}$, set $M_i := \sup_{x \in [x_{i-1}, x_i]} f(x)$ and $m_i := \inf_{x \in [x_{i-1}, x_i]} f(x)$, and define the **upper and lower Darboux sums***
$$U(P, f) := \sum_{i=1}^{n} M_i \Delta x_i, \qquad L(P, f) := \sum_{i=1}^{n} m_i \Delta x_i.$$
*The **upper and lower Riemann integrals** are*
$$\overline{\int_a^b} f(x)\,dx := \inf_P U(P, f), \qquad \underline{\int_a^b} f(x)\,dx := \sup_P L(P, f).$$
*Always $\underline{\int_a^b} f \le \overline{\int_a^b} f$. We say $f$ is **Riemann integrable** on $[a, b]$, written $f \in \mathcal{R}([a, b])$, if $\underline{\int_a^b} f = \overline{\int_a^b} f$, and denote their common value by $\int_a^b f(x)\,dx$. Equivalently (Darboux's theorem on Riemann sums), $f \in \mathcal{R}([a, b])$ with integral $I$ iff $\forall \varepsilon > 0\,\exists \delta > 0$ such that every tagged Riemann sum $\sum_{i=1}^n f(t_i)\Delta x_i$ ($t_i \in [x_{i-1}, x_i]$) with $\|P\| < \delta$ lies within $\varepsilon$ of $I$.*
*References:* [Rudin 1976, Ch. 6, Definitions 6.1–6.2]; [Apostol 1974, Ch. 7].

**Theorem 15.2 (Riemann's Integrability Criterion).** *A bounded function $f : [a, b] \to \mathbb{R}$ belongs to $\mathcal{R}([a, b])$ if and only if for every $\varepsilon > 0$ there exists a partition $P$ of $[a, b]$ such that*
$$U(P, f) - L(P, f) < \varepsilon.$$

*Proof.* ($\Leftarrow$) $0 \le \overline{\int} f - \underline{\int} f \le U(P, f) - L(P, f) < \varepsilon$ for every $\varepsilon > 0$. ($\Rightarrow$) Given $\varepsilon > 0$, choose $P_1, P_2$ with $U(P_1, f) < \int f + \varepsilon/2$ and $L(P_2, f) > \int f - \varepsilon/2$; their common refinement $P := P_1 \cup P_2$ satisfies $L(P_2, f) \le L(P, f) \le U(P, f) \le U(P_1, f)$, giving $U(P, f) - L(P, f) < \varepsilon$. $\square$
*References:* [Rudin 1976, Ch. 6, Theorem 6.6]; [Apostol 1974, Ch. 7, Theorem 7.19].

**Theorem 15.3 (Classes of Riemann Integrable Functions and Basic Properties).**
1. *Every continuous function $f : [a, b] \to \mathbb{R}$ and every monotone function $f : [a, b] \to \mathbb{R}$ belongs to $\mathcal{R}([a, b])$.*
2. *$\mathcal{R}([a, b])$ is an $\mathbb{R}$-algebra (closed under linear combinations and products) and a lattice (closed under $|f|, \max(f, g), \min(f, g)$); if $f \in \mathcal{R}([a, b])$ and $\Phi$ is continuous on the closed range of $f$, then $\Phi \circ f \in \mathcal{R}([a, b])$.*
3. *The integral $\int_a^b : \mathcal{R}([a, b]) \to \mathbb{R}$ is linear, monotone ($f \le g \implies \int_a^b f \le \int_a^b g$), satisfies $\bigl|\int_a^b f\bigr| \le \int_a^b |f|$, and is additive over intervals: for $a < c < b$, $f \in \mathcal{R}([a, b]) \iff f \in \mathcal{R}([a, c]) \cap \mathcal{R}([c, b])$, with $\int_a^b f = \int_a^c f + \int_c^b f$.*

*Proof outline.* For continuous $f$, uniform continuity (Theorem 13.13) gives $M_i - m_i < \frac{\varepsilon}{b - a}$ on a sufficiently fine partition, so $U(P, f) - L(P, f) < \varepsilon$. For increasing $f$, on a uniform partition of mesh $\delta$, $U(P, f) - L(P, f) = \delta \sum (f(x_i) - f(x_{i-1})) = \delta(f(b) - f(a)) \to 0$. $\square$
*References:* [Rudin 1976, Ch. 6, Theorems 6.8, 6.9, 6.11–6.13]; [Apostol 1974, Ch. 7].

**Theorem 15.4 (Lebesgue's Criterion for Riemann Integrability).** *A bounded function $f : [a, b] \to \mathbb{R}$ is Riemann integrable on $[a, b]$ if and only if the set $D_f := \{x \in [a, b] : f \text{ is discontinuous at } x\}$ has **Lebesgue measure zero** (equivalently, for every $\varepsilon > 0$, $D_f$ can be covered by a countable collection of open intervals of total length $< \varepsilon$; see Chapter 18).*

*Proof outline.* Define the *oscillation* of $f$ at $x$ by $\omega_f(x) := \inf_{\delta > 0} \bigl(\sup_{B_\delta(x)} f - \inf_{B_\delta(x)} f\bigr)$. Then $D_f = \bigcup_{k=1}^{\infty} D_{1/k}$ where each $D_\eta := \{x \in [a, b] : \omega_f(x) \ge \eta\}$ is closed (hence compact). Using Theorem 15.2, one verifies that $f \in \mathcal{R}([a, b])$ iff every compact $D_\eta$ can be covered by finitely many open intervals of arbitrarily small total length—precisely iff $m(D_\eta) = 0$ for all $\eta > 0$, iff $m(D_f) = 0$. $\square$
*References:* [Apostol 1974, Ch. 7, Theorem 7.48]; [Folland 1999, Ch. 2, Theorem 2.28]; [Stein–Shakarchi 2005, Ch. 2].

### 15.2 Fundamental Theorems of Calculus

**Theorem 15.5 (Mean Value Theorem for Integrals).** *If $f \in C([a, b])$ and $g \in \mathcal{R}([a, b])$ satisfies $g \ge 0$ on $[a, b]$, then there exists $c \in [a, b]$ such that*
$$\int_a^b f(x)g(x)\,dx = f(c) \int_a^b g(x)\,dx.$$
*In particular (taking $g \equiv 1$), $\frac{1}{b - a} \int_a^b f(x)\,dx = f(c)$ for some $c \in [a, b]$.*

*Proof.* Let $m = \min_{[a,b]} f$ and $M = \max_{[a,b]} f$. Then $m \int_a^b g \le \int_a^b fg \le M \int_a^b g$; if $\int_a^b g = 0$ any $c$ works, and otherwise apply the Intermediate Value Theorem (Theorem 13.11) to $\bigl(\int_a^b fg\bigr) / \bigl(\int_a^b g\bigr) \in [m, M]$. $\square$
*References:* [Apostol 1974, Ch. 7, Theorem 7.30]; [Rudin 1976, Ch. 6].

**Theorem 15.6 (Fundamental Theorem of Calculus).**
1. *(First FTC — Differentiation of the Indefinite Integral)* *Let $f \in \mathcal{R}([a, b])$ and define $F(x) := \int_a^x f(t)\,dt$ for $x \in [a, b]$. Then $F$ is Lipschitz continuous on $[a, b]$. Moreover, at every point $x_0 \in [a, b]$ where $f$ is continuous, $F$ is differentiable at $x_0$ and*
   $$F'(x_0) = f(x_0).$$
2. *(Second FTC — Newton–Leibniz Evaluation Formula)* *Let $f \in \mathcal{R}([a, b])$, and suppose $G : [a, b] \to \mathbb{R}$ is continuous on $[a, b]$, differentiable on $(a, b)$ (or $[a, b]$), and satisfies $G'(x) = f(x)$ for all $x \in (a, b)$. Then*
   $$\int_a^b f(x)\,dx = G(b) - G(a).$$

*Proof.* (1) For $|f| \le M$, $|F(y) - F(x)| = \bigl|\int_x^y f\bigr| \le M|y - x|$. If $f$ is continuous at $x_0$, given $\varepsilon > 0$ pick $\delta > 0$ so $|f(t) - f(x_0)| < \varepsilon$ for $|t - x_0| < \delta$; then for $0 < |h| < \delta$,
$$\left|\frac{F(x_0 + h) - F(x_0)}{h} - f(x_0)\right| = \left|\frac{1}{h}\int_{x_0}^{x_0+h} \bigl(f(t) - f(x_0)\bigr)\,dt\right| \le \varepsilon.$$
(2) For any partition $P = \{x_0, \dots, x_n\}$ of $[a, b]$, Lagrange's Mean Value Theorem (Theorem 14.7(2)) yields $t_i \in (x_{i-1}, x_i)$ with $G(x_i) - G(x_{i-1}) = G'(t_i)\Delta x_i = f(t_i)\Delta x_i$. Summing over $i$ gives $G(b) - G(a) = \sum_{i=1}^n f(t_i)\Delta x_i$, whence $L(P, f) \le G(b) - G(a) \le U(P, f)$ for every $P$. Since $f \in \mathcal{R}([a, b])$, $\int_a^b f = G(b) - G(a)$. $\square$
*References:* [Rudin 1976, Ch. 6, Theorems 6.20–6.21]; [Apostol 1974, Ch. 7, Theorems 7.32–7.34].

**Theorem 15.7 (Integration by Parts and Change of Variables).**
1. *(Integration by Parts)* *If $F, G \in C^1([a, b])$ (more generally, $F, G$ differentiable with $F', G' \in \mathcal{R}([a, b])$), then*
   $$\int_a^b F(x)G'(x)\,dx = \bigl[F(x)G(x)\bigr]_a^b - \int_a^b F'(x)G(x)\,dx.$$
2. *(Change of Variables / Substitution)* *Let $\varphi : [a, b] \to [c, d]$ be continuously differentiable (or differentiable with $\varphi' \in \mathcal{R}([a, b])$) and let $f : [c, d] \to \mathbb{R}$ be continuous. Then*
   $$\int_a^b f(\varphi(t))\varphi'(t)\,dt = \int_{\varphi(a)}^{\varphi(b)} f(u)\,du.$$

*Proof.* (1) Apply Theorem 15.6(2) to $(FG)' = F'G + FG'$. (2) Let $F(u) := \int_c^u f(s)\,ds$; by Theorem 15.6(1) and the Chain Rule (Theorem 14.3), $(F \circ \varphi)'(t) = f(\varphi(t))\varphi'(t)$, and applying Theorem 15.6(2) yields the identity. $\square$
*References:* [Rudin 1976, Ch. 6, Theorems 6.19 & 6.22]; [Apostol 1974, Ch. 7, Theorems 7.36–7.37].

### 15.3 Bounded Variation and Riemann–Stieltjes Integration

**Definition 15.8 (Bounded Variation).** *For $g : [a, b] \to \mathbb{R}$, the **total variation** of $g$ on $[a, b]$ is*
$$V_a^b(g) := \sup_{P} \sum_{i=1}^{n} \bigl|g(x_i) - g(x_{i-1})\bigr| \in [0, \infty],$$
*where the supremum runs over all partitions $P = \{x_0, \dots, x_n\}$ of $[a, b]$. We say $g$ is of **bounded variation**, written $g \in BV([a, b])$, if $V_a^b(g) < \infty$.*
*References:* [Apostol 1974, Ch. 6, Definition 6.3]; [Folland 1999, Ch. 3, §3.5]; [Rudin 1976, Ch. 6].

**Theorem 15.9 (Jordan Decomposition Theorem for BV Functions).** *A function $g : [a, b] \to \mathbb{R}$ is of bounded variation on $[a, b]$ if and only if $g = g_1 - g_2$ for two monotonically increasing functions $g_1, g_2 : [a, b] \to \mathbb{R}$.*

*Proof.* Every monotone function satisfies $V_a^b(g) = |g(b) - g(a)| < \infty$, and $BV([a, b])$ is a vector space. Conversely, if $g \in BV([a, b])$, set $v(x) := V_a^x(g)$; for $a \le x < y \le b$, $v(y) - v(x) = V_x^y(g) \ge |g(y) - g(x)| \ge g(y) - g(x)$, so both $g_1(x) := v(x)$ and $g_2(x) := v(x) - g(x)$ are increasing, with $g = g_1 - g_2$. $\square$
*References:* [Apostol 1974, Ch. 6, Theorem 6.13]; [Folland 1999, Ch. 3, Theorem 3.27].

**Definition 15.10 (Riemann–Stieltjes Integral).** *Let $\alpha : [a, b] \to \mathbb{R}$ be monotonically increasing and $f : [a, b] \to \mathbb{R}$ bounded. Replacing $\Delta x_i$ in Definition 15.1 by $\Delta \alpha_i := \alpha(x_i) - \alpha(x_{i-1}) \ge 0$ defines the upper and lower Stieltjes sums $U(P, f, \alpha)$ and $L(P, f, \alpha)$. When $\sup_P L(P, f, \alpha) = \inf_P U(P, f, \alpha)$, we say $f \in \mathcal{R}(\alpha)$ and denote the common value by $\int_a^b f\,d\alpha$ (extending by linearity to $\alpha \in BV([a, b])$ via Theorem 15.9).*
*References:* [Rudin 1976, Ch. 6, Definition 6.2]; [Apostol 1974, Ch. 7].

**Theorem 15.11 (Existence, Reduction, and Integration by Parts for Stieltjes Integrals).** *Let $\alpha : [a, b] \to \mathbb{R}$ be monotonically increasing.*
1. *Every $f \in C([a, b])$ belongs to $\mathcal{R}(\alpha)$.*
2. *(Reduction to Riemann Integral)* *If $\alpha \in C^1([a, b])$ and $f \in \mathcal{R}(\alpha)$, then $f\alpha' \in \mathcal{R}([a, b])$ and $\int_a^b f\,d\alpha = \int_a^b f(x)\alpha'(x)\,dx$.*
3. *(Integration by Parts)* *If $f \in \mathcal{R}(\alpha)$, then $\alpha \in \mathcal{R}(f)$ (in the Riemann–Stieltjes tagged-sum sense) and*
   $$\int_a^b f\,d\alpha + \int_a^b \alpha\,df = f(b)\alpha(b) - f(a)\alpha(a).$$
*References:* [Rudin 1976, Ch. 6, Theorems 6.8 & 6.17]; [Apostol 1974, Ch. 7, Theorems 7.6, 7.8, 7.27].

---


## Chapter 16. Sequences and Series of Functions

### 16.1 Pointwise and Uniform Convergence

**Definition 16.1 (Pointwise Convergence, Uniform Convergence, Supremum Norm).** *Let $E$ be a set and let $f, f_n : E \to \mathbb{R}$ (or $\mathbb{C}$, or a metric space $(Y, d)$) for $n \in \mathbb{N}_{>0}$.*
1. *$(f_n)$ converges **pointwise** to $f$ on $E$ if $\lim_{n \to \infty} f_n(x) = f(x)$ for every $x \in E$.*
2. *$(f_n)$ converges **uniformly** to $f$ on $E$ if*
   $$\lim_{n \to \infty} \sup_{x \in E} |f_n(x) - f(x)| = 0,$$
   *i.e., $\forall \varepsilon > 0\,\exists N \in \mathbb{N}\,\forall n \ge N\,\forall x \in E\,(|f_n(x) - f(x)| < \varepsilon)$. On the space $B(E)$ of bounded scalar functions on $E$, $\|f\|_\infty := \sup_{x \in E} |f(x)|$ defines the **uniform (supremum) norm**, and uniform convergence is convergence in $(B(E), \|\cdot\|_\infty)$.*
*References:* [Rudin 1976, Ch. 7, Definitions 7.1 & 7.7]; [Apostol 1974, Ch. 9]; [Folland 1999, Ch. 0].

**Theorem 16.2 (Uniform Cauchy Criterion and Weierstrass $M$-Test).**
1. *(Uniform Cauchy Criterion)* *A sequence $(f_n)$ of scalar (or complete-metric-space-valued) functions on $E$ converges uniformly on $E$ if and only if $\forall \varepsilon > 0\,\exists N\,\forall m, n \ge N\,\forall x \in E\,(|f_m(x) - f_n(x)| < \varepsilon)$. In particular, $(B(E), \|\cdot\|_\infty)$ and $(C_b(E), \|\cdot\|_\infty)$ are complete metric spaces (Banach spaces).*
2. *(Weierstrass $M$-Test)* *If $f_n : E \to \mathbb{C}$ satisfy $|f_n(x)| \le M_n$ for all $x \in E$ and $\sum_{n=1}^{\infty} M_n < \infty$, then $\sum_{n=1}^{\infty} f_n$ converges uniformly and absolutely on $E$.*

*Proof.* (1) Completeness of $\mathbb{R}$ (or $\mathbb{C}$) yields a pointwise limit $f(x) := \lim_{n \to \infty} f_n(x)$; letting $m \to \infty$ in $|f_m(x) - f_n(x)| < \varepsilon$ gives $|f(x) - f_n(x)| \le \varepsilon$ uniformly for all $x \in E$. (2) Immediate from (1) since $\bigl|\sum_{k=n+1}^m f_k(x)\bigr| \le \sum_{k=n+1}^m M_k \to 0$. $\square$
*References:* [Rudin 1976, Ch. 7, Theorems 7.8, 7.10, 7.15]; [Apostol 1974, Ch. 9, Theorems 9.4 & 9.6].

**Theorem 16.3 (Uniform Convergence and Continuity, Integration, and Differentiation).** *Let $f_n : [a, b] \to \mathbb{R}$.*
1. *(Preservation of Continuity)* *If each $f_n$ is continuous on a metric space $X$ and $f_n \to f$ uniformly on $X$, then $f$ is continuous on $X$.*
2. *(Term-by-Term Integration)* *If $f_n \in \mathcal{R}([a, b])$ and $f_n \to f$ uniformly on $[a, b]$, then $f \in \mathcal{R}([a, b])$ and*
   $$\lim_{n \to \infty} \int_a^b f_n(x)\,dx = \int_a^b f(x)\,dx.$$
3. *(Term-by-Term Differentiation)* *Suppose each $f_n$ is differentiable on $[a, b]$, the sequence $(f_n(x_0))$ converges for at least one point $x_0 \in [a, b]$, and $(f_n')$ converges uniformly on $[a, b]$ to a function $g$. Then $(f_n)$ converges uniformly on $[a, b]$ to a differentiable function $f$, and $f'(x) = g(x) = \lim_{n \to \infty} f_n'(x)$ for all $x \in [a, b]$.*

*Proof outline.* (1) The classic $\varepsilon/3$ estimate: $|f(x) - f(x_0)| \le |f(x) - f_N(x)| + |f_N(x) - f_N(x_0)| + |f_N(x_0) - f(x_0)|$. (2) Set $\varepsilon_n := \|f_n - f\|_\infty \to 0$; then $f_n - \varepsilon_n \le f \le f_n + \varepsilon_n$, giving $0 \le \overline{\int} f - \underline{\int} f \le 2\varepsilon_n(b - a) \to 0$ and $\bigl|\int f_n - \int f\bigr| \le \varepsilon_n(b - a) \to 0$. (3) Apply Lagrange's MVT (Theorem 14.7(2)) to $f_m - f_n$ to show $(f_n)$ is uniformly Cauchy, and apply the MVT again to $(f_m - f_n)$ on $[x, t]$ to control the difference quotients uniformly in $t \neq x$. $\square$
*References:* [Rudin 1976, Ch. 7, Theorems 7.12, 7.16, 7.17]; [Apostol 1974, Ch. 9, Theorems 9.2, 9.8, 9.13].

**Theorem 16.4 (Dini's Theorem).** *Let $K$ be a compact metric space and let $(f_n)$ be a monotone sequence in $C(K, \mathbb{R})$ (i.e., $f_n(x) \ge f_{n+1}(x)$ for all $n, x$, or $f_n \le f_{n+1}$) converging pointwise to a continuous function $f \in C(K, \mathbb{R})$. Then $f_n \to f$ uniformly on $K$.*

*Proof.* Replacing $f_n$ by $|f_n - f|$, assume $f_n \downarrow 0$ pointwise. Given $\varepsilon > 0$, the sets $K_n := \{x \in K : f_n(x) \ge \varepsilon\}$ are closed (hence compact), satisfy $K_{n+1} \subseteq K_n$, and have $\bigcap_{n=1}^{\infty} K_n = \emptyset$. By the finite intersection property of compact sets, $K_N = \emptyset$ for some $N$, so $0 \le f_n(x) < \varepsilon$ for all $n \ge N$ and $x \in K$. $\square$
*References:* [Rudin 1976, Ch. 7, Theorem 7.13]; [Apostol 1974, Ch. 9, Theorem 9.11].

### 16.2 Compactness and Density in Function Spaces

**Definition 16.5 (Equicontinuity and Uniform Boundedness).** *Let $(X, d)$ be a metric space and $\mathcal{F} \subseteq C(X, \mathbb{C})$ a family of functions.*
1. *$\mathcal{F}$ is **pointwise bounded** if $\sup_{f \in \mathcal{F}} |f(x)| < \infty$ for each $x \in X$, and **uniformly bounded** if $\sup_{f \in \mathcal{F}} \|f\|_\infty < \infty$.*
2. *$\mathcal{F}$ is **equicontinuous** on $X$ if for every $x \in X$ and $\varepsilon > 0$ there exists $\delta > 0$ such that $\forall f \in \mathcal{F}\,\forall y \in X\,(d(x, y) < \delta \implies |f(x) - f(y)| < \varepsilon)$ (and **uniformly equicontinuous** if $\delta$ is independent of $x$).*
*References:* [Rudin 1976, Ch. 7, Definitions 7.19 & 7.22]; [Folland 1999, Ch. 4, §4.6].

**Theorem 16.6 (Arzelà–Ascoli Theorem).** *Let $(K, d)$ be a compact metric space. A subset $\mathcal{F} \subseteq (C(K, \mathbb{C}), \|\cdot\|_\infty)$ has compact closure (equivalently, every sequence in $\mathcal{F}$ has a uniformly convergent subsequence in $C(K)$) if and only if $\mathcal{F}$ is pointwise bounded (equivalently, uniformly bounded) and equicontinuous.*

*Proof outline.* ($\Rightarrow$) Compactness in $(C(K), \|\cdot\|_\infty)$ gives total boundedness: covering $\mathcal{F}$ by finitely many $\varepsilon/3$-balls around $g_1, \dots, g_m \in C(K)$ and applying uniform continuity (Theorem 13.13) to each $g_j$ establishes uniform boundedness and equicontinuity. ($\Leftarrow$) Since $K$ is compact, $K$ has a countable dense subset $D = \{x_1, x_2, \dots\}$. Given a sequence $(f_n)$ in $\mathcal{F}$, pointwise boundedness and a Cantor diagonalization yield a subsequence $(f_{n_k})$ converging at every point of $D$. Equicontinuity and compactness of $K$ (covering $K$ by finitely many $\delta$-balls centered at points of $D$) imply $(f_{n_k})$ is uniformly Cauchy on $K$, hence uniformly convergent in $C(K)$. $\square$
*References:* [Rudin 1976, Ch. 7, Theorem 7.25]; [Folland 1999, Ch. 4, Theorem 4.43]; [Apostol 1974, Ch. 9].

**Theorem 16.7 (Stone–Weierstrass Theorem and Weierstrass Approximation Theorem).** *Let $K$ be a compact Hausdorff (in particular, compact metric) space.*
1. *(Real Stone–Weierstrass)* *Let $\mathcal{A} \subseteq C(K, \mathbb{R})$ be a subalgebra that **separates points** ($\forall x \neq y \in K\,\exists f \in \mathcal{A}\,(f(x) \neq f(y))$) and **vanishes nowhere** ($\forall x \in K\,\exists f \in \mathcal{A}\,(f(x) \neq 0)$, e.g., $1 \in \mathcal{A}$). Then $\mathcal{A}$ is dense in $(C(K, \mathbb{R}), \|\cdot\|_\infty)$.*
2. *(Complex Stone–Weierstrass)* *If $\mathcal{A} \subseteq C(K, \mathbb{C})$ is a complex subalgebra that separates points, vanishes nowhere, and is **self-adjoint** ($f \in \mathcal{A} \implies \bar{f} \in \mathcal{A}$), then $\mathcal{A}$ is dense in $(C(K, \mathbb{C}), \|\cdot\|_\infty)$.*
3. *(Weierstrass Approximation Theorem)* *Taking $K = [a, b]$ and $\mathcal{A} = \mathbb{R}[x]$, every continuous function $f \in C([a, b])$ is a uniform limit of polynomials; similarly, every continuous $2\pi$-periodic function is a uniform limit of trigonometric polynomials.*

*Proof outline.* First prove Weierstrass approximation for $|t|$ on $[-1, 1]$ (e.g., via binomial expansion or recursion $P_{n+1}(t) = P_n(t) + \frac{1}{2}(t^2 - P_n(t)^2)$). Consequently, the uniform closure $\overline{\mathcal{A}}$ is closed under $|f|$ and hence under $\max(f, g)$ and $\min(f, g)$ (a lattice). Separation of points and non-vanishing imply that for any $f \in C(K, \mathbb{R})$ and any pair $x, y \in K$, there exists $h_{x,y} \in \mathcal{A}$ matching $f$ at both $x$ and $y$. Compactness of $K$ allows taking a finite maximum over $x$ of finite minima over $y$ of functions $h_{x,y}$ to approximate $f$ within $\varepsilon$ uniformly on $K$. Part (2) follows by applying (1) to the real-valued subalgebra $\mathcal{A} \cap C(K, \mathbb{R})$. $\square$
*References:* [Rudin 1976, Ch. 7, Theorems 7.26, 7.32, 7.33]; [Folland 1999, Ch. 4, Theorems 4.45 & 4.51].

### 16.3 Power Series

**Theorem 16.8 (Cauchy–Hadamard Theorem and Analyticity of Power Series).** *Consider a formal power series $\sum_{n=0}^{\infty} c_n (z - z_0)^n$ ($c_n, z_0 \in \mathbb{C}$) and define its **radius of convergence** $R \in [0, \infty]$ by*
$$\frac{1}{R} := \limsup_{n \to \infty} |c_n|^{1/n}$$
*(with $1/0 := \infty$ and $1/\infty := 0$). Then:*
1. *The series converges absolutely for $|z - z_0| < R$, diverges for $|z - z_0| > R$, and converges uniformly on every closed disk $\overline{B}_r(z_0)$ with $0 < r < R$.*
2. *On the open interval $(x_0 - R, x_0 + R)$ (for real $c_n, x_0$), $f(x) := \sum_{n=0}^{\infty} c_n(x - x_0)^n$ is infinitely differentiable ($C^\infty$), its term-by-term derivative $f'(x) = \sum_{n=1}^{\infty} n c_n(x - x_0)^{n-1}$ has the exact same radius of convergence $R$, and $c_n = f^{(n)}(x_0)/n!$.*
3. *(Identity Theorem for Power Series)* *If $\sum a_n(x - x_0)^n = \sum b_n(x - x_0)^n$ on a set having $x_0$ as a limit point, then $a_n = b_n$ for all $n \ge 0$.*

*Proof outline.* (1) Direct application of Cauchy's Root Test (Theorem 13.5(3)) and the Weierstrass $M$-Test (Theorem 16.2(2)). (2) Since $n^{1/n} \to 1$, $\limsup |n c_n|^{1/n} = 1/R$, so Theorem 16.3(3) applies inductively on every compact subinterval $[x_0 - r, x_0 + r]$. $\square$
*References:* [Rudin 1976, Ch. 3, Theorem 3.39 & Ch. 8, Theorems 8.1, 8.5]; [Apostol 1974, Ch. 9]; [Ahlfors 1979, Ch. 2, §2.1].

**Theorem 16.9 (Abel's Limit Theorem).** *If $\sum_{n=0}^{\infty} c_n$ converges (to $s \in \mathbb{C}$), then $f(x) := \sum_{n=0}^{\infty} c_n x^n$ converges uniformly on $[0, 1]$; in particular,*
$$\lim_{x \to 1^-} \sum_{n=0}^{\infty} c_n x^n = \sum_{n=0}^{\infty} c_n.$$

*Proof.* Set $s_{-1} := 0$ and $s_n := \sum_{k=0}^n c_k$. For $0 \le x < 1$, summation by parts gives $\sum_{n=0}^{\infty} c_n x^n = (1 - x) \sum_{n=0}^{\infty} s_n x^n$. Since $(1 - x)\sum_{n=0}^\infty x^n = 1$, we have $f(x) - s = (1 - x)\sum_{n=0}^\infty (s_n - s)x^n$. Choosing $N$ so $|s_n - s| < \varepsilon/2$ for $n > N$, the tail is bounded by $\varepsilon/2$ while the finite sum $\sum_{n=0}^N |s_n - s|$ is multiplied by $(1 - x) \to 0$ as $x \to 1^-$. $\square$
*References:* [Rudin 1976, Ch. 8, Theorem 8.2]; [Apostol 1974, Ch. 9, Theorem 9.21].

---

## Chapter 17. Multivariable Differential Calculus in $\mathbb{R}^n$

### 17.1 Norms, Linear Operators, and the Fréchet Derivative

**Definition 17.1 (Normed Vector Space and Operator Norm).** *A **norm** on a real (or complex) vector space $V$ is a function $\|\cdot\| : V \to \mathbb{R}_{\ge 0}$ satisfying $\|v\| = 0 \iff v = 0$, $\|\lambda v\| = |\lambda|\|v\|$, and $\|u + v\| \le \|u\| + \|v\|$. For normed spaces $(V, \|\cdot\|_V)$ and $(W, \|\cdot\|_W)$, the **operator norm** of a bounded linear map $A \in \mathcal{L}(V, W)$ is*
$$\|A\|_{\mathrm{op}} := \sup_{\|v\|_V \le 1} \|Av\|_W = \sup_{v \neq 0} \frac{\|Av\|_W}{\|v\|_V}.$$
*References:* [Rudin 1976, Ch. 9, §9.6]; [Folland 1999, Ch. 5, §5.1].

**Theorem 17.2 (Equivalence of Norms on $\mathbb{R}^n$).** *Any two norms $\|\cdot\|_a$ and $\|\cdot\|_b$ on a finite-dimensional real or complex vector space $V$ are **equivalent**: there exist constants $c, C > 0$ such that $c\|v\|_a \le \|v\|_b \le C\|v\|_a$ for all $v \in V$. Consequently, all norms on $\mathbb{R}^n$ induce the same topology, convergence, and completeness, and every linear map $A : \mathbb{R}^n \to \mathbb{R}^m$ is bounded (continuous).*

*Proof.* It suffices to compare an arbitrary norm $\|\cdot\|$ on $\mathbb{R}^n$ with the Euclidean norm $\|\cdot\|_2$. By Cauchy–Schwarz, $\|x\| = \bigl\|\sum x_i e_i\bigr\| \le \bigl(\sum \|e_i\|^2\bigr)^{1/2} \|x\|_2 = C\|x\|_2$, so $x \mapsto \|x\|$ is continuous with respect to $\|\cdot\|_2$. By Heine–Borel (Theorem 12.11) and the Extreme Value Theorem (Theorem 13.10), $\|\cdot\|$ attains a strictly positive minimum $c > 0$ on the compact unit sphere $S^{n-1} = \{x : \|x\|_2 = 1\}$; homogeneity gives $\|x\| \ge c\|x\|_2$ for all $x \in \mathbb{R}^n$. $\square$
*References:* [Folland 1999, Ch. 5, §5.1]; [Rudin 1976, Ch. 9].

**Definition 17.3 (Fréchet Derivative and Jacobian Matrix).** *Let $U \subseteq \mathbb{R}^n$ be open, $f : U \to \mathbb{R}^m$, and $a \in U$. The map $f$ is **(Fréchet) differentiable at $a$** if there exists a linear transformation $Df(a) \in \mathcal{L}(\mathbb{R}^n, \mathbb{R}^m)$ (the **total derivative** or **differential** of $f$ at $a$) such that*
$$\lim_{h \to 0} \frac{\|f(a + h) - f(a) - Df(a)(h)\|}{\|h\|} = 0.$$
*If $Df(a)$ exists, it is unique, $f$ is continuous at $a$, all partial derivatives $\frac{\partial f_i}{\partial x_j}(a)$ exist, and the matrix of $Df(a)$ in the standard bases is the $m \times n$ **Jacobian matrix** $J_f(a) = \left[\frac{\partial f_i}{\partial x_j}(a)\right]_{1 \le i \le m,\, 1 \le j \le n}$. When $m = 1$, the transpose vector $\nabla f(a) := \bigl(\frac{\partial f}{\partial x_1}(a), \dots, \frac{\partial f}{\partial x_n}(a)\bigr)$ is the **gradient** of $f$ at $a$.*
*References:* [Rudin 1976, Ch. 9, Definition 9.11 & Theorem 9.17]; [Apostol 1974, Ch. 12].

**Theorem 17.4 (Multivariable Chain Rule and Mean Value Inequality).**
1. *(Chain Rule)* *Let $U \subseteq \mathbb{R}^n$ and $V \subseteq \mathbb{R}^m$ be open, $f : U \to V$ differentiable at $a \in U$, and $g : V \to \mathbb{R}^p$ differentiable at $b := f(a) \in V$. Then $g \circ f$ is differentiable at $a$, and*
   $$D(g \circ f)(a) = Dg(f(a)) \circ Df(a).$$
2. *(Mean Value Inequality)* *Let $U \subseteq \mathbb{R}^n$ be open and convex, and let $f : U \to \mathbb{R}^m$ be differentiable on $U$ with $\sup_{x \in U} \|Df(x)\|_{\mathrm{op}} \le M < \infty$. Then for all $a, b \in U$,*
   $$\|f(b) - f(a)\|_2 \le M \|b - a\|_2.$$

*Proof outline.* (1) Write $f(a+h) - f(a) = A h + r_1(h)$ and $g(b+k) - g(b) = B k + r_2(k)$ with $r_1(h) = o(\|h\|), r_2(k) = o(\|k\|)$; substituting $k = f(a+h) - f(a) = O(\|h\|)$ gives $g(f(a+h)) - g(f(a)) = B A h + o(\|h\|)$. (2) Fix $a, b \in U$ and let $v := f(b) - f(a)$. Apply the 1D Mean Value Theorem (Theorem 14.7(2)) to $\varphi(t) := \langle v,\, f((1 - t)a + tb) \rangle$ on $[0, 1]$: by (1) and Cauchy–Schwarz, $\|v\|_2^2 = \varphi(1) - \varphi(0) = \varphi'(c) = \langle v,\, Df(x_c)(b - a) \rangle \le \|v\|_2 M \|b - a\|_2$. $\square$
*References:* [Rudin 1976, Ch. 9, Theorems 9.15 & 9.19]; [Apostol 1974, Ch. 12, Theorems 12.7 & 12.9].

**Theorem 17.5 (Continuous Partial Derivatives Imply Differentiability).** *Let $U \subseteq \mathbb{R}^n$ be open and $f : U \to \mathbb{R}^m$. Then $f \in C^1(U, \mathbb{R}^m)$ (meaning $x \mapsto Df(x)$ exists and is continuous on $U$) if and only if all partial derivatives $\frac{\partial f_i}{\partial x_j}$ exist and are continuous on $U$.*

*Proof outline.* Reducing to each coordinate $f_i$, telescope $f_i(a + h) - f_i(a)$ along the $n$ coordinate axes and apply the 1D Mean Value Theorem on each segment; continuity of $\frac{\partial f_i}{\partial x_j}$ at $a$ makes the remainder $o(\|h\|)$. $\square$
*References:* [Rudin 1976, Ch. 9, Theorem 9.21]; [Apostol 1974, Ch. 12, Theorem 12.11].

**Theorem 17.6 (Schwarz's / Clairaut's Theorem on Mixed Partials).** *Let $U \subseteq \mathbb{R}^n$ be open and $f : U \to \mathbb{R}$. If $\frac{\partial f}{\partial x_i}$, $\frac{\partial f}{\partial x_j}$, and $\frac{\partial^2 f}{\partial x_i \partial x_j}$ exist on $U$ and $\frac{\partial^2 f}{\partial x_i \partial x_j}$ is continuous at $a \in U$, then $\frac{\partial^2 f}{\partial x_j \partial x_i}(a)$ exists and equals $\frac{\partial^2 f}{\partial x_i \partial x_j}(a)$. In particular, for $f \in C^2(U)$, the **Hessian matrix** $H_f(a) = \left[\frac{\partial^2 f}{\partial x_i \partial x_j}(a)\right]$ is symmetric.*

*Proof outline.* Restrict to the $(x_i, x_j)$-plane and apply the 1D Mean Value Theorem twice to the rectangular difference $\Delta(h, k) := f(a_i+h, a_j+k) - f(a_i+h, a_j) - f(a_i, a_j+k) + f(a_i, a_j)$ to write $\Delta(h, k) = hk \, \partial_i \partial_j f(a_i + \theta_1 h, a_j + \theta_2 k)$ with $\theta_1, \theta_2 \in (0, 1)$; let $k \to 0$ then $h \to 0$ using continuity at $a$. $\square$
*References:* [Rudin 1976, Ch. 9, Theorem 9.41]; [Apostol 1974, Ch. 12, Theorem 12.13].

**Theorem 17.7 (Multivariable Taylor's Theorem).** *Using multi-index notation $\alpha = (\alpha_1, \dots, \alpha_n) \in \mathbb{N}^n$, $|\alpha| := \sum \alpha_i$, $\alpha! := \prod \alpha_i!$, $h^\alpha := \prod h_i^{\alpha_i}$, and $\partial^\alpha f := \frac{\partial^{|\alpha|} f}{\partial x_1^{\alpha_1} \cdots \partial x_n^{\alpha_n}}$: if $f \in C^{k+1}(U, \mathbb{R})$ on an open set $U \subseteq \mathbb{R}^n$ containing the line segment from $a$ to $a + h$, then there exists $\theta \in (0, 1)$ such that*
$$f(a + h) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(a)}{\alpha!} h^\alpha + \sum_{|\alpha| = k+1} \frac{\partial^\alpha f(a + \theta h)}{\alpha!} h^\alpha.$$

*Proof.* Apply 1D Taylor's Theorem (Theorem 14.10(2)) to $g(t) := f(a + th)$ on $[0, 1]$, computing $g^{(m)}(t) = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \partial^\alpha f(a + th) h^\alpha$ via the Chain Rule and Theorem 17.6. $\square$
*References:* [Apostol 1974, Ch. 12, Theorem 12.14]; [Folland 1999, Ch. 0].

### 17.2 Inverse Function, Implicit Function, and Rank Theorems

**Theorem 17.8 (Inverse Function Theorem).** *Let $U \subseteq \mathbb{R}^n$ be open, $f \in C^1(U, \mathbb{R}^n)$ (or $C^k$, $1 \le k \le \infty$), and $a \in U$. If the derivative $Df(a) \in \mathcal{L}(\mathbb{R}^n, \mathbb{R}^n)$ is invertible (equivalently, $\det J_f(a) \neq 0$), then there exist open neighborhoods $V \subseteq U$ of $a$ and $W \subseteq \mathbb{R}^n$ of $b := f(a)$ such that:*
1. *$f|_V : V \to W$ is a bijection with inverse $f^{-1} \in C^1(W, V)$ (resp. $C^k(W, V)$);*
2. *For every $y = f(x) \in W$, $D(f^{-1})(y) = \bigl(Df(x)\bigr)^{-1}$.*

*Proof outline.* Set $A := Df(a)$. Replacing $f$ by $A^{-1} \circ f$ if desired (or working directly with $A$), choose a closed ball $\overline{B}_r(a) \subseteq U$ on which $\|I - A^{-1} Df(x)\|_{\mathrm{op}} \le \frac{1}{2}$ (by continuity of $Df$). For each $y$ sufficiently close to $f(a)$, the map $\Phi_y(x) := x + A^{-1}(y - f(x))$ is a contraction on $\overline{B}_r(a)$ with constant $\frac{1}{2}$ (by the Mean Value Inequality, Theorem 17.4(2)). By the Banach Fixed-Point Theorem (Theorem 13.14), $\Phi_y$ has a unique fixed point $x = f^{-1}(y) \in \overline{B}_r(a)$. Continuity, differentiability, and the derivative formula follow from the Lipschitz bound $\|x_1 - x_2\| \le 2\|A^{-1}\|\|f(x_1) - f(x_2)\|$ and continuity of matrix inversion on $\mathrm{GL}_n(\mathbb{R})$. $\square$
*References:* [Rudin 1976, Ch. 9, Theorem 9.24]; [Apostol 1974, Ch. 13, Theorem 13.6].

**Theorem 17.9 (Implicit Function Theorem).** *Let $U \subseteq \mathbb{R}^n \times \mathbb{R}^m$ be open, let $F \in C^1(U, \mathbb{R}^m)$ (or $C^k$), and let $(a, b) \in U$ satisfy $F(a, b) = 0$. Denote by $D_y F(a, b) \in \mathcal{L}(\mathbb{R}^m, \mathbb{R}^m)$ the partial differential with respect to the second variable $y \in \mathbb{R}^m$. If $D_y F(a, b)$ is invertible, then there exist open neighborhoods $V \subseteq \mathbb{R}^n$ of $a$ and $W \subseteq \mathbb{R}^m$ of $b$ with $V \times W \subseteq U$, and a unique function $g \in C^1(V, W)$ (resp. $C^k$) such that:*
1. *For all $(x, y) \in V \times W$, $F(x, y) = 0 \iff y = g(x)$ (in particular $g(a) = b$);*
2. *For all $x \in V$, $Dg(x) = -\bigl(D_y F(x, g(x))\bigr)^{-1} \circ D_x F(x, g(x))$.*

*Proof.* Define $\Psi : U \to \mathbb{R}^n \times \mathbb{R}^m$ by $\Psi(x, y) := (x, F(x, y))$. Its Jacobian matrix at $(a, b)$ is block lower-triangular with blocks $I_n$ and $D_y F(a, b)$, hence invertible. Apply the Inverse Function Theorem (Theorem 17.8) to $\Psi$ near $(a, b)$: its local inverse has the form $\Psi^{-1}(x, z) = (x, h(x, z))$, and setting $g(x) := h(x, 0)$ satisfies $F(x, g(x)) = 0$. Differentiating $F(x, g(x)) = 0$ via the Chain Rule yields (2). $\square$
*References:* [Rudin 1976, Ch. 9, Theorem 9.28]; [Apostol 1974, Ch. 13, Theorem 13.7].

**Theorem 17.10 (Constant Rank Theorem).** *Let $U \subseteq \mathbb{R}^n$ be open and $f \in C^1(U, \mathbb{R}^m)$ (or $C^k$). If $\operatorname{rank} Df(x) = r$ is constant for all $x \in U$, then around every $a \in U$ there exist local $C^1$ (resp. $C^k$) diffeomorphisms $\varphi$ near $a$ in $\mathbb{R}^n$ and $\psi$ near $f(a)$ in $\mathbb{R}^m$ such that*
$$(\psi \circ f \circ \varphi^{-1})(x_1, \dots, x_n) = (x_1, \dots, x_r, 0, \dots, 0).$$
*References:* [Rudin 1976, Ch. 9, Theorem 9.32].

**Theorem 17.11 (Lagrange Multipliers Theorem).** *Let $U \subseteq \mathbb{R}^n$ be open, $f \in C^1(U, \mathbb{R})$, and $g = (g_1, \dots, g_m) \in C^1(U, \mathbb{R}^m)$ with $m < n$. Suppose $a \in M := \{x \in U : g(x) = 0\}$ is a local extremum of $f|_M$, and $Dg(a) : \mathbb{R}^n \to \mathbb{R}^m$ is surjective (i.e., the gradients $\nabla g_1(a), \dots, \nabla g_m(a)$ are linearly independent). Then there exist unique scalars $\lambda_1, \dots, \lambda_m \in \mathbb{R}$ (the **Lagrange multipliers**) such that*
$$\nabla f(a) = \sum_{j=1}^{m} \lambda_j \nabla g_j(a).$$

*Proof outline.* By the Implicit Function Theorem (Theorem 17.9), near $a$ the constraint manifold $M$ is locally the graph of a $C^1$ map whose tangent space at $a$ is $\ker Dg(a)$. Stationarity of $f|_M$ at $a$ implies $Df(a)(v) = 0$ for all $v \in \ker Dg(a)$, i.e., $\nabla f(a) \in (\ker Dg(a))^\perp = \operatorname{span}\{\nabla g_1(a), \dots, \nabla g_m(a)\}$. $\square$
*References:* [Apostol 1974, Ch. 13]; [Rudin 1976, Ch. 9].

---

## Chapter 18. Measure Theory and Lebesgue Integration

Riemann integration suffers from severe limitations with respect to limits of functions and completeness of function spaces. Henri Lebesgue's theory (1902) replaces partitions of the domain by partitions of the range via $\sigma$-additive measures, yielding powerful convergence theorems and complete $L^p$ spaces.

### 18.1 $\sigma$-Algebras, Measures, and Lebesgue Measure

**Definition 18.1 ($\sigma$-Algebra, Borel Sets, Measure Space).** *Let $X$ be a set.*
1. *A collection $\mathcal{M} \subseteq \mathcal{P}(X)$ is a **$\sigma$-algebra** on $X$ if: (i) $\emptyset \in \mathcal{M}$; (ii) $E \in \mathcal{M} \implies X \setminus E \in \mathcal{M}$; (iii) $\{E_n\}_{n=1}^\infty \subseteq \mathcal{M} \implies \bigcup_{n=1}^\infty E_n \in \mathcal{M}$. The pair $(X, \mathcal{M})$ is a **measurable space**. For a metric/topological space $X$, the **Borel $\sigma$-algebra** $\mathcal{B}(X)$ is the smallest $\sigma$-algebra containing all open subsets of $X$.*
2. *A **(positive) measure** on $(X, \mathcal{M})$ is a map $\mu : \mathcal{M} \to [0, \infty]$ such that $\mu(\emptyset) = 0$ and $\mu$ is **countably additive**: for any sequence $\{E_n\}_{n=1}^\infty \subseteq \mathcal{M}$ of pairwise disjoint sets, $\mu\!\left(\bigcup_{n=1}^\infty E_n\right) = \sum_{n=1}^\infty \mu(E_n)$. The triple $(X, \mathcal{M}, \mu)$ is a **measure space**.*
3. *$\mu$ is **finite** if $\mu(X) < \infty$, **$\sigma$-finite** if $X = \bigcup_{n=1}^\infty E_n$ with $\mu(E_n) < \infty$, and **complete** if every subset of a null set ($N \in \mathcal{M}$ with $\mu(N) = 0$) belongs to $\mathcal{M}$.*
*References:* [Folland 1999, Ch. 1, §§1.2–1.3]; [Rudin 1987, Ch. 1, §1.16]; [Stein–Shakarchi 2005, Ch. 6].

Every measure satisfies monotonicity, countable subadditivity, continuity from below ($\mu(\bigcup E_n) = \lim \mu(E_n)$ for $E_1 \subseteq E_2 \subseteq \dots$), and continuity from above ($\mu(\bigcap E_n) = \lim \mu(E_n)$ for $E_1 \supseteq E_2 \supseteq \dots$ provided $\mu(E_1) < \infty$).

**Definition 18.2 (Outer Measure and Carathéodory Measurability).** *An **outer measure** on $X$ is a map $\mu^* : \mathcal{P}(X) \to [0, \infty]$ satisfying $\mu^*(\emptyset) = 0$, monotonicity ($A \subseteq B \implies \mu^*(A) \le \mu^*(B)$), and countable subadditivity ($\mu^*(\bigcup_{n=1}^\infty A_n) \le \sum_{n=1}^\infty \mu^*(A_n)$). A subset $E \subseteq X$ is **$\mu^*$-measurable** (in the sense of Carathéodory) if for every test set $A \subseteq X$,*
$$\mu^*(A) = \mu^*(A \cap E) + \mu^*(A \setminus E).$$
*References:* [Folland 1999, Ch. 1, §1.4]; [Stein–Shakarchi 2005, Ch. 6].

**Theorem 18.3 (Carathéodory Extension Theorem).**
1. *For any outer measure $\mu^*$ on $X$, the collection $\mathcal{M}$ of all $\mu^*$-measurable sets is a $\sigma$-algebra, and the restriction $\mu := \mu^*|_{\mathcal{M}}$ is a complete measure.*
2. *If $\mathcal{A} \subseteq \mathcal{P}(X)$ is an algebra of sets and $\mu_0 : \mathcal{A} \to [0, \infty]$ is a countably additive **premeasure**, then $\mu^*(E) := \inf\bigl\{\sum_{n=1}^\infty \mu_0(A_n) : A_n \in \mathcal{A},\, E \subseteq \bigcup_{n=1}^\infty A_n\bigr\}$ defines an outer measure whose restriction $\mu$ to $\mathcal{M} \supseteq \sigma(\mathcal{A})$ extends $\mu_0$. If $\mu_0$ is $\sigma$-finite, the extension to $\sigma(\mathcal{A})$ is unique.*
*References:* [Folland 1999, Ch. 1, Theorems 1.11 & 1.14]; [Stein–Shakarchi 2005, Ch. 6, Theorem 1.1].

**Theorem 18.4 (Lebesgue Measure on $\mathbb{R}^n$).** *Define Lebesgue outer measure on $\mathbb{R}^n$ by covering $E \subseteq \mathbb{R}^n$ with countable families of open (or closed) boxes $Q_k = \prod_{i=1}^n (a_{k,i}, b_{k,i})$ of volume $|Q_k| := \prod_{i=1}^n (b_{k,i} - a_{k,i})$:*
$$m^*(E) := \inf\left\{\sum_{k=1}^{\infty} |Q_k| : E \subseteq \bigcup_{k=1}^{\infty} Q_k\right\}.$$
*By Theorem 18.3, $m^*$ restricts to a complete, $\sigma$-finite, translation-invariant measure $m$ (**Lebesgue measure**) on the $\sigma$-algebra $\mathcal{L}(\mathbb{R}^n) \supseteq \mathcal{B}(\mathbb{R}^n)$ of **Lebesgue measurable sets**, satisfying:*
1. *$m(Q) = |Q|$ for every box $Q$, and $m(T(E)) = |\det T|\, m(E)$ for every linear transformation $T : \mathbb{R}^n \to \mathbb{R}^n$;*
2. *(Regularity)* *For every $E \in \mathcal{L}(\mathbb{R}^n)$, $m(E) = \inf\{m(U) : E \subseteq U \text{ open}\} = \sup\{m(K) : K \subseteq E \text{ compact}\}$;*
3. *Up to a positive constant factor, $m$ is the unique translation-invariant Borel measure on $\mathbb{R}^n$ that is finite on compact sets.*
*References:* [Folland 1999, Ch. 1, §1.5 & Ch. 2, Theorem 2.44]; [Stein–Shakarchi 2005, Ch. 1, §§1–3]; [Rudin 1987, Ch. 2, Theorem 2.20].

**Theorem 18.5 (Vitali's Non-Measurable Set).** *(Assuming $\mathsf{AC}$) There exist subsets of $\mathbb{R}$ that are not Lebesgue measurable: $\mathcal{L}(\mathbb{R}) \subsetneq \mathcal{P}(\mathbb{R})$.*

*Proof.* Define $x \sim y \iff x - y \in \mathbb{Q}$ on $[0, 1]$. Using $\mathsf{AC}$ (Axiom 1.12), choose one representative from each equivalence class to form $V \subseteq [0, 1]$. Let $\{q_k\}_{k=1}^\infty$ enumerate $\mathbb{Q} \cap [-1, 1]$. The translates $V + q_k$ are pairwise disjoint and satisfy $[0, 1] \subseteq \bigcup_{k=1}^\infty (V + q_k) \subseteq [-1, 2]$. If $V \in \mathcal{L}(\mathbb{R})$, countable additivity and translation invariance would give $1 \le \sum_{k=1}^\infty m(V) \le 3$, impossible whether $m(V) = 0$ (sum $= 0$) or $m(V) > 0$ (sum $= \infty$). $\square$
*References:* [Folland 1999, Ch. 1, §1.1]; [Stein–Shakarchi 2005, Ch. 1, §5]; [Rudin 1987, Ch. 2].

### 18.2 Measurable Functions and Modes of Convergence

**Definition 18.6 (Measurable Function, Simple Function, Almost Everywhere).** *Let $(X, \mathcal{M}, \mu)$ be a measure space.*
1. *A function $f : X \to \overline{\mathbb{R}}$ (or $\mathbb{C}$) is **$\mathcal{M}$-measurable** if $f^{-1}[B] \in \mathcal{M}$ for every Borel set $B$ (equivalently for real/extended-real $f$, $\{x \in X : f(x) > a\} \in \mathcal{M}$ for all $a \in \mathbb{R}$).*
2. *A **simple function** is a measurable function taking finitely many values, written in canonical form $\varphi = \sum_{k=1}^m c_k \mathbf{1}_{E_k}$ where $\mathbf{1}_{E}$ is the indicator function of $E \in \mathcal{M}$.*
3. *A property holds **$\mu$-almost everywhere** ($\mu$-a.e.) if the set of points where it fails is contained in a set $N \in \mathcal{M}$ with $\mu(N) = 0$.*
*References:* [Folland 1999, Ch. 2, §2.1]; [Rudin 1987, Ch. 1, §§1.3–1.17]; [Stein–Shakarchi 2005, Ch. 1, §4].

**Theorem 18.7 (Simple Function Approximation).** *If $f : X \to [0, \infty]$ is measurable, there exists a sequence $(\varphi_n)$ of nonnegative measurable simple functions such that $0 \le \varphi_1 \le \varphi_2 \le \dots \le f$ and $\varphi_n(x) \to f(x)$ for every $x \in X$ (and uniformly on any set where $f$ is bounded). For complex measurable $f$, there exist simple functions $\varphi_n \to f$ pointwise with $|\varphi_n| \le |f|$.*

*Proof.* Set $\varphi_n(x) := \sum_{k=0}^{n 2^n - 1} \frac{k}{2^n} \mathbf{1}_{\{k 2^{-n} \le f < (k+1)2^{-n}\}}(x) + n \mathbf{1}_{\{f \ge n\}}(x)$, which increases monotonically to $f$ pointwise and satisfies $0 \le f - \varphi_n \le 2^{-n}$ wherever $f \le n$. $\square$
*References:* [Folland 1999, Ch. 2, Theorem 2.10]; [Rudin 1987, Ch. 1, Theorem 1.17]; [Stein–Shakarchi 2005, Ch. 1, Theorem 4.3].

**Theorem 18.8 (Egorov's Theorem).** *Let $(X, \mathcal{M}, \mu)$ be a finite measure space ($\mu(X) < \infty$) and let $f_n, f : X \to \mathbb{C}$ be measurable functions such that $f_n \to f$ $\mu$-a.e. Then for every $\varepsilon > 0$, there exists $E \in \mathcal{M}$ with $\mu(X \setminus E) < \varepsilon$ such that $f_n \to f$ uniformly on $E$.*

*Proof.* Discarding a null set, assume $f_n \to f$ everywhere. For integers $k, m \ge 1$, set $A_{k,m} := \bigcup_{n=m}^\infty \{x \in X : |f_n(x) - f(x)| \ge 1/k\}$. For each fixed $k$, $A_{k,1} \supseteq A_{k,2} \supseteq \dots$ and $\bigcap_{m=1}^\infty A_{k,m} = \emptyset$. Since $\mu(X) < \infty$, continuity from above gives $\lim_{m \to \infty} \mu(A_{k,m}) = 0$, so choose $m_k$ with $\mu(A_{k, m_k}) < \varepsilon 2^{-k}$. Setting $E := X \setminus \bigcup_{k=1}^\infty A_{k, m_k}$ gives $\mu(X \setminus E) < \varepsilon$ and $|f_n(x) - f(x)| < 1/k$ for all $x \in E$ and $n \ge m_k$. $\square$
*References:* [Folland 1999, Ch. 2, Theorem 2.33]; [Stein–Shakarchi 2005, Ch. 1, Theorem 4.4]; [Rudin 1987, Ch. 3, Exercise 16].

**Theorem 18.9 (Lusin's Theorem).** *Let $f : E \to \mathbb{C}$ be Lebesgue measurable on $E \in \mathcal{L}(\mathbb{R}^n)$ with $m(E) < \infty$ (or more generally on a Radon measure space). Then for every $\varepsilon > 0$, there exists a compact set $K \subseteq E$ with $m(E \setminus K) < \varepsilon$ such that the restriction $f|_K$ is continuous (and by the Tietze Extension Theorem, $f|_K$ extends to a continuous function $g \in C_c(\mathbb{R}^n)$ agreeing with $f$ on $K$).*
*References:* [Rudin 1987, Ch. 2, Theorem 2.24]; [Folland 1999, Ch. 7, Theorem 7.10]; [Stein–Shakarchi 2005, Ch. 1, Theorem 4.5].

**Definition 18.10 (Convergence in Measure).** *A sequence of measurable functions $f_n : X \to \mathbb{C}$ **converges in measure** to $f$ if for every $\delta > 0$, $\lim_{n \to \infty} \mu(\{x \in X : |f_n(x) - f(x)| \ge \delta\}) = 0$.*
*References:* [Folland 1999, Ch. 2, §2.4].

**Theorem 18.11 (Riesz's Subsequence Theorem).** *If $f_n \to f$ in measure (in particular, if $f_n \to f$ in $L^p(\mu)$ for $1 \le p < \infty$, by Chebyshev's inequality), then there exists a subsequence $(f_{n_k})$ such that $f_{n_k} \to f$ $\mu$-a.e.*

*Proof.* Choose $n_1 < n_2 < \dots$ such that $E_k := \{|f_{n_k} - f| \ge 2^{-k}\}$ satisfies $\mu(E_k) < 2^{-k}$. By the **Borel–Cantelli Lemma**, since $\sum_{k=1}^\infty \mu(E_k) < \infty$, the set $E := \limsup_{k \to \infty} E_k = \bigcap_{m=1}^\infty \bigcup_{k=m}^\infty E_k$ has $\mu(E) = 0$. For every $x \notin E$, $|f_{n_k}(x) - f(x)| < 2^{-k}$ for all sufficiently large $k$, hence $f_{n_k}(x) \to f(x)$. $\square$
*References:* [Folland 1999, Ch. 2, Theorem 2.30]; [Rudin 1987, Ch. 3, Theorem 3.12].

### 18.3 The Lebesgue Integral and Convergence Theorems

**Definition 18.12 (The Lebesgue Integral).** *Let $(X, \mathcal{M}, \mu)$ be a measure space.*
1. *For a nonnegative simple function $\varphi = \sum_{k=1}^m c_k \mathbf{1}_{E_k}$ ($c_k \ge 0$), define $\int_X \varphi \, d\mu := \sum_{k=1}^m c_k \mu(E_k) \in [0, \infty]$ (with convention $0 \cdot \infty := 0$).*
2. *For any measurable $f : X \to [0, \infty]$, define*
   $$\int_X f \, d\mu := \sup\left\{\int_X \varphi \, d\mu : 0 \le \varphi \le f,\; \varphi \text{ simple}\right\} \in [0, \infty].$$
3. *A measurable function $f : X \to \mathbb{R}$ is **integrable** ($f \in L^1(\mu)$) if $\int_X |f| \, d\mu < \infty$, in which case $\int_X f \, d\mu := \int_X f^+ \, d\mu - \int_X f^- \, d\mu$ where $f^\pm := \max(\pm f, 0)$; for $f : X \to \mathbb{C}$, $f \in L^1(\mu)$ iff $\int_X |f| \, d\mu < \infty$, with $\int_X f \, d\mu := \int_X \operatorname{Re}(f)\,d\mu + i \int_X \operatorname{Im}(f)\,d\mu$.*
*References:* [Folland 1999, Ch. 2, §§2.2–2.3]; [Rudin 1987, Ch. 1, §§1.23–1.31]; [Stein–Shakarchi 2005, Ch. 2].

**Theorem 18.13 (Monotone Convergence Theorem, Beppo Levi).** *Let $(f_n)$ be a sequence of measurable functions $X \to [0, \infty]$ such that $0 \le f_1 \le f_2 \le \dots$ pointwise (or $\mu$-a.e.) and $f(x) := \lim_{n \to \infty} f_n(x)$. Then*
$$\lim_{n \to \infty} \int_X f_n \, d\mu = \int_X f \, d\mu.$$
*Consequently, for any sequence $(g_n)$ of nonnegative measurable functions, $\int_X \sum_{n=1}^\infty g_n \, d\mu = \sum_{n=1}^\infty \int_X g_n \, d\mu$.*

*Proof.* Monotonicity gives $\lim \int f_n \le \int f$. For the reverse inequality, fix any simple function $0 \le \varphi \le f$ and any $c \in (0, 1)$, and set $E_n := \{x \in X : f_n(x) \ge c\varphi(x)\}$. Then $E_1 \subseteq E_2 \subseteq \dots$ and $\bigcup_{n=1}^\infty E_n = X$. Continuity of the measure $E \mapsto \int_E \varphi \, d\mu$ from below yields
$$\lim_{n \to \infty} \int_X f_n \, d\mu \ge \lim_{n \to \infty} \int_{E_n} c\varphi \, d\mu = c \int_X \varphi \, d\mu.$$
Letting $c \to 1^-$ and taking the supremum over all simple $0 \le \varphi \le f$ gives $\lim \int f_n \ge \int f$. $\square$
*References:* [Folland 1999, Ch. 2, Theorem 2.14]; [Rudin 1987, Ch. 1, Theorem 1.26]; [Stein–Shakarchi 2005, Ch. 2, §1].

**Lemma 18.14 (Fatou's Lemma).** *For any sequence $(f_n)$ of measurable functions $X \to [0, \infty]$,*
$$\int_X \left(\liminf_{n \to \infty} f_n\right) d\mu \le \liminf_{n \to \infty} \int_X f_n \, d\mu.$$

*Proof.* Set $g_k := \inf_{n \ge k} f_n \ge 0$. Then $g_k \uparrow \liminf_{n \to \infty} f_n$, and $g_k \le f_n$ for all $n \ge k$, so $\int g_k \, d\mu \le \inf_{n \ge k} \int f_n \, d\mu$. Applying Theorem 18.13 to $(g_k)$ yields $\int (\liminf f_n)\,d\mu = \lim_{k \to \infty} \int g_k \, d\mu \le \liminf_{n \to \infty} \int f_n \, d\mu$. $\square$
*References:* [Folland 1999, Ch. 2, Lemma 2.18]; [Rudin 1987, Ch. 1, Lemma 1.28]; [Stein–Shakarchi 2005, Ch. 2, §1].

**Theorem 18.15 (Lebesgue's Dominated Convergence Theorem).** *Let $(f_n)$ be a sequence of measurable complex-valued functions on $(X, \mathcal{M}, \mu)$ such that $f_n \to f$ $\mu$-a.e., and suppose there exists a nonnegative integrable dominating function $g \in L^1(\mu)$ such that $|f_n| \le g$ $\mu$-a.e. for every $n \ge 1$. Then $f \in L^1(\mu)$, $\lim_{n \to \infty} \int_X |f_n - f|\,d\mu = 0$, and*
$$\lim_{n \to \infty} \int_X f_n \, d\mu = \int_X f \, d\mu.$$

*Proof.* Clearly $|f| \le g$ $\mu$-a.e., so $f \in L^1(\mu)$ and $2g - |f_n - f| \ge 0$ $\mu$-a.e. Applying Fatou's Lemma (Lemma 18.14) to $2g - |f_n - f|$ yields
$$\int_X 2g \, d\mu \le \liminf_{n \to \infty} \int_X (2g - |f_n - f|)\,d\mu = \int_X 2g \, d\mu - \limsup_{n \to \infty} \int_X |f_n - f|\,d\mu.$$
Because $\int 2g \, d\mu < \infty$, subtracting it gives $\limsup \int |f_n - f|\,d\mu \le 0$, hence $\int |f_n - f|\,d\mu \to 0$ and $\bigl|\int f_n - \int f\bigr| \le \int |f_n - f| \to 0$. $\square$
*References:* [Folland 1999, Ch. 2, Theorem 2.24]; [Rudin 1987, Ch. 1, Theorem 1.34]; [Stein–Shakarchi 2005, Ch. 2, §1].

Furthermore, every Riemann integrable function $f \in \mathcal{R}([a, b])$ belongs to $L^1([a, b], m)$ and its Riemann and Lebesgue integrals coincide (proved by applying Dominated Convergence to the step functions from upper and lower Darboux partitions).

**Theorem 18.16 (Fubini–Tonelli Theorem).** *Let $(X, \mathcal{M}, \mu)$ and $(Y, \mathcal{N}, \nu)$ be $\sigma$-finite measure spaces, and let $\mu \times \nu$ be the unique product measure on $(X \times Y, \mathcal{M} \otimes \mathcal{N})$ satisfying $(\mu \times \nu)(A \times B) = \mu(A)\nu(B)$.*
1. *(Tonelli's Theorem)* *If $f : X \times Y \to [0, \infty]$ is $\mathcal{M} \otimes \mathcal{N}$-measurable, then $x \mapsto \int_Y f(x, y)\,d\nu(y)$ is $\mathcal{M}$-measurable, $y \mapsto \int_X f(x, y)\,d\mu(x)$ is $\mathcal{N}$-measurable, and*
   $$\int_{X \times Y} f \, d(\mu \times \nu) = \int_X \left(\int_Y f(x, y)\,d\nu(y)\right) d\mu(x) = \int_Y \left(\int_X f(x, y)\,d\mu(x)\right) d\nu(y).$$
2. *(Fubini's Theorem)* *If $f \in L^1(\mu \times \nu)$ is complex-valued, then $f(x, \cdot) \in L^1(\nu)$ for $\mu$-a.e. $x$, $f(\cdot, y) \in L^1(\mu)$ for $\nu$-a.e. $y$, the iterated integrals define functions in $L^1(\mu)$ and $L^1(\nu)$ respectively, and the same double equality of integrals holds.*
*(Analogous statements hold for the completed product measure, in particular for Lebesgue measure on $\mathbb{R}^{n+m} = \mathbb{R}^n \times \mathbb{R}^m$.)*
*References:* [Folland 1999, Ch. 2, Theorem 2.37]; [Rudin 1987, Ch. 8, Theorem 8.8]; [Stein–Shakarchi 2005, Ch. 2, Theorems 3.1–3.2].

### 18.4 $L^p$ Spaces and Inequalities

**Definition 18.17 ($L^p$ Spaces).** *Let $(X, \mathcal{M}, \mu)$ be a measure space. Identifying measurable functions that agree $\mu$-a.e., define for $1 \le p < \infty$:*
$$\|f\|_p := \left(\int_X |f|^p \, d\mu\right)^{1/p}, \qquad L^p(X, \mu) := \bigl\{f : X \to \mathbb{C} \text{ measurable} : \|f\|_p < \infty\bigr\} / {\sim_{\text{a.e.}}},$$
*and for $p = \infty$, the **essential supremum** norm*
$$\|f\|_\infty := \inf\bigl\{M \ge 0 : \mu(\{|f| > M\}) = 0\bigr\}, \qquad L^\infty(X, \mu) := \bigl\{f \text{ measurable} : \|f\|_\infty < \infty\bigr\} / {\sim_{\text{a.e.}}}.$$
*References:* [Folland 1999, Ch. 6, §6.1]; [Rudin 1987, Ch. 3, §3.6]; [Stein–Shakarchi 2005, Ch. 2].

**Theorem 18.18 (Hölder's and Minkowski's Inequalities).** *Let $1 \le p, q \le \infty$ be **conjugate exponents**, meaning $\frac{1}{p} + \frac{1}{q} = 1$ (with $1/\infty := 0$).*
1. *(Hölder's Inequality)* *For measurable $f, g : X \to \mathbb{C}$, $\|fg\|_1 \le \|f\|_p \|g\|_q$. (When $p = q = 2$, this is the **Cauchy–Schwarz Inequality** in $L^2(\mu)$.)*
2. *(Minkowski's Inequality)* *For $1 \le p \le \infty$ and $f, g \in L^p(\mu)$, $\|f + g\|_p \le \|f\|_p + \|g\|_p$. Thus $\|\cdot\|_p$ is a norm on $L^p(X, \mu)$.*

*Proof.* For $p = 1$ or $\infty$, (1) and (2) are immediate. For $1 < p < \infty$, convexity of $t \mapsto e^t$ gives **Young's Inequality**: $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ for all $a, b \ge 0$. Assuming $0 < \|f\|_p, \|g\|_q < \infty$, integrating Young's inequality for $a = |f|/\|f\|_p$ and $b = |g|/\|g\|_q$ gives $\frac{\|fg\|_1}{\|f\|_p \|g\|_q} \le \frac{1}{p} + \frac{1}{q} = 1$. For (2), write $|f + g|^p \le (|f| + |g|)|f + g|^{p-1}$ and apply Hölder's inequality with exponents $p$ and $q = p/(p-1)$ to obtain $\|f+g\|_p^p \le (\|f\|_p + \|g\|_p)\|f+g\|_p^{p-1}$. $\square$
*References:* [Folland 1999, Ch. 6, Theorems 6.2 & 6.5]; [Rudin 1987, Ch. 3, Theorem 3.5].

**Theorem 18.19 (Riesz–Fischer Theorem).** *For every $1 \le p \le \infty$, $(L^p(X, \mu), \|\cdot\|_p)$ is a complete normed vector space (**Banach space**). In particular, $L^2(X, \mu)$ is a **Hilbert space** under $\langle f, g \rangle := \int_X f \bar{g} \, d\mu$.*

*Proof outline.* A normed space is complete iff every absolutely summable series $\sum_{k=1}^\infty \|g_k\| < \infty$ converges in norm. For $1 \le p < \infty$, let $\sum_{k=1}^\infty \|g_k\|_p = B < \infty$, and set $G := \sum_{k=1}^\infty |g_k|$. By Minkowski's inequality and Monotone Convergence (Theorem 18.13), $\|G\|_p \le B < \infty$, so $G < \infty$ $\mu$-a.e.; hence $f := \sum_{k=1}^\infty g_k$ converges absolutely $\mu$-a.e., and by Dominated Convergence (Theorem 18.15) with dominating function $(2G)^p \in L^1$, $\bigl\|f - \sum_{k=1}^N g_k\bigr\|_p^p \to 0$. For $p = \infty$, discard the countable union of null sets on which $|f_m - f_n| > \|f_m - f_n\|_\infty$ or $|f_n| > \|f_n\|_\infty$ to obtain uniform convergence off a single null set. $\square$
*References:* [Folland 1999, Ch. 6, Theorem 6.6]; [Rudin 1987, Ch. 3, Theorem 3.11]; [Stein–Shakarchi 2005, Ch. 4].

**Theorem 18.20 (Density of Continuous Compactly Supported Functions).** *For $1 \le p < \infty$, the space $C_c(\mathbb{R}^n)$ of continuous functions with compact support (and even $C_c^\infty(\mathbb{R}^n)$, via convolution with mollifiers) is dense in $L^p(\mathbb{R}^n, m)$.*
*References:* [Folland 1999, Ch. 7 & Ch. 8, Theorem 8.14]; [Rudin 1987, Ch. 3, Theorem 3.14]; [Stein–Shakarchi 2005, Ch. 2, Theorem 2.4].

### 18.5 Signed Measures, Radon–Nikodym, and Differentiation

**Definition 18.21 (Signed Measure, Absolute Continuity, Mutual Singularity).** *On a measurable space $(X, \mathcal{M})$, a **signed measure** is a countably additive map $\nu : \mathcal{M} \to [-\infty, \infty]$ omitting at least one of $+\infty, -\infty$ with $\nu(\emptyset) = 0$. Given a positive measure $\mu$ on $(X, \mathcal{M})$:*
1. *$\nu$ is **absolutely continuous** with respect to $\mu$, written $\nu \ll \mu$, if $\forall E \in \mathcal{M}\,(\mu(E) = 0 \implies \nu(E) = 0)$.*
2. *Two signed measures $\nu_1, \nu_2$ are **mutually singular**, written $\nu_1 \perp \nu_2$, if $X = A \cup B$ for disjoint $A, B \in \mathcal{M}$ such that $\nu_1$ vanishes on all measurable subsets of $B$ and $\nu_2$ vanishes on all measurable subsets of $A$.*
*References:* [Folland 1999, Ch. 3, §§3.1–3.2]; [Rudin 1987, Ch. 6, §§6.1–6.8].

**Theorem 18.22 (Hahn and Jordan Decomposition Theorems).** *Let $\nu$ be a signed measure on $(X, \mathcal{M})$.*
1. *(Hahn Decomposition)* *There exist disjoint sets $P, N \in \mathcal{M}$ with $X = P \cup N$ such that $\nu(E) \ge 0$ for all measurable $E \subseteq P$ and $\nu(E) \le 0$ for all measurable $E \subseteq N$ (unique up to $\nu$-null sets).*
2. *(Jordan Decomposition)* *There exist unique mutually singular positive measures $\nu^+, \nu^-$ (at least one finite) such that $\nu = \nu^+ - \nu^-$, namely $\nu^+(E) := \nu(E \cap P)$ and $\nu^-(E) := -\nu(E \cap N)$. The **total variation measure** is $|\nu| := \nu^+ + \nu^-$.*
*References:* [Folland 1999, Ch. 3, Theorems 3.3 & 3.4]; [Rudin 1987, Ch. 6, Theorem 6.14].

**Theorem 18.23 (Lebesgue–Radon–Nikodym Theorem).** *Let $\mu$ be a $\sigma$-finite positive measure and $\nu$ a $\sigma$-finite signed (or complex) measure on $(X, \mathcal{M})$.*
1. *(Lebesgue Decomposition)* *There exist unique $\sigma$-finite signed measures $\nu_a$ and $\nu_s$ such that $\nu = \nu_a + \nu_s$, $\nu_a \ll \mu$, and $\nu_s \perp \mu$.*
2. *(Radon–Nikodym Theorem)* *There exists a $\mu$-a.e. unique extended-real (integrable if $\nu$ is finite) measurable function $f =: \frac{d\nu_a}{d\mu}$ (the **Radon–Nikodym derivative**) such that*
   $$\nu_a(E) = \int_E f \, d\mu \qquad \text{for all } E \in \mathcal{M}.$$
   *In particular, if $\nu \ll \mu$, then $\nu(E) = \int_E \frac{d\nu}{d\mu} \, d\mu$ for all $E \in \mathcal{M}$.*

*Proof outline (von Neumann).* Reduce to finite positive measures $\mu, \nu$, and set $\rho := \mu + \nu$. The functional $\Lambda(g) := \int_X g \, d\nu$ is bounded on the Hilbert space $L^2(\rho)$ (since $|\Lambda(g)| \le \int |g|\,d\rho \le \rho(X)^{1/2} \|g\|_{L^2(\rho)}$). By the **Hilbert Space Riesz Representation Theorem**, there exists $h \in L^2(\rho)$ (with $0 \le h \le 1$ $\rho$-a.e.) such that $\int g \, d\nu = \int gh \, d(\mu + \nu)$, i.e., $\int g(1 - h)\,d\nu = \int gh \, d\mu$. Splitting $X$ into $A := \{0 \le h < 1\}$ and $B := \{h = 1\}$ gives $\mu(B) = 0$ (so $\nu_s(E) := \nu(E \cap B)$ satisfies $\nu_s \perp \mu$) and $\nu_a(E) := \nu(E \cap A) = \int_E \frac{h}{1 - h}\mathbf{1}_A \, d\mu$. $\square$
*References:* [Folland 1999, Ch. 3, Theorem 3.8]; [Rudin 1987, Ch. 6, Theorem 6.10]; [Stein–Shakarchi 2005, Ch. 6, Theorem 4.2].

**Theorem 18.24 (Hardy–Littlewood Maximal Inequality and Lebesgue Differentiation Theorem).** *For $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ (integrable on every compact set), define the **Hardy–Littlewood maximal function***
$$Mf(x) := \sup_{r > 0} \frac{1}{m(B_r(x))} \int_{B_r(x)} |f(y)| \, dy.$$
1. *(Weak-Type $(1, 1)$ Maximal Inequality)* *There exists a dimensional constant $C_n > 0$ (e.g., $C_n = 3^n$, via the Vitali Covering Lemma) such that for all $f \in L^1(\mathbb{R}^n)$ and all $\alpha > 0$,*
   $$m\bigl(\{x \in \mathbb{R}^n : Mf(x) > \alpha\}\bigr) \le \frac{C_n}{\alpha} \|f\|_{L^1(\mathbb{R}^n)}.$$
2. *(Lebesgue Differentiation Theorem)* *For every $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, almost every $x \in \mathbb{R}^n$ is a **Lebesgue point** of $f$:*
   $$\lim_{r \to 0^+} \frac{1}{m(B_r(x))} \int_{B_r(x)} |f(y) - f(x)| \, dy = 0, \quad \text{and hence} \quad \lim_{r \to 0^+} \frac{1}{m(B_r(x))} \int_{B_r(x)} f(y)\,dy = f(x) \quad \text{a.e.}$$

*Proof outline.* (1) By regularity, approximate $E_\alpha := \{Mf > \alpha\}$ from inside by a compact set $K$ covered by finitely many balls $B_j$ on which the average of $|f|$ exceeds $\alpha$; the **Vitali Covering Lemma** extracts a pairwise disjoint subcollection whose $3$-fold dilates cover $K$, giving $m(K) \le 3^n \sum m(B_{j_k}) \le \frac{3^n}{\alpha}\|f\|_1$. (2) The claim holds identically for continuous functions $g \in C_c(\mathbb{R}^n)$; approximate $f$ in $L^1$ by $g \in C_c(\mathbb{R}^n)$ (Theorem 18.20) and bound the oscillation error using (1). $\square$
*References:* [Folland 1999, Ch. 3, Theorems 3.17–3.18]; [Stein–Shakarchi 2005, Ch. 3, Theorems 1.1 & 1.3]; [Rudin 1987, Ch. 7, Theorems 7.4 & 7.7].

**Definition 18.25 (Absolute Continuity of Functions).** *A function $F : [a, b] \to \mathbb{C}$ is **absolutely continuous**, written $F \in AC([a, b])$, if for every $\varepsilon > 0$ there exists $\delta > 0$ such that for every finite collection $\{(a_k, b_k)\}_{k=1}^m$ of pairwise disjoint open subintervals of $[a, b]$,*
$$\sum_{k=1}^{m} (b_k - a_k) < \delta \implies \sum_{k=1}^{m} |F(b_k) - F(a_k)| < \varepsilon.$$
*References:* [Folland 1999, Ch. 3, §3.5]; [Rudin 1987, Ch. 7, §7.17]; [Stein–Shakarchi 2005, Ch. 3, §3.2].

**Theorem 18.26 (Fundamental Theorem of Calculus for Lebesgue Integrals).** *For a function $F : [a, b] \to \mathbb{C}$, the following are equivalent:*
1. *$F$ is absolutely continuous on $[a, b]$;*
2. *There exists $f \in L^1([a, b], m)$ such that $F(x) - F(a) = \int_a^x f(t)\,dt$ for all $x \in [a, b]$;*
3. *$F$ is differentiable $m$-a.e. on $[a, b]$, $F' \in L^1([a, b], m)$, and*
   $$F(x) - F(a) = \int_a^x F'(t)\,dt \qquad \text{for all } x \in [a, b].$$
*(By contrast, the Cantor–Lebesgue "devil's staircase" function is continuous, monotone, and has $F' = 0$ a.e., yet $F(1) - F(0) = 1 \neq 0$, illustrating that absolute continuity is precisely the sharp hypothesis needed to recover a function from its a.e. derivative.)*

*Proof outline.* $(2) \implies (1)$ follows from absolute continuity of the Lebesgue integral ($m(E) < \delta \implies \int_E |f| < \varepsilon$), and $(2) \implies (3)$ follows from the Lebesgue Differentiation Theorem (Theorem 18.24(2)) showing $F' = f$ a.e. For $(1) \implies (2)$, every $F \in AC([a, b])$ lies in $BV([a, b])$ and hence determines a unique complex Borel measure $\nu_F$ on $[a, b]$ with $\nu_F((c, d]) = F(d) - F(c)$; absolute continuity of $F$ implies $\nu_F \ll m$, so the Radon–Nikodym Theorem (Theorem 18.23) supplies $f \in L^1([a, b])$ with $F(x) - F(a) = \nu_F((a, x]) = \int_a^x f\,dm$. $\square$
*References:* [Folland 1999, Ch. 3, Theorem 3.35]; [Rudin 1987, Ch. 7, Theorems 7.18 & 7.20]; [Stein–Shakarchi 2005, Ch. 3, Theorem 3.11].

---

## Bibliography

- **[Ahlfors 1979]** Lars V. Ahlfors, *Complex Analysis: An Introduction to the Theory of Analytic Functions of One Complex Variable*, 3rd ed., McGraw-Hill, New York, 1979.
- **[Apostol 1974]** Tom M. Apostol, *Mathematical Analysis*, 2nd ed., Addison-Wesley, Reading, MA, 1974.
- **[Axler 2015]** Sheldon Axler, *Linear Algebra Done Right*, 3rd ed., Undergraduate Texts in Mathematics, Springer, Cham, 2015.
- **[Bourbaki 1989]** Nicolas Bourbaki, *Elements of Mathematics: Algebra I, Chapters 1–3* (and *Theory of Sets*), Springer-Verlag, Berlin, 1989.
- **[Dummit–Foote 2004]** David S. Dummit and Richard M. Foote, *Abstract Algebra*, 3rd ed., John Wiley & Sons, Hoboken, NJ, 2004.
- **[Enderton 1977]** Herbert B. Enderton, *Elements of Set Theory*, Academic Press, New York, 1977.
- **[Folland 1999]** Gerald B. Folland, *Real Analysis: Modern Techniques and Their Applications*, 2nd ed., Pure and Applied Mathematics, John Wiley & Sons, New York, 1999.
- **[Halmos 1960]** Paul R. Halmos, *Naive Set Theory*, D. Van Nostrand Company, Princeton, NJ, 1960 (reprinted Springer-Verlag, 1974).
- **[Hardy–Wright 2008]** G. H. Hardy and E. M. Wright, *An Introduction to the Theory of Numbers*, 6th ed. (revised by D. R. Heath-Brown and J. H. Silverman), Oxford University Press, Oxford, 2008.
- **[Hewitt–Stromberg 1965]** Edwin Hewitt and Karl Stromberg, *Real and Abstract Analysis: A Modern Treatment of the Theory of Functions of a Real Variable*, Graduate Texts in Mathematics 25, Springer-Verlag, New York, 1965.
- **[Hoffman–Kunze 1971]** Kenneth Hoffman and Ray Kunze, *Linear Algebra*, 2nd ed., Prentice-Hall, Englewood Cliffs, NJ, 1971.
- **[Jech 2003]** Thomas Jech, *Set Theory*, 3rd Millennium Edition, Revised and Expanded, Springer Monographs in Mathematics, Springer-Verlag, Berlin, 2003.
- **[Kunen 1980]** Kenneth Kunen, *Set Theory: An Introduction to Independence Proofs*, Studies in Logic and the Foundations of Mathematics 102, North-Holland, Amsterdam, 1980.
- **[Landau 1960]** Edmund Landau, *Foundations of Analysis: The Arithmetic of Whole, Rational, Irrational and Complex Numbers*, 3rd ed. (translated by F. Steinhardt), AMS Chelsea Publishing, Providence, RI, 1960.
- **[Lang 2002]** Serge Lang, *Algebra*, Revised 3rd ed., Graduate Texts in Mathematics 211, Springer-Verlag, New York, 2002.
- **[Rudin 1976]** Walter Rudin, *Principles of Mathematical Analysis*, 3rd ed., International Series in Pure and Applied Mathematics, McGraw-Hill, New York, 1976.
- **[Rudin 1987]** Walter Rudin, *Real and Complex Analysis*, 3rd ed., McGraw-Hill, New York, 1987.
- **[Stein–Shakarchi 2005]** Elias M. Stein and Rami Shakarchi, *Real Analysis: Measure Theory, Integration, and Hilbert Spaces*, Princeton Lectures in Analysis III, Princeton University Press, Princeton, NJ, 2005.
