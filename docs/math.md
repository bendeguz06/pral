# The math behind pral

**Reading guide — December 2026**

## Overview

To understand pral you need six areas of math: propositional logic and Hilbert systems, term unification, the combinatorics of a stack machine, goal-conditioned learning, Transformer models, and a little Bayesian statistics for ranking lemmas. pral reproduces Ota, Osa and Harada's self-supervised theorem discovery method. No code exists yet, so this outline follows the design in [implementation.md](implementation.md) (v0.1, December 2026).

The architecture, in the order data flows through it:

- **Formal substrate** (`formula`, `unification`, `axioms`, `environment`): formulas are trees over `Var`, `Bottom` and `Imp`. The prover is a stack machine whose actions are push Ax1, Ax2, Ax3, push a lemma, or modus ponens (MP). A singleton stack is a proved theorem.
- **Encoding** (`tokenizer`): goal and stack are written in reverse Polish notation (RPN) and padded to 1024 tokens.
- **Policy** (`policy`): a 4-block Transformer (width 128, 4 heads) that outputs a masked categorical distribution over legal actions.
- **Data collection and training** (`rollout`, `buffer`, `dataset`, `trainer`): rollouts of horizon 7. Every theorem reached becomes a training goal after the fact (hindsight relabeling). Training uses masked cross entropy with Adam.
- **Library growth** (`library`, `generation`): after each of 6 generations, proved theorems are filtered by generality, ranked by smoothed reprovability (m+1)/(n+2), and the top ones become new actions. The action vocabulary grows 4, 24, 34, 39, 41, 42.
- **Trust and evaluation** (`verifier`, `benchmark`): every certificate is replayed and lemmas are expanded back to axioms. Coverage is measured on 30 held-out Kleene problems.

Each area below lists its topics, where each topic appears in pral, and what to read. Full citations are in References.

## 1. Propositional logic and Hilbert systems

This is the core: pral's environment *is* a Hilbert-style proof system, and every number the project reports counts theorems of it.

- **Syntax as trees.** Formulas as inductively defined terms; structural induction and recursion over them. *Where:* `formula` (immutable AST of `Var`, `Bottom`, `Imp`). *Read:* Enderton Ch. 1.1–1.4.
- **Adequate sets of connectives.** Why {→, ⊥} can express ¬, ∨, ∧ and ↔. Check the encodings by truth table: ¬A = A → ⊥, A ∨ B = (A → ⊥) → B, A ∧ B = (A → (B → ⊥)) → ⊥. *Where:* `formula.parse`, the benchmark loader. *Read:* Enderton Ch. 1.5.
- **Axiom schemas, instances and modus ponens.** A schema stands for infinitely many axioms, one per substitution. Ax1–Ax3 are the Łukasiewicz (Frege-style) system also used by Metamath's set.mm. *Where:* `axioms`, `environment.step`. *Read:* Mendelson Ch. 1.4; Megill & Wheeler Ch. 2–3.
- **Derivations and classic Hilbert proofs.** The five-step proof of A → A, the deduction theorem, and why Hilbert proofs are short but hard to find. *Where:* the identity certificate `Ax1 Ax1 Ax2 MP MP` in the test plan. *Read:* Mendelson Ch. 1.4 (Lemma 1.8, Prop. 1.9); Kleene Ch. IV–V.
- **Soundness and completeness.** Every theorem is a tautology, and every tautology is provable. This gives a cheap independent sanity check: any formula pral "proves" must pass a truth-table test. *Where:* `verifier`, unit tests. *Read:* Enderton Ch. 1.7 and 2.5; Mendelson Ch. 1.4 (Prop. 1.14).
- **Curry–Howard and combinators.** Ax1 is the type of combinator K, Ax2 is the type of S, and MP is function application. The identity proof `Ax1 Ax1 Ax2 MP MP` is exactly S K K = I. Lemmas behave like named combinators, and lemma expansion is unfolding definitions. *Where:* `environment`, `verifier.expand_proof`, `library`. *Read:* Sørensen & Urzyczyn Ch. 5; Hindley & Seldin Ch. 2 and 14.
- **Condensed detachment.** MP with a most general unifier, rather than with a fixed substitution, is Meredith's condensed detachment. Its results are the most general theorems reachable. *Where:* `environment.modus_ponens`. *Read:* Hindley & Meredith (1990); Kalman (1983).

