# Twin Prime Conjecture

Current task statement

Resolve the Twin Prime Conjecture completely:

There exist infinitely many primes (p) such that (p+2) is also prime. Equivalently,

[
\liminf_{n\to\infty}(p_{n+1}-p_n)=2,
]

where (p_n) denotes the (n)-th prime.

Work under the expectation that a complete affirmative proof exists and can be discovered. The objective is to establish the conjecture unconditionally, without assuming any unproved hypotheses or conjectures.

A sufficient result, although stronger than necessary, would be to establish that, for some absolute constant (c>0),

[
\sum_{n\leq x}\Lambda(n)\Lambda(n+2)\geq cx
]

for all sufficiently large (x). The full Hardy–Littlewood asymptotic is desirable but is not required.

Partial progress is not a resolution of the task unless it rigorously implies the infinitude of twin primes. In particular, improved bounded prime gaps strictly greater than 2, results concerning almost primes, cancellation estimates for Möbius or Liouville correlations that do not imply twin primes, conditional proofs, averaged results over shifts, computational verification and reductions to other unproved conjectures are insufficient.

Mathematical inspiration

Pay particular attention to recent advances that may offer fundamentally new mechanisms for overcoming the parity barrier. These include, but are not limited to:

* Parity-sensitive sieve theory and multiplicative correlations. Study the recent work of Lü, Wang and Wu on the Hardy–Littlewood–Chowla conjecture and Lichtman’s subsequent improvements. Investigate whether the underlying determinant arguments, graph expansion techniques, Poisson–Dirichlet distributions, shifted-prime correlations and exceptional-set estimates can be strengthened or combined with sieve decompositions to distinguish primes from composite integers with an odd number of prime factors.
    * https://arxiv.org/abs/2610.20242
    * https://arxiv.org/abs/2611.28392
* Recent advances in the circle method. Study the work of Chow and Dietmann on obtaining a linear bound in Waring’s problem. Investigate whether their factor-and-fibre methodology, adaptive factorisations, p-adic techniques, mean-value estimates and treatment of minor arcs can be reformulated for binary additive problems. In particular, seek a mechanism for overcoming the lack of averaging variables that ordinarily renders the circle method ineffective for the twin prime conjecture.
    * https://arxiv.org/abs/2611.29821v2
* Arithmetic geometry, Kloosterman sheaves and determinant methods. Study recent advances in bounded prime gaps, particularly the arithmetic-geometric machinery in the work of Song and Yue. Explore the use of ℓ-adic sheaves, geometric monodromy, trace-function correlations, Fourier transforms, tensor and exterior powers, higher-moment estimates, determinant-based control of exceptional configurations, and bilinear and trilinear dispersion estimates. Investigate whether these mechanisms can provide genuinely parity-sensitive information rather than merely improving the level of distribution of primes.
    * https://arxiv.org/abs/2612.03693
* Unification of existing frameworks. Seek substantive interactions between parity-sensitive sieves, the circle method, arithmetic geometry, spectral theory, automorphic forms, higher-order Fourier analysis, additive combinatorics and multiplicative number theory. Do not restrict the investigation to straightforward extensions of existing proofs. Develop new mathematical machinery wherever the available techniques are fundamentally inadequate.

These references are starting points rather than restrictions on the permissible methods. Read their arguments carefully, identify the mechanisms responsible for their strongest estimates, verify their hypotheses, and investigate whether those mechanisms extend into regimes relevant to the twin prime conjecture.

Research and multiagent instructions

Use multiagent v2 intensively and adaptively, employing up to 64 concurrent agents where available. Allocate agents dynamically according to the mathematical progress of their investigations rather than committing to predetermined allocations.

