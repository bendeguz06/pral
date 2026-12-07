# pral

pral is an independent implementation, written from scratch, of the self-supervised theorem discovery method described by Ota, Osa and Harada in [arXiv:2606.28747](https://arxiv.org/abs/2606.28747). It is not affiliated with the authors.

## Scope

For now pral works only with propositional logic in a Hilbert-style axiomatic system: three axiom schemas and modus ponens. The aim is to reproduce what the paper reports. An agent starts with no training data and learns a goal-conditioned policy from its own proof search. After each generation, some of the theorems it has proved are added to a library and become actions it can use directly.

## Components

- A symbolic proof environment covering formulas, unification, the axioms and modus ponens.
- A Transformer policy that chooses the next proof step from the current stack and a target formula.
- A training loop that turns every theorem the agent happens to reach into a training example for that theorem as a goal.
- A proof checker that replays each proof independently of the policy, expanding library lemmas back into axioms.

## Status

No code has been written yet. The design is in [docs/implementation.md](docs/implementation.md), which summarizes the paper's results, the reference configuration and the test plan.

## Plans

The first goal is to reproduce the paper's experiments and compare the results with its published numbers. After that, possible directions include changes to the model architecture, larger runs, and formal systems more expressive than propositional logic.
