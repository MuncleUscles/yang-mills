# Uniform Lattice-Unit Gaps Cannot Scale to a Finite Continuum Mass: A Scaling Obstruction for Strong-Coupling Yang–Mills

## 1. Setting and claim

Track records prove lattice gaps at fixed coupling: the existing note
`yang-mills-vacua-hessian-transfer-gap` (Theorem 3) gives, for compact $G$,
unitary $\rho:G\to U(n)$, $d\ge2$, uniformly in spatial size $L_s\ge2$,
$$\Delta_{L_s}(\kappa)\ge -\ln\bigl(6(d-1)\tanh(n\kappa)\bigr)>0
\qquad\text{for }\kappa<\kappa_*:=\tfrac1n\operatorname{artanh}\tfrac{1}{6(d-1)},$$
and open PRs #162/#163 formalize strong-coupling transfer-operator gaps.
Merged submissions consistently disclaim any continuum statement. This note
proves the elementary but sharp reason such bounds cannot, by themselves,
yield a finite continuum mass, and quantifies exactly what a scaling
trajectory must do instead. It does **not** disprove continuum Yang–Mills
or touch the Clay problem (Jaffe–Witten); it is an obstruction to one
inference pattern, plus a checklist for a valid continuum claim.

Fix lattice spacing $a>0$ and a coupling trajectory $\kappa(a)$ (any
parametrization; $\kappa$ is the coefficient in $e^{-\kappa S_\rho}$ as in
the existing note, so strong coupling is $\kappa$ small). Let
$\Delta(a):=\Delta_{\mathrm{lat}}(\kappa(a))\ge0$ be the infinite-volume
(or volume-uniform) transfer-matrix gap in lattice units: with vacuum
eigenvalue normalized to $1$, the next eigenvalue is $e^{-\Delta(a)}$.
Since one transfer step advances Euclidean time by $a$, an excitation of
physical energy $E$ contributes $e^{-aE}$; hence the physical mass and
correlation length are
$$m(a)=\frac{\Delta(a)}{a},\qquad \xi_{\mathrm{phys}}(a)=\frac{a}{\Delta(a)}=\frac1{m(a)}$$
(with $\xi_{\mathrm{phys}}=\infty$ if $\Delta(a)=0$). We assume the standard
spectral correlation bound: for normalized observables $F,G$ supported in
time slices separated by physical distance $r>0$,
$|\operatorname{Cov}_a(F,G)|\le C\,e^{-\Delta(a)\tau}$ with
$\tau\ge r/a-1$ lattice steps and prefactor $C$ uniform in $a$ (any
polynomial-in-$a^{-1}$ prefactor gives the same conclusions below).

## 2. The scaling trichotomy

**Theorem 1.** *As $a\to0$, exactly one of the following holds along any
subsequence on which $\Delta(a)/a$ converges in $[0,\infty]$:*
*(i) $\Delta(a)/a\to\infty$ (in particular if $\Delta(a)\ge c>0$
uniformly): $m(a)\to\infty$, $\xi_{\mathrm{phys}}(a)\to0$, and
$|\operatorname{Cov}_a(F,G)|\to0$ at every fixed $r>0$;*
*(ii) $\Delta(a)/a\to m\in(0,\infty)$: finite nonzero continuum mass,
necessarily $\Delta(a)=am+o(a)\to0$;*
*(iii) $\Delta(a)/a\to0$: $m(a)\to0$, no positive physical mass gap.*

*Proof.* $m(a)=\Delta(a)/a$ and $\xi_{\mathrm{phys}}=1/m(a)$ give the mass
and length statements directly. In case (i) with $\Delta(a)\ge c$,
$m(a)\ge c/a\to\infty$ and $\xi_{\mathrm{phys}}\le a/c\to0$; the correlation
bound gives $|\operatorname{Cov}_a|\le Ce^{c}e^{-cr/a}\to0$ since
$\Delta(a)\tau\ge c(r/a-1)$. In case (ii), $\Delta(a)=a(m+o(1))\to0$. Case
(iii) is $m(a)\to0$ by definition. $\square$

