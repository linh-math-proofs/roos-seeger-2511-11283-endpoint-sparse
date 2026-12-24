# Endpoint Sparse Domination on Both Open Boundary Edges for the Spherical Maximal Operator

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/roos-seeger-2511-11283-endpoint-sparse>
- **Source problem:** arXiv:2511.11283
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25399541>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

We resolve affirmatively Problem~4.3(i) of Roos and Seeger on endpoint sparse domination for the full Euclidean spherical maximal operator $\mathcal{M}$ in every dimension $d \ge 2$: for all $(1/r, 1/s)$ on either open critical boundary edge $(P_1 P_4)$ or $(P_4 P_3)$ of Lacey's quadrangle, $\mathcal{M}$ admits finite single-lattice $(r, s)_m$-sparse domination, proved directly from single-scale wave estimates without assuming global $L^p$ spherical maximal theorems. The proof combines a two-stage outer-$f$ and inner-$g\mathbf{1}_{F_Q}$ stopping-time recursion with a two-sided off-diagonal local density estimate that cancels spatial rescaling against good-cube density, followed by affine collinear straddling of $\varepsilon = 0$ single-scale generators across both open edges.

## Introduction and Main Result

For $d \ge 2$, let $\sigma$ denote the completed normalized surface measure on the unit sphere $\mathbb{S}^{d-1} \subset \R^d$ with $\sigma(\mathbb{S}^{d-1}) = 1$, define the spherical averages $A_t f(x) := (f * \sigma_t)(x) = \int_{\mathbb{S}^{d-1}} f(x - t\omega)\,d\sigma(\omega)$ for $t > 0$, and let $\M f(x) := \sup_{t > 0} |A_t f(x)|$ be the full Euclidean spherical maximal operator. Lacey \cite{Lacey2019} proved that $\M$ admits $(r, s)$-sparse domination throughout the open interior of the quadrangle $\cQ_{\mathrm{Lacey}} \subset [0, 1]^2$ with vertices
\begin{equation}
P_1 = (0, 1), \quad P_2 = \Bigl(\frac{d - 1}{d}, \frac{1}{d}\Bigr), \quad P_3 = \Bigl(\frac{d - 1}{d}, \frac{d - 1}{d}\Bigr), \quad P_4 = \Bigl(\frac{d^2 - d}{d^2 + 1}, \frac{d^2 - d + 2}{d^2 + 1}\Bigr),
\end{equation}
and Beltran, Roos, and Seeger \cite{BRS2024} established a general equivalence between the interior of the local $L^p \to L^q$ type set and the interior of the sparse exponent set. On the local side, sharp $L^p \to L^q$ estimates on the corresponding open critical boundary edges were proved by S.~Lee \cite{Lee2003}, whereas sparse domination fails on the open vertical edge $(P_2 P_3)$ at the critical exponent $p = d/(d - 1)$ by Stein's example (see \cite[Remark after Problem~4.3]{RoosSeeger2026}). In their survey \cite[Section~4, Problem~4.3]{RoosSeeger2026}, Roos and Seeger asked whether sparse domination holds on the open critical boundary edges for the full spherical maximal operator $\M$ (Part~(i)) and for its lacunary counterpart $\Mlac$ (Part~(ii)).

Two obstructions kept the critical boundary of $\M$ open. Multi-scale sparse frameworks \cite{Lacey2019, BRS2024} require a positive single-scale continuity-modulus gain $2^{-\varepsilon m}$ ($\varepsilon > 0$), which vanishes identically on the open edges $(P_1 P_4)$ and $(P_4 P_3)$. Hu and Zhou \cite{HuZhou2026} recently resolved Part~(ii) for $\Mlac$ via a single-function local density stopping-time argument, but their diagonal $L^p \to L^p$ remainder would demand $\varepsilon = 0$ diagonal local smoothing down to $p = 2d/(d - 1)$ for $\M$, which fails at the endpoint and remains open in low dimensions. Our main theorem settles Problem~4.3(i) of Roos and Seeger \cite{RoosSeeger2026} affirmatively in every dimension $d \ge 2$, directly in Lacey's stronger finite single-lattice $m$-sparse form and strictly from single-scale wave estimates without assuming global $L^p$ maximal theorems. For distinct problems from the same survey~\cite{RoosSeeger2026}, our sibling note~\cite{Le2026LegendreAssouad} resolves Problems~5.1 and~5.4 on the Legendre--Assouad conjecture for spherical and curved hypersurface maximal functions.

To state the theorem precisely, fix a standard system of $3^d$ shifted dyadic lattices $\fQ = \bigcup_{\omega \in \{0, 1, 2\}^d} \D^{(\omega)}$ in $\R^d$ (Section~(sec:lattices)). A collection $\fS \subset \fQ$ is *sparse* ($\frac{1}{2}$-sparse) if there exist pairwise disjoint measurable subsets $E_Q \subset Q$ with $|E_Q| \ge \frac{1}{2}|Q|$ for all $Q \in \fS$. For $1 \le p \le \infty$ and a cube $Q \subset \R^d$, write $\avg{|f|}{Q, p} := (|Q|^{-1}\int_Q |f|^p\,dx)^{1/p}$ (with $\avg{|f|}{Q, \infty} := \|f\|_{L^\infty(Q)}$), and define the maximal sparse form
\[
\Lambda^*_{p_1, p_2}(f, g) := \sup_{\fS \subset \fQ\text{ sparse}} \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, p_1}\,\avg{|g|}{Q, p_2}.
\]
For $1 \le r, s \le \infty$, we write $T \in \Sp_m(r, s)$ (Lacey's finite single-lattice $(r, s)_m$-sparse form \cite[eq.~(1.2)]{Lacey2019}) if there exists $C < \infty$ such that for all bounded compactly supported Lebesgue-measurable functions $f, g$ on $\R^d$, there exist $\omega \in \{0, 1, 2\}^d$, a finite $\frac{1}{2}$-sparse collection $\fS \subset \D^{(\omega)}$, and pairwise disjoint measurable subsets $\{F_Q\}_{Q \in \fS}$ with $F_Q \subseteq Q$ satisfying
\[
\Bigl|\int_{\R^d} (Tf)(x)\,g(x)\,dx\Bigr| \le C \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, r}\,\avg{|g|\one_{F_Q}}{Q, s}.
\]

When $d = 2$, $P_2 = P_3 = (\frac{1}{2}, \frac{1}{2})$ and $P_4 = (\frac{2}{5}, \frac{4}{5})$, so both open segments $(P_1 P_4)$ and $(P_4 P_3)$ of~(eq:lacey-vertices) are non-degenerate. In the coordinates $(\frac{1}{r}, \frac{1}{s})$, the two open critical boundary edges are:

- $(P_1 P_4)$: $\frac{1}{r} \in (0, \frac{d(d - 1)}{d^2 + 1})$ and $\frac{1}{s} = 1 - \frac{1}{dr}$;

- $(P_4 P_3)$: $\frac{1}{r} \in (\frac{d(d - 1)}{d^2 + 1}, \frac{d - 1}{d})$ and $\frac{1}{s} = 2 - \frac{d + 1}{d - 1}\frac{1}{r}$.

**Theorem (Resolution of Roos--Seeger Problem~4.3(i)).** 
Let $d \ge 2$, and let $(\frac{1}{r}, \frac{1}{s})$ belong to either open boundary edge $(P_1 P_4)$ or $(P_4 P_3)$ of Lacey's quadrangle~(eq:lacey-vertices). There exists a constant $C = C(d, r, s) < \infty$ such that for all bounded compactly supported Lebesgue-measurable functions $f, g$ on $\R^d$, there exist a shifted lattice $\D^{(\omega)} \subset \fQ$, a finite $\frac{1}{2}$-sparse collection $\fS \subset \D^{(\omega)}$, and pairwise disjoint measurable subsets $\{F_Q\}_{Q \in \fS}$ with $F_Q \subseteq Q$ satisfying
\[
\Bigl|\int_{\R^d} (\M f)(x)\,g(x)\,dx\Bigr| \le C \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, r}\,\avg{|g|\one_{F_Q}}{Q, s} \le C\,\Lambda^*_{r, s}(f, g).
\]