* Establish an explicit, persistent goal to resolve the twin prime conjecture. If the environment provides a goal-setting mechanism, use it. Keep the complete unconditional proof as the principal objective throughout the investigation.
* Begin with a broad collection of genuinely distinct mathematical approaches. Investigate parity-breaking sieve constructions, shifted multiplicative correlations, Buchstab decompositions, circle-method reformulations, Type I/II/III estimates, arithmetic-geometric constructions, spectral methods, determinant arguments, ergodic methods and entirely novel formulations.
* Preserve independence between agents during the initial stages. Avoid prematurely communicating the leading approach to every agent, thereby reducing the risk of collective convergence towards an attractive but ultimately insufficient argument.
* Maintain a registry of research directions, distinguishing them by their underlying mathematical mechanisms. Record established results, quantitative requirements, unresolved estimates, dependencies and known obstructions. Redirect redundant investigations towards substantially different approaches.
* Do not confuse an elegant reformulation with genuine mathematical progress. A reduction to an estimate of comparable difficulty to the twin prime conjecture is valuable only if accompanied by a credible new mechanism for establishing that estimate. Likewise, increasing the exponent of distribution is not, by itself, a resolution of the parity barrier.
* When a direction encounters an obstruction, actively attempt to overcome it through alternative decompositions, stronger structural results, additional arithmetic information or fundamentally different mathematical perspectives. Do not treat the identification of an obstruction as the conclusion of the investigation.
* If substantial progress has ceased for an extended period, perform a comprehensive methodological reshuffle. Reallocate agents, reconsider the foundational formulation of the problem, abandon unproductive assumptions, introduce techniques from previously unexplored areas of mathematics and initiate independent investigations. Avoid repeatedly pursuing essentially identical arguments that terminate at the same unresolved estimate. Revisit abandoned approaches only when a materially different mechanism becomes available.
* Maintain several independent proof strategies simultaneously. Once they have developed sufficiently, investigate whether their respective strengths can be combined to overcome obstructions that neither approach can resolve in isolation.
* Seek precise quantitative targets. Determine exactly which correlation estimates, distribution results, signed sieve remainders or minor-arc bounds would suffice, including the necessary uniformity and logarithmic savings. Work towards proving these statements rather than leaving them as conjectural inputs.
* Be willing to develop entirely new mathematical theories, constructions or invariants if existing machinery proves insufficient. Do not presume that the eventual proof must resemble the Maynard–Tao sieve, Chen’s theorem or the classical circle method.
* Employ adversarial verification throughout. Candidate arguments must be checked particularly carefully for hidden parity assumptions, unjustified cancellation, incorrect independence assumptions, insufficient logarithmic savings, nonuniform estimates, exceptional moduli, exceptional characters, prime-power contributions, diagonal terms, degenerate sheaf correlations, invalid limit interchanges and circular reliance on conjectures equivalent to the desired conclusion.
* In arithmetic-geometric arguments, rigorously establish the relevant geometric irreducibility, monodromy groups, conductor bounds, exceptional loci and uniformity in auxiliary parameters. Verify that finite-field cancellation survives completion, factorisation, averaging and transfer to the original integer problem at the required quantitative scale.
* Require every agent to produce concrete mathematical output: proved lemmas, exact identities, quantitative estimates, explicit constructions or rigorous counterexamples to proposed auxiliary statements. Reject speculative assertions, superficial reformulations and unsubstantiated claims that essential estimates follow by standard arguments.
* The coordinating agent should continuously integrate valid results, challenge proposed arguments, identify opportunities for combining techniques and initiate further rounds of investigation. The failure of the initial collection of approaches should trigger further mathematical exploration, not termination.

Completion criteria

Do not terminate the investigation merely because conventional techniques encounter the parity barrier. The existence of that barrier should motivate the discovery of new information or machinery capable of circumventing it.

Continue investigating until a complete unconditional proof has been obtained and has survived independent adversarial scrutiny.

Do not present an improved prime-gap bound, a conditional argument, an unproved auxiliary estimate, a research programme or an explanation of the difficulty of the problem as its resolution.

Where the execution environment permits, devote at least eight hours to substantive mathematical investigation before considering termination without a complete proof. Exploit the available reasoning, computational and multiagent resources extensively.

Public literature searches are permitted for mathematical background, relevant recent research, verification of established theorems and the discovery of potentially useful techniques. Do not use public search simply to locate a purported complete solution to the twin prime conjecture or establish its open status. The objective is to produce an original rigorous proof.

The final proof must be sufficiently rigorous and self-contained for submission to a leading mathematical journal, with accurate citations for all established results and complete proofs of every genuinely new assertion on which the resolution depends.

Do not claim success unless the twin prime conjecture has actually been proved. If a hard execution limit is reached before resolution, distinguish rigorously established results from unresolved steps and preserve the mathematical developments for subsequent investigation.
