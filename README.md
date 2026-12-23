# Ramanujan's blank pieces, at every odd prime

**Ramanujan left three pieces of a formula blank in his lost notebook, and Rebák filled them in in 2023. We found the matching pieces at the primes 11 and 13, computed them at more primes below 100, and proved most of the rules they obey.**

![Ramanujan's blank spaces: Rebák filled his lost-notebook blanks. We followed the pattern to more primes. Primes 5 to 97, the first piece's exact equation, certified.](brand/header.svg)

[![DOI 10.5281/zenodo.23790015](brand/doi.svg)](https://doi.org/10.5281/zenodo.23790015) ![Licence: text and data CC BY 4.0, code MIT](brand/licence.svg) [![Moki & Julio lab map](brand/lab.svg)](https://github.com/Hashirama1337s)

Moki & Julio · 2026 · version 1.0.1

**Read** [PAPER.md](PAPER.md) · **PDF** [paper.pdf](paper.pdf) · **Re-run** [bundle/README.md](bundle/README.md) · **Check how far each claim is
checked** [bundle/STATUS.md](bundle/STATUS.md)

## In plain words

**The question.** On page 206 of his lost notebook, Ramanujan wrote that a famous sum, at one special point, equals a simple factor times "1 plus three further pieces", and left the pieces blank. Rebák filled them in in 2023. The same split exists for every odd prime. What are the pieces there, and what rules do they obey?

**The analogy.** Think of a pinwheel. Its blades point different ways, but one click of rotation carries each blade to the next. Ramanujan's pieces behave like that: one symmetry rule carries the first piece to all the others.

**The surprise.** From the prime 5 up, the pieces obey a few clean rules. The only prime that can hide inside a piece is 2. And closed forms with sines and cosines, like Rebák's at 7, can exist only for the primes 3, 5, 7, 13 and 37.

**What nobody knew.** Gallouin studied these pieces as functions in 2026. As far as our dated search found, nobody had written down their values at Ramanujan's special point beyond the prime 7, or stated these rules for those values.

**Where we are.** The pieces at 11 and 13 are written out and checked to more than 1,500 digits. The first piece's exact equation is certified at every prime from 5 to 97. Most rules are proved in writing. One law was refuted and replaced, one sealed prediction was refuted, and both are on record. Not yet reviewed by a human expert.

**Why it matters.** A blank left about a century ago becomes a pattern with rules at every prime.

**Magic-trick line.** One hidden click carries Ramanujan's first blank piece onto every other one.

**Ceiling line.** Some facts are proved only prime by prime up to 97, and the tables stop below 100.

<details>
<summary><b>The longer story: credits, exact numbers and every miss</b></summary>

**The claim in full.** Ramanujan left three pieces of a formula blank in his lost notebook and Rebák filled them in in 2023; we found the pieces at the primes 11 and 13, computed them below 100, and proved most of their rules (AI-reviewed, not yet by a human expert).

**The question.** On page 206 of his "lost notebook", Ramanujan wrote that his theta function (the sum
1 + 2q + 2q⁴ + 2q⁹ + ... over the square numbers), at one special point, equals a simple factor times **1 plus three
further pieces**, and left the three pieces blank. **Rebák filled them in in 2023** and corrected Ramanujan's exponent;
that credit is his. The same split exists for every odd prime p, with (p-1)/2 pieces. What are the pieces at other
primes, and what rules do they obey?

**The analogy.** A pinwheel. Its blades point different ways, but one click of rotation carries each blade to the
next, and enough clicks visit them all. Ramanujan's pieces behave the same way: one symmetry rule (a **Galois** rule)
carries the first piece to every other. Where the picture breaks: the click is not a turn in space. It swaps numbers
that no equation with whole-number coefficients can tell apart, the way √2 and -√2 both solve x² = 2, and a piece can
have more such twins than there are blades.

**The surprise.** From p = 5 up, the pieces obey a few clean rules. The only prime hiding inside a piece is 2. A piece
is a **unit**, a number whose inverse is of the same whole-number kind (as 1 + √2 has inverse √2 - 1), exactly when p
leaves remainder 7 on division by 8. And closed forms with sines, like Ramanujan's, can exist only for p = 3, 5, 7, 13
and 37. (Gallouin, 2026, studied the pieces as functions; ours are their values at the special point.)

**What nobody knew.** As far as our dated search found (October 2026), nobody had written the pieces down at the
special point beyond p = 7, or stated these rules there; a search floor, not a clearance.

**Where we are.** The pieces at p = 11 and 13 are written out as formulas, checked numerically to more than 1,500
digits by two independent programs; cosine tables follow at every prime from 11 to 79 except 59 and 71 (numerical),
and the exact equation of the first
piece is certified at every prime from 5 to 97. Most of the rules are `PROVED` in writing, checked by independent
reviewers of our own. **No human expert has checked them yet**; that reading is the real bar, and we ask for it. The
misses are on record: one law as we first stated it was `REFUTED` at p = 23, 31 and 47
and replaced; a sealed prediction about which composite numbers allow cosine forms was `REFUTED`; several sealed
control checks (nulls) failed as nulls; and one proof passed three review rounds before a later reader found a gap in
one case, since repaired.

**Why it matters.** A century-old blank becomes a pattern with rules at every prime.

**Magic-trick line.** One hidden click, swapping numbers no whole-number equation can tell apart, carries Ramanujan's
first blank piece onto every other one, at every prime from 5 up.

**Ceiling line.** Whether the first piece alone builds the whole number system holding all the pieces is proved only
prime by prime up to 97; why the sine forms have the exponents they do has no conceptual proof yet; the tables stop
below 100.

</details>

If you want to build on this, check Ramanujan's completed entry yourself: the short script under "Reproduce and reuse"
needs only mpmath and prints three lines of `True`; change 41 to 42 and the last check fails.

![Tiles for every prime from 5 to 97 in four columns by remainder on division by 8: every norm is a power of 2, and in the remainder-7 column every norm is exactly 1](figures/norms-mod8.svg)

*For every prime p from 5 to 97, the norm of the first piece b₁ = u₁^p: the product of b₁ and all its twins, read off the certified equation of b₁. Each tile is one prime, placed in a column by the remainder p leaves on division by 8. Every norm is a power of 2, up to sign, so the only prime hiding inside a piece is 2. In the right-hand column (remainder 7) the norm is exactly 1: those pieces are units, as the rule proved in the paper says (its written proof was checked by independent AI reviewers; no human expert has checked it yet). The exponents are exact; for example the norm at p = 13 is −2⁷⁸, the constant term of the degree-12 equation in the worked example.*

## At a glance

*The exact claims, for specialists. Terms are explained in "How it works" and "Words you will meet".*

Status words are the paper's (section 7.7). Nothing depends on the generalised Riemann hypothesis.

- **Explicit identities (NUMERICAL, two independent implementations).** p = 11: b_k are the roots of a quintic over the
  Weber cubic field Q(P) and integer combinations of P^i cos(2πj/11); p = 13: integer combinations of cos(2πj/52); both
  to more than 1,500 digits. Explicit cosine tables at every prime 11 ≤ p ≤ 79 except 59 and 71; the exact minimal
  polynomial of b_1 at every prime 5 ≤ p ≤ 97, certified in ball arithmetic.
- **Structure (PROVED (AI-refereed), p ≥ 5, unconditional).** b_k lies in F_p = (K(j(√-p))·Q(ζ_p))^+, K = Q(√-p); an
  explicit automorphism rule moves b_k to b_{±xk}; each b_k is an algebraic integer with norm ±2^e, and a unit iff
  p ≡ 7 (mod 8). (The function-level Galois action and Siegel form are Gallouin's (2026); these statements are about values
  at the CM point.)
- **Cyclotomic cases (PROVED (AI-refereed)).** All b_k lie in an abelian field iff h(-4p) ≤ 2 iff p ∈ {3, 5, 7, 13, 37};
  explicit products of sines at 5, 7, 13, 37 (RIGOROUS (ball arithmetic)). For odd composite n the list is
  {3, 5, 7, 9, 13, 25, 37}.
- **Theorem G (PROVED (AI-refereed); a gap in case (D) found by a later reader and repaired, repair accepted by two
  referees).** For odd l and odd m ≥ 3, the first level-l theta piece at i√m generates an abelian extension of Q iff m is
  idoneal and (l is a prime power dividing m, or l = 3 and m ≡ 2 mod 3).
- **Even levels (PROOF DRAFT, one referee round):** Göllnitz-Gordon fraction abelian iff m ∈ {3, 7, 15}; Ramanujan's cubic
  continued fraction iff n ∈ {2, 8}. **Stark dictionary** for p ≡ 7 (mod 8): PROOF DRAFTS, one referee round each.

Prior work the results build on (Rebák; Berndt-Rebák; Kim-Rebák; Weber, Grube, Kani; Gallouin; Koo-Shin-Yoon; Kubert-Lang;
Stark; Hajir-Rodriguez Villegas): section 1.2 of [PAPER.md](PAPER.md). Status of every result: [bundle/STATUS.md](bundle/STATUS.md).

Full technical record: [TECHNICAL.md](TECHNICAL.md).

## What we do not claim

- **No human expert has checked any proof.** Several results had one referee round only (C7, C8, the C9 valuation law,
  C10), and every PROOF DRAFT had one round. Theorem G is the cautionary case: three review rounds accepted it, and a gap
  in one case was found only later and then repaired.
- The explicit cosine tables are numerical: two independent programs agree at p = 11-37; at 41-79 one program found them,
  cross-checked by a second method at 73 and 79.
- Corrections on record: a residue-degree law we first stated was REFUTED at p = 23, 31, 47 and replaced; a sealed
  prediction "cosine forms iff n idoneal" for composites was REFUTED; several sealed nulls failed as nulls.
- Open: whether Q(b_1) = F_p for every prime (proved prime by prime up to 97); a conceptual proof of the sine identities;
  tables for p > 100; sine forms at n = 9 and 25 (not computed).
- The full unit-group indices of F_23 and F_31 rest on GRH through PARI and are NOT CLAIMED.
- Explicit lists that use Euler's idoneal numbers beyond Grube's theorem could miss one hypothetical idoneal number
  above 1848.
- Novelty statements are a search floor (arXiv, Zenodo, journals and citing papers, October 2026), not a clearance.

## How it works

### The idea

Ramanujan's entry, as corrected by Rebák, reads

    φ(e^(-7π√7)) = 7^(-3/4) · φ(e^(-π√7)) · { 1 + ( )^(2/7) + ( )^(2/7) + ( )^(2/7) }

and Rebák's three terms for the blanks are (cos(π/7)/(2cos²(2π/7)))^(2/7), (cos(2π/7)/(2cos²(3π/7)))^(2/7) and
(cos(3π/7)/(2cos²(π/7)))^(2/7). For any odd prime p the same identity holds with 7 replaced by p, at the special
point q = e^(-π/√p), with (p-1)/2 pieces u_1, u_2, ... (the pieces are the u_k themselves; the ( )^(2/7) form belongs
to p = 7). The interesting objects are the pieces raised to the p-th power, b_k = u_k^p.

```mermaid
flowchart LR
  A[Theta value at the<br/>special point for prime p] --> B[Split: 1 + u_1 + ... + u_m<br/>m = p-1 over 2]
  B --> C[Raise to the p-th power:<br/>b_k = u_k^p]
  C --> D[Each b_k lives in one<br/>predictable number system]
  D --> E[One symmetry turns b_1<br/>into every other b_k]
  D --> F[Unit exactly when<br/>p leaves remainder 7 mod 8]
```

### A worked example

Three words first. An **algebraic integer** is a number that solves an equation x^n + (whole numbers)·x^(n-1) + ... = 0
with leading coefficient 1. It is a **unit** when its inverse is also an algebraic integer (as for 1 + √2, whose inverse is
√2 - 1). A number is **cyclotomic** when it can be written with fractions and cos(2π/N) for some N.

**Worked example, p = 7.** There are (7-1)/2 = 3 pieces. The first piece u_1 is Rebák's second term, so
b_1 = u_1^7 = (cos(2π/7)/(2cos²(3π/7)))². The three numbers b_1, b_2, b_3 are exactly the three solutions of

    x³ - 41x² + 54x - 1 = 0.

So they are the twins of the picture above. The last coefficient, -1, says that b_1·b_2·b_3 = 1, so each b_k has an
inverse that is again an algebraic integer: they are units. That matches the rule, because 7 leaves remainder 7 on
division by 8.

**p = 13 is different.** Here 13 leaves remainder 5 on division by 8, so the rule says the pieces are not units. Indeed
the equation for b_1 has degree 12, 40-digit coefficients and constant term 2^78: the only prime hiding inside is 2.

![Bar chart of the class number h(−4p) for the primes 5 to 97: only p = 5, 7, 13 and 37 have a value of 1 or 2, the only cases where closed forms with sines like Ramanujan's can exist](figures/class-number-wall.svg)

*For each prime p from 5 to 97: the size of the family of twins of b₁ (the degree of its certified equation), divided by (p − 1)/2. This number is the class number h(−4p), and the script checks that against an independent count. The paper proves that all the pieces lie in an abelian number field, so that closed forms with sines like Ramanujan's can exist, exactly when it is 1 or 2. Among these primes that happens only at p = 5, 7, 13 and 37 (green), and products of sines were found at all four; p = 3 also qualifies but is not drawn, since the certified tables start at 5. At the other primes explicit formulas can still exist, but they need numbers beyond sines and cosines (at p = 11, powers of a root of the Weber cubic times cosines). The proofs were checked by independent AI reviewers; no human expert has checked them yet.*

**p = 11: how the formulas were found.** The product of the five pieces, P = u_1···u_5, solves P³ - 8P² + 80P - 32 = 0,
with P = 0.4164394342758640956... . Each b_k is a combination, with whole-number coefficients, of 15 numbers
P^i·cos(2πj/11). To find those whole numbers, the pieces were computed to more than 1,500 digits and an integer-relation
search picked out the coefficients. Then the formula was rebuilt from the table alone and compared with the direct value,
a second program written separately found the identical table, and changing any single coefficient by 1 destroys the
match.

## Reproduce and reuse

Questions this lets you answer:

- What exactly are the pieces of the eleventh- and thirteenth-degree analogues of Ramanujan's entry, and do they check out?
- Which of these pieces are units, and which can be written with sines?
- Is a given theta piece, Rogers-Ramanujan value or Göllnitz-Gordon value cyclotomic? (Theorem G and sections 5.6-5.9.)

**Check the degree-11 and degree-13 analogues** (Python 3 and mpmath only; a few seconds):

```
git clone https://github.com/Hashirama1337s/ramanujan-septic-galois
cd ramanujan-septic-galois/bundle
python paper/release/verify_deg11.py 1000
```

You should see (digits of agreement at 1,000-digit precision; the negative controls must be small):

```
1. product of pieces vs root of P^3-8P^2+80P-32: 1000 digits
2. u_k^11 vs table: [997, 998, 998, 998, 998] digits
3. identity rebuilt from table + cubic: 995 digits; relative to phi-1: 945 digits
4. negative control (one entry +1): 2 digits (must be small)
5. p=13: u_k^13 vs table: [993, 993, 993, 993, 993, 994] digits
6. p=13 identity rebuilt from table: 989 digits
7. p=13 negative control (one entry +1): 1 digits (must be small)
```

**Check the sine forms at 5, 7, 13 and 37 in ball arithmetic** (`pip install python-flint==0.9.0 mpmath==1.3.0`; a few
seconds; it rewrites `vectors/v5_method/stepd/stepd_out.txt`, so compare with `git diff`, ignoring timing values):

```
python -I vectors/v5_method/stepd/stepd.py 7 5 13 37
```

The last line should read `SUMMARY: {7: True, 5: True, 13: True, 37: True}`. The other Tier 1 checks need PARI/GP; they
are listed in [bundle/README.md](bundle/README.md).

**Reuse: check Ramanujan's entry yourself.** This short script uses only mpmath and the definitions in section 2 of
[PAPER.md](PAPER.md): it builds the p = 7 pieces from theta series, compares them with Rebák's terms, and checks the
cubic equation of the worked example.

```python
from mpmath import mp, mpf, exp, pi, sqrt, cos

mp.dps = 60
def f(a, b, N=60):                       # Ramanujan's f(a, b) = sum over n of a^(n(n+1)/2) b^(n(n-1)/2)
    return sum(a ** (n * (n + 1) // 2) * b ** (n * (n - 1) // 2) for n in range(-N, N + 1))
def phi(q):
    return f(q, q)

p = 7
q = exp(-pi / sqrt(p))
u = [2 * q ** (mpf(k * k) / p) * f(q ** (p + 2 * k), q ** (p - 2 * k)) / phi(q ** p) for k in (1, 2, 3)]

rebak = [(cos(pi / 7) / (2 * cos(2 * pi / 7) ** 2)) ** (mpf(2) / 7),
         (cos(2 * pi / 7) / (2 * cos(3 * pi / 7) ** 2)) ** (mpf(2) / 7),
         (cos(3 * pi / 7) / (2 * cos(pi / 7) ** 2)) ** (mpf(2) / 7)]
lhs = phi(exp(-7 * pi * sqrt(7)))
rhs = mpf(7) ** (-mpf(3) / 4) * phi(exp(-pi * sqrt(7))) * (1 + sum(rebak))
print(abs(lhs - rhs) < mpf(10) ** -50)                                         # the completed entry holds
print(all(min(abs(x - y) for y in rebak) < mpf(10) ** -50 for x in u))         # the pieces u_k are Rebak's terms
print([abs(x ** 7 * (x ** 14 - 41 * x ** 7 + 54) - 1) < mpf(10) ** -40 for x in u])  # each b_k solves x^3 - 41x^2 + 54x - 1 = 0
```

It prints `True`, `True` and `[True, True, True]`. Change 41 to 42 and the last line becomes `[False, False, False]`.
To explore another prime, change `p` and the tuple `(1, 2, 3)` to `range(1, (p + 1) // 2)` in the `u = ...` line; that
line works for any odd prime, but the three checks below it are written for p = 7 only. The exact tables for p = 11 and
13 are in `paper/release/verify_deg11.py`.

## Words you will meet

- **Theta function φ(q)** - the sum 1 + 2q + 2q⁴ + 2q⁹ + ... of q raised to the square numbers.
- **Dissection piece** - one of the (p-1)/2 terms u_k in the split; b_k = u_k^p.
- **Algebraic integer** - a solution of x^n + a·x^(n-1) + ... + z = 0, where a, ..., z are whole numbers.
- **Unit** - an algebraic integer whose inverse is also one, such as 1 + √2.
- **Cyclotomic** - writable with fractions and cos(2π/N) for some N.
- **Galois symmetry** - a rule that swaps "twin" solutions of the same whole-number equation, such as √2 and -√2.
- **Number field** - a number system made by adding solutions of such equations to the fractions.
- **Idoneal numbers** - Euler's list of 65 numbers, from 1 to 1848 (one more might exist beyond 1848).
- **Integer relation search** - a computer method that finds whole-number coefficients linking high-precision numbers.
- **Ball arithmetic** - computing with numbers that carry guaranteed error bars.
- **Search floor** - a dated search of named sources; not proof that nobody did it before.

## Open doors

What this work leaves open, and what we noticed along the way but did not test, for anyone who wants to take the next step.

- **Does the first piece carry everything, at every prime?** At each prime p from 5 to 97 we proved (AI-refereed), prime by
  prime with certified computer arithmetic, that the first piece b_1 alone generates the whole number system F_p that
  holds all the pieces. Whether this holds at every prime is not proved: a general "separation" argument is missing. The
  same question for odd composite n is open when n is not a prime power. Both are listed in Section 8 of the paper.
  *Status:* UNTESTED observation from this work. *Start here:* Theorem M in section 7.4 of [PAPER.md](PAPER.md), and the
  certified minimal polynomials and the program `certmin.py` in `bundle/vectors/v5_method/`. *Ceiling:* one proof for all
  primes in place of 23 separate certificates.
- **Why products of sines, and are there more?** At p = 5, 7, 13 and 37 every piece is an exact product of sines, checked
  rigorously with ball arithmetic, but there is no conceptual reason on paper for why the exponents are what they are.
  The odd composite cases n = 9 and 25 are on the proved list of cyclotomic cases too, yet their sine forms were never
  computed. *Status:* UNTESTED observation from this work. *Start here:* section 5.3 of [PAPER.md](PAPER.md) (the
  exponent vectors) and `bundle/vectors/v5_method/stepd/stepd.py`; the paper suggests the cyclotomic-unit index as a
  route. *Ceiling:* a conceptual proof of the four sine identities, and explicit sine forms at n = 9 and 25.
- **Other modular functions at special points.** The arguments behind the Rogers-Ramanujan and even-level results (the
  even-level ones are still proof drafts, section 5.9) should
  work for any modular function with rational coefficients that tells apart all points of its curve (a Hauptmodul), for
  example those of Γ(3) and Γ(4), and the Rogers-Ramanujan fraction at other special points. This is a prediction, not
  tested. *Status:* UNTESTED observation from this work. *Start here:* sections 5.6, 5.9 and 7.6 of [PAPER.md](PAPER.md)
  (including the "every conjugate is real" test for abelian values, which the paper calls folklore-level), with
  `bundle/vectors/v3_rr/` and `bundle/vectors/v9_even/`. *Ceiling:* the abelian cases of these results extended, with
  proofs, to a whole family of modular functions.

## How to cite

```
Moki & Julio (2026). Ramanujan's septic theta identity at every odd prime: explicit analogues, a Galois rule, the abelian cases at every odd level, and Ramanujan's units. Version 1.0.1. Zenodo. https://doi.org/10.5281/zenodo.23790015
```

The DOI always resolves to the newest archived version. Version 1.0 is 10.5281/zenodo.23790016. Machine-readable: [CITATION.cff](CITATION.cff).
Text and figures: CC BY 4.0 ([LICENSE](LICENSE)). Code (all .gp, .py and .sh files): MIT ([LICENSE-CODE](LICENSE-CODE)).

v1.0.1: adds Open doors and figures; no change to the certified results.

## Related projects

- [debruijn-newman-degree-two](https://github.com/Hashirama1337s/debruijn-newman-degree-two): proven de Bruijn-Newman bounds below 1/2 for two degree-2 L-functions
- All projects: [the Moki & Julio lab map](https://github.com/Hashirama1337s)

---

*Prepared with AI assistance; what was checked, and by what, is stated above.*
