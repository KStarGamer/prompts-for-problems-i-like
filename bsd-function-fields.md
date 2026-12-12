# BSD Conjecture for Function Fields

Current task statement

Let (k=\mathbf F_q) be a finite field of arbitrary characteristic, let (C/k) be a smooth, projective, geometrically connected curve, and let (F=k(C)) be its function field. Let (E/F) be an elliptic curve with Hasse–Weil (L)-function (L(E/F,s)). Write

[
r_{\mathrm{alg}}(E/F)=\operatorname{rank}{\mathbf Z}E(F),
\qquad
r{\mathrm{an}}(E/F)=\operatorname{ord}_{s=1}L(E/F,s).
]

The Birch and Swinnerton-Dyer conjecture predicts that

[
r_{\mathrm{alg}}(E/F)=r_{\mathrm{an}}(E/F).
]

The inequality (r_{\mathrm{alg}}\leq r_{\mathrm{an}}) is already known unconditionally over global function fields. Resolve the remaining direction:

[
\boxed{
\operatorname{rank}{\mathbf Z}E(F)
\geq \operatorname{ord}{s=1}L(E/F,s).
}
]

Prove this for every elliptic curve over every global function field. In particular, the proof should impose no additional assumptions on the analytic rank, characteristic, reduction type, conductor, base curve, or Galois representation of (E).

Assume for the purposes of this research task that a complete affirmative proof is attainable. A successful solution must establish the stated inequality unconditionally, either directly or through a rigorously established equivalent formulation, such as the Tate conjecture for the associated elliptic surface or the finiteness of a primary component of the Tate–Shafarevich group.

Pay particular attention to the work of Zhiwei Yun and Wei Zhang:

* Shtukas and the Taylor expansion of L-functions, Annals of Mathematics 186 (2017), 767–911.
* Shtukas and the Taylor expansion of L-functions (II), Annals of Mathematics 189 (2019), 393–526.

Their higher Gross–Zagier formulae relate central derivatives of automorphic (L)-functions to intersection pairings of Heegner–Drinfeld cycles on moduli stacks of shtukas. Investigate whether this machinery can be strengthened to convert the nonvanishing of the first nonzero central derivative into the existence of sufficiently many independent rational points.

In particular, seek a mechanism relating higher-codimensional Heegner–Drinfeld cycles, their motivic or cohomological realisations, and their intersection pairings to exterior powers of Mordell–Weil groups, Selmer groups, or Néron–Tate height pairings. A central objective is to bridge the gap between the geometric nonvanishing established by higher Gross–Zagier formulae and the arithmetic rank lower bound required by BSD.

Do not assume that such a bridge exists in any particular form. Construct it rigorously, or develop an alternative mechanism that achieves the same arithmetic conclusion.

Other relevant starting points include the work of Tate, Milne, Kato–Trihan, Drinfeld, Lafforgue, Ulmer, and the subsequent developments in the geometry of shtukas, higher special cycles, and arithmetic relative trace formulae.

Results restricted to previously established cases, conditional rank inequalities, parity statements, computational verification, or reductions to unproved instances of the Tate, Beilinson, or Bloch–Kato conjectures do not constitute a resolution. New cases of arbitrary or higher analytic rank may serve as intermediate milestones, but the ultimate objective is the general inequality above.

Use multiagent v2 extensively and adaptively, with up to 64 concurrent agents if available. Avoid permanently allocating a predetermined number of agents to each strategy. Instead, manage the research according to the following principles:

* Explicitly set a persistent research goal to resolve the stated direction of the Birch and Swinnerton-Dyer conjecture over global function fields. Organise all subsequent research, intermediate objectives, agent assignments, and verification procedures around obtaining a complete unconditional proof.
* Start with a substantially diversified collection of approaches. Investigate shtuka geometry, higher Gross–Zagier formulae, arithmetic relative trace formulae, motivic cohomology, algebraic correspondences, higher Euler and Kolyvagin systems, Iwasawa theory, crystalline and étale cohomology, elliptic surfaces, Frobenius eigenspaces, the Tate conjecture, and genuinely new mathematical formulations.
* Preserve independence among agents during the initial research stages. Avoid broadcasting the leading strategy prematurely, since apparently promising reductions may cause independent investigations to converge on the same fundamental obstruction.
* Keep a structured registry of research approaches, grouping them according to their underlying mathematical mechanisms. When several agents pursue essentially equivalent arguments, redirect some towards genuinely different approaches.
* Dedicate substantial effort to extending Yun–Zhang’s machinery. Investigate whether higher Heegner–Drinfeld cycles admit suitable correspondences, factorisations, descent maps, regulator identities, or cohomological constructions that recover independent Mordell–Weil classes. Establish all required compatibility and nondegeneracy statements rather than assuming them.
* Explore whether the intersection formulae can be strengthened into determinant identities involving Néron–Tate pairings. In particular, if the analytic rank is (r), investigate constructions whose nonvanishing rigorously implies
    [
    \bigwedge\nolimits^r(E(F)\otimes_{\mathbf Z}\mathbf Q)\neq 0.
    ]
    Treat this as a possible research direction rather than an established consequence of higher Gross–Zagier theory.
