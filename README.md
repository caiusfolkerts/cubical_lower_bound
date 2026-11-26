# Face numbers of cubical polytopes

[![Palomar preflight](https://github.com/caiusfolkerts/cubical_lower_bound/actions/workflows/palomar-preflight.yml/badge.svg?branch=main)](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/45806072948)

Lean 4 formalisation accompanying Caius Folkerts’s paper *Face numbers of cubical polytopes*.

## Abstract

We prove the cubical lower bound conjecture. In each dimension, the face numbers of a stacked cubical polytope are affine functions of its number of vertices. We show that these functions give lower bounds for the face numbers of every cubical polytope of that dimension. Our argument does not require convexity and gives the same bounds for connected cubical homology manifolds without boundary whose graphs are bipartite.

## Formalisation

| Result in the revised manuscript | Lean declaration |
| --- | --- |
| Theorem 1.1. The edge bound and equality for stacked cubical polytopes | [edge_bound](source/cubical/polytope/main.lean#L29), [edge_equality_real](source/cubical/polytope/stacking_sharpness_real.lean#L21) |
| Equation (1.2). The edge bound refined by the sizes of the two colour classes | [strengthened_edge_bound](source/cubical/polytope/main_higher.lean#L61) |
| Lemma 2.1. A generic bipartite motion is determined by its restriction to a facet | [generic_facet_determination](source/cubical/polytope/generic_theorems.lean#L107) |
| Corollary 3.1. The strengthened edge bound for connected closed cubical homology manifolds with bipartite graphs | [IsClosedHomologyManifold.strengthened_edge_bound](source/cubical/pl/homology_manifold.lean#L47) |
| Following Corollary 3.1. Bipartiteness and the edge bound for mod-two cubical homology spheres | [IsHomologySphere.strengthened_edge_bound](source/cubical/pl/homology_manifold.lean#L78) |
| Corollary 3.2. Higher-face and facet bounds for cubical polytopes | [face_lower_bound](source/cubical/polytope/face_bounds.lean#L87), [facet_lower_bound](source/cubical/polytope/face_bounds.lean#L110) |
| Corollary 3.2. Equality for stacked cubical polytopes | [face_equality_real](source/cubical/polytope/stacking_sharpness_real.lean#L35), [facet_equality_real](source/cubical/polytope/stacking_sharpness_real.lean#L55) |

The manifold formalisation covers the edge bound. The revised manuscript also extends the higher-face bounds to these manifolds. The [included PDF](paper.pdf) is the earlier draft accompanying the verified snapshot.

## Building

With [elan](https://github.com/leanprover/elan) installed, run from the repository root.

```sh
lake exe cache get
lake build
lake build Challenge Solution
```

## Verification

[Click here for the verification record](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/45806072948). Palomar checked the selected statements in [Challenge.lean](Challenge.lean) against [Solution.lean](Solution.lean) using [Comparator](comparator.json). The statement file uses deliberate placeholders for this comparison.

The verified proofs use only Lean’s standard axioms `propext`, `Classical.choice`, and `Quot.sound`.
