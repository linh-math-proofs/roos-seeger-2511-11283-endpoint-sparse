# Endpoint Sparse Domination on Critical Boundary Edges for Spherical Maximal Operators

- **Author:** Linh V. H. Le (`Unaffiliated, USA`, ORCID `0009-0009-4743-5806`)
- **Repository:** <https://github.com/linh-math-proofs/roos-seeger-2511-11283-endpoint-sparse>
- **Source problem:** arXiv:2511.11283
- **Zenodo DOI:** <https://doi.org/10.5281/zenodo.25399541>
- **Canonical files:** [`RESEARCH_NOTE.pdf`](RESEARCH_NOTE.pdf) · [`RESEARCH_NOTE.tex`](RESEARCH_NOTE.tex) · [`CITATION.cff`](CITATION.cff)

---
## Abstract

We resolve affirmatively Problem~4.3(i) of Roos and Seeger on endpoint sparse domination for the full Euclidean spherical maximal operator $\mathcal{M}$ in every dimension $d \ge 2$: for all $(1/r, 1/s)$ on either open critical boundary edge $(P_1 P_4)$ or $(P_4 P_3)$ of Lacey's quadrangle, $\mathcal{M}$ admits finite single-lattice $(r, s)_m$-sparse domination, proved directly from single-scale wave estimates without assuming Stein's or Bourgain's global $L^p$ maximal theorems. Our two-stage stopping-time recursion and off-diagonal local density engine also yield symmetric log-free mixed Lorentz and sub-unit logarithmic Orlicz bounds at $P_4$ and $P_3$, a sharp self-contained weighted theory on $A_{p/r} \cap \mathrm{RH}_{(s'/p)'}$ with exact reverse H\"older exponent $1/p$, and a unified extension to all critical edges and corners of Roos and Seeger's fractal sparse quadrilaterals $\mathcal{P}_{\mathrm{sp}}(\mu, \alpha)$. Finally, a scale-invariant positive linear counterexample shows that Fourier orthogonality is unavoidable at the critical boundary.

\setcounter{tocdepth}{1}

## Introduction and Main Results

For $d \ge 2$, let $\sigma$ denote the completed normalized surface measure on the unit sphere $\mathbb{S}^{d-1} \subset \R^d$ with $\sigma(\mathbb{S}^{d-1}) = 1$, define the spherical averages $A_t f(x) := (f * \sigma_t)(x) = \int_{\mathbb{S}^{d-1}} f(x - t\omega)\,d\sigma(\omega)$ for $t > 0$, and let $\M f(x) := \sup_{t > 0} |A_t f(x)|$ be the full Euclidean spherical maximal operator (with lacunary counterpart $\Mlac f(x) := \sup_{k \in \Z} |A_{2^k} f(x)|$). Lacey \cite{Lacey2019} proved that $\M$ admits $(r, s)$-sparse domination throughout the open interior of the quadrangle $\cQ_{\mathrm{Lacey}} \subset [0, 1]^2$ with vertices
\begin{equation}
P_1 = (0, 1), \quad P_2 = \Bigl(\frac{d - 1}{d}, \frac{1}{d}\Bigr), \quad P_3 = \Bigl(\frac{d - 1}{d}, \frac{d - 1}{d}\Bigr), \quad P_4 = \Bigl(\frac{d^2 - d}{d^2 + 1}, \frac{d^2 - d + 2}{d^2 + 1}\Bigr),
\end{equation}
and Beltran, Roos, and Seeger \cite{BRS2024} established a general equivalence between the interior of the local $L^p \to L^q$ type set and the interior of the sparse exponent set. On the local side, sharp $L^p \to L^q$ estimates on the corresponding open critical boundary edges were settled by S.~Lee \cite{Lee2003} (and at the corresponding local corner $Q_4 = (\frac{d(d - 1)}{d^2 + 1}, \frac{d - 1}{d^2 + 1})$ by Lee and Zhao \cite{LeeZhao2026}), whereas sparse domination fails on the open vertical edge $(P_2 P_3)$ by Stein's example at $p = d/(d - 1)$. In their survey \cite[Section~4, Problem~4.3]{RoosSeeger2026}, Roos and Seeger asked whether sparse domination holds on the open critical boundary edges for the full spherical maximal operator $\M$ (Part~(i)) and for the lacunary operator $\Mlac$ (Part~(ii)).

Two obstructions kept the critical boundary of $\M$ open. Multi-scale sparse frameworks \cite{Lacey2019, BRS2024} require a positive single-scale continuity-modulus gain $2^{-\varepsilon m}$ ($\varepsilon > 0$), which vanishes identically on the open edges $(P_1 P_4)$ and $(P_4 P_3)$. Hu and Zhou \cite{HuZhou2026} recently resolved Part~(ii) for $\Mlac$ via a single-function local density stopping-time argument, but their diagonal $L^p \to L^p$ remainder would demand $\varepsilon = 0$ diagonal local smoothing down to $p = 2d/(d - 1)$ for $\M$, which fails at the endpoint and remains open in low dimensions. Our first theorem settles Problem~4.3(i) of Roos and Seeger \cite{RoosSeeger2026} affirmatively in every dimension $d \ge 2$, directly in Lacey's stronger finite single-lattice $m$-sparse form and without invoking Stein's \cite{Stein1976} or Bourgain's \cite{Bourgain1986} global maximal theorems, which are recovered as unweighted corollaries.

To state our results precisely, fix a standard system of $3^d$ shifted dyadic lattices $\fQ = \bigcup_{\omega \in \{0, 1, 2\}^d} \D^{(\omega)}$ in $\R^d$ (Section~(sec:lattices)). A collection $\fS \subset \fQ$ is *sparse* ($\frac{1}{2}$-sparse) if there exist pairwise disjoint measurable subsets $E_Q \subset Q$ with $|E_Q| \ge \frac{1}{2}|Q|$ for all $Q \in \fS$. For $1 \le p \le \infty$ and a cube $Q \subset \R^d$, write $\avg{|f|}{Q, p} := (|Q|^{-1}\int_Q |f|^p\,dx)^{1/p}$ (with $\avg{|f|}{Q, \infty} := \|f\|_{L^\infty(Q)}$), define the maximal sparse form
\[
\Lambda^*_{p_1, p_2}(f, g) := \sup_{\fS \subset \fQ\text{ sparse}} \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, p_1}\,\avg{|g|}{Q, p_2},
\]
and write $T \in \Sp(p_1, p_2)$ if $|\int_{\R^d} (Tf)(x)\,g(x)\,dx| \le C\,\Lambda^*_{p_1, p_2}(f, g)$ for all bounded compactly supported Lebesgue-measurable functions $f, g$ on $\R^d$. For local averages $(X, Y)$ (writing $r$ for $L^r$), we use two strictly stronger finite single-lattice classes: $T \in \Sp_1(X, Y)$ means that for all bounded compactly supported measurable $f, g$, there exist $\omega \in \{0, 1, 2\}^d$ and a finite $\frac{1}{2}$-sparse collection $\fS \subset \D^{(\omega)}$ satisfying $|\int_{\R^d} (Tf)\,g| \le C \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, X}\,\avg{|g|}{Q, Y}$; and $T \in \Sp_m(X, Y)$ (Lacey's $m$-sparse form \cite[eq.~(1.2)]{Lacey2019}, called $(r, s)_m$-sparse when $(X, Y) = (L^r, L^s)$) additionally supplies pairwise disjoint measurable subsets $\{F_Q\}_{Q \in \fS}$ with $F_Q \subseteq Q$ such that
\[
\Bigl|\int_{\R^d} (Tf)(x)\,g(x)\,dx\Bigr| \le C \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, X}\,\avg{|g|\one_{F_Q}}{Q, Y}.
\]
Clearly $\Sp_m(r, s)$ implies $\Sp_1(r, s)$ and hence $\Sp(r, s)$, while $\Sp_m$ yields strictly sharper quantitative weighted estimates. When $d = 2$, $P_2 = P_3 = (\frac{1}{2}, \frac{1}{2})$ and $P_4 = (\frac{2}{5}, \frac{4}{5})$, so both open segments $(P_1 P_4)$ and $(P_4 P_3)$ of~(eq:lacey-vertices) are non-degenerate. Writing $(r, s) := (p_1, p_2)$, $p_3 := \frac{d}{d - 1}$, $r_4 := \frac{d^2 + 1}{d(d - 1)}$, $s_4 := \frac{d^2 + 1}{d^2 - d + 2}$, and $q_4 := s_4' = \frac{d^2 + 1}{d - 1}$, the two open critical boundary edges are $(P_1 P_4)$, given by $\frac{1}{s} = 1 - \frac{1}{dr}$ for $\frac{1}{r} \in (0, \frac{d(d-1)}{d^2+1})$, and $(P_4 P_3)$, given by $\frac{1}{s} = 2 - \frac{d+1}{d-1}\frac{1}{r}$ for $\frac{1}{r} \in (\frac{d(d-1)}{d^2+1}, \frac{d-1}{d})$.

**Theorem (Resolution of Roos--Seeger Problem~4.3(i)).** 
Let $d \ge 2$, and let $(\frac{1}{r}, \frac{1}{s})$ belong to either open boundary edge $(P_1 P_4)$ or $(P_4 P_3)$ of Lacey's quadrangle~(eq:lacey-vertices). There exists a constant $C = C(d, r, s) < \infty$ such that for all bounded compactly supported Lebesgue-measurable functions $f, g$ on $\R^d$, there exist a shifted lattice $\D^{(\omega)} \subset \fQ$, a finite $\frac{1}{2}$-sparse collection $\fS \subset \D^{(\omega)}$, and pairwise disjoint measurable subsets $\{F_Q\}_{Q \in \fS}$ with $F_Q \subseteq Q$ satisfying
\[
\Bigl|\int_{\R^d} (\M f)(x)\,g(x)\,dx\Bigr| \le C \sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, r}\,\avg{|g|\one_{F_Q}}{Q, s} \le C\,\Lambda^*_{r, s}(f, g).
\]

Pushing the same framework to the critical vertices $P_4$ and $P_3$ yields symmetric log-free mixed Lorentz sparse bounds, sub-unit logarithmic Orlicz bounds, and a sharp self-contained weighted theory. For $1 \le p < \infty$, $\eta \ge 0$, and a cube $Q \subset \R^d$, let $\Phi_{p, \eta}(t) := t^p(1 + \log^+ t)^\eta$ with $\log^+ t := \max(0, \ln t)$ and define the local Luxemburg and Lorentz $(p, 1)$ averages
\begin{align*}
\avg{|h|}{Q, \Phi_{p, \eta}} &:= \inf\Bigl\{a > 0 : \frac{1}{|Q|}\int_Q \Phi_{p, \eta}\Bigl(\frac{|h|}{a}\Bigr)\,dx \le 1\Bigr\}, \\
\avg{|h|}{Q, L^{p, 1}} &:= |Q|^{-\frac{1}{p}}\int_0^\infty \bigl|\{x \in Q : |h(x)| > t\}\bigr|^{\frac{1}{p}}\,dt
\end{align*}
(noting that $\avg{\one_G}{Q, L^{p, 1}} = \avg{\one_G}{Q, p}$). We write $\Sp_m(\one_F, Y)$ when the $\Sp_m$ bound is restricted uniformly to indicators $f = \one_F$ of bounded measurable sets $F \subset \R^d$, and $\Sp(X, \one_G)$ when the maximal sparse bound $|\int_{\R^d} (Tf)\,g| \le C\,\Lambda^*_{X, s}(f, g)$ (at the ambient exponent $s$) is restricted uniformly to indicators $g = \one_G$ of bounded measurable sets $G \subset \R^d$.

**Theorem (Critical vertices $P_4$ and $P_3$).** 
Let $d \ge 2$, let $(1/r_4, 1/s_4) = P_4$, and define
\[
\kappa_*(d) := \begin{cases}
\dfrac{(d - 1)(d + 3)}{(d + 1)(d^2 + 1)}, & d \in \{2, 3\}, \\[8pt]
\dfrac{d^2 + 6d - 3}{(d + 5)(d^2 + 1)}, & d \ge 4,
\end{cases}
\]
so $\kappa_*(d) \in (0, \frac{1}{3}]$ (for instance, $\kappa_*(2) = \frac{1}{3}$, $\kappa_*(3) = \frac{3}{10}$, $\kappa_*(4) = \frac{37}{153}$, and $\kappa_*(5) = \frac{1}{5}$).

- For every $\kappa > \kappa_*(d)$ (and at $\kappa = 1 - \frac{1}{r_4} = \frac{d + 1}{d^2 + 1}$ when $d \ge 3$), we have $\M \in \Sp_m(\Phi_{r_4, \theta \kappa r_4},\allowbreak \Phi_{s_4, (1 - \theta)\kappa s_4})$ uniformly across $\theta \in [0, 1]$ with constant $C(d, \kappa) < \infty$.

- Both one-sided log-free mixed Lorentz sparse bounds hold at $P_4$ with dimensional constants $C_d < \infty$: namely, $\M \in \Sp_m(L^{r_4}, L^{s_4, 1})$ (using Lee and Zhao \cite{LeeZhao2026}), and $\M \in \Sp_m(\one_F, L^{s_4})$ and hence $\M \in \Sp_1(L^{r_4, 1}, L^{s_4})$ (proved directly from Strichartz and S.~Lee \cite{Lee2003} without Lee and Zhao \cite{LeeZhao2026}).

- For $d \ge 3$ and $p_3 = \frac{d}{d - 1}$, $\M \in \Sp_m(\one_F, L^{p_3, 1})$ and $\M \in \Sp_1(L^{p_3, 1}, L^{p_3, 1})$, strictly strengthening Kesler, Lacey, and Mena \cite{KLM2020} (cf.\ Roos and Seeger \cite[Remark~4.5]{RoosSeeger2026}). Consequently, $\M \in \Sp_1(\Phi_{p_3, \eta_1}, \Phi_{p_3, \eta_2})$ holds for all $\eta_1, \eta_2 > \frac{1}{d - 1}$, whereas even semi-restricted $\Sp(\Phi_{p_3, \eta_1}, \one_G)$ (at ambient exponent $p_3$) fails for every $0 \le \eta_1 \le \frac{1}{d - 1}$.

For a weight $w$, write $[w]_{A_\rho}$, $[w]_{A_1}$, and $[w]_{\RH_\sigma}$ for the standard Muckenhoupt and reverse H\"older characteristics over cubes, let $\MHL$ denote the uncentered Hardy--Littlewood maximal operator over cubes, set $[v]_{A_\infty} := \sup_Q v(Q)^{-1}\int_Q \MHL(v\one_Q)\,dx$, and define $\|h\|_{L^{q, \infty}(w)} := \sup_{\lambda > 0} \lambda\,w(\{|h| > \lambda\})^{1/q}$ and $\|f\|_{L^{q, 1}(w)} := \int_0^\infty w(\{|f| > t\})^{1/q}\,dt$. Exploiting disjointness of $\{F_Q\}$ directly in Theorem~(thm:weighted-msparse) avoids Bernicot, Frey, and Petermichl \cite{BFP2016} and resolves Lacey's questions on weighted $m$-sparse bounds and sharpness \cite[\S\S 7.2--7.3]{Lacey2019}.

**Corollary (Sharp weighted theory and optimality).** 
Let $d \ge 2$.

