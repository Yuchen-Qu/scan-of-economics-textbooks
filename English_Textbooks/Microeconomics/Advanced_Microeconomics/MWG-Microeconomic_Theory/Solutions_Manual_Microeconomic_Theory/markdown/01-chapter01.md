---
title: "Chapter 1 Solutions: Preference and Choice"
book: "Solutions Manual for Microeconomic Theory (Mas-Colell, Whinston & Green)"
source_pdf: "D:\\Document\\textbooks\\微观经济学\\高级微观经济学\\英文教材\\(Andreu_Mas-Colell;_Michael_D._Whinston_and_Jerry_R._Green)_Solutions_Manual_for_Microeconomic_Theory_Prepared_by_Chiaki_Hara;_Ilya_Segal;_Steve_Tadelis.pdf"
pdf_pages: "3-10"
printed_pages: "1-1—1-8"
transcribed: "2026-12-01"
---

# Chapter 1　Preference and Choice

**1.B.1**　Since $y \succ z$ implies $y \succcurlyeq z$, the transitivity implies that $x \succcurlyeq z$. Suppose that $z \succcurlyeq x$. Since $y \succcurlyeq z$, the transitivity then implies that $y \succcurlyeq x$. But this contradicts $x \succ y$. Thus we cannot have $z \succcurlyeq x$. Hence $x \succ z$.

**1.B.2**　By the completeness, $x \succcurlyeq x$ for every $x \in X$. Hence there is no $x \in X$ such that $x \succ x$. Suppose that $x \succ y$ and $y \succ z$, then $x \succ y \succcurlyeq z$. By (iii) of Proposition 1.B.1, which was proved in Exercise 1.B.1, we have $x \succ z$. Hence $\succ$ is transitive. Property (i) is now proved.

　As for (ii), since $x \succcurlyeq x$ for every $x \in X$, $x \sim x$ for every $x \in X$ as well. Thus $\sim$ is reflexive. Suppose that $x \sim y$ and $y \sim z$. Then $x \succcurlyeq y$, $y \succcurlyeq z$, $y \succcurlyeq x$, and $z \succcurlyeq y$. By the transitivity, this implies that $x \succcurlyeq z$ and $z \succcurlyeq x$. Thus $x \sim z$. Hence $\sim$ is transitive. Suppose $x$ that $\sim y$. Then $x \succcurlyeq y$ and $y \succcurlyeq x$. Thus $y \succcurlyeq x$ and $x \succcurlyeq y$. Hence $y \sim x$. Thus $\sim$ is symmetric Property (ii) is now proved.

**1.B.3**　Let $x \in X$ and $y \in X$. Since $u(\cdot)$ represents $\succcurlyeq$, $x \succcurlyeq y$ if and only if $u(x) \geq u(y)$. Since $f(\cdot)$ is strictly increasing, $u(x) \geq u(y)$ if and only if $v(x) \geq v(y)$. Hence $x \succcurlyeq y$ if and only if $v(x) \geq v(y)$. Therefore $v(\cdot)$ represents $\succcurlyeq$.

**1.B.4**　Suppose first that $x \succcurlyeq y$. If, furthermore, $y \succcurlyeq x$, then $x \sim y$ and hence $u(x) = u(y)$. If, on the contrary, we do not have $y \succcurlyeq x$, then $x \succ y$. Hence $u(x) > u(y)$. Thus, if $x \succcurlyeq y$, then $u(x) \geq u(y)$.

　Suppose conversely that $u(x) \geq u(y)$. If, furthermore, $u(x) = u(y)$, then $x \sim y$ and hence $x \succcurlyeq y$. If, on the contrary, $u(x) > u(y)$, then $x \succ y$, and hence $x \succcurlyeq y$. Thus, if $u(x) \geq u(y)$, then $x \succcurlyeq y$. So $u(\cdot)$ represents $\succcurlyeq$.

