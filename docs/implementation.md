# pral: Self-Supervised Theorem Discovery

**Research summary and reproduction specification — v0.1, December 2026**

## Abstract

pral aims to independently reproduce the axiomatic theorem-discovery method of Ota, Osa and Harada [1]. The project combines a trusted symbolic proof machine with a randomly initialized goal-conditioned neural policy. Its training data arise solely from its own search. Selected certified theorems become reusable actions. This document describes published results and proposed implementation interfaces; it does not report experiments conducted by pral.

## 1. Published results

The authors report approximately 82, 5,800, 12,000, 16,000, 19,000 and 21,000 discovered formulas across six generations (Fig. 4). They select 38 lemma actions and cover 9 of 30 held-out propositional problems curated from Kleene by Poesia et al. [2]. Figure 5 reports GPT-3.5, GPT-4o, GPT-5 low, medium and high at approximately 3%, 10%, 17%, 17% and 23%, respectively. The comparisons are specific to this task and protocol. Supplying the generated library to external LLMs also improves several baselines (Fig. 6). These are published results, not pral measurements.

## 2. Formal substrate

Represent formulas as immutable trees: `Var(id)`, `Bottom`, `Imp(left,right)`. Expand negation as `A -> Bottom`, disjunction as `(A -> Bottom) -> B`, conjunction as `(A -> (B -> Bottom)) -> Bottom`, and biconditional as the conjunction of both implications.

The Hilbert schemas are:

- Ax1: $A\\to(B\\to A)$
- Ax2: $(A\\to(B\\to C))\\to((A\\to B)\\to(A\\to C))$
- Ax3: $(\\neg A\\to\\neg B)\\to(B\\to A)$

An axiom or lemma push uses fresh metavariables. Modus ponens unifies the top formula with an implication whose antecedent unifies with the second stack item; it replaces the pair with the substituted consequent. Use an occurs check and consistent substitutions. The initial stack is empty. A singleton stack constitutes a reached theorem. Example identity certificate: `Ax1 Ax1 Ax2 MP MP`.

## 3. Learning and library expansion

The policy predicts an action conditioned on the current stack and goal. Bootstrap a goal buffer using random legal rollouts. Sample goals uniformly, generate trajectories, and record every singleton stack and its prefix. For each reached theorem f at step t, construct examples `(S_i, a_i, f)` for every i < t. Train by masked cross entropy. Clear the training set at each iteration while retaining the goal buffer within the generation. Record goal sampling and success counts n and m. Remove strict specializations using directional matching, then rank candidates by ascending smoothed reprovability `(m+1)/(n+2)`. Select the generation quota and add certified lemma actions. Train a new randomly initialized policy for the next action space. Keep a separate persistent archive of all certificates.

## 4. Required interfaces (proposed)

| Module | Functions | Contract |
|---|---|---|
| formula | parse, canonicalize, to_rpn | Immutable AST; canonical variable renaming preserves repeated variables |
| unification | unify, substitute, occurs_check, freshen | Most general unifier or explicit failure; fresh variables per push |
| axioms | ax1, ax2, ax3 | Construct fresh schema instances |
| environment | reset, step, modus_ponens, legal_actions | Deterministic transitions; reject illegal actions without mutation |
| verifier | verify_proof, expand_proof | Replay certificates independent of policy; expand lemmas recursively; reject cycles |
| tokenizer | encode_formula, encode_observation | RPN formula tokens, goal/stack separators, padding |
| policy | forward, sample_action | Masked categorical distribution over current action vocabulary |
| rollout | random_rollout, policy_rollout | Record immutable states, masks, actions and reached formulas |
| buffer | add_theorem, sample_goal, record_attempt | Deduplicate canonical formulas, retain certificates, track goal success |
| dataset | extract_prefixes, build_dataset | Hindsight relabeling for every reached singleton |
| trainer | masked_loss, train_iteration | Optimize on current iteration examples only |
| library | subsumes, filter_general, rank_theorems, expand_library | Directional matching, ranking and certified action registration |
| generation | train_generation, run_discovery | Train fresh policy, extract lemmas, persist artifacts |
| benchmark | load_benchmark, evaluate | Held-out coverage and checker-verified proof success |

## 5. Reference configuration

Appendix A of [1] specifies six generations, 25 iterations per generation, 8192 episodes per iteration, horizon 7, rollout batches 2048, and extraction quotas `[20,10,5,2,1,0]`. The maximum rollout budget is 8,601,600 simulator steps. The Transformer has width 128, four blocks, four heads, feed-forward width 512, dropout 0.1 and learned positional embeddings. Input length is 1024 tokens; the observation contains the goal then the stack in symbol-level RPN, separated and padded. Adam learning rate is 0.001, training batch size 512, one epoch per iteration. Illegal actions are masked at sampling and loss computation. Action vocabulary sizes are 4, 24, 34, 39, 41, 42.

## 6. Verification and experimental plan

1. Unit-test AST round-trips, alpha-renaming, unification, occurs-check rejection and directional subsumption.
2. Verify identity proof and reject malformed or non-singleton certificates. Independently replay all extracted certificates and primitive expansions.
3. Enumerate legal short trajectories to establish a deterministic symbolic baseline. Check the horizon mask against reachable singleton states: with depth d and r moves remaining, a push requires d+1-1 <= r-1; MP requires valid unification. Exact terminal conventions must be documented.
4. Run a small seeded CPU smoke test, then train with the published configuration. Log theorem counts, selected lemmas, policy loss, goal success, runtime, and seeds.
5. Compare random search, learned search without expansion, and full discovery at matched budgets. Keep benchmark goals out of training and library selection. Evaluate exact canonical matches and specialization coverage separately; report the matching convention used.
6. Optionally reproduce the external LLM evaluation using identical prompts with and without the discovered library, and the same trusted checker.

## 7. Reproduction caveats

The paper does not fully specify all engineering choices (e.g. bootstrap rollout count, token vocabulary bounds, readout/pooling, tie-breaking, and some evaluation matching details). Proposed defaults should be configurable and logged, not presented as authors' settings. Python and PyTorch are suggested implementation choices. No original weights, training runs or published code availability are verified by this document. pral should not seed the library with benchmark proofs or pretrained mathematical models.

## References

[1] K. Ota, T. Osa, T. Harada. *Self-Supervised Theorem Discovery in a Formal Axiomatic System*. arXiv:2606.28747v1, 2026. https://arxiv.org/abs/2606.28747

[2] G. Poesia, D. Broman, N. Haber, N. D. Goodman. *Learning Formal Mathematics from Intrinsic Motivation*. NeurIPS, 2024. https://github.com/gpoesia/minimo