- For every $(\frac{1}{r}, \frac{1}{s}) \in (P_1 P_4) \cup (P_4 P_3)$, $p \in (r, s')$, $w \in A_{p/r} \cap \RH_{(s'/p)'}$ with $u := w^{-1/(p/r - 1)}$, and $f \in L^p(w)$,
\begin{align*}
\|\M f\|_{L^p(w)}
&\le C(d, r, s)\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}\Bigl([w]_{A_{p/r}}\,[w]_{\RH_{(s'/p)'}}\,[u]_{A_\infty}\Bigr)^{\frac{1}{p}}\|f\|_{L^p(w)} \\
&\le C(d, r, s)\,2^{\frac{1}{p - r}}\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}[w]_{A_{p/r}}^{\frac{1}{p - r}}\,[w]_{\RH_{(s'/p)'}}^{\frac{1}{p}}\,\|f\|_{L^p(w)}.
\end{align*}
Setting $w \equiv 1$ recovers Stein \cite{Stein1976} and Bourgain \cite{Bourgain1986}: $\|\M f\|_{L^p(\R^d)} \le C(d, p)\|f\|_{L^p(\R^d)}$ for all $p > \frac{d}{d - 1}$.

- At $P_4$, for every $p \in (r_4, q_4)$, $w \in A_{p/r_4} \cap \RH_\sigma$ with $\sigma := (q_4/p)'$ and $u := w^{-1/(p/r_4 - 1)}$, and $f \in L^p(w)$,
\[
\|\M f\|_{L^p(w)} \le C(d, p)\Bigl([w]_{A_{p/r_4}}\,[w]_{\RH_\sigma}\,[u]_{A_\infty}\Bigr)^{\frac{1}{p}}[w^\sigma]_{A_\infty}^{\frac{d - 1}{d^2 + 1}}\|f\|_{L^p(w)}.
\]

- Let $(\frac{1}{r}, \frac{1}{s}) \in (P_1 P_4) \cup (P_4 P_3)$ and $p \in (r, s')$. Define $\tilde{s}'_{\max}(p) := (\frac{d+1}{d-1}\frac{1}{p} - 1)^{-1}$ if $p \le r_4$ and $\tilde{s}'_{\max}(p) := d p$ if $p > r_4$, and set $\upsilon_{\RH}^*(r, s, p) := \frac{s'}{p\,\tilde{s}'_{\max}(p)} \in (0, \frac{1}{p})$. For all $w \in A_1 \cap \RH_{(s'/p)'}$,
\[
\|\M f\|_{L^p(w)} \le C(d, r, s)\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}\Bigl([w]_{A_1}\,[w]_{\RH_{(s'/p)'}}\Bigr)^{\frac{1}{p}}\|f\|_{L^p(w)},
\]
and for every $\varepsilon > 0$,
\[
\|\M f\|_{L^p(w)} \le C(d, r, s, p, \varepsilon)[w]_{A_1}^{\frac{1}{p}}[w]_{\RH_{(s'/p)'}}^{\upsilon_{\RH}^*(r, s, p) + \varepsilon}\|f\|_{L^p(w)},
\]
whereas any quantitative bound $\|\M\|_{L^p(w)} \le C[w]_{A_1}^{\upsilon_A}[w]_{\RH_{(s'/p)'}}^{\upsilon_{\RH}}$ on $A_1 \cap \RH_{(s'/p)'}$ requires $\upsilon_{\RH} \ge \upsilon_{\RH}^*(r, s, p)$. At $p = r$ with $\sigma_r := (s'/r)'$, every $w \in A_1 \cap \RH_{\sigma_r}$ obeys
\[
\|\M f\|_{L^{r, \infty}(w)} \le C(d, r, s)\bigl([w^{\sigma_r}]_{A_\infty}[w]_{A_1}[w]_{\RH_{\sigma_r}}\bigr)^{\frac{1}{r}}\|f\|_{L^r(w)}.
\]
At $P_4$ on $w \in A_1 \cap \RH_{\frac{d}{d-1}}$, both the strong-domain and lowered-exponent restricted weak-type bounds hold:
\begin{align*}
\|\M f\|_{L^{r_4, \infty}(w)} &\le C_d\,[w^{\frac{d}{d-1}}]_{A_\infty}^{\frac{d^2 - 1}{d^2 + 1}}\bigl([w]_{A_1}[w]_{\RH_{\frac{d}{d-1}}}\bigr)^{\frac{1}{r_4}}\|f\|_{L^{r_4}(w)}, \\
\|\M f\|_{L^{r_4, \infty}(w)} &\le C_d\bigl([w^{\frac{d}{d-1}}]_{A_\infty}[w]_{A_1}[w]_{\RH_{\frac{d}{d-1}}}\bigr)^{\frac{1}{r_4}}\|f\|_{L^{r_4, 1}(w)}.
\end{align*}

- For $d \ge 3$, $p_3 = \frac{d}{d - 1}$, and $\sigma_3 := \frac{d - 1}{d - 2}$, every $w \in A_1 \cap \RH_{\sigma_3}$ and $f \in L^{p_3, 1}(w)$ satisfy $\|\M f\|_{L^{p_3, \infty}(w)} \le C_d [w^{\sigma_3}]_{A_\infty}([w]_{A_1}[w]_{\RH_{\sigma_3}})^{(d-1)/d}\|f\|_{L^{p_3, 1}(w)}$ (recovering Bourgain \cite{Bourgain1985} at $w \equiv 1$), and $A_1 \cap \RH_{\sigma_3}$ is sharp.

- For every $p \in (r, s')$, the weight class $A_{p/r} \cap \RH_{(s'/p)'}$ is sharp on $(P_1 P_4) \cup \{P_4\} \cup (P_4 P_3)$ for $\M$, as well as on $(P_1, P_3(0)) \cup \{P_3(0)\} \cup (P_3(0), P_2(0))$ for $\Mlac$ (with $P_2(0), P_3(0)$ as in~(eq:fractal-vertices) below): whenever $(\alpha > 1/\sigma, \beta \ge \rho - 1)$ or $(\alpha \ge 1/\sigma, \beta > \rho - 1)$ (where $\rho := p/r$, $\sigma := (s'/p)'$), there exist $u_1, u_2 \in A_1$ for which the operator is unbounded on $L^p(u_1^\alpha u_2^{-\beta})$.

Any quantitative bound $\|T\|_{L^p(w)} \le C[w]_{A_{p/r}}^{\upsilon_A}[w]_{\RH_{(s'/p)'}}^{\upsilon_{\RH}}$ for $T \in \{\M, \Mlac\}$ on its corresponding boundary requires $\upsilon_A \ge \frac{1}{p}$ and $\upsilon_{\RH} \ge \frac{1}{p}$, so $\upsilon_{\RH} = \frac{1}{p}$ in~\textup{(a)} is exact. On $A_1 \cap \RH_{(s'/p)'}$, any bound for $\Mlac$ requires $\upsilon_{\RH} \ge \frac{s'}{p\,\tilde{s}'_{\max,\mathrm{lac}}(p)}$, where
\[
\tilde{s}'_{\max,\mathrm{lac}}(p) := \begin{cases}
\bigl(1 - d + \frac{d}{p}\bigr)^{-1}, & p \le \frac{d + 1}{d}, \\
d p, & p > \frac{d + 1}{d}.
\end{cases}
\]
Moreover, for $\Mlac$ on $(P_3(0), P_2(0))$ any $A_{p/r} \cap \RH_{(s'/p)'}$ bound requires $(\frac{p}{r} - 1)\upsilon_A + (1 - \frac{p}{s'})\upsilon_{\RH} \ge \frac{1}{p}$, and for $\M$ on power weights $|x|^a$, $\|\M\|_{L^p(|x|^a)} \ge \frac{c_d\,p}{(d - 1)p - d - a}$ whenever $p > \frac{d}{d - 1}$ and $a \in (1 - d, (d - 1)p - d)$.

Our framework extends uniformly to general fractal dilation sets $\E \subseteq (0, \infty)$ with associated maximal operator $\M_\E f(x) := \sup_{t \in \E} |A_t f(x)|$. For $R > 0$, write $\E_R := R^{-1}(\E \cap (R/2, R]) \subset (\frac{1}{2}, 1]$, let $\mathcal{N}(E, \delta)$ be the minimal number of open intervals of length $\delta$ covering $E$, and for $0 \le \mu \le \alpha \le 1$ set
\begin{align*}
\M^\mu_{\mathrm{unif}}(\E) &:= \sup_{R > 0} \sup_{0 < \delta \le 1} \delta^\mu\,\mathcal{N}(\E_R, \delta), \\
\mathcal{A}^\alpha_{\mathrm{unif}}(\E) &:= \sup_{R > 0} \sup_{0 < \delta \le \frac{1}{2}} \sup_{\substack{I \subset (1/2, 1]\\ \delta \le |I| \le \frac{1}{2}}} \Bigl(\frac{\delta}{|I|}\Bigr)^\alpha \mathcal{N}(\E_R \cap I, \delta).
\end{align*}
Let $\cP_{\mathrm{sp}}(\mu, \alpha)$ be Roos and Seeger's fractal sparse quadrilateral \cite[\S 5.3, eq.~(5.6)]{RoosSeeger2026} with vertices
\begin{equation}
\begin{aligned}
P_1 &= (0, 1), & P_2(\mu) &= \Bigl(\frac{d - 1}{d - 1 + \mu},\, \frac{\mu}{d - 1 + \mu}\Bigr), \\
P_3(\mu) &= \Bigl(\frac{d - \mu}{d - \mu + 1},\, \frac{d - \mu}{d - \mu + 1}\Bigr), & P_4(\alpha) &= \Bigl(\frac{d(d - 1)}{d^2 + 2\alpha - 1},\, \frac{d^2 - d + 2\alpha}{d^2 + 2\alpha - 1}\Bigr).
\end{aligned}
\end{equation}
Write $p_d := \frac{d + 1}{d}$, $r_3(\mu) := \frac{d - \mu + 1}{d - \mu}$, and $(1/r_4(\alpha), 1/s_4(\alpha)) := P_4(\alpha)$. Note that $\E = (0, \infty)$ ($\mu = \alpha = 1$) recovers Theorem~(thm:main), while $\mu = \alpha = 0$ upgrades Hu and Zhou \cite[Theorems~1.3 and~1.5]{HuZhou2026} to $\Sp_m$, $\Sp_m(L^{p_d}, L^{p_d, 1})$, and sub-unit log exponent $\frac{1}{d + 1}$.

**Theorem (Fractal sparse quadrilaterals $\cP_{\mathrm{sp}}(\mu, \alpha)$).** 
Let $d \ge 2$, $0 \le \mu \le \alpha \le 1$, and let $\E \subseteq (0, \infty)$ be nonempty.

- If $\mathcal{A}^\alpha_{\mathrm{unif}}(\E) < \infty$, then $\M_\E \in \Sp_m(r, s)$ for every $(\frac{1}{r}, \frac{1}{s}) \in (P_1, P_4(\alpha))$ (and also at $P_4(\alpha)$ when $\mu = 0 < \alpha \le 1$ and $\M^0_{\mathrm{unif}}(\E) < \infty$).

- If $\alpha > 0$, $\mathcal{A}^\alpha_{\mathrm{unif}}(\E) < \infty$, and $\M^\mu_{\mathrm{unif}}(\E) < \infty$, then $\M_\E \in \Sp_m(r, s)$ for every $(\frac{1}{r}, \frac{1}{s}) \in (P_4(\alpha), P_3(\mu))$.

- If $0 \le \mu < 1$ and $\M^\mu_{\mathrm{unif}}(\E) < \infty$, then $\M_\E \in \Sp_m(r, s)$ for every $(\frac{1}{r}, \frac{1}{s}) \in (P_3(\mu), P_2(\mu))$, recovering Seeger, Wainger, and Wright \cite{SWW1995}: $\|\M_\E f\|_{L^p} \lesssim \|f\|_{L^p}$ for all $p > 1 + \frac{\mu}{d - 1}$.

- At $P_3(0) = (\frac{1}{p_d}, \frac{1}{p_d})$ with $M_0 := \M^0_{\mathrm{unif}}(\E) < \infty$, we have $\M_\E \in \Sp_m(L^{p_d}, L^{p_d, 1})$ and $\M_\E \in \Sp_m(\Phi_{p_d, \theta/d}, \Phi_{p_d, (1-\theta)/d})$ uniformly in $\theta \in [0, 1]$, together with the weighted bound on $A_1 \cap \RH_{\frac{d}{d-1}}$:
\[
\|\M_\E f\|_{L^{p_d, \infty}(w)} \lesssim_{d, M_0} [w^{\frac{d}{d-1}}]_{A_\infty}\bigl([w]_{A_1}[w]_{\RH_{\frac{d}{d-1}}}\bigr)^{\frac{d}{d + 1}}\|f\|_{L^{p_d}(w)}.
\]

- For $0 < \mu < 1$ with $M_\mu := \M^\mu_{\mathrm{unif}}(\E) < \infty$, at $P_3(\mu)$ we have $\M_\E \in \Sp_m(\one_F, L^{r_3(\mu), 1})$, $\M_\E \in \Sp_1(L^{r_3(\mu), 1}, L^{r_3(\mu), 1})$, and $\M_\E \in \Sp_m(\Phi_{r_3(\mu), 2\theta/(d-\mu)},\allowbreak \Phi_{r_3(\mu), 2(1-\theta)/(d-\mu)})$ uniformly in $\theta \in [0, 1]$, and on $A_1 \cap \RH_{\sigma_3(\mu)}$ ($\sigma_3(\mu) := \frac{d - \mu}{d - \mu - 1}$),
\[
\|\M_\E f\|_{L^{r_3(\mu), \infty}(w)} \lesssim_{d, \mu, M_\mu} [w^{\sigma_3(\mu)}]_{A_\infty}\bigl([w]_{A_1}[w]_{\RH_{\sigma_3(\mu)}}\bigr)^{\frac{1}{r_3(\mu)}}\|f\|_{L^{r_3(\mu), 1}(w)}.
\]
For $0 < \alpha \le 1$ with $A_\alpha := \mathcal{A}^\alpha_{\mathrm{unif}}(\E) < \infty$ alone, at $P_4(\alpha)$ we have $\M_\E \in \Sp_m(\one_F, L^{s_4(\alpha)})$, $\M_\E \in \Sp_1(L^{r_4(\alpha), 1}, L^{s_4(\alpha)})$, and on $A_1 \cap \RH_{\frac{d}{d-1}}$,
\[
\|\M_\E f\|_{L^{r_4(\alpha), \infty}(w)} \lesssim_{d, \alpha, A_\alpha} \bigl([w^{\frac{d}{d-1}}]_{A_\infty}[w]_{A_1}[w]_{\RH_{\frac{d}{d-1}}}\bigr)^{\frac{1}{r_4(\alpha)}}\|f\|_{L^{r_4(\alpha), 1}(w)}.
\]
If in addition $0 < \mu \le \alpha$ and $M_\mu < \infty$, then setting
\[
\kappa_4(d, \alpha) := \begin{cases}
\dfrac{2\bigl((d - 1)^2 + 4\alpha(d - 1) + 2\alpha^2\bigr)}{(d - 1 + 2\alpha)(d^2 + 2\alpha - 1)}, & d \in \{2, 3\}, \\[10pt]
\dfrac{2\bigl((2 - \alpha)d^2 + (12\alpha - 2\alpha^2 - 4)d + (10\alpha^2 - 11\alpha + 2)\bigr)}{(d^2 + 2\alpha - 1)\bigl((2 - \alpha)d + 7\alpha - 2\bigr)}, & d \ge 4,
\end{cases}
\]
which satisfies $\kappa_4(d, \alpha) < 1$, we have $\M_\E \in \Sp_m(\Phi_{r_4(\alpha), \theta\kappa r_4(\alpha)}, \Phi_{s_4(\alpha), (1-\theta)\kappa s_4(\alpha)})$ uniformly in $\theta \in [0, 1]$ for every $\kappa > \kappa_4(d, \alpha)$.

Finally, we settle Remark~(iii) after Theorem~1.3 of Beltran, Roos, and Seeger \cite{BRS2024} negatively at the critical boundary: no Fourier-free black-box deduction from the closed local $L^p \to L^q$ quadrangle $\overline{Q_1 Q_2 Q_3 Q_4}$ (with $Q_1 = (0, 0)$, $Q_2 = (\frac{d-1}{d}, \frac{d-1}{d})$, $Q_3 = (\frac{d-1}{d}, \frac{1}{d})$, $Q_4 = (\frac{d(d-1)}{d^2+1}, \frac{d-1}{d^2+1})$) and global $L^p$ bounds can reach $(P_1 P_4) \cup \{P_4\} \cup (P_4 P_3)$.

**Theorem (Obstruction to Fourier-free endpoint sparse domination).** 
For every $d \ge 2$, there exists a $\Z^d$-equivariant nonnegative measurable kernel $K_0 : \R^d \times \R^d \to [0, \infty)$ supported in $\{1 \le |x - y| \le \sqrt{d + 8}\}$ such that the scale-invariant positive linear operators $\widetilde{M}_k f(x) := \int_{\R^d} 2^{kd} K_0(2^k x, 2^k y) f(y)\,dy$ ($k \in \Z$) and $\widetilde{M} f := \sup_{k \in \Z} |\widetilde{M}_k f|$ satisfy:

- $\|\widetilde{M}_0\|_{L^p(\R^d) \to L^q(\R^d)} \le 1$ for every $(\frac{1}{p}, \frac{1}{q}) \in \overline{Q_1 Q_2 Q_3 Q_4}$ (including all four vertices);

- $\|\widetilde{M}\|_{L^p(\R^d) \to L^p(\R^d)} < \infty$ for every $p \in (\frac{d}{d - 1}, \infty]$, and $\widetilde{M} \in \Sp(r, s)$ for every $(\frac{1}{r}, \frac{1}{s}) \in \Int(\cQ_{\mathrm{Lacey}})$;

- $\widetilde{M} \notin \Sp(r, s)$ for every $(\frac{1}{r}, \frac{1}{s}) \in (P_1 P_4) \cup \{P_4\} \cup (P_4 P_3)$.

### Proof architecture

We bypass both the vanishing continuity-modulus barrier and the diagonal local-smoothing obstruction with a two-stage outer-$f$ and inner-$g\one_{F_Q}$ stopping recursion (Proposition~(prop:recursion)) whose disjoint winning sets $\{F_Q\}$ simultaneously supply Lacey's $m$-sparse structure and feed a two-sided off-diagonal local density estimate (Proposition~(prop:density)). On each good cube $R$ of scale $2^{-k}$, the local $g$-density bound $|G^{(k)} \cap R| \le \delta_G 2^{-kd}$ cancels the rescaling factor $2^{\pm kd(1/p - 1/q)}$ identically, while splitting the high-pass input *inside* the frequency annulus $\cP_{k + m'}$ localizes cube-level $L^q(R)$ norms without losing Fourier orthogonality.

Any $\varepsilon = 0$ single-scale wave generator $(p, q, \beta_*)$ then maps to a critical vertex $W(p, q, \beta_*)$ (Section~(sec:generators)), and straddling collinear generators sum the level-set plane $(i, j) \in \Z_{\ge 0}^2$ geometrically across both open edges (Section~(sec:main-proof)), where $c_1 = c_2 = m$ collapses the cone to a single straddled ray. At the critical vertices (Sections~(sec:corners)--(sec:fractal)), level-set separation stalls inside the open critical cone $c_1 j \le i \le c_2 j$ (Figure~(fig:overview), right panel) at log exponent $1$: bilinear high-low cone grouping (Lemma~(lem:bilinear), using Lee and Zhao \cite{LeeZhao2026}) closes Slot~2 at $P_4$ ($\alpha = 1$), while global frequency regrouping with a composed-kernel shell-cube Schur test (Proposition~(prop:schur), independent of Lee and Zhao \cite{LeeZhao2026}) closes Slot~1 at $P_4(\alpha)$ for all $0 < \alpha \le 1$.

Meanwhile, $P_3$ and $P_3(\mu)$ ($0 < \mu < 1$) use single-generator indicator-to-Lorentz domination (Lemma~(lem:slot1-lorentz), plus linear frequency grouping Lemma~(lem:linear-cone) for Orlicz bounds at $P_3(\mu)$ and $P_4(\alpha)$), $P_3(0)$ uses Plancherel $m$-orthogonality (Lemma~(lem:planch-orth)), and $(P_3(\mu), P_2(\mu))$ uses moment-matched smooth radial kernels with a Seeger--Wright stopping time. Theorem~(thm:obstruction) (Section~(sec:obstruction)) finally shows via binary-run martingale cascades that the Fourier input in Proposition~(prop:density) cannot be replaced by single-scale $L^p \to L^q$ hypotheses alone.

\begin{figure}[tbp]
\centering
\begin{tikzpicture}[>=Stealth, font=\small]

\begin{scope}[scale=4.3]
  \draw[->] (0,0) -- (1.08,0) node[right] {$\frac{1}{r}$};
  \draw[->] (0,0) -- (0,1.08) node[above] {$\frac{1}{s}$};
  \draw[thin, gray!55, dashed] (0,1) -- (1,0);
  \draw[thin, gray!35] (1,0) -- (1,1) -- (0,1);

  
  
  \coordinate (P1) at (0,1);
  \coordinate (P2) at (0.6667, 0.3333);
  \coordinate (P3) at (0.6667, 0.6667);
  \coordinate (P4) at (0.6, 0.8);
  \coordinate (P30) at (0.75, 0.75);
  \coordinate (P20) at (1, 0);

  
  \fill[blue!6] (P1) -- (P30) -- (P20) -- cycle;
  \draw[blue!60!black, densely dashed, line width=0.8pt] (P1) -- (P30) -- (P20);

  
  \fill[green!12!gray!15] (P1) -- (P4) -- (P3) -- (P2) -- cycle;

  
  \draw[green!55!black, line width=1.6pt] (P1) -- (P4);
  \draw[green!55!black, line width=1.6pt] (P4) -- (P3);

  
  \draw[red!75!black, dashed, line width=1.4pt] (P2) -- (P3);

  
  \coordinate (Pu) at (0.33, 0.89);
  \fill[green!40!black] (Pu) circle (0.015);
  \node[above, font=\scriptsize, green!40!black] at (0.34, 0.90) {$P(u)$};

  
  \fill[black] (P1) circle (0.014) node[left, font=\scriptsize] {$P_1$};
  \fill[black] (P2) circle (0.014) node[below left, font=\scriptsize] {$P_2$};
  \fill[red!75!black] (P3) circle (0.016) node[left, font=\scriptsize, xshift=-2pt, yshift=1pt] {$P_3$};
  \fill[orange!80!black] (P4) circle (0.017) node[above, font=\scriptsize, xshift=-1pt] {$P_4$};
  \fill[blue!70!black] (P30) circle (0.014) node[above, font=\scriptsize, xshift=6pt] {$P_3(0)$};
  \fill[blue!70!black] (P20) circle (0.013) node[below, font=\scriptsize] {$P_2(0)$};

  
  \node[font=\scriptsize, black!75] at (0.34, 0.72) {$\cQ_{\mathrm{Lacey}}$};
  \node[font=\tiny, red!75!black, rotate=90] at (0.71, 0.50) {Stein fails};
  \node[font=\scriptsize, blue!60!black, anchor=west] at (0.95, 0.48) {$\cP_{\mathrm{sp}}(0,0)$};
  \draw[->, thin, blue!60!black] (0.95, 0.46) -- (0.865, 0.42);
\end{scope}

\begin{scope}[xshift=6.5cm, scale=1.0]
  \draw[->] (0,0) -- (4.4,0) node[right] {$j$ ($g$-level)};
  \draw[->] (0,0) -- (0,4.2) node[above] {$i$ ($f$-level)};

  
  \coordinate (O) at (0,0);
  \coordinate (R1) at (4.1, 1.25); 
  \coordinate (R2) at (2.35, 3.9); 

  
  \fill[gray!12] (O) -- (4.1, 0) -- (R1) -- cycle;
  \fill[orange!15] (O) -- (R1) -- (4.1, 3.9) -- (R2) -- cycle;
  \fill[green!12] (O) -- (R2) -- (0, 3.9) -- cycle;

  \draw[thick, black!80] (O) -- (R1) node[right, font=\scriptsize] {$i = c_1 j$};
  \draw[thick, black!80] (O) -- (R2) node[above, font=\scriptsize] {$i = c_2 j$};

  \node[font=\scriptsize, align=center, black!80] at (3.32, 0.26) {Low-$f$ trivial\\($T \le 1$)};
  \node[font=\scriptsize, align=center, orange!65!black] at (2.98, 2.28) {Critical cone\\$c_1 j \le i \le c_2 j$\\(bilinear / Schur)};
  \node[font=\scriptsize, align=center, green!45!black] at (0.92, 3.25) {Exterior\\($W_+$ decay)};
\end{scope}
\end{tikzpicture}
\caption{Left: Lacey's quadrangle $\cQ_{\mathrm{Lacey}}$ (illustrated for $d = 3$) inside the lacunary triangle $\cP_{\mathrm{sp}}(0, 0)$, with solid green $(r, s)_m$-sparse open edges $(P_1 P_4)$ and $(P_4 P_3)$, critical vertices $P_4$ and $P_3$, and dashed red Stein failure edge $(P_2 P_3)$. Right: the dyadic level-set plane $(i, j) \in \Z_{\ge 0}^2$ at a critical vertex such as $P_4$, where straddling fails inside the critical cone $c_1 j \le i \le c_2 j$ (whereas on an open edge $c_1 = c_2 = m$ collapses the cone to a single straddled ray).}

\end{figure}

## Preliminaries and Unified Two-Stage \texorpdfstring{$m$
{m}-Sparse Recursion}

To keep Sections~(sec:prelim)--(sec:main-proof) completely independent of Stein's and Bourgain's global maximal theorems, set $(p_0, q_0) := (2, \frac{2(d+1)}{d-1})$ for $d \ge 3$ and $(p_0, q_0) := (\frac{8}{3}, \frac{24}{5})$ for $d = 2$ ($2 \le p_0 < q_0 < \infty$), and define the dyadic local maximal function $M_k h(x) := \sup_{2^{-k-1} < t \le 2^{-k}} |(h * \sigma_t)(x)|$. For $\psi_0 \in \mathcal{S}(\R^d)$, expanding $\psi_0 = S_1\psi_0 + \sum_{m=1}^\infty \cP_m\psi_0$ (with the Littlewood--Paley operators $S_L, \cP_m$ defined in Section~(sec:density)) and combining the low-pass kernel bound of Section~(sec:density) with the $\mathcal{S}(\R^d)$ estimates of Lemma~(lem:generators)(ii) ($d \ge 3$) and Lemma~(lem:generators)(iii) at $\theta = 1$ ($d = 2$)---all proved independently of Section~(sec:prelim)---yields $\|\sup_{t \in (2^{-k-1}, 2^{-k}] \cap \Q} |\phi * \sigma_t|\|_{L^{q_0}(\R^d)} \lesssim_d 2^{kd(1/p_0 - 1/q_0)}\|\phi\|_{L^{p_0}(\R^d)}$ for all $\phi \in C_c(\R^d)$ and $k \in \Z$ by mollification and dilation.

Standard outer regularity and $C_c(\R^d)$-approximation then show that every Lebesgue null set $N \subset \R^d$ obeys $(\one_N * \sigma_t)(x) = 0$ simultaneously for all $t > 0$ at a.e.\ $x \in \R^d$, and that every measurable $f \in L^{p_0}(\R^d) \cap L^\infty(\R^d)$ admits a null set $Z_f \subset \R^d$ off which $t \mapsto (f * \sigma_t)(x)$ is well-defined and continuous on $(0, \infty)$ (yielding measurability of $\sup_{t \in E} |f * \sigma_t|$ via any countable dense $D \subseteq E$) together with
\begin{equation}
\|M_k f\|_{L^{q_0}(\R^d)} \lesssim_d 2^{kd(\frac{1}{p_0} - \frac{1}{q_0})}\|f\|_{L^{p_0}(\R^d)} \qquad (k \in \Z).
\end{equation}
By $|(f * \sigma_t)(x)| \le (|f| * \sigma_t)(x)$ and this null-set invariance, throughout Sections~(sec:lattices)--(sec:fractal) we assume without loss of generality that $f \ge 0$ and $g \ge 0$ are nonnegative bounded measurable functions vanishing everywhere outside a compact set $K \subset \R^d$.

### Shifted dyadic lattices and finite Carleson-to-sparse splitting

When $\frac{1}{r} + \frac{1}{s} > 1$, placing $f$ and $g$ on opposite sides of a dyadic hyperplane at distance $\delta \ll 1$ shows that any single-lattice sparse form can decay as $\delta^{1/r + 1/s - 1} \to 0$ while $\int (\M f)g \gtrsim 1$. We therefore work with the standard $3^d$ shifted dyadic lattice system $\fQ = \bigcup_{\omega \in \{0, 1, 2\}^d} \D^{(\omega)}$ of Lerner and Nazarov \cite[Theorem~3.1]{LernerNazarov2019}, where each $\D^{(\omega)}$ is a nested dyadic lattice whose generation $\D^{(\omega)}_k$ partitions $\R^d$ into half-open cubes of side length $2^{-k}$, the shifted lattice $\D := \D^{(1, \dots, 1)}$ exhausts $\R^d$ (so every compact $K \subset \R^d$ lies in a single cube $Q_0 \in \D$ with $\ell(Q_0) > \diam(K)$), and every cube $Q$ of side length $2^{-k}$ has its concentric triple $3Q$ contained in some $\widetilde{Q} \in \D^{(\omega)}_{k-3} \subset \fQ$ of side length $8\ell(Q)$ (or $3\ell(Q)$ under triple-length lattices). By finite Carleson-to-sparse splitting \cite[Lemmas~6.3 and~6.6]{LernerNazarov2019}, any finite subcollection $\cF \subset \D^{(\omega)}$ obeying $\sum_{R \in \cF,\, R \subseteq Q} |R| \le \Lambda |Q|$ for all $Q \in \cF$ ($\Lambda \ge 1$) partitions into $\max(1, \lceil \Lambda - 1 \rceil)$ subcollections in $\D^{(\omega)}$, each of which is $\frac{1}{2}$-sparse.

### Unified Orlicz/Lebesgue two-stage stopping and \texorpdfstring{$m$
{m}-sparse recursion}

Because each winning region $F_Q$ is determined by the outer stopping tree itself, a single joint $(f, g)$ stopping tree must stop on the unrestricted average $\avg{g}{3Q, \Phi_2}$ rather than $\avg{g\one_{F_Q}}{Q, \Phi_2}$; this yields only sum-sparse forms $\Sp_1$ instead of Lacey's $m$-sparse forms $\Sp_m$, and also makes the localized operator $U_Q$ depend on $g$, blocking the Slot-2 Tonelli layer-cake upgrade to $L^{s, 1}$ in Proposition~(prop:recursion)(b). Running the outer tree on $f$ alone produces pairwise disjoint winning sets $F_Q \subseteq Q$ and a $g$-independent operator $U_Q$, while collapsing the inner $g\one_{F_Q}$ tree by an Orlicz--Kolmogorov argument ($s > 1$) recovers full two-sided good-cube density control on every inner cube $S$ without distorting $\{F_Q\}$.

Fix a nonempty set $\E \subseteq (0, \infty)$, exponents $1 < r, s < \infty$ with $\frac{1}{r} + \frac{1}{s} > 1$, $\eta_1, \eta_2 \ge 0$, and $\Phi_1 := \Phi_{r, \eta_1}$, $\Phi_2 := \Phi_{s, \eta_2}$ (which reduce verbatim to $t^r$ and $t^s$ when $\eta_1 = \eta_2 = 0$). For every $p > 1$ and $\eta \ge 0$, $\Phi_{p, \eta}$ is continuous, strictly increasing, and convex on $[0, \infty)$ (with $\Phi'_{p, \eta}(1^-) = p \le p + \eta = \Phi'_{p, \eta}(1^+)$ and $\Phi''_{p, \eta}(t) > 0$ on $(1, \infty)$), and satisfies $t^p \le \Phi_{p, \eta}(t)$ and $\Phi_{p, \eta}(t/\lambda) \le \lambda^{-p}\Phi_{p, \eta}(t)$ for all $t \ge 0$ and $\lambda \ge 1$. Consequently, on any cube $Q$, $\avg{|h|}{Q, p} \le \avg{|h|}{Q, \Phi_{p, \eta}} \le \|h\|_{L^\infty(Q)}$, $|Q|^{-1}\int_Q \Phi_{p, \eta}(|h|/a)\,dx \le 1$ at $a = \avg{|h|}{Q, \Phi_{p, \eta}} > 0$, and $\avg{|h|}{Q_1, \Phi_{p, \eta}} \le (|Q_2|/|Q_1|)^{1/p}\avg{|h|}{Q_2, \Phi_{p, \eta}}$ for $Q_1 \subseteq Q_2$.

Let $\MHL$ be the uncentered Hardy--Littlewood maximal operator over cubes in $\R^d$ (obeying $|\{\MHL h > \lambda\}| \le 5^d \lambda^{-1}\|h\|_{L^1(\R^d)}$), set $C_0 := 4 \cdot 3^d \cdot 5^d$, and for $S \in \D$ and $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ define
\[
T_{S, \E}^{\cG_S} u(x) := \one_S(x)\sup_{\substack{R \in \cG_S \\ x \in R}} \sup_{t \in \E \cap (\frac{1}{2}\ell(R), \ell(R)]} A_t u(x) \qquad (\sup\emptyset := 0,\ u \ge 0).
\]

**Lemma (Ancestor-closed good-cube level-set bounds).** 
Let $S \in \D$, let $f, h \ge 0$ be bounded measurable with $\supp h \subseteq S$, let $\alpha_0, \beta_0 > 0$, and let $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ contain $S$, be closed under passing to dyadic ancestors inside $S$, and satisfy
\begin{equation}
\frac{1}{|3R|}\int_{3R} \Phi_1\Bigl(\frac{f\one_{3S}}{\alpha_0}\Bigr)\,dx \le C_0 \qquad \text{and} \qquad \frac{1}{|3R|}\int_{3R} \Phi_2\Bigl(\frac{h}{\beta_0}\Bigr)\,dx \le C_0
\end{equation}
for all $R \in \cG_S$. Define the dyadic level sets $F_i := \{x \in 3S : 2^i < f(x)\one_{3S}(x)/\alpha_0 \le 2^{i+1}\}$ ($i \ge 0$), $G_0 := \{x \in S : 0 < h(x) \le 2\beta_0\}$, and $G_j := \{x \in S : 2^j < h(x)/\beta_0 \le 2^{j+1}\}$ ($j \ge 1$), and put $\widetilde{X}_i := 2^{ri}(1 + i)^{\eta_1}|F_i|$ and $\widetilde{Y}_j := 2^{sj}(1 + j)^{\eta_2}|G_j|$ (written $X_i, Y_j$ when $\eta_1 = \eta_2 = 0$). Then $\{F_i\}_{i \ge 0}$ and $\{G_j\}_{j \ge 0}$ are pairwise disjoint, $h \le 2\beta_0\sum_{j=0}^\infty 2^j\one_{G_j}$,
\[
\sum_{i=0}^\infty \widetilde{X}_i \le (\ln 2)^{-\eta_1} 3^d C_0 |S|, \qquad \sum_{j=0}^\infty \widetilde{Y}_j \le \bigl(1 + (\ln 2)^{-\eta_2} 3^d C_0\bigr)|S|,
\]
and for every $R \in \cG_S$:

- for every $x \in R$ and every radius $u \ge \ell(R)$, $\sum_{i=0}^\infty 2^{ri}(1 + i)^{\eta_1}|F_i \cap B(x, u)| \le (\ln 2)^{-\eta_1} C_1 u^d$, where $C_1 := 6^d C_0$;

- for every $j \ge 0$, $|G_j \cap R| \le (\ln 2)^{-\eta_2} 3^d C_0\,2^{-sj}(1 + j)^{-\eta_2}|R|$.

**Proof.** 
Since $1 + n\ln 2 \ge (\ln 2)(1 + n)$ for $n \ge 0$, we have $\Phi_1(f\one_{3S}/\alpha_0) \ge (\ln 2)^{\eta_1} 2^{ri}(1 + i)^{\eta_1}$ on $F_i$ ($i \ge 0$) and $\Phi_2(h/\beta_0) \ge (\ln 2)^{\eta_2} 2^{sj}(1 + j)^{\eta_2}$ on $G_j$ ($j \ge 1$). Integrating over $3S$ (as $S \in \cG_S$) and adding $|G_0| \le |S|$ yields the $\widetilde{X}_i$ and $\widetilde{Y}_j$ bounds. For $R \in \cG_S$, $|G_0 \cap R| \le |R| \le (\ln 2)^{-\eta_2} 3^d C_0 |R|$, and for $j \ge 1$ Chebyshev's inequality on $3R$ gives~(2). Finally, for $x \in R \in \cG_S$ and $\ell(R) \le u \le \ell(S)$, the unique dyadic ancestor $R' \in \D$ with $R \subseteq R' \subseteq S$ and $u \le \ell(R') < 2u$ lies in $\cG_S$ and obeys $B(x, u) \subseteq 3R'$, yielding~(1) via $|3R'| < 6^d u^d$; when $u > \ell(S)$, the global bound $3^d C_0 \ell(S)^d \le C_1 u^d$ closes~(1).

**Proposition (Two-stage single-lattice finite $(\Phi_1, \Phi_2)_m$-sparse recursion).** 
Fix nonempty $\E \subseteq (0, \infty)$, $1 < r, s < \infty$ with $\frac{1}{r} + \frac{1}{s} > 1$, $\eta_1, \eta_2 \ge 0$, and $(\Phi_1, \Phi_2) := (\Phi_{r, \eta_1}, \Phi_{s, \eta_2})$. Set $C := 8 C_{\mathrm{loc}}(1 + \frac{s}{s - 1} 5^{d/s}) 3^{d(1 - 1/r)} 8^{d(1/r + 1/s)}(2 \cdot 8^d - 1)$.

- Suppose there exists $C_{\mathrm{loc}} < \infty$ such that under the hypotheses of Lemma~(lem:goodcube),
\begin{equation}
\int_S T_{S, \E}^{\cG_S}(f\one_{3S})(x)\,h(x)\,dx \le C_{\mathrm{loc}}\,|S|\,\alpha_0\,\beta_0.
\end{equation}
Then $\M_\E \in \Sp_m(\Phi_1, \Phi_2)$ with constant $C$. If~(eq:local-goal) holds for a fixed bounded indicator $f = \one_F$ and all $h$, then $\M_\E \in \Sp_m(\one_F, \Phi_2)$ with constant $C$.

- Set $\eta_2 = 0$ (so $\Phi_2(t) = t^s$). If~(eq:local-goal) holds whenever $h = \one_G$ is the indicator of a measurable subset $G \subseteq S$ (for all $f$, or for a fixed bounded indicator $f = \one_F$), then $\M_\E \in \Sp_m(\Phi_1, L^{s, 1})$ (respectively $\Sp_m(\one_F, L^{s, 1})$) with constant $C$.

**Proof.** 
Set $I := \int_{\R^d} (\M_\E f)(x)\,g(x)\,dx$; if $I = 0$ take $\fS = \emptyset$, so assume $I > 0$. By Section~(sec:lattices), pick $Q_0 \in \D$ with $K \subset Q_0$ and $\ell(Q_0) > \diam(K)$. Off $Z_f$ (Section~(sec:prelim)), every $x \in K \setminus Z_f$ and $t > \ell(Q_0)$ satisfy $|x - y| \le \diam(K) < t$ on $K$, so $A_t f(x) = 0$. Hence $\E_0 := \E \cap (0, \ell(Q_0)]$ is nonempty and $\alpha_{Q_0} := \avg{f}{3Q_0, \Phi_1} > 0$. Fix a countable dense subset $D = \{t_1, t_2, \dots\} \subseteq \E_0$; on $E_+ := \{x \in K \setminus Z_f : \M_\E f(x) > 0\}$, a.e.\ continuity in $t$ gives $\M_\E f(x) = \sup_{n \ge 1} A_{t_n} f(x) > 0$, so $n(x) := \min\{n \ge 1 : A_{t_n} f(x) \ge \frac{1}{2}\M_\E f(x)\}$ and $t(x) := t_{n(x)} \in (0, \ell(Q_0)]$ are measurable.

We first build the outer stopping tree $\cS_f$ on $f$ alone and extract the disjoint winning partition $\{F_Q\}$. For $Q \in \D$ with $f_Q := f\one_{3Q}$ and $\alpha_Q := \avg{f}{3Q, \Phi_1} > 0$, let $\cP_f(Q)$ be the maximal proper subcubes $P \subsetneq Q$ ($P \in \D$) satisfying $|3P|^{-1}\int_{3P} \Phi_1(f_Q/\alpha_Q) > C_0$ (else $\cP_f(Q) := \emptyset$). By the weak-$(1, 1)$ bound for $\MHL$, $\sum_{P \in \cP_f(Q)} |P| \le \frac{5^d}{C_0}\int_{3Q}\Phi_1(f_Q/\alpha_Q) \le \frac{1}{4}|Q|$. Set $\cS_f^{(0)} := \{Q_0\}$, $\cS_f^{(n+1)} := \bigcup_{Q \in \cS_f^{(n)}} \cP_f(Q)$, and $\cS_f := \bigcup_{n=0}^\infty \cS_f^{(n)}$.

For each $x \in E_+$, the cubes in $\cS_f$ containing $x$ of side length at least $t(x) > 0$ form a finite chain containing $Q_0$ and hence admit a unique minimal cube $Q(x) \in \cS_f$. The sets $F_Q := \{x \in E_+ \cap Q : Q(x) = Q\}$ ($Q \in \cS_f$) are measurable, pairwise disjoint, and satisfy $F_Q \subseteq Q$. For $x \in F_Q$, the unique $R_x \subseteq Q$ containing $x$ with $\frac{1}{2}\ell(R_x) < t(x) \le \ell(R_x)$ lies in $\cG_Q^{(f)} := \{R \in \D : R \subseteq Q,\ R \not\subseteq P\text{ for all }P \in \cP_f(Q)\}$, and $t(x) \le \ell(Q)$ implies $x - t(x)\omega \in 3Q$ for all $\omega \in \mathbb{S}^{d-1}$. Hence $A_{t(x)} f(x) = A_{t(x)} f_Q(x) \le U_Q(x) := T_{Q, \E}^{\cG_Q^{(f)}} f_Q(x)$, giving
\begin{equation}
I = \int_{E_+} (\M_\E f)(x)\,g(x)\,dx \le 2 \sum_{Q \in \cS_f} \int_Q U_Q(x)\,\bigl(g(x)\one_{F_Q}(x)\bigr)\,dx.
\end{equation}

We next run an inner stopping tree $\cS_h(Q)$ on a fixed $Q \in \cS_f$ ($\alpha_Q > 0$) and bounded measurable $h \ge 0$ with $\supp h \subseteq Q$ and $\tilde{\beta}_Q := \avg{h}{Q, \Phi_2} > 0$. Root $\cS_h(Q)$ at $Q$: for $S \in \cS_h(Q)$ with $\beta_S := \avg{h}{3S, \Phi_2} > 0$, let $\cP_h(S)$ be the maximal proper subcubes $P \subsetneq S$ with $|3P|^{-1}\int_{3P}\Phi_2(h\one_{3S}/\beta_S) > C_0$, so $\sum_{P \in \cP_h(S)} |P| \le \frac{1}{4}|S|$. Put $\cG_Q^{(f)}(S) := \{R \in \cG_Q^{(f)} : R \subseteq S\}$ and $\cG_S := \{R \in \cG_Q^{(f)}(S) : R \not\subseteq P\text{ for all }P \in \cP_h(S)\}$.

Any $R \in \cG_Q^{(f)}(S)$ containing $x \in S$ either lies in $\cG_S$ (where $t \le \ell(R) \le \ell(S)$ gives $A_t f_Q(x) = A_t(f\one_{3S})(x)$) or lies inside some $P \in \cP_h(S)$. Iterating $m \to \infty$ times (with remainder at most $2^{-m}|Q|\|f\|_{L^\infty}\|h\|_{L^\infty} \to 0$) yields
\[
\int_Q U_Q\,h\,dx \le \sum_{S \in \cS_h(Q)} \int_S T_{S, \E}^{\cG_S}(f\one_{3S})\,h_S\,dx, \qquad h_S := h\one_S.
\]
Each active term ($S \in \cG_Q^{(f)}$ and $\int_S h > 0$) has $S \in \cG_S$, $\cG_S$ ancestor-closed inside $S$, and satisfies~(eq:good-bounds) for $(f\one_{3S}, h_S)$ with $\alpha_0 = \alpha_Q$ and $\beta_0 = \beta_S$ (and under~(b) with $h = \one_G$, $h_S = \one_{G \cap S}$ remains an indicator supported in $S$).

Applying~(eq:local-goal) to each active $S$, put $H := \Phi_2(h/\tilde{\beta}_Q)$ ($\supp H \subseteq Q$, $\int_Q H \le |Q|$), $E'_S := S \setminus \bigcup_{P \in \cP_h(S)} P \subseteq Q$ ($|E'_S| \ge \frac{3}{4}|S|$, pairwise disjoint), and $\lambda_S := \max(1, |3S|^{-1}\int_{3S} H)^{1/s} \ge 1$. Since
\[
\frac{1}{|3S|}\int_{3S}\Phi_2\Bigl(\frac{h}{\tilde{\beta}_Q\lambda_S}\Bigr)\,dx \le \lambda_S^{-s}\frac{1}{|3S|}\int_{3S} H\,dx \le 1,
\]
we have $\beta_S \le \tilde{\beta}_Q \lambda_S \le \tilde{\beta}_Q(1 + (\MHL H(x))^{1/s})$ on $E'_S$. Layer-cake integration of $|\{x \in Q : \MHL H(x) > t^s\}| \le \min(|Q|, 5^d|Q|/t^s)$ split at $t = 5^{d/s}$ collapses the inner tree:
\begin{equation}
\int_Q U_Q(x)\,h(x)\,dx \le 2 C_{\mathrm{loc}}\,\alpha_Q\,\tilde{\beta}_Q\int_Q\bigl(1 + (\MHL H)^{\frac{1}{s}}\bigr)\,dx \le 2\Bigl(1 + \frac{s}{s - 1}5^{\frac{d}{s}}\Bigr)C_{\mathrm{loc}}\,|Q|\,\alpha_Q\,\avg{h}{Q, \Phi_2}.
\end{equation}
Under~(a), apply~(eq:inner-collapse) directly to $h = g\one_{F_Q}$ ($Y := \Phi_2$). Under~(b) ($\Phi_2(t) = t^s$), $U_Q$ is independent of $G$, so~(eq:inner-collapse) holds for $h = \one_G$ across all measurable $G \subseteq Q$. Integrating $G_t := \{x \in Q : g(x)\one_{F_Q}(x) > t\}$ over $t \in (0, \infty)$ by Tonelli's theorem upgrades~(eq:inner-collapse) to $Y := L^{s, 1}$.

Finally, we pass to a finite single-lattice sparse collection preserving disjointness of $\{F_S\}$. Since $\sum_{Q \in \cS_f} |Q| \le 2|Q_0|$ and $\avg{u}{Q, Z} \le \|u\|_{L^\infty}$ for $Z \in \{\Phi_1, Y\}$, choose a finite subset $\cS_{\mathrm{fin}} \subset \cS_f$ capturing at least half of the right-hand side of~(eq:outer-split). For each $Q \in \cS_{\mathrm{fin}}$, set $E_Q := Q \setminus \bigcup_{P \in \cP_f(Q)} P$ ($|E_Q| \ge \frac{1}{2}|Q|$, pairwise disjoint) and select by Section~(sec:lattices) an index $\omega(Q) \in \{0, 1, 2\}^d$ and $\widetilde{Q}(Q) \in \D^{(\omega(Q))}$ with $3Q \subseteq \widetilde{Q}(Q)$ and $|\widetilde{Q}(Q)| = 8^d|Q|$.

For each $\omega$ and $S \in \cF^{(\omega)} := \{\widetilde{Q}(Q) : Q \in \cS_{\mathrm{fin}},\, \omega(Q) = \omega\}$, the fiber $\mathcal{C}(\omega, S) := \{Q \in \cS_{\mathrm{fin}} : \omega(Q) = \omega,\, \widetilde{Q}(Q) = S\}$ has cardinality at most $8^d$, and the unions $\widetilde{F}_{\omega, S} := \bigcup_{Q \in \mathcal{C}(\omega, S)} F_Q \subseteq S$ are pairwise disjoint across $S \in \cF^{(\omega)}$. Since $\avg{f}{3Q, \Phi_1} \le (\frac{8}{3})^{d/r}\avg{f}{S, \Phi_1}$ and $\avg{g\one_{F_Q}}{Q, Y} \le 8^{d/s}\avg{g\one_{\widetilde{F}_{\omega, S}}}{S, Y}$, summing over $Q \in \mathcal{C}(\omega, S)$ cancels $8^{-d} = |Q|/|S|$.

Picking one representative $Q_*(S) \in \mathcal{C}(\omega, S)$ per $S \in \cF^{(\omega)}$ gives $\sum_{S \in \cF^{(\omega)},\, S \subseteq S_0} |S| \le 2 \cdot 8^d |S_0|$. Applying Carleson-to-sparse splitting (Section~(sec:lattices)) with $M = 2 \cdot 8^d - 1$ buckets and picking the maximizing pair $(\omega_*, i_*)$ over the $3^d M$ buckets yields $\fS := \cF_{i_*}^{(\omega_*)} \subset \D^{(\omega_*)}$ and pairwise disjoint sets $F_S := \widetilde{F}_{\omega_*, S} \subseteq S$ with constant $C$.

## The Two-Sided Off-Diagonal Local Density Estimate

We adopt the Fourier conventions $\widehat{h}(\xi) := \int_{\R^d} h(x)e^{-ix\cdot\xi}\,dx$ and
\[
\mathcal{F}^{-1}[m](x) := (2\pi)^{-d}\int_{\R^d} m(\xi)e^{ix\cdot\xi}\,d\xi.
\]
Fix a radial function $\Phi_0 \in C_c^\infty(\R^d)$ with $0 \le \Phi_0 \le 1$, $\Phi_0(\xi) = 1$ for $|\xi| \le \frac{5}{4}$, and $\supp\Phi_0 \subseteq \{|\xi| \le \frac{7}{4}\}$. Set $\psi(\xi) := \Phi_0(\xi/2) - \Phi_0(\xi)$, supported in $\{\frac{5}{4} \le |\xi| \le \frac{7}{2}\}$, and $\widetilde{\psi}(\xi) := \psi(2\xi) + \psi(\xi) + \psi(\xi/2)$, which equals $1$ on $\supp\psi$. Define $S_L h := \mathcal{F}^{-1}[\Phi_0(2^{-L}\cdot)\widehat{h}]$, $\cP_\ell h := \mathcal{F}^{-1}[\psi(2^{-\ell}\cdot)\widehat{h}]$, and $\widetilde{\cP}_\ell := \cP_{\ell-1} + \cP_\ell + \cP_{\ell+1}$, so $\cP_\ell = \cP_\ell\widetilde{\cP}_\ell$. By the Mikhlin--H\"ormander Littlewood--Paley theorem, for every $1 < p < \infty$,
\begin{equation}
\Bigl\|\Bigl(\sum_{\ell \in \Z} |\cP_\ell h|^2\Bigr)^{1/2}\Bigr\|_{L^p(\R^d)} \lesssim_{d, p} \|h\|_{L^p(\R^d)}.
\end{equation}

The heart of our method is lifting an off-diagonal single-scale $L^p \to L^q$ wave estimate ($2 \le p \le q < \infty$) across all good scales without losing $\varepsilon$. Because $\ell^p \subsetneq \ell^q$ when $p < q$, one cannot bound the $\ell^p$ sum of cube-level $L^q(R)$ norms directly by a global $L^q(\R^d)$ norm; instead, we localize $v_{k, m'} := \widetilde{\cP}_{k+m'}\one_F$ spatially to shifted cubes $R + 2^{-k}n$ *inside* the frequency projection $\cP_{k+m'}$, preserving annulus support while gaining rapid Schwartz decay for $|n|_\infty \ge 3$, and then let the good-cube $G$-density $|G^{(k)} \cap R| \le \delta_G 2^{-kd}$ cancel the rescaling factor $2^{\pm kd(1/p - 1/q)}$ identically.

**Proposition (Two-sided off-diagonal local density estimate).** 
For nonempty $\E \subseteq (0, \infty)$, let $2 \le p \le q < \infty$ and $\beta > 0$. Suppose there exists $A_{p, q, \beta} < \infty$ such that for every integer $m \ge 1$ and every $h \in L^p(\R^d)$,
\begin{equation}
\sup_{R > 0} \Bigl\|\sup_{t \in \E_R} |A_t \cP_m h|\Bigr\|_{L^q(\R^d)} \le A_{p, q, \beta}\,2^{-m\beta}\,\|h\|_{L^p(\R^d)}.
\end{equation}
Let $S \in \D$, let $\cG_S \subseteq \{R \in \D : R \subseteq S\}$ contain $S$, and let $F \subseteq 3S$ and $G \subseteq S$ be measurable sets satisfying, for some $\delta_F, \delta_G > 0$ and every $R \in \cG_S$,
\begin{equation}
|F \cap B(x, u)| \le \delta_F\,u^d \quad (x \in R,\ u \ge \ell(R)) \qquad \text{and} \qquad |G \cap R| \le \delta_G\,|R|.
\end{equation}
Then for every real number $N \ge 1$,
\begin{equation}
\int_G T_{S, \E}^{\cG_S} \one_F(x)\,dx \le C(d, p, \beta, A_{p, q, \beta})\Bigl(N\,\delta_F\,|G| + N^{-\beta}\,\delta_G^{\frac{1}{p} - \frac{1}{q}}\,|F|^{\frac{1}{p}}\,|G|^{1 - \frac{1}{p}}\Bigr).
\end{equation}

**Proof.** 
We first rescale $S = x_S + [0, L)^d$ ($L = \ell(S)$) to the unit cube $Q_0 := [0, 1)^d$ via $\Phi_S(u) := x_S + L u$ and $\widetilde{\E} := L^{-1}\E$. By dilation invariance $(A_{L\tilde{t}}\one_F)(x_S + L u) = (A_{\tilde{t}}\one_{\Phi_S^{-1}(F)})(u)$, the sets $\widetilde{F} := \Phi_S^{-1}(F) \subseteq 3Q_0$ and $\widetilde{G} := \Phi_S^{-1}(G) \subseteq Q_0$ satisfy~(eq:density-hyp) with identical $\delta_F, \delta_G$ relative to $\widetilde{\cG} := \{\Phi_S^{-1}(R) : R \in \cG_S\}$ inside $\mathcal{D}_k(Q_0) := \{2^{-k}([0, 1)^d + m) : m \in \{0, \dots, 2^k - 1\}^d\}$, while $2^k(\widetilde{\E} \cap (2^{-k-1}, 2^{-k}]) = \E_{2^{-k}L}$. Thus we assume $S = Q_0 = [0, 1)^d$.

Next, partition $G$ measurably by its winning good scale. Off $Z_{\one_F}$ (Section~(sec:prelim)), set $M_{k, \E} h(x) := \sup_{t \in \E \cap (2^{-k-1}, 2^{-k}]} |A_t h(x)|$, so $M_{k, \E} h \le M_k h$. For $x \in G \setminus Z_{\one_F}$, let $\cG(x)$ consist of all $k \in \Z_{\ge 0}$ whose containing cube $R \in \mathcal{D}_k(Q_0)$ belongs to $\cG_{Q_0}$ (so $0 \in \cG(x)$). On $G_+ := \{x \in G \setminus Z_{\one_F} : T_{Q_0, \E}^{\cG_{Q_0}} \one_F(x) > 0\}$, define
\[
k(x) := \min\bigl\{k \in \cG(x) : M_{k, \E}\one_F(x) \ge \tfrac{1}{2}T_{Q_0, \E}^{\cG_{Q_0}}\one_F(x)\bigr\}
\]
and $G^{(k)} := \{x \in G_+ : k(x) = k\}$. The sets $\{G^{(k)}\}_{k \ge 0}$ are pairwise disjoint measurable subsets of $G$, every $R \in \mathcal{D}_k(Q_0)$ with $|G^{(k)} \cap R| > 0$ belongs to $\cG_{Q_0}$, and
\begin{equation}
\int_G T_{Q_0, \E}^{\cG_{Q_0}} \one_F(x)\,dx \le 2 \sum_{k=0}^\infty \int_{G^{(k)}} M_{k, \E}\one_F(x)\,dx.
\end{equation}

Set $m_0 := \lfloor \log_2 N \rfloor + 1 \ge 1$ and $N_0 := 2^{m_0} \in (N, 2N]$. Since $S_{k+m_0+M}\one_F \to \one_F$ in $L^{p_0}(\R^d)$ as $M \to \infty$,~(eq:single-scale-lp0) and passing to a subsequence yield, for almost every $x \in G^{(k)}$,
\begin{equation}
M_{k, \E}\one_F(x) \le M_k(S_{k+m_0}\one_F)(x) + \sum_{m' = m_0}^\infty M_{k, \E}(\cP_{k+m'}\one_F)(x).
\end{equation}

We bound the low-pass piece pointwise using $F$-density. Fix $k \ge 0$, $R \in \mathcal{D}_k(Q_0) \cap \cG_{Q_0}$, $x \in G^{(k)} \cap R$, and $t \in (2^{-k-1}, 2^{-k}]$, and write $L_0 := k + m_0$ ($2^{L_0} = 2^k N_0$) and $\varphi_0 := \mathcal{F}^{-1}[\Phi_0] \in \mathcal{S}(\R^d)$. Then $(A_t S_{L_0}\one_F)(x) = \int_F K_{t, L_0}(x - y)\,dy$, where $K_{t, L_0}(z) := \int_{\mathbb{S}^{d-1}} 2^{L_0 d}\varphi_0(2^{L_0}(z - t\omega))\,d\sigma(\omega)$.

Rescaling $z = 2^{-k}\tilde{z}$ and $t = 2^{-k}\tilde{t}$ ($\tilde{t} \in (\frac{1}{2}, 1]$) with $|\varphi_0(w)| \lesssim_d (1 + |w|)^{-2d}$, we distinguish two regimes. When $|\tilde{z}| \notin (\frac{1}{4}, 4]$, $|\tilde{z} - \tilde{t}\omega| \ge \frac{1}{5}(1 + |\tilde{z}|)$ gives $|K_{t, L_0}(z)| \lesssim_d 2^{kd} N_0(1 + |\tilde{z}|)^{-2d}$. When $\frac{1}{4} < |\tilde{z}| \le 4$, the angle $\theta \in [0, \pi]$ between $\omega$ and $\tilde{z}/|\tilde{z}|$ satisfies $|\tilde{z} - \tilde{t}\omega|^2 \ge \frac{1}{2\pi^2}\theta^2$, so polar integration on $\mathbb{S}^{d-1}$ gives $|K_{t, L_0}(z)| \lesssim_d 2^{kd} N_0^d \int_0^\pi (1 + c_0 N_0\theta)^{-2d}\theta^{d-2}\,d\theta \lesssim_d 2^{kd} N_0$.

Consequently, $|K_{t, L_0}(z)| \lesssim_d 2^{kd} N_0(1 + 2^k|z|)^{-2d}$ uniformly in $t \in (2^{-k-1}, 2^{-k}]$. Summing $|F \cap B(x, 2^{\ell+1}2^{-k})| \le \delta_F(2^{\ell+1}2^{-k})^d$ over $\ell \ge 0$ gives $M_k(S_{k+m_0}\one_F)(x) \lesssim_d N_0\delta_F \lesssim_d N\delta_F$ on $G^{(k)}$, and hence
\begin{equation}
\sum_{k=0}^\infty \int_{G^{(k)}} M_k(S_{k+m_0}\one_F)(x)\,dx \lesssim_d N\,\delta_F \sum_{k=0}^\infty |G^{(k)}| \le N\,\delta_F\,|G|.
\end{equation}

We now sum the high-pass terms via inner spatial shift splitting, $G$-density cancellation, and Littlewood--Paley. Fix $m' \ge m_0 \ge 1$. Rescaling $x \mapsto 2^{-k}x$ in~(eq:single-scale-gen) at $R_k = 2^{-k}$ gives, for all $k \ge 0$ and $v \in L^p(\R^d)$,
\begin{equation}
2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_{k, \E}(\cP_{k+m'} v)\|_{L^q(\R^d)} \le A_{p, q, \beta}\,2^{-m'\beta}\,\|v\|_{L^p(\R^d)}.
\end{equation}
Set $v_{k, m'} := \widetilde{\cP}_{k+m'}\one_F \in L^p(\R^d)$, so $\cP_{k+m'}\one_F = \cP_{k+m'} v_{k, m'}$. For each $R \in \mathcal{D}_k(Q_0)$ and $n \in \Z^d$, define $v_{k, m'}^{(R, n)} := \one_{R + 2^{-k}n} v_{k, m'}$. Since $\sum_{|n|_\infty \le L'} v_{k, m'}^{(R, n)} \to v_{k, m'}$ in $L^p(\R^d)$ as $L' \to \infty$, convolving with $\mathcal{F}^{-1}[\psi(2^{-(k+m')}\cdot)] \in \mathcal{S}(\R^d) \subset L^{p'}(\R^d)$ gives uniform convergence on $\R^d$ by H\"older's inequality, whence $M_{k, \E}(\cP_{k+m'}\one_F)(x) \le \sum_{n \in \Z^d} M_{k, \E}(\cP_{k+m'} v_{k, m'}^{(R, n)})(x)$ everywhere. For near shifts ($|n|_\infty \le 2$),~(eq:rescaled-gen) gives
\[
2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_{k, \E}(\cP_{k+m'} v_{k, m'}^{(R, n)})\|_{L^q(R)} \le A_{p, q, \beta}\,2^{-m'\beta}\,\|v_{k, m'}\|_{L^p(R + 2^{-k}n)}.
\]
For far shifts ($|n|_\infty \ge 3$), every $x \in R$, $t \in (2^{-k-1}, 2^{-k}]$, $\omega \in \mathbb{S}^{d-1}$, and $z \in R + 2^{-k}n$ satisfy $|(x - t\omega) - z| \ge \frac{1}{3}2^{-k}|n|_\infty$. Setting $M_* := d + \lceil \beta \rceil + 1$ and $\check{\psi} := \mathcal{F}^{-1}[\psi] \in \mathcal{S}(\R^d)$, the decay $|\check{\psi}(w)| \lesssim_{d, \beta} |w|^{-M_*}$ and H\"older's inequality on $R + 2^{-k}n$ yield
\[
\bigl|(\cP_{k+m'} v_{k, m'}^{(R, n)})(x - t\omega)\bigr| \lesssim_{d, \beta} 2^{kd/p}\,2^{-m'\beta}\,|n|_\infty^{-M_*}\,\|v_{k, m'}\|_{L^p(R + 2^{-k}n)},
\]
which after taking $L^q(R)$ gives the same bound with weight $w(n) := C_{d, \beta}|n|_\infty^{-M_*}$ (taking $w(n) := A_{p, q, \beta}$ for $|n|_\infty \le 2$, so $W := \sum_{n \in \Z^d} w(n) \lesssim_{d, \beta} A_{p, q, \beta} + 1$). Applying Minkowski's inequality in $L^q(R)$ and then in $\ell^p(\mathcal{D}_k(Q_0))$ and using disjointness of $\{R + 2^{-k}n : R \in \mathcal{D}_k(Q_0)\}$ yields (and identically over all $R \in \mathcal{D}_k(\R^d)$ for any $h \in L^p(\R^d)$ with $v_{k, m'} := \widetilde{\cP}_{k+m'} h$)
\begin{equation}
\Bigl(\sum_{R \in \mathcal{D}_k(Q_0)} \Bigl[2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_{k, \E}(\cP_{k+m'}\one_F)\|_{L^q(R)}\Bigr]^p\Bigr)^{\frac{1}{p}} \le W\,2^{-m'\beta}\,\|v_{k, m'}\|_{L^p(\R^d)}.
\end{equation}

For each $k \ge 0$ and $R \in \mathcal{D}_k(Q_0)$ with $|G^{(k)} \cap R| > 0$ (hence $R \in \cG_{Q_0}$), H\"older's inequality $(q, q')$ and $|G^{(k)} \cap R| \le \delta_G 2^{-kd}$ cancel the rescaling power $2^{\pm kd(1/p - 1/q)}$:
\[
\int_{G^{(k)} \cap R} M_{k, \E}(\cP_{k+m'}\one_F)(x)\,dx \le \delta_G^{\frac{1}{p} - \frac{1}{q}}\Bigl[2^{-kd(\frac{1}{p} - \frac{1}{q})}\|M_{k, \E}(\cP_{k+m'}\one_F)\|_{L^q(R)}\Bigr]|G^{(k)} \cap R|^{1 - \frac{1}{p}}.
\]
Summing over $(k, R)$ via H\"older $(p, p')$, inserting~(eq:cube-lp-lq), and applying $\ell^2 \hookrightarrow \ell^p$ ($p \ge 2$) together with~(eq:LP) yields $\sum_{k=0}^\infty \int_{G^{(k)}} M_{k, \E}(\cP_{k+m'}\one_F) \lesssim_{d, p, \beta, A} 2^{-m'\beta}\delta_G^{1/p - 1/q}|F|^{1/p}|G|^{1 - 1/p}$. Summing geometrically over $m' \ge m_0$ ($2^{m_0} > N$) and combining with~(eq:win-scale), (eq:lp-split), and~(eq:low-pass) proves~(eq:density-est).

## Single-Scale \texorpdfstring{$\varepsilon = 0$
{eps=0} Frequency-Localized Generators}

We next supply the $\varepsilon = 0$ single-scale wave estimates required by Proposition~(prop:density) for $\E = (0, \infty)$. For $d \ge 3$, Plancherel ($\beta = \frac{d-2}{2} > 0$) and wave Strichartz directly furnish two fixed generators landing at $P_3$ and $P_4$. In $d = 2$, however, the Plancherel decay exponent $\beta = \frac{d-2}{2}$ vanishes (violating the $\beta > 0$ requirement of Proposition~(prop:density)), so we instead interpolate between Plancherel and S.~Lee's $(\frac{8}{3}, \frac{24}{5})$ bound to produce a one-parameter family $(p_\theta, q_\theta, \beta_\theta)$ with $\beta_\theta > 0$ sweeping along $(P_4 P_3)$ toward $P_3$.

**Lemma (Single-scale $\varepsilon = 0$ decay generators).** 
For all integers $m \ge 1$ and all $h \in L^p(\R^d)$:

- (Plancherel, $d \ge 2$) At $p = q = 2$, $\|M_0 \cP_m h\|_{L^2(\R^d)} \lesssim_d 2^{-m\frac{d - 2}{2}}\|h\|_{L^2(\R^d)}$.

- (Wave Strichartz, $d \ge 3$) For $p = 2$, $q_c := \frac{2(d + 1)}{d - 1} > 2$, and $\beta_c := \frac{d}{q_c} - \frac{1}{2} = \frac{d^2 - 2d - 1}{2(d + 1)} > 0$, $\|M_0 \cP_m h\|_{L^{q_c}(\R^d)} \lesssim_d 2^{-m\beta_c}\|h\|_{L^2(\R^d)}$.

- (Planar bilinear-cone family, $d = 2$) For $\theta \in (0, 1]$, set $\frac{1}{p_\theta} := \frac{4 - \theta}{8}$, $\frac{1}{q_\theta} := \frac{12 - 7\theta}{24}$, and $\beta_\theta := \frac{\theta}{24} > 0$, so $2 < p_\theta < q_\theta \le \frac{24}{5}$ and $p_\theta \le \frac{8}{3}$. Then $\|M_0 \cP_m h\|_{L^{q_\theta}(\R^2)} \lesssim_\theta 2^{-m\beta_\theta}\|h\|_{L^{p_\theta}(\R^2)}$.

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
\begin{equation}
(A_t \cP_m h)(x) = 2^{-m\frac{d - 1}{2}} \sum_{\pm} \int_{\R} \widehat{b_{m, \pm}}(\tau)\,t^{i\tau}\,\bigl(e^{\pm i t\sqrt{-\Delta}} h_{m, \tau}\bigr)(x)\,\frac{d\tau}{2\pi},
\end{equation}
where $h_{m, \tau} := \mathcal{F}^{-1}[(2^{-m}|\cdot|)^{i\tau}\widetilde{\psi}(2^{-m}\cdot)\widehat{\cP_m h}]$ obeys $\|h_{m, \tau}\|_{L^p} \lesssim_d (1 + |\tau|)^{2d}\|h\|_{L^p}$ for all $1 \le p \le \infty$. By Minkowski's integral inequality, each bound reduces to estimating
\[
2^{-m\frac{d - 1}{2}}\Bigl\|\sup_{1/2 < t \le 1} \bigl|e^{\pm it\sqrt{-\Delta}} g\bigr|\Bigr\|_{L^q(\R^d)}
\]
for $g \in \mathcal{S}(\R^d)$ with $\supp\widehat{g} \subseteq \{\frac{5}{4}2^m \le |\xi| \le \frac{7}{2}2^m\}$.

For $q \ge 2$ and $F(x, t) := (e^{\pm it\sqrt{-\Delta}} g)(x)$, we have $\partial_t F(x, t) = \pm i 2^m(e^{\pm it\sqrt{-\Delta}} \tilde{g})(x)$ with $\|\tilde{g}\|_{L^p} \lesssim_d \|g\|_{L^p}$. Averaging $|F(x, t)|^q \le |F(x, t_0)|^q + q\int_{1/2}^1 |F(x, s)|^{q-1}|\partial_s F(x, s)|\,ds$ over $t_0 \in [\frac{1}{2}, 1]$, taking the supremum over $t \in (\frac{1}{2}, 1]$, integrating in $x$, and applying H\"older's inequality gives
\begin{equation}
\Bigl\|\sup_{1/2 < t \le 1} |F(\cdot, t)|\Bigr\|_{L^q(\R^d)}^q \le 2\,\|F\|_{L^q(\R^d \times [1/2, 1])}^q + q\,\|F\|_{L^q(\R^d \times [1/2, 1])}^{q - 1}\,\|\partial_t F\|_{L^q(\R^d \times [1/2, 1])}.
\end{equation}
Thus a spacetime estimate $\|e^{\pm it\sqrt{-\Delta}} u\|_{L^q(\R^d \times [1/2, 1])} \le C 2^{m\sigma}\|u\|_{L^p}$ yields decay exponent $\beta = \frac{d - 1}{2} - \sigma - \frac{1}{q}$.

In~(i), Plancherel gives $\sigma = 0$ at $p = q = 2$, so $\beta = \frac{d - 2}{2}$. In~(ii), for $d \ge 3$ and $q_c = \frac{2(d+1)}{d-1}$, wave Strichartz \cite[Theorem~1]{Strichartz1977} (see also \cite[Corollary~1.3]{KeelTao1998}) gives $\sigma = \frac{1}{2}$ at $p = 2$, yielding $\beta = \frac{d}{q_c} - \frac{1}{2} = \beta_c > 0$.

In~(iii), for $d = 2$ and any $q \in (\frac{14}{3}, 5)$ with $\frac{1}{p} = 1 - \frac{3}{q}$ (in particular $(p_1, q_1) = (\frac{8}{3}, \frac{24}{5})$), S.~Lee \cite[eq.~(1.4)]{Lee2003} (cf.\ \cite[Proposition~2.1]{LRZZ2025} at $d = 2, \alpha = 1$, integrated over shifted $2^{-m}$-separated lattices and rescaled by $2$) gives $\sigma = \frac{1}{2} + \frac{1}{p} - \frac{3}{q}$, hence $\beta = \frac{2}{q} - \frac{1}{p} = \frac{5}{q} - 1 > 0$ (giving $\beta_1 = \frac{1}{24}$ at $\theta = 1$). Linearizing $M_0\cP_m$ over finite subsets $E' \subset (\frac{1}{2}, 1]$, interpolating between $\theta = 0$ from~(i) and $\theta = 1$ via Riesz--Thorin, and letting $E' \uparrow (\frac{1}{2}, 1] \cap \Q$ establishes~(iii) on $\mathcal{S}(\R^2)$.

Finally, for general $h \in L^p(\R^d)$, approximating by $h_n \in \mathcal{S}(\R^d)$ gives $\|A_t\cP_m(h_n - h)\|_{L^\infty} \lesssim_{d, p, m} \|h_n - h\|_{L^p} \to 0$ uniformly in $(x, t)$, so Fatou's lemma extends~(i)--(iii) to $L^p(\R^d)$.

## Proof of Theorem~(thm:main
: Affine Collinearity and Cone Summation)

Let $d \ge 2$ and $(\frac{1}{r}, \frac{1}{s}) \in (P_1 P_4) \cup (P_4 P_3)$. By Proposition~(prop:recursion)(a) ($\E = (0, \infty)$, $\eta_1 = \eta_2 = 0$), it suffices to fix $S \in \D$, bounded measurable $f, h \ge 0$ with $\supp h \subseteq S$, $\alpha_0, \beta_0 > 0$, and $\cG_S$ obeying Lemma~(lem:goodcube), and show $\int_S T_{S, (0, \infty)}^{\cG_S}(f\one_{3S}) h \lesssim_{d, r, s} \alpha_0\beta_0|S|$.

Write $f_S := f\one_{3S}$ and $T_S := T_{S, (0, \infty)}^{\cG_S}$, and split $f_S$ at height $\alpha_0$ without invoking global $L^r$ boundedness of $\M$. On $\{f_S \le \alpha_0\}$, $T_S(f_S\one_{\{f_S \le \alpha_0\}}) \le \alpha_0$ pointwise, so H\"older's inequality and $t^s \le \Phi_{s, \eta_2}(t)$ give $\int_S T_S(f_S\one_{\{f_S \le \alpha_0\}}) h \le \alpha_0|S|^{1 - 1/s}\|h\|_{L^s(3S)} \le (3^d C_0)^{1/s}\alpha_0\beta_0|S|$. On $\{f_S > \alpha_0\}$, boundedness of $f, h$ leaves only finitely many level sets $F_i, G_j$ of Lemma~(lem:goodcube) nonempty (with $G_0 = \{x \in S : 0 < h(x) \le 2\beta_0\}$), so subadditivity yields
\[
\int_S T_S(f_S\one_{\{f_S > \alpha_0\}})\,h\,dx \le 4\alpha_0\beta_0 \sum_{i=0}^\infty \sum_{j=0}^\infty 2^{i+j} \int_{G_j} T_S \one_{F_i}(x)\,dx.
\]
Setting $X_i := 2^{ri}|F_i|$ and $Y_j := 2^{sj}|G_j|$, Lemma~(lem:goodcube) gives $\sum_{i \ge 0} X_i \le 3^d C_0|S|$ and $\sum_{j \ge 0} Y_j \le (1 + 3^d C_0)|S|$, reducing~(eq:local-goal) to proving
\begin{equation}
\sum_{i=0}^\infty \sum_{j=0}^\infty 2^{i+j} \int_{G_j} T_{S, \E}^{\cG_S} \one_{F_i}(x)\,dx \lesssim_{d, r, s} |S|
\end{equation}
for $\E = (0, \infty)$ (we record~(eq:level-sum) for general nonempty $\E \subseteq (0, \infty)$ for reuse in Section~(sec:fractal)).

Now let $(p, q, \beta_*)$ be any generator satisfying $2 \le p \le q < \infty$, $\beta_* > 0$, and~(eq:single-scale-gen). Apply Proposition~(prop:density) to $F = F_i$ and $G = G_j$ ($\delta_F = C_1 2^{-ri}$ and $\delta_G = 3^d C_0 2^{-sj}$ by Lemma~(lem:goodcube)) at the optimizing scale $N := 2^{\alpha_i i + \alpha_j j} \ge 1$ ($i, j \ge 0$), where $\alpha_i := \frac{r(1 - 1/p)}{1 + \beta_*} > 0$ and $\alpha_j := \frac{s/q}{1 + \beta_*} > 0$. Substituting $|F_i| = 2^{-ri} X_i$, $|G_j| = 2^{-sj} Y_j$, and Young's inequality $X_i^{1/p} Y_j^{1 - 1/p} \le X_i + Y_j$ into~(eq:density-est) produces the master level-set bound
\begin{equation}
2^{i+j}\int_{G_j} T_{S, \E}^{\cG_S} \one_{F_i}(x)\,dx \lesssim_{d, p, \beta_*, A} 2^{\kappa_i(W)\,i + \kappa_j(W)\,j}\bigl(X_i + Y_j\bigr) \qquad (i, j \in \Z_{\ge 0}),
\end{equation}
where $\kappa_i(W) := 1 - r w_1$ and $\kappa_j(W) := 1 - s w_2$ depend on $(p, q, \beta_*)$ solely through its critical vertex
\begin{equation}
W = (w_1, w_2) = W(p, q, \beta_*) := \Bigl(\frac{\beta_* + \frac{1}{p}}{1 + \beta_*},\, \frac{q(1 + \beta_*) - 1}{q(1 + \beta_*)}\Bigr).
\end{equation}
Notice that $W = P_1 = (0, 1)$ satisfies~(eq:master-level) trivially with constant $1$, since $T_{S, \E}^{\cG_S}\one_{F_i} \le 1$ implies $2^{i+j}\int_{G_j} T_{S, \E}^{\cG_S}\one_{F_i} \le 2^{i + (1-s)j} Y_j$. Moreover, for $\E = (0, \infty)$, the vertex mapping~(eq:vertex-map) shows that $W = P_4$ satisfies~(eq:master-level) in every dimension $d \ge 2$ via Lemma~(lem:generators)(ii) ($d \ge 3$) and Lemma~(lem:generators)(iii) at $\theta = 1$ ($d = 2$).

The geometric reason open boundary edges sum without logarithmic loss---whereas vertices diverge---is affine collinearity of the exponent linear form $\kappa_i(W)i + \kappa_j(W)j$.

**Lemma (Affine collinearity and cone summation).** 
Let $a, b \in \R$ with $b > 0$, set $P(u) := (u, a - bu)$, let $(\frac{1}{r}, \frac{1}{s}) = P(u)$ with $r, s > 0$, and put $m := bs/r > 0$.

- For every point $W = P(w)$ on the line, $\kappa_i(P(w))\,i + \kappa_j(P(w))\,j = -r(w - u)(i - mj)$ for all $i, j \in \R$.

- If two vertices $W_- = P(w_-)$ and $W_+ = P(w_+)$ with $w_- < u < w_+$ satisfy~(eq:master-level) with constants $C_-, C_+$, then setting $\gamma_* := r\min(u - w_-,\, w_+ - u) > 0$ yields
\[
2^{i+j}\int_{G_j} T_{S, \E}^{\cG_S}\one_{F_i}(x)\,dx \le \max(C_-, C_+)\,2^{-\gamma_*|i - mj|}\bigl(X_i + Y_j\bigr) \qquad ((i, j) \in \Z_{\ge 0}^2),
\]
and summing over $(i, j) \in \Z_{\ge 0}^2$ establishes~(eq:level-sum).

**Proof.** 
Since $ru = 1$ and $s(a - bu) = 1$, we have $\kappa_i(P(w)) = 1 - rw = -r(w - u)$ and $\kappa_j(P(w)) = 1 - s(a - bw) = bs(w - u) = r(w - u)m$, proving~(1). For~(2), apply $W_-$ when $i \le mj$ and $W_+$ when $i \ge mj$, and sum using $\sup_{x_0 \in \R}\sum_{n \in \Z} 2^{-\delta|n - x_0|} \le \frac{2}{1 - 2^{-\delta}}$ for $\delta \in \{\gamma_* m, \gamma_*\}$.

**Proof (Completion of the proof of Theorem~(thm:main)).** 
It remains to exhibit straddling collinear generators $W_- = P(w_-)$ and $W_+ = P(w_+)$ with $w_- < u = \frac{1}{r} < w_+$ on each open boundary edge. On $(P_1 P_4)$ in every dimension $d \ge 2$, the edge lies on $P(u) = (u, 1 - \frac{1}{d}u)$ with $u \in (0, \frac{d(d-1)}{d^2+1})$, straddled by $W_- = P_1 = P(0)$ and $W_+ = P_4 = P(\frac{d(d-1)}{d^2+1})$.

On $(P_4 P_3)$ for $d \ge 3$, the edge lies on $P(u) = (u, 2 - \frac{d+1}{d-1}u)$ with $u \in (\frac{d(d-1)}{d^2+1}, \frac{d-1}{d})$, straddled by $W_- = P_4$ and $W_+ = W(2, 2, \frac{d-2}{2}) = P_3 = P(\frac{d-1}{d})$ from Lemma~(lem:generators)(i).

On $(P_4 P_3)$ for $d = 2$, the edge lies on $P(u) = (u, 2 - 3u)$ with $u = \frac{1}{r} \in (\frac{2}{5}, \frac{1}{2})$, straddled by $W_- = P_4 = P(\frac{2}{5})$ and $W_+ = W(p_\theta, q_\theta, \beta_\theta) = P(\frac{12 - 2\theta}{24 + \theta})$ from Lemma~(lem:generators)(iii) at $\theta := \frac{6(r - 2)}{2r + 1} \in (0, \frac{1}{2})$, since $w_+ = \frac{2(r + 3)}{9r + 2} > \frac{1}{r}$ follows from $2r(r + 3) - (9r + 2) = (r - 2)(2r + 1) > 0$. Lemma~(lem:collinear) establishes~(eq:level-sum) in all three cases, completing the proof of Theorem~(thm:main).

## Critical Vertices \texorpdfstring{$P_4$
{P4} and \texorpdfstring{$P_3$}{P3} and Sharp Weighted Theory}

At a critical vertex such as $P_4$, straddling fails inside the critical cone $c_1 j \le i \le c_2 j$, and summing the level-set-separated estimate of Proposition~(prop:density) individually over $(i, j)$ hits an exact barrier $\frac{\eta_1}{r_4} + \frac{\eta_2}{s_4} = 1$ (Proposition~(prop:sharpness)(i)). To break this barrier below $1$ and achieve log-free mixed Lorentz bounds on both sides of $P_4$, we deploy two complementary cone-grouping engines: bilinear high-low frequency orthogonality in Slot~2 (Lemma~(lem:bilinear), yielding $\Sp_m(L^{r_4}, L^{s_4, 1})$ and $\kappa_*(d) \le \frac{1}{3}$), and global frequency regrouping paired with a composed-kernel shell-cube Schur test in Slot~1 (Proposition~(prop:schur), yielding $\Sp_m(\one_F, L^{s_4(\alpha)})$ and $\Sp_1(L^{r_4(\alpha), 1}, L^{s_4(\alpha)})$ at every fractal corner $P_4(\alpha)$ without invoking Lee and Zhao \cite{LeeZhao2026}).

### Endpoint Lorentz, dual semi-restricted, and sub-unit log Orlicz bounds

We begin with elementary local Orlicz and Lorentz comparison inequalities.

**Lemma (Orlicz and local Lorentz embeddings).** 
Let $1 < p < \infty$, let $Q \subset \R^d$ be a cube, and let $h$ be bounded measurable on $Q$.

- For every $\kappa \in (0, 1]$ and $\varepsilon \in (0, 1]$, $\avg{|h|}{Q, \Phi_{p, \kappa p}} \le 2^{1/p} e\,\varepsilon^{-\kappa}\,\avg{|h|}{Q, p(1 + \varepsilon)}$.

- We have $\avg{|h|}{Q, p} \le \avg{|h|}{Q, L^{p, 1}} \le \|h\|_{L^\infty(Q)}$. Moreover, for every $\varepsilon \in (0, 1]$ and every $\eta > p - 1$,
\[
\avg{|h|}{Q, L^{p, 1}} \le 2\,\varepsilon^{-(1 - \frac{1}{p})}\,\avg{|h|}{Q, p(1 + \varepsilon)}, \qquad \avg{|h|}{Q, L^{p, 1}} \le \Bigl(1 + \Bigl(\frac{p - 1}{\eta - (p - 1)}\Bigr)^{1 - \frac{1}{p}}\Bigr)\avg{|h|}{Q, \Phi_{p, \eta}}.
\]

**Proof.** 
For~(i), maximizing $-p\varepsilon s + \kappa p\ln(1 + s)$ over $s = \ln t \ge 0$ gives $\Phi_{p, \kappa p}(t) \le e^p\varepsilon^{-\kappa p} t^{p(1+\varepsilon)}$ for $t \ge 1$. For $a := \avg{|h|}{Q, p(1+\varepsilon)} > 0$, $u := |h|/a$, and $\lambda := 2^{1/p}e\varepsilon^{-\kappa} > 1$, checking $u \le 1$, $1 < u \le \lambda$, and $u > \lambda$ gives $\Phi_{p, \kappa p}(u/\lambda) \le \frac{1}{2} + \frac{1}{2}u^{p(1+\varepsilon)}$, which averages to at most $1$ on $Q$.

For~(ii), the first two inequalities follow immediately from the standard $L^{p, 1} \hookrightarrow L^p$ embedding and $|Q|^{-1}|\{|h| > t\}| \le \one_{[0, \|h\|_{L^\infty(Q)})}(t)$. Assume $h \not\equiv 0$ on $Q$ and set $\mu(t) := |\{x \in Q : |h(x)| > t\}|/|Q| \in [0, 1]$. For $q := p(1 + \varepsilon)$ and $A := \avg{|h|}{Q, q} > 0$, splitting $\int_0^\infty = \int_0^A + \int_A^\infty$ and applying H\"older $(p, p')$ on $[A, \infty)$ yields
\[
\avg{|h|}{Q, L^{p, 1}} \le A + q^{-\frac{1}{p}}\Bigl(\frac{p - 1}{p\varepsilon}\Bigr)^{1 - \frac{1}{p}} A \le 2\,\varepsilon^{-(1 - \frac{1}{p})}\,A.
\]
For $\eta > p - 1$ and $a := \avg{|h|}{Q, \Phi_{p, \eta}} > 0$, rescaling $h \mapsto h/a$ and using $\Phi'_{p, \eta}(t) \ge p t^{p-1}(1 + \ln t)^\eta$ for $t \ge 1$ gives $p\int_1^\infty t^{p-1}(1 + \ln t)^\eta\mu(t)\,dt \le 1$; splitting $\int_0^\infty = \int_0^1 + \int_1^\infty$ with H\"older $(p, p')$ in $y = 1 + \ln t$ yields the final estimate.

To beat the level-set-separated barrier of Proposition~(prop:sharpness)(i), we regroup all cone levels $i \in I_j$ inside each frequency annulus $\cP_{k+m}$ at the balance cutoff $m(i, j)$ that equates low-pass $f$-density with high-pass $X_i$-energy. Paired with bilinear off-diagonal $m$-decay (part~(b) below), this replaces an $\ell^1$ sum over the $O(j)$ active levels by an $\ell^p$ sum, dropping the total logarithmic exponent from $1$ to $\frac{1}{p(1 + \beta_*)} = \frac{1 - 1/r_4}{p - 1}$. Pushing $p$ upward along the $W(p, q, \beta_*) = P_4$ curve toward the Lee--Roncal--Zhang--Zhao endpoint $q_{\mathrm{lo}}(d)$ then minimizes $\frac{1}{p(1 + \beta_*)}$ down to $\kappa_*(d)$.

**Lemma (Bilinear high-low generators, subadditive summation, and cone telescoping).** 
The following three estimates hold.

- Let $d \ge 2$, and set $q_{\mathrm{lo}}(d) := \frac{2(d^2 + 2d - 1)}{d^2 - 1}$ for $d \in \{2, 3\}$ and $q_{\mathrm{lo}}(d) := \frac{2(d^2 + 6d + 1)}{(d - 1)(d + 5)}$ for $d \ge 4$. For every $\kappa \in (\kappa_*(d), 1]$ (and at $\kappa = \frac{d + 1}{d^2 + 1}$ for $d \ge 3$), there exist $2 \le p < q < \infty$, $\beta_* > 0$, and $\gamma_* > 0$ such that $W(p, q, \beta_*) = P_4$, $\frac{1}{p(1 + \beta_*)} \le \kappa$, and for all $m_1, m_2 \ge 1$ and $u_1, u_2 \in L^p(\R^d)$,
\begin{equation}
\Bigl\|\sup_{1/2 < t \le 1} \bigl|(A_t \cP_{m_1} u_1)(A_t \cP_{m_2} u_2)\bigr|\Bigr\|_{L^{q/2}(\R^d)} \lesssim_{d, p, q, \gamma_*} 2^{-(m_1 + m_2)\beta_*}\,2^{-\gamma_*|m_1 - m_2|}\,\|u_1\|_{L^p}\,\|u_2\|_{L^p}.
\end{equation}

- Let $(R, dx)$ be a measure space, $2 \le p \le q < \infty$ with $q > 2$, and $\delta > 0$. Let $\{T_m(t)\}_{m=1}^N$ be measurable on $R \times I$ ($t \mapsto T_m(t)(x)$ continuous on $I$, or $I$ countable) obeying
\[
\Bigl\|\sup_{t \in I}\bigl|T_{m_1}(t)T_{m_2}(t)\bigr|\Bigr\|_{L^{q/2}(R)} \le 2^{-\delta|m_1 - m_2|} a_{m_1} a_{m_2} \qquad (a_m \ge 0).
\]
Then
\begin{equation}
\Bigl\|\sup_{t \in I}\Bigl|\sum_{m=1}^N T_m(t)\Bigr|\Bigr\|_{L^q(R)}^p \lesssim_{q, \delta} \Bigl(\sum_{m=1}^N a_m^q\Bigr)^{\frac{p}{q}} \le \sum_{m=1}^N a_m^p.
\end{equation}

- Let $\E \subseteq (0, \infty)$ be nonempty, $2 \le p \le q < \infty$, $\beta_* > 0$, $(1/r_*, 1/s_*) := W(p, q, \beta_*)$, $0 < c_1 < c_2 < \infty$, $0 \le \eta_1 \le r_*$, $0 \le \eta_2 \le s_*$, and $a := \eta_1 + \eta_2$. On $Q_0 = [0, 1)^d$ under Lemma~(lem:goodcube) for $(\Phi_{r_*, \eta_1}, \Phi_{s_*, \eta_2})$ (with $\alpha_0 = \beta_0 = 1$ by homogeneity), fix $j \ge 0$ with $I_j := [c_1 j, c_2 j] \cap \Z_{\ge 0} \neq \emptyset$ and define
\begin{align*}
f^{(j)} &:= \sum_{i \in I_j} 2^i\one_{F_i}, &
m(i, j) &:= \bigl\lfloor (r_* - 1)i + (s_* - 1)j + a\log_2(1 + j) \bigr\rfloor + 1 \ge 1, \\
h_{j, m} &:= \sum_{\substack{i \in I_j \\ m(i, j) \le m}} 2^i\one_{F_i}, &
\mathcal{I}^{(2)}_{k, j} &:= \sum_{i \in I_j} 2^i M_k(S_{k + m(i, j)}\one_{F_i}),
\end{align*}
together with $\mathcal{I}^{(1, M)}_{k, j} := \sup_{t \in \E \cap (2^{-k-1}, 2^{-k}]} |\sum_{m=1}^{M-1} A_t \cP_{k+m} h_{j, m}|$ ($m, M \ge 1$). Partitioning $G_j$ off $Z_{f^{(j)}}$ into winning-scale sets $\{G_j^{(k)}\}_{k \ge 0}$ as in Section~(sec:density), there is a subsequence $M_\nu \to \infty$ along which $M_{k, \E} f^{(j)} \le \mathcal{I}^{(2)}_{k, j} + \liminf_{\nu \to \infty} \mathcal{I}^{(1, M_\nu)}_{k, j}$ a.e.\ on $G_j^{(k)}$. Moreover,
\begin{equation}
\begin{aligned}
2^j \sum_{k=0}^\infty \int_{G_j^{(k)}} \mathcal{I}^{(2)}_{k, j}(x)\,dx &\lesssim_{d, r_*, s_*, c_1} \widetilde{Y}_j, \\
\sum_{m=1}^\infty 2^{-pm\beta_*}\|h_{j, m}\|_{L^p(\R^d)}^p &\lesssim_{d, p, \beta_*, r_*, c_1} 2^{-p(s_* - 1)\beta_* j}(1 + j)^{-p a\beta_* - \eta_1}\sum_{i \in I_j} \widetilde{X}_i.
\end{aligned}
\end{equation}

**Proof.** 
For~(a), by Lee and Zhao \cite[\S 7.2]{LeeZhao2026} (rescaling $(x, t) \mapsto (2x, 2t)$ places $\supp\widehat{\cP_m u}$ inside $(2^{m-1}, 2^{m+1})$ at $\ell = 2^m \ge 2$),~(eq:bilinear-gen) holds at $(p_a, q_a, \beta_a, \gamma_a) = (2, q_c, \beta_c, \gamma_d)$ with $\gamma_d \in (0, \frac{1}{d+1})$ and $\frac{1}{p_a(1 + \beta_a)} = \frac{d + 1}{d^2 + 1}$ for $d \ge 3$, and at $(\frac{5}{2}, 5, 0, \delta_2)$ with $\delta_2 > 0$ for $d = 2$.

Put $q_{\mathrm{hi}} := 5$ ($d = 2$) and $q_{\mathrm{hi}} := q_c$ ($d \ge 3$). For $q_b \in (q_{\mathrm{lo}}(d), q_{\mathrm{hi}})$, setting $\frac{1}{p_b} := 1 - \frac{d + 1}{(d - 1)q_b}$ and $\beta_b := \frac{d}{q_b} - \frac{1}{p_b} > 0$ gives $2 < p_b < q_b < q_4$ and $W(p_b, q_b, \beta_b) = P_4$. Combining Lee, Roncal, Zhang, and Zhao \cite[Proposition~2.1 for $d \in \{2, 3\}$; \S 3.3 and Remark~3.8 for $d \ge 4$]{LRZZ2025} (via Heo, Nazarov, and Seeger \cite{HNS2011} and Heo and Yang \cite{HeoYang2011}) with~(eq:halfwave)--(eq:sobolev-t) and Cauchy--Schwarz in $L^{q_b}$ gives~(eq:bilinear-gen) at $(p_b, q_b, \beta_b, 0)$.

Bilinear Riesz--Thorin interpolation \cite[Theorem~4.4.1]{BerghLofstrom1976} over finite $E' \subset (\frac{1}{2}, 1]$ with weight $1 - \tau$ on $(p_a, q_a)$ and $\tau \in (0, 1)$ on $(p_b, q_b)$ preserves $W(p_\tau, q_\tau, \beta_\tau) = P_4$ (since the relation is affine in $(\frac{1}{p}, \frac{1}{q}, \beta)$) with $\gamma_\tau = (1 - \tau)\gamma_a > 0$. As $q_b \downarrow q_{\mathrm{lo}}(d)$ and $\tau \uparrow 1$, $\frac{1}{p_\tau(1 + \beta_\tau)} = \frac{1 - 1/r_4}{p_\tau - 1} \downarrow \kappa_*(d)$.

For~(b), put $k := \lceil q \rceil \ge 3$, $P_{m_1, m_2}(x) := \sup_{t \in I}|T_{m_1}(t)(x) T_{m_2}(t)(x)|$, and $F_m(x) := P_{m, m}(x)^{1/2}$ ($\|F_m\|_{L^q(R)} \le a_m$). Expanding $(\sum_{m=1}^N |T_m(t)|)^k$, ordering indices $m_1 \le \dots \le m_k$, pairing $(m_1, m_k)$ at the same $t$, raising pointwise to $\frac{q}{k} \in (0, 1]$, integrating over $R$, and applying H\"older's inequality with exponents $(\frac{k}{2}, k, \dots, k)$ yields
\[
\Bigl\|\sup_{t \in I}\Bigl|\sum_{m=1}^N T_m(t)\Bigr|\Bigr\|_{L^q(R)}^q \le (k!)^{\frac{q}{k}}\sum_{1 \le m_1 \le \dots \le m_k \le N} 2^{-\frac{q\delta}{k}(m_k - m_1)}\prod_{\ell=1}^k a_{m_\ell}^{\frac{q}{k}} \lesssim_{q, \delta} \sum_{m=1}^N a_m^q;
\]
raising to $\frac{p}{q} \in (0, 1]$ yields~(eq:subadd-sum).

For~(c), when $M > \max_{i \in I_j} m(i, j)$ we telescope
\[
S_{k+M} f^{(j)} = \sum_{i \in I_j} 2^i S_{k + m(i, j)}\one_{F_i} + \sum_{m=1}^{M-1} \cP_{k+m} h_{j, m},
\]
and apply~(eq:single-scale-lp0) along $M_\nu \to \infty$ to obtain the pointwise bound. For $\mathcal{I}^{(2)}_{k, j}$, the low-pass kernel estimate of Section~(sec:density), the inequality $2^i 2^{m(i, j)} \le 2 \cdot 2^{r_* i} 2^{(s_* - 1)j}(1 + j)^a$, $1 + i \ge \min(1, c_1)(1 + j)$, and Lemma~(lem:goodcube)(1) yield $\mathcal{I}^{(2)}_{k, j}(x) \lesssim_{d, r_*, c_1} 2^{(s_* - 1)j}(1 + j)^{\eta_2}$ on $G_j^{(k)}$, proving the first bound of~(eq:cone-energy).

For the second bound of~(eq:cone-energy), disjointness of $\{F_i\}$, swapping sums, $m(i, j) > (r_* - 1)i + (s_* - 1)j + a\log_2(1 + j)$, the identity $(p - r_*) - p(r_* - 1)\beta_* = 0$ (from $W_1(p, q, \beta_*) = 1/r_*$), and $1 + i \ge \min(1, c_1)(1 + j)$ give the claimed estimate.

Direct outer stopping on local $L^{r_*, 1}$ averages via a weighted $L^1$ surrogate $H_Q$ loses a polynomial factor $K^{1/r_*}$ across $K$ active dyadic height levels of $f$; instead, to lift an indicator bound $\Sp_m(\one_F, Y)$ to $\Sp_1(L^{r_*, 1}, Y)$ in Slot~1, we apply a global $Y$-stopping tree and dyadic Kolmogorov packing.

**Lemma (Slot-1 indicator-to-Lorentz upgrade and generator-to-corner domination).** 
Let $\E \subseteq (0, \infty)$ be nonempty, and let $1 < r_*, s_* < \infty$ satisfy $\delta := \frac{1}{r_*} + \frac{1}{s_*} - 1 > 0$.

- Let $Y \in \{L^{s_*}, L^{s_*, 1}\}$. Suppose there exists $C_2 < \infty$ such that for every bounded measurable $F \subset \R^d$ and every nonnegative bounded compactly supported measurable $g$, there exists a $\frac{1}{2}$-sparse $\cS \subset \fQ$ with $\int_{\R^d} (\M_\E \one_F)\,g \le C_2\sum_{Q \in \cS} |Q|\,\avg{\one_F}{Q, r_*}\,\avg{g}{Q, Y}$. Then $\M_\E \in \Sp_1(L^{r_*, 1}, Y)$ with constant $C(d, r_*, s_*)\,C_2$.

- If~(eq:single-scale-gen) holds for $(p, q, \beta_*)$ ($2 \le p \le q < \infty$, $\beta_* > 0$) with $(1/r_*, 1/s_*) := W(p, q, \beta_*)$ obeying $\frac{1}{r_*} + \frac{1}{s_*} > 1$, then $\M_\E \in \Sp_m(\one_F, L^{s_*, 1})$ and hence $\M_\E \in \Sp_1(L^{r_*, 1}, L^{s_*, 1})$.

**Proof.** 
For~(a), given a nested dyadic lattice $\D' = \D^{(\omega)}$, define its dyadic Hardy--Littlewood maximal operator $M^{\D'} u(x) := \sup_{Q \in \D',\, x \in Q} |Q|^{-1}\int_Q |u|\,dy$. We first record dyadic Kolmogorov $L^{1/r_*}$ packing: for any $P \in \D'$, measurable $F$ with $\gamma := |F \cap P|/|P| > 0$, and $\frac{1}{2}$-sparse $\cS' \subset \{Q \in \D' : Q \subseteq P\}$, splitting the layer-cake integral of $(M^{\D'}(\one_{F \cap P}))^{1/r_*}$ on $P$ at $\lambda = \gamma$ gives
\begin{equation}
\sum_{Q \in \cS'} |Q|\,\avg{\one_F}{Q, r_*} \le 2\int_P \bigl(M^{\D'}(\one_{F \cap P})\bigr)^{\frac{1}{r_*}}\,dx \le \frac{2 r_*}{r_* - 1}\,|P|\,\avg{\one_F}{P, r_*}.
\end{equation}
Next, we define $Y$-stopping children inside $\D'$ with threshold $C_{L^{s_*}} := 2^{1/s_*}$ or $C_{L^{s_*, 1}} := 1 + 4 \cdot 2^{1/s_*}$. For $P \in \D'$ with $\beta_P := \avg{g}{P, Y} > 0$, let $\mathrm{ch}(P)$ be the maximal proper $P' \subsetneq P$ in $\D'$ obeying $\avg{g}{P', Y} > C_Y\beta_P$. When $Y = L^{s_*}$, $\int_{P'} g^{s_*} > 2\beta_P^{s_*}|P'|$ immediately yields $\sum_{P' \in \mathrm{ch}(P)} |P'| < \frac{1}{2}|P|$.

When $Y = L^{s_*, 1}$, set $\widetilde{E}_\ell := \{x \in P : 2^\ell\beta_P < g(x) \le 2^{\ell+1}\beta_P\}$ for $\ell \in I_+ := \{\ell \in \Z_{\ge 0} : |\widetilde{E}_\ell| > 0\}$. If $I_+ = \emptyset$ then $\mathrm{ch}(P) = \emptyset$; otherwise integrating $|\{x \in P : g > t\}|^{1/s_*}$ over $(0, \beta_P]$ and $\{(2^{\ell-1}\beta_P, 2^\ell\beta_P]\}_{\ell \ge 1}$ gives $S_P := \sum_{\ell \in I_+} 2^\ell|\widetilde{E}_\ell|^{1/s_*} \le 2|P|^{1/s_*}$.

Setting $\sigma_\ell := 2^\ell|\widetilde{E}_\ell|^{1/s_*}/S_P$ and $H_P := \sum_{\ell \in I_+} 2^{s_*\ell}\sigma_\ell^{-(s_*-1)}\one_{\widetilde{E}_\ell}$ (so $\int_P H_P = S_P^{s_*} \le 2^{s_*}|P|$), H\"older $(s_*', s_*)$ gives $\avg{g}{P', L^{s_*, 1}} \le \beta_P + 2\beta_P(|P'|^{-1}\int_{P'} H_P)^{1/s_*}$, so $\int_{P'} H_P > 2 \cdot 2^{s_*}|P'|$ on $\mathrm{ch}(P)$ and again $\sum_{P' \in \mathrm{ch}(P)} |P'| < \frac{1}{2}|P|$.

To assemble globally, assume $I := \int_{\R^d}(\M_\E f)g > 0$, where $\supp f$ and $\supp g$ lie in $K$ with $\diam(K) > 0$. Pick $L_0 = 2^{k_0} \in (\diam(K), 2\diam(K)]$, cover $K$ by a side-$L_0$ cube $B_K$, and choose $Q_* \in \D^{(\omega_0)}$ with $3B_K \subseteq Q_*$ and $\ell(Q_*) = 8L_0$ (Section~(sec:lattices)). Putting $F_i := \{x \in K : 2^i < f(x) \le 2^{i+1}\}$ ($i \in \Z$) gives $I \le \sum_{i \in \Z} 2^{i+1}\int(\M_\E\one_{F_i})g$. By hypothesis, select $\frac{1}{2}$-sparse $\cS_i \subset \fQ$ and split $\cS_i^{(\omega)} := \cS_i \cap \D^{(\omega)}$.

For each $\omega \in \{0, 1, 2\}^d$, at most $2^d$ large cubes $Q \in \D^{(\omega)}$ of side length $2^m L_0$ ($m \ge 1$) meet $K$, each obeying $|Q|\avg{\one_{F_i}}{Q, r_*}\avg{g}{Q, Y} \le 2^{-md\delta} 8^{d\delta}|Q_*|\avg{\one_{F_i}}{Q_*, r_*}\avg{g}{Q_*, Y}$; summing $m \ge 1$ and $\sum_{i \in \Z} 2^{i+1}\avg{\one_{F_i}}{Q_*, r_*} \le 4\avg{f}{Q_*, L^{r_*, 1}}$ yields $\lesssim_{d, r_*, s_*} |Q_*|\avg{f}{Q_*, L^{r_*, 1}}\avg{g}{Q_*, Y}$.

For small cubes ($\ell(Q) \le L_0$), build the $Y$-stopping tree $\cG^{(\omega)} \subset \D^{(\omega)}$ rooted at the at most $2^d$ cubes in $\D^{(\omega)}_{-k_0}$ meeting $K$. Assigning each active $Q \in \cS_i^{(\omega)}$ to its minimal ancestor $P \in \cG^{(\omega)}$, applying~(eq:kolm-pack) per $P$, and summing $2^{i+1}$ over $i \in \Z$ gives at most $\frac{8 r_* C_Y}{r_* - 1}\sum_{P \in \cG^{(\omega)}} |P|\avg{f}{P, L^{r_*, 1}}\avg{g}{P, Y}$. Choosing the largest of the $3^d + 1$ sparse sums and truncating finitely at factor $2$ proves~(a).

For~(b), apply Lemma~(lem:goodcube) ($\eta_1 = \eta_2 = 0$) to $f = \one_F$ and $h = \one_G$ ($G \subseteq S$, $|G| > 0$), and set $\tilde{\alpha} := \min(1, \alpha_0)$ and $\tilde{\beta} := \min(1, \beta_0) \in (0, 1]$. Directly from~(eq:good-bounds), $|F \cap 3S| \le 3^d C_0|S|\tilde{\alpha}^{r_*}$, $|G| \le 3^d C_0|S|\tilde{\beta}^{s_*}$, $|F \cap B(x, u)| \le C_1\tilde{\alpha}^{r_*} u^d$ ($x \in R \in \cG_S$, $u \ge \ell(R)$), and $|G \cap R| \le 3^d C_0\tilde{\beta}^{s_*}|R|$ ($R \in \cG_S$).

Applying Proposition~(prop:density) at $N := (\tilde{\alpha}^{-r_*(1-1/p)}\tilde{\beta}^{-s_*/q})^{1/(1+\beta_*)} \ge 1$ balances both terms of~(eq:density-est) to $\lesssim |S|\tilde{\alpha}\tilde{\beta} \le |S|\alpha_0\beta_0$. Proposition~(prop:recursion)(b) gives $\Sp_m(\one_F, L^{s_*, 1})$, and part~(a) yields $\Sp_1(L^{r_*, 1}, L^{s_*, 1})$.

We now establish the dual semi-restricted bound $\Sp_m(\one_F, L^{s_4(\alpha)})$ uniformly across all $0 < \alpha \le 1$ without invoking Lee and Zhao \cite{LeeZhao2026}. After regrouping by global frequency $\ell = k + m_j$, the dual linear functionals $w_{j, \ell}$ have widely separated radii $\tilde{t}_{j, \ell} \sim 2^{m_j}$; a Schur test on the composed spherical kernel $K_{t_1, t_2} = \sigma_{t_1} * \sigma_{t_2} * \Phi$, coupled with the good-cube $g$-density constraint at scales $2^{m_1}$ and $2^{m_2}$, forces exponential off-diagonal decay across the entire critical cone.

In $d = 2$, the $L^2$ Schur $r$-exponent $-\frac{d - 3}{2} = +\frac{1}{2}$ grows across all $0 < \alpha \le 1$ (and for $\alpha \ge \frac{1}{2}$, in particular at $P_4$ where $r_4 = \frac{5}{2} > 2$, every $P_4(\alpha)$-generator satisfies $p > r_4(\alpha) \ge 2$, precluding $p = 2$). Using two generators $2 < p < p_{\mathrm{hi}}$ and H\"older interpolation between $L^{p_{\mathrm{hi}}'}$ and the unsigned $L^2$ Schur bound at weight $1 - \theta$ therefore restores net exponential decay in $r$ uniformly across all $0 < \alpha \le 1$ whenever $(1 - \theta)(-p_{\mathrm{hi}}'\beta_{\mathrm{hi}}) + \frac{1}{2}\theta < 0$.

**Proposition (Composed-kernel Schur test and unified dual closure at $P_4(\alpha)$).** 
Let $d \ge 2$, $0 < \alpha \le 1$, and let $\E \subseteq (0, \infty)$ be nonempty. Write $(1/r_4(\alpha), 1/s_4(\alpha)) := P_4(\alpha)$, $c_1(\alpha) := s_4(\alpha) - 1 = \frac{d - 1}{d^2 - d + 2\alpha}$, and $c_2(\alpha) := \frac{d(d - 1)(d + 1)}{(d + 1 - 2\alpha)(d^2 - d + 2\alpha)} > c_1(\alpha)$. Suppose:

- there exists a generator obeying~(eq:single-scale-gen) whose critical vertex $W_+ = (w_+, w_2)$ lies on the line through $P_4(\alpha)$ and $P_3(\alpha)$ with $w_+ > 1/r_4(\alpha)$;

- either $d \ge 3$ and~(eq:single-scale-gen) holds at $p = 2$ with $q = q_{p=2}(\alpha) := \frac{2(d - 1 + 2\alpha)}{d - 1}$ and $\beta = \beta_{p=2}(\alpha) := \frac{(d - 1)^2 - 2\alpha}{2(d - 1 + 2\alpha)} > 0$ (where $W(2, q, \beta) = P_4(\alpha)$), or $d = 2$ and~(eq:single-scale-gen) holds at two generators $(p, q, \beta)$ and $(p_{\mathrm{hi}}, q_{\mathrm{hi}}, \beta_{\mathrm{hi}})$ with $2 < p < p_{\mathrm{hi}} < \infty$, $W(p, q, \beta) = W(p_{\mathrm{hi}}, q_{\mathrm{hi}}, \beta_{\mathrm{hi}}) = P_4(\alpha)$, and $\theta := \frac{p' - p_{\mathrm{hi}}'}{2 - p_{\mathrm{hi}}'} \in (0, 1)$ obeying $(1 - \theta)(-p_{\mathrm{hi}}'\beta_{\mathrm{hi}}) + \frac{1}{2}\theta < 0$.

Then $\M_\E \in \Sp_m(\one_F, L^{s_4(\alpha)})$ and hence $\M_\E \in \Sp_1(L^{r_4(\alpha), 1}, L^{s_4(\alpha)})$.

**Proof.** 
We first prove the composed-kernel shell-cube Schur bound. Set $\Phi_{\mathrm{sign}} := \check{\psi} * \check{\psi} \in \mathcal{S}(\R^d)$, $\Phi_+ := |\check{\psi}| * |\check{\psi}| \ge 0$, $K_{t_1, t_2} := \sigma_{t_1} * \sigma_{t_2} * \Phi_{\mathrm{sign}}$, and $K^+_{t_1, t_2} := \sigma_{t_1} * \sigma_{t_2} * \Phi_+$. Let $t_1 \ge 2t_2 \ge 1$ and $z \in \R^d$. For the signed kernel in any $d \ge 2$, stationary phase for $\widehat{\sigma}$ on $\widehat{K_{t_1, t_2}}(\xi) = \widehat{\sigma}(t_1\xi)\widehat{\sigma}(t_2\xi)|\psi(\xi)|^2$ (where $t_1|\xi| \ge \frac{5}{4}$ and $t_2|\xi| \ge \frac{5}{8} > \frac{1}{2}$) writes
\[
K_{t_1, t_2}(z) = (t_1 t_2)^{-\frac{d - 1}{2}} \sum_{\pm_1, \pm_2} \int_{\R^d} e^{i(z\cdot\xi + R_{\pm_1, \pm_2}|\xi|)}\,b_{\pm_1, \pm_2}(t_1, t_2; |\xi|)\,d\xi,
\]
with $|R_{\pm_1, \pm_2}| = |\pm_1 t_1 \pm_2 t_2| \ge \frac{1}{2}t_1$ and radial $b_{\pm_1, \pm_2}$ uniformly smooth on $[\frac{5}{4}, \frac{7}{2}]$. When $|z| \ge \frac{1}{4}|R_{\pm_1, \pm_2}| \ge \frac{1}{8}t_1$, polar integration gives $\int_{\mathbb{S}^{d-1}} e^{i\rho z\cdot\omega}\,d\sigma(\omega) = \widehat{\sigma}(-\rho z) = O_d(t_1^{-(d-1)/2})$; when $|z| < \frac{1}{4}|R_{\pm_1, \pm_2}|$, $|\nabla_\xi(z\cdot\xi + R_{\pm_1, \pm_2}|\xi|)| \ge \frac{3}{8}t_1$, so $d$-fold integration by parts gives $O_d(t_1^{-d})$. Hence $|K_{t_1, t_2}(z)| \lesssim_d t_1^{-(d-1)} t_2^{-(d-1)/2}$.

For the unsigned kernel in $d = 2$, the exact radial density $(\sigma_{t_1} * \sigma_{t_2})(y) = \pi^{-2}[((t_1 + t_2)^2 - |y|^2)(|y|^2 - (t_1 - t_2)^2)]^{-1/2}\one_{(t_1 - t_2, t_1 + t_2)}(|y|)$ integrates over any unit ball $B(y_0, 1) \subset \R^2$ (meeting each circle $|y| = r \ge \frac{1}{2}t_1$ in arc length at most $2\pi$) to at most $\frac{2}{\pi t_1}\int_I ((t_1 + t_2 - r)(r - (t_1 - t_2)))^{-1/2}\,dr \lesssim t_1^{-1}t_2^{-1/2}$ on $I := [|y_0| - 1, |y_0| + 1] \cap (t_1 - t_2, t_1 + t_2)$. Summing over unit balls against $\Phi_+(z - y) \lesssim (1 + |z - y|)^{-4}$ yields $K^+_{t_1, t_2}(z) \lesssim t_1^{-1}t_2^{-1/2}$.

Let $K^\# := |K|$ for $d \ge 3$ and $K^\# := K^+$ for $d = 2$. Because $\supp(\sigma_{t_1} * \sigma_{t_2}) \subseteq \{t_1 - t_2 \le |y| \le t_1 + t_2\}$, we have the off-shell decay $K^\#_{t_1, t_2}(z) \lesssim_{d, N} (1 + D(z))^{-N}$ for every $N \ge 1$, where $D(z) := (||z| - t_1| - t_2)_+$. Now let integers $m_1, m_2 \ge 1$ satisfy $m_1 \ge m_2 + 2$ and $m_1 \le \frac{d + 1}{2}m_2 + 2$, and let $\widetilde{G}_a \subset \R^d$ ($a = 1, 2$) be bounded measurable with measurable $\tilde{t}_a : \widetilde{G}_a \to (2^{m_a - 1}, 2^{m_a}]$ and $|\widetilde{G}_a \cap \widetilde{R}| \le V_a$ for every $\widetilde{R} \in \mathcal{D}_{-m_a}(\R^d)$.

Fixing $x_1 \in \widetilde{G}_1$, the shell $\{||x_1 - x_2| - \tilde{t}_1(x_1)| \le 2 \cdot 2^{m_2}\}$ meets $\lesssim_d 2^{(d-1)(m_1 - m_2)}$ cubes $\widetilde{R}_2 \in \mathcal{D}_{-m_2}$, giving row main term $\lesssim_d 2^{-3(d-1)m_2/2} V_2$, while the dyadic off-shell annuli $2^\nu 2^{m_2} < ||x_1 - x_2| - \tilde{t}_1(x_1)| \le 2^{\nu+1} 2^{m_2}$ ($\nu \ge 1$, $D \ge 2^{\nu-1}2^{m_2}$) meet $\lesssim_d 2^{d(m_1 - m_2) + d\nu}$ cubes and decay at $N = d^2 + d$ as $2^{-d^2\nu - (d^2 + 3d)m_2/2}V_2 \le 2^{-d^2\nu - 3(d-1)m_2/2}V_2$; hence $R_{\mathrm{sum}} \lesssim_d 2^{-3(d-1)m_2/2} V_2$.

Fixing $x_2 \in \widetilde{G}_2$, the ball $B(x_2, 4 \cdot 2^{m_1})$ ($O_d(1)$ cubes in $\mathcal{D}_{-m_1}$) plus outer annuli at $N = 2d$ give column integral $C_{\mathrm{sum}} \lesssim_d 2^{-m_1(d-1) - m_2(d-1)/2} V_1$. Schur's test ($\sqrt{R_{\mathrm{sum}} C_{\mathrm{sum}}}$) yields
\begin{equation}
\int_{\widetilde{G}_1}\int_{\widetilde{G}_2} K^\#_{\tilde{t}_1(x_1), \tilde{t}_2(x_2)}(x_1 - x_2)\,dx_2\,dx_1 \lesssim_d 2^{-\frac{d - 1}{2}m_1 - (d - 1)m_2}\,V_1^{\frac{1}{2}} V_2^{\frac{1}{2}}\,|\widetilde{G}_1|^{\frac{1}{2}} |\widetilde{G}_2|^{\frac{1}{2}}.
\end{equation}

We next reduce to the critical cone and regroup by global frequency. Apply Proposition~(prop:recursion)(a) ($\eta_1 = \eta_2 = 0$) at $(r_4(\alpha), s_4(\alpha))$ to $f = \one_F$ and arbitrary $h$, rescale $S \to Q_0 = [0, 1)^d$ with $\beta_0 = 1$, rescaled indicator $\one_{F'}$ ($F' \subseteq 3Q_0$), and $h' \ge 0$, and abbreviate $T_{Q_0, \E} := T_{Q_0, \E}^{\cG_{Q_0}}$. If $\alpha_0 > \frac{1}{2}$, $T_{Q_0, \E}\one_{F'} \le 1$ immediately closes~(eq:local-goal), so assume $\alpha_0 \le \frac{1}{2}$ and set $i_0 := \lfloor \log_2(1/\alpha_0) \rfloor \ge 1$.

Directly from~(eq:good-bounds), $X_{i_0} := 2^{r_4(\alpha) i_0}|F'| \le 3^d C_0$ and $|F' \cap B(x, u)| \le C_1 2^{-r_4(\alpha) i_0} u^d$ for all $R \in \cG_{Q_0}$, $x \in R$, and $u \ge \ell(R)$. Meanwhile, Lemma~(lem:goodcube) decomposes $h' \le 2\sum_{j \ge 0} 2^j\one_{G_j}$ with $Y_j := 2^{s_4(\alpha) j}|G_j|$, $\sum_j Y_j \le 1 + 3^d C_0$, and $|G_j \cap R| \le 3^d C_0 2^{-s_4(\alpha) j}|R|$. It remains to prove
\[
2^{i_0}\sum_{j \ge 0} 2^j\int_{G_j} T_{Q_0, \E}\one_{F'}(x)\,dx \lesssim 1.
\]

The regions $j > i_0/c_1(\alpha)$ ($T_{Q_0, \E}\one_{F'} \le 1$) and $0 \le j < i_0/c_2(\alpha)$ (Hypothesis~(1) and Lemma~(lem:collinear)(1)) close geometrically. On the cone $J_{\mathrm{cone}} := [i_0/c_2(\alpha), i_0/c_1(\alpha)] \cap \Z_{\ge 0}$, partition $G_j$ into winning-scale sets $\{G_j^{(k)}\}_{k \ge 0}$ (Section~(sec:density)) and select measurable $t(x) \in \E \cap (2^{-k-1}, 2^{-k}]$ via countable dense subsets (Section~(sec:prelim)) obeying $T_{Q_0, \E}\one_{F'}(x) \le 4 A_{t(x)}\one_{F'}(x)$ on $G_j^{(k)}$. Put $m(i_0, j) := \lfloor (r_4(\alpha) - 1)i_0 + (s_4(\alpha) - 1)j \rfloor + 1 \ge 1$, noting the $\alpha$-independent cone ratio
\[
m_{\min}(i_0) := \frac{2}{d + 1}\,r_4(\alpha)\,i_0 < m(i_0, j) \le r_4(\alpha)\,i_0 + 1 \qquad (j \in J_{\mathrm{cone}}).
\]
By~(eq:single-scale-lp0), $A_{t(x)}\one_{F'} \le M_k(S_{k + m(i_0, j)}\one_{F'}) + \sum_{r=0}^\infty |A_{t(x)}\cP_{k + m(i_0, j) + r}\one_{F'}|$ a.e.\ on $G_j^{(k)}$. The low-pass part obeys $M_k(S_{k + m(i_0, j)}\one_{F'}) \lesssim_d 2^{m(i_0, j) - r_4(\alpha)i_0}$ (Section~(sec:density)), integrating to $\lesssim_d \sum_j Y_j \lesssim_d 1$.

For the high-pass sum, split $J_{\mathrm{cone}} = \bigsqcup_{b=0}^{B-1} J_b$ modulo $B := \lceil 3/c_1(\alpha) \rceil$ so $j_1 > j_2$ in $J_b$ implies $m(i_0, j_1) \ge m(i_0, j_2) + 3$. Fix $b$ and $r \ge 0$, write $m_j := m(i_0, j) + r$, let $s_{j, r}(x)$ denote the sign of $A_{t(x)}\cP_{k(x) + m_j}\one_{F'}(x)$, and regroup by global frequency $\ell := k + m_j \ge 1$. Writing $J_b(\ell)$ for the indices $j \in J_b$ with $k_j(\ell) := \ell - m_j \ge 0$, set
\begin{align*}
\widetilde{G}_{j, \ell} &:= 2^\ell G_j^{(k_j(\ell))}, &
\tilde{s}_{j, \ell}(y) &:= s_{j, r}(2^{-\ell}y), \\
\tilde{t}_{j, \ell}(y) &:= 2^\ell t(2^{-\ell}y) \in (2^{m_j - 1}, 2^{m_j}], &
W_{j, \ell} &:= 2^{s_4(\alpha) j}|\widetilde{G}_{j, \ell}|,
\end{align*}
and define
\[
w_{j, \ell}(y) := 2^j\int_{\widetilde{G}_{j, \ell}} \tilde{s}_{j, \ell}(x)\,(\sigma_{\tilde{t}_{j, \ell}(x)} * \check{\psi})(x - y)\,dx.
\]
Every $\widetilde{R} \in \mathcal{D}_{-m_j}(\R^d)$ obeys $|\widetilde{G}_{j, \ell} \cap \widetilde{R}| \le 3^d C_0 2^{d m_j - s_4(\alpha) j} =: V(j, r)$. Truncating $\ell \le L_{\max}$, applying Fubini's theorem, H\"older $(p, p')$ in $(y, \ell)$, $\ell^2 \hookrightarrow \ell^p$ ($p \ge 2$),~(eq:LP), and monotone convergence as $L_{\max} \to \infty$ gives
\begin{equation}
\begin{aligned}
\mathcal{H}_{b, r} &:= \sum_{j \in J_b} 2^j \sum_{k=0}^\infty \int_{G_j^{(k)}} \bigl|A_{t(x)}\cP_{k + m_j}(2^{i_0}\one_{F'})\bigr|\,dx \\
&\lesssim_{d, p} 2^{\frac{p - r_4(\alpha)}{p}i_0} X_{i_0}^{\frac{1}{p}}\Bigl(\sum_{\ell=1}^\infty 2^{-d\ell}\Bigl\|\sum_{j \in J_b(\ell)} w_{j, \ell}\Bigr\|_{L^{p'}}^{p'}\Bigr)^{\frac{1}{p'}}.
\end{aligned}
\end{equation}
Moreover, for any generator $(\tilde{p}, \tilde{q}, \tilde{\beta})$ obeying~(eq:single-scale-gen) with $W(\tilde{p}, \tilde{q}, \tilde{\beta}) = P_4(\alpha)$, duality against $v \in L^{\tilde{p}}$ via rescaled~(eq:cube-lp-lq) on $\mathcal{D}_{-m_j}(\R^d)$ and H\"older $(\tilde{q}, \tilde{q}')$ on $\widetilde{G}_{j, \ell} \cap \widetilde{R}$ (using $|\widetilde{G}_{j, \ell} \cap \widetilde{R}| \le V(j, r)$ to cancel $2^{\pm m_j d(1/\tilde{p} - 1/\tilde{q})}$) yields the single-scale dual bound
\begin{equation}
\|w_{j, \ell}\|_{L^{\tilde{p}'}(\R^d)}^{\tilde{p}'} \lesssim 2^{-\tilde{p}'\tilde{\beta} r}\,2^{-\frac{\tilde{p}'}{\tilde{p}}(\tilde{p} - r_4(\alpha))i_0}\,W_{j, \ell}.
\end{equation}

Finally, we close the off-diagonal sum in all $d \ge 2$. For $j_1 > j_2$ in $J_b(\ell)$, put $u_a := j_a - i_0/c_2(\alpha) \ge 0$; note that $m_{j_1} \ge m_{j_2} + 2$ and $m_{j_1} \le r_4(\alpha) i_0 + 1 + r \le \frac{d + 1}{2}(m_{\min}(i_0) + r) + 1 < \frac{d + 1}{2}m_{j_2} + 2$. Applying~(eq:schur) with $V_a = V(j_a, r)$ and substituting $m_{j_a} = (r_4(\alpha) - 1)i_0 + (s_4(\alpha) - 1)j_a + r + O(1)$ and $j_a = i_0/c_2(\alpha) + u_a$ cancels $i_0$ identically over $2^{-(2 - r_4(\alpha))i_0}$:
\begin{equation}
\mathcal{B}_{j_1, j_2} \lesssim_d 2^{-(2 - r_4(\alpha))i_0}\,2^{-\frac{d - 3}{2}r - \frac{d - 1}{2(d^2 - d + 2\alpha)}u_1 - \frac{d(d - 1)}{2(d^2 - d + 2\alpha)}u_2}\,W_{j_1, \ell}^{\frac{1}{2}} W_{j_2, \ell}^{\frac{1}{2}},
\end{equation}
where $\mathcal{B}_{j_1, j_2} := |\langle w_{j_1, \ell}, w_{j_2, \ell}\rangle|$ ($d \ge 3$) and $\mathcal{B}_{j_1, j_2} := \int_{\R^2} w^+_{j_1, \ell} w^+_{j_2, \ell}$ ($d = 2$, $w^+_{j, \ell}(y) := 2^j\int_{\widetilde{G}_{j, \ell}} (\sigma_{\tilde{t}_{j, \ell}(x)} * |\check{\psi}|)(x - y)\,dx \ge |w_{j, \ell}(y)|$).

When $d \ge 3$ ($p = 2$), expanding $\|\sum_j w_{j, \ell}\|_{L^2}^2$, bounding the diagonal by~(eq:single-dual), and taking the geometric mean of~(eq:offdiag-schur) with Cauchy--Schwarz $\|w_{j_1, \ell}\|_{L^2}\|w_{j_2, \ell}\|_{L^2}$ yields $r$-decay at rate $c_r := \min(2\beta_{p=2}(\alpha),\, \beta_{p=2}(\alpha) + \frac{d-3}{4}) > 0$ and exponential decay in $(u_1, u_2)$.

When $d = 2$ ($1 < p' < 2$), subadditivity of $t \mapsto t^{p'/2}$ gives
\[
\Bigl|\sum_{j \in J_b(\ell)} w_{j, \ell}\Bigr|^{p'} \le \sum_{j \in J_b(\ell)} |w_{j, \ell}|^{p'} + 2^{\frac{p'}{2}} \sum_{j_1 > j_2} \bigl(|w_{j_1, \ell}|\,|w_{j_2, \ell}|\bigr)^{\frac{p'}{2}}.
\]
Bounding the diagonal by~(eq:single-dual) at $(p, q, \beta)$ and each off-diagonal pair by H\"older $(\frac{1}{1-\theta}, \frac{1}{\theta})$ between $\int |w_{j_1, \ell}|^{a/2}|w_{j_2, \ell}|^{a/2} \le \|w_{j_1, \ell}\|_{L^a}^{a/2}\|w_{j_2, \ell}\|_{L^a}^{a/2}$ (with $a := p_{\mathrm{hi}}'$, via~(eq:single-dual) at $p_{\mathrm{hi}}$) and $\int |w_{j_1, \ell}||w_{j_2, \ell}| \le \mathcal{B}_{j_1, j_2}$ (via~(eq:offdiag-schur)) gives exact $i_0$-exponent $-\frac{p'}{p}(p - r_4(\alpha))$, strict $r$-decay $(1 - \theta)(-a\beta_{\mathrm{hi}}) + \frac{1}{2}\theta < 0$, and exponential decay in $(u_1, u_2)$.

In both cases, $W_{j_1, \ell}^{1/2}W_{j_2, \ell}^{1/2} \le \frac{1}{2}(W_{j_1, \ell} + W_{j_2, \ell})$ sums over $u_1 > u_2 \ge 0$ to
\[
\Bigl\|\sum_{j \in J_b(\ell)} w_{j, \ell}\Bigr\|_{L^{p'}}^{p'} \lesssim 2^{-cr}\,2^{-\frac{p'}{p}(p - r_4(\alpha))i_0}\sum_{j \in J_b(\ell)} W_{j, \ell}
\]
for some $c > 0$. Because $\ell \mapsto k_j(\ell) \ge 0$ is injective for each $j$, $\sum_{\ell=1}^\infty 2^{-d\ell} W_{j, \ell} \le Y_j$; inserting into~(eq:global-regroup) cancels $2^{\pm \frac{p - r_4(\alpha)}{p}i_0}$ and gives $\mathcal{H}_{b, r} \lesssim 2^{-(c/p')r}$, which sums over $r \ge 0$ and $b$. Thus Proposition~(prop:recursion)(a) gives $\Sp_m(\one_F, L^{s_4(\alpha)})$, and Lemma~(lem:slot1-lorentz)(a) ($Y = L^{s_4(\alpha)}$, $\delta = \frac{(d-1)^2}{d^2 + 2\alpha - 1} > 0$) yields $\Sp_1(L^{r_4(\alpha), 1}, L^{s_4(\alpha)})$.

**Proof (Proof of Theorem~(thm:corners)).** 
For~(a) and the first bound of~(b), fix $0 \le \eta_1 \le r_4$, $0 \le \eta_2 \le s_4$, $a := \eta_1 + \eta_2$, and $(p, q, \beta_*, \gamma_*)$ from Lemma~(lem:bilinear)(a) with $W(p, q, \beta_*) = P_4$. Rescale an active inner cube $S$ to $Q_0 = [0, 1)^d$ under Lemma~(lem:goodcube) ($\alpha_0 = \beta_0 = 1$), and write $T_{Q_0} := T_{Q_0, (0, \infty)}^{\cG_{Q_0}}$. The piece $\{f\one_{3Q_0} \le 1\}$ gives at most $(3^d C_0)^{1/s_4}$.

Set $c_1 := s_4 - 1 = \frac{d - 1}{d^2 - d + 2}$ and $c_2 := \frac{d(d + 1)}{d^2 - d + 2}$, and split $f\one_{\{f\one_{3Q_0} > 1\}} \le 2(f_{< c_1 j} + f^{(j)} + f_{> c_2 j})$. The region $0 \le i < c_1 j$ contributes at most $2\sum_j \widetilde{Y}_j \lesssim_d 1$, and $i > c_2 j$ closes geometrically via~(eq:master-level) with $W_+ = P_3$ ($d \ge 3$) or Lemma~(lem:generators)(iii) at $\theta = \frac{1}{2}$ ($d = 2$, $w_+ = \frac{22}{49} > \frac{2}{5}$).

On the cone $f^{(j)}$, Lemma~(lem:bilinear)(c) bounds the low-pass part by $\lesssim_d \widetilde{Y}_j$. For $\mathcal{I}^{(1, M)}_{k, j}$, taking the geometric mean of rescaled~(eq:bilinear-gen) and the Cauchy--Schwarz product of the linear shift bounds of Section~(sec:density) ($M_* := 4d + \lceil \beta_* \rceil + 2$, weight $|n|_\infty^{-M_*/2}$ for $|n|_\infty \ge 3$), summing over $n_1, n_2$ in $L^{q/2}(R)$, and applying Lemma~(lem:bilinear)(b), Minkowski in $\ell^p(k, R)$, $\ell^2 \hookrightarrow \ell^p$ with~(eq:LP), and~(eq:cone-energy) yields, uniformly in $M$,
\[
\sum_{k=0}^\infty \sum_{R \in \mathcal{D}_k(Q_0)} \Bigl[2^{-kd(\frac{1}{p} - \frac{1}{q})}\|\mathcal{I}^{(1, M)}_{k, j}\|_{L^q(R)}\Bigr]^p \lesssim 2^{-p(s_4 - 1)\beta_* j}(1 + j)^{-pa\beta_* - \eta_1}\sum_{c_1 j \le i \le c_2 j} \widetilde{X}_i.
\]
Applying H\"older $(q, q')$ on $G_j^{(k)} \cap R$, H\"older $(p, p')$ over $(k, R)$, and Fatou's lemma cancels $2^j$ and yields, for every $j \ge 0$,
\begin{equation}
2^j\int_{G_j} T_{Q_0} f^{(j)}(x)\,dx \lesssim_{d, p, q, \gamma_*} \widetilde{Y}_j + (1 + j)^{-(1 + \beta_*)(\frac{\eta_1}{r_4} + \frac{\eta_2}{s_4})}\,\widetilde{Y}_j^{1 - \frac{1}{p}}\Bigl(\sum_{c_1 j \le i \le c_2 j} \widetilde{X}_i\Bigr)^{\frac{1}{p}}.
\end{equation}
For~(a), taking $\eta_1 = \theta\kappa r_4$ and $\eta_2 = (1 - \theta)\kappa s_4$ ($\kappa \in (\kappa_*(d), 1]$, or $\kappa = \frac{d + 1}{d^2 + 1}$ for $d \ge 3$) gives $(1 + \beta_*)\kappa \ge \frac{1}{p}$, so H\"older $(p', p)$ and $\sup_{i \ge 0}\sum_{c_1 j \le i \le c_2 j}(1 + j)^{-1} \le 1 + \ln(c_2/c_1)$ sum~(eq:p4-cone) and close Proposition~(prop:recursion)(a). For $\M \in \Sp_m(L^{r_4}, L^{s_4, 1})$ in~(b), take $\eta_1 = \eta_2 = 0$ and $h = \one_G$ ($G \subseteq S$): at most one $G_{j_0}$ is nonempty, so~(eq:p4-cone) at $j = j_0$ gives $O_d(1)$ with zero logarithm, and Proposition~(prop:recursion)(b) finishes the bound.

For the second bound of~(b) (independent of Lee and Zhao \cite{LeeZhao2026}), apply Proposition~(prop:schur) at $\alpha = 1$: Hypothesis~(1) holds via $W_+ = P_3$ ($d \ge 3$) or Lemma~(lem:generators)(iii) at $\theta = \frac{1}{2}$ ($d = 2$); Hypothesis~(2) holds via Lemma~(lem:generators)(ii) ($p = 2, q_c, \beta_c$) for $d \ge 3$, and for $d = 2$ via S.~Lee's planar generators (proof of Lemma~(lem:generators)(iii)) $(p, q, \beta) = (\frac{13}{5}, \frac{39}{8}, \frac{1}{39})$ ($p' = \frac{13}{8}$) and $(p_{\mathrm{hi}}, q_{\mathrm{hi}}, \beta_{\mathrm{hi}}) = (\frac{8}{3}, \frac{24}{5}, \frac{1}{24})$ ($p_{\mathrm{hi}}' = \frac{8}{5}$, $\theta = \frac{1}{16}$, $(1 - \theta)(-p_{\mathrm{hi}}'\beta_{\mathrm{hi}}) + \frac{1}{2}\theta = -\frac{1}{32} < 0$).

For~(c) ($d \ge 3$), applying Lemma~(lem:slot1-lorentz)(b) to Lemma~(lem:generators)(i) (where $W(2, 2, \frac{d-2}{2}) = P_3$ and $\frac{2}{p_3} - 1 = \frac{d-2}{d} > 0$) gives $\Sp_m(\one_F, L^{p_3, 1})$ and $\Sp_1(L^{p_3, 1}, L^{p_3, 1})$, and Lemma~(lem:orlicz-lorentz)(ii) yields $\Sp_1(\Phi_{p_3, \eta_1}, \Phi_{p_3, \eta_2})$ for all $\eta_1, \eta_2 > \frac{1}{d - 1}$. Conversely, for $0 \le \eta_1 \le \frac{1}{d - 1}$, set $\beta := \frac{2d - 1}{2d} \in (\frac{d - 1}{d}, 1)$ (so $\beta p_3 > 1$), $G := \{1 \le |x| \le 2\}$, and
\[
f_\varepsilon(y) := |y|^{-(d - 1)}|\log|y||^{-1}(\log|\log|y||)^{-\beta}\one_{\{\varepsilon \le |y| \le e^{-2}\}} \qquad (0 < \varepsilon < e^{-3}).
\]
Substituting $u = \log|\log|y||$ shows that $I_0 := \sup_{0 < \varepsilon < e^{-3}} \int_{\R^d} \Phi_{p_3, 1/(d-1)}(f_\varepsilon) < \infty$, while on $G$ we have $(\M f_\varepsilon)(x) \ge (f_\varepsilon * \sigma_{|x|})(x) \gtrsim_d (\log|\log\varepsilon|)^{1 - \beta} \to \infty$. Set $C_d := \max(1, I_0^{1/p_3})$, and consider any $\frac{1}{2}$-sparse $\fS \subset \fQ$.

Cubes meeting $B(0, 1)$ with $\ell(Q) = 2^m > 1$ (at most $6^d$ per $m \ge 1$) obey
\[
\avg{f_\varepsilon}{Q, \Phi_{p_3, \eta_1}} \le a_Q := C_d|Q|^{-\frac{1}{p_3}}(1 + \ln|Q|)^{\frac{\eta_1}{p_3}}.
\]
Indeed, if $a_Q \ge 1$, then $|Q|^{-1}\int_Q \Phi_{p_3, \eta_1}(f_\varepsilon/a_Q) \le I_0/(|Q|a_Q^{p_3}) \le 1$; if $a_Q < 1$, the submultiplicativity $\Phi_{p_3, \eta_1}(ts) \le \Phi_{p_3, \eta_1}(t)\Phi_{p_3, \eta_1}(s)$ ($t \ge 1$) at $t = a_Q^{-1} \in (1, |Q|^{1/p_3}]$ gives $\Phi_{p_3, \eta_1}(a_Q^{-1}) \le |Q|/C_d^{p_3}$, and again $|Q|^{-1}\int_Q \Phi_{p_3, \eta_1}(f_\varepsilon/a_Q) \le 1$. Since $\avg{\one_G}{Q, p_3} \lesssim_d |Q|^{-1/p_3}$, these cubes sum via $2^{-m(d-2)}(1 + md)^{\eta_1/p_3}$.

Cubes meeting $B(0, 1)$ with $\ell(Q) \le 1$ lie in $B_* := B(0, 1 + \sqrt{d})$. Putting $\lambda_Q := (|Q|^{-1}\int_Q \Phi_{p_3, \eta_1}(f_\varepsilon)\,dx)^{1/p_3}$, every cube with $\lambda_Q \ge 1$ obeys
\[
\avg{f_\varepsilon}{Q, \Phi_{p_3, \eta_1}} \le \bigl(\MHL(\Phi_{p_3, \eta_1}(f_\varepsilon))\bigr)^{\frac{1}{p_3}} \qquad \text{on } E_Q,
\]
which sums to $\lesssim_d 1$ by Kolmogorov's inequality, while cubes with $\lambda_Q < 1$ have average at most $1$ and sum to at most $2|B_*|$. Thus $\Lambda^*_{\Phi_{p_3, \eta_1}, L^{p_3}}(f_\varepsilon, \one_G) \lesssim_d 1$ while $\int_G \M f_\varepsilon \to \infty$.

**Proposition (Level-set cone sharpness and asymmetric boundary approach at $P_4$).** 
At the critical vertex $P_4 = (1/r_4, 1/s_4)$, the following hold.

- In the level-set-separated bound of Proposition~(prop:density) at $P_4$, write $A_{i, j} := 2^{i+j}\delta_{F_i}|G_j|$ and $B_{i, j} := 2^{i+j}\delta_{G_j}^{1/p - 1/q}|F_i|^{1/p}|G_j|^{1 - 1/p}$. Then
\[
\inf_{N > 0}\bigl(N A_{i, j} + N^{-\beta_*} B_{i, j}\bigr) \simeq_d (1 + i)^{-\frac{\eta_1}{r_4}}(1 + j)^{-\frac{\eta_2}{s_4}}\,\widetilde{X}_i^{\frac{1}{p(1 + \beta_*)}}\,\widetilde{Y}_j^{1 - \frac{1}{p(1 + \beta_*)}}.
\]
Testing on $\widetilde{Y}_j = (M + 1)^{-1}\one_{M \le j \le 2M}$ and $\widetilde{X}_i \simeq_d M^{-1}\one_{c_1 M \le i \le 2 c_2 M}$ yields cone sum $\gtrsim_d M^{1 - \eta_1/r_4 - \eta_2/s_4} \to \infty$ whenever $\frac{\eta_1}{r_4} + \frac{\eta_2}{s_4} < 1$.

- Combining Theorem~(thm:corners)\textup{(b)} with Lemma~(lem:orlicz-lorentz)\textup{(ii)} gives, for all $\varepsilon \in (0, 1]$,
\begin{align*}
\|\M\|_{\Sp_m(r_4, s_4(1+\varepsilon))} &\le 2 C_d\,\varepsilon^{-\frac{d - 1}{d^2 + 1}}, \\
\|\M\|_{\Sp_1(r_4(1+\varepsilon), s_4)} &\le 2 C_d\,\varepsilon^{-\frac{d + 1}{d^2 + 1}} \qquad \text{(without Lee--Zhao \cite{LeeZhao2026})},
\end{align*}
where $\frac{d - 1}{d^2 + 1} < \kappa_*(d)$ for all $d \ge 2$. Theorem~(thm:corners)\textup{(a)} ($\theta = 1$) and Lemma~(lem:orlicz-lorentz)\textup{(i)} further sharpen Slot~1 to $\|\M\|_{\Sp_m(r_4(1+\varepsilon), s_4)} \lesssim_{d, \kappa} \varepsilon^{-\kappa}$ for every $\kappa > \kappa_*(d)$.

### Weighted \texorpdfstring{$(r, s)_m$
{(r,s)m}-sparse theory and quantitative optimality}

**Remark.** 
Write $\Sp[\M] := \{(\frac{1}{r}, \frac{1}{s}) \in [0, 1]^2 : \M \in \Sp(r, s)\}$ and $\Delta_+ := \{(\frac{1}{r}, \frac{1}{s}) \in [0, 1]^2 : \frac{1}{r} + \frac{1}{s} > 1\}$. Inside $\Delta_+$, combining Theorem~(thm:main) with Lacey's interior theorem \cite{Lacey2019} and the single-scale local $L^p \to L^q$ necessity of Beltran, Roos, and Seeger \cite[Lemma~2.4]{BRS2024} (which excludes $(P_2, P_3] \cup (\Delta_+ \setminus \cQ_{\mathrm{Lacey}})$) settles $\Sp[\M] \cap \Delta_+$ completely except for simultaneous strong $L^{r_4} \times L^{s_4}$ at $P_4$, where both one-sided mixed Lorentz bounds hold by Theorem~(thm:corners)(b).

Whereas the sum-sparse bounds of Bernicot, Frey, and Petermichl \cite{BFP2016} incur a weight-characteristic exponent $(s' - 1)/(s' - p)$ blowing up as $(s' - p)^{-1}$ when $p \to s'$ (with maximal-operator constant scaling as $(s' - p)^{-1/s}$), pairwise disjointness of $\{F_Q\}$ in an $m$-sparse form packs the second slot directly by H\"older's inequality with exact reverse H\"older exponent $\frac{1}{p}$ and zero blow-up as $p \to s'$.

**Theorem (Sharp strong and weak-type weighted bounds for $(r, s)_m$-sparse forms).** 
Let $1 \le r < s' < \infty$ with $s > 1$.

- Fix $p \in (r, s')$, $\rho := \frac{p}{r} > 1$, $\sigma := (s'/p)' = \frac{s'}{s' - p} > 1$, and $u := w^{-1/(\rho - 1)}$. For any $\frac{1}{2}$-sparse $\fS \subset \D'$ in a single nested dyadic lattice $\D'$ and pairwise disjoint $F_Q \subseteq Q$, set $\Lambda_{\fS, r, s, m}(f, \tilde{g}) := \sum_{Q \in \fS}|Q|\avg{|f|}{Q, r}\avg{|\tilde{g}|\one_{F_Q}}{Q, s}$. Then for all $w \in A_{p/r} \cap \RH_{(s'/p)'}$, $f \in L^p(w)$, and $g \in L^{p'}(w)$,
\begin{equation}
\begin{aligned}
\Lambda_{\fS, r, s, m}(f, gw)
&\le 2^{\frac{1}{p}}\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}\Bigl([w]_{A_{p/r}}\,[w]_{\RH_\sigma}\,[u]_{A_\infty}\Bigr)^{\frac{1}{p}}\|f\|_{L^p(w)}\|g\|_{L^{p'}(w)} \\
&\le 2^{\frac{1}{p - r}}\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}[w]_{A_{p/r}}^{\frac{1}{p - r}}\,[w]_{\RH_\sigma}^{\frac{1}{p}}\|f\|_{L^p(w)}\|g\|_{L^{p'}(w)}.
\end{aligned}
\end{equation}
If $w \in A_1 \cap \RH_\sigma$, then
\[
\Lambda_{\fS, r, s, m}(f, gw) \le 2^{\frac{1}{p}}\Bigl(\frac{p}{p - r}\Bigr)^{\frac{1}{r}}\Bigl([w]_{A_1}\,[w]_{\RH_\sigma}\Bigr)^{\frac{1}{p}}\|f\|_{L^p(w)}\|g\|_{L^{p'}(w)}.
\]

- Assume $1 < r < s' < \infty$, set $\sigma_r := (s'/r)' = \frac{s'}{s' - r} > 1$, let $\theta_* \ge 0$ and $C_T < \infty$, and fix bounded compactly supported measurable $f$ and measurable $Tf \ge 0$. Suppose either \textup{(i)} $\theta_* = 0$ and for every nonnegative bounded compactly supported $\tilde{g}$ there exist $\omega_* \in \{0, 1, 2\}^d$, a $\frac{1}{2}$-sparse $\fS \subset \D^{(\omega_*)}$, and disjoint $F_Q \subseteq Q$ with $\int (Tf)\tilde{g} \le C_T\,\Lambda_{\fS, r, s, m}(f, \tilde{g})$, or \textup{(ii)} $\theta_* > 0$ and for every $\varepsilon' \in (0, 1]$ and $\tilde{g}$ there exist $\omega_*$, $\fS \subset \D^{(\omega_*)}$, and disjoint $F_Q \subseteq Q$ with $\int (Tf)\tilde{g} \le C_T(\varepsilon')^{-\theta_*}\Lambda_{\fS, r, s(1 + \varepsilon'), m}(f, \tilde{g})$. Then for every $w \in A_1 \cap \RH_{\sigma_r}$,
\begin{equation}
\|Tf\|_{L^{r, \infty}(w)} \lesssim_{d, r, s, \theta_*} C_T\,[w^{\sigma_r}]_{A_\infty}^{\frac{1}{r} + \theta_*}\,\Bigl([w]_{A_1}\,[w]_{\RH_{\sigma_r}}\Bigr)^{\frac{1}{r}}\,\|f\|_{L^r(w)}.
\end{equation}
Moreover, if $T$ (on bounded compactly supported measurable functions) is sublinear, positive-homogeneous, satisfies $Tf \le T(|f|)$ a.e., and obeys $T(|f|) \le \liminf_{n \to \infty} Tf_n$ a.e.\ whenever $0 \le f_n \uparrow |f|$ (all immediate for $\M_\E$ by monotone convergence on $\mathbb{S}^{d-1}$), and~(eq:msparse-weak) holds uniformly for all bounded indicators $f = \one_F$ with constant $K(w)$, then $\|Tf\|_{L^{r, \infty}(w)} \le \frac{r}{r - 1}K(w)\|f\|_{L^{r, 1}(w)}$ for all bounded compactly supported measurable $f$.

**Proof.** 
For~(1), set $a := p'/s > 1$ (so $\frac{s}{p}a' = \sigma$ and $\frac{1}{sa'} = \frac{1}{p\sigma}$). H\"older's inequality $(a, a')$ on $F_Q \cap \supp g$ gives $\avg{|g|w\one_{F_Q}}{Q, s} \le (|Q|^{-1}\int_{F_Q}|g|^{p'}w)^{1/p'}\avg{(w\one_{\supp g})^\sigma}{Q}^{1/(p\sigma)}$. Multiplying by $|Q|\avg{|f|}{Q, r}$, applying H\"older $(p, p')$ over $Q \in \fS$, and using pairwise disjointness of $\{F_Q\}$ yields
\begin{equation}
\begin{aligned}
\Lambda_{\fS, r, s, m}(f, gw)
&\le \Bigl(\sum_{Q \in \fS} |Q|\,\avg{|f|}{Q, r}^p\,\avg{(w\one_{\supp g})^\sigma}{Q}^{\frac{1}{\sigma}}\Bigr)^{\frac{1}{p}}\|g\|_{L^{p'}(w)} \\
&\le \Bigl(\sum_{Q \in \fS}|Q|\,\avg{|f|}{Q, r}^p\,\avg{w^\sigma}{Q}^{\frac{1}{\sigma}}\Bigr)^{\frac{1}{p}}\|g\|_{L^{p'}(w)}.
\end{aligned}
\end{equation}
Define for $t \ge 1$ the weighted dyadic averages and maximal operators
\[
\avg{|h|}{Q, u} := \frac{1}{u(Q)}\int_Q |h|u\,dx, \qquad
M_u^{\D'} h(x) := \sup_{\substack{Q \in \D' \\ x \in Q}} \avg{|h|}{Q, u}, \qquad
M_t^{\D'}\phi := \bigl(M^{\D'}(|\phi|^t)\bigr)^{\frac{1}{t}}.
\]
Let $\{E_Q\}_{Q \in \fS}$ be disjoint subsets with $E_Q \subseteq Q$ and $|E_Q| \ge \frac{1}{2}|Q|$, and put $h := |f|^r u^{-1}$ (so $\int h^\rho u = \|f\|_{L^p(w)}^p$). Then $|Q|\avg{|f|}{Q, r}^p\avg{w^\sigma}{Q}^{1/\sigma} \le [w]_{A_\rho}[w]_{\RH_\sigma}\avg{h}{Q, u}^\rho u(Q)$.

By monotone convergence, assume $\fS$ is finite. For every $R \in \fS$,
\[
\sum_{Q \in \fS,\, Q \subseteq R} u(Q) \le 2\int_R \MHL(u\one_R)\,dx \le 2[u]_{A_\infty} u(R).
\]
Applying this bound to the maximal cubes of $\{Q \in \fS : \avg{h}{Q, u} > \lambda\}$, integrating $\rho\lambda^{\rho-1}\,d\lambda$, and using $\|M_u^{\D'}\|_{L^\rho(u)} \le \rho' = \frac{p}{p - r}$ yields the first bound of~(eq:msparse-strong).

Using H\"older $(\rho', \rho)$ on $E_Q$ with $u^{(\rho-1)/\rho} w^{1/\rho} = 1$ gives $u(Q) \le 2^{\rho'}[w]_{A_\rho}^{1/(\rho-1)} u(E_Q)$, yielding the second bound of~(eq:msparse-strong). For $w \in A_1 \cap \RH_\sigma$, $\avg{w^\sigma}{Q}^{1/\sigma} \le [w]_{A_1}[w]_{\RH_\sigma}\operatorname{ess\,inf}_Q w$ bounds the summand by $2[w]_{A_1}[w]_{\RH_\sigma}\int_{E_Q}(M_r^{\D'}(|f|w^{1/p}))^p$, which sums via $\|M_r^{\D'}\|_{L^p(\R^d)} \le (\frac{p}{p - r})^{1/r}$.

For~(2), assume $\|f\|_{L^r(w)} > 0$, fix $\lambda > 0$ and $N \ge 1$, and set $E := \{x \in B(0, N) : Tf(x) > \lambda\}$ with $w(E) > 0$. Define
\[
\Lambda_0 := 2 \cdot 3^d[w]_{A_1}\,w(E)^{-1}\|f\|_{L^r(w)}^r, \qquad
\Omega_0 := \bigcup_{\omega \in \{0, 1, 2\}^d}\bigl\{M^{\D^{(\omega)}}(|f|^r) > \Lambda_0\bigr\}.
\]
On maximal cubes $P \in \mathscr{P}^{(\omega)}$ of $\{M^{\D^{(\omega)}}(|f|^r) > \Lambda_0\}$, we have $w(P) \le [w]_{A_1}\Lambda_0^{-1}\int_P |f|^r w$, so $w(\Omega_0) \le \frac{1}{2}w(E)$ and $E' := E \setminus \Omega_0$ obeys $w(E') \ge \frac{1}{2}w(E)$.

Set $v := w^{\sigma_r} \in A_1$ and $\varepsilon_1 := (2^{d + 11}[v]_{A_\infty})^{-1} \le 2^{-13}$, so $[v]_{\RH_{1 + \varepsilon_1}} \le 2$ by Hyt\"onen and P\'erez \cite[Theorem~2.3(a)]{HytonenPerez2013}. Put $q_s := s'$ and $\sigma := \sigma_r(1 + \varepsilon_1)$, so $[w]_{\RH_\sigma} \le 2^{1/\sigma_r}[w]_{\RH_{\sigma_r}}$.

In case~(i) ($\theta_* = 0$), set $\tilde{s} := s$, $\tilde{q} := q_s$, and define $p \in (r, q_s)$ by $(q_s/p)' = \sigma$, giving $\rho - 1 := \frac{p}{r} - 1 \ge \frac{\varepsilon_1}{2(\sigma_r - 1)}$. In case~(ii) ($\theta_* > 0$), set $c_0 := \min(\frac{1}{2}(q_s/r - 1), \frac{q_s}{4s}, 1)$, $\frac{1}{\tilde{q}} := \frac{1}{q_s}(1 + c_0\varepsilon_1)$ (so $\tilde{s} := \tilde{q}' = s(1 + \varepsilon')$ with $\varepsilon' \in [\frac{sc_0}{q_s}\varepsilon_1, \frac{2sc_0}{q_s}\varepsilon_1] \subset (0, 1]$), and define $p \in (r, \tilde{q})$ by $(\tilde{q}/p)' = \sigma$, giving $\rho - 1 \ge \frac{c_0}{4}\varepsilon_1$ and $\frac{\tilde{q}}{p} < \frac{2q_s}{r}$.

For $M \ge 1$, apply the hypothesis to $\tilde{g}_M := w\one_{E' \cap \{w \le M\}}$ to obtain $\D' := \D^{(\omega_*)}$ and $\fS \subset \D'$. Define $g_* := |f|^r\one_{(\bigcup \mathscr{P}^{(\omega_*)})^c} + \sum_{P \in \mathscr{P}^{(\omega_*)}} \avg{|f|^r}{P, 1}\one_P$ ($\|g_*\|_{L^\infty} \le 2^d\Lambda_0$); every $Q \in \fS$ meeting $E'$ satisfies $\avg{|f|}{Q, r}^r = \avg{g_*}{Q, 1}$.

Putting $W := M_\sigma^{\D'}(w\one_{E'})$, Kolmogorov's $L^{1/\sigma}$ inequality gives $M^{\D'} W \le (1 + \frac{\tilde{q}}{p})W$, and maximal-cube layer-cake integration yields $\int (M^{\D'}\phi)^\rho W \le \frac{2^\rho\rho}{\rho - 1}\int \phi^\rho(M^{\D'} W)$. By constancy of $W$ on each $P \in \mathscr{P}^{(\omega_*)}$ and $W \le 2^{1/\sigma_r}[w]_{\RH_{\sigma_r}}[w]_{A_1} w$ a.e., we obtain
\[
\int_{\R^d} g_*^\rho\,W\,dx \lesssim_d \bigl([w]_{A_1} w(E)^{-1}\|f\|_{L^r(w)}^r\bigr)^{\rho - 1}\,[w]_{\RH_{\sigma_r}}\,[w]_{A_1}\,\|f\|_{L^r(w)}^r.
\]

Inserting into the first inequality of~(eq:disjoint-pack) with $g = \one_{E' \cap \{w \le M\}}$, $\avg{(w\one_{E'})^\sigma}{Q}^{1/\sigma} \le \inf_{E_Q} W$, and $|Q| \le 2|E_Q|$ gives
\[
\int_{\R^d} (Tf)\,\tilde{g}_M\,dx \lesssim_{d, r, s, \theta_*} C_T\,\varepsilon_1^{-\theta_*}(\rho - 1)^{-\frac{1}{p}}\bigl([w]_{A_1}[w]_{\RH_{\sigma_r}}\bigr)^{\frac{1}{r}}\,w(E)^{1 - \frac{1}{r}}\|f\|_{L^r(w)}
\]
uniformly in $M$. Letting $M \to \infty$ (where the left-hand side is at least $\frac{1}{2}\lambda w(E)$) and $N \to \infty$ proves~(eq:msparse-weak).

For the restricted weak-type lift, layer-cake integration on $E_N := \{Tf > \lambda\} \cap B(0, N)$ ($w(E_N) < \infty$) gives $\int_{E_N} h\,dw \le \frac{r}{r - 1}\|h\|_{L^{r, \infty}(w)} w(E_N)^{1 - 1/r}$. Testing on any nonnegative simple function $f = \sum_k c_k\one_{E_k}$ ($c_k > 0$, nested $E_k$) yields
\[
\lambda w(E_N) \le \frac{r}{r - 1}\,K(w)\,w(E_N)^{1 - \frac{1}{r}}\|f\|_{L^{r, 1}(w)},
\]
and letting $N \to \infty$ gives $\|Tf\|_{L^{r, \infty}(w)} \le \frac{r}{r - 1} K(w)\|f\|_{L^{r, 1}(w)}$ on nonnegative simple functions.

For arbitrary bounded compactly supported $f$, taking simple $0 \le f_n := 2^{-n}\lfloor 2^n|f| \rfloor \uparrow |f|$ and applying Fatou's lemma to $\{Tf > \lambda\} \subseteq \bigcup_{m \ge 1}\bigcap_{n \ge m}\{Tf_n > \lambda - \varepsilon\}$ (up to a $w$-null set, as $w \in A_1 \subset L^1_{\mathrm{loc}}$) as $\varepsilon \downarrow 0$ completes the proof. (Notice that both $Tf \le T(|f|)$ and monotone lower semicontinuity are strictly necessary: $T_1 f := (-f)_+$ vanishes on indicators while failing on signed functions, and $T_2 f := 0$ on simple $f$ and $+\infty\cdot\one_{B(0, 1)}$ otherwise fails on non-simple bounded functions.)

To establish weight-class and characteristic-exponent sharpness in Corollary~(cor:weighted)(c)--(e), we build truncated $A_1$-factored weights $w = u_1^\alpha u_2^{-\beta}$ ($1 \le u_i \le M_i$) rather than radial power weights. Concentrating Coifman--Rochberg $A_1$ factors on the thin annulus and Knapp extremal pairs $(F_\delta, G_\delta)$ places $w$ inside $A_{p/r} \cap \RH_{(s'/p)'}$ while independently tuning $[w]_{A_{p/r}}$ and $[w]_{\RH_{(s'/p)'}}$ via $(\alpha, \beta)$.

**Lemma (Quantitative $A_1$-factorization bound).** 
Let $1 < \rho, \sigma < \infty$, $\alpha \in [\frac{1}{\sigma}, 1]$, $\beta \ge 0$, and let $u_1, u_2 \in A_1(\R^d)$ satisfy $1 \le u_i \le M_i$ a.e.\ ($M_i \ge 1$). Then $w := u_1^\alpha u_2^{-\beta}$ belongs to $\RH_\sigma$ (and to $A_\rho \cap \RH_\sigma$ whenever $\beta \ge \rho - 1$) with
\begin{equation}
[w]_{A_\rho} \le M_2^{\beta - (\rho - 1)}[u_1]_{A_1}^\alpha [u_2]_{A_1}^{\rho - 1} \quad (\beta \ge \rho - 1), \qquad [w]_{\RH_\sigma} \le M_1^{\alpha - \frac{1}{\sigma}}[u_1]_{A_1}^{\frac{1}{\sigma}}[u_2]_{A_1}^\beta \quad (\beta \ge 0).
\end{equation}

**Proof.** 
On any cube $Q$ with $m_i := \operatorname{ess\,inf}_Q u_i \ge 1$, $\alpha \in (0, 1]$ and $\frac{\beta}{\rho - 1} \ge 1$ give $\avg{w}{Q} \le m_2^{-\beta}\avg{u_1}{Q}^\alpha$ and $\avg{w^{-1/(\rho-1)}}{Q}^{\rho-1} \le m_1^{-\alpha} M_2^{\beta - (\rho-1)}\avg{u_2}{Q}^{\rho-1}$, yielding $[w]_{A_\rho}$. For all $\beta \ge 0$, $\alpha\sigma \ge 1$ gives $\avg{w^\sigma}{Q}^{1/\sigma} \le m_2^{-\beta} M_1^{\alpha - 1/\sigma}\avg{u_1}{Q}^{1/\sigma}$, while convexity of $t \mapsto t^{-\beta}$ gives $\avg{w}{Q} \ge m_1^\alpha\avg{u_2}{Q}^{-\beta}$, yielding $[w]_{\RH_\sigma}$.

**Proof (Proof of Corollary~(cor:weighted)).** 
For bounded compactly supported $f$ and measurable $g \ge 0$, applying Theorem~(thm:main) or Proposition~(prop:sharpness)(ii) to $\tilde{g}_N := \min(g, N)w\one_{\{|x| \le N,\, w \le N\}}$ and Theorem~(thm:weighted-msparse)(1) yields~(a) and the first bound of~(c) by monotone convergence and duality (setting $w \equiv 1$ recovers Stein \cite{Stein1976} and Bourgain \cite{Bourgain1986} by choosing $r \in (\max(\frac{d}{d-1}, \frac{d+1}{d-1}\frac{p}{p+1}), p)$ for $p \le r_4$ and $r \in (\max(r_4, \frac{p}{d}), p)$ for $p > r_4$).

For~(b), set $\sigma := (q_4/p)'$, $v := w^\sigma$, $\varepsilon_0 := \min((2^{d+11}[v]_{A_\infty})^{-1}, \frac{q_4 - p}{2q_4})$, and $\tilde{\sigma} := \sigma(1 + \varepsilon_0)$, so $[w]_{\RH_{\tilde{\sigma}}} \le 2^{1/\sigma}[w]_{\RH_\sigma}$ \cite[Theorem~2.3(a)]{HytonenPerez2013}; defining $\tilde{s} = s_4(1 + \varepsilon')$ by $(\tilde{s}'/p)' = \tilde{\sigma}$ gives $\varepsilon' \simeq_{d, p} \varepsilon_0$, and pairing Proposition~(prop:sharpness)(ii) with Theorem~(thm:weighted-msparse)(1) at $(r_4, \tilde{s})$ yields~(b).

For the upper bounds in~(c) and~(d), sliding $\tilde{r} \in (r, p) \setminus \{r_4\}$ close to $p$ along the boundary gives $[w]_{\RH_{\tilde{\sigma}}} \le [w]_{\RH_\sigma}^{s'/\tilde{s}'}$ and exponent $\upsilon_{\RH}^*(r, s, p) + \varepsilon$. The weak-type bounds at $p = r$ and $P_4$ follow from Theorem~(thm:weighted-msparse)(2) ($\theta_* = 0$ via Theorem~(thm:main); $\theta_* = \frac{d-1}{d^2+1}$ via Proposition~(prop:sharpness)(ii) on $L^{r_4}(w)$; and $\theta_* = 0$ via Theorem~(thm:corners)(b) and the restricted weak-type lift on $L^{r_4, 1}(w)$).

Similarly, the upper bound in~(d) follows from Theorem~(thm:corners)(c), Lemma~(lem:orlicz-lorentz)(ii), and Theorem~(thm:weighted-msparse)(2) ($\theta_* = 1 - 1/p_3$, restricted weak-type lift). Monotone truncations and $C_c(\R^d)$-density extend these bounds to general $f$ in $L^p(w)$, $L^r(w)$, $L^{r_4, 1}(w)$, or $L^{p_3, 1}(w)$ (and identically for $\M_\E$ in Theorem~(thm:fractal)(iv)--(v)).

We now prove all necessity and quantitative lower bounds in~(c)--(e). Recall Coifman and Rochberg \cite[Theorem~2]{CoifmanRochberg1980}: for $0 \le h \in L^1_{\mathrm{loc}}$ with $\MHL h < \infty$ a.e.\ and $\eta \in (0, 1)$, splitting $h = h\one_{3Q} + h\one_{\R^d \setminus 3Q}$ gives $[1 + (\MHL h)^{1-\eta}]_{A_1} \le 18^d \eta^{-1}$. On each critical boundary segment, select the extremal pair $(F_\delta, G_\delta) \subset B(0, 2)$ ($\delta \in (0, \frac{1}{64d}]$, $\dist(F_\delta, G_\delta) \ge \frac{1}{2}$, $|F_\delta| \simeq_d \delta^a$, $|G_\delta| \simeq_d \delta^b$, $T(\one_{F_\delta}) \gtrsim_d \delta^g$ on $G_\delta$, $\frac{a}{r} = \frac{b}{s'} + g$, and $pg + b - a > 0$) given by
\begin{align*}
(F_\delta, G_\delta) &= \bigl(\{1 - \delta \le |y| \le 1 + \delta\},\, B(0, \tfrac{\delta}{2})\bigr), & (a, b, g) &= (1, d, 0), \\
(F_\delta, G_\delta) &= \bigl([-\delta, \delta] \times [-\sqrt{\delta}, \sqrt{\delta}]^{d-1},\, [\tfrac{5}{4}, \tfrac{7}{4}] \times [-\tfrac{1}{4}\sqrt{\delta}, \tfrac{1}{4}\sqrt{\delta}]^{d-1}\bigr), & (a, b, g) &= \bigl(\tfrac{d+1}{2}, \tfrac{d-1}{2}, \tfrac{d-1}{2}\bigr), \\
(F_\delta, G_\delta) &= \bigl(B(0, \tfrac{\delta}{2}),\, \{1 - \tfrac{\delta}{4} \le |x| \le 1 + \tfrac{\delta}{4}\}\bigr), & (a, b, g) &= (d, 1, d - 1),
\end{align*}
corresponding respectively to $(P_1 P_4) \cup \{P_4\}$ for $\M$ (and $(P_1, P_3(0)) \cup \{P_3(0)\}$ for $\Mlac$), to $(P_4 P_3) \cup \{P_4\}$ for $\M$, and to $(P_3(0), P_2(0)) \cup \{P_3(0)\}$ for $\Mlac$.

Let $\rho := \frac{p}{r} > 1$, $\sigma := (s'/p)' > 1$, and $E(\alpha, \beta) := pg + b(1 - \alpha) - a(1 + \beta) = -(b(\alpha - \frac{1}{\sigma}) + a(\beta - (\rho - 1)))$. Whenever $(\alpha > \frac{1}{\sigma}, \beta \ge \rho - 1)$ or $(\alpha \ge \frac{1}{\sigma}, \beta > \rho - 1)$, we have $E(\alpha, \beta) < 0$. Setting $\delta_k := \frac{2^{-k}}{64d}$, $x_k := 2^{k^2}e_1$ ($k \ge 4$), $\eta := \frac{-E(\alpha, \beta)}{2(b\alpha + a\beta)} \in (0, \frac{1}{2})$, and
\[
h_1 := \sum_{k=4}^\infty |G_{\delta_k}|^{-1}\one_{G_{\delta_k} + x_k}, \qquad h_2 := \sum_{k=4}^\infty |F_{\delta_k}|^{-1}\one_{F_{\delta_k} + x_k}, \qquad u_i := 1 + (\MHL h_i)^{1-\eta} \in A_1,
\]
testing $T$ on $\one_{F_{\delta_k} + x_k}$ gives $L^p(u_1^\alpha u_2^{-\beta})$ norm ratio $\gtrsim \delta_k^{E(\alpha, \beta)/2} \to \infty$ (and identically at $P_3$ for $d \ge 3$ and $\alpha > \frac{d-2}{d-1}$ using Knapp pairs with $w = u_1^\alpha$ and $\eta := \frac{(d-1)\alpha - (d-2)}{2(d-1)\alpha}$, showing sharpness of $A_1 \cap \RH_{\sigma_3}$ in~(d)).

For the single-scale quantitative lower bounds, set $h_{1, \delta} := |G_\delta|^{-1}\one_{G_\delta}$, $h_{2, \delta} := |F_\delta|^{-1}\one_{F_\delta}$, $\eta_i := (\ln(e\|h_{i, \delta}\|_\infty))^{-1}$, and $u_{i, \delta} := 1 + (\MHL h_{i, \delta})^{1-\eta_i}$, and form $w_\delta := u_{1, \delta}^\alpha u_{2, \delta}^{-\beta}$. Testing $(\alpha, \beta) = (\frac{1}{\sigma}, \rho)$ and $(1, \rho - 1)$ in~(eq:a1-factor) forces $\upsilon_A \ge \frac{1}{p}$ and $\upsilon_{\RH} \ge \frac{1}{p}$.

Likewise, testing the edge pair at $\tilde{r} = p$ (where $\frac{a - pg}{b}$ equals $\frac{p}{\tilde{s}'_{\max}(p)}$ for $\M$ and $\frac{p}{\tilde{s}'_{\max,\mathrm{lac}}(p)}$ for $\Mlac$) with $w_\delta = u_{1, \delta} \in A_1$ at $(\alpha, \beta) = (1, 0)$ forces $\upsilon_{\RH} \ge \frac{s'}{p\,\tilde{s}'_{\max}(p)}$ for $\M$ (completing~(c)) and $\upsilon_{\RH} \ge \frac{s'}{p\,\tilde{s}'_{\max,\mathrm{lac}}(p)}$ for $\Mlac$.

For the multi-scale lower bound of $\Mlac$ on $(P_3(0), P_2(0))$, fix $K \ge 4$, $F := B(0, 1)$, and concentric shells $G_k := \{2^k - \frac{1}{4} \le |x| \le 2^k + \frac{1}{4}\}$ ($2 \le k \le K$), and set
\begin{align*}
\mu_1 &:= \sum_{k=2}^K 2^k\one_{G_k}, &
u_1 &:= 1 + (\MHL\mu_1)^{1 - 1/K}, \\
u_2(x) &:= (1 + |x|)^{-d(1 - 1/K)}, &
w_K &:= u_1^{1/\sigma}\,V \quad \bigl(V := u_2^{-(\rho - 1)}\bigr).
\end{align*}
Then $[u_1]_{A_1} \le 18^d K$, $[u_1^{1/\sigma}]_{A_1} \le 2 \cdot 18^d \frac{s'}{p}$, and $[u_2]_{A_1} \lesssim_d K$. On any cube $Q$, every $x$ in the farthest side-$\frac{1}{4}\ell(Q)$ corner subcube obeys $|x_a| \ge \frac{1}{2}|x^*_a|$ coordinatewise and hence $1 + |x| \ge \frac{1}{2}(1 + \sup_Q |y|)$, giving $[V]_{\RH_\infty} \le 4^d 2^{d(\rho - 1)}$ unconditionally. Thus $[w_K]_{A_\rho} \lesssim K^{\rho - 1}$, $[w_K]_{\RH_\sigma} \lesssim K^{1/\sigma}$, $w_K \lesssim 1$ on $F$, and the identity $-p(d - 1) + (d - 1) + \frac{1}{\sigma} + d(\rho - 1) = 0$ yields $\|\Mlac\one_F\|_{L^p(w_K)}^p \gtrsim K - 1$, forcing $(\rho - 1)\upsilon_A + \frac{1}{\sigma}\upsilon_{\RH} \ge \frac{1}{p}$.

Finally, for the power weight $w_a(x) := |x|^a$ ($p > \frac{d}{d-1}$, $a \in (1 - d, (d - 1)p - d)$, $\eta := (d - 1)p - d - a > 0$), testing $f_\eta(y) := |y|^{-(d-1) + 2\eta/p}\one_{\{|y| \le 1/2\}}$ (approximated by $f_{\eta, \varepsilon} := f_\eta\one_{\{|y| \ge \varepsilon\}} \uparrow f_\eta$) at $t = |x|$ on $B(0, \frac{1}{4}) \setminus \{0\}$ gives $\M f_\eta(x) \ge c_d(\eta) f_\eta(x)$, where substituting $u = \sin(\theta/2)$ evaluates
\[
c_d(\eta) = \frac{\Gamma(d/2)}{2\sqrt{\pi}}\,2^{\frac{2\eta}{p}}\,\frac{\Gamma(\eta/p)}{\Gamma(\eta/p + \frac{d - 1}{2})},
\]
while $\|f_\eta\|_{L^p(w_a; B(0, 1/4))}/\|f_\eta\|_{L^p(w_a; B(0, 1/2))} = 2^{-\eta/p}$, giving $\|\M\|_{L^p(w_a)} \ge \frac{c_d\,p}{(d - 1)p - d - a}$.

## Unified Extension to Fractal and Lacunary Quadrilaterals

Throughout this section, let $d \ge 2$, $0 \le \mu \le \alpha \le 1$, and let $\E \subseteq (0, \infty)$ be nonempty (noting $\M^\alpha_{\mathrm{unif}}(\E) \le \mathcal{A}^\alpha_{\mathrm{unif}}(\E)$). Because Propositions~(prop:recursion), (prop:density), and~(prop:schur), Lemma~(lem:collinear), and Lemma~(lem:slot1-lorentz) were already formulated for arbitrary nonempty $\E \subseteq (0, \infty)$, every scale-uniform fractal generator obeying~(eq:single-scale-gen) enters directly.

### Open edges \texorpdfstring{$(P_1, P_4(\alpha))$
{(P1,P4(alpha))} and \texorpdfstring{$(P_4(\alpha), P_3(\mu))$}{(P4(alpha),P3(mu))}}

**Lemma (Locally constant passage; cf.\ {\cite[Lemma~2.4).** {LRZZ2025}}]
Let $1 \le q < \infty$, $m \ge 1$, $E \subseteq [\frac{1}{2}, 1]$, and let $E(2^{-m}) \subset E$ be a maximal $2^{-m}$-separated subset. For all $g \in L^q(\R^d)$ with $\supp\widehat{g} \subseteq \{\frac{5}{4}2^m \le |\xi| \le \frac{7}{2}2^m\}$,
\begin{equation}
\Bigl\|\sup_{t \in E} |e^{\pm it\sqrt{-\Delta}} g|\Bigr\|_{L^q(\R^d)} \lesssim_d \Bigl(\sum_{t_\nu \in E(2^{-m})} \|e^{\pm it_\nu\sqrt{-\Delta}} g\|_{L^q(\R^d)}^q\Bigr)^{\frac{1}{q}}.
\end{equation}

**Proof.** 
For each $t \in E$, pick $t_\nu \in E(2^{-m})$ with $|t - t_\nu| \le 2^{-m}$. Expanding $e^{\pm i 2^m(t - t_\nu)|\eta|}\widetilde{\psi}(\eta)$ in a $6\pi$-periodic Fourier series $\sum_{\mathbf{k} \in \Z^d} d_{\mathbf{k}}(t - t_\nu) e^{i\frac{1}{3}\mathbf{k}\cdot\eta}$ with $|d_{\mathbf{k}}| \lesssim_d (1 + |\mathbf{k}|)^{-2d}$, bounding $\max_{t_\nu}$ by the $\ell^q$ norm, and applying Minkowski's inequality in $L^q(\R^d)$ yields~(eq:loc-const).

**Lemma (Scale-uniform fractal decay generators).** 
Let $d \ge 2$ and let $\E \subseteq (0, \infty)$ be nonempty.

- Let $0 < \alpha \le 1$ and $A_\alpha := \mathcal{A}^\alpha_{\mathrm{unif}}(\E) < \infty$. Set $\frac{1}{p(q)} := 1 - \frac{d - 1 + 2\alpha}{(d - 1)q}$, $\beta(q) := \frac{d}{q} - \frac{1}{p(q)}$, $q_{p=2}(\alpha) := \frac{2(d - 1 + 2\alpha)}{d - 1}$, $q_{\max}(\alpha) := \frac{d^2 + 2\alpha - 1}{d - 1}$, and define
\[
q_{\mathrm{lo}}(d, \alpha) := \begin{cases}
\dfrac{2(d - 1 + 2\alpha)^2 - 4\alpha^2}{(d - 1)(d - 1 + 2\alpha)}, & d \in \{2, 3\}, \\[10pt]
\dfrac{2\bigl((2 - \alpha)d^2 + (12\alpha - 2\alpha^2 - 4)d + (10\alpha^2 - 11\alpha + 2)\bigr)}{(d - 1)\bigl((2 - \alpha)d + 7\alpha - 2\bigr)}, & d \ge 4.
\end{cases}
\]
Then $q_{\mathrm{lo}}(d, \alpha) < \min(q_{p=2}(\alpha), q_{\max}(\alpha))$. For every $q$ satisfying $q_{\mathrm{lo}}(d, \alpha) < q < q_{\max}(\alpha)$ and $q \le q_{p=2}(\alpha)$ (including $q = q_{p=2}(\alpha)$ whenever $d \ge 3$), we have $2 \le p(q) < q < \infty$, $\beta(q) > 0$, $W(p(q), q, \beta(q)) = P_4(\alpha)$ by~(eq:vertex-map), and for all $m \ge 1$,
\[
\sup_{R > 0}\Bigl\|\sup_{t \in \E_R} |A_t\cP_m h|\Bigr\|_{L^q(\R^d)} \lesssim_{d, \alpha, q, A_\alpha} 2^{-m\beta(q)}\,\|h\|_{L^{p(q)}(\R^d)}.
\]

- Let $0 \le \mu \le 1$, $(d, \mu) \neq (2, 1)$, and $M_\mu := \M^\mu_{\mathrm{unif}}(\E) < \infty$. At $p = q = 2$ and $\beta_* := \frac{d - 1 - \mu}{2} > 0$, $\sup_{R > 0}\|\sup_{t \in \E_R}|A_t\cP_m h|\|_{L^2} \lesssim_d M_\mu^{1/2} 2^{-m\beta_*}\|h\|_{L^2}$ and $W(2, 2, \beta_*) = P_3(\mu)$.

**Proof.** 
For~(i), let $\tilde{q}_\ast(\alpha) := \frac{2(d - 1 + 2\alpha)^2 - 4\alpha^2}{(d - 1)(d - 1 + 2\alpha)}$. Direct algebra gives
\begin{align*}
q_{p=2}(\alpha) - \tilde{q}_\ast(\alpha) &= \frac{4\alpha^2}{(d - 1)(d - 1 + 2\alpha)} > 0, \\
q_{\max}(\alpha) - \tilde{q}_\ast(\alpha) &= \frac{(d - 1)^2 + 2\alpha(d - 2)}{d - 1 + 2\alpha} > 0, \\
q_{\max}(\alpha) - q_{p=2}(\alpha) &= \frac{(d - 1)^2 - 2\alpha}{d - 1} > 0 \qquad (d \ge 3), \\
\tilde{q}_\ast(\alpha) - q_{\mathrm{lo}}(d, \alpha) &= \frac{4\alpha^3(d - 3)}{(d - 1)(d - 1 + 2\alpha)\bigl((2 - \alpha)d + 7\alpha - 2\bigr)} > 0 \qquad (d \ge 4),
\end{align*}
with $p(q)$ and $\beta(q)$ strictly decreasing in $q$ ($\beta(q_{\max}(\alpha)) = 0$, $p(q_{p=2}(\alpha)) = 2$).

For $E = \E_R \subset (\frac{1}{2}, 1]$, the rescaled set $\E' := 2 E(2^{-m}) \subset (1, 2]$ obeys $\tilde{\mathcal{A}}_\alpha(\E'; 2^{-m}) \le 2^\alpha A_\alpha$ uniformly in $R > 0$ and $m \ge 1$. Combining~(eq:halfwave), Lemma~(lem:loc-const), and Lee, Roncal, Zhang, and Zhao \cite[Theorem~1.4 and Proposition~3.1 for $q > \tilde{q}_\ast(\alpha)$; \S 3.3 and Remark~3.8 for $d \ge 4$]{LRZZ2025} (via Heo, Nazarov, and Seeger \cite{HNS2011} and Heo and Yang \cite{HeoYang2011}) yields the scale-uniform decay $2^{-m\beta(q)}$, and $W(p(q), q, \beta(q)) = P_4(\alpha)$ identically.

Part~(ii) combines~(eq:halfwave), Lemma~(lem:loc-const) at $q = 2$, Plancherel, and $\#\E_R(2^{-m}) \le M_\mu 2^{\mu m}$.

**Proof (Proof of Theorem~(thm:fractal)(i)--(ii)).** 
On $(P_1, P_4(\alpha))$ (along $P(u) = (u, 1 - \frac{1}{d}u)$), straddling by $W_- = P_1$ and $W_+ = P_4(\alpha)$ (Lemma~(lem:fractal-gen)(i) for $\alpha > 0$, or Lemma~(lem:fractal-gen)(ii) at $\mu = 0$ since $P_4(0) = P_3(0)$) closes~(eq:level-sum) via Lemma~(lem:collinear) and Proposition~(prop:recursion)(a); when $\mu = 0 < \alpha \le 1$, $P_4(\alpha)$ lies strictly inside $(P_1, P_3(0))$. On $(P_4(\alpha), P_3(\mu))$ ($\alpha > 0$), if $(d, \mu) = (2, 1)$ then $\M_\E \le \M$ and Theorem~(thm:main) applies; otherwise $(d, \mu) \neq (2, 1)$ and straddling by $W_- = P_4(\alpha)$ (Lemma~(lem:fractal-gen)(i)) and $W_+ = P_3(\mu)$ (Lemma~(lem:fractal-gen)(ii)) closes~(eq:level-sum) via Lemma~(lem:collinear) and Proposition~(prop:recursion)(a).

### Open edge \texorpdfstring{$(P_3(\mu), P_2(\mu))$
{(P3(mu),P2(mu))} for \texorpdfstring{$0 \le \mu < 1$}{0 <= mu < 1}}

Along the edge $(P_3(\mu), P_2(\mu))$, we need $L^p$ decay for $1 + \frac{\mu}{d - 1} < p < 2$. Because weak-$(1, 1)$ bounds incur an extra $(1 + m')$ logarithmic factor at $\mu = 0$, we instead prove a log-free $H^1 \to L^{1, \infty}$ estimate for moment-matched smooth radial kernels $K_{2^{m'}}$ via Seeger and Wright's decomposition \cite{SeegerWright2011} (cf.\ Choudhary, Li, Liang, and Shen \cite{CLLS2025}) and a unified shell-volume stopping time, then interpolate between $H^1$ and $L^2$.

Fix a nonnegative even $\phi_0 \in C_c^\infty((-1, 1))$ with $\int_\R \phi_0 = 1$, put $a_\ell := \frac{\ell}{4d}$ for $\ell = 1, \dots, d$, and set $\rho_\ell(u) := a_\ell^{-1}\phi_0(u/a_\ell) \in C_c^\infty((-\frac{1}{4}, \frac{1}{4}))$. Invertibility of the Vandermonde matrix $((a_\ell^2)^j)_{0 \le j < d,\, 1 \le \ell \le d}$ yields an even $\rho = \sum_{\ell=1}^d c_\ell \rho_\ell \in C_c^\infty((-\frac{1}{4}, \frac{1}{4}))$ with $\int_\R \rho = 1$ and $2d - 1$ vanishing moments ($\int_\R u^m\rho(u)\,du = 0$ for $1 \le m \le 2d - 1$). Because $2d - 1 \ge d - 1$, these vanishing moments guarantee $\int_{\R^d} K_N = 1$ (canceling the zeroth-order $\widehat{\sigma}(\zeta)$ term in $\widehat{D_{m'}}$) and make the low-frequency Taylor remainder $2^{-2dm'}|\zeta|^{2d - (d-1)/2}$ grow geometrically with $|\zeta| \le 2^{m'}$ up to $O(2^{-m'(d-1)/2})$ at $|\zeta| \simeq 2^{m'}$, matching the high-frequency decay in Lemma~(lem:diff-lp).

For $N \ge 2$, define $K_N(x) := |\mathbb{S}^{d-1}|^{-1} N\rho(N(|x| - 1)) \in C_c^\infty(\R^d)$ (supported in $\{\frac{7}{8} \le |x| \le \frac{9}{8}\}$ with $\int_{\R^d} K_N = 1$) and its $L^1$-normalized dilate $K_{t, N}(x) := t^{-d} K_N(x/t)$, obeying $|K_{t, N}(x)| \lesssim_d N t^{-d}\one_{\{||x| - t| \le t/(4N)\}}$. For $m' \ge 1$, set $D_{m'} := K_{2^{m'+1}} - K_{2^{m'}}$, $D_{t, m'}(x) := t^{-d} D_{m'}(x/t)$, and
\[
\widetilde{M}_\E^{(m')} f(x) := \sup_{t \in \E} |(K_{t, 2^{m'}} * f)(x)|, \qquad \Delta_\E^{(m')} f(x) := \sup_{t \in \E} |(D_{t, m'} * f)(x)|.
\]

**Lemma (Log-free fractal $H^1 \to L^{1, \infty}$ bound).** 
Let $d \ge 2$, $0 \le \mu < 1$, and $M_\mu := \M^\mu_{\mathrm{unif}}(\E) < \infty$ ($M_\mu \ge 1$). For every $m' \ge 1$ and $f \in H^1(\R^d)$, $\|\widetilde{M}_\E^{(m')} f\|_{L^{1, \infty}(\R^d)} \lesssim_{d, \mu} M_\mu\,2^{\mu m'}\,\|f\|_{H^1(\R^d)}$.

**Proof.** 
Write $\widetilde{\E}_k := \E \cap (2^{k-1}, 2^k]$ ($k \in \Z$). In polar coordinates ($s := 1 + \frac{u}{N} \in [\frac{7}{8}, \frac{9}{8}]$), stationary phase on $\widehat{\sigma}$ gives $|\widehat{K_N}(\zeta)| \lesssim_d (1 + |\zeta|)^{-(d-1)/2}$ and $|\zeta\cdot\nabla\widehat{K_N}(\zeta)| \lesssim_d |\zeta|(1 + |\zeta|)^{-(d-1)/2}$, while integrating $e^{\pm i(1 + u/N)|\zeta|}$ by parts twice in $u$ for $|\zeta| \ge N$ yields
\begin{equation}
|\widehat{K_N}(\zeta)| + |\zeta|^{-1}|\zeta\cdot\nabla\widehat{K_N}(\zeta)| \lesssim_d N^2\,|\zeta|^{-\frac{d + 3}{2}} \qquad (|\zeta| \ge N).
\end{equation}
Splitting $K_{2^{m'}} = \varphi_0 + \nu_{m'}$ ($\varphi_0 \in \mathcal{S}$, $\widehat{\varphi_0}(0) = 1$) and applying one-dimensional Sobolev across at most $2^\mu M_\mu 2^{\mu\max(0, r)}$ intervals of length $2^{k - 1 - \max(0, r)}$ covering $\widetilde{\E}_k$ on each frequency shell $\cP_{r - k} h$ ($d - 1 - \mu > 0$) yields $\|\widetilde{M}_\E^{(m')} h\|_{L^2} \lesssim_{d, \mu} M_\mu^{1/2}\|h\|_{L^2}$ uniformly in $m' \ge 1$.

Now let $f \in H^1(\R^d) \cap L^2(\R^d)$. By Seeger and Wright \cite{SeegerWright2011} (see Choudhary, Li, Liang, and Shen \cite[Theorems~3.3--3.4]{CLLS2025}), there exist $\varphi \in C_c^\infty(B(0, 1))$ with vanishing moments up to order $2d$ (writing $\varphi_j(x) := 2^{-jd}\varphi(2^{-j}x)$, so $|\widehat{\varphi}(u)|^2 \lesssim_d \min(|u|^{d-1}, |u|^d)$ and $\sum_L |\widehat{\varphi}(2^L\xi)|^2 \lesssim_d 1$) and a decomposition $f = \sum_{\kappa \in \Z}\sum_{W \in \mathcal{W}_\kappa^+} b_W$ with $\supp b_W \subseteq 20W$ (side length $\ell(W) = 2^{s(W)}$), $b_W = \sum_{j \le s(W)} \varphi_j * \varphi_j * b_{W, j}$, and $\{b_{W, j}\}_{\kappa, W}$ pairwise disjointly supported in $W$ for each $j$.

Moreover, $\gamma_{W, \kappa} := (\sum_{j \le s(W)} \|b_{W, j}\|_{L^2}^2)^{1/2} > 0$ obeys $\|b_W\|_{L^2} \lesssim_d \gamma_{W, \kappa}$, $\sum_{\kappa, W} \gamma_{W, \kappa}^2 \lesssim_d \|f\|_{L^2}^2$, and $\sum_{\kappa, W} |W|^{1/2}\gamma_{W, \kappa} \lesssim_d \|f\|_{H^1}$. Fix $\lambda > 0$ and define
\[
V(W, k) := 2^{k(d - 1)}\max\bigl(2^{s(W)},\, 2^{k - m'}\bigr),
\]
so $V(W, k + 1) \ge 2 V(W, k)$ and $|W|/V(W, k) = \min(2^{(s(W) - k)(d-1)}, 2^{m'}2^{(s(W) - k)d})$. Let $\widetilde{\tau}(W)$ be minimal with $V(W, \widetilde{\tau}(W)) \ge \lambda^{-1}|W|^{1/2}\gamma_{W, \kappa}$, and set $\tau(W) := \max(\widetilde{\tau}(W), s(W))$.

We separate three scale regimes. For small scales ($k \le s(W)$), $\supp(K_{t, 2^{m'}} * b_W) \subseteq 30W$ and the uniform $L^2$ bound give $L^1$ norm $\lesssim_{d, \mu} M_\mu^{1/2}\|f\|_{H^1}$. For intermediate exceptional shells ($s(W) < k \le \tau(W)$), covering $\widetilde{\E}_k$ at scale $\rho_k := \max(2^{s(W) - k}, 2^{-m'})$ by at most $M_\mu 2^{\mu m'}$ intervals confines $\supp(K_{t, 2^{m'}} * b_W)$ to at most $M_\mu 2^{\mu m'}$ shells of volume $\lesssim_d V(W, k)$, which sum geometrically in $k \le \tau(W)$ to $\lesssim_d \lambda^{-1} M_\mu 2^{\mu m'}\|f\|_{H^1}$.

For large scales ($k > \tau(W)$), write $L = s(W) - n < k$ ($n \ge 0$), define $G_{L, n, k}$ as the sum of $b_{W, L}$ over all $\kappa \in \Z$ and $W \in \mathcal{W}_\kappa^+$ with $s(W) = L + n$ and $\tau(W) < k$, and decompose
\[
I_{n, k}(\cdot, t) := \sum_{L < k} \varphi_L * \varphi_L * K_{t, 2^{m'}} * G_{L, n, k} = S_{m' - k + 1} I_{n, k}(\cdot, t) + \sum_{j=1}^\infty \cP_{m' + j - k} I_{n, k}(\cdot, t).
\]
Applying one-dimensional Sobolev and Plancherel on $S_{m' - k + 1}$ (at most $2^\mu M_\mu 2^{\mu m'}$ intervals) and on $\cP_{m' + j - k}$ (at most $2^\mu M_\mu 2^{\mu(m' + j)}$ intervals together with~(eq:KN-decay), decaying as $2^{-j(3 - \mu)}$), Minkowski over $j \ge 1$, disjointness of $\{b_{W, L}\}$, and the bound
\[
\min\bigl(2^{(L - k)(d - 1)},\, 2^{m'} 2^{(L - k)d}\bigr) \le 2^{-n(d - 1)}\,\frac{|W|}{V(W, k)}
\]
yields $\sum_k \|\sup_{t \in \widetilde{\E}_k} |I_{n, k}|\|_{L^2}^2 \lesssim_d M_\mu 2^{\mu m'} 2^{-n(d-1)}\lambda\|f\|_{H^1}$. Summing $n \ge 0$, applying Chebyshev's inequality, and passing from $H^1 \cap L^2$ to $H^1$ via density and Fatou's lemma completes the proof.

**Lemma (Fractal $L^p$ decay for dyadic kernel differences).** 
Let $d \ge 2$, $0 \le \mu < 1$, and $M_\mu := \M^\mu_{\mathrm{unif}}(\E) < \infty$. For every $1 < p \le 2$ and $m' \ge 1$, $\|\Delta_\E^{(m')} f\|_{L^p(\R^d)} \lesssim_{d, p, \mu} M_\mu^{1/p} 2^{-m'\beta(p, \mu)}\|f\|_{L^p(\R^d)}$ where $\beta(p, \mu) := (d - 1)(1 - \frac{1}{p}) - \frac{\mu}{p}$. Consequently, for every $p \in (1 + \frac{\mu}{d - 1}, 2]$, $N \in [2^{m_0 - 1}, 2^{m_0})$ ($m_0 \ge 1$), and bounded compactly supported $f$, the remainder $\mathcal{H}_{2^{m_0}, \E} f := \sup_{t \in \E} |A_t f - K_{t, 2^{m_0}} * f|$ obeys $\|\mathcal{H}_{2^{m_0}, \E} f\|_{L^p(\R^d)} \lesssim_{d, p, \mu} M_\mu^{1/p} N^{-\beta(p, \mu)}\|f\|_{L^p(\R^d)}$.

**Proof.** 
Lemma~(lem:h1-weak) gives $\|\Delta_\E^{(m')} f\|_{L^{1, \infty}} \lesssim_{d, \mu} M_\mu 2^{\mu m'}\|f\|_{H^1}$. On $L^2$, for $|\zeta| \le 2^{m'}$, Taylor expansion of $s \mapsto s^{d-1}\widehat{\sigma}(s\zeta)$ and $s^d\partial_s\widehat{\sigma}(s\zeta)$ around $s = 1$ to order $2d$ cancels the zeroth-order $\widehat{\sigma}(\zeta)$ term (since $\int K_{2^{m'+1}} = \int K_{2^{m'}} = 1$) and, via the $2d - 1$ vanishing moments of $\rho$, bounds $|\widehat{D_{m'}}(\zeta)| + (1 + |\zeta|)^{-1}|\zeta\cdot\nabla\widehat{D_{m'}}(\zeta)|$ by $\lesssim_d 2^{-2dm'}\max(|\zeta|^2, |\zeta|^{2d - (d-1)/2})$.

For $|\zeta| > 2^{m'}$, the same sum is $\lesssim_d 2^{2m'}|\zeta|^{-(d+3)/2}$: on the annulus $2^{m'} < |\zeta| < 2^{m'+1}$, $K_{2^{m'}}$ obeys~(eq:KN-decay) while $K_{2^{m'+1}}$ obeys the stationary-phase bound $(1 + |\zeta|)^{-(d-1)/2} \simeq_d 2^{2m'}|\zeta|^{-(d+3)/2}$ from the proof of Lemma~(lem:h1-weak), and for $|\zeta| \ge 2^{m'+1}$ the estimate~(eq:KN-decay) applies to both terms. One-dimensional Sobolev and Plancherel then yield $\|\Delta_\E^{(m')} f\|_{L^2} \lesssim_{d, \mu} M_\mu^{1/2} 2^{-m'(d-1-\mu)/2}\|f\|_{L^2}$.

Splitting $\Delta_\E^{(m')}(f_0 + f_1) = \min(\Delta_\E^{(m')} f, \Delta_\E^{(m')} f_0) + (\Delta_\E^{(m')} f - \Delta_\E^{(m')} f_0)_+$ transfers Peetre's $K$-functional from $(H^1, L^2)$ to $(L^{1, \infty}, L^2)$, so the real interpolation theorem of Fefferman, Rivi\`ere, and Sagher \cite{FRS1974} yields the decay $2^{-m'\beta(p, \mu)}$. Approximating bounded compactly supported $f$ by $\phi_n \in C_c^\infty$ in $L^p \cap L^{p_0}$ via~(eq:single-scale-lp0), telescoping $\mathcal{H}_{2^{m_0}, \E}\phi_n \le \sum_{m' \ge m_0}\Delta_\E^{(m')}\phi_n$, and applying Fatou's lemma finish the proof.

**Proof (Proof of Theorem~(thm:fractal)(iii)).** 
Set $p_{\mathrm{cr}}(\mu) := 1 + \frac{\mu}{d - 1}$. For $p \in (p_{\mathrm{cr}}(\mu), 2]$, $N \in [2^{m_0 - 1}, 2^{m_0})$, and $F \subseteq 3S$, $G \subseteq S$ obeying $|F \cap B(x, u)| \le \delta_F u^d$, the pointwise bound $|K_{t, 2^{m_0}} * \one_F| \lesssim_d N\delta_F$ and Lemma~(lem:diff-lp) yield $\int_G T_{S, \E}^{\cG_S}\one_F \lesssim N\delta_F|G| + N^{-\beta(p, \mu)}|F|^{1/p}|G|^{1 - 1/p}$. Thus
\[
W(p) := W\bigl(p, p, \beta(p, \mu)\bigr) = \Bigl(\frac{(d - 1)p - (d - 2 + \mu)}{dp - d - \mu + 1},\, \frac{dp - d - \mu}{dp - d - \mu + 1}\Bigr)
\]
satisfies~(eq:master-level) along the line $P(u) = (u, \frac{d - \mu}{1 - \mu} - \frac{d}{1 - \mu}u)$, which connects $P_3(\mu) = W(2)$ to $P_2(\mu) = \lim_{p \downarrow p_{\mathrm{cr}}(\mu)} W(p)$ with $W_1'(p) < 0$. Straddling any point $(\frac{1}{r}, \frac{1}{s})$ on $(P_3(\mu), P_2(\mu))$ by $W_- = W(2)$ and $W_+ = W(p_1)$ with $p_1$ near $p_{\mathrm{cr}}(\mu)$ closes~(eq:level-sum) via Lemma~(lem:collinear) and Proposition~(prop:recursion)(a). Applying Theorem~(thm:weighted-msparse)(1) at $w \equiv 1$ and interpolating with $L^\infty$ recovers the $L^p$ bound $\|\M_\E f\|_{L^p} \lesssim \|f\|_{L^p}$ for all $p > p_{\mathrm{cr}}(\mu)$ of Seeger, Wainger, and Wright \cite{SWW1995}.

### Critical corners \texorpdfstring{$P_3(0)$
{P3(0)}, \texorpdfstring{$P_3(\mu)$}{P3(mu)}, and \texorpdfstring{$P_4(\alpha)$}{P4(alpha)}}

At the fractal corners $P_3(\mu)$ and $P_4(\alpha)$ ($\alpha < 1$), Lee--Zhao bilinear off-diagonal decay is unavailable; nevertheless, linear $m$-grouping with H\"older's inequality $(p, p')$ across the $O(j)$ active annuli (Lemma~(lem:linear-cone)) still lowers the total logarithmic exponent below $1$ to $\frac{1}{1 + \beta_*}$. At $P_3(0)$, bounded scale multiplicity $M_0 < \infty$ at $p = q = 2$ supplies direct Plancherel $m$-orthogonality (Lemma~(lem:planch-orth)) without invoking Lee and Zhao \cite{LeeZhao2026}.

**Lemma (Linear frequency-grouping sub-unit log cone bound).** 
Let $2 \le p \le q < \infty$, $\beta_* > 0$, $(1/r_*, 1/s_*) := W(p, q, \beta_*)$ obey~(eq:single-scale-gen), $0 < c_1 < c_2 < \infty$, and $\tilde{\kappa} := \frac{1}{1 + \beta_*} \in (0, 1)$. Under Lemma~(lem:goodcube) on $Q_0 = [0, 1)^d$ for $(\Phi_{r_*, \eta_1}, \Phi_{s_*, \eta_2})$ with $\eta_1 = \theta\tilde{\kappa} r_*$ and $\eta_2 = (1 - \theta)\tilde{\kappa} s_*$ ($\theta \in [0, 1]$),
\[
\sum_{j=0}^\infty 2^j \int_{G_j} T_{Q_0, \E}^{\cG_{Q_0}}\Bigl(\sum_{c_1 j \le i \le c_2 j} 2^i\one_{F_i}\Bigr)\,dx \lesssim_{d, p, \beta_*, A, c_1, c_2} 1
\]
uniformly in $\theta \in [0, 1]$.

**Proof.** 
Skip $j$ with $I_j = [c_1 j, c_2 j] \cap \Z_{\ge 0} = \emptyset$. For remaining $j \ge 0$, Lemma~(lem:bilinear)(c) bounds the low-pass part by $\lesssim \widetilde{Y}_j$ and supplies~(eq:cone-energy), with $m_+(j) - m_-(j) + 1 \le (r_* - 1)(c_2 - c_1)j + 2$ where $m_\pm(j)$ are the extrema of $m(i, j)$ over $i \in I_j$.

On the high-pass part, applying the triangle inequality over $m \ge m_-(j)$ and the linear estimate of Section~(sec:density) per $h_{j, m}$ yields $2^j \delta_{G_j}^{1/p - 1/q}|G_j|^{1 - 1/p}\sum_{m \ge m_-(j)} B_m^{1/p}$ with $B_m := 2^{-pm\beta_*}\|h_{j, m}\|_{L^p}^p$. Applying H\"older $(p, p')$ on $[m_-(j), m_+(j)]$ (costing $(1 + j)^{1 - 1/p}$) and summing geometrically on $m > m_+(j)$ (where $h_{j, m} = f^{(j)}$) together with~(eq:cone-energy) yields $(1 + j)$-exponent $1 - \frac{1}{p} - (1 + \beta_*)\tilde{\kappa} = -\frac{1}{p}$, which sums over $j \ge 0$ via H\"older $(p', p)$ and $\sum_{c_1 j \le i \le c_2 j}(1 + j)^{-1} \le 1 + \ln(c_2/c_1)$.

**Lemma (Plancherel $m$-orthogonality at bounded multiplicity).** 
Let $d \ge 2$ and assume $M_0 := \M^0_{\mathrm{unif}}(\E) < \infty$. For any $M \ge 2$ and any $\{h_m\}_{m=1}^{M-1} \subset L^2(\R^d)$ independent of $k \ge 0$, define
\[
\mathcal{I}_k(x) := \sup_{t \in \E \cap (2^{-k-1}, 2^{-k}]} \Bigl|\sum_{m=1}^{M-1} A_t\cP_{k+m} h_m(x)\Bigr|.
\]
Then
\begin{equation}
\sum_{k=0}^\infty \|\mathcal{I}_k\|_{L^2(\R^d)}^2 \lesssim_d M_0 \sum_{m=1}^{M-1} 2^{-m(d - 1)}\,\|h_m\|_{L^2(\R^d)}^2.
\end{equation}

**Proof.** 
Because $\#(\E \cap (2^{-k-1}, 2^{-k}]) \le M_0$, $\mathcal{I}_k^2 \le \sum_{t \in \E \cap (2^{-k-1}, 2^{-k}]} |\sum_{m=1}^{M-1} A_t\cP_{k+m} h_m|^2$. At each $\xi \neq 0$, at most two integers $m$ satisfy $\frac{5}{4}2^{k+m} \le |\xi| \le \frac{7}{2}2^{k+m}$, where $|\widehat{\sigma}(t\xi)| \lesssim_d 2^{-m(d-1)/2}$; Plancherel's theorem and $\sum_{k=0}^\infty |\psi(2^{-(k+m)}\xi)|^2 \le 2$ give~(eq:planch-orth).

**Proof (Proof of Theorem~(thm:fractal)(iv)--(v)).** 
For~(iv) at $P_3(0)$, recall $p_d = \frac{d + 1}{d}$, $M_0 < \infty$, $c_1 := \frac{1}{d}$, $c_2 := d$, and $W(2, 2, \frac{d - 1}{2}) = P_3(0)$, work on $Q_0 = [0, 1)^d$ under Lemma~(lem:goodcube) ($\alpha_0 = \beta_0 = 1$), and write $T_{Q_0, \E} := T_{Q_0, \E}^{\cG_{Q_0}}$. The region $0 \le i < c_1 j$ contributes at most $2\sum_j \widetilde{Y}_j$, and $i > d j$ closes via Lemma~(lem:diff-lp) at $p_1 := \frac{3}{2}$ ($W_1(\frac{3}{2}) = \frac{d + 1}{d + 2}$). On $c_1 j \le i \le d j$, Lemma~(lem:bilinear)(c) ($p = q = 2$, $\beta_* = \frac{d - 1}{2}$), Cauchy--Schwarz over $\bigsqcup_k G_j^{(k)} \subseteq G_j$, Fatou's lemma, and Lemma~(lem:planch-orth) give
\[
2^j\int_{G_j} T_{Q_0, \E} f^{(j)}(x)\,dx \lesssim_d M_0^{\frac{1}{2}}\Bigl(\widetilde{Y}_j + (1 + j)^{-\frac{d}{2}(\eta_1 + \eta_2)}\widetilde{Y}_j^{\frac{1}{2}}\Bigl(\sum_{c_1 j \le i \le d j} \widetilde{X}_i\Bigr)^{\frac{1}{2}}\Bigr).
\]
Setting $\eta_1 = \eta_2 = 0$ and $h = \one_G$ (at most one $G_{j_0}$ nonempty) yields $\Sp_m(L^{p_d}, L^{p_d, 1})$ via Proposition~(prop:recursion)(b) and the weighted weak-type $(p_d, p_d)$ bound via Lemma~(lem:orlicz-lorentz)(ii) and Theorem~(thm:weighted-msparse)(2) ($\theta_* = 1 - \frac{1}{p_d}$). Taking $\eta_1 = \frac{\theta}{d}$ and $\eta_2 = \frac{1 - \theta}{d}$ ($\frac{d}{2}(\eta_1 + \eta_2) = \frac{1}{2}$) sums by Cauchy--Schwarz to give $\Sp_m(\Phi_{p_d, \theta/d}, \Phi_{p_d, (1-\theta)/d})$ uniformly in $\theta \in [0, 1]$.

For~(v) at $P_3(\mu)$ ($0 < \mu < 1$, $M_\mu < \infty$), Lemma~(lem:slot1-lorentz)(b) applied to Lemma~(lem:fractal-gen)(ii) ($\frac{2}{r_3(\mu)} - 1 = \frac{d - \mu - 1}{d - \mu + 1} > 0$) gives $\Sp_m(\one_F, L^{r_3(\mu), 1})$ and $\Sp_1(L^{r_3(\mu), 1}, L^{r_3(\mu), 1})$, and Lemma~(lem:orlicz-lorentz)(ii) with Theorem~(thm:weighted-msparse)(2) ($\theta_* = 1 - \frac{1}{r_3(\mu)}$, restricted weak-type lift) gives the weighted bound on $A_1 \cap \RH_{\sigma_3(\mu)}$. For the Orlicz bound, $i < (r_3(\mu) - 1)j$ is trivial, $i > \frac{d}{1 - \mu}j$ closes via Lemma~(lem:diff-lp) at $p_1 = \frac{1}{2}(p_{\mathrm{cr}}(\mu) + 2)$, and Lemma~(lem:linear-cone) with Lemma~(lem:fractal-gen)(ii) gives $\kappa_3(d, \mu) = \frac{2}{d + 1 - \mu} < 1$.

For~(v) at $P_4(\alpha)$ ($0 < \alpha \le 1$, $A_\alpha < \infty$ alone), we apply Proposition~(prop:schur). If $(d, \alpha) = (2, 1)$ then $\M_\E \le \M$ and Theorem~(thm:corners)(b) applies; otherwise $(d, \alpha) \neq (2, 1)$, so Lemma~(lem:fractal-gen)(ii) at $\mu = \alpha$ ($M_\alpha \le A_\alpha < \infty$) supplies Hypothesis~(1) ($W_+ = P_3(\alpha)$).

For Hypothesis~(2), when $d \ge 3$, Lemma~(lem:fractal-gen)(i) at $q = q_{p=2}(\alpha) < q_{\max}(\alpha)$ supplies the $p = 2$ generator. When $d = 2$, $p_{\mathrm{lo}}(2, \alpha) := p(q_{\mathrm{lo}}(2, \alpha)) = \frac{2(2\alpha^2 + 4\alpha + 1)}{4\alpha + 1} > \max(2, r_4(\alpha))$, so setting $p_{\mathrm{hi}} := \frac{1}{2}(\max(2, r_4(\alpha)) + p_{\mathrm{lo}}(2, \alpha))$ and choosing $p \in (\max(2, r_4(\alpha)), p_{\mathrm{hi}})$ close enough to $p_{\mathrm{hi}}$ that $(1 - \theta)(-p_{\mathrm{hi}}'\beta_{\mathrm{hi}}) + \frac{1}{2}\theta < 0$ satisfies Hypothesis~(2) via Lemma~(lem:fractal-gen)(i).

Proposition~(prop:schur) then yields $\Sp_m(\one_F, L^{s_4(\alpha)})$ and $\Sp_1(L^{r_4(\alpha), 1}, L^{s_4(\alpha)})$, and Theorem~(thm:weighted-msparse)(2) ($\theta_* = 0$, $\sigma_{r_4(\alpha)} = \frac{d}{d - 1}$, restricted weak-type lift) yields the weighted restricted weak-type $(r_4(\alpha), r_4(\alpha))$ bound with $A_\infty$-exponent $\frac{1}{r_4(\alpha)}$.

Finally, when $0 < \mu \le \alpha$ and $M_\mu < \infty$, if $(d, \mu) = (2, 1)$ then Theorem~(thm:corners)(a) applies ($\kappa_*(2) = \frac{1}{3} < \frac{14}{15} = \kappa_4(2, 1)$); otherwise $i < (s_4(\alpha) - 1)j$ is trivial, $i > c_2 j$ (where $b_{43} := \frac{1/s_4(\alpha) - 1/r_3(\mu)}{1/r_3(\mu) - 1/r_4(\alpha)} > 0$ and $c_2 := b_{43}s_4(\alpha)/r_4(\alpha)$) closes via Lemma~(lem:fractal-gen)(ii), and Lemma~(lem:fractal-gen)(i) ($q \downarrow q_{\mathrm{lo}}(d, \alpha)$) with Lemma~(lem:linear-cone) gives $\kappa_4(d, \alpha) = \frac{1}{1 + \beta(q_{\mathrm{lo}}(d, \alpha))} < 1$.

**Remark.** 
As $\alpha \downarrow 0$, the critical cone $[i_0/c_2(\alpha), i_0/c_1(\alpha)]$ of Proposition~(prop:schur) collapses to $[i_0, d i_0]$, matching the upper half of the $P_3(0)$ cone $[i_0/d, d i_0]$ where good-cube $g$-density Schur testing still closes without logs; on the lower half $\frac{1}{d} i_0 \le j < i_0$, the $L^2$ Schur exponent reverses sign, explaining why Theorem~(thm:fractal)(iv) obtains $\Sp_m(L^{p_d}, L^{p_d, 1})$ rather than its dual $\Sp_1(L^{p_d, 1}, L^{p_d})$.

## Structural Obstruction to Fourier-Free Endpoint Reductions

In this final section we prove Theorem~(thm:obstruction). The idea is to build a positive linear multi-scale operator $\widetilde{M}_0 = \frac{1}{2}\sum_{\iota=1}^2\sum_{n=4}^\infty w_n\widetilde{M}_{0, n}^{(\iota)}$ whose $n$-th summand maps a $\Z^d$-periodic binary-run set $E_n^{(\iota)}$ of density $a_{n, \iota} \simeq \rho_n^{\alpha_\iota}$ to a small subcube $B_{n, \iota}(Q)$ of volume $b_{n, \iota} \simeq \rho_n^{\beta_\iota}$ with amplitude $\rho_n^{\gamma_\iota}$. Matching $(\alpha_\iota, \beta_\iota, \gamma_\iota)$ to the two boundary edges $(P_1 P_4)$ and $(P_4 P_3)$ locks $\|\widetilde{M}_{0, n}^{(\iota)}\|_{L^p \to L^q}$ to $\overline{Q_1 Q_2 Q_3 Q_4}$ while letting $K_n$ overlapping dyadic scales stack coherently on $F_{n, \iota}$ and disjointly on $G_{n, \iota}$, blowing up the boundary sparse ratio as $2^{-n} K_n^{1 - 1/s} \to \infty$; meanwhile, digit-block independence across generations modulo $\Delta_{n, \iota}$ yields a martingale exponential moment that keeps global $L^p$ and interior $\Sp(r, s)$ norms uniformly bounded.

**Proof (Proof of Theorem~(thm:obstruction)).** 
Let $\mathcal{D}_k := \{2^{-k}(m + [0, 1)^d) : m \in \Z^d\}$ ($k \in \Z$), $\mathcal{D} := \bigcup_{k \in \Z} \mathcal{D}_k$ (writing $\operatorname{gen}(R) := k$ for $R \in \mathcal{D}_k$), and write $y_a - \lfloor y_a \rfloor = \sum_{j=1}^\infty b_j(y_a)2^{-j}$ for the binary digits of $y \in \R^d$. Define the two edge triples $(\alpha_1, \beta_1, \gamma_1) := (1, d, 0)$ (for $(P_1 P_4) \cup \{P_4\}$) and $(\alpha_2, \beta_2, \gamma_2) := (\frac{d + 1}{2}, \frac{d - 1}{2}, \frac{d - 1}{2})$ (for $(P_4 P_3)$).

For each integer $n \ge 4$ and $\iota \in \{1, 2\}$, define the parameters
\begin{align*}
K_n &:= 2^{2^n}, & \rho_n &:= K_n^{-n} = 2^{-n 2^n}, & w_n &:= 2^{-n}, \\
r_{n, \iota} &:= \bigl\lceil \log_2(K_n / \rho_n^{\alpha_\iota}) \bigr\rceil, &
s_{n, \iota} &:= \bigl\lceil \tfrac{\beta_\iota}{d}\log_2(\rho_n^{-1}) \bigr\rceil + 2, &
b_{n, \iota} &:= 2^{-d s_{n, \iota}}, \\
M_{n, \iota} &:= K_n + s_{n, \iota} + 12, &
\Delta_{n, \iota} &:= M_{n, \iota} + K_n + r_{n, \iota},
\end{align*}
so that $\frac{1}{2}\rho_n^{\alpha_\iota} < K_n 2^{-r_{n, \iota}} \le \rho_n^{\alpha_\iota}$, $s_{n, \iota} \ge n + 4$, $2^{-3d}\rho_n^{\beta_\iota} \le b_{n, \iota} \le 2^{-2d}\rho_n^{\beta_\iota}$, and $\Delta_{n, \iota} \le 4 K_n$ for large $n$.

Define the $\Z^d$-periodic input set
\[
E_n^{(\iota)} := \bigl\{y \in \R^d : \exists\, j \in [M_{n, \iota}, M_{n, \iota} + K_n - 1] \text{ with } b_j(y_1) = \dots = b_{j + r_{n, \iota} - 1}(y_1) = 0\bigr\}
\]
with density $a_{n, \iota} := |E_n^{(\iota)} \cap [0, 1)^d|$, and for $Q = m + [0, 1)^d \in \mathcal{D}_0$ set $A_{n, \iota}(Q) := (Q + 2e_1) \cap E_n^{(\iota)}$ ($|A_{n, \iota}(Q)| = a_{n, \iota}$) and $B_{n, \iota}(Q) := m + [\frac{1}{2}, \frac{1}{2} + 2^{-s_{n, \iota}}) \times [2^{-n-1}, 2^{-n-1} + 2^{-s_{n, \iota}}) \times [0, 2^{-s_{n, \iota}})^{d-2} \subset Q$ ($|B_{n, \iota}(Q)| = b_{n, \iota}$); for general $Q \in \mathcal{D}_k$, define $A_{n, \iota}(Q) := 2^{-k} A_{n, \iota}(2^k Q)$ and $B_{n, \iota}(Q) := 2^{-k} B_{n, \iota}(2^k Q)$. Writing $(\Dil_{2^{-k}} T) f(x) := T(f(2^{-k}\cdot))(2^k x)$, define
\[
\widetilde{M}_{0, n}^{(\iota)} f(x) := \rho_n^{\gamma_\iota} \sum_{Q \in \mathcal{D}_0} \one_{B_{n, \iota}(Q)}(x)\,\frac{1}{a_{n, \iota}}\int_{A_{n, \iota}(Q)} f(y)\,dy, \qquad \widetilde{M}_0 := \frac{1}{2}\sum_{\iota=1}^2 \sum_{n=4}^\infty w_n\,\widetilde{M}_{0, n}^{(\iota)},
\]
$\widetilde{M}_{k, n}^{(\iota)} := \Dil_{2^{-k}}\widetilde{M}_{0, n}^{(\iota)}$, $\widetilde{M}_k := \Dil_{2^{-k}}\widetilde{M}_0$, and $\widetilde{M} f := \sup_{k \in \Z} |\widetilde{M}_k f|$. Clearly $\supp K_0 \subseteq \{1 \le |x - y| \le \sqrt{d + 8}\}$.

We first record the binary-run and overlap densities. Partitioning $E_n^{(\iota)} \cap [0, 1)^d$ by the first occurrence of $r_{n, \iota}$ consecutive zeros ($D_{M_{n, \iota}} := \{b_{M_{n, \iota}} = \dots = b_{M_{n, \iota} + r_{n, \iota} - 1} = 0\}$ and $D_j := \{b_{j - 1} = 1,\, b_j = \dots = b_{j + r_{n, \iota} - 1} = 0\}$ for $j > M_{n, \iota}$, where $D_{j'} \cap D_j = \emptyset$ for $1 \le j - j' \le r_{n, \iota}$ and $\mathbb{P}(D_{j'} \cap D_j) \le \frac{1}{2}2^{-2 r_{n, \iota}}$ for $j - j' > r_{n, \iota}$) gives $\frac{1}{8}\rho_n^{\alpha_\iota} < \frac{1}{4} K_n 2^{-r_{n, \iota}} \le a_{n, \iota} \le \rho_n^{\alpha_\iota}$ by Bonferroni's inequality.

The multi-scale union $F_{n, \iota} := (\bigcup_{k=0}^{K_n - 1} 2^{-k} E_n^{(\iota)}) \cap ([0, 3) \times [0, 1)^{d-1})$ satisfies $|F_{n, \iota}| \le 3 K_n 2^{-r_{n, \iota}} \le 12 a_{n, \iota}$ (via the first-occurrence $D_\ell$ union bound over $\ell \in [M_{n, \iota}, M_{n, \iota} + 2 K_n - 2]$) and exact density $|F_{n, \iota} \cap C| = \frac{1}{3}|F_{n, \iota}|\,|C|$ on every $C \in \mathcal{D}_{M_{n, \iota} - 1}$ inside $[0, 3) \times [0, 1)^{d-1}$, because $F_{n, \iota}$ depends only on digits $j \ge M_{n, \iota}$.

For $G_{n, \iota}^{(k)} := \bigcup_{Q \in \mathcal{D}_k([0, 1)^d)} B_{n, \iota}(Q)$ ($0 \le k < K_n$) and $G_{n, \iota} := \bigcup_{k=0}^{K_n - 1} G_{n, \iota}^{(k)}$, the coordinate-$1$ bit pattern $\mathtt{1}\mathtt{0}^{s_{n, \iota} - 1}$ (a digit $1$ followed by $s_{n, \iota} - 1$ zeros) forces $G_{n, \iota}^{(k_1)} \cap G_{n, \iota}^{(k_2)} = \emptyset$ for $0 < |k_1 - k_2| < s_{n, \iota}$ and independence $|G_{n, \iota}^{(k_1)} \cap G_{n, \iota}^{(k_2)}| = b_{n, \iota}^2$ for $|k_1 - k_2| \ge s_{n, \iota}$, yielding $\frac{1}{2} K_n b_{n, \iota} \le |G_{n, \iota}| \le K_n b_{n, \iota}$, with $G_{n, \iota}$ a union of cubes in $\mathcal{D}_{M_{n, \iota} - 12}([0, 1)^d)$.

For~(1), disjointness of $\{B_{n, \iota}(Q)\}$ and $\{Q + 2e_1\}$, H\"older's inequality, and $\ell^1 \hookrightarrow \ell^{q/p}$ ($1 \le p \le q \le \infty$) yield $\|\widetilde{M}_{0, n}^{(\iota)}\|_{L^p \to L^q} \le \rho_n^{\gamma_\iota} b_{n, \iota}^{1/q} a_{n, \iota}^{-1/p} \le 8\,\rho_n^{E_\iota(1/p, 1/q)}$, where $E_1(\frac{1}{p}, \frac{1}{q}) = \frac{d}{q} - \frac{1}{p}$ and $E_2(\frac{1}{p}, \frac{1}{q}) = \frac{d - 1}{2} + \frac{d - 1}{2q} - \frac{d + 1}{2p}$ are affine and nonnegative at all four vertices $Q_1, Q_2, Q_3, Q_4$ (and strictly positive on $\Int(Q_1 Q_2 Q_3 Q_4)$). Since $\sum_{n=4}^\infty 8 w_n = 1$, $\|\widetilde{M}_0\|_{L^p \to L^q} \le 1$ throughout $\overline{Q_1 Q_2 Q_3 Q_4}$.

For~(2), set $S_n^{(\iota)} := \sup_{k \in \Z} \widetilde{M}_{k, n}^{(\iota)}$ (note $\|S_n^{(\iota)}\|_{L^\infty \to L^\infty} \le \rho_n^{\gamma_\iota}$). Fix $p_0 > \frac{d}{d - 1}$, a finite-measure set $U \subset \R^d$, and $\lambda = \mu\rho_n^{\gamma_\iota}$ ($\mu \in (0, 1]$). Among cubes $\mathcal{A} := \{Q \in \mathcal{D} : |U \cap A_{n, \iota}(Q)| > \mu a_{n, \iota}|Q|\}$, those with $|U \cap (Q + 2\ell(Q)e_1)| > \frac{\mu}{10}|Q|$ have union measure $\lesssim_d |U|/\mu \le |U|/\lambda^{p_0}$ via $\MHL$.

For the remaining shifted cubes $\cF := \{Q + 2\ell(Q)e_1 : Q \in \mathcal{A},\, |U \cap (Q + 2\ell(Q)e_1)| \le \frac{\mu}{10}|Q|\}$, decompose under maximal disjoint ancestors $R_0 \in \mathcal{M}_0 \subseteq \cF$ and rescale each $R_0$ to $[0, 1)^d$ ($W := \Phi_{R_0}^{-1}(U \cap R_0)$, $|W| > \mu a_{n, \iota}$).

For $a \in \{0, \dots, \Delta_{n, \iota} - 1\}$, let $\cF_{0, a}$ be the rescaled cubes $\Phi_{R_0}^{-1}(R)$ ($R \in \cF$, $R \subseteq R_0$) with $\operatorname{gen}(\Phi_{R_0}^{-1}(R)) \equiv a \pmod{\Delta_{n, \iota}}$. Along $k_j = j\Delta_{n, \iota} + a$, $\varepsilon_j := \one_{\bigcup\{R \in \cF_{0, a} : \operatorname{gen}(R) = k_j\}}$ is measurable with respect to $\mathcal{H}_j := \sigma(\mathcal{D}_{k_j}([0, 1)^d))$, whereas $Z_{k_j} := \one_{2^{-k_j}E_n^{(\iota)}} \sim \mathrm{Bernoulli}(a_{n, \iota})$ depends strictly on binary digits in $(k_j, k_{j+1})$ and is independent of $\mathcal{H}_j$.

Hence $\int_{[0, 1)^d} \exp(S_J - \log(1 + a_{n, \iota}(e - 1)) A_J)\,dy = 1$ for $S_J = \sum_{j < J}\varepsilon_j Z_{k_j}$ and $A_J = \sum_{j < J}\varepsilon_j$. Applying Jensen's inequality on $(W, dy/|W|)$ gives $\sum_{R \in \cF_{0, a}} |R| \le \frac{2|W|}{\mu a_{n, \iota}}\log\frac{1}{\mu a_{n, \iota}}$, whence
\[
|\{S_n^{(\iota)}\one_U > \lambda\}| \lesssim_{d, p_0} \frac{|U|}{\lambda^{p_0}}\Bigl(1 + \Delta_{n, \iota}\rho_n^{\beta_\iota - \alpha_\iota + \gamma_\iota p_0}\log(\rho_n^{-1})\Bigr) \lesssim_{d, p_0} \frac{|U|}{\lambda^{p_0}}
\]
uniformly in $n \ge 4$ because $\beta_\iota - \alpha_\iota + \gamma_\iota p_0 > 0$. Restricted weak-type Marcinkiewicz interpolation between $p_0 \in (\frac{d}{d - 1}, p)$ and $L^\infty$ yields $\|S_n^{(\iota)}\|_{L^p \to L^p} \le C(d, p)$ uniformly in $n$.

Moreover, writing $\Delta_h f(x) := f(x - h) - f(x)$, the symmetric-difference bound $|(A_{n, \iota}(Q) - h) \triangle A_{n, \iota}(Q)| \le 2d\,2^{\Delta_{n, \iota}}|h|$ gives $\|\widetilde{M}_{0, n}^{(\iota)} \circ \Delta_h\|_{L^p \to L^q} \lesssim_d 2^{\Delta_{n, \iota}/p'} a_{n, \iota}^{-1}|h|^{1/p'}$. On $\Int(\cQ_{\mathrm{Lacey}})$, where $c_\iota := E_\iota(\frac{1}{r}, \frac{1}{s'}) > 0$, monotonicity of $x \mapsto x\log(2 + B/x)$ and Beltran, Roos, and Seeger \cite[Theorem~5.5]{BRS2024} (applied to $T_j := \widetilde{M}_{-j + j_0, n}^{(\iota)}$ with $j_0 := \lceil \frac{1}{2}\log_2(d + 8) \rceil$, extended to bounded compactly supported measurable $f, g$ by monotone convergence) yield $\|S_n^{(\iota)}\|_{\Sp(r, s)} \lesssim_{d, r, s} 1 + K_n^{1 - n c_\iota}$, which sums against $\frac{1}{2}w_n = 2^{-n-1}$.

For~(3), pick $\iota = 1$ on $(P_1 P_4) \cup \{P_4\}$ (where $\frac{\alpha_1}{r} + \frac{\beta_1}{s} = d = \beta_1 + \gamma_1$) and $\iota = 2$ on $(P_4 P_3)$ (where $\frac{\alpha_2}{r} + \frac{\beta_2}{s} = d - 1 = \beta_2 + \gamma_2$). Since $A_{n, \iota}(Q) \subseteq F_{n, \iota}$ for all $Q \in \mathcal{D}_k([0, 1)^d)$ ($0 \le k < K_n$), $\widetilde{M}\one_{F_{n, \iota}} \ge \frac{1}{2}w_n\rho_n^{\gamma_\iota}$ on $G_{n, \iota}$, giving $\int (\widetilde{M}\one_{F_{n, \iota}})\one_{G_{n, \iota}} \gtrsim_d w_n K_n \rho_n^{\beta_\iota + \gamma_\iota}$.

Conversely, $\Lambda^*_{r, s}(\one_{F_{n, \iota}}, \one_{G_{n, \iota}}) \le 2\int_{\R^d} M_r(\one_{F_{n, \iota}}) M_s(\one_{G_{n, \iota}})$, where $M_p h := (\MHL(|h|^p))^{1/p}$. Outside $[-5, 5)^d$, $\frac{1}{r} + \frac{1}{s} > 1$ bounds the integral by $\lesssim |F_{n, \iota}|^{1/r}|G_{n, \iota}|^{1/s}$.

On each cube $C \in \mathcal{D}_{M_{n, \iota} - 1}$ inside $[-5, 5)^d$, the density $|F_{n, \iota} \cap C'| \le \frac{1}{3}|F_{n, \iota}|\,|C'|$ ($C' \in \mathcal{D}_{M_{n, \iota} - 1}$) and layer-cake integration of $\MHL(\one_{F_{n, \iota} \cap 3C})$ give $\int_C M_r(\one_{F_{n, \iota}}) \lesssim_{d, r} |F_{n, \iota}|^{1/r}|C|$. Meanwhile, because $G_{n, \iota}$ is a union of cubes of side length $2048\,\ell(C)$, $\sup_C M_s(\one_{G_{n, \iota}}) \le 6^{d/s}\inf_C M_s(\one_{G_{n, \iota}})$. Summing over $C$ yields
\[
\Lambda^*_{r, s}(\one_{F_{n, \iota}}, \one_{G_{n, \iota}}) \lesssim_{d, r, s} |F_{n, \iota}|^{\frac{1}{r}}\,|G_{n, \iota}|^{\frac{1}{s}} \lesssim K_n^{\frac{1}{s}}\,\rho_n^{\beta_\iota + \gamma_\iota},
\]
so the sparse ratio is $\gtrsim_{d, r, s} 2^{-n} K_n^{1 - 1/s} \to \infty$ as $n \to \infty$ since $s > 1$.

## Verification and Acknowledgments

The language models Gemini 4 Carbon and Gemini 4 Neon did the heavy lifting on both the proof and the prose; the author claims no mastery of the subject.

## References

- **[BRS2024]** D.~Beltran, J.~Roos, and A.~Seeger,
*Multi-scale sparse domination*,
Mem. Amer. Math. Soc. **298** (2024), no.~1491, [arXiv:2009.00227](https://arxiv.org/abs/2009.00227).

- **[BerghLofstrom1976]** J.~Bergh and J.~L\"ofstr\"om,
*Interpolation Spaces: An Introduction*,
Grundlehren Math. Wiss. **223**, Springer-Verlag, Berlin--New York, 1976.

- **[BFP2016]** F.~Bernicot, D.~Frey, and S.~Petermichl,
*Sharp weighted norm estimates beyond Calder\'on--Zygmund theory*,
Anal. PDE **9** (2016), no.~5, 1079--1113, [arXiv:1510.00973](https://arxiv.org/abs/1510.00973).

- **[Bourgain1985]** J.~Bourgain,
*Estimations de certaines fonctions maximales*,
C. R. Acad. Sci. Paris S\'er. I Math. **301** (1985), no.~10, 499--502.

- **[Bourgain1986]** J.~Bourgain,
*Averages in the plane over convex curves and maximal operators*,
J. Analyse Math. **47** (1986), 69--85.

- **[CLLS2025]** S.~S.~Choudhary, J.~Li, C.-W.~Liang, and C.-Y.~Shen,
*Lacunary $\delta$-discretised spherical maximal operators*,
preprint (2025), [arXiv:2507.09962](https://arxiv.org/abs/2507.09962).

- **[CoifmanRochberg1980]** R.~R.~Coifman and R.~Rochberg,
*Another characterization of BMO*,
Proc. Amer. Math. Soc. **79** (1980), no.~2, 249--254.

- **[FRS1974]** C.~Fefferman, N.~M.~Rivi\`ere, and Y.~Sagher,
*Interpolation between $H^p$ spaces: the real method*,
Trans. Amer. Math. Soc. **191** (1974), 75--81.

- **[HNS2011]** Y.~Heo, F.~Nazarov, and A.~Seeger,
*Radial Fourier multipliers in high dimensions*,
Acta Math. **206** (2011), no.~1, 55--92, [arXiv:0902.0943](https://arxiv.org/abs/0902.0943).

- **[HeoYang2011]** Y.~Heo and C.~W.~Yang,
*Local smoothing estimates for some half-wave operators*,
J. Math. Anal. Appl. **381** (2011), no.~2, 573--581.

- **[HuZhou2026]** B.~Hu and X.~Zhou,
*Critical edges and endpoint sparse dominations for the lacunary spherical maximal operator*,
preprint (2026), [arXiv:2611.25511](https://arxiv.org/abs/2611.25511).

- **[HytonenPerez2013]** T.~Hyt\"onen and C.~P\'erez,
*Sharp weighted bounds involving $A_\infty$*,
Anal. PDE **6** (2013), no.~4, 777--818, [arXiv:1103.5562](https://arxiv.org/abs/1103.5562).

- **[KeelTao1998]** M.~Keel and T.~Tao,
*Endpoint Strichartz estimates*,
Amer. J. Math. **120** (1998), no.~5, 955--980.

- **[KLM2020]** R.~Kesler, M.~T.~Lacey, and D.~Mena,
*Sparse bounds for the discrete spherical maximal functions*,
Pure Appl. Anal. **2** (2020), no.~1, 75--92, [arXiv:1810.02240](https://arxiv.org/abs/1810.02240).

- **[Lacey2019]** M.~T.~Lacey,
*Sparse bounds for spherical maximal functions*,
J. Analyse Math. **139** (2019), no.~2, 613--635, [arXiv:1702.08594](https://arxiv.org/abs/1702.08594).

- **[Lee2003]** S.~Lee,
*Endpoint estimates for the circular maximal function*,
Proc. Amer. Math. Soc. **131** (2003), no.~5, 1433--1442.

- **[LRZZ2025]** S.~Lee, L.~Roncal, F.~Zhang, and S.~Zhao,
*Endpoint estimates for the fractal circular maximal function and related local smoothing*,
preprint (2025), [arXiv:2506.20390](https://arxiv.org/abs/2506.20390).

- **[LeeZhao2026]** S.~Lee and S.~Zhao,
*The strong type endpoint estimate for the local spherical maximal function*,
preprint (2026), [arXiv:2610.27803](https://arxiv.org/abs/2610.27803).

- **[LernerNazarov2019]** A.~K.~Lerner and F.~Nazarov,
*Intuitive dyadic calculus: the basics*,
Expo. Math. **37** (2019), no.~3, 225--265, [arXiv:1508.05639](https://arxiv.org/abs/1508.05639).

- **[RoosSeeger2026]** J.~Roos and A.~Seeger,
*Problems on spherical maximal functions*,
preprint (2026), [arXiv:2511.11283](https://arxiv.org/abs/2511.11283).

- **[SWW1995]** A.~Seeger, S.~Wainger, and J.~Wright,
*Pointwise convergence of spherical means*,
Math. Proc. Cambridge Philos. Soc. **118** (1995), no.~1, 115--124.

- **[SeegerWright2011]** A.~Seeger and J.~Wright,
*Problems on averages and lacunary maximal functions*,
in *Marcinkiewicz Centenary Volume*, Banach Center Publ. **95**, Polish Acad. Sci. Inst. Math., Warsaw, 2011, pp.~235--250, [arXiv:1007.4731](https://arxiv.org/abs/1007.4731).

- **[Stein1976]** E.~M.~Stein,
*Maximal functions. I. Spherical means*,
Proc. Nat. Acad. Sci. U.S.A. **73** (1976), no.~7, 2174--2175.

- **[Stein1993]** E.~M.~Stein,
*Harmonic Analysis: Real-Variable Methods, Orthogonality, and Oscillatory Integrals*,
Princeton Univ. Press, Princeton, NJ, 1993.

- **[Strichartz1977]** R.~S.~Strichartz,
*Restrictions of Fourier transforms to quadratic surfaces and decay of solutions of wave equations*,
Duke Math. J. **44** (1977), no.~3, 705--714.
