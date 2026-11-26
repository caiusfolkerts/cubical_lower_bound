# Face numbers of cubical polytopes

[![Palomar preflight](https://github.com/caiusfolkerts/cubical_lower_bound/actions/workflows/palomar-preflight.yml/badge.svg?branch=main)](https://github.com/caiusfolkerts/cubical_lower_bound/actions/workflows/palomar-preflight.yml)
[![Lean 4.35.0](https://img.shields.io/badge/Lean-4.35.0-blue)](lean-toolchain)
[![Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)

This project contains the full Lean 4 formalisation for all principal results in my paper [*Face numbers of cubical polytopes*](paper.pdf). The standalone package comes from the [v9 source snapshot](https://github.com/caiusdfolkerts/palomar-submissions/tree/754a6b6efbf15863fca78489139a29ce67036d28/cubical_lower_bound).

## Verification

If you have Elan and Git installed, run below commands from this directory. If not, you'll have to install them first!

```sh
lake exe cache get
lake build
lake build Challenge Solution
```

The Palomar preflight workflow runs full mechanical verification on the pushed commit. Its Actions run contains the mechanical report for the root-level [Comparator configuration](comparator.json) and [submission metadata](formalization.yaml).

## Main results

Here's a guide to help you navigate this repo! All verified theorems/propositions/corollaries are linked to their corresponding Lean4 declarations in the table below.

| Paper result | Lean statement |
| --- | --- |
| Theorem 1.1, `d ≥ 3` | `IsCubical.edge_bound`, `IsCubical.edge_bound_nat` |
| Equation (3.1), `d ≥ 4` | `IsCubical.strengthened_edge_bound`, `IsCubical.strengthened_edge_bound_nat` |
| Bipartition for convex cubical `d ≥ 3` | `IsCubical.bipartite` |
| Local propagation in Lemma 2.1 | `IsCubical.generic_local_propagation` |
| Lemma 2.1, facet restriction and equation (2.3) | `IsCubical.generic_facet_determination` |
| Page 4, connected closed cubical homology manifolds over a field, with bipartite graph | `IsClosedHomologyManifold.strengthened_edge_bound` |
| Page 4, cubical homology spheres over the two-element field | `IsHomologySphere.strengthened_edge_bound` |
| PL-sphere specialization | `cubical_pl_lower_bound`, `strengthened_edge_bound` |
| Corollary 3.1, every `1 ≤ i ≤ d−2`, `d ≥ 3` | `IsCubical.face_lower_bound` |
| Corollary 3.1, facets | `IsCubical.facet_lower_bound` |
| Final strengthened face/facet formulas | `IsCubical.strengthened_face_lower_bound`, `IsCubical.strengthened_facet_lower_bound` |
| Complete cube f-vector and equality cases | `standardCube_faceNumber`, `standardCube_face_equality`, `standardCube_facet_equality` |
| Stacking preserves cubicality | `FacetStacking.isCubical`, `IsStackedCubical.isCubical` |
| Every finite realized stacking sequence attains the bounds | `IsStackedCubical.edge_equality_real`, `IsStackedCubical.face_equality_real`, `IsStackedCubical.facet_equality_real` |