The skeleton of the proof follows Hu and Zhou \cite{HuZhou2026}. The stopping construction on $f$ with good cubes and the reduction to the level-set sum $\sum_{i, j} 2^{i+j}\int_{G_j} T_S\one_{F_i}$ adapt \cite[Lemma~2.1, Proposition~2.2 and Section~3]{HuZhou2026}. Our Proposition~(prop:density) extends their local density estimate \cite[Proposition~3.1]{HuZhou2026}, which assumes one-sided $F$-density and gives the diagonal $L^p$ form ($1 < p \le 2$) with decay $N^{-(d-1)/p'}$, to a two-sided $(\delta_F, \delta_G)$ off-diagonal form for $2 \le p \le q$ driven by general $\varepsilon = 0$ generators.

The new ingredients, which bypass both the vanishing continuity-modulus barrier and the diagonal local-smoothing obstruction, are the following four (Figure~(fig:overview)). First, an inner stopping tree on $g\one_{F_Q}$, collapsed via Kolmogorov's inequality inside each cube of the outer $f$-tree, yields Lacey's $(r, s)_m$ form with pairwise disjoint winning sets $F_Q \subseteq Q$ and two-sided good-cube density control (Section~(sec:prelim)). Second, on each good cube we split high-frequency components spatially inside each frequency annulus; this localizes cube-level $L^q$ norms while preserving off-diagonal Schwartz decay, so that good-cube $g$-density cancels the off-diagonal rescaling factor $2^{\pm kd(1/p - 1/q)}$ across all scales without losing $\varepsilon$ (Section~(sec:density)). Third, Plancherel, wave Strichartz ($d \ge 3$), and S.~Lee's planar bilinear-cone bound interpolated with Plancherel ($d = 2$) supply the $\varepsilon = 0$ single-scale generators (Lemma~(lem:generators)). Fourth, balancing low- and high-frequency contributions maps each generator to a critical boundary vertex, and collinear pairs straddling any point on $(P_1 P_4)$ or $(P_4 P_3)$ yield exponential decay off a single critical ray, summing the dyadic level-set plane~(eq:level-sum) geometrically (Lemma~(lem:collinear)).

\begin{figure}[htbp]
\centering
\begin{tikzpicture}[>=Stealth, font=\small]

\begin{scope}[scale=4.2]
  \draw[->] (0,0) -- (1.06,0) node[right] {$\frac{1}{r}$};
  \draw[->] (0,0) -- (0,1.06) node[above] {$\frac{1}{s}$};
  \draw[thin, gray!55, dashed] (0,1) -- (1,0);
  \draw[thin, gray!35] (1,0) -- (1,1) -- (0,1);

  \coordinate (P1) at (0,1);
  \coordinate (P2) at (0.6667, 0.3333);
  \coordinate (P3) at (0.6667, 0.6667);
  \coordinate (P4) at (0.6, 0.8);

  \fill[green!12!gray!15] (P1) -- (P4) -- (P3) -- (P2) -- cycle;

  \draw[green!55!black, line width=1.8pt] (P1) -- (P4);
  \draw[green!55!black, line width=1.8pt] (P4) -- (P3);
  \draw[red!75!black, dashed, line width=1.4pt] (P2) -- (P3);

  \coordinate (Pu) at (0.30, 0.90);
  \fill[green!40!black] (Pu) circle (0.016);
  \node[below left, font=\scriptsize, green!40!black, xshift=4pt, yshift=-1pt] at (0.30, 0.90) {$P(u)$};

  \fill[black] (P1) circle (0.015) node[left, font=\scriptsize] {$P_1$};
  \fill[black] (P2) circle (0.015) node[below left, font=\scriptsize] {$P_2$};
  \fill[black] (P3) circle (0.015) node[right, font=\scriptsize] {$P_3$};
  \fill[black] (P4) circle (0.016) node[above right, font=\scriptsize] {$P_4$};

  \node[font=\scriptsize, black!75] at (0.34, 0.67) {$\cQ_{\mathrm{Lacey}}$};
  \node[font=\scriptsize, green!40!black, above, rotate=-18] at (0.33, 0.945) {$(r, s)_m$-sparse};
  \node[font=\tiny, red!75!black, rotate=90] at (0.715, 0.50) {fails};
\end{scope}

\begin{scope}[xshift=6.5cm, scale=1.0]
  \draw[->] (0,0) -- (4.3,0) node[right] {$j$ ($g$-level)};
  \draw[->] (0,0) -- (0,4.15) node[above] {$i$ ($f$-level)};

  \coordinate (O) at (0,0);
  \coordinate (Ray) at (3.7, 3.7);

  \fill[blue!8] (O) -- (3.95, 0) -- (3.95, 3.7) -- (Ray) -- cycle;
  \fill[green!12] (O) -- (Ray) -- (0, 3.7) -- cycle;

  \draw[thick, black!85] (O) -- (Ray) node[above right, font=\scriptsize] {$i = \mu j$};

  \node[font=\scriptsize, align=center, blue!55!black] at (2.85, 1.05) {$i \le \mu j$:\\$W_-$ decays\\as $2^{-\gamma_*(\mu j - i)}$};
  \node[font=\scriptsize, align=center, green!45!black] at (1.10, 2.75) {$i \ge \mu j$:\\$W_+$ decays\\as $2^{-\gamma_*(i - \mu j)}$};
\end{scope}
\end{tikzpicture}
\caption{Left: Lacey's quadrangle $\cQ_{\mathrm{Lacey}}$ (illustrated for $d = 3$) with both open critical edges $(P_1 P_4)$ and $(P_4 P_3)$ proved $(r, s)_m$-sparse in Theorem~(thm:main) (solid green) and the vertical edge $(P_2 P_3)$ where sparse domination fails (dashed red). Right: on either open edge, collinear straddling generators $W_- = P(w_-)$ and $W_+ = P(w_+)$ with $w_- < u < w_+$ yield exponential decay away from the single critical ray $i = \mu j$ in the dyadic level-set plane $(i, j) \in \Z_{\ge 0}^2$.}

\end{figure}

## Preliminaries and Unified Two-Stage \texorpdfstring{$m$
{m}-Sparse Recursion}

To obtain null-set invariance, almost-everywhere $t$-continuity and measurability of $\M f$, and Littlewood--Paley convergence in~(eq:lp-split) without invoking Stein's or Bourgain's global $L^p$ maximal theorems, we first record a single-scale $L^{p_0} \to L^{q_0}$ bound. We choose the $P_4$-generator exponents $(p_0, q_0) := (2, \frac{2(d+1)}{d-1})$ for $d \ge 3$ and $(p_0, q_0) := (\frac{8}{3}, \frac{24}{5})$ for $d = 2$; in both cases $2 \le p_0 < q_0 < \infty$. We choose these because Lemma~(lem:generators) supplies positive frequency decay $\beta > 0$ at $(p_0, q_0)$, so that the series $\sum_{m=1}^\infty 2^{-m\beta}$ converges. For each $k \in \Z$, define the dyadic local maximal function $M_k h(x) := \sup_{2^{-k-1} < t \le 2^{-k}} |(h * \sigma_t)(x)|$.

Let $\psi_0 \in \mathcal{S}(\R^d)$ and expand $\psi_0 = S_1\psi_0 + \sum_{m=1}^\infty \cP_m\psi_0$ using the Littlewood--Paley operators $S_L, \cP_m$ of Section~(sec:density). Combining the low-pass kernel bound of Section~(sec:density) with the $\mathcal{S}(\R^d)$ estimates of Lemma~(lem:generators)(ii) ($d \ge 3$) and Lemma~(lem:generators)(iii) at $\theta = 1$ ($d = 2$)---all proved independently of Section~(sec:prelim)---yields by mollification and dilation that every $\phi \in C_c(\R^d)$ and $k \in \Z$ satisfy
\[
\Bigl\|\sup_{t \in (2^{-k-1}, 2^{-k}] \cap \Q} |\phi * \sigma_t|\Bigr\|_{L^{q_0}(\R^d)} \lesssim_d 2^{kd(\frac{1}{p_0} - \frac{1}{q_0})}\|\phi\|_{L^{p_0}(\R^d)}.
\]

Standard outer regularity and $C_c(\R^d)$-approximation then show that every Lebesgue null set $N \subset \R^d$ obeys $(\one_N * \sigma_t)(x) = 0$ simultaneously for all $t > 0$ at a.e.\ $x \in \R^d$, and that every measurable $f \in L^{p_0}(\R^d) \cap L^\infty(\R^d)$ admits a null set $Z_f \subset \R^d$ off which $t \mapsto (f * \sigma_t)(x)$ is well-defined and continuous on $(0, \infty)$ (yielding measurability of $\M f$ and each $M_k f$ via $\Q \cap (0, \infty)$) together with
\begin{equation}
\|M_k f\|_{L^{q_0}(\R^d)} \lesssim_d 2^{kd(\frac{1}{p_0} - \frac{1}{q_0})}\|f\|_{L^{p_0}(\R^d)} \qquad (k \in \Z).
\end{equation}
By $|(f * \sigma_t)(x)| \le (|f| * \sigma_t)(x)$ and this null-set invariance, throughout Sections~(sec:lattices)--(sec:main-proof) we assume without loss of generality that $f \ge 0$ and $g \ge 0$ are nonnegative bounded measurable functions vanishing everywhere outside a compact set $K \subset \R^d$.

### Shifted dyadic lattices and finite Carleson-to-sparse splitting

When $\frac{1}{r} + \frac{1}{s} > 1$, no *fixed* single dyadic lattice, chosen independently of $f$ and $g$, can dominate $\M$. To see this, fix $\delta \in (0, \frac{1}{8})$ and place the slabs $S_- := [\frac{1}{2} - \delta, \frac{1}{2}] \times [0, 1]^{d-1}$ and $S_+ := [\frac{1}{2}, \frac{1}{2} + \delta] \times [0, 1]^{d-1}$ on opposite sides of the dyadic hyperplane $\{x_1 = \frac{1}{2}\}$. With $f := \one_{S_+}$ and $g := \delta^{-1}\one_{S_-}$, we have $A_{2\delta} f \gtrsim_d 1$ on $[\frac{1}{2} - \delta, \frac{1}{2}] \times [\frac{1}{4}, \frac{3}{4}]^{d-1}$, and hence $\int_{\R^d} (\M f)g\,dx \gtrsim_d 1$. On the other hand, every cube of the standard dyadic lattice that meets both slabs crosses $\{x_1 = \frac{1}{2}\}$ and therefore has side length $2^{-k} \ge 1$. The full sparse sum over all such cubes is $O(\delta^{1/r + 1/s - 1})$, which tends to $0$ as $\delta \to 0^+$.

We therefore work with the system $\fQ = \bigcup_{\omega \in \{0, 1, 2\}^d} \D^{(\omega)}$ of $3^d$ shifted dyadic lattices and allow the index $\omega$ in Theorem~(thm:main) to depend on $f$ and $g$. At generation $k \in \Z$, these lattices are
\[
\D^{(\omega)}_k := \Bigl\{\prod_{a=1}^d 2^{-k}\bigl[\nu_a + \tau_k(\omega_a),\, \nu_a + \tau_k(\omega_a) + 1\bigr) : \nu \in \Z^d\Bigr\}, \qquad \D^{(\omega)} := \bigcup_{k \in \Z} \D^{(\omega)}_k,
\]
where the shifts are $\tau_k(0) := 0$, $\tau_k(1) := \frac{1}{3}$ for $k$ even and $\frac{2}{3}$ for $k$ odd, and $\tau_k(2) := \frac{2}{3}$ for $k$ even and $\frac{1}{3}$ for $k$ odd.

Because $\tau_{k+1}(\omega_a) - 2\tau_k(\omega_a) \in \{-1, 0\}$, each $\D^{(\omega)}$ is a nested dyadic lattice whose generation $\D^{(\omega)}_k$ partitions $\R^d$ into half-open cubes of side length $2^{-k}$. The distinguished lattice $\D := \D^{(1, \dots, 1)}$ exhausts $\R^d$, since $2^{2n}[-\frac{2}{3}, \frac{1}{3}) \uparrow \R$ as $n \to \infty$. Consequently, every compact set $K \subset \R^d$ lies in a single cube $Q_0 \in \D$ with $\ell(Q_0) > \diam(K)$.

The shifted lattices also absorb concentric triples. At generation $k - 3$, the union of the one-dimensional grid endpoints over $\omega_a \in \{0, 1, 2\}$ is $\frac{8}{3}2^{-k}\Z$. Hence every cube $Q$ of side length $2^{-k}$ has its concentric triple $3Q$ contained in a cube $\widetilde{Q} \in \D^{(\omega)}_{k-3}$ of side length $8\ell(Q)$, for some $\omega \in \{0, 1, 2\}^d$. For the analogous system with triple-length cubes, see \cite[Theorem~3.1]{LernerNazarov2019}.

Finally, we use finite Carleson-to-sparse splitting \cite[Lemmas~6.3 and~6.6]{LernerNazarov2019}. Let $\Lambda \ge 1$, and let $\cA \subset \D^{(\omega)}$ be a finite subcollection satisfying the Carleson condition $\sum_{R \in \cA,\, R \subseteq Q} |R| \le \Lambda|Q|$ for every $Q \in \cA$. Then $\cA$ partitions into $M := \max(1, \lceil \Lambda - 1 \rceil)$ subcollections $\{\cA_i\}_{i=1}^M$, each of which is $\frac{1}{2}$-sparse.

### Two-stage stopping and single-lattice finite \texorpdfstring{$(r, s)_m$
{(r,s)m}-sparse recursion}

