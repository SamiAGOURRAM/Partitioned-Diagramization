# Partitioned Diagramization: A Data-Driven Approach for Synthesizing Aggregate Invariants

This repository contains the technical draft of a paper detailing a novel, data-driven technique for the automated verification of array-manipulating programs that compute aggregate properties (e.g., sum, count, max). This work was conducted as part of an internship at the **Institut de Recherche en Informatique Fondamentale (IRIF)** in Paris.

---

## Abstract

The automatic verification of software is a cornerstone of computer science, yet programs that operate on collections of data remain a significant challenge. This difficulty is compounded when programs compute aggregate properties of arrays, as the logical theories required to reason about them are often undecidable or computationally intractable for modern SMT solvers.

This paper introduces **Partitioned Diagramization**, a method that extends the philosophy of the *diagramization* technique presented at CAV'25. Our approach enables a machine learning-based learner to synthesize complex, existentially quantified loop invariants involving aggregation. We achieve this by transforming complex program states, which include arrays, into a set of simpler, purely scalar representations called *partitioned diagrams*. This abstraction allows a decision-tree learner to discover relationships that would otherwise be out of reach.

---

## Contributions

The full paper details:

* The formal theoretical framework for Partitioned Diagramization.
* The dual translation rules for existential properties.
* Proofs of soundness and convergence for the method.
---

## Context

This paper serves as the formal foundation for the work and results presented in my internship report.
