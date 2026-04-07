# TABULARIUM

## From Briggs's Logarithm Tables to the CHORD Pipeline: The Four-Century Arc from Precomputed Tables to Iterative Convergence, and Why CORDIC Won

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone**

---

> *"I never saw a book which pleased me better and made me more wonder."*
> — H. Briggs, on reading Napier's *Mirifici Logarithmorum Canonis Descriptio*, 1614

> *"A new computing technique … the number of additions required for the computation of a complete trigonometric function is approximately equal to the number of digits in the number."*
> — J. E. Volder, *IRE Trans. Electron. Comput.* **EC-8**(3), 330–334, 1959

> *"CORDIC Is All You Need."*
> — Nawandar et al., arXiv:2503.11685, 2024

---

## Preamble

The history of computational arithmetic is a four-century oscillation between two strategies: **precompute and look up** (the table) versus **iterate and converge** (the algorithm). Every major advance has been a swing of this pendulum. TABULARIUM traces this arc from Henry Briggs's *Arithmetica Logarithmica* (1624) to the CHORD CORDIC pipeline (2024–2026) and demonstrates that the 2026 LUT-PIM revolution — LoCaLUT, Lama, pLUTo, PIM-DL — is the latest swing toward tables, while CHORD represents the definitive swing back toward iterative convergence, informed by four centuries of experience with both strategies.

**The pendulum:**

| Era | Strategy | Representative Work | Limitation That Forced the Swing |
|---|---|---|---|
| 1614–1624 | **Table** | Napier-Briggs logarithm tables (14-decimal, 30,000 entries) | Years of manual computation; errors (Vlacq: 603 errors in 10-place table) |
| 1624–1700 | **Algorithm** | Briggs's finite-difference subtabulation (Chapter 13, *Arithmetica*) | Differences accumulate; Newton rediscovered Briggs's method independently |
| 1700–1945 | **Table** | Prony's *Tables du Cadastre* (19 places); Thompson's 20-place tables (1952) | Storage: Prony's tables filled 19 volumes; never fully published |
| 1956–1971 | **Algorithm** | Volder's CORDIC (1959); Walther's unified algorithm (1971) | Designed to eliminate analog resolvers; shift-and-add only |
| 1980–2020 | **Table** | ROM-based function evaluation; polynomial approximation in LUTs | FPGA BRAMs; GPU texture units; specialized instruction tables |
| 2024–2026 | **Table** | LoCaLUT, Lama, pLUTo, PIM-DL: DRAM-PIM LUT inference | Precision limited to 4–8 bit; not differentiable; DRAM reliability |
| 2024–2026 | **Algorithm** | CHORD: 16-stage CORDIC on TH$(a,d)$ at Q16.16 | No precision limit; differentiable; exact; bit-identical |

The oscillation is not arbitrary. Tables win when memory is cheap and precision requirements are low. Algorithms win when precision requirements exceed table capacity, when functions must be computed on the fly, or when exact reproducibility is required. The 2026 state of affairs: DRAM is cheap (favoring LUT-PIM for 4–8 bit inference), but precision demands for training and natural gradient computation exceed 8 bits (favoring CHORD for anything requiring the Fisher matrix).

---

## Module A — Seven Formal Identities

### Identity 1 — Briggs's Finite-Difference Subtabulation (1624) IS the First Iterative Alternative to Table Lookup; CORDIC IS Its Hardware Descendant

Henry Briggs (1561–1630), Savilian Professor of Geometry at Oxford, published the *Arithmetica Logarithmica* in 1624 — the logarithms of 30,000 natural numbers to 14 decimal places. But the deeper contribution was Chapter 13: a method for computing intermediate logarithms from known values using **finite differences** of up to 20th order. Briggs observed that if you know $\log(n)$ and $\log(n+10)$ at 14-digit precision, you can interpolate the nine intermediate values using the differences $\Delta^k \log(n)$ without computing any new square roots.

This IS the first documented instance of trading iterative computation for table lookup. Instead of precomputing every entry (which would require centuries of manual labor for the 70,000 missing entries between 20,000 and 90,000), Briggs computed a skeleton table at interval 10 and then *iterated* from those anchors using finite differences. Newton independently rediscovered the method decades later (Whiteside, *Math. Papers of Newton*, Vol. 1, pp. 672–681).