Because each winning region $F_Q$ is determined by the outer stopping tree itself, a single joint $(f, g)$ stopping tree would have to stop on the unrestricted average $\avg{g}{3Q, s}$ rather than $\avg{g\one_{F_Q}}{Q, s}$, yielding only an ordinary $(r, s)$-sparse bound by $\Lambda^*_{r, s}(f, g)$ instead of Lacey's $(r, s)_m$-sparse form $\Sp_m(r, s)$. Running the outer tree on $f$ alone, adapting the stopping construction of Hu and Zhou \cite[Section~2]{HuZhou2026}, fixes pairwise disjoint winning sets $F_Q \subseteq Q$, and collapsing an inner stopping tree on $g\one_{F_Q}$ via Kolmogorov's inequality ($s > 1$) recovers two-sided good-cube density control on every inner cube without altering $\{F_Q\}$.

Fix exponents $1 < r, s < \infty$ with $\frac{1}{r} + \frac{1}{s} > 1$. Let $\MHL$ be the uncentered Hardy--Littlewood maximal operator over cubes in $\R^d$ (obeying $|\{\MHL h > \lambda\}| \le 5^d \lambda^{-1}\|h\|_{L^1(\R^d)}$), set $C_0 := 4 \cdot 3^d \cdot 5^d$, and for $S \in \D$ and $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ define
\[
T_S^{\cG_S} u(x) := \one_S(x)\sup_{\substack{R \in \cG_S \\ x \in R}} \sup_{\frac{1}{2}\ell(R) < t \le \ell(R)} A_t u(x) \qquad (\sup\emptyset := 0,\ u \ge 0).
\]

The next lemma adapts \cite[Lemma~2.1]{HuZhou2026}, adding the $g$-level sets $G_j$ needed for two-sided density control.

**Lemma (Ancestor-closed good-cube level-set bounds).** 
Let $S \in \D$, let $f, h \ge 0$ be bounded measurable with $\supp h \subseteq S$, let $a_0, b_0 > 0$, and let $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ contain $S$, be closed under passing to dyadic ancestors inside $S$, and satisfy
\begin{equation}
\frac{1}{|3R|}\int_{3R} \Bigl(\frac{f\one_{3S}}{a_0}\Bigr)^r\,dx \le C_0 \qquad \text{and} \qquad \frac{1}{|3R|}\int_{3R} \Bigl(\frac{h}{b_0}\Bigr)^s\,dx \le C_0
\end{equation}
for all $R \in \cG_S$. Define the dyadic level sets $F_i := \{x \in 3S : 2^i < f(x)\one_{3S}(x)/a_0 \le 2^{i+1}\}$ ($i \ge 0$), $G_0 := \{x \in S : 0 < h(x) \le 2b_0\}$, and $G_j := \{x \in S : 2^j < h(x)/b_0 \le 2^{j+1}\}$ ($j \ge 1$), and put $X_i := 2^{ri}|F_i|$ and $Y_j := 2^{sj}|G_j|$. Then $\{F_i\}_{i \ge 0}$ and $\{G_j\}_{j \ge 0}$ are pairwise disjoint, $h \le 2b_0\sum_{j=0}^\infty 2^j\one_{G_j}$,
\[
\sum_{i=0}^\infty X_i \le 3^d C_0 |S|, \qquad \sum_{j=0}^\infty Y_j \le (1 + 3^d C_0)|S|,
\]
and for every $R \in \cG_S$:

-  for every $x \in R$ and every radius $u \ge \ell(R)$, $\sum_{i=0}^\infty 2^{ri}|F_i \cap B(x, u)| \le C_1 u^d$, where $C_1 := 6^d C_0$;

-  for every $j \ge 0$, $|G_j \cap R| \le 3^d C_0\,2^{-sj}|R|$.

**Proof.** 
We have $(f\one_{3S}/a_0)^r \ge 2^{ri}$ on $F_i$ ($i \ge 0$) and $(h/b_0)^s \ge 2^{sj}$ on $G_j$ ($j \ge 1$). Integrating over $3S$ (as $S \in \cG_S$) and adding $|G_0| \le |S|$ yields the $X_i$ and $Y_j$ bounds. For $R \in \cG_S$, $|G_0 \cap R| \le |R| \le 3^d C_0 |R|$, and for $j \ge 1$ Chebyshev's inequality on $3R$ gives~(it:Gdensity). Finally, for $x \in R \in \cG_S$ and $\ell(R) \le u \le \ell(S)$, the unique dyadic ancestor $R' \in \D$ with $R \subseteq R' \subseteq S$ and $u \le \ell(R') < 2u$ lies in $\cG_S$ and obeys $B(x, u) \subseteq 3R'$, yielding~(it:Fdensity) via $|3R'| < 6^d u^d$; when $u > \ell(S)$, the global bound $3^d C_0 \ell(S)^d \le C_1 u^d$ closes~(it:Fdensity).

Proposition~(prop:recursion) below is the analogue of \cite[Proposition~2.2]{HuZhou2026} for Lacey's $(r, s)_m$-sparse form.

**Proposition (Two-stage single-lattice finite $(r, s)_m$-sparse recursion).** 
Fix $1 < r, s < \infty$ with $\frac{1}{r} + \frac{1}{s} > 1$. Suppose there exists $C_{\mathrm{loc}} < \infty$ such that under the hypotheses of Lemma~(lem:goodcube),
\begin{equation}
\int_S T_S^{\cG_S}(f\one_{3S})(x)\,h(x)\,dx \le C_{\mathrm{loc}}\,|S|\,a_0\,b_0.
\end{equation}
Then $\M \in \Sp_m(r, s)$ with constant $C := 8 C_{\mathrm{loc}} \frac{s}{s - 1} 5^{d/s} 3^{d(1 - 1/r)} 8^{d(1/r + 1/s)}(2 \cdot 8^d - 1)$.

**Proof.** 
Set $I := \int_{\R^d} (\M f)(x)\,g(x)\,dx$. If $I = 0$, we take $\fS = \emptyset$; so assume $I > 0$. By Section~(sec:lattices), we pick $Q_0 \in \D$ with $K \subset Q_0$ and $\ell(Q_0) > \diam(K)$. Large radii do not contribute: for $x \in K \setminus Z_f$ (Section~(sec:prelim)) and $t > \ell(Q_0)$, every $y \in K$ satisfies $|x - y| \le \diam(K) < t$, so $A_t f(x) = 0$. Since $I > 0$, it follows that $a_{Q_0} := \avg{f}{3Q_0, r} > 0$.