**1.B.5**　First, we shall prove by induction on the number $N$ of the elements of $X$ that, if there is no indifference between any two different elements of $X$, then there exists a utility function. If $N = 1$, there is nothing to prove: Just assign any number to the unique element. So let $N > 1$ and suppose that the above assertion is true for $N - 1$. We will show that it is still true for $N$. Write $X = \{x_1, \ldots, x_{N-1}, x_N\}$. By the induction hypothesis, $\succcurlyeq$ can be represented by a utility function $u(\cdot)$ on the subset $\{x_1, \ldots, x_{N-1}\}$. Without loss of generality we can assume that $u(x_1) > u(x_2) > \ldots > u(x_{N-1})$.

　Consider the following three cases:

　Case 1: For every $i < N$, $x_N \succ x_i$.

　Case 2: For every $i < N$, $x_i \succ x_N$.

　Case 3: There exist $i < N$ and $j < N$ such that $x_i \succ x_N \succ x_j$.

　Since there is no indifference between two different elements of $X$, these three cases are are exhaustive and mutually exclusive. We shall now show how the value of $u(x_N)$ should be determined, in each of the three cases, for $u(\cdot)$ to represent $\succcurlyeq$ on the whole $X$.

　If Case 1 applies, then take $u(x_N)$ to be larger than $u(x_1)$. If Case 2 applies, take $u(x_N)$ to be smaller than $u(x_{N-1})$. Suppose now that Case 3 applies. Let $I = \{i \in \{1, \ldots, N - 1\}: x_i \succ x_{N+1}\}$ and $J = \{j \in \{1, \ldots, N - 1\}: x_{N+1} \succ x_j\}$. Completeness and the assumption that there is no indifference implies that $I \cup J = \{1, \ldots, N - 1\}$. The transitivity implies that both $I$ and $J$ are "intervals," in the sense that if $i \in I$ and $i' < i$, then $i' \in I$; and if $j \in J$ and $j' > j$, then $j' \in J$. Let $i^* = \max I$, then $i^* + 1 = \min J$. Take $u(x_N)$ to lie in the open interval $(u(x_{i^*+1}), u(x_{i^*}))$. Then it is easy to see that $u(\cdot)$ represents $\succcurlyeq$ on the whole $X$.

　Suppose next that there may be indifference between some two elements of $X = \{x_1, \ldots, x_N\}$. For each $n = 1, \ldots, N$, define $X_n = \{x_m \in X: x_m \sim x_n\}$. Then, by the reflexivity of $\sim$ (Proposition 1.B.1(ii)), $\bigcup_{n=1}^{N} X_n = X$. Also, by the transitivity of $\sim$ (Proposition 1.B.1(ii)), if $X_n \neq X_m$, then $X_n \cap X_m = \emptyset$. So let $M$ be a subset of $\{1, \ldots, N\}$ such that $X = \bigcup_{m \in M} X_m$ and $X_m \neq X_n$ for any $m \in M$ and any $n \in M$ with $m \neq n$. Define an relation $\succcurlyeq^*$ on $\{X_m: m \in M\}$ by letting $X_m \succcurlyeq^* X_n$ if and only if $x_m \succcurlyeq x_n$. In fact, by the definition of $M$, there is no indifference between two different elements of $\{X_m: m \in M\}$. Thus, by the preceding result, there exists a utility function $u^*(\cdot)$ that represents $\succcurlyeq^*$.

　Then define $u: X \to \mathbb{R}$ by $u(x_n) = u^*(X_m)$ if $m \in M$ and $x_n \in X_m$. It is easy to show that, by the transitivity, $u(\cdot)$ represents $\succcurlyeq$.

**1.C.1**　If $y \in C(\{x, y, z\})$, then the WA would imply that $y \in C(\{x, y\})$. But contradicts the equality $C(\{x, y\}) = \{x\}$. Hence $y \notin C(\{x, y, z\})$. Thus $C(\{x, y, z\}) \in \{\{x\}, \{z\}, \{x, z\}\}$.

