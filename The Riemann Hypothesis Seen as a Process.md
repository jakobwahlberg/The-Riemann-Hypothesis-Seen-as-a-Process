# The Riemann Hypothesis Seen as a Process

Dec 1, 2026 · @Jakob

## Abstract

This paper does not prove the Riemann hypothesis. It does three things.

1. **Positivity identities (Section 3).** Around Riemann's function Φ, whose transform is ξ, it collects exact reformulations of Weil's positivity criterion. The main one: for any shape written as r·Φ, twice Weil's tension equals the *tension of r* (a sum of squares over prime ties and springs) minus the *spread of r* (a variance). The hypothesis is then: tension is never less than spread. A second: the hypothesis holds if and only if no *positive* shape has negative tension. These are derived here with short formal arguments, which become complete proofs once the convergence steps flagged in Section 3 are supplied; they are probably known or close to known (Section 10). A computer-assisted check (P6) shows the first, tension beats spread, for all polynomial ratios of degree up to 8, using the verified low zeros. A third, the plateau criterion, is Suzuki's theorem, cited.
2. **A process interpretation (Sections 5 to 7).** It reads the same material through a framework in which structure arises from an undivided whole by breaking, deepening and joining. This reading motivates the identities and the conjectures; it is not used in any proof. It also suggests (5.4) that the statement about zeros has no counterpart at a finite stage of the process, and that the process form of the hypothesis is a family of stage-by-stage balances; that changes the statement's form, not its logical status.
3. **Conjectures and limits (Sections 8 and 9).** It states the process intuition as precise conjectures, and uses a counter-world to show which properties are not enough to force the hypothesis.

**Claim labels.** Every claim carries one label.

| Label | Meaning |
| --- | --- |
| Known | Established in the literature; a reference is given |
| Proved here | A complete short argument is given; the literature was searched only briefly, so it may be known. Derived (formal): the algebra is complete, but convergence and test-function steps are still to be supplied (Section 3) |
| Numerical | An observation from computation; method and error are stated |
| Proposed | An interpretive correspondence between the framework and mathematics; not a theorem |
| Conjecture | A precise statement that is not proved |

**How to read.** Sections 1 and 2 give the background and tools; nothing later is used before it is introduced. Section 3 is the mathematical core. Section 4 holds the numbers. Sections 5 to 8 hold the interpretation and conjectures; they can be read or skipped independently of Section 3. A first-time reader can skip the formulas; the sentence after each says what it means.

## 1. The hypothesis in plain terms

The hypothesis says the primes are spread as evenly as primes can be. The rest makes "evenly" exact.