* Investigate equivalent geometric formulations through the associated elliptic surface. Seek constructions of algebraic divisor classes accounting for the full multiplicity of the relevant Frobenius eigenvalue, thereby proving the required instance of the Tate conjecture and recovering BSD through the Shioda–Tate formula.
* Do not privilege an approach solely because it provides a conceptually attractive reformulation. Replacing BSD with a conjecturally equivalent statement constitutes progress only when accompanied by a new mechanism for establishing that statement.
* When an approach encounters an unresolved lemma comparable in difficulty to the original conjecture, record the precise obstruction. Resume substantial work on that approach only when a genuinely new construction, invariant, comparison theorem, or proof technique becomes available.
* If successive research rounds produce little meaningful progress, undertake a comprehensive reshuffle of methods. Reconsider the fundamental formulation of the problem, reassign agents to substantially different strategies, introduce mathematical machinery not previously considered, and abandon unproductive lines of investigation. Avoid becoming trapped by sunk-cost reasoning or repeatedly reformulating the same unresolved obstruction.
* Maintain several fundamentally different proof strategies simultaneously. Combine insights from different approaches once they are sufficiently developed to identify their genuine mathematical contributions and limitations.
* Make extensive use of adversarial verification. Every proposed proof must be checked for circular appeals to BSD or equivalent conjectures, unjustified semisimplicity or algebraicity assumptions, incorrect cohomological degrees, unsupported nondegeneracy claims, failures of descent, missing local conditions, and unjustified identification of Selmer classes with rational points.
* Carefully distinguish nonzero algebraic cycles from independent rational points. Likewise, distinguish geometric from arithmetic nonvanishing, numerical from homological equivalence, Selmer corank from Mordell–Weil rank, and Frobenius-invariant classes from classes known to be algebraic.
* Verify all hypotheses of existing results. In particular, account for the characteristic and ramification restrictions in higher Gross–Zagier formulae, bad reduction, auxiliary quadratic extensions, the existence of suitable twists, local factors, and descent from auxiliary extensions. Any restrictions must ultimately be removed.
* Require agents to produce precise mathematical outputs: proved lemmas, explicit correspondences, identities, constructions, rigorous deductions, or counterexamples to proposed intermediate statements. Do not accept speculative research programmes or unsupported assertions that missing arguments follow from standard machinery.
* The root agent should continuously integrate established results, audit arguments, identify critical obstacles, redirect resources, and initiate further research rounds. Initial failures should prompt new mathematical investigations rather than termination.
* Once a candidate proof is obtained, subject it to multiple independent adversarial audits. Reconstruct the complete logical dependency chain from established theorems to the desired rank inequality, checking every genuinely new intermediate assertion.

Use the available research budget extensively. If the execution environment supports sustained autonomous research, allocate at least eight hours before considering termination without a complete solution.

Public literature searches are permitted and encouraged for mathematical background, established theorems, recent developments, and machinery relevant to intermediate problems. Study the work of Yun–Zhang and subsequent developments particularly carefully. Do not use literature searches merely to establish that the conjecture remains open.

The objective is an original mathematical breakthrough, not a survey of known approaches. Develop new machinery wherever existing methods are insufficient.

Do not treat a reduction, conditional theorem, isolated missing lemma, or partial result as a completed solution. Continue pursuing fundamentally new approaches for as long as the available research resources permit.

The final deliverable should be a complete, self-contained, unconditional proof of the stated rank inequality, with precise citations for all established results used. If execution limits prevent completion, report only rigorously established progress and explicitly identify the remaining mathematical gaps. Under no circumstances present an incomplete argument as a proof.