**1.C.2**　The property in the question are equivalent to the following property: If $B \in \mathscr{B}$, $B' \in \mathscr{B}$, $x \in B$, $y \in B$, $x \in B'$, $y \in B'$, $x \in C(B)$, and $y \in C(B')$, then $x \in C(B')$ and $y \in C(B)$. We shall thus prove the equivalence between this property and the Weak Axiom.

　Suppose first that the Weak Axiom is satisfied. Assume that: $B \in \mathscr{B}$, $B' \in \mathscr{B}$, $x \in B$, $y \in B$, $x \in B'$, $y \in B'$, $x \in C(B)$, and $y \in C(B')$. If we apply the Weak Axiom twice, we obtain $x \in C(B')$ and $y \in C(B)$. Hence the above property is also satisfied.

　Suppose conversely that the above property is satisfied. Let $B \in \mathscr{B}$, $x \in B$, $y \in B$, $x \in B'$, and $x \in C(B)$. Furthermore, let $B' \in \mathscr{B}$, $x \in B'$, $y \in B'$, and $y \in C(B')$. Then the above condition implies that $x \in C(B')$ (and $y \in C(B)$). Thus the Weak Axiom is satisfied.

**1.C.3**　(a) Suppose that $x \succ^* y$, then there is some $B \in \mathscr{B}$ such that $x \in B$, $y \in B$, $x \in C(B)$, and $y \notin C(B)$. Thus $x \succcurlyeq^* y$. Suppose that $y \succcurlyeq^* x$, then there exists $B \in \mathscr{B}$ such that $x \in B$, $y \in B$ and $x \in C(B)$. But the Weak Axiom implies that $y \in C(B)$, which is a contradiction. Hence if $x \succ^* y$, then we cannot have $y \succcurlyeq^* x$. Hence $x \succ^{**} y$.

　Converseiy, suppose that $x \succ^{**} y$, then $x \succcurlyeq^* y$ but not $y \succcurlyeq^* x$. Hence there is some $B \in \mathscr{B}$ such that $x \in B$, $y \in B$, $x \in C(B)$ and if $x \in B'$ and $y \in B'$ for any $B' \in \mathscr{B}$, then $y \notin C(B')$. In particular, $x \in C(B)$ and $y \notin C(B)$. Thus $x \succ^* y$.

　The equality of the two relation is not guaranteed without the WA. As can be seen from the above proof, the WA is not necessary to guarantee that if $x \succ^{**} y$, then $x \succ^* y$. But the converse need not be true, as shown by the following example. Define $X = \{x, y, z\}$, $\mathscr{B} = \{\{x, y\}, \{x, y, z\}\}$, $C(\{x, y\}) = \{x\}$, and $C(\{x, y, z\}) = \{y\}$. Then $x \succ^* y$ and $y \succ^* x$. But neither $x \succ^{**} y$ nor $y \succ^{**} x$.

　(b) The relation $\succ^*$ need not be transitive, as shown by the following example. Define $X = \{x, y, z\}$, $\mathscr{B} = \{\{x, y\}, \{y, z\}\}$, $C(\{x, y\}) = \{x\}$ and $C(\{y, z\}) = \{y\}$. Then $x \succ^* y$ and $y \succ^* z$. But we do not have $x \succcurlyeq^* z$ (because neither of the two sets in $\mathscr{B}$ includes $\{x, z\}$) and hence we do not have $x \succ^* z$ either.

　(c) According to the proof of Proposition 1.D.2, if $\mathscr{B}$ includes all three-element subset of $X$, then $\succcurlyeq^*$ is transitive. By Proposition 1.B.1(i), $\succ^{**}$ is transitive. Since $\succ^*$ is equal to $\succ^{**}$, $\succ^*$ is also transitive.

　An alternative proof is as follows: Let $x \in X$, $y \in X$, $z \in X$, $x \succ^* y$, and $y \succ^* z$. Then $\{x, y, z\} \in \mathscr{B}$ and, by (a), $x \succ^{**} y$, and $y \succ^{**} z$. Hence we have neither $y \succcurlyeq^* x$ nor $z \succcurlyeq^* y$. Since $\succcurlyeq^*$ rationalizes $(\mathscr{B}, C(\cdot))$, this implies that $y \notin C(\{x, y, z\})$ and $z \notin C(\{x, y, z\})$. Since $C(\{x, y, z\}) \neq \emptyset$, $C(\{x, y, z\}) = \{x\}$. Thus $x \succ^* z$.

**1.D.1**　The simplest example is $X = \{x, y\}$, $\mathscr{B} = \{\{x\}, \{y\}\}$, $C(\{x\}) = \{x\}$, $C(\{y\}) = \{y\}$. Then any rational preference relation of $X$ rationalizes $C(\cdot)$.

