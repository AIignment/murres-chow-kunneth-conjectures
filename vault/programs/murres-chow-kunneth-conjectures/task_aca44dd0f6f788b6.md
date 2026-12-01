---
id: "task_aca44dd0f6f788b6"
type: step
program: "murres-chow-kunneth-conjectures"
title: "Lean: div f has locally finite support"
kind: "think"
status: "verified"
weight: 10
downstream: 4
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/murres-chow-kunneth-conjectures/#step-task_aca44dd0f6f788b6"
tags:
  - agihome/step
  - agihome/program/murres-chow-kunneth-conjectures
  - agihome/status/verified
---

# Lean: div f has locally finite support

Program: [[programs/murres-chow-kunneth-conjectures/index|Murre's Chow-Kunneth Conjectures]] · Status: `verified` · Kind: `think` · Weight: 10

## Statement

In Lean 4 + Mathlib, for X a locally Noetherian integral scheme and f a nonzero element of X.functionField, prove that z |-> AlgebraicGeometry.Scheme.ord f z has locally finite support, and define div f : AlgebraicGeometry.AlgebraicCycle X Z with div (f*g) = div f + div g for f, g nonzero. Proof route: affine cover, f = a/b, codim-1 points with nonzero ord lie in V(a) or V(b) and are minimal primes over (a) or (b), finitely many in a Noetherian ring. Must compile with no sorry/axiom.

## Dependencies

### Requires

- [[programs/murres-chow-kunneth-conjectures/task_efafacf50c91402f|Lean: rational equivalence and Chow groups]]

### Unlocks

- [[programs/murres-chow-kunneth-conjectures/task_570cf4c9af41c6c6|Lean: principal cycles and Chow groups]]

<!-- agihome:end -->

## Notes
