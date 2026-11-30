---
id: "pm-130-formalize"
type: step
program: "murres-chow-kunneth-conjectures"
title: "Formalize Murre's Chow-Kunneth Conjectures in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 14
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/murres-chow-kunneth-conjectures/#step-pm-130-formalize"
tags:
  - agihome/step
  - agihome/program/murres-chow-kunneth-conjectures
  - agihome/status/verified
---

# Formalize Murre's Chow-Kunneth Conjectures in Lean 4

Program: [[programs/murres-chow-kunneth-conjectures/index|Murre's Chow-Kunneth Conjectures]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Murre's Chow-Kunneth Conjectures: For every smooth projective irreducible complex variety X of dimension d, let CH^j(X)_Q denote cycles modulo rational equivalence, with Betti Q-cohomology. A correspondence pi in CH^d(X x X)_Q acts by pi_*(a)=(p_2)_*(p_1^*(a).pi). Murre's full A-D package asserts: (A) there exists a Chow-Kunneth decomposition, namely mutually orthogonal composition-idempotents pi_0,...,pi_(2d) in CH^d(X x X)_Q summing to the diagonal and inducing projection onto H^i(X,Q) for pi_i; (B) for EVERY such decomposition and 0<=j<=d, pi_i acts as zero on CH^j when i<j or i>2j; (C) for EVERY such decomposition define F^r CH^j as the intersection of ker(pi_i)_* for max(0,2j-r+1)<=i<=2j, r>=0, with empty intersection F^0=CH^j; these filtrations are equal for ALL decompositions satisfying A; (D) for EVERY such decomposition, F^1 CH^j equals ker(CH^j(X)_Q -> H^(2j)(X,Q)). Under A and B, F^(j+1)=0. No multiplicative or self-dual decomposition, explicit construction algorithm, functorial-extra requirement, or arbitrary-base-field enlargement is included.

## Dependencies

### Unlocks

- [[programs/murres-chow-kunneth-conjectures/pm-130-frontier|Map barriers, subcases & attack frontier for Murre's Chow-Kunneth Conjectures]]
- [[programs/murres-chow-kunneth-conjectures/task_efafacf50c91402f|Lean: rational equivalence and Chow groups]]
- [[programs/murres-chow-kunneth-conjectures/task_a75a73114a932292|Abstract Weil-cohomology schema structure]]
- [[programs/murres-chow-kunneth-conjectures/task_e65b45ca9a1ede46|Schema statement of Murre A-D]]
- [[programs/murres-chow-kunneth-conjectures/task_b759764598f12c4f|Inventory: intersection theory gaps]]

<!-- agihome:end -->

## Notes