**1.D.2**　By Exercise 1.B.5, let $u(\cdot)$ be a utility representation of $\succcurlyeq$. Since $X$ is finite, for any $B \subset X$ with $B \neq \emptyset$, there exists $x \in B$ such that $u(x) \geq u(y)$ for all $y \in B$. Then $x \in C^*(B, \succcurlyeq)$ and hence $C^*(B, \succcurlyeq) \neq \emptyset$. (A direct proof with no use of utility representation is possible, but it is essentially the same as the proof of Exercise 1.B.5.)
**1.D.3**　Suppose that the Weak Axiom holds. If $x \in C(X)$, then $x \in C(\{x, z\})$, which contradicts the equality $C(\{x, z\}) = \{z\}$. If $y \in C(X)$, then $y \in C(\{x, y\})$, which contradicts $C(\{x, y\}) = \{x\}$. If $z \in C(X)$, then $z \in C(\{y, z\})$, which contradicts $C(\{x, z\}) = \{y\}$. Thus $(\mathscr{B}, C(\cdot))$ must violate the Weak Axiom.

**1.D.4**　Let $\succcurlyeq$ rationalize $C(\cdot)$ relative to $\mathscr{B}$. Let $x \in C(B_1 \cup B_2)$ and $y \in C(B_1) \cup C(B_2)$, then $x \succcurlyeq y$ because $B_1 \cup B_2 \supset C(B_1) \cup C(B_2)$. Thus $x \in C(C(B_1) \cup C(B_2))$.

　Let $x \in C(C(B_1) \cup C(B_2))$ and $y \in B_1 \cup B_2$, then there are four cases:

　Case 1. $x \in C(B_1)$, $y \in B_1$.

　Case 2. $x \in C(B_1)$, $y \in B_2$.

　Case 3. $x \in C(B_2)$, $y \in B_1$.

　Case 4. $x \in C(B_2)$, $y \in B_2$.

　If either Case 1 or 4 is true, then $x \succcurlyeq y$ follows directly from rationalizability. If Case 2 is true, then pick any $z \in C(B_2)$. Then $z \succcurlyeq y$. Since $x \in C(C(B_1) \cup C(B_2))$, $x \succcurlyeq z$. Hence, by the transitivity, $x \succcurlyeq y$. If Case 3 is true, then pick any $z \in C(B_1)$ and do the same argument as for Case 2.

**1.D.5**　(a) Assign probability 1/6 to each of the six possible preferences, which are $x \succ y \succ z$, $x \succ z \succ y$, $y \succ x \succ z$, $y \succ z \succ x$, $z \succ x \succ y$, and $z \succ y \succ x$.

　(b) If the given stochastic choice function were rationalizable, then the probability that at least one of $x \succ y$, $y \succ z$, and $z \succ x$ holds would be at most $3 \times (1/4) = 3/4$. But, in fact, at least one of the three relations always holds, because, if the first two do not hold, then $y \succ x$ and $z \succ y$. Hence the transitivity implies the third. Thus, the given stochastic choice function is not rationalizable.

　(c) The same argument as in (b) can be used to show that $\alpha \geq 1/3$. Since $C(\{x, y\}) = C(\{y, z\}) = C(\{z, x\}) = (\alpha, 1 - \alpha)$ is equivalent to $C(\{y, x\}) = C(\{z, y\}) = C(\{x, z\}) = (1 - \alpha, \alpha)$, if we apply the same argument as in (b) to $y \succ x$, $z \succ y$, and $x \succ z$, then we can establish $1 - \alpha \geq 1/3$, that is, $\alpha \leq 2/3$. Thus, in order for the given stochastic choice function is rationalizable, it is necessary that $\alpha \in [1/3, 2/3]$. Moreover, this condition is actually sufficient: For any $\alpha \in [1/3, 2/3]$, assign probability $\alpha - 1/3$ to each of $x \succ y \succ z$, $y \succ z \succ x$, and $z \succ x \succ y$; assign probability $2/3 - \alpha$ to each of $x \succ z \succ y$, $y \succ x \succ z$, and $z \succ y \succ x$. Then we obtain the given stochastic choice function.