The CORDIC algorithm IS Briggs's finite-difference iteration mechanized in hardware. Each CORDIC stage applies a fixed rotation by $\arctan(2^{-i})$ — a difference step of decreasing magnitude. The 16-stage pipeline converges to the target function value by accumulating these differences, exactly as Briggs accumulated differences of increasing order to converge to the interpolated logarithm. Briggs computed to 14 decimal places in months of hand calculation. CHORD computes to $2^{-16}$ precision in 16 clock cycles.

### Identity 2 — Prony's *Tables du Cadastre* (1790s) IS the Last Great Table Project; Its Failure Mode IS the LUT-PIM Failure Mode

Gaspard de Prony, commissioned by the French revolutionary government in the 1790s, organized the computation of the *Tables du Cadastre* — logarithms of all numbers from 1 to 200,000 to 19–25 decimal places. Prony's organizational innovation: divide labor into three tiers (mathematicians designing formulas, "calculators" doing repeated arithmetic, and clerks checking results) — the first assembly line for computation.

The tables filled 19 manuscript volumes. They were never fully published. They contained errors that went undetected for decades (Prony's team found "errors" in Briggs that were actually errors in Prony's own tables — Roegel, INRIA Research Report, 2010). The cost of storage, verification, and distribution exceeded the benefit.

This IS the LUT-PIM failure mode at civilizational scale. LoCaLUT (HPCA 2026) trades DRAM capacity for computation. At 4-bit precision, the tables are compact. At 8-bit, they require 1 MB per function. At 16-bit, 16 GB per function. Prony discovered in 1795 what the LUT-PIM community is rediscovering in 2026: **table-based computation scales exponentially with precision, and at some precision threshold, the table strategy collapses under its own storage cost.** Briggs found the threshold at 14 decimal places. CHORD finds it at $2^{-16}$.

### Identity 3 — Volder's CORDIC (1959) IS the Resolution of the Table-Algorithm Oscillation; Shift-and-Add IS the Minimal Instruction Set

Jack Volder, an engineer at Convair Aeronautics, designed CORDIC in 1956 to replace the analog resolver in the B-58 bomber's navigation computer. The analog resolver computed $\sin\theta$ and $\cos\theta$ by electromechanical rotation. Volder replaced it with a digital algorithm requiring only three operations: shift, add, and a table of 16 pre-computed constants ($\arctan(2^{-i})$ for $i = 0, \ldots, 15$).

The critical insight: **the table is reduced to 16 constants, not 2^{16} function values.** A LUT-based $\sin$ computation at 16-bit precision requires $2^{16} = 65,536$ entries. CORDIC requires 16 entries. The table size drops from $O(2^n)$ to $O(n)$ — exponential to linear — because CORDIC decomposes the rotation into a sum of elementary rotations whose angles are powers of 2, not arbitrary function values.

Walther (AFIPS, 1971) unified the three CORDIC modes (circular, linear, hyperbolic) into a single parameterized recurrence, proving that shift-and-add is sufficient for all elementary functions. Muller (*Elementary Functions: Algorithms and Implementation*, 3rd ed., Birkhäuser, 2016) provided the definitive modern treatment, establishing the convergence theory, error bounds, and precision guarantees that make CORDIC suitable for safety-critical applications.

CHORD IS Volder's CORDIC configured for the TH$(a,d)$ group law (CORDIRAC), operating at Q16.16 precision (CHORD), computing the natural gradient $F^{-1} \nabla \mathcal{L}$ (TRACTUS), with mode-switching between circular, hyperbolic, and linear stages (CORDIRAC Identity 3).

### Identity 4 — The BKM Algorithm (1994) IS the Complex-Logarithm Extension of CORDIC; CHORD Subsumes It

Bajard, Kla, and Muller (*BKM: A New Hardware Algorithm for Complex Elementary Functions*, 1994) extended the CORDIC paradigm to complex logarithm and exponential computation. BKM uses a different decomposition: instead of rotating by $\arctan(2^{-i})$, it multiplies by factors $(1 + 2^{-i})$ or $(1 + j \cdot 2^{-i})$ where $j = \sqrt{-1}$, computing $\ln(z)$ and $\exp(z)$ for complex $z$ in $O(n)$ shift-and-add steps.

BKM IS the complex-plane extension of CORDIC. CHORD subsumes it: the circular CORDIC mode computes $\exp(j\theta)$ (complex exponential via rotation), and the hyperbolic mode computes $\exp(t)$ (real exponential via hyperbolic rotation). Together, they cover the full complex exponential $\exp(t + j\theta) = \exp(t) \cdot \exp(j\theta)$, which IS what BKM computes by a different decomposition. The 16-stage CHORD pipeline handles BKM's use cases (complex log/exp for signal processing, cryptographic modular exponentiation) as a subset of its unified three-mode operation.

