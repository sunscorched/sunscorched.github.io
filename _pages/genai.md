---
layout: archive
title: "AI-Generated Math"
permalink: /genai/
author_profile: false
---

In October 2026, I experimented with the cheapest paid tier of ChatGPT to see what kind of mathematics it would be able to summarize and do. The model I used at the time was an earlier GPT-Sol. I've learned a few lessons from this experiment:

1. It was better to have the model work at "max" effort but give it smaller, iterative tasks. On the other hand, even after breaking the main goal into smaller steps, it would not complete the smaller steps but stop early.
2. I do not have the bandwidth to parse the outputs of the LLM. The model I used does not exposit and explain math like any human I know so it was difficult to really see if what insight there may be. Therefore, I do **not** claim any result is accurate or true though the language below may sometimes sound like that; e.g. "In this note, we show that all Socrates are mortal except for the exceptional Euthyphro class."
3. The PDFs sort of reveal the history of the prompts. If I ask the model to do XYZ and then summarize it all, it often still explains X, Y, and Z, even if Y makes X redundant. I decided to not spend more tokens/time on trying to get more readable output.

## Exposition and Small Results

Most of these PDFs are not organized like any expository nor research note. It is a mix of the two since my goal was to learn some known math and occasionally, see if some small result could be proved. The small results are likely known to experts but even so, I've tried to stay away from problems that someone might be working on as to not step on any human researcher's toes.

[Integral Khovanov Homology and Conway Mutation](/files/genai/Integral_Khovanov_Mutation_Proof_Program.pdf): Conway mutations are a way to modify a knot and a conjecture is that the integral reduced even Khovanov cohomology $\tilde{Kh}$ does not differentiate between a knot and a Conway mutation of the knot. Kotelskiy-Watson-Zibrowius have proved this is true with field coefficients. This note shows that the $\tilde{Kh}$ of Conway mutant knots have the same number of $p$-primary factors for every $p$. However, the note does not establish that the $p$-primary factors are the same; e.g. $\mathbb{Z}/p$ and $\mathbb{Z}/p^2$ both contribute one $p$-primary factor despite being different groups.

[Weinstein Conjecture and Affine Varieties](/files/genai/affine_weinstein_mc_note.pdf): The Weinstein Conjecture states that for any closed contact manifold $(Y,\alpha)$, there exists a closed Reeb orbit. The result was proved in dimension 3 by Taubes using Seiberg-Witten theory. The general conjecture is still unresolved but one might try to prove it for contact manifolds that are boundaries for a cutoff of a smooth complex algebraic variety. There are many results that already establish this in specific cases. For more general cases, one might try to produce a Maurer-Cartan element for symplectic cohomology.

[Equivariant Generalized Gromov-Witten Classes](/files/genai/equivariant_generalized_gw_note.pdf): Initially, I was looking for an alternative proof to McDuff's result: if a closed symplectic manifold admits a Hamiltonian $S^1$ action, then it is uniruled; i.e. the rational 1-point GW invariant is nonzero. The thought was to use global Kuranishi charts but it looks like this would only simplify a small part of her overall argument. However, it does lead to the possibility of GW invariants over extraordinary cohomology theories, typically complex oriented theories as discussed in the first paper of Abouzaid-McLean-Smith.

[Partial Conjugations of Fermat Monodromy](/files/genai/fermat_partial_conjugations.pdf): There are many interesting results regarding Stein and Milnor fillings. For example, given a contact manifold that is the link of a mild singularity, there are only finitely many Milnor fillings even if there are infinitely many Stein fillings. In this note, we attempt to construct a non-Milnor filling arising from a Fermat sextic that has all of the same "classical" invariants as a Milnor filling. We do not succeed but record some of the observations made along the way. One is regarding factorizations of the monodromy map and the other is about some related Seiberg-Witten invariants.

[Flexible Affine Hypersurfaces
and their Suspensions](/files/genai/flexible_affine_research_note.pdf): Casals-Murphy studied a family of smooth affine manifolds which are Weinstein flexible. A consequence of being flexible is that many Floer theoretic invariants vanish and two flexible Weinstein structures are Weinstein homotopic if and only if their underlying symplectic forms are homotopic as non-degenerate 2-forms. One can create more affine varieties via a "suspension" process which uses branched cyclic covers. In this note, we study a larger family of flexible affine varieties which remain flexible under suspension.

[Floer K-theory and Exotic Liouville Manifolds](/files/genai/Floer_K_theory_and_exotic_Liouville_manifolds.pdf): At the time of making this PDF, it had been a few years since Tim Large announced the existence of Liouville manifolds with trivial integral symplectic cohomology but nontrivial K-theory symplectic cohomology. The result should follow from his thesis but since no preprint (as far as I know) has been posted, I asked ChatGPT to summarize the result.