## 2. Terms, substitution and unification

Every MP step and every library filter is a unification or matching problem.

- **First-order terms and substitutions.** Substitution composition, idempotence, and instances. *Where:* `unification.substitute`, `freshen`. *Read:* Baader & Nipkow Ch. 3–4.
- **Most general unifiers.** Robinson's algorithm and the Martelli–Montanari rule system, existence and uniqueness of the mgu up to renaming, and the occurs check (why X = X → Y must fail). *Where:* `unification.unify`, `occurs_check`. *Read:* Robinson (1965); Martelli & Montanari (1982); Baader & Nipkow Ch. 4.5–4.7.
- **Matching and the subsumption preorder.** One-way matching decides whether formula A is an instance of B. "Is an instance of" is a preorder whose equivalence classes are formulas equal up to variable renaming. *Where:* `library.subsumes`, `filter_general` (removing strict specializations), and the benchmark's specialization coverage. *Read:* Baader & Nipkow Ch. 4.2; Baader & Snyder Sect. 2–3.
- **Alpha-equivalence and canonical forms.** Renaming variables in first-occurrence order gives a canonical representative, so duplicates can be detected by hashing. Repeated variables must stay repeated. *Where:* `formula.canonicalize`, `buffer.add_theorem`. *Read:* Baader & Nipkow Ch. 4.1; Megill & Wheeler Ch. 4.

## 3. Trees, notation and the stack machine

These topics explain the tokenizer, the action masks and the size of the search space.