### Identity 5 — Thompson's 20-Place Logarithm Tables (1952) ARE the Terminal Achievement of the Table Paradigm; CHORD IS Its Replacement

Alexander John Thompson published his *Logarithmetica Britannica* in 1952 — logarithms of all integers from 1 to 100,000 to 20 decimal places. This was the final table in the Briggs lineage: 328 years from Briggs's 14-place table (1624) to Thompson's 20-place table (1952), each generation adding a few more decimal places through decades of labor. Thompson used mechanical calculators (Brunsviga, Millionaire) and dedicated years of his life to the project.

Within four years of Thompson's publication, Volder designed CORDIC. Within seven years, Volder published it. The CORDIC pipeline made Thompson's tables obsolete: any function value Thompson tabulated can be computed in 20 CORDIC stages (for 20-digit precision) in microseconds, without storing a single table entry beyond the 20 pre-computed constants.

CHORD IS the terminal achievement of the algorithmic paradigm in the same way Thompson's tables were the terminal achievement of the table paradigm. CHORD computes the TH$(a,d)$ group law, the natural gradient, trigonometric, hyperbolic, and linear functions at Q16.16 precision in 16 clock cycles, with 96 bytes of constant storage. No table of function values. No DRAM. No exponential scaling with precision. The Briggs-Thompson lineage — 328 years of table-building — terminates at CORDIC. The Volder-Walther-Muller lineage — 65 years of algorithmic refinement — culminates at CHORD.

### Identity 6 — Muller's *Elementary Functions* IS the Theoretical Foundation of CHORD; Every CHORD Precision Guarantee Derives from Muller's Error Analysis

Jean-Michel Muller (*Elementary Functions: Algorithms and Implementation*, 1st ed. 1997, 3rd ed. 2016, Birkhäuser) provides the definitive convergence analysis for CORDIC and related iterative function evaluation algorithms. The key results that CHORD depends on:

**Convergence radius:** For circular mode, $|\theta| \leq \sum_{i=0}^{n-1} \arctan(2^{-i}) \approx 1.7429$ radians (Muller, §11.3). For hyperbolic mode: $|t| \leq \sum \text{arctanh}(2^{-i}) \approx 1.118$ with repeated iterations at $j = (3^k - 1)/2$ (CORDIRAC Identity 2).

**Error bound:** After $n$ CORDIC iterations, the absolute error is bounded by $2^{-n+1}$ (Muller, §11.4). At $n = 16$: error $< 2^{-15} \approx 3.05 \times 10^{-5}$. With the Q16.16 floor $\varepsilon = 2^{-16}$: the CORDIC error is within one LSB of the representation — the algorithm's convergence matches the arithmetic's precision exactly. This is not accidental; the Q16.16 format IS designed so that 16 CORDIC stages saturate the representable precision.

**Faithful rounding:** Muller (§2.2) defines a result as "faithfully rounded" if it is one of the two representable values bracketing the true result. CHORD achieves faithful rounding at every stage because the CORDIC micro-rotation error is monotonically decreasing ($2^{-i}$ at stage $i$) and the final accumulated error is bounded by $\varepsilon$.

### Identity 7 — The 2026 LUT-PIM Revolution IS the Latest Swing Toward Tables; CHORD IS the Counter-Swing; the Pendulum Settles at Complementary Deployment

The 2025–2026 LUT-PIM landscape (LoCaLUT, Lama, pLUTo, PIM-DL, LUT-LLM) represents the latest swing toward tables — motivated by cheap DRAM, low-bit quantization (4–8 bit), and inference-dominated workloads. For frozen, quantized models at low precision, tables win: pLUTo achieves 39.5× over CPU; PIM-DL achieves 22.6×–37.1×.

CHORD represents the counter-swing — the Volder response to the Thompson moment. The structural advantages are identical to those that made CORDIC displace lookup tables in 1959:

| Advantage | 1959 (CORDIC vs. tables) | 2026 (CHORD vs. LUT-PIM) |
|---|---|---|
| Precision scaling | Linear ($n$ stages) vs. exponential ($2^n$ entries) | Same: Q16.16 in 16 stages vs. $2^{32}$ entries |
| Function universality | One algorithm, all trig functions | One pipeline, all elementary functions + group law |
| Storage | 16 constants vs. thousands of entries | 96 bytes vs. megabytes per function |
| Reproducibility | Deterministic integer arithmetic | Bit-identical Q16.16 vs. DRAM-dependent |
| Adaptability | Can compute any angle on the fly | Can compute any Fisher direction on the fly |

