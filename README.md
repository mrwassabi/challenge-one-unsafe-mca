# Challenge One: Machine-Verified Unsafe MCA Bound

This repository contains a research result on the unsafe side of Challenge One, together with a Lean 4 formalization and a reproducibility package.

The project studies maximum correlated agreement (MCA) for Reed–Solomon codes over a finite field, focusing on an instance with an evaluation domain of size \(2^{20}\).

## Main result

For the exact instance studied, the accompanying work reports that for every agreement parameter

\[
A \leq 265,487,
\]

there exists a line with at least \(Q/4\) bad parameters. Consequently,

\[
\varepsilon_{\mathrm{mca}} \geq \frac14 > 2^{-128}.
\]

This establishes an explicit unsafe region for the instance.

**This does not solve Challenge One.** The exact threshold remains unknown, and the safe-side bound has not been formalized in Lean.

## Formal verification

The accompanying Lean project reports the following environment:

- Lean 4.37.1
- Mathlib v4.37.1
- Mathlib commit `58f6e1ab`

The reported formalization covers:

- A primality certificate for the field modulus \(Q\).
- The multiplicative order of the evaluation-domain generator.
- The second-moment bound.
- The averaging argument establishing the existence of a bad line.
- Kernel-checked arithmetic inequalities.
- Monotonicity and the resulting unsafe-side conclusion.

The reported verification includes no `sorry`, `admit`, custom axioms, or `native_decide`; `leanchecker` replay; and a clean rebuild from a fresh copy. The reported trust base includes `propext`, `Classical.choice`, and `Quot.sound`.

These are claims reported by the project's development log and should be independently reproduced and reviewed before being treated as independently audited.

## Current bounds

| Result | Agreement parameter | Status |
|---|---:|---|
| Unsafe region | \(A \leq 265,487\) | Reported Lean-verified |
| Density-method limitation | \(A = 265,488\) | Reported Lean-verified |
| Published safe bound | \(A \geq 524,290\) | Computationally verified; not formalized |
| Exact threshold | Unknown | Open |

The unsafe and safe bounds do not match. The exact threshold is not established.

## Mathematical background and scope

The unsafe-side argument uses a random-word density method related to the Diamond–Gruen and Crites–Stewart approach. This project does not claim to have invented that general method. Its reported contributions are an exact second-moment argument, an additional agreement value beyond the Crites–Stewart bound as restated by ABF, a proof of the method's limitation at the next value, and a machine-checked formalization of the exact instance.

The novelty comparison described in the paper is limited; it is not a comprehensive survey of all relevant literature.

## Files in this repository

Add these two release artifacts alongside this README:

- `unsafe_mca.pdf` — the research paper.
- `unsafe-mca-instance.zip` — the reproducibility package containing the Lean project, certificate scripts, Python cross-checks, paper source, and checksums.

The ZIP should be extracted separately when reproducing the formal verification. Follow the README included inside that archive for its exact build instructions.

## Reproduction

The reported clean rebuild used Lean 4.37.1 and Mathlib v4.37.1 and completed in approximately 3.5 minutes.

To reproduce:

1. Download `unsafe-mca-instance.zip`.
2. Extract it into a fresh directory.
3. Follow the instructions in the archive's README.
4. Run the documented Lean build and `leanchecker` replay commands.
5. Compare the resulting checksums with those supplied in the archive, where applicable.

Do not rely solely on the summary in this repository; the archive's actual build instructions and source files are authoritative.

## Limitations and open problems

This release does not establish:

1. The exact MCA threshold for Challenge One.
2. A matching safe-side bound.
3. A Lean formalization of the published safe bound.
4. Comprehensive novelty against all relevant literature.

A proposed next direction is to investigate whether the 2-adic structure of the evaluation domain can yield stronger safe-side bounds through a recursive folding argument. That direction is conjectural and is not part of the proved results in this release.

## Acknowledgments

This work was developed with AI-assisted mathematical collaboration. The paper and formalization should be independently reviewed by researchers familiar with coding theory, finite fields, and Lean.

Corrections, questions, and independent verification are welcome.