Next we choose a near-optimal radius measurably. Enumerate $D = \{t_1, t_2, \dots\} := \Q \cap (0, \ell(Q_0)]$ and put $E_+ := \{x \in K \setminus Z_f : \M f(x) > 0\}$. For $x \in E_+$, continuity of $t \mapsto A_t f(x)$ gives $\M f(x) = \sup_{n \ge 1} A_{t_n} f(x) > 0$. Hence $n(x) := \min\{n \ge 1 : A_{t_n} f(x) \ge \frac{1}{2}\M f(x)\}$ and $t(x) := t_{n(x)} \in (0, \ell(Q_0)]$ are well defined and measurable on $E_+$.

We first build the outer stopping tree $\cS_f$ on $f$ alone and extract the disjoint winning partition $\{F_Q\}$. For $Q \in \D$ with $f_Q := f\one_{3Q}$ and $a_Q := \avg{f}{3Q, r} > 0$, let $\mathrm{ch}_f(Q)$ be the maximal proper subcubes $P \subsetneq Q$ ($P \in \D$) satisfying $|3P|^{-1}\int_{3P} (f_Q/a_Q)^r > C_0$ (else $\mathrm{ch}_f(Q) := \emptyset$). By the weak-$(1, 1)$ bound for $\MHL$, $\sum_{P \in \mathrm{ch}_f(Q)} |P| \le \frac{5^d}{C_0}\int_{3Q}(f_Q/a_Q)^r \le \frac{1}{4}|Q|$. Set $\cS_f^{(0)} := \{Q_0\}$, $\cS_f^{(n+1)} := \bigcup_{Q \in \cS_f^{(n)}} \mathrm{ch}_f(Q)$, and $\cS_f := \bigcup_{n=0}^\infty \cS_f^{(n)}$.

For each $x \in E_+$, the cubes in $\cS_f$ containing $x$ of side length at least $t(x) > 0$ form a finite chain containing $Q_0$ and hence admit a unique minimal cube $Q(x) \in \cS_f$. The sets $F_Q := \{x \in E_+ \cap Q : Q(x) = Q\}$ ($Q \in \cS_f$) are measurable, pairwise disjoint, and satisfy $F_Q \subseteq Q$. For $x \in F_Q$, the unique $R_x \subseteq Q$ containing $x$ with $\frac{1}{2}\ell(R_x) < t(x) \le \ell(R_x)$ lies in $\cG_Q^{(f)} := \{R \in \D : R \subseteq Q,\ R \not\subseteq P\text{ for all }P \in \mathrm{ch}_f(Q)\}$, and $t(x) \le \ell(Q)$ implies $x - t(x)\omega \in 3Q$ for all $\omega \in \mathbb{S}^{d-1}$. Hence $A_{t(x)} f(x) = A_{t(x)} f_Q(x) \le U_Q(x) := T_Q^{\cG_Q^{(f)}} f_Q(x)$, giving
\begin{equation}
I = \int_{E_+} (\M f)(x)\,g(x)\,dx \le 2 \sum_{Q \in \cS_f} \int_Q U_Q(x)\,\bigl(g(x)\one_{F_Q}(x)\bigr)\,dx.
\end{equation}

We next run an inner stopping tree $\cS_h(Q)$ on a fixed $Q \in \cS_f$ ($a_Q > 0$) and bounded measurable $h \ge 0$ with $\supp h \subseteq Q$ and $\tilde{b}_Q := \avg{h}{Q, s} > 0$. Root $\cS_h(Q)$ at $Q$: for $S \in \cS_h(Q)$ with $b_S := \avg{h}{3S, s} > 0$, let $\mathrm{ch}_h(S)$ be the maximal proper subcubes $P \subsetneq S$ with $|3P|^{-1}\int_{3P}(h\one_{3S}/b_S)^s > C_0$, so $\sum_{P \in \mathrm{ch}_h(S)} |P| \le \frac{1}{4}|S|$. Put $\cG_Q^{(f)}(S) := \{R \in \cG_Q^{(f)} : R \subseteq S\}$ and $\cG_S := \{R \in \cG_Q^{(f)}(S) : R \not\subseteq P\text{ for all }P \in \mathrm{ch}_h(S)\}$.

Any $R \in \cG_Q^{(f)}(S)$ containing $x \in S$ either lies in $\cG_S$ (where $t \le \ell(R) \le \ell(S)$ gives $A_t f_Q(x) = A_t(f\one_{3S})(x)$) or lies inside some $P \in \mathrm{ch}_h(S)$. Iterating this dichotomy through $n$ generations of $\cS_h(Q)$ leaves a remainder of at most $2^{-n}|Q|\|f\|_{L^\infty}\|h\|_{L^\infty}$, and letting $n \to \infty$ yields
\[
\int_Q U_Q\,h\,dx \le \sum_{S \in \cS_h(Q)} \int_S T_S^{\cG_S}(f\one_{3S})\,h_S\,dx, \qquad h_S := h\one_S.
\]
Each active term ($S \in \cG_Q^{(f)}$ and $\int_S h > 0$) has $S \in \cG_S$, $\cG_S$ ancestor-closed inside $S$, and satisfies~(eq:good-bounds) for $(f\one_{3S}, h_S)$ with $a_0 = a_Q$ and $b_0 = b_S$.

To sum~(eq:local-goal) over active $S$, put $H := (h/\tilde{b}_Q)^s$ ($\supp H \subseteq Q$, $\int_Q H = |Q|$) and $E'_S := S \setminus \bigcup_{P \in \mathrm{ch}_h(S)} P \subseteq Q$ ($|E'_S| \ge \frac{3}{4}|S| \ge \frac{1}{2}|S|$, pairwise disjoint). For every $x \in E'_S$, we have
\[
b_S = \tilde{b}_Q\Bigl(\frac{1}{|3S|}\int_{3S} H(y)\,dy\Bigr)^{\frac{1}{s}} \le \tilde{b}_Q\,(\MHL H(x))^{\frac{1}{s}}.
\]
Combining~(eq:local-goal), $|S| \le 2|E'_S|$, and layer-cake integration of $|\{x \in Q : \MHL H(x) > t^s\}| \le \min(|Q|, 5^d|Q|/t^s)$ split at $t = 5^{d/s}$ collapses the inner tree:
\begin{equation}
\begin{aligned}
\int_Q U_Q(x)\,h(x)\,dx
  &\le 2 C_{\mathrm{loc}}\,a_Q\,\tilde{b}_Q\int_Q (\MHL H(x))^{\frac{1}{s}}\,dx \\
  &\le 2\frac{s}{s - 1}5^{\frac{d}{s}} C_{\mathrm{loc}}\,|Q|\,a_Q\,\avg{h}{Q, s}.
\end{aligned}
\end{equation}
Applying~(eq:inner-collapse) to $h = g\one_{F_Q}$ bounds each nonzero term of~(eq:outer-split).

Finally, we pass to a finite single-lattice sparse collection preserving disjointness of the winning sets. Since $\sum_{Q \in \cS_f} |Q| \le 2|Q_0|$, $\avg{f}{3Q, r} \le \|f\|_{L^\infty}$, and $\avg{g\one_{F_Q}}{Q, s} \le \|g\|_{L^\infty}$, choose a finite subset $\cS_{\mathrm{fin}} \subset \cS_f$ capturing at least half of the right-hand side of~(eq:outer-split). For each $Q \in \cS_{\mathrm{fin}}$, set $E_Q := Q \setminus \bigcup_{P \in \mathrm{ch}_f(Q)} P$ ($|E_Q| \ge \frac{1}{2}|Q|$, pairwise disjoint) and select by Section~(sec:lattices) an index $\omega(Q) \in \{0, 1, 2\}^d$ and $\widetilde{Q}(Q) \in \D^{(\omega(Q))}$ with $3Q \subseteq \widetilde{Q}(Q)$ and $|\widetilde{Q}(Q)| = 8^d|Q|$.

For each $\omega \in \{0, 1, 2\}^d$ and $J \in \cA^{(\omega)} := \{\widetilde{Q}(Q) : Q \in \cS_{\mathrm{fin}},\, \omega(Q) = \omega\}$, the fiber $\mathcal{C}(\omega, J) := \{Q \in \cS_{\mathrm{fin}} : \omega(Q) = \omega,\, \widetilde{Q}(Q) = J\}$ has cardinality at most $8^d$, and the unions $\widetilde{F}_{\omega, J} := \bigcup_{Q \in \mathcal{C}(\omega, J)} F_Q \subseteq J$ are pairwise disjoint across $J \in \cA^{(\omega)}$. Since $\avg{f}{3Q, r} \le (\frac{8}{3})^{d/r}\avg{f}{J, r}$ and $\avg{g\one_{F_Q}}{Q, s} \le 8^{d/s}\avg{g\one_{\widetilde{F}_{\omega, J}}}{J, s}$, summing over $Q \in \mathcal{C}(\omega, J)$ cancels $8^{-d} = |Q|/|J|$.

Picking one representative $Q_*(J) \in \mathcal{C}(\omega, J)$ per $J \in \cA^{(\omega)}$ and using the disjointness of $\{E_{Q_*(J)}\}$ with $E_{Q_*(J)} \subset J$ and $|J| \le 2 \cdot 8^d |E_{Q_*(J)}|$ gives $\sum_{J \in \cA^{(\omega)},\, J \subseteq J_0} |J| \le 2 \cdot 8^d |J_0|$ for all $J_0 \in \cA^{(\omega)}$. Applying Carleson-to-sparse splitting (Section~(sec:lattices)) partitions each $\cA^{(\omega)}$ into $M := 2 \cdot 8^d - 1$ sparse buckets $\{\cA_i^{(\omega)}\}_{i=1}^M$, and picking the maximizing pair $(\omega_*, i_*)$ over all $3^d M$ buckets yields $\fS := \cA_{i_*}^{(\omega_*)} \subset \D^{(\omega_*)}$ and pairwise disjoint sets $F_J := \widetilde{F}_{\omega_*, J} \subseteq J$ with constant $C$.