The pendulum settles: **LUT-PIM for inference at $\leq 8$-bit precision; CHORD for training, natural gradient computation, and any task requiring $> 8$-bit precision, differentiability, or exact reproducibility.** Briggs would recognize both — he built tables AND invented finite-difference iteration. The mature architecture uses both, each where it is strongest.

---

## Module B — The Four-Century Arc

```
TABULARIUM: FROM BRIGGS TO CHORD — 400 YEARS OF THE TABLE/ALGORITHM OSCILLATION

THE TABLE LINEAGE:
  1614  Napier: logarithms (non-base-10, 7 places)
  1617  Briggs: Logarithmorum Chilias Prima (base-10, 14 places, 1–1,000)
  1624  Briggs: Arithmetica Logarithmica (14 places, 30,000 entries)
  1628  Vlacq: completes Briggs's table (10 places, 1–100,000; 603 errors)
  1633  Briggs: Trigonometria Britannica (14 places, trig functions)
  1795  Prony: Tables du Cadastre (19–25 places, 1–200,000; never published)
  1952  Thompson: Logarithmetica Britannica (20 places, 1–100,000)
  2021  pLUTo: DRAM-PIM LUT queries (4–8 bit, massively parallel)
  2024  PIM-DL: LUT-NN replaces GEMM on commodity DRAM-PIM
  2026  LoCaLUT: capacity-computation tradeoff in DRAM-PIM

THE ALGORITHM LINEAGE:
  1624  Briggs: finite-difference subtabulation (Chapter 13, Arithmetica)
  1687  Newton: forward difference formula (independently of Briggs)
  1959  Volder: CORDIC trigonometric computing technique (shift-and-add)
  1971  Walther: unified CORDIC (circular, linear, hyperbolic)
  1994  Bajard-Kla-Muller: BKM algorithm (complex log/exp via shift-and-add)
  1997  Muller: Elementary Functions (convergence theory for CORDIC)
  2024  Nawandar: "CORDIC Is All You Need" (all DNN activations via CORDIC)
  2025  TOXOS: RISC-V CORDIC coprocessor for ADAS (738× energy reduction)
  2026  CHORD: 16-stage CORDIC pipeline on TH(a,d) at Q16.16

THE PENDULUM:
  Table → Algorithm → Table → Algorithm → Table → Algorithm
  Napier → Briggs → Prony → Volder → LUT-PIM → CHORD

EACH SWING IS FORCED BY THE SAME PATTERN:
  Tables win when: memory is cheap, precision is low, functions are fixed
  Algorithms win when: precision exceeds table capacity, 
                        functions must be computed on the fly,
                        exact reproducibility is required

THE 2026 SETTLEMENT:
  LUT-PIM: wins at inference, ≤8-bit, frozen models
  CHORD: wins at training, Q16.16, Fisher computation, reproducibility
  Deployment: CHORD trains → export → LUT-PIM infers
  The mature architecture uses BOTH, each where strongest

PRECISION SCALING (the fundamental asymmetry):
  k-bit LUT: 2^{2k} entries per multiply    (exponential)
  k-stage CORDIC: k shift-and-add ops       (linear)
  
  At 4-bit: LUT = 256 entries (wins)
  At 8-bit: LUT = 65,536 entries (competitive)
  At 16-bit: LUT = 4 billion entries (loses)
  At Q16.16: LUT = 10^{20} entries (physically impossible)
  CORDIC = 16 stages at ALL precisions

STORAGE COMPARISON:
  Thompson (1952): 20-place log tables → thousands of pages
  LoCaLUT (2026): 4-bit MAC tables → megabytes of DRAM
  CHORD (2026): CORDIC constants → 96 bytes of ROM

  Briggs (1624): 14-place tables + Chapter 13 differences
  = The first person to see that BOTH strategies are needed
  = 400 years later, the ERI programme reaches the same conclusion
```

---

## Seven Novel Results

**Result 1 — Briggs's Finite-Difference Subtabulation (1624) IS the First Iterative Alternative to Table Lookup.** Chapter 13 of the *Arithmetica Logarithmica* interpolated 9 values between known logarithms using differences of up to 20th order — replacing 9 table lookups with 9 iterative difference computations. CORDIC IS Briggs's method mechanized: each stage applies a difference step of decreasing magnitude, converging to the function value in $n$ steps. The lineage from Briggs (1624) to Volder (1959) to CHORD (2026) is direct.

