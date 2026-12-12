# Generalised Fermat's Last Theorem

Current task statement

Let K be an arbitrary number field with ring of integers 𝒪ₖ. Say that Fermat’s Last Theorem (FLT) holds over K if, for every integer n ≥ 3, the equation

xⁿ + yⁿ = zⁿ

has no solution (x, y, z) ∈ K³ with xyz ≠ 0. Equivalently, by clearing denominators, there are no such solutions in 𝒪ₖ³.

Obtain an exact classification of the number fields over which Fermat’s Last Theorem holds.

More precisely, establish explicit, non-circular necessary and sufficient arithmetic or geometric conditions on a number field K for FLT to hold over K. Ideally, these conditions should yield an unconditional, terminating decision procedure for any explicitly presented number field.

Recall that it suffices to consider exponent 4 and all odd prime exponents. The classification must account for both small and arbitrarily large exponents, and must establish both necessity and sufficiency. Do not impose additional assumptions such as total reality, bounded degree, trivial class group, Galoisness or restrictions on ramification unless these are consequences of the classification itself.

Several particularly meaningful intermediate objectives are:

* Prove Fermat’s Last Theorem over ℚ(i) unconditionally. Investigate whether the conditional arguments of George Ţurcaş can be completed using the modularity results of Caraiani–Newton and subsequent developments in modularity, level-lowering, torsion automorphic forms and local–global compatibility.
* Resolve the Debarre–Klassen conjecture: for every prime p ≥ 5, every algebraic point P on the Fermat curve Fₚ : Xᵖ + Yᵖ = Zᵖ satisfying [ℚ(P) : ℚ] ≤ p − 2 lies on the line X + Y = Z.
* Completely classify the low-degree points on Fermat curves, including the exceptional collinear points. In particular, investigate the irreducibility and degrees of the remaining factors of Tᵖ + (1 − T)ᵖ − 1 after removing the known cyclotomic and trivial factors.
* Establish an effective, unconditional bound on possible prime exponents admitting nontrivial solutions over K, wherever such a bound exists, and classify the fields admitting solutions for infinitely many prime exponents.
* Obtain an exact classification for quadratic number fields, and subsequently extend the classification to number fields of progressively higher degree.

Be careful to distinguish the exceptional collinear points in the Debarre–Klassen conjecture from trivial solutions in the usual formulation of FLT. For example, any field containing a primitive sixth root of unity η admits the nontrivial solution ηᵖ + η⁻ᵖ = 1 for every prime p ≥ 5.

Treat the complete classification as an attainable research objective. Do not assume a particular classification without proving it, and actively investigate potential counterexamples to proposed characterisations.

The intermediate objectives constitute important research milestones, but do not by themselves resolve the full classification problem. Conditional results, ineffective finiteness statements, verification for finitely many exponents or number fields, and reductions to other unresolved conjectures are insufficient as final resolutions.

Use multiagent v2 aggressively and dynamically, employing up to 64 concurrent agents where supported. Allocate agents adaptively according to the mathematical progress of each approach rather than establishing a rigid initial allocation.

Manage the research using the following principles:

* Set a persistent goal to resolve the problem completely. If the environment supports explicit goal-setting, establish the full classification of number fields satisfying FLT as the overarching goal. Maintain this objective across successive research rounds.
* Start with a genuinely diverse collection of approaches. Explore the modular method, Frey curves, Hilbert and Bianchi modular forms, automorphy lifting, residual modularity, level-lowering, cyclotomic descent, class field theory, arithmetic geometry of Fermat curves, CM Jacobians, symmetric powers, Chabauty–Coleman methods, nonabelian Chabauty, étale fundamental groups, Diophantine approximation, height inequalities and effective methods.
* Investigate whether existing techniques can be substantially strengthened or combined. In particular, seek mechanisms connecting the modular method with the geometry of low-degree points on Fermat curves, rather than treating these as entirely separate research programmes.
* Preserve independence among agents during the initial research rounds. Avoid communicating the currently favoured strategy to most agents until they have developed their own approaches sufficiently.
* Maintain a structured registry of mathematically distinct research directions, recording established results, dependencies, unresolved lemmas, counterexamples and promising mechanisms. Redirect resources towards neglected approaches when excessive convergence occurs.
* Evaluate approaches according to genuine mathematical advances rather than the elegance of their reformulations. Replacing the classification problem with an equally difficult modularity, uniformity or rational-point conjecture does not constitute substantial progress without a new mechanism for resolving it.
* When a route encounters a theorem-strength obstruction, suspend it unless a materially different argument for overcoming that obstruction is available. Avoid repeatedly reformulating the same missing lemma.
* If substantial progress has stalled over several research rounds, undertake a comprehensive reshuffle of methods. Reconsider the underlying mathematical framework, introduce substantially different machinery, redistribute agents and explore alternative formulations. Do not become trapped in previously favoured approaches merely because considerable effort has already been invested in them.
* Sustain several independent proof strategies simultaneously. Combine their techniques once their respective strengths, limitations and precise mathematical requirements have become apparent.
* Employ adversarial agents throughout. Audit all proposed arguments for hidden modularity assumptions, unjustified level-lowering, residual reducibility, exceptional primes, ramification issues, nonprincipal ideals, roots of unity, ineffective bounds, descent obstructions, unjustified uniformity and incorrect assertions concerning rational or low-degree points.
* Test every proposed classification against known examples and explicit counterexamples. Verify both directions of each proposed equivalence and investigate whether the conditions remain valid under extensions and passage to subfields.
* Require agents to produce precise mathematical statements, complete proofs, explicit computations or counterexamples to proposed lemmas. Reject speculative progress reports and unsupported assertions that difficult remaining arguments are standard.
* The root agent should continually integrate results, identify genuine bottlenecks, challenge proposed arguments, redirect resources and initiate further research rounds. When meaningful intermediate results are established, actively exploit them towards the broader classification.

Do not terminate the research merely because the initial approaches fail or encounter substantial mathematical obstructions. Develop new machinery where existing techniques are insufficient. Pursue genuinely novel arguments rather than producing an extended account of why the problem is difficult.

The intended final output is a complete, unconditional classification theorem, accompanied by a rigorous proof that has survived independent adversarial verification. If external execution limits prevent completion, preserve the strongest rigorously established results and specify their exact outstanding dependencies without presenting them as a complete resolution.

Where the execution environment permits, devote at least eight hours of sustained mathematical research to this problem before considering termination.

Public literature searches may be used to study relevant mathematical machinery, established theorems, recent advances and technical results needed to complete the proof. Do not use literature searches merely to establish that the problem is unresolved. The principal objective is to produce new mathematics that resolves it.