- **Primes.** Whole numbers above 1 with no smaller whole-number parts: 2, 3, 5, 7, 11, … Every whole number is built from primes in exactly one way.
- **The smooth law.** Near a number x, about one number in log x is prime. The count of primes up to x follows a smooth curve (proved in 1896).
- **The wobble.** The true count wobbles above and below the curve. If primes fell like fair coin tosses, the wobble up to x would be about √x.
- **Zeta.** Riemann (1859) wrote one function two ways: as a sum over all whole numbers, 1 + 2^−s + 3^−s + …, and as a product over all primes. The two being equal is the same fact as unique building from primes.
- **Zeros and tones.** Each zero of zeta contributes one tone to the wobble; the wobble is exactly the sum of these tones (Riemann's explicit formula).
- **The line.** A zero whose real part is ½ gives a tone of fixed size. A zero with larger real part gives a tone that grows with x.

The hypothesis, in three equal forms:

1. Every non-trivial zero of zeta has real part ½.
2. No tone in the wobble grows.
3. The wobble stays within about √x (up to a logarithmic factor).

All zeros up to height 3·10¹², about 1.2·10¹³ of them, are verified to lie on the line (Platt and Trudgian, 2021). No proof exists.

## 2. The mathematical tools

Five tools carry the mathematics. All five are known; each is introduced once here and used later.

**T1. Zeta, two ways \[Known: Euler\].** For real part of s above 1:

```latex
\zeta(s)=\sum_{n\ge1}\frac1{n^s}=\prod_{p\ \text{prime}}\frac1{1-p^{-s}}
```

The sum is "every count once"; the product is "built from primes". Their equality is unique factorisation.

**T2. The weighted prime count and its tones \[Known: Riemann 1859, von Mangoldt 1895\].** Give each prime power p^k the weight Λ(p^k) = log p, and every other number weight 0. The running total ψ(x) = Σ Λ(n) over n ≤ x follows the smooth law x. Riemann's explicit formula gives the wobble exactly, one tone per zero ρ:

```latex
\psi(x)=x-\sum_{\rho}\frac{x^{\rho}}{\rho}-\log 2\pi-\tfrac12\log\!\left(1-x^{-2}\right)
```

Write ρ = ½ + β. Then x^ρ = √x · x^β. If β = iγ (on the line), the tone has size √x. If β = b + iγ with b > 0, it has size x^(½+b): it grows faster than every on-line tone.

**T3. The mirror \[Known: Riemann 1859\].** The completed function ξ(s) = ½ s(s−1) π^(−s/2) Γ(s/2) ζ(s) satisfies ξ(s) = ξ(1−s). Zeros come in mirror pairs ρ and 1−ρ.

**T4. Tension, Weil's form \[Known: Weil 1952; Bombieri 2000\].** Work on the log scale, x = e^v. A shape is a function u(v); its overlap with itself moved by w is g(w) = ∫ u(a) u(a+w) da, and its transform is U(z) = ∫ u(v) e^(zv) dv. The tension of u is

```latex
W(u)=\underbrace{2\,U(\tfrac12)\,U(-\tfrac12)}_{\text{the whole}}\;-\;\underbrace{2\sum_{n\ge2}\frac{\Lambda(n)}{\sqrt n}\,g(\log n)}_{\text{prime ties}}\;+\;\underbrace{c\,g(0)+\int_0^\infty k(w)\,\big(g(0)-g(w)\big)\,dw}_{\text{springs at infinity}}
```

with c = ψ(¼) − log π ≈ −5.3722 (ψ here is the digamma function) and k(w) = 2e^(−w/2)/(1 − e^(−2w)) > 0. Each g(0) − g(w) is half the squared distance between u and u moved by w: a tension in the literal sense. The same quantity equals a sum over zeros:

```latex
W(u)=\sum_{\rho}U(\rho-\tfrac12)\,U(\tfrac12-\rho)
```

For a zero on the line and a real shape each term is |U(iγ)|² ≥ 0. Weil (1952): **the hypothesis holds if and only if W(u) ≥ 0 for every shape u.** Checked numerically: both sides agree to 30 digits for a Gaussian shape (W = 0.0031696421).

**T5. The settled shape \[Known: Riemann's Φ\].**

```latex
\Phi(v)=\sum_{n\ge1}\left(4\pi^2n^4e^{9v/2}-6\pi n^2e^{5v/2}\right)e^{-\pi n^2e^{2v}},\qquad \int\Phi(v)\,e^{zv}\,dv=\xi(\tfrac12+z)
```

Φ is positive everywhere and symmetric. Its transform is ξ itself, so it vanishes at every zero, wherever the zero lies. This fact is unconditional, and Section 3 is built on it.

## 3. Positivity identities

This section is the mathematical core. Each statement carries its own label: Known (with a reference), Derived (formal), Proved here (elementary), or Numerical. All rest on one fact from T5: Φ's transform is ξ(½ + z), which vanishes at every zero of zeta wherever that zero lies.

*Caution on test functions.* Weil's criterion is usually stated for smooth, compactly supported shapes. The arguments below also apply the explicit formula to shapes built from Φ, which is not compactly supported but decays double-exponentially in both directions and has an entire transform. That this class is admissible has not been proved here. Until a lemma supplies the convergence and approximation steps (cancellation at the zeros, passage from the bilinear identity to the pointwise one, and extension to unbounded r by approximation), P1 to P3 are formal derivations, checked numerically, and not complete proofs. The steps look tractable for the cases used, but they belong inside the proofs.

### P1. Zero pull on the settled shape \[Derived (formal)\]

For every shape v, the cross-tension W(Φ, v) is zero. Written point by point, the total pull on Φ vanishes at every a:

```latex
\cosh\tfrac a2+c\,\Phi(a)+\int_0^\infty k(w)\Big[\Phi(a)-\tfrac12\Phi(a+w)-\tfrac12\Phi(a-w)\Big]dw=\sum_{n\ge2}\frac{\Lambda(n)}{\sqrt n}\Big[\Phi(a-\log n)+\Phi(a+\log n)\Big]
```

*Proof.* By the zero side of T4, W(Φ, v) is a sum over zeros of terms each containing a factor ξ(ρ) = 0. Taking v to be a narrow bump at a gives the pointwise form. No hypothesis is used. *Check* \[Numerical\]: residual below 10^−30 at a = 0, 0.3, 0.6, 1 (30-digit arithmetic, Gauss–Kronrod quadrature).

### P2. Tension against spread \[Derived (formal)\]

Write a shape as u = r·Φ, where r need not be bounded but E\_ω\[r²\] < ∞ and T(r) < ∞ (defined below). Then

```latex
2W(r\Phi)=\underbrace{\int_0^\infty k(w)F_r(w)\,dw+2\sum_{n\ge2}\frac{\Lambda(n)}{\sqrt n}F_r(\log n)}_{T(r):\ \text{tension of } r}\;-\;\underbrace{\Big(\operatorname{Var}_\omega(r)+\mathbb E_\omega\big[r\tanh\tfrac v2\big]^2\Big)}_{S(r):\ \text{spread of } r}
```

with F\_r(w) = ∫ Φ(a)Φ(a+w)(r(a) − r(a+w))² da ≥ 0, and the probability law ω(dv) = 2Φ(v)cosh(v/2)dv (total mass ξ(1) + ξ(0) = 1).

*Proof.* For any symmetric kernel K, the ground-state identity gives ∫∫ r(a)r(b)Φ(a)Φ(b)K(a−b) = −½∫∫ (r(a)−r(b))²Φ(a)Φ(b)K(a−b) + ∫ r(a)²Φ(a)(KΦ)(a). Apply it to the springs and prime-tie parts of W. By P1 their pull on Φ equals −cosh(a/2), so the last term becomes −∫ r²Φ cosh(a/2) = −½ E\_ω\[r²\]. The whole's term 2(∫ rΦe^{v/2})(∫ rΦe^{−v/2}) equals ½(E\_ω\[r\]² − E\_ω\[r·tanh(v/2)\]²). Adding gives the identity. *Check* \[Numerical\]: with adaptive quadrature at 20 digits, T(r) − S(r) matches 2W(rΦ) from the zeros to 10^−17: for r = v, T = 0.047228789756, S = 0.047221140841, T − S = 7.648914942·10^−6; for r = v², T − S = 1.028045295·10^−5. (An earlier grid check gave agreement only to 10^−8 for eight test functions.)

*Consequence.* Every piece of T and S is non-negative. With P3, **the hypothesis holds if and only if T(r) ≥ S(r) for every bounded r.** Equality holds exactly, with no hypothesis, for the shapes Φ′, Φ″ − Φ/4, and Φ moved by τ for |τ| < ½ log 2 \[Numerical: ratio 1.0000000\]. None of these r is bounded; each has E\_ω\[r²\] < ∞. For the moved copies that condition is 2e^(−2|τ|) > 1, which is exactly where the cut-off ½ log 2 comes from. The equivalence in the consequence above needs only bounded r (via P3).

### P3. Positive shapes suffice \[Derived (formal)\]

The hypothesis holds if and only if W(u) ≥ 0 for every non-negative shape u = Φ + f, with f smooth and compactly supported.

*Proof.* If the hypothesis holds, W(u) = Σ|U(iγ)|² ≥ 0. If it fails, Weil's criterion gives such an f with W(f) < 0. Since Φ > 0 everywhere, f/Φ is bounded; put ε = 1/max|f/Φ|, so u = Φ + εf ≥ 0. By P1, W(Φ) = W(Φ, f) = 0, hence

```latex
W(\Phi+\varepsilon f)=\varepsilon^2\,W(f)<0.
```

### P4. The budget only narrows \[Proved here, elementary\]

For a non-negative shape u the overlap g is non-negative, so W splits into what the whole and the springs provide and what each prime spends:

```latex
W(u)=B(u)-\sum_{p}S_p(u),\qquad S_p(u)=2\log p\sum_{k\ge1}p^{-k/2}\,g(k\log p)\;\ge 0.
```

Adding primes one at a time can only lower the remainder. By P3 the hypothesis is: no positive shape is ever overspent.

### P5. Counting once over a range \[Known: Suzuki; constant part proved here\]

Let u be the plateau, 1 on \[−L/2, L/2\]. Its transform is 2sinh(βL/2)/β, so by T4

```latex
W(L)=\sum_\rho\frac{4\sinh^2(\beta L/2)}{\beta^2}=C_0+H(L),\qquad H(L)=\sum_\rho\frac{2\cosh(\beta L)}{\beta^2},
```

```latex
C_0=-2\sum_\rho\frac1{\beta^2}=\frac{2\,\xi''(\tfrac12)}{\xi(\tfrac12)}=\frac{2\int v^2\,\Phi(v)\,dv}{\int\Phi(v)\,dv}=0.092419972462.
```

The first equality for C₀ is the classical Hadamard product of ξ; the second holds because ξ(½ + z) = ∫Φe^{zv} and ξ′(½) = 0. So the constant part is twice the variance of Φ viewed as a distribution, independent of where the zeros lie.

**Theorem (Suzuki).** W(L) ≥ 0 for every L if and only if the hypothesis holds. W(L) is twice the function Ψ of Suzuki, *Aspects of the screw function corresponding to the Riemann zeta-function*, Theorem 1.7, where −Ψ is a screw function. This is cited, not proved here.

On the line, H(L) = −4Σ\_{γ>0} cos(γL)/γ², which stays within ±C₀.

### P6. Tension beats spread for polynomial ratios \[Numerical: computer-assisted, not certified\]

**Statement.** For every real polynomial r of degree at most 8 that is not constant, T(r) > S(r), that is W(rΦ) > 0.

*Argument.* Put u\_j = v^jΦ. Its transform is U\_j(z) = ξ^(j)(½ + z), entire and decaying like e^(−π|t|/4) on vertical lines. By the zero side of T4,

```latex
W(p\Phi)=\sum_{\rho}P(\rho)\,P(1-\rho),\qquad P=\sum_j c_j\,\xi^{(j)},\quad p(v)=\sum_j c_jv^j .
```

1. *Verified zeros.* All zeros with |γ| ≤ 3·10¹² lie on the line (Platt and Trudgian, 2021). For them P(1 − ρ) is the conjugate of P(ρ), so each contributes |P(ρ)|² ≥ 0, and adding zeros only adds non-negative terms.
2. *Finite computation.* On degrees 1 to K, compare W with the spread S in the same basis (S is positive definite there; its kernel is the constants). The least value of T/S over non-constant polynomials of degree at most K, computed from the first 60 zeros in 40-digit arithmetic:

| Degree at most | 1–2 | 3–4 | 5–6 | 7–8 |
| --- | --- | --- | --- | --- |
| least T/S − 1 | 1.6·10⁻⁴ | 7.2·10⁻⁹ | 1.3·10⁻⁹ | 1.5·10⁻¹⁴ |

The same digits come from the first 50 zeros. Even and odd degrees pair up because even and odd shapes do not interact. 3. *Unverified zeros.* For |γ| > 3·10¹², Cauchy's estimate and Stirling's formula bound |ξ^(j)| by j!·C·t⁴e^(−π(t−1)/4) on the strip, and there are fewer than t·log t zeros up to height t. Their total contribution is below e^(−10¹²) times the size of the coefficients: far below every margin in step 2.

*Checks.* W(vΦ) = 3.82445747115·10⁻⁶ from the zeros and 3.82445747115·10⁻⁶ from the prime side computed independently at 20 digits (nested adaptive quadrature). An earlier prime-side value, 3.8236·10⁻⁶, came from a grid with step 2.5·10⁻⁴ and carried that grid's error.

*What it is.* Because the transforms decay like e^(−π|t|/4), the whole strength of P6 comes from the lowest zeros: in effect it says the first few dozen zeros lie on the line, plus a tail bound. It is a verification, not a structural argument, and it is in the spirit of known facts. It becomes a theorem only once the rounding in step 2 is rigorously bounded (interval arithmetic), which is not done here. Two observations are of interest. The counter-world already fails at degree 1 (odd linear ratio, 0.939). And the margin shrinks quickly with degree, from 1.6·10⁻⁴ to 1.5·10⁻¹⁴: polynomials of higher degree approach the exact equality shapes of P2 (Φ′ and Φ″ − Φ/4), so the inequality T ≥ S has no room to spare in the limit.

## 4. Numerical observations

Everything here is computation, not proof. Methods and error sizes are given so each number can be reproduced.

### N1. Relaxed shapes on a stretch \[Numerical; reality of zeros: Known\]

*Set-up.* Restrict W to shapes living on a stretch of log-length L, so only prime ties with log n < L enter. Take the shape of least W at fixed size. *Method:* piecewise-linear (tent) basis, N = 801 or 1501 cells; Toeplitz generalized eigenproblem in 16-digit arithmetic; zeros of the transform found by sign changes and bisection. *Error:* the least eigenvalue is resolved down to about 10^−11; beyond stage e^L ≈ 4 results are at that floor.

*Known.* Connes and van Suijlekom (2025) prove that if the lowest eigenvalue is simple and isolated and its eigenfunction is even, all zeros of the eigenfunction's transform are real. They do not prove that these zeros approach zeta's; in the programme of Connes, Consani and Moscovici that convergence is open, and it would imply the hypothesis.

*Observed.* The relaxed shape's first zeros lie close to zeta's:

| Stage e^L (ties felt) | 1st zero | 2nd zero | 3rd zero |
| --- | --- | --- | --- |
| 3.5 (2, 3) | 14.13473 | 21.0221 | 25.0117 |
| 4.2 (2, 3, 4) | 14.13473 | 21.02204 | 25.01086 |
| Zeta | 14.134725 | 21.022040 | 25.010858 |

With the prime ties removed, the least value is negative (−0.59 at stage 3.5) and the first zero falls to 8.4. Overlap between relaxed shapes at neighbouring stages exceeds 0.9989 from stage 2.2 on.

### N2. What balance on a stretch needs \[Numerical\]

Least value of W on a stretch, with parts removed (same method as N1, N = 801):

| Stage e^L | Without the whole | Without prime ties | Everything |
| --- | --- | --- | --- |
| 2.2 | −1.510 | −0.0619 | +2.3·10^−4 |
| 3.0 | −2.169 | −0.430 | +5.6·10^−8 |
| 4.2 | −2.948 | −0.767 | +4.1·10^−11 (at floor) |
| 6.0 | −3.800 | −1.112 | +1.8·10^−11 (at floor) |

Removing any single tie that fits on the stretch makes the least value negative; removing one that does not fit changes nothing. Without the whole there is exactly one negative direction at every stage tested. Positivity on these stretches is already certified rigorously by computer for supports of length up to 1.6 (arXiv 2608.24827).

### N3. The plateau from both sides \[Numerical\]

W(L) computed exactly from the prime side of T4 (for the plateau g(w) = (L − w)₊, so every term is a closed form or a one-dimensional integral; 25-digit arithmetic), against the zero side with the first 300 zeros:

| L | 0.5 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| W(L), primes | 0.0803252 | 0.0880146 | 0.1066822 | 0.0794186 | 0.0702819 | 0.0907427 |
| W(L) − C₀ − H₃₀₀(L) | +2.6·10^−5 | +6.8·10^−6 | +3.1·10^−5 | +3.9·10^−5 | +5.5·10^−5 | −1.6·10^−4 |

The remaining residual is the oscillating tail of zeros beyond the 300th. *Correction:* an earlier version reported values about 2.5·10^−4 lower (e.g. 0.0878 at L = 1) and attributed the whole difference to omitted zeros; most of it was quadrature error from discretising the plateau's jumps on a grid. The exact value W(1) = 0.088014610473705 agrees with an independent recomputation.

### N4. Exact counting versus noise \[Numerical\]

- Signed count-once totals (exact integer sieve to 10^8): Liouville L(10^8) = −3,884; Mertens M(10^8) = 1,928. Weighted by 1/(1 + n^−s) instead of counted once: −10,760,536.
- Maximum of |prime count − Σ 1/log n| / √x for x ≤ 3·10^5: integers 0.383; Hawkins's random sieve, five runs: 0.61, 1.33, 2.84, 5.55, 10.21. The integers are much quieter than this model of independent breaks.

### N5. Coefficient shares \[Numerical, under the hypothesis\]

In C₀ = 4Σ\_{γ>0} 1/γ², the first zero's coefficient 4/γ₁² = 0.0200 is 21.7% of 0.0924. This is a fixed coefficient's share of the constant, not a tone's share of the wobble at a given moment.

## 5. The process framework, as motivation

This section and the next are interpretation. Nothing in Section 3 depends on them.

### 5.1 Premises

The framework describes how structure arises. Its premises are not mathematical axioms; they are stated in words, and only some have been given mathematical form.

- **A1. The whole.** There is an undivided whole, a limit that can never be actual. It has no preferred point, no orientation and no outside.
- **A2. Breaking.** Because the whole cannot be actual, it breaks, everywhere, like noise. The first break produces a direction, not a place. A break lands by equal shares on all existing pieces and on the whole; the whole's share starts a new structure (the framework's rule M5).
- **A3. Depth and range.** Each break makes a piece one level deeper. A piece's range is what it can still become; set at birth, it only narrows.
- **A4. Instance.** An instance is one more of the same thing as the others of its kind.
- **A5. Joining.** Two structures join by relaxing toward each other; the deeper one weighs more.
- **A6. Coherence range.** A break propagates only if it lands within coherence range; otherwise no further structure is built on it.
- **A7. The whole as boundary.** The whole is a boundary condition, never one of the things.
- **A8. Restart.** Most breaks are absorbed by existing structure. As the configuration comes to resemble the whole again, breaking must restart.

### 5.2 Object and process

An object is a process taken as finished. Mathematics treats the primes as an object; the framework treats them as a process. The hypothesis, a statement about all zeros at once, is an object statement.

Every known proof of a statement of this kind uses a budget: a quantity proved never to go negative. The framework's stance is that its own process supplies no such quantity, so a budget has to be built as a finished object and attached to it. This is a stance about the framework, not a mathematical fact; processes in general can have invariants proved by induction.

### 5.3 Translation \[Proposed\]

The key correspondence is **a count is depth**: the number n sits at depth log n with range 1/n, because breaking a piece of a piece adds depths and multiplies ranges.

| Framework | Mathematics | Reason |
| --- | --- | --- |
| A prime | A number with no smaller part | Its only ladder runs to the whole |
| Instance | Repeating a break (p, p², …); also the successor n → n + 1 | "The same again" rather than a new break |
| Every count once, weighted by range | ζ(s) = Σ n^−s | Range 1/n to the power s, summed once |
| Sign by parity of instances | λ(n) = (−1)^Ω(n); μ(n) for counts with no repeated break | Each instance flips the sign |
| Joining, deeper weighs more | Farey mediant (a+c)/(d+e) | The depth-weighted mean, d·(a/d) + e·(c/e) over d + e |
| Tension | Squared differences; Weil's W | A relaxed joint stores the square of its stretch |
| Coherence range | A stretch of the log scale | Only what fits takes part |
| A prime as a process | A closed loop of length log p touching only the whole | It relates to the whole only |
| The whole as boundary | The pole term 2U(½)U(−½) | Unchanged when a shape is moved or mirrored |

*Two meanings of depth.* In the arithmetic, depth is log n. In the joining picture (Section 6, R2) the structures are fractions a/d on a circle, and depth is the denominator d, the number of equal parts the whole is cut into. Both count breaks of the whole, but they are different quantities and should not be identified.

*Caution.* Several rows were chosen to fit known mathematics. Agreement between the framework and results computed through these rows is therefore not independent confirmation of the framework.

### 5.4 Seen as a process, the statement about zeros has no counterpart

**Claim \[Framework stance, with mathematical support\].** "Every zero of zeta lies on the line" has no counterpart at any finite stage of the process: there are no zeros there to be on or off the line. It is meaningful only of the finished object. What the process view can state is a different, equivalent family of statements, one per stage (below).

*Why.* The zeros belong to the completed zeta function, the product over all primes at once. A process is always at some stage, with finitely many breaks made.

- **A finite stage has no zeros.** A product over finitely many primes, ∏(1 − p^−s)^−1, is never zero, so there is nothing whose position could be on or off the line. This is suggestive only: the infinite product represents zeta only where Re s > 1, so zero-free truncations do not show a general limitation of process descriptions inside the critical strip.
- **A finite stage has no positivity either \[Numerical\].** On the line, the density of Weil's form with only the primes in S is

```latex
\sigma_S(t)=\frac1{2\pi}\Big[\operatorname{Re}\psi\big(\tfrac14+\tfrac{it}2\big)-\log\pi\Big]-\frac1\pi\sum_{p\in S}\log p\;\operatorname{Re}\frac{p^{-1/2-it}}{1-p^{-1/2-it}}
```

and it is negative on a large share of frequencies at every finite stage, a share that grows rather than shrinks. (This truncates the primes while allowing shapes of any support. The stage form below restricts the support of shapes instead, which is a different operation; the two kinds of positivity must be kept apart.)

| Primes in S | σ\_S(0) | Share of t in \[0, 60\] with σ\_S(t) < 0 |
| --- | --- | --- |
| 2, 3 | −1.87 | 22% |
| up to 10 | −2.66 | 29% |
| up to 100 | −7.30 | 41% |
| up to 10⁴ | −65.3 | 46% |

- **The positivity appears only in the limit.** Smoothed over frequency, σ\_S settles onto a bump at each zero and nothing in between (at the first zero, 0.3989 from the primes up to 100, the exact value). The balance that the hypothesis asserts is a property of the finished object, produced by a cancellation that no finite stage contains.

*What survives in process form.* The hypothesis cannot be stated as a process, but it has an equivalent family of finite statements, one per stage. Restrict W to shapes on a stretch of log-length L; only the finitely many prime powers below e^L enter. Weil's criterion, applied to shapes of support length L, gives:

**The hypothesis holds if and only if every stage balances:** for every L, W ≥ 0 on shapes that fit within a stretch of length L \[Known: Weil's criterion; the stage form is the semi-local setting of Connes and Consani\].

Each of these statements involves only the whole as boundary, the springs, and the breaks that land within range. Each is coherent as a statement about a stage, though a stage still contains infinitely many shapes: a stage either balances or it does not. Stages up to length 1.6 are certified to balance (arXiv 2608.24827). So the process view replaces one statement about a completed infinity with infinitely many statements about finite stages, and the hypothesis is the claim that the process never reaches a stage that fails. This changes the form of the statement, not its logical status: "every stage" still ranges over infinitely many stages, just as "every zero" ranges over infinitely many zeros.

## 6. Arithmetic seen through the framework

These are known identities, or short consequences of them, read in the framework's terms. They show that the vocabulary fits the arithmetic. They are not evidence for the process reading beyond that.

**R1. Exact counting is what makes the balance tight \[Known\].** Counting every number once with the sign flipped by each instance gives

```latex
\sum_{n\ge1}\frac{\lambda(n)}{n^s}=\frac{\zeta(2s)}{\zeta(s)},
```

whose running total stays small (N4). Counts that are not exact behave very differently (N4).

**R2. Joining has a fixed total release \[Proved here, from Euler's sum\].** Neighbouring fractions a/d and c/e join at the mediant (a+c)/(d+e). Measuring each join's release as 4π²/(d·e·(d+e)), and using that each coprime pair of denominators joins once,

```latex
4\pi^2\sum_{\gcd(d,e)=1}\frac1{d\,e\,(d+e)}=8\pi^2,
```

since Σ\_{m,n≥1} 1/(mn(m+n)) = 2ζ(3) and removing the common factor of each pair divides by ζ(3).

**R3. Primes as ties to the first break \[Known: cyclotomic resultants\].** Split x^N − 1 into cyclotomic polynomials C\_d. Then

```latex
\big|\mathrm{Res}(C_d,C_{d'})\big|=\begin{cases}p^{\varphi(d)} & d'/d=p^k\\ 1&\text{otherwise}\end{cases},\qquad \prod_{2\le d\le x}C_d(1)=\operatorname{lcm}(1,\dots,x)=e^{\psi(x)}.
```

Read in the framework: a piece is tied to the first piece only when its depth is a prime power, and the total tie is the weighted prime count.

**R4. The circle and the ties agree \[Proved here, elementary; Numerical check\].** For the Farey points f of order x placed on the circle,

```latex
-\!\!\sum_{f\ne f'}\log\big|e^{2\pi i f}-e^{2\pi i f'}\big|=-\sum_{d\le x}\varphi(d)\Big[\log d-\tau(d)+2\psi(x/d)\Big],\qquad\tau(d)=\sum_{p\mid d}\frac{\log p}{p-1}.
```

It follows by grouping pairs by denominators and applying R3. Checked at x = 12, 30, 60 to 10^−11.

**R5. Counts see poles, primes see zeros \[Known: Perron's formula\].**

```latex
N(x)=\frac1{2\pi i}\int\zeta(s)\frac{x^s}{s}\,ds,\qquad\psi(x)=\frac1{2\pi i}\int\Big(-\frac{\zeta'}{\zeta}(s)\Big)\frac{x^s}{s}\,ds,\qquad \Lambda(n)=\sum_{d\mid n}\mu(d)\log\frac nd.
```

The count of numbers, ⌊x⌋, feels only the pole of ζ; the zeros enter only through the primes. Read in the framework: instances alone carry no tones; the tones live in how the depth log n of each count is shared among its prime-power parts.

## 7. The process view on its own terms

The process view starts somewhere else from number theory, uses different primitives, and never has a finished infinity in hand. Yet, followed through the translation, its rules arrive at the central objects of the theory. This section says how the view differs, what it reaches and by which route, why that agreement is notable, and why it is less than it looks.

### 7.1 How the two views differ

|  | Object view (number theory) | Process view (the framework) |
| --- | --- | --- |
| Starting point | The whole numbers, all given at once | An undivided whole that cannot be actual, and must break |
| Primitive act | Multiplication; divisibility | Breaking; repeating (instance); joining |
| A prime | A number with no proper divisor | A piece whose only relation is to the whole |
| Size of a number | Its value n | Its depth log n and its range 1/n |
| What is infinite | The set of all numbers and all zeros, completed | Nothing at any stage; always a next break |
| The whole | Absent, or the number 1 | A boundary condition, never a participant |
| Where positivity comes from | Asserted of the finished form (Weil's criterion) | Not native; at any finite stage the form is indefinite (5.4) |
| The hypothesis | All zeros on the line | Every stage balances; no direction takes over |

### 7.2 What the process reaches, and by which route

Each rule below is a rule about how structure forms, not a rule about numbers. Each arrives at a known object.

| Process rule | Route | Arrives at |
| --- | --- | --- |
| Count every event once, weighted by range | Range 1/n to the power s, summed once | The zeta function (T1) |
| Flip the sign at each instance | Parity of repeated breaks | 1/ζ and ζ(2s)/ζ(s); the tight balance of exact counting (R1, N4) |
| Joining: the deeper weighs more | Depth-weighted mean of two neighbours | The Farey mediant; total release exactly 8π² (R2) |
| Ties to the primordial break | Which pieces of the whole are tied to the first piece | Exactly the prime powers, with weight log p; product of ties e^ψ(x) (R3) |
| The whole has no preferred point and no orientation | Symmetry of the boundary | A term of the pole term's type, 2U(a)U(−a); the value a = ½ is not selected (7.4) |
| A range only narrows | Positive shapes, each prime spending a non-negative share | The budget form of Weil's criterion (P3, P4) |
| Only what lands within range builds | Shapes confined to a stretch | The semi-local stage: exactly the primes that fit, plus the whole (N2) |
| Breaks land by equal shares (M5), run as a random process | Each later count survives each break with its share | Hawkins's sieve, where a balance of the hypothesis's kind holds with probability 1 (N4) |

### 7.3 Why the agreement is notable

- **The rules are not arithmetic rules.** "The deeper weighs more", "a range only narrows", "the whole is never a participant" were formulated to describe how structure forms in general. None mentions divisibility, multiplication or primes.
- **The primes are not named in the rules.** In R3 the primes appear as the only depths tied to the first piece. They come out of "ties to the primordial break" rather than being listed. But the route runs through cyclotomic polynomials, which carry divisibility from the start, so the arithmetic is present in the construction even though the rule does not mention it (7.4).
- **Exactness matters in the same place.** The framework singles out counting once. Exactly there the balance becomes tight (−3,884 against −10,760,536 up to 10^8), and exactly there zeta appears.
- **The whole lands where number theory has its pole.** The framework's insistence that the whole is a boundary and never a point matches the one term of Weil's form that reads a shape only at its two far ends. When the whole was instead modelled as a point on a circle, the arithmetic came out wrong (fixed points of n − 1 instead of n).
- **The stage structure matches the frontier.** "Only what lands within range builds" reproduces the semi-local setting in which the current serious work on the hypothesis is done (Connes, Consani, Moscovici): each stage involves only the whole and the finitely many primes that fit.

### 7.4 Why it is less surprising than it looks

- **The key was chosen.** "A count is depth" with depth log n was set to make breaking additive. Log is the only map that does that, so much of the agreement is built into the key.
- **Several rows were chosen to fit** (5.3). Results reached through them confirm the fit, not the framework.
- **Some agreements are forced by symmetry.** Any depth-weighted mean of fractions is the mediant. Symmetry does less for the pole term than an earlier version claimed: B\_a(u) = 2U(a)U(−a) is shift- and mirror-invariant for every a > 0, so the symmetries fix the type of the term but not a = ½. That value comes from the poles of ζ at 0 and 1, which the framework does not supply.
- **The routes end in the same machinery.** Each derivation, once translated, runs through Euler's sum, cyclotomic resultants or the explicit formula. The framework chooses the door; standard mathematics does the work behind it.

### 7.5 What would make the agreement decisive

The agreement would become evidence of mechanism if the framework's own rules, run as a process with no arithmetic put in, produced the arithmetic. One step in that direction is already visible.

- **Equal shares.** Run M5 with random shares and it produces Hawkins's world, with a much noisier balance than the integers (N4). An earlier version claimed that removing "every p-th survivor" instead gives Eratosthenes's sieve. That is false: Eratosthenes removes the multiples of p in the original counting, and after earlier removals those are not every p-th member of the surviving list. Removing every p-th survivor gives a different sequence. So no exact rule in the framework's own terms that produces the primes has been found; finding one is part of the target below.
- **The test.** Find a rule in the process's own terms that places breaks in the fixed pattern of the integers rather than at random. Show that this property, and not the translation, is what keeps every stage balanced. That would be a mechanism rather than a description, and it is the same target as the restart programme of 8.2.

## 8. Conjectures and what they would need

The framework's central intuition is that no direction of coherence can take over. This section states what is actually known about "taking over", what is not, and why the restart premise A8, as stated, does not yet add a constraint of its own.

### 8.1 What an off-line zero does to the hum

Write b\* = sup Re β over all zeros, ρ = ½ + β.

- **Known (Landau, Ingham).** If b\* > 0, the hum H(L) is unbounded and changes sign infinitely often; it exceeds e^((b\*−ε)L) in size for arbitrarily large L, for every ε > 0.
- **Not implied: alignment in one direction.** Zeros come in conjugate pairs, so an off-line contribution is always a real oscillation, 2e^(bL)cos(γL − φ)/|β|². It grows, but keeps swinging both ways.
- **Not implied: a single dominant tone.** The supremum b\* need not be attained, and several zeros may share it. In either case no single tone need dominate.

**Lemma \[Proved here, under an extra assumption\].** Suppose b\* > 0 is attained by finitely many zeros. Let E\_T be the mean of |H(L)|²·e^(−2b\*L) over 0 ≤ L ≤ T. Then the part of E\_T coming from the zeros with Re β = b\* tends to all of it as T → ∞.

*Proof sketch.* After multiplying by e^(−b\*L), the terms with Re β = b\* form a bounded almost-periodic function with positive mean square, and every other term tends to 0.

This lemma is the honest content of "a growing tone takes over": it is concentration of averaged energy at a few frequencies, under an assumption, not alignment of the wobble in one direction.

### 8.2 Restart, made precise

A8 says that as the configuration approaches the whole, breaking restarts. Two problems stop it from working as stated.

1. **Approaching is not reaching.** 1 − e^(−L) approaches 1 without reaching it. A rule that only forbids reaching perfect alignment forbids nothing that matters here. A8 needs a quantitative form: what restarts, when, and how strongly it limits concentration.
2. **As stated, A8 is the hypothesis restated.** "No concentration of the hum" is equivalent to the hypothesis. Assuming the integers obey it assumes the conclusion. In the same way, A8 separates the integers from the counter-world of Section 9 by construction, so that separation is not evidence.

A8 would add something only if it were derived from an arithmetic mechanism defined independently of the zeros. The precise form of that target:

**Conjecture (restart, as a programme).** There is a quantity R(L), defined from the sharing rule Λ = μ ∗ log (how each count's depth is shared among its prime-power parts) without reference to the zeros, such that R(L) ≥ 0 by construction and W(L) ≥ R(L) for every L.

By P5 this would prove the hypothesis. It is the Weil-positivity programme stated in the framework's terms, which is the hard problem itself. The framework offers an intuition for where to look, not a mechanism.

## 9. A counter-world and what it shows

A method for screening proof ideas: if an argument would also work in a world where the hypothesis is false, the argument is broken.

**The world \[Known construction; numbers Numerical\].** Fix q and a, let α, α′ be the roots of t² − a·t + q, and set

```latex
N_n=q^n+1-(\alpha^n+\alpha'^n),\qquad K(n)=\Big(\tfrac{\alpha}{\sqrt q}\Big)^{n}+\Big(\tfrac{\alpha'}{\sqrt q}\Big)^{n},\qquad \sum_{e\mid d}e\,a_e=N_d .
```

N\_n plays the role of counts, K of Weil's kernel, a\_d of the number of primes of degree d, and (1, −a/√q, 1) of the settled shape. When a² ≤ 4q this is the zeta function of a curve over a finite field, and the hypothesis holds (Hasse 1933, Weil 1948). When a² > 4q it fails.

**The counter-world is q = 5, a = −5.** Normalised roots −0.618 and −1.618, a mirror pair. Its prime counts a\_d are whole and non-negative for every d checked, up to 40 (11, 0, 55, 110, 748, …); non-negativity at every degree is not shown here, so the table below holds as far as it was checked. Its settled shape (1, √5, 1) is positive. Yet one tone grows like 1.618ⁿ, and the plateau tension falls to −1,041 at 16 steps. On the odd shape (1, 0, −1) the ratio of tension to spread is

```latex
\frac{4(q+1)^2+2|a|(q+1)-2a^2}{2|a|(q+1)+4(q^2+1)}=0.939<1,\qquad\text{and in general }\ \ge1\iff a^2\le4q.
```

**What it shows.** Any property it shares with the integers cannot, by itself, force the hypothesis.

| Property | In the counter-world? | Conclusion |
| --- | --- | --- |
| Positive prime counts; product over primes | Yes | Insufficient |
| Mirror symmetry | Yes; it pairs a growing tone with a shrinking one | Insufficient |
| A positive settled shape; zero pull on it | Yes | Insufficient (so P2 and P3 alone cannot decide the question) |
| The whole's symmetries (shift and mirror invariance of the boundary term) | Yes | Insufficient |
| Preference for smooth or one-peaked shapes | Yes; it fails on the flat plateau | Insufficient |
| A local certificate built stretch by stretch | Not applicable | Impossible in general: any sum-of-squares form of W must vanish on every shifted copy of Φ, which no locally supported piece can do |

**What it does not show.** It does not show that restart (A8) is the remaining explanation, nor that nothing weaker could work. Independent noise is not part of this world, so it says nothing about the noise reading; that reading fails for a different reason (N4: the integers are one fixed outcome and much quieter than the random model).

## 10. Open problems and conclusion

### Open problems

1. **The restart programme (8.2).** Find R(L) ≥ 0, defined from the sharing rule Λ = μ ∗ log without reference to zeros, with W(L) ≥ R(L). This would prove the hypothesis; it is the hard problem.
2. **Tension against spread (P2).** P6 checks T(r) ≥ S(r) for polynomial r of degree up to 8 (computer-assisted, not certified), but by using verified zero locations. The open problem is a structural proof for a natural class of r, using arithmetic that the counter-world lacks and not the zeros themselves. A sharper form: let c\* be the best constant in T(r) ≥ c·S(r) over r with E\_ω\[r²\] < ∞. Unconditionally c\* ≤ 1, because the equality shapes Φ′/Φ and (Φ″ − Φ/4)/Φ attain ratio 1; the hypothesis is c\* = 1. P6's margins, falling from 1.6·10⁻⁴ to 1.5·10⁻¹⁴ as polynomials approach those shapes, are consistent with this. So the hypothesis is a sharp Poincaré-type inequality: a spectral gap of exactly 1 for the jump process whose jumps are the prime ties and the archimedean springs, relative to the law ω. Links to spectral-gap methods and curvature bounds from optimal transport are worth exploring, with the counter-world as the test any such method must fail. Any argument must fail in the counter-world, where the same identity holds with a ratio of 0.939.
3. **Novelty.** P2 is a ground-state transform of Weil's form with Φ as the zero-energy state, and P3 is a short perturbation argument; both are likely known or close to known, and R4 is elementary. None should be presented as a result before a literature check, in particular against Suzuki, Weil's quadratic form via the screw function (arXiv 2606.09096), and Groskin, A finite Guinand–Weil dictionary for the truncated Weil quadratic form (arXiv 2607.02828).
4. **Test-function class.** Confirm that the explicit formula holds for all shapes used in Section 3.
5. **Consecutive counts.** n and n + 1 never share a prime. Whether this joint fact of instances and breaks restrains concentration is untested; related questions, such as correlations of λ(n)λ(n+1), are open and not known to imply the hypothesis.

### Conclusion

The mathematics here is a set of exact positivity statements around Riemann's Φ. The hypothesis holds if and only if tension is never less than spread (P2, with P3), if and only if no positive shape has negative tension (P3), and if and only if counting once over any range never goes negative (P5, Suzuki's theorem). These are equivalent reformulations; none is easier than the hypothesis.

The process framework reads these statements as a budget that only narrows, a whole that acts only as a boundary, and a principle that no direction can take over. That reading is a source of intuition. It is not yet a source of proof: its key premise, made precise, is the hypothesis itself, and turning it into an independent arithmetic mechanism is the open problem.

## Glossary

| Term used here | Standard name | Meaning |
| --- | --- | --- |
| Tension of a shape, W(u) | Weil's quadratic form (Weil functional) | The explicit-formula pairing of u with itself |
| The whole's term | Pole term | 2U(½)U(−½), from the poles of ζ at s = 0 and 1 |
| Springs at infinity | Archimedean term | c·g(0) + ∫k(w)(g(0) − g(w))dw, from the Gamma factor |
| Prime ties | Finite-place terms (von Mangoldt terms) | 2Σ Λ(n)/√n · g(log n) |
| Settled shape | Riemann's Φ (from the Jacobi theta function) | Transform ξ(½ + z); positive, even |
| Zero pull | Φ lies in the kernel of the Weil form | W(Φ, v) = 0 for all v |
| Tension of r, spread of r | Ground-state (Dirichlet-form) representation | T(r) and S(r) in P2 |
| Plateau | Indicator test function of an interval | 1 on a stretch of log-length L |
| Hum | Oscillatory zero sum; screw-function part | H(L) in P5 |
| Stretch, stage | Semi-local setting; test functions of bounded support | Shapes supported in a window of length L |
| Counter-world | Hypothetical zeta of a "curve" with a² > 4q | A world where the hypothesis fails |
| Tone | Contribution of one zero | x^ρ/ρ in the explicit formula |

### Sources

- Riemann, B. (1859), *On the number of primes less than a given magnitude*.
- Weil, A. (1952), *Sur les "formules explicites" de la théorie des nombres premiers*; Bombieri, E. (2000), *Remarks on Weil's quadratic functional in the theory of prime numbers*.
- Suzuki, M., *Aspects of the screw function corresponding to the Riemann zeta-function*, [arXiv 2206.03682](https://arxiv.org/abs/2206.03682), Theorem 1.7; *The screw line of the Riemann zeta-function and its applications*, [arXiv 2209.04658](https://arxiv.org/abs/2209.04658).
- Ingham, A. E. (1932), *The distribution of prime numbers*; Landau's theorem on Dirichlet integrals with non-negative coefficients.
- Connes, A. and van Suijlekom, W. (2025), *Quadratic forms, real zeros and echoes of the spectral action*, arXiv 2511.23257.
- Connes, A., Consani, C. and Moscovici, H. (2025), *Zeta spectral triples*, [arXiv 2511.22755](https://arxiv.org/abs/2511.22755).
- Connes, A. and Consani, C. (2020), *Weil positivity and trace formula, the archimedean place*, [arXiv 2006.13771](https://arxiv.org/abs/2006.13771).
- Zhu, X., *Weil positivity in compact windows: a finite reduction, certified two-sided bounds, and a Landau–Widom decay law* (2026), [arXiv 2608.24827](https://arxiv.org/abs/2608.24827).
- Diamond, H., Montgomery, H. and Vorhauer, U. (2006), *Beurling primes with large oscillation*, Math. Ann. 334, [link](https://link.springer.com/article/10.1007/s00208-005-0638-2).
- Neudecker, W. and Williams, D. (1974), *The "Riemann hypothesis" for the Hawkins random sieve*.
- Hasse, H. (1933); Weil, A. (1948): the hypothesis for curves over finite fields.

* Suzuki, M. (2026), *Weil's quadratic form via the screw function*, [arXiv 2606.09096](https://arxiv.org/abs/2606.09096).
* Groskin, A. (2026), *A finite Guinand–Weil dictionary and archimedean tail order for the truncated Weil quadratic form*, [arXiv 2607.02828](https://arxiv.org/abs/2607.02828).

- Platt, D. and Trudgian, T. (2021), *The Riemann hypothesis is true up to 3·10¹²*, Bull. London Math. Soc. 53.