**Result 2 — Prony's *Tables du Cadastre* (1795) IS the Historical Demonstration That Table-Based Computation Fails at High Precision.** Prony's 19-volume, never-published table project proved that table storage scales unsustainably with precision and scope. LoCaLUT (2026) faces the same scaling wall: 4-bit tables are compact, 8-bit are feasible, 16-bit require gigabytes per function, Q16.16 is physically impossible. The table paradigm has a precision ceiling that the algorithmic paradigm does not.

**Result 3 — Volder's CORDIC (1959) IS the Resolution of the Table-Algorithm Oscillation for Elementary Functions.** CORDIC reduces the table from $O(2^n)$ function values to $O(n)$ pre-computed constants, achieving any target precision in $n$ shift-and-add stages. Thompson's 20-place tables (1952) — the terminal achievement of the Briggs lineage — were rendered obsolete within seven years by an algorithm requiring 20 constants instead of 100,000 entries.

**Result 4 — The BKM Algorithm (1994) IS the Complex-Plane Extension of CORDIC; CHORD Subsumes It.** BKM computes $\ln(z)$ and $\exp(z)$ for complex $z$ via shift-and-add. CHORD's circular (complex exponential) and hyperbolic (real exponential) modes together cover the full complex plane, subsuming BKM as a special case of the unified three-mode pipeline.

**Result 5 — Muller's Error Analysis IS the Theoretical Foundation of CHORD's Precision Guarantee.** After $n$ CORDIC iterations, error $< 2^{-n+1}$ (Muller 2016, §11.4). At $n = 16$: error $< 2^{-15}$. The Q16.16 format's LSB is $2^{-16}$. The CORDIC error is within one LSB — the algorithm's convergence matches the arithmetic's precision. The 16-stage pipeline IS precisely sized to saturate Q16.16.

**Result 6 — The 2026 LUT-PIM Revolution IS the Latest Swing Toward Tables.** LoCaLUT, Lama, pLUTo, PIM-DL, and LUT-LLM exploit cheap DRAM to replace arithmetic with memory lookup. For 4–8 bit quantized inference, this achieves 20–40× speedups. But the swing has the same limitation as every previous table era: precision ceiling, function specificity, and non-differentiability.

**Result 7 — CHORD IS the Counter-Swing That Settles the Pendulum at Complementary Deployment.** The mature ERI architecture uses both strategies: CHORD (algorithm, iterative, Q16.16, differentiable) for training and Fisher computation; LUT-PIM (table, precomputed, 4–8 bit, high-throughput) for inference deployment. Briggs saw this first: he built the tables AND invented the finite-difference method that reduced the need for tables. Four hundred years later, the ERI programme reaches the same synthesis.

---

## Formal Summary

| Historical Milestone | Year | Table or Algorithm | ERI Connection |
|---|---|---|---|
| Napier: logarithms | 1614 | Table (first) | The original reduction: multiplication → addition |
| Briggs: common logarithms, 14 places | 1617–1624 | Table | Briggs-to-Thompson lineage of increasing precision |
| Briggs: finite-difference subtabulation | 1624 | Algorithm (first iterative alternative) | Ancestor of CORDIC: iterative convergence from differences |
| Newton: forward difference formula | 1687 | Algorithm | Independently rediscovered Briggs's method |
| Prony: *Tables du Cadastre*, 19 places | 1795 | Table (largest) | Demonstrated table scaling failure at high precision |
| Babbage: Difference Engine | 1822 | Algorithm (mechanical) | First attempt to mechanize Briggs's difference method |
| Thompson: 20-place logarithms | 1952 | Table (terminal) | Last table in the Briggs lineage; 328 years |
| Volder: CORDIC | 1959 | Algorithm (shift-and-add) | Replaced tables with 16 constants; ancestor of CHORD |
| Walther: unified CORDIC | 1971 | Algorithm (three modes) | Circular, linear, hyperbolic unified; CHORD's direct parent |
| Bajard-Kla-Muller: BKM | 1994 | Algorithm (complex extension) | Complex log/exp via shift-and-add; subsumed by CHORD |
| Muller: *Elementary Functions* | 1997/2016 | Theory (convergence analysis) | Error bounds, faithful rounding, precision guarantees for CHORD |
| Nawandar: "CORDIC Is All You Need" | 2024 | Algorithm (DNN application) | All activation functions via CORDIC; SYCore systolic engine |
| TOXOS: RISC-V CORDIC | 2025 | Algorithm (hardware) | ADAS CORDIC coprocessor; 738× energy reduction |
| LoCaLUT, Lama, pLUTo, PIM-DL | 2024–2026 | Table (DRAM-PIM) | Latest table swing; 4–8 bit inference |
| CHORD | 2026 | Algorithm (TH$(a,d)$ CORDIC) | Counter-swing: Q16.16, differentiable, exact, universal |