**Corollary 2 (necessary condition).** *A finite nonzero continuum mass
forces $\Delta(a)\to0$; hence $\kappa(a)$ must eventually leave every
coupling region $R$ with $\inf_{\kappa\in R}\Delta_{\mathrm{lat}}(\kappa)
\ge c>0$. In particular no fixed $\kappa<\kappa_*$, and no trajectory
staying in $\kappa\le\kappa_*-\varepsilon$ ($0<\varepsilon<\kappa_*$), can produce case (ii) via the
Dobrushin bound, since there
$\Delta(a)\ge-\ln(6(d-1)\tanh(n(\kappa_*-\varepsilon)))=:c(\varepsilon)>0$.*

Physically, case (i) is an infinite-mass/trivial limit for fixed
normalized observables: the lightest excitation decouples
($E\ge c/a\to\infty$) and correlations at any fixed physical separation
vanish. This is the opposite of what a mass-gap continuum theory needs,
where correlations decay as $e^{-mr}$ with $0<m<\infty$. (Caveat: Theorem 1
concerns fixed observables with uniform prefactor; it does not rule out
rescaled/renormalized observables having a nontrivial limit — but such
rescaling is extra input a continuum claim must supply, §5.)

## 3. Quantitative corollary: the Dobrushin trajectory is squeezed

**Theorem 3.** *Suppose the Dobrushin bound applies along the trajectory,
i.e. $\kappa(a)<\kappa_*$ for all small $a$, and $\Delta(a)=am$ exactly
for some fixed $m>0$. Then*
$$\frac1n\operatorname{artanh}\!\frac{e^{-am}}{6(d-1)}\;\le\;\kappa(a)\;<\;\kappa_*=\frac1n\operatorname{artanh}\!\frac{1}{6(d-1)},$$
*so $\kappa(a)\to\kappa_*^-$ as $a\to0$. For $d=4$,
$\kappa_*=\frac1n\operatorname{artanh}\frac1{18}\approx0.05561/n$.*

*Proof.* The bound and $\Delta(a)=am$ give
$am\ge-\ln(6(d-1)\tanh(n\kappa(a)))$, i.e.
$\ln(6(d-1)\tanh(n\kappa(a)))\ge-am$, i.e.
$\tanh(n\kappa(a))\ge e^{-am}/(6(d-1))$. Since $\operatorname{artanh}$ is
strictly increasing on $(-1,1)$ and $e^{-am}/(6(d-1))<1$ for $d\ge2$,
applying it gives the lower bound. As $a\to0$, $e^{-am}\to1$, so the lower
bound tends to $\kappa_*$; squeezing with $\kappa(a)<\kappa_*$ gives
$\kappa(a)\to\kappa_*^-$. Numerically
$\operatorname{artanh}(1/18)=0.0556128\ldots$ $\square$

So a trajectory that keeps using the strong-coupling Dobrushin estimate
while tuning $\Delta(a)=am$ is forced onto the boundary of the regime
where the estimate is valid, where the lower bound itself degenerates to
$0$. It never reaches weak coupling. Any genuine continuum trajectory
must therefore *exit* the Dobrushin region and control $\Delta(\kappa)$
by other means as $\kappa$ grows (in Wilson $\beta$ conventions,
$\beta(a)\to\infty$ by asymptotic freedom for $d=4$, $SU(N)$). The
strong-coupling gap is a statement about a lattice theory at fixed
$\kappa$ with correlation length $O(1)$ lattice spacings — i.e.
$\xi_{\mathrm{phys}}=O(a)$ — not about a continuum theory with
$\xi_{\mathrm{phys}}=1/m$ fixed.

## 4. Finite volume does not repair this

**Proposition 4.** *$\Delta_L>0$ for every finite $L$ does not imply
$\inf_L\Delta_L>0$, and a finite-volume gap can masquerade as a physical
mass under scaling.*