[Milnor Fillings of a Family of Nonsandwiched Rational Links](/files/genai/gamma_r_milnor_fillings.pdf: Baykur-Némethi-Plamenevskaya prove bounded topology for Milnor fillings of a fixed link, and finiteness up to diffeomorphism for sandwiched links. In this note, we study a family of links of nonsandwchich rational singularities which admit finitely many Milnor fillings.

[Hirzebruch’s Prize Question: Monster Action on 24-dim String Manifold](/files/genai/hirzebruch_monster_note.pdf): Hirzebruch asked if there exists a 24-dim smooth string manifold with some prescribed characteristic classes admitting a Monster group action. Hopkins-Mahowald abstractly proved the existence of such a manifold with all the properties except the Monster action part using the string orientation $\text{MString} \to \text{tmf}. This note outlines some of the history of the problem and then explores via rather simple finite group theory what such a string manifold with a nontrivial Monster action would entail. For example, because the smallest nontrivial irreducible representation of the Monster is 196,883 > 24, there can be no global fixed point on a 24-dim smooth manifold with a nontrivial Monster action.

[Exotic Symplectic Forms on K3](/files/genai/luttinger_k3_divisibility.pdf): Work of Kodaira showed that all K3 surfaces are diffeomorphic and work of Yau shows every Kähler class of a K3 surface has a Ricci-flat metric with holonomy $SU(2)\cong Sp(1)$; i.e. a Calabi-Yau metric. A symplectic form is called **exotic** if it is not of Kähler type. It is not known whether exotic symplectic forms exist on any K3 surface. One strategy to find one is as follows. Entov-Verbitsky showed that Maslov-zero Lagrantian tori in a Kähler K3 has nonzero primitive integral class. Smirnov showed that every homologically nontrivial Lagrangian torus in an arbitrary symplectic K3 has Maslov-zero class and nonzero mod 2 class. As a result, if a symplectic K3 admits a homologically nontrivial Lagrangian torus of Maslov-zero class but it is nonprimitive, then the symplectic form must be exotic. This note attempts to construct such a Lagrangian torus via Luttinger surgery. We are ultimately unsuccessful but still record the attempts.

[OpenAI Counterexample to the Nearby Lagrangian Conjecture](/files/genai/nearby_lagrangian_counterexample_summary.pdf): The Nearby Lagrangian Conjecture (NLC) was stated by Arnold which says that for the cotangent bundle $T^\*M$ of a closed smooth manifold $M$, if $L$ is an exact embedded Lagrangian in $T^\*M$, then it must be Hamiltonian isotopic to the zero section. It's possible that Arnold did not believe this conjecture to be true but rather believed that it would help guide mathematical research. In any event, in September 2026, OpenAI announced a counterexample to the NLC for $M=S^9 \times S^{N-1}$ for sufficiently large $N$. This is an expository note for trying to understand the argument which involves twisted generating functions.

[Oba's Constructions and ADE Fillings](/files/genai/oba_ade_fillings.pdf): Baykur–Némethi–Plamenevskaya ask whether the canonical contact link of a rational surface singularity can admit infinitely many pairwise non-diffeomorphic Stein fillings or minimal symplectic fillings. The original context is for contact 3-manifolds but one can ask the same question in higher dimensions. The note began from an attempt to adapt Oba's construction to find an infinite family of examples for the link of a rational surface singularity of real dimension 7. However, the constructions fail to provide an infinite family. Either, we get finitely many fillings or we get examples which cannot be the fillings for links of singularities.

[2-Primary Torsion in Instanton Homology of Knot
Surgeries](/files/genai/quantitative_instanton_torsion.pdf): If $K \subset S^3$ is a knot, one can perform surgery, given a reduced rational number $p/q$, to produce a new manifold. The number of 2-primary summands in the instanton homology of this manifold is related to the dimension of the knot instanton homology via an inequality. This is not a new result; the note is mainly exposition of these invariants and makes a few deductions.

[The 11/8 Conjecture for 4-Manifolds of Fixed Degree in $\mathbb{CP}^3$](/files/genai/restricted_11_8_CP3.pdf): Let $M$ be a closed, oriented smooth spin 4-manifold and $b_2$ its 2nd Betti number and $\sigma$ its signature. The 11/8 Conjecture of Matsumoto says that $b_2 \geq \frac{11}{8}|\sigma|$. A K3 surface gives equality so the 11/8 is optimal. There are various classifications for definite intersection forms as well as indefinite odd forms that are relatively simple. In the smooth, simply connected case, having an even form is equivalent to being spin and indefinite even forms are isomorphic to $\pm 2m E_8 \oplus n H$. Recent work shows that every closed, oriented smooth 4-manifold embeds into $\mathbb{CP}^3$ so we can consider specific degrees $d$ of such embeddings. We further restrict the problem by requiring the embedding to be surjective on 2nd integral homology. In this context, we may translate the 11/8 conjecture and consider the work of Hopkins-Lin-Shi-Xu which studied equivariant stables maps related to Bauer-Furuta invariants. For example, their work implies that in this restricted setting for deg 6, the 2nd Betti number must be at least 86.

[Stable Homotopy Theory Primer and Computation Near the 96-Stem](/files/genai/stable_homotopy_primer.pdf)

[Family of Knot Surgeries and Coexact Spectral Bounds](/files/genai/surgery_spectral_bounds.pdf)

[Spectral Bounds for the Dirac Operator](/files/genai/dirac_dehn_filling.pdf)

[Symmetric Probes in the Monotone One-Point
Blow-Up of $\mathbb{CP}^2$](/files/genai/symmetric_probes_monotone_F1.pdf)

[Noncommutative Localization Charts for the Legendrian Trefoil](/files/genai/trefoil_noncommutative_charts.pdf)

## Research

[Free Sphere Space and $E_3$ Structures](/files/genai/sphere_spaces_tangent_rays.pdf)