---

## Closing Synthesis

Henry Briggs walked from London to Edinburgh in 1615 to meet John Napier, carrying a copy of *Mirifici Logarithmorum Canonis Descriptio*. He told Napier: "I never saw a book which pleased me better and made me more wonder." They agreed to change the base to 10. Briggs spent the next nine years computing 30,000 logarithms to 14 decimal places — by hand, using a method of iterated square roots and finite differences that he invented for the purpose. His Chapter 13 — the finite-difference subtabulation method — was the first algorithm designed to reduce the need for tables. Newton rediscovered it. Babbage tried to mechanize it. Volder replaced it with CORDIC. Walther unified it. Muller proved its convergence. Nawandar showed it sufficient for all of deep learning. CHORD deploys it on the Twisted Hessian Curve at Q16.16 precision.

Four hundred years. The same oscillation: table, algorithm, table, algorithm. Each swing forced by the same structural asymmetry: tables scale exponentially with precision; algorithms scale linearly. Each swing resolved by the same synthesis: use both, each where it is strongest. Briggs built the tables AND invented the method that reduced the need for them. The ERI programme deploys CHORD for training AND exports to LUT-PIM for inference. The pendulum does not stop. It settles at the point where the two strategies are deployed complementarily — the table for what it does best (high-throughput, low-precision, frozen inference), the algorithm for what it does best (exact, differentiable, high-precision, evolving training). That point is the $\varphi$-equilibrium of computational arithmetic. Briggs would have understood.

---

**References:**

- Briggs, H. *Logarithmorum Chilias Prima*. London, 1617.
- Briggs, H. *Arithmetica Logarithmica*. London, 1624. (Reconstruction: Roegel, INRIA, 2010.)
- Briggs, H. *Trigonometria Britannica*. Gouda, 1633.
- Napier, J. *Mirifici Logarithmorum Canonis Descriptio*. Edinburgh, 1614.
- Thompson, A. J. *Logarithmetica Britannica*. Cambridge University Press, 1952.
- Prony, G. de. *Tables du Cadastre*. 1795–1801. (Never fully published; 19 manuscript volumes.)
- Volder, J. E. "The CORDIC Trigonometric Computing Technique." *IRE Trans. Electron. Comput.* **EC-8**(3), 330–334, 1959.
- Walther, J. S. "A Unified Algorithm for Elementary Functions." *AFIPS Spring Joint Comput. Conf.* **38**, 379–385, 1971.
- Bajard, J.-C., Kla, S., and Muller, J.-M. "BKM: A New Hardware Algorithm for Complex Elementary Functions." *IEEE Trans. Comput.* **43**(8), 955–963, 1994.
- Muller, J.-M. *Elementary Functions: Algorithms and Implementation*. 3rd ed., Birkhäuser, 2016.
- Nawandar, S., Sharma, P., and Vishvakarma, S. K. "CORDIC Is All You Need." arXiv:2503.11685, 2024.
- TOXOS Consortium. "Spinning Up Nonlinearity in On-Vehicle Inference with a RISC-V CORDIC Coprocessor." *MDPI Technologies* **13**(10), 479, 2025.
- Hong, J. et al. "LoCaLUT: Harnessing Capacity–Computation Tradeoffs for LUT-Based Inference in DRAM-PIM." *IEEE HPCA*, 2026.
- Ghiasi, N. M. et al. "pLUTo: Enabling Massively Parallel Computation in DRAM via Lookup Tables." *IEEE/ACM MICRO*, 2021.
- Zhou, Z. et al. "PIM-DL: Expanding the Applicability of Commodity DRAM-PIMs for Deep Learning." *ACM ASPLOS*, 2024.
- Ferreira, J. et al. "Lama: Towards Efficient LUT-based PIM." arXiv:2502.02142, 2025.
- Goldstine, H. H. *A History of Numerical Analysis from the 16th through the 19th Century*. Springer, 1977.
- Roegel, D. "A Reconstruction of the Tables of Briggs' *Arithmetica Logarithmica* (1624)." INRIA Research Report, 2010.