## The Two-Sided Off-Diagonal Local Density Estimate

We adopt the Fourier conventions $\widehat{h}(\xi) := \int_{\R^d} h(x)e^{-ix\cdot\xi}\,dx$ and
\[
\mathcal{F}^{-1}[\Psi](x) := (2\pi)^{-d}\int_{\R^d} \Psi(\xi)e^{ix\cdot\xi}\,d\xi.
\]
Fix a radial function $\Phi_0 \in C_c^\infty(\R^d)$ with $0 \le \Phi_0 \le 1$, $\Phi_0(\xi) = 1$ for $|\xi| \le \frac{5}{4}$, and $\supp\Phi_0 \subseteq \{|\xi| \le \frac{7}{4}\}$. Set $\psi(\xi) := \Phi_0(\xi/2) - \Phi_0(\xi)$, supported in $\{\frac{5}{4} \le |\xi| \le \frac{7}{2}\}$, and $\widetilde{\psi}(\xi) := \psi(2\xi) + \psi(\xi) + \psi(\xi/2)$, which equals $1$ on $\supp\psi$. Define $S_L h := \mathcal{F}^{-1}[\Phi_0(2^{-L}\cdot)\widehat{h}]$, $\cP_\ell h := \mathcal{F}^{-1}[\psi(2^{-\ell}\cdot)\widehat{h}]$, and $\widetilde{\cP}_\ell := \cP_{\ell-1} + \cP_\ell + \cP_{\ell+1}$, so $\cP_\ell = \cP_\ell\widetilde{\cP}_\ell$. By the Mikhlin--H\"ormander Littlewood--Paley theorem, for every $1 < p < \infty$,
\begin{equation}
\Bigl\|\Bigl(\sum_{\ell \in \Z} |\cP_\ell h|^2\Bigr)^{1/2}\Bigr\|_{L^p(\R^d)} \lesssim_{d, p} \|h\|_{L^p(\R^d)}.
\end{equation}

Proposition~(prop:density) below generalizes the local density estimate of Hu and Zhou \cite[Proposition~3.1]{HuZhou2026}, which assumes only $F$-density and uses diagonal $L^p$ bounds with $1 < p \le 2$. Because $\ell^p \subsetneq \ell^q$ whenever $p < q$, one cannot bound the $\ell^p$ sum of cube-level $L^q(R)$ norms directly by a single global $L^q(\R^d)$ norm. To lift an off-diagonal single-scale $L^p \to L^q$ wave estimate across all good scales without losing $\varepsilon$, we localize the high-frequency input spatially to shifted cubes $R + 2^{-k}n$ *inside* the frequency projection $\cP_{k+m'}$, preserving annulus support while gaining rapid Schwartz decay for $|n|_\infty \ge 3$, so that the good-cube $G$-density bound cancels the rescaling factor $2^{\pm kd(1/p - 1/q)}$ identically.

**Proposition (Two-sided off-diagonal local density estimate).** 
Let $2 \le p \le q < \infty$ and $\beta > 0$. Suppose there exists $A_{p, q, \beta} < \infty$ such that for every integer $m \ge 1$ and every $h \in L^p(\R^d)$,
\begin{equation}
\|M_0 \cP_m h\|_{L^q(\R^d)} \le A_{p, q, \beta}\,2^{-m\beta}\,\|h\|_{L^p(\R^d)}.
\end{equation}
Let $S \in \D$, let $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ contain $S$, and let $F \subseteq 3S$ and $G \subseteq S$ be measurable sets satisfying, for some $\delta_F, \delta_G > 0$ and every $R \in \cG_S$,
\begin{equation}
|F \cap B(x, u)| \le \delta_F\,u^d \quad (x \in R,\ u \ge \ell(R)) \qquad \text{and} \qquad |G \cap R| \le \delta_G\,|R|.
\end{equation}
Then for every real number $N \ge 1$,
\begin{equation}
\int_G T_S^{\cG_S} \one_F(x)\,dx \le C(d, p, \beta, A_{p, q, \beta})\Bigl(N\,\delta_F\,|G| + N^{-\beta}\,\delta_G^{\frac{1}{p} - \frac{1}{q}}\,|F|^{\frac{1}{p}}\,|G|^{1 - \frac{1}{p}}\Bigr).
\end{equation}

**Proof.** 
We first rescale $S = x_S + [0, L)^d$ ($L = \ell(S)$) to the unit cube $Q_0 := [0, 1)^d$ via $\Phi_S(u) := x_S + L u$. By dilation invariance $(A_{L\tilde{t}}\one_F)(x_S + L u) = (A_{\tilde{t}}\one_{\Phi_S^{-1}(F)})(u)$, the sets $\widetilde{F} := \Phi_S^{-1}(F) \subseteq 3Q_0$ and $\widetilde{G} := \Phi_S^{-1}(G) \subseteq Q_0$ satisfy~(eq:density-hyp) with identical $\delta_F, \delta_G$ relative to $\widetilde{\cG} := \{\Phi_S^{-1}(R) : R \in \cG_S\}$ inside $\D_k(Q_0) := \{2^{-k}([0, 1)^d + \nu) : \nu \in \{0, \dots, 2^k - 1\}^d\}$. Thus we assume $S = Q_0 = [0, 1)^d$.

Next, partition $G$ measurably by its winning good scale. For $x \in G \setminus Z_{\one_F}$ (Section~(sec:prelim)), let $\cG(x)$ consist of all $k \in \Z_{\ge 0}$ whose containing cube $R \in \D_k(Q_0)$ belongs to $\cG_{Q_0}$ (so $0 \in \cG(x)$). On $G_+ := \{x \in G \setminus Z_{\one_F} : T_{Q_0}^{\cG_{Q_0}} \one_F(x) > 0\}$, define
\[
k(x) := \min\bigl\{k \in \cG(x) : M_k\one_F(x) \ge \tfrac{1}{2}T_{Q_0}^{\cG_{Q_0}}\one_F(x)\bigr\}
\]
and $G^{(k)} := \{x \in G_+ : k(x) = k\}$. The sets $\{G^{(k)}\}_{k \ge 0}$ are pairwise disjoint measurable subsets of $G$, every $R \in \D_k(Q_0)$ with $|G^{(k)} \cap R| > 0$ belongs to $\cG_{Q_0}$, and
\begin{equation}
\int_G T_{Q_0}^{\cG_{Q_0}} \one_F(x)\,dx \le 2 \sum_{k=0}^\infty \int_{G^{(k)}} M_k\one_F(x)\,dx.
\end{equation}

Set $m_0 := \lfloor \log_2 N \rfloor + 1 \ge 1$ and $N_0 := 2^{m_0} \in (N, 2N]$. Since $S_{k+m_0+M}\one_F \to \one_F$ in $L^{p_0}(\R^d)$ as $M \to \infty$,~(eq:single-scale-lp0) and passing to a subsequence yield, for almost every $x \in G^{(k)}$,
\begin{equation}
M_k\one_F(x) \le M_k(S_{k+m_0}\one_F)(x) + \sum_{m' = m_0}^\infty M_k(\cP_{k+m'}\one_F)(x).
\end{equation}

We bound the low-pass piece pointwise using $F$-density. Fix $k \ge 0$, $R \in \D_k(Q_0) \cap \cG_{Q_0}$, $x \in G^{(k)} \cap R$, and $t \in (2^{-k-1}, 2^{-k}]$, and write $L_0 := k + m_0$ ($2^{L_0} = 2^k N_0$) and $\varphi_0 := \mathcal{F}^{-1}[\Phi_0] \in \mathcal{S}(\R^d)$. Then $(A_t S_{L_0}\one_F)(x) = \int_F K_{t, L_0}(x - y)\,dy$, where $K_{t, L_0}(z) := \int_{\mathbb{S}^{d-1}} 2^{L_0 d}\varphi_0(2^{L_0}(z - t\omega))\,d\sigma(\omega)$.

We rescale $z = 2^{-k}\tilde{z}$ and $t = 2^{-k}\tilde{t}$ with $\tilde{t} \in (\frac{1}{2}, 1]$ and use $|\varphi_0(w)| \lesssim_d (1 + |w|)^{-2d}$. Away from the unit sphere, $|\tilde{z} - \tilde{t}\omega| \ge \frac{1}{5}(1 + |\tilde{z}|)$. Near it, the angle $\theta \in [0, \pi]$ between $\omega$ and $\tilde{z}/|\tilde{z}|$ satisfies $|\tilde{z} - \tilde{t}\omega| \ge c_0\theta$ with $c_0 := (\sqrt{2}\pi)^{-1}$, and we integrate in polar coordinates on $\mathbb{S}^{d-1}$. This gives the two regimes
\[
|K_{t, L_0}(z)| \lesssim_d
\begin{cases}
2^{kd} N_0(1 + |\tilde{z}|)^{-2d}, & |\tilde{z}| \notin (\frac{1}{4}, 4], \\[2pt]
2^{kd} N_0^d \displaystyle\int_0^\pi (1 + c_0 N_0\theta)^{-2d}\theta^{d-2}\,d\theta \lesssim_d 2^{kd} N_0, & \frac{1}{4} < |\tilde{z}| \le 4.
\end{cases}
\]