- **Tree traversals and Polish notation.** Postorder traversal gives RPN, which needs no parentheses and is parsed with a stack. *Where:* `formula.to_rpn`, `tokenizer`. *Read:* Knuth Vol. 1, Sect. 2.3.1–2.3.2.
- **Stack-machine invariants.** A push adds 1 to the stack depth and MP removes 1. Reaching a singleton from depth d with r moves left requires d − 1 ≤ r, which is the reasoning behind the horizon mask. *Where:* `environment.legal_actions`, the horizon mask in test 3. *Read:* Megill & Wheeler Ch. 4 (Metamath's RPN proofs work the same way).
- **Counting action sequences.** Valid push/MP strings are Dyck-like paths, counted by Catalan and ballot numbers. This bounds how many proof shapes fit within horizon 7 and explains why exhaustive enumeration is feasible for the baseline. *Where:* `rollout.random_rollout`, the symbolic baseline in test 3. *Read:* Graham, Knuth & Patashnik Ch. 7.5; Stanley Vol. 2, Ch. 6.
- **Graphs, DAGs and cycle detection.** Lemmas refer to earlier lemmas, so the library is a dependency DAG. Expansion is a recursive substitution that must reject cycles, and expanded proof length can grow exponentially. *Where:* `verifier.expand_proof`, `library.expand_library`. *Read:* Cormen et al. Ch. 20 (Ch. 22 in the 3rd edition).

## 4. Probability and statistics

The policy is a probability distribution, and lemma selection is a small Bayesian estimate.

- **Categorical distributions, softmax and masking.** Setting illegal logits to −∞ before the softmax renormalizes the probability over legal actions only. *Where:* `policy.forward`, `sample_action`. *Read:* Goodfellow et al. Ch. 3 and 6.2.2.3; Murphy (2022) Ch. 2.5.
- **Maximum likelihood and cross entropy.** Minimizing −log p(a | stack, goal) is maximum likelihood, and is equivalent to minimizing KL divergence to the data distribution. *Where:* `trainer.masked_loss`. *Read:* Goodfellow et al. Ch. 5.5 and 3.13; Prince Ch. 5.
- **Laplace's rule of succession.** With n goal attempts and m successes, (m+1)/(n+2) is the posterior mean of the success rate under a uniform Beta(1,1) prior. It avoids ranking an unattempted or once-tried theorem at exactly 0 or 1. Ranking by *ascending* value prefers theorems the policy rarely reproves, which are the ones most worth turning into actions. *Where:* `buffer.record_attempt`, `library.rank_theorems`. *Read:* Jaynes Ch. 6 (rule of succession); Gelman et al. Ch. 2.1–2.4.
- **Monte Carlo estimation and sampling.** Uniform goal sampling, success-rate estimates from finite samples, and seeds for reproducibility. *Where:* `buffer.sample_goal`, `rollout`. *Read:* Murphy (2022) Ch. 2; Owen Ch. 2.
- **Binomial confidence intervals.** 9 of 30 solved is 30%, but the 95% Wilson interval is roughly 17% to 48%. Keep that width in mind when comparing pral's numbers with the paper's. *Where:* `benchmark.evaluate`, experiment 5. *Read:* Agresti & Coull (1998); Wasserman Ch. 6–7.

## 5. Goal-conditioned learning and search

This area explains the training loop: why a randomly initialized policy can learn without any external data.

- **MDPs and goal-conditioned policies.** States are (stack, goal), actions are pushes and MP, and transitions are deterministic. The policy is π(a | s, g). *Where:* `environment`, `policy`, `rollout`. *Read:* Sutton & Barto Ch. 3; Schaul et al. (2015).
- **Hindsight relabeling.** A trajectory that failed its goal still proves whatever theorem it reached, so it is relabeled as a success for that theorem. pral builds (S_i, a_i, f) for every prefix step i < t. *Where:* `dataset.extract_prefixes`, `build_dataset`. *Read:* Andrychowicz et al. (2017); Ghosh et al. (2021).
- **Iterated supervised learning versus policy gradients.** pral trains with supervised cross entropy on its own successes, not REINFORCE. GCSL shows this optimizes a bound on the goal-reaching objective. *Where:* `trainer.train_iteration`. *Read:* Ghosh et al. (2021); Sutton & Barto Ch. 13 for contrast.
- **Expert iteration and self-generated curricula.** Alternate search and training, then grow the problem set from what was solved. *Where:* the 25 iterations per generation in `generation.train_generation`. *Read:* Anthony, Tian & Barber (2017); Polu & Sutskever (2020); Polu et al. (2023); Poesia et al. (2024).
- **Macro-actions and library learning.** A lemma is a temporally extended action, so adding it shortens proofs and changes which theorems fit in horizon 7. This is why each generation restarts with a fresh policy over a larger action vocabulary. *Where:* `library.expand_library`, `generation.run_discovery`. *Read:* Sutton, Precup & Singh (1999); Ellis et al. (2021).

## 6. Neural networks and Transformers

The linear algebra and optimization behind the policy network.

- **Linear algebra for attention.** Matrix products, dot-product similarity, and scaling by 1/√d. *Where:* `policy` (width 128, 4 heads of size 32). *Read:* Strang Ch. 1–2 and 7; Prince Ch. 12.
- **The Transformer block.** Embeddings, learned positional embeddings, multi-head self-attention, residual connections, layer normalization, and the feed-forward layer (128 → 512 → 128). *Where:* `policy.forward`. *Read:* Vaswani et al. (2017); Phuong & Hutter (2022); Prince Ch. 12.
- **Pooling to an action head.** A sequence of 1024 token vectors must become one distribution over 4 to 42 actions, by pooling or a readout token. The paper leaves this open. *Where:* `policy`, reproduction caveats. *Read:* Phuong & Hutter (2022) Sect. 6; Devlin et al. (2019) on the [CLS] token.
- **Optimization and regularization.** Backpropagation, minibatch SGD, Adam (lr 0.001, batch 512), and dropout 0.1. *Where:* `trainer`. *Read:* Goodfellow et al. Ch. 6.5, 7.12 and 8.5; Kingma & Ba (2015); Srivastava et al. (2014); Prince Ch. 6–7 and 9.

## Suggested reading order

1. Mendelson Ch. 1 and Enderton Ch. 1: enough logic to prove A → A by hand with Ax1–Ax3.
2. Baader & Nipkow Ch. 4: write unify and match yourself before touching the environment.
3. Megill & Wheeler Ch. 2–4: a working RPN proof checker that matches pral's stack machine almost exactly.
4. Sørensen & Urzyczyn Ch. 5: the combinator view, which makes lemmas and expansion intuitive.
5. Prince Ch. 5–7 and 12, plus Phuong & Hutter: the policy network.
6. Ghosh et al. (2021) and Andrychowicz et al. (2017): the training loop.
7. Ota, Osa & Harada (2026), with Jaynes Ch. 6 alongside for the ranking rule.

## References

Chapter numbers refer to the editions listed. Paper links go to the publisher or arXiv.

**Logic and proof systems**

- H. B. Enderton, *A Mathematical Introduction to Logic*, 2nd ed., Academic Press, 2001. Ch. 1 (sentential logic), Ch. 2.4–2.5.
- E. Mendelson, *Introduction to Mathematical Logic*, 6th ed., CRC Press, 2015. Ch. 1.4 (an axiom system for the propositional calculus).
- S. C. Kleene, *Introduction to Metamathematics*, North-Holland, 1952. Ch. IV–VI. Source of pral's held-out benchmark problems.
- N. Megill, D. A. Wheeler, *Metamath: A Computer Language for Mathematical Proofs*, 2nd ed., 2019. Ch. 2–4. [metamath.org](https://us.metamath.org/downloads/metamath.pdf)
- M. H. Sørensen, P. Urzyczyn, *Lectures on the Curry–Howard Isomorphism*, Elsevier, 2006. Ch. 5 (proofs as combinators).
- J. R. Hindley, J. P. Seldin, *Lambda-Calculus and Combinators: An Introduction*, Cambridge, 2008. Ch. 2, 14.
- J. R. Hindley, D. Meredith, "Principal type-schemes and condensed detachment", *Journal of Symbolic Logic* 55(1), 1990.
- J. A. Kalman, "Condensed detachment as a rule of inference", *Studia Logica* 42, 1983.

**Unification and term rewriting**

- F. Baader, T. Nipkow, *Term Rewriting and All That*, Cambridge, 1998. Ch. 3–4.
- F. Baader, W. Snyder, "Unification Theory", in *Handbook of Automated Reasoning*, Vol. 1, Ch. 8, Elsevier, 2001.
- J. A. Robinson, "A Machine-Oriented Logic Based on the Resolution Principle", *Journal of the ACM* 12(1), 1965.
- A. Martelli, U. Montanari, "An Efficient Unification Algorithm", *ACM TOPLAS* 4(2), 1982.

**Discrete math and algorithms**

- D. E. Knuth, *The Art of Computer Programming, Vol. 1*, 3rd ed., 1997. Sect. 2.3.
- R. Graham, D. Knuth, O. Patashnik, *Concrete Mathematics*, 2nd ed., 1994. Ch. 7.5.
- R. P. Stanley, *Enumerative Combinatorics, Vol. 2*, Cambridge, 1999. Ch. 6.
- T. Cormen, C. Leiserson, R. Rivest, C. Stein, *Introduction to Algorithms*, 4th ed., MIT Press, 2022. Ch. 20.

**Probability and statistics**

- E. T. Jaynes, *Probability Theory: The Logic of Science*, Cambridge, 2003. Ch. 6.
- A. Gelman et al., *Bayesian Data Analysis*, 3rd ed., CRC Press, 2013. Ch. 2.
- K. P. Murphy, *Probabilistic Machine Learning: An Introduction*, MIT Press, 2022. Ch. 2.
- L. Wasserman, *All of Statistics*, Springer, 2004. Ch. 6–7.
- A. B. Owen, *Monte Carlo Theory, Methods and Examples*, 2013. Ch. 2. [author's site](https://artowen.su.domains/mc/)
- A. Agresti, B. Coull, "Approximate is better than 'exact' for interval estimation of binomial proportions", *The American Statistician* 52(2), 1998.

**Machine learning and Transformers**

- I. Goodfellow, Y. Bengio, A. Courville, *Deep Learning*, MIT Press, 2016. Ch. 3, 5–8. [deeplearningbook.org](https://www.deeplearningbook.org/)
- S. J. D. Prince, *Understanding Deep Learning*, MIT Press, 2023. Ch. 5–7, 9, 12. [udlbook](https://udlbook.github.io/udlbook/)
- G. Strang, *Introduction to Linear Algebra*, 6th ed., Wellesley-Cambridge, 2023. Ch. 1–2, 7.
- A. Vaswani et al., "Attention Is All You Need", NeurIPS 2017. [arXiv:1706.03762](https://arxiv.org/abs/1706.03762)
- M. Phuong, M. Hutter, "Formal Algorithms for Transformers", 2022. [arXiv:2207.09238](https://arxiv.org/abs/2207.09238)
- J. Devlin et al., "BERT", NAACL 2019. [arXiv:1810.04805](https://arxiv.org/abs/1810.04805)
- D. P. Kingma, J. Ba, "Adam: A Method for Stochastic Optimization", ICLR 2015. [arXiv:1412.6980](https://arxiv.org/abs/1412.6980)
- N. Srivastava et al., "Dropout", *JMLR* 15, 2014.

**Reinforcement learning and search**

- R. S. Sutton, A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed., MIT Press, 2018. Ch. 3, 13. [incompleteideas.net](http://incompleteideas.net/book/the-book-2nd.html)
- T. Schaul et al., "Universal Value Function Approximators", ICML 2015.
- M. Andrychowicz et al., "Hindsight Experience Replay", NeurIPS 2017. [arXiv:1707.01495](https://arxiv.org/abs/1707.01495)
- D. Ghosh et al., "Learning to Reach Goals via Iterated Supervised Learning", ICLR 2021. [arXiv:1912.06088](https://arxiv.org/abs/1912.06088)
- T. Anthony, Z. Tian, D. Barber, "Thinking Fast and Slow with Deep Learning and Tree Search", NeurIPS 2017. [arXiv:1705.08439](https://arxiv.org/abs/1705.08439)
- R. S. Sutton, D. Precup, S. Singh, "Between MDPs and semi-MDPs", *Artificial Intelligence* 112, 1999.
- K. Ellis et al., "DreamCoder", PLDI 2021. [arXiv:2006.08381](https://arxiv.org/abs/2006.08381)

**Theorem proving with learned policies**

- K. Ota, T. Osa, T. Harada, "Self-Supervised Theorem Discovery in a Formal Axiomatic System", 2026. [arXiv:2606.28747](https://arxiv.org/abs/2606.28747)
- G. Poesia, D. Broman, N. Haber, N. D. Goodman, "Learning Formal Mathematics from Intrinsic Motivation", NeurIPS 2024. [GitHub](https://github.com/gpoesia/minimo)
- S. Polu, I. Sutskever, "Generative Language Modeling for Automated Theorem Proving", 2020. [arXiv:2009.03393](https://arxiv.org/abs/2009.03393)
- S. Polu et al., "Formal Mathematics Statement Curriculum Learning", ICLR 2023. [arXiv:2202.01344](https://arxiv.org/abs/2202.01344)

These references were compiled from memory and not every source was opened. Chapter numbers can shift between editions, so check against your copy.