*Proof.* The transfer operators $T_L=\operatorname{diag}(1,e^{-1/L})$ on
$\mathbb{C}^2$ have gaps $\Delta_L=1/L>0$ with $\inf_L\Delta_L=0$. If the
physical volume $\ell=La$ is held fixed as $a\to0$, then
$\Delta_L=a/\ell$ and $m(a)=\Delta_L/a=1/\ell$: a purely finite-volume
level spacing looks like a finite mass. $\square$

Hence continuum claims need the limits in the right order and uniformity:
first $L\to\infty$ at fixed $a$ (or bounds uniform in $L$, as Theorem 3
of the existing note provides at strong coupling), then $a\to0$ along
$\kappa(a)$ with $\Delta(a)/a\to m\in(0,\infty)$. Volume-uniformity at
fixed $\kappa$ (strong coupling) and gap-closing $\Delta(a)\sim am$ are
both needed; neither alone suffices. This also separates the present
note from open PR #152 (classical continuum limit of the Wilson action as
a Riemann sum): action-level convergence for smooth fields says nothing
about $\Delta(a)/a$ for the quantum measure.

## 5. Checklist for a continuum mass-gap claim

A submission claiming progress toward the continuum (Clay) mass gap from
lattice results should supply, in addition to a lattice gap:
1. **Scaling trajectory:** $\kappa(a)$ (equivalently $\beta(a)$) with
   $a\to0$, scale-setting, and $\Delta_{\mathrm{lat}}(\kappa(a))/a\to
   m\in(0,\infty)$ — by Corollary 2 this requires leaving every
   uniform-gap region, including $\kappa\le\kappa_*-\varepsilon$.
2. **Order of limits:** infinite-volume limit at fixed $a$ with
   volume-uniform estimates, before $a\to0$ (Proposition 4).
3. **Reflection positivity / OS axioms in the limit:** lattice reflection
   positivity (Osterwalder–Seiler) must survive to a continuum Euclidean
   theory satisfying Osterwalder–Schrader axioms, giving a Hilbert space,
   Hamiltonian $H\ge0$, and vacuum.
4. **Gap in physical units:** $\operatorname{spec}(H)\subset\{0\}\cup
   [m,\infty)$ with $m>0$ for the *limiting* theory, not merely
   $\Delta_{\mathrm{lat}}>0$ at each $a$.
5. **Nontriviality:** the limit is interacting Yang–Mills (e.g. nonzero
   string tension or glueball spectrum in physical units, correct
   rotation/Euclidean covariance), not a Gaussian or infinite-mass
   trivial limit (Theorem 1(i)).

## 6. Verification
```python
import mpmath as mp
mp.mp.dps = 50
assert abs(mp.atanh(mp.mpf(1)/18) - mp.mpf('0.0556128175551122')) < mp.mpf('1e-15')
for n in (2,3):                      # SU(n) fundamental, d=4
  for am in (mp.mpf('0.1'), mp.mpf('0.01'), mp.mpf('0.001')):
    k = mp.atanh(mp.e**(-am)/18)/n   # Theorem 3 lower bound
    assert abs(-mp.log(18*mp.tanh(n*k)) - am) < mp.mpf('1e-30')
    assert k < mp.atanh(mp.mpf(1)/18)/n
print('ALL CHECKS PASSED')
```

## 7. Limitations and prior art
Elementary scaling analysis; no new lattice estimate and no continuum
construction. The trichotomy is standard lore made quantitative against
this track's Dobrushin bound; novelty claimed is only the explicit
squeeze (Theorem 3), the finite-volume masquerade (Proposition 4), and
the checklist applied to track records. Prior art: Wilson (1974) lattice
gauge theory; Osterwalder–Schrader (1973/75) axioms; Osterwalder–Seiler
(1978) strong-coupling mass gap; Jaffe–Witten, Clay problem statement;
existing track note `yang-mills-vacua-hessian-transfer-gap` Theorem 3;
open PRs #152 (classical action limit), #162/#163 (lattice strong-coupling
gaps) — none of which addresses $\Delta(a)/a$ scaling, and merged
submissions explicitly disclaim continuum claims. The 4D Clay mass gap
remains open.