Since $1 + |\tilde{z}| \le 5$ in the second regime, both cases combine into the uniform kernel bound
\begin{equation}
|K_{t, L_0}(z)| \lesssim_d 2^{kd} N_0(1 + 2^k|z|)^{-2d} \qquad \bigl(t \in (2^{-k-1}, 2^{-k}],\ z \in \R^d\bigr).
\end{equation}
We insert~(eq:kernel) and sum the $F$-density bounds $|F \cap B(x, 2^{\ell+1}2^{-k})| \le \delta_F\,(2^{\ell+1}2^{-k})^d$ over dyadic shells $\ell \ge 0$. This gives $M_k(S_{k+m_0}\one_F)(x) \lesssim_d N_0\delta_F \lesssim_d N\delta_F$ on $G^{(k)}$, and hence
\begin{equation}
\sum_{k=0}^\infty \int_{G^{(k)}} M_k(S_{k+m_0}\one_F)(x)\,dx \lesssim_d N\,\delta_F \sum_{k=0}^\infty |G^{(k)}| \le N\,\delta_F\,|G|.
\end{equation}

We now sum the high-pass terms via inner spatial shift splitting, $G$-density cancellation, and Littlewood--Paley. Fix $m' \ge m_0 \ge 1$. Rescaling $x \mapsto 2^{-k}x$ in~(eq:single-scale-gen) gives, for all $k \ge 0$ and $v \in L^p(\R^d)$,
\begin{equation}
2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_k(\cP_{k+m'} v)\|_{L^q(\R^d)} \le A_{p, q, \beta}\,2^{-m'\beta}\,\|v\|_{L^p(\R^d)}.
\end{equation}
Set $v_{k, m'} := \widetilde{\cP}_{k+m'}\one_F \in L^p(\R^d)$, so that $\cP_{k+m'}\one_F = \cP_{k+m'} v_{k, m'}$. For each $R \in \D_k(Q_0)$ and $n \in \Z^d$, we localize $v_{k, m'}$ to the shifted cube $R + 2^{-k}n$ by setting $v_{k, m'}^{(R, n)} := \one_{R + 2^{-k}n} v_{k, m'}$.

These pieces recombine pointwise. Indeed, $\sum_{|n|_\infty \le L'} v_{k, m'}^{(R, n)} \to v_{k, m'}$ in $L^p(\R^d)$ as $L' \to \infty$. The kernel $\mathcal{F}^{-1}[\psi(2^{-(k+m')}\cdot)]$ lies in $\mathcal{S}(\R^d) \subset L^{p'}(\R^d)$, so by H\"older's inequality this convergence becomes uniform on $\R^d$ after convolution. Therefore $M_k(\cP_{k+m'}\one_F)(x) \le \sum_{n \in \Z^d} M_k(\cP_{k+m'} v_{k, m'}^{(R, n)})(x)$ for every $x \in R$. For near shifts ($|n|_\infty \le 2$),~(eq:rescaled-gen) gives
\[
2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_k(\cP_{k+m'} v_{k, m'}^{(R, n)})\|_{L^q(R)} \le A_{p, q, \beta}\,2^{-m'\beta}\,\|v_{k, m'}\|_{L^p(R + 2^{-k}n)}.
\]
For far shifts ($|n|_\infty \ge 3$), every $x \in R$, $t \in (2^{-k-1}, 2^{-k}]$, $\omega \in \mathbb{S}^{d-1}$, and $z \in R + 2^{-k}n$ satisfy $|(x - t\omega) - z| \ge \frac{1}{3}2^{-k}|n|_\infty$. Setting $M_* := d + \lceil \beta \rceil + 1$ and $\check{\psi} := \mathcal{F}^{-1}[\psi] \in \mathcal{S}(\R^d)$, the decay $|\check{\psi}(w)| \lesssim_{d, \beta} |w|^{-M_*}$ and H\"older's inequality on $R + 2^{-k}n$ yield
\[
\bigl|(\cP_{k+m'} v_{k, m'}^{(R, n)})(x - t\omega)\bigr| \lesssim_{d, \beta} 2^{kd/p}\,2^{-m'\beta}\,|n|_\infty^{-M_*}\,\|v_{k, m'}\|_{L^p(R + 2^{-k}n)},
\]
which after taking $L^q(R)$ gives the same bound with weight $w(n) := C_{d, \beta}|n|_\infty^{-M_*}$ (taking $w(n) := A_{p, q, \beta}$ for $|n|_\infty \le 2$, so $W := \sum_{n \in \Z^d} w(n) \lesssim_{d, \beta} A_{p, q, \beta} + 1$). Applying Minkowski's inequality in $L^q(R)$ and then in $\ell^p(\D_k(Q_0))$ and using disjointness of $\{R + 2^{-k}n : R \in \D_k(Q_0)\}$ yields
\begin{equation}
\Bigl(\sum_{R \in \D_k(Q_0)} \Bigl[2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_k(\cP_{k+m'}\one_F)\|_{L^q(R)}\Bigr]^p\Bigr)^{\frac{1}{p}} \le W\,2^{-m'\beta}\,\|v_{k, m'}\|_{L^p(\R^d)}.
\end{equation}

For each $k \ge 0$ and $R \in \D_k(Q_0)$ with $|G^{(k)} \cap R| > 0$ (hence $R \in \cG_{Q_0}$), H\"older's inequality $(q, q')$ and $|G^{(k)} \cap R| \le \delta_G 2^{-kd}$ cancel the rescaling power $2^{\pm kd(1/p - 1/q)}$:
\[
\int_{G^{(k)} \cap R} M_k(\cP_{k+m'}\one_F)(x)\,dx \le \delta_G^{\frac{1}{p} - \frac{1}{q}}\Bigl[2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_k(\cP_{k+m'}\one_F)\|_{L^q(R)}\Bigr]|G^{(k)} \cap R|^{1 - \frac{1}{p}}.
\]
We now sum over $(k, R)$. Applying H\"older's inequality with exponents $(p, p')$, inserting~(eq:cube-lp-lq), and then using the embedding $\ell^2 \hookrightarrow \ell^p$ (valid since $p \ge 2$) together with~(eq:LP), we obtain the high-pass bound
\begin{equation}
\sum_{k=0}^\infty \int_{G^{(k)}} M_k(\cP_{k+m'}\one_F)(x)\,dx \lesssim_{d, p, \beta, A_{p, q, \beta}} 2^{-m'\beta}\,\delta_G^{\frac{1}{p} - \frac{1}{q}}\,|F|^{\frac{1}{p}}\,|G|^{1 - \frac{1}{p}}.
\end{equation}
Finally, we sum~(eq:high-pass) geometrically over $m' \ge m_0$, where $2^{m_0} > N$. Combining the result with~(eq:win-scale), (eq:lp-split), and~(eq:low-pass) proves~(eq:density-est).

## Single-Scale \texorpdfstring{$\varepsilon = 0$
{eps=0} Frequency-Localized Generators}

We next supply the $\varepsilon = 0$ single-scale wave estimates required by Proposition~(prop:density). For $d \ge 3$, Plancherel ($\beta = \frac{d-2}{2} > 0$) and wave Strichartz directly furnish two fixed generators landing at $P_3$ and $P_4$. In $d = 2$, however, the Plancherel decay exponent $\beta = \frac{d-2}{2}$ vanishes (violating the $\beta > 0$ requirement of Proposition~(prop:density)), so we instead interpolate between Plancherel and S.~Lee's $(\frac{8}{3}, \frac{24}{5})$ bound to produce a one-parameter family $(p_\theta, q_\theta, \beta_\theta)$ with $\beta_\theta > 0$ sweeping along $(P_4 P_3)$ toward $P_3$.

**Lemma (Single-scale $\varepsilon = 0$ decay generators).** 
For every integer $m \ge 1$:

- (Plancherel, $d \ge 2$) At $p = q = 2$, $\|M_0 \cP_m h\|_{L^2(\R^d)} \lesssim_d 2^{-m\frac{d - 2}{2}}\|h\|_{L^2(\R^d)}$ for all $h \in L^2(\R^d)$.

- (Wave Strichartz, $d \ge 3$) For $p = 2$, $q_c := \frac{2(d + 1)}{d - 1} > 2$, and $\beta_c := \frac{d}{q_c} - \frac{1}{2} = \frac{d^2 - 2d - 1}{2(d + 1)} > 0$, $\|M_0 \cP_m h\|_{L^{q_c}(\R^d)} \lesssim_d 2^{-m\beta_c}\|h\|_{L^2(\R^d)}$ for all $h \in L^2(\R^d)$.

- (Planar bilinear-cone family, $d = 2$) For $\theta \in (0, 1]$, set $\frac{1}{p_\theta} := \frac{4 - \theta}{8}$, $\frac{1}{q_\theta} := \frac{12 - 7\theta}{24}$, and $\beta_\theta := \frac{\theta}{24} > 0$, so $2 < p_\theta < q_\theta \le \frac{24}{5}$ and $p_\theta \le \frac{8}{3}$. Then $\|M_0 \cP_m h\|_{L^{q_\theta}(\R^2)} \lesssim_\theta 2^{-m\beta_\theta}\|h\|_{L^{p_\theta}(\R^2)}$ for all $h \in L^{p_\theta}(\R^2)$.

**Proof.** 
First take $h \in \mathcal{S}(\R^d)$, independently of Section~(sec:prelim). By stationary phase on $\mathbb{S}^{d-1}$ \cite[Ch.~VIII, \S 1.2.1 and \S 3.1]{Stein1993}, for all $|\zeta| \ge \frac{1}{2}$,
\[
\widehat{\sigma}(\zeta) = \sum_{\pm} e^{\pm i|\zeta|}\,a_\pm(|\zeta|), \qquad |\partial_r^\ell a_\pm(r)| \lesssim_{d, \ell} r^{-\frac{d - 1}{2} - \ell} \quad (r \ge \tfrac{1}{2},\ \ell \ge 0).
\]
Fix $\eta_0 \in C_c^\infty((-1, 2))$ equal to $1$ on $[-\log 2, 2\log 2]$, and for $m \ge 1$ define
\[
b_{m, \pm}(u) := 2^{m\frac{d - 1}{2}}\eta_0(u)\,a_\pm(2^m e^u) \in C_c^\infty((-1, 2)).
\]
Because $\|\partial_u^\ell b_{m, \pm}\|_{L^1(\R)} \lesssim_{d, \ell} 1$ uniformly in $m$, we have $|\widehat{b_{m, \pm}}(\tau)| \lesssim_d (1 + |\tau|)^{-2d - 2}$. For $t \in [\frac{1}{2}, 1]$ and $\xi \in \supp\psi(2^{-m}\cdot)$, the variable $u := \log t + \log(2^{-m}|\xi|)$ lies in $[-\log 2, 2\log 2]$, so one-dimensional Fourier inversion and Fubini's theorem yield
\begin{equation*}
(A_t \cP_m h)(x) = 2^{-m\frac{d - 1}{2}} \sum_{\pm} \int_{\R} \widehat{b_{m, \pm}}(\tau)\,t^{i\tau}\,\bigl(e^{\pm i t\sqrt{-\Delta}} h_{m, \tau}\bigr)(x)\,\frac{d\tau}{2\pi},
\end{equation*}
where $h_{m, \tau} := \mathcal{F}^{-1}[(2^{-m}|\cdot|)^{i\tau}\widetilde{\psi}(2^{-m}\cdot)\widehat{\cP_m h}]$ obeys $\|h_{m, \tau}\|_{L^p} \lesssim_d (1 + |\tau|)^{2d}\|h\|_{L^p}$ for all $1 \le p \le \infty$. By Minkowski's integral inequality, each bound reduces to estimating
\[
2^{-m\frac{d - 1}{2}}\Bigl\|\sup_{1/2 < t \le 1} \bigl|e^{\pm it\sqrt{-\Delta}} g\bigr|\Bigr\|_{L^q(\R^d)}
\]
for $g \in \mathcal{S}(\R^d)$ with $\supp\widehat{g} \subseteq \{\frac{5}{4}2^m \le |\xi| \le \frac{7}{2}2^m\}$.

For $q \ge 2$, define $F(x, t) := (e^{\pm it\sqrt{-\Delta}} g)(x)$ and $\tilde{g} := \mathcal{F}^{-1}[(2^{-m}|\cdot|)\widetilde{\psi}(2^{-m}\cdot)\widehat{g}]$. Then $\partial_t F(x, t) = \pm i 2^m(e^{\pm it\sqrt{-\Delta}} \tilde{g})(x)$ with $\|\tilde{g}\|_{L^p} \lesssim_d \|g\|_{L^p}$. By the fundamental theorem of calculus,
\[
|F(x, t)|^q \le |F(x, t_0)|^q + q\int_{1/2}^1 |F(x, s)|^{q-1}|\partial_s F(x, s)|\,ds \qquad \bigl(t, t_0 \in [\tfrac{1}{2}, 1]\bigr).
\]
Averaging over $t_0 \in [\frac{1}{2}, 1]$, taking the supremum over $t \in (\frac{1}{2}, 1]$, integrating in $x$, and applying H\"older's inequality gives
\begin{equation*}
\Bigl\|\sup_{1/2 < t \le 1} |F(\cdot, t)|\Bigr\|_{L^q(\R^d)}^q \le 2\,\|F\|_{L^q(\R^d \times [1/2, 1])}^q + q\,\|F\|_{L^q(\R^d \times [1/2, 1])}^{q - 1}\,\|\partial_t F\|_{L^q(\R^d \times [1/2, 1])}.
\end{equation*}
Thus a spacetime estimate $\|e^{\pm it\sqrt{-\Delta}} g\|_{L^q(\R^d \times [1/2, 1])} \le C 2^{m\rho}\|g\|_{L^p(\R^d)}$ yields decay exponent $\beta = \frac{d - 1}{2} - \rho - \frac{1}{q}$.

In~(i), Plancherel gives $\rho = 0$ at $p = q = 2$, so $\beta = \frac{d - 2}{2}$. In~(ii), for $d \ge 3$ and $q_c = \frac{2(d+1)}{d-1}$, wave Strichartz \cite[Theorem~1]{Strichartz1977} (see also \cite[Corollary~1.3]{KeelTao1998}) gives $\rho = \frac{1}{2}$ at $p = 2$, yielding $\beta = \frac{d}{q_c} - \frac{1}{2} = \beta_c > 0$.

In~(iii), let $d = 2$ and take any $q \in (\frac{14}{3}, 5)$ with $\frac{1}{p} = 1 - \frac{3}{q}$; this range includes the pair $(p, q) = (\frac{8}{3}, \frac{24}{5})$. For such pairs, S.~Lee \cite[eq.~(1.4)]{Lee2003} gives $\rho = \frac{1}{2} + \frac{1}{p} - \frac{3}{q}$, hence $\beta = \frac{2}{q} - \frac{1}{p} = \frac{5}{q} - 1 > 0$. At $(\frac{8}{3}, \frac{24}{5})$ this is the exponent $\beta_1 = \frac{1}{24}$ of the case $\theta = 1$.

To reach the intermediate exponents, we linearize $M_0\cP_m$ over finite subsets $E' \subset (\frac{1}{2}, 1]$ and interpolate via Riesz--Thorin between the Plancherel bound~(i) at $\theta = 0$ and Lee's bound at $\theta = 1$. Letting $E' \uparrow (\frac{1}{2}, 1] \cap \Q$ establishes~(iii) on $\mathcal{S}(\R^2)$.

Finally, for general $h \in L^p(\R^d)$, approximating by $h_n \in \mathcal{S}(\R^d)$ gives $\|A_t\cP_m(h_n - h)\|_{L^\infty} \lesssim_{d, p, m} \|h_n - h\|_{L^p} \to 0$ uniformly in $(x, t)$, so Fatou's lemma extends~(i)--(iii) to $L^p(\R^d)$.

## Proof of Theorem~(thm:main
: Affine Collinearity and Cone Summation)

Let $d \ge 2$ and $(\frac{1}{r}, \frac{1}{s}) \in (P_1 P_4) \cup (P_4 P_3)$. By Proposition~(prop:recursion), it suffices to fix $S \in \D$, bounded measurable $f, h \ge 0$ with $\supp h \subseteq S$, $a_0, b_0 > 0$, and $\cG_S$ obeying Lemma~(lem:goodcube), and show $\int_S T_S^{\cG_S}(f\one_{3S}) h \lesssim_{d, r, s} a_0b_0|S|$.

Write $f_S := f\one_{3S}$ and $T_S := T_S^{\cG_S}$, and split $f_S$ at height $a_0$ without invoking global $L^r$ boundedness of $\M$. On $\{f_S \le a_0\}$, $T_S(f_S\one_{\{f_S \le a_0\}}) \le a_0$ pointwise, so H\"older's inequality and~(eq:good-bounds) give $\int_S T_S(f_S\one_{\{f_S \le a_0\}}) h \le a_0|S|^{1 - 1/s}\|h\|_{L^s(3S)} \le (3^d C_0)^{1/s}a_0b_0|S|$. On $\{f_S > a_0\}$, boundedness of $f, h$ leaves only finitely many level sets $F_i, G_j$ of Lemma~(lem:goodcube) nonempty (with $G_0 = \{x \in S : 0 < h(x) \le 2b_0\}$), so subadditivity yields
\[
\int_S T_S(f_S\one_{\{f_S > a_0\}})\,h\,dx \le 4a_0b_0 \sum_{i=0}^\infty \sum_{j=0}^\infty 2^{i+j} \int_{G_j} T_S \one_{F_i}(x)\,dx.
\]
Setting $X_i := 2^{ri}|F_i|$ and $Y_j := 2^{sj}|G_j|$, Lemma~(lem:goodcube) gives $\sum_{i \ge 0} X_i \le 3^d C_0|S|$ and $\sum_{j \ge 0} Y_j \le (1 + 3^d C_0)|S|$, reducing~(eq:local-goal) to proving
\begin{equation}
\sum_{i=0}^\infty \sum_{j=0}^\infty 2^{i+j} \int_{G_j} T_S^{\cG_S} \one_{F_i}(x)\,dx \lesssim_{d, r, s} |S|.
\end{equation}

Now let $(p, q, \beta_*)$ be any generator satisfying $2 \le p \le q < \infty$, $\beta_* > 0$, and~(eq:single-scale-gen) with constant $A_{p, q, \beta_*}$, and associate to it the critical vertex
\begin{equation}
W = (w_1, w_2) = W(p, q, \beta_*) := \Bigl(\frac{\beta_* + \frac{1}{p}}{1 + \beta_*},\, \frac{q(1 + \beta_*) - 1}{q(1 + \beta_*)}\Bigr)
\end{equation}
together with the exponent slopes $\kappa_i(W) := 1 - r w_1$ and $\kappa_j(W) := 1 - s w_2$. Apply Proposition~(prop:density) to $F = F_i$ and $G = G_j$ with $\delta_F = C_1 2^{-ri}$ and $\delta_G = 3^d C_0 2^{-sj}$ supplied by Lemma~(lem:goodcube)(it:Fdensity) and~(it:Gdensity), at the optimizing scale $N := 2^{\lambda_f i + \lambda_g j} \ge 1$ ($i, j \ge 0$) obtained by equating the dyadic prefactors of the low-pass and high-pass terms in~(eq:density-est), namely $N^{1 + \beta_*} = 2^{r(1 - 1/p)i + (s/q)j}$, which gives $\lambda_f := \frac{r(1 - 1/p)}{1 + \beta_*} > 0$ and $\lambda_g := \frac{s/q}{1 + \beta_*} > 0$. Substituting $|F_i| = 2^{-ri} X_i$, $|G_j| = 2^{-sj} Y_j$, and Young's inequality $X_i^{1/p} Y_j^{1 - 1/p} \le X_i + Y_j$ into~(eq:density-est) produces the master level-set bound
\begin{equation}
2^{i+j}\int_{G_j} T_S^{\cG_S} \one_{F_i}(x)\,dx \lesssim_{d, p, \beta_*, A_{p, q, \beta_*}} 2^{\kappa_i(W)\,i + \kappa_j(W)\,j}\bigl(X_i + Y_j\bigr) \qquad (i, j \in \Z_{\ge 0}).
\end{equation}
Notice that $W = P_1 = (0, 1)$ satisfies~(eq:master-level) trivially with constant $1$, since $T_S^{\cG_S}\one_{F_i} \le 1$ implies $2^{i+j}\int_{G_j} T_S^{\cG_S}\one_{F_i} \le 2^{i + (1-s)j} Y_j$. Moreover, the vertex mapping~(eq:vertex-map) shows that $W = P_4$ satisfies~(eq:master-level) in every dimension $d \ge 2$ via Lemma~(lem:generators)(ii) ($d \ge 3$) and Lemma~(lem:generators)(iii) at $\theta = 1$ ($d = 2$).

The geometric reason open boundary edges sum without logarithmic loss is that collinearity of $W_-$, $P(u)$, and $W_+$ along the boundary line makes the exponent forms $\kappa_i(W)i + \kappa_j(W)j$ vanish along the same critical ray $i = \mu j$ with opposite signs on the two sides of $u$.

**Lemma (Affine collinearity and cone summation).** 
Let $a, b \in \R$ with $b > 0$, set $P(u) := (u, a - bu)$, let $(\frac{1}{r}, \frac{1}{s}) = P(u)$ with $r, s > 0$, and put $\mu := bs/r > 0$.

-  For every point $W = P(w)$ on the line, $\kappa_i(P(w))\,i + \kappa_j(P(w))\,j = -r(w - u)(i - \mu j)$ for all $i, j \in \R$.

-  Under the hypotheses of Lemma~(lem:goodcube) (with $S \in \D$, $\cG_S$, $F_i$, $G_j$, and $X_i, Y_j$ satisfying $\sum_{i=0}^\infty X_i \le 3^d C_0|S|$ and $\sum_{j=0}^\infty Y_j \le (1 + 3^d C_0)|S|$), if two vertices $W_- = P(w_-)$ and $W_+ = P(w_+)$ with $w_- < u < w_+$ satisfy~(eq:master-level) with constants $C_-, C_+$, then setting $\gamma_* := r\min(u - w_-,\, w_+ - u) > 0$ yields
\[
2^{i+j}\int_{G_j} T_S^{\cG_S}\one_{F_i}(x)\,dx \le \max(C_-, C_+)\,2^{-\gamma_*|i - \mu j|}\bigl(X_i + Y_j\bigr) \qquad ((i, j) \in \Z_{\ge 0}^2),
\]
and summing over $(i, j) \in \Z_{\ge 0}^2$ establishes~(eq:level-sum).

**Proof.** 
Since $ru = 1$ and $s(a - bu) = 1$, we have $\kappa_i(P(w)) = 1 - rw = -r(w - u)$ and $\kappa_j(P(w)) = 1 - s(a - bw) = bs(w - u) = r(w - u)\mu$, proving~(it:collinear-identity). For~(it:cone-sum), apply $W_-$ when $i \le \mu j$ and $W_+$ when $i \ge \mu j$, and sum using $\sup_{x_0 \in \R}\sum_{n \in \Z} 2^{-\delta|n - x_0|} \le \frac{2}{1 - 2^{-\delta}}$ for $\delta \in \{\gamma_* \mu, \gamma_*\}$ together with the global bounds on $\sum_i X_i$ and $\sum_j Y_j$.

**Proof (Completion of the proof of Theorem~(thm:main)).** 
It remains to exhibit straddling collinear generators $W_- = P(w_-)$ and $W_+ = P(w_+)$ with $w_- < u = \frac{1}{r} < w_+$ on each open boundary edge. On $(P_1 P_4)$ in every dimension $d \ge 2$, the edge lies on $P(u) = (u, 1 - \frac{1}{d}u)$ with $u \in (0, \frac{d(d-1)}{d^2+1})$, straddled by $W_- = P_1 = P(0)$ and $W_+ = P_4 = P(\frac{d(d-1)}{d^2+1})$.

On $(P_4 P_3)$ for $d \ge 3$, the edge lies on $P(u) = (u, 2 - \frac{d+1}{d-1}u)$ with $u \in (\frac{d(d-1)}{d^2+1}, \frac{d-1}{d})$, straddled by $W_- = P_4$ and $W_+ = W(2, 2, \frac{d-2}{2}) = P_3 = P(\frac{d-1}{d})$ from Lemma~(lem:generators)(i).

On $(P_4 P_3)$ for $d = 2$, the edge lies on $P(u) = (u, 2 - 3u)$ with $u = \frac{1}{r} \in (\frac{2}{5}, \frac{1}{2})$, straddled by $W_- = P_4 = P(\frac{2}{5})$ and $W_+ = W(p_\theta, q_\theta, \beta_\theta) = P(w_+(\theta))$ from Lemma~(lem:generators)(iii), where $w_+(\theta) := \frac{12 - 2\theta}{24 + \theta}$. Since $w_+(\theta)$ increases strictly toward $\frac{1}{2}$ as $\theta \to 0^+$ and crosses $\frac{1}{r}$ at $\theta = \frac{12(r - 2)}{2r + 1}$, taking half that threshold, $\theta := \frac{6(r - 2)}{2r + 1} \in (0, \frac{1}{2})$, ensures $w_+(\theta) = \frac{2(r + 3)}{9r + 2} \in (\frac{1}{r}, \frac{1}{2})$ (as $2r(r + 3) - (9r + 2) = (r - 2)(2r + 1) > 0$). Lemma~(lem:collinear) establishes~(eq:level-sum) in all three cases, completing the proof of Theorem~(thm:main).

## Verification and Acknowledgments

The language models Gemini 4 Carbon, Gemini 4 Neon, and Claude Opus 5.5 did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject. This note is not formalized in Lean.

## References

- **[BRS2024]** D.~Beltran, J.~Roos, and A.~Seeger,
*Multi-scale sparse domination*,
Mem. Amer. Math. Soc. **298** (2024), no.~1491, [arXiv:2009.00227](https://arxiv.org/abs/2009.00227).

- **[HuZhou2026]** B.~Hu and X.~Zhou,
*Critical edges and endpoint sparse dominations for the lacunary spherical maximal operator*,
preprint (2026), [arXiv:2611.25511](https://arxiv.org/abs/2611.25511).

- **[KeelTao1998]** M.~Keel and T.~Tao,
*Endpoint Strichartz estimates*,
Amer. J. Math. **120** (1998), no.~5, 955--980.

- **[Lacey2019]** M.~T.~Lacey,
*Sparse bounds for spherical maximal functions*,
J. Analyse Math. **139** (2019), no.~2, 613--635, [arXiv:1702.08594](https://arxiv.org/abs/1702.08594).

- **[Le2026LegendreAssouad]** L.~V.~H.~Le,
*The Legendre--Assouad conjecture for spherical and curved hypersurface maximal functions*,
Hexagon preprint 2612.04588, Zenodo, 2026, <https://doi.org/10.5281/zenodo.25403094>.

- **[Lee2003]** S.~Lee,
*Endpoint estimates for the circular maximal function*,
Proc. Amer. Math. Soc. **131** (2003), no.~5, 1433--1442.

- **[LernerNazarov2019]** A.~K.~Lerner and F.~Nazarov,
*Intuitive dyadic calculus: the basics*,
Expo. Math. **37** (2019), no.~3, 225--265, [arXiv:1508.05639](https://arxiv.org/abs/1508.05639).

- **[RoosSeeger2026]** J.~Roos and A.~Seeger,
*Problems on spherical maximal functions*,
to appear in Bull. Amer. Math. Soc., [arXiv:2511.11283](https://arxiv.org/abs/2511.11283) (v2, May 2026).

- **[Stein1993]** E.~M.~Stein,
*Harmonic Analysis: Real-Variable Methods, Orthogonality, and Oscillatory Integrals*,
Princeton Univ. Press, Princeton, NJ, 1993.

- **[Strichartz1977]** R.~S.~Strichartz,
*Restrictions of Fourier transforms to quadratic surfaces and decay of solutions of wave equations*,
Duke Math. J. **44** (1977), no.~3, 705--714.
