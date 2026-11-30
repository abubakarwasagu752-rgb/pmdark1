# Tables and Supplementary Material

Table 1. Annotation accuracy by model, embedding transform and homology condition. Confidence intervals are 95% percentile intervals from 2000 bootstrap resamples of the query set. BP, MF and CC are Fmax restricted to each Gene Ontology aspect. Smin is the minimum semantic distance, for which lower is better.

| Model | Transform | Condition | n | Fmax | 95% CI | Smin | Precision | Recall | BP | MF | CC |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ESM-2 | center | T0 | 1087 | 0.727 | [0.711, 0.745] | 152.119 | 0.789 | 0.674 | 0.555 | 0.701 | 0.853 |
| ESM-2 | center | I90 | 1087 | 0.720 | [0.704, 0.739] | 152.678 | 0.861 | 0.619 | 0.555 | 0.699 | 0.851 |
| ESM-2 | center | I50 | 1087 | 0.690 | [0.674, 0.709] | 160.766 | 0.839 | 0.586 | 0.520 | 0.640 | 0.844 |
| ESM-2 | center | I30 | 1087 | 0.656 | [0.639, 0.674] | 170.385 | 0.834 | 0.540 | 0.469 | 0.555 | 0.831 |
| ESM-2 | center | Inone | 1087 | 0.640 | [0.622, 0.660] | 177.203 | 0.821 | 0.524 | 0.448 | 0.512 | 0.829 |
| ESM-2 | center | orphan | 94 | 0.589 | [0.519, 0.665] | 124.247 | 0.795 | 0.467 | 0.241 | 0.328 | 0.770 |
| ESM-2 | none | T0 | 1087 | 0.708 | [0.690, 0.726] | 162.084 | 0.840 | 0.611 | 0.517 | 0.650 | 0.845 |
| ESM-2 | none | I90 | 1087 | 0.702 | [0.684, 0.720] | 162.554 | 0.828 | 0.610 | 0.516 | 0.645 | 0.843 |
| ESM-2 | none | I50 | 1087 | 0.681 | [0.663, 0.699] | 167.585 | 0.837 | 0.574 | 0.492 | 0.585 | 0.840 |
| ESM-2 | none | I30 | 1087 | 0.648 | [0.629, 0.667] | 173.033 | 0.827 | 0.533 | 0.456 | 0.529 | 0.835 |
| ESM-2 | none | Inone | 1087 | 0.632 | [0.613, 0.652] | 178.985 | 0.816 | 0.516 | 0.443 | 0.492 | 0.829 |
| ESM-2 | none | orphan | 94 | 0.580 | [0.515, 0.657] | 124.335 | 0.793 | 0.457 | 0.231 | 0.345 | 0.762 |
| ESM-2 | whiten | T0 | 1087 | 0.815 | [0.801, 0.829] | 129.017 | 0.862 | 0.773 | 0.656 | 0.837 | 0.882 |
| ESM-2 | whiten | I90 | 1087 | 0.812 | [0.798, 0.825] | 129.721 | 0.859 | 0.770 | 0.649 | 0.834 | 0.882 |
| ESM-2 | whiten | I50 | 1087 | 0.775 | [0.762, 0.791] | 138.344 | 0.828 | 0.729 | 0.617 | 0.788 | 0.867 |
| ESM-2 | whiten | I30 | 1087 | 0.721 | [0.705, 0.737] | 155.870 | 0.797 | 0.658 | 0.523 | 0.675 | 0.840 |
| ESM-2 | whiten | I20 | 1087 | 0.697 | [0.679, 0.715] | 167.349 | 0.813 | 0.610 | 0.485 | 0.599 | 0.831 |
| ESM-2 | whiten | Inone | 1087 | 0.697 | [0.679, 0.714] | 167.661 | 0.813 | 0.610 | 0.486 | 0.595 | 0.831 |
| ESM-2 | whiten | orphan | 94 | 0.664 | [0.599, 0.732] | 115.417 | 0.806 | 0.565 | 0.327 | 0.435 | 0.807 |
| ProstT5 | center | T0 | 1087 | 0.729 | [0.713, 0.747] | 150.996 | 0.864 | 0.631 | 0.552 | 0.726 | 0.842 |
| ProstT5 | center | I90 | 1087 | 0.725 | [0.708, 0.742] | 151.402 | 0.854 | 0.629 | 0.550 | 0.721 | 0.842 |
| ProstT5 | center | I50 | 1087 | 0.695 | [0.678, 0.713] | 159.136 | 0.834 | 0.596 | 0.519 | 0.661 | 0.830 |
| ProstT5 | center | I30 | 1087 | 0.663 | [0.646, 0.681] | 168.484 | 0.775 | 0.579 | 0.471 | 0.587 | 0.816 |
| ProstT5 | center | Inone | 1087 | 0.653 | [0.634, 0.672] | 174.936 | 0.771 | 0.566 | 0.440 | 0.532 | 0.809 |
| ProstT5 | center | orphan | 94 | 0.595 | [0.530, 0.675] | 122.335 | 0.802 | 0.473 | 0.248 | 0.296 | 0.766 |
| ProstT5 | none | T0 | 1087 | 0.719 | [0.701, 0.738] | 156.954 | 0.878 | 0.609 | 0.521 | 0.693 | 0.836 |
| ProstT5 | none | I90 | 1087 | 0.712 | [0.694, 0.730] | 157.374 | 0.851 | 0.612 | 0.517 | 0.689 | 0.835 |
| ProstT5 | none | I50 | 1087 | 0.689 | [0.671, 0.708] | 163.653 | 0.851 | 0.578 | 0.500 | 0.637 | 0.829 |
| ProstT5 | none | I30 | 1087 | 0.662 | [0.644, 0.680] | 171.419 | 0.803 | 0.562 | 0.460 | 0.573 | 0.822 |
| ProstT5 | none | Inone | 1087 | 0.649 | [0.632, 0.669] | 175.946 | 0.777 | 0.558 | 0.432 | 0.529 | 0.813 |
| ProstT5 | none | orphan | 94 | 0.609 | [0.529, 0.684] | 125.836 | 0.862 | 0.470 | 0.224 | 0.301 | 0.767 |
| ProstT5 | whiten | T0 | 1087 | 0.806 | [0.792, 0.821] | 132.646 | 0.896 | 0.732 | 0.647 | 0.828 | 0.877 |
| ProstT5 | whiten | I90 | 1087 | 0.803 | [0.788, 0.818] | 133.210 | 0.895 | 0.728 | 0.641 | 0.825 | 0.876 |
| ProstT5 | whiten | I50 | 1087 | 0.763 | [0.748, 0.779] | 139.708 | 0.857 | 0.688 | 0.604 | 0.772 | 0.862 |
| ProstT5 | whiten | I30 | 1087 | 0.705 | [0.689, 0.722] | 156.526 | 0.769 | 0.650 | 0.522 | 0.673 | 0.835 |
| ProstT5 | whiten | I20 | 1087 | 0.680 | [0.663, 0.698] | 167.220 | 0.774 | 0.607 | 0.481 | 0.597 | 0.825 |
| ProstT5 | whiten | Inone | 1087 | 0.679 | [0.661, 0.697] | 167.598 | 0.773 | 0.605 | 0.480 | 0.594 | 0.823 |
| ProstT5 | whiten | orphan | 94 | 0.634 | [0.572, 0.705] | 115.466 | 0.844 | 0.508 | 0.353 | 0.439 | 0.785 |
| ProtT5 | center | T0 | 1087 | 0.751 | [0.735, 0.767] | 143.850 | 0.827 | 0.688 | 0.591 | 0.750 | 0.869 |
| ProtT5 | center | I90 | 1087 | 0.745 | [0.730, 0.761] | 144.342 | 0.813 | 0.687 | 0.588 | 0.745 | 0.868 |
| ProtT5 | center | I50 | 1087 | 0.714 | [0.699, 0.731] | 150.928 | 0.790 | 0.652 | 0.565 | 0.692 | 0.859 |
| ProtT5 | center | I30 | 1087 | 0.677 | [0.661, 0.695] | 162.063 | 0.820 | 0.576 | 0.512 | 0.612 | 0.852 |
| ProtT5 | center | Inone | 1087 | 0.657 | [0.640, 0.674] | 171.047 | 0.824 | 0.546 | 0.484 | 0.552 | 0.846 |
| ProtT5 | center | orphan | 94 | 0.611 | [0.553, 0.686] | 115.579 | 0.693 | 0.546 | 0.327 | 0.373 | 0.797 |
| ProtT5 | none | T0 | 1087 | 0.733 | [0.718, 0.750] | 147.609 | 0.856 | 0.641 | 0.575 | 0.727 | 0.861 |
| ProtT5 | none | I90 | 1087 | 0.727 | [0.712, 0.745] | 148.141 | 0.772 | 0.687 | 0.571 | 0.722 | 0.861 |
| ProtT5 | none | I50 | 1087 | 0.700 | [0.685, 0.718] | 155.827 | 0.763 | 0.647 | 0.542 | 0.669 | 0.856 |
| ProtT5 | none | I30 | 1087 | 0.668 | [0.653, 0.686] | 164.561 | 0.813 | 0.567 | 0.491 | 0.599 | 0.846 |
| ProtT5 | none | Inone | 1087 | 0.654 | [0.636, 0.672] | 172.371 | 0.823 | 0.542 | 0.467 | 0.538 | 0.844 |
| ProtT5 | none | orphan | 94 | 0.617 | [0.552, 0.686] | 116.832 | 0.790 | 0.506 | 0.296 | 0.353 | 0.796 |
| ProtT5 | whiten | T0 | 1087 | 0.810 | [0.797, 0.825] | 130.713 | 0.863 | 0.764 | 0.650 | 0.822 | 0.885 |
| ProtT5 | whiten | I90 | 1087 | 0.808 | [0.795, 0.822] | 131.403 | 0.870 | 0.753 | 0.644 | 0.821 | 0.884 |
| ProtT5 | whiten | I50 | 1087 | 0.770 | [0.756, 0.786] | 139.605 | 0.843 | 0.710 | 0.613 | 0.765 | 0.872 |
| ProtT5 | whiten | I30 | 1087 | 0.710 | [0.694, 0.727] | 156.103 | 0.799 | 0.638 | 0.524 | 0.665 | 0.845 |
| ProtT5 | whiten | I20 | 1087 | 0.688 | [0.672, 0.706] | 166.908 | 0.816 | 0.595 | 0.483 | 0.592 | 0.838 |
| ProtT5 | whiten | Inone | 1087 | 0.688 | [0.672, 0.706] | 166.943 | 0.814 | 0.596 | 0.482 | 0.589 | 0.837 |
| ProtT5 | whiten | orphan | 94 | 0.679 | [0.615, 0.744] | 113.870 | 0.794 | 0.594 | 0.373 | 0.473 | 0.821 |

Table 2. Embedding transfer against two homology searches, with the contribution of coverage separated from that of accuracy. Δ all is the paired difference over every query; Δ answ. restricts to queries for which the homology search returned a usable hit. The final columns give the number of queries the search could not annotate and the accuracy of embedding transfer on exactly those proteins.

| Baseline | Condition | Model | PLM | Base. | Δ all | 95% CI (all) | Δ answ. | 95% CI (answ.) | n unans. | PLM there |
|---|---|---|---|---|---|---|---|---|---|---|
| DIAMOND | T0 | ESM-2 | 0.815 | 0.768 | 0.047 | [0.036, 0.058] | 0.005 | [-0.000, 0.011] | 160 | 0.647 |
| DIAMOND | T0 | ProtT5 | 0.810 | 0.768 | 0.042 | [0.032, 0.054] | 0.001 | [-0.006, 0.007] | 160 | 0.648 |
| DIAMOND | T0 | ProstT5 | 0.806 | 0.768 | 0.038 | [0.028, 0.049] | -0.001 | [-0.008, 0.004] | 160 | 0.621 |
| DIAMOND | I90 | ESM-2 | 0.812 | 0.761 | 0.051 | [0.040, 0.063] | 0.002 | [-0.003, 0.008] | 171 | 0.672 |
| DIAMOND | I90 | ProtT5 | 0.808 | 0.761 | 0.047 | [0.036, 0.059] | -0.001 | [-0.008, 0.005] | 171 | 0.669 |
| DIAMOND | I90 | ProstT5 | 0.803 | 0.761 | 0.042 | [0.031, 0.054] | -0.004 | [-0.011, 0.002] | 171 | 0.645 |
| DIAMOND | I50 | ESM-2 | 0.775 | 0.661 | 0.114 | [0.098, 0.132] | -0.003 | [-0.009, 0.007] | 292 | 0.738 |
| DIAMOND | I50 | ProtT5 | 0.770 | 0.661 | 0.110 | [0.092, 0.126] | -0.010 | [-0.019, -0.002] | 292 | 0.736 |
| DIAMOND | I50 | ProstT5 | 0.763 | 0.661 | 0.102 | [0.085, 0.120] | -0.013 | [-0.020, -0.003] | 292 | 0.719 |
| DIAMOND | I30 | ESM-2 | 0.721 | 0.323 | 0.398 | [0.372, 0.424] | 0.005 | [-0.008, 0.019] | 709 | 0.763 |
| DIAMOND | I30 | ProtT5 | 0.710 | 0.323 | 0.387 | [0.361, 0.413] | -0.005 | [-0.020, 0.010] | 709 | 0.750 |
| DIAMOND | I30 | ProstT5 | 0.705 | 0.323 | 0.381 | [0.356, 0.409] | -0.005 | [-0.015, 0.010] | 709 | 0.742 |
| jackhmmer | T0 | ESM-2 | 0.815 | 0.760 | 0.056 | [0.044, 0.066] | 0.034 | [0.025, 0.041] | 113 | 0.577 |
| jackhmmer | T0 | ProtT5 | 0.810 | 0.760 | 0.051 | [0.040, 0.061] | 0.029 | [0.020, 0.037] | 113 | 0.585 |
| jackhmmer | T0 | ProstT5 | 0.806 | 0.760 | 0.046 | [0.036, 0.057] | 0.027 | [0.018, 0.034] | 113 | 0.559 |
| jackhmmer | I90 | ESM-2 | 0.812 | 0.748 | 0.064 | [0.052, 0.074] | 0.038 | [0.028, 0.046] | 118 | 0.598 |
| jackhmmer | I90 | ProtT5 | 0.808 | 0.748 | 0.060 | [0.048, 0.070] | 0.034 | [0.024, 0.043] | 118 | 0.603 |
| jackhmmer | I90 | ProstT5 | 0.803 | 0.748 | 0.054 | [0.043, 0.064] | 0.031 | [0.021, 0.039] | 118 | 0.571 |
| jackhmmer | I50 | ESM-2 | 0.775 | 0.692 | 0.084 | [0.072, 0.098] | 0.030 | [0.022, 0.040] | 185 | 0.664 |
| jackhmmer | I50 | ProtT5 | 0.770 | 0.692 | 0.079 | [0.066, 0.092] | 0.025 | [0.015, 0.034] | 185 | 0.658 |
| jackhmmer | I50 | ProstT5 | 0.763 | 0.692 | 0.071 | [0.060, 0.085] | 0.022 | [0.013, 0.032] | 185 | 0.627 |
| jackhmmer | I30 | ESM-2 | 0.721 | 0.615 | 0.106 | [0.090, 0.122] | 0.022 | [0.009, 0.032] | 293 | 0.642 |
| jackhmmer | I30 | ProtT5 | 0.710 | 0.615 | 0.095 | [0.080, 0.112] | 0.008 | [-0.004, 0.020] | 293 | 0.639 |
| jackhmmer | I30 | ProstT5 | 0.705 | 0.615 | 0.089 | [0.075, 0.107] | 0.010 | [-0.002, 0.022] | 293 | 0.610 |
| jackhmmer | I20 | ESM-2 | 0.697 | 0.563 | 0.135 | [0.117, 0.152] | 0.024 | [0.009, 0.037] | 392 | 0.608 |
| jackhmmer | I20 | ProtT5 | 0.688 | 0.563 | 0.125 | [0.108, 0.144] | 0.013 | [-0.002, 0.026] | 392 | 0.609 |
| jackhmmer | I20 | ProstT5 | 0.680 | 0.563 | 0.118 | [0.100, 0.136] | 0.008 | [-0.006, 0.022] | 392 | 0.588 |

## Supplementary Methods

These parameters complete Sections 2.2 to 2.8 of the main text. Settings are read from the deposited result files when this document is generated, so they describe the run that produced the tables below rather than an intended configuration.

### S.1 Embeddings and transforms

Per-residue representations are mean-pooled to one vector per protein and sequences truncated before embedding. The whitening transform is ZCA: the lookup-set covariance is eigendecomposed as Sigma = U Lambda U^T and the transform applied is W = U Lambda^(-1/2) U^T, which yields an identity covariance while remaining the whitening matrix closest to the identity in the least-squares sense, so transformed dimensions keep correspondence with their untransformed counterparts. PCA whitening would additionally rotate into the eigenbasis, confounding decorrelation with a change of basis and discarding the correspondence the anisotropy diagnostic depends on. No components are discarded, so the transform is lossless in rank. Both the covariance and the mean vector are estimated on the lookup set alone and then applied to queries, so no query information enters them.

### S.2 Transfer hyperparameters

The frozen setting is k = 25, sim_floor = 0.0 and power = 3.0. Neighbour similarities are raised to power before being used as vote weights, which sharpens the contribution of the nearest neighbours without discarding the remainder.

The grid searched, deposited as params_<model>_<transform>.json, is k in {10, 25, 50, 100}, sim_floor in {0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7} and power in {1.0, 2.0, 3.0, 5.0}, scored as the mean Fmax over the T0 and I50 conditions subject to a minimum coverage of 0.9. The optimum differs between transforms (k = 100, sim_floor = 0.0, power = 5.0 for whitened ESM-2; k = 10, sim_floor = 0.5, power = 5.0 for centred ESM-2), which is why a common frozen setting is used for every reported comparison: tuning per transform would confound the effect of the transform with the effect of the tuning.

### S.3 Identity-stratified conditions

Queries are aligned against the full lookup set with DIAMOND --ultra-sensitive. For condition Ix, every lookup protein aligning to a given query at or above x% identity is removed from that query's permitted reference set, so the restriction is per-query rather than global. T0 applies no restriction; Inone removes every lookup protein returning any hit for that query. ORPHAN is not a restriction but a subset, the queries returning no hit anywhere in the lookup set, so its denominator differs from every other condition and no trend is read across that boundary. Per-condition search reach is given in Table S1.

### S.4 Baseline comparison and the answerable floor

Both homology baselines transfer GO terms using the same pooling and ancestor-max propagation as the embedding arm, with bitscore substituted for cosine similarity, so the only difference between arms is how neighbours are identified. Self-hits are discarded. A query counts as answered only when the transfer yields a non-empty predicted term set, which is stricter than returning an alignment: a hit carrying no transferable term does not count.

Conditions excluded from the paired DIAMOND comparison, because the baseline answers too few queries there for the comparison to measure a difference between methods rather than the absence of a baseline: I20 (DIAMOND answers 2.3% — undefined by construction).

No condition was excluded from the paired jackhmmer comparison.

### S.5 Structure-free structural search and clustering

3Di strings are generated for queries and lookup proteins by ProstT5 and indexed with Foldseek built from sequence alone, with no coordinates and no folding step. Search uses --alignment-type 2 with self-hits removed. Structural coherence is measured with foldseek cluster over the same 3Di representations, scoring the proportion of a set assigned to a cluster holding more than one member; a singleton is not a cluster. The degeneracy diagnostic takes per-residue Shannon entropy over the 3Di alphabet, with half the entropy of a uniform distribution over the twenty 3Di states as the threshold, so a protein below it carries less than half the information a maximally uncertain prediction would. The diagnostic and its outcome are in Table S7.

### S.6 Matched backgrounds

Two backgrounds are built for the clustering comparison. The first matches each dark protein to a background protein in the same length decile. The second matches on length decile and additionally on predicted 3Di entropy, drawn without replacement within a caliper on the entropy covariate, so that a clustering deficit surviving it cannot be attributed to poorer structure prediction on the dark set. Balance is reported as the standardized mean difference between matched sets, and the caliper, the acceptance ceiling, the achieved balance and the count of proteins left unmatched are given in Table S8 rather than repeated here.

### S.7 Phylogenetic distribution

Queries are searched with DIAMOND blastp against a panel of proteomes spanning nine clade ranks, from Decapoda outward to cellular organisms. Each gene takes the furthest rank at which any hit is found and is classified as lineage-restricted when that rank is Arthropoda or closer. Ranks are prefixed by their ordinal so the stratum ordering is explicit rather than alphabetical. The whole-proteome background is the longest-isoform gene set, length-matched to the targets; the annotation-matched control is the uncharacterized genes that are not STAT-dependent, which holds the selection criterion constant where the whole-proteome comparison does not. The structural check re-searches every gene called restricted against panel members at Ecdysozoa or beyond by the procedure of S.5, and any hit contradicts the sequence-based call. Both the strata and the bound the structural check places on them are in Table S11.

### S.8 Differential expression and matched enrichment

Gene-level counts are derived from StringTie coverage and read length and tested with PyDESeq2 under the DESeq2 negative-binomial model with apeGLM shrinkage. The contrast coefficient is read from the fitted design matrix rather than assumed, so the reported direction is the one the model fitted. Size factors are the median-of-ratios estimates, which absorb the differing library depths. Enrichment of annotation status against STAT dependence is assessed three ways -- unstratified, stratified by expression decile with Mantel-Haenszel pooling and a Robins-Breslow-Greenland interval, and by matching on expression -- and reported in Table S4. The decision rule and the reason it governs the conclusion in place of the P-values are given with that table.

### S.9 Resampling and implementation

Bootstrap intervals are 95% percentile intervals over 2000 resamples of the query set at seed 0. Comparisons between two methods or transforms use the same resampled index set for both arms, so the interval is on the paired difference rather than the sum of two independent uncertainties. Each replicate re-selects its own Fmax threshold, following the CAFA convention, so the interval is an interval on Fmax as reported, optimistic bias included. Neighbour selection for a query depends only on the reference set and never on the other queries, so predictions are computed once per model, transform and condition and only the query sample is resampled.

The pipeline runs under Python 3.13 across several conda environments, since the alignment, language-model and differential-expression stacks are not co-installable; the environment specifications are deposited. Embedding inference and 3Di prediction ran on NVIDIA L40 GPUs. Every figure and table in this work is generated from the deposited result files by scripts/43_figures.py, which contains no hard-coded numerical values and emits an audit mapping every plotted value to the result file and key it was read from.

## Supplementary Material

All values are generated from the analysis outputs by scripts/43_figures.py; none is transcribed.

Table S1. Search sensitivity and tier leakage. Queries with any permitted hit under each search, at a common transfer threshold. Conditions where a search can answer almost nothing are undefined for that search by construction and carry no accuracy interpretation (I20, Inone, orphan).

| Condition | DIAMOND answers | jackhmmer answers | DIAMOND Fmax | jackhmmer Fmax |
|---|---|---|---|---|
| T0 | 927/1087 (85.3%) | 974/1087 (89.6%) | 0.768 | 0.764 |
| I90 | 916/1087 (84.3%) | 969/1087 (89.1%) | 0.757 | 0.757 |
| I50 | 795/1087 (73.1%) | 902/1087 (83.0%) | 0.667 | 0.692 |
| I30 | 378/1087 (34.8%) | 794/1087 (73.0%) | 0.316 | 0.598 |
| I20 | 25/1087 (2.3%) | 695/1087 (63.9%) | 0.014 | 0.548 |
| Inone | 0/1087 (0.0%) | 691/1087 (63.6%) | 0.000 | 0.547 |
| orphan | 0/94 (0.0%) | 24/94 (25.5%) | 0.000 | 0.251 |

Table S2. Differential expression summary. Counts are coverage-derived from the reference quantification (read length 150.0).

| Quantity | Value |
|---|---|
| Contrast | WSSV vs PmSTAT_dsRNA_WSSV |
| Libraries used | 9 |
| Libraries excluded | SRR28572179 |
| Genes quantified | 25226 |
| Genes tested | 10231 |
| Knockdown control gene | gene-LOC119587821 |
| Control log2 fold change | 1.12 |
| Control adjusted P | 3.77e-08 |
| Significant, no fold-change threshold | 5152 |
| Of which STAT-dependent | 2683 |
| Significant at |log2FC| > 2.0 | 813 |
| Previously reported, same threshold | 675 and 138 |

Table S3. STAT dependence by expression decile. Before matching, the standardized mean difference between the two gene classes is -0.372 in log10 expression and -0.008 in log10 transcript length; this imbalance is what the stratification and matching of Table S4 exist to remove, and is not a residual. Absolute effect size against decile, Spearman rho = 0.84 (P = 0.00222).

| Decile | Expression range | Uncharacterized | Described | Cliff's δ | P |
|---|---|---|---|---|---|
| 1 | 2.3–11.9 | 10/297 (3.4%) | 34/677 (5.0%) | -0.045 | 0.263 |
| 2 | 11.9–21.1 | 16/264 (6.1%) | 33/710 (4.6%) | -0.040 | 0.334 |
| 3 | 21.1–35.5 | 35/232 (15.1%) | 84/742 (11.3%) | -0.069 | 0.112 |
| 4 | 35.5–58.9 | 28/211 (13.3%) | 149/763 (19.5%) | -0.136 | 0.00249 |
| 5 | 58.9–91.5 | 42/175 (24.0%) | 201/799 (25.2%) | -0.041 | 0.401 |
| 6 | 91.5–142.5 | 39/167 (23.4%) | 221/808 (27.4%) | -0.105 | 0.032 |
| 7 | 142.5–233.2 | 45/165 (27.3%) | 280/808 (34.7%) | -0.127 | 0.00983 |
| 8 | 233.2–405.9 | 41/146 (28.1%) | 330/828 (39.9%) | -0.186 | 0.000336 |
| 9 | 405.9–956.5 | 44/137 (32.1%) | 366/837 (43.7%) | -0.214 | 5.76e-05 |
| 10 | 956.5–83908.2 | 28/100 (28.0%) | 458/875 (52.3%) | -0.313 | 2.85e-07 |

Table S4. Pooled association between annotation status and STAT dependence. The unstratified odds ratio is confounded with expression; the Mantel–Haenszel estimate pools across expression deciles with Robins–Breslow–Greenland intervals, and the matched estimate compares each uncharacterized gene with a described gene of similar expression. An odds ratio below one indicates that uncharacterized genes are less often STAT-dependent. Not every criterion of the Section 2.7 rule is met; the criteria are reported individually rather than collapsed into a verdict.

| Quantity | Value |
|---|---|
| Unstratified odds ratio | 0.55, P = 6.93e-21 |
| Mantel–Haenszel pooled odds ratio (10 strata) | 0.72 [0.63, 0.83] |
| Caliper-matched odds ratio | 0.80, P = 0.0101 |
| Paired permutation P (matched) | 0.004 |
| Matched pairs | 1888 (6 dropped outside caliper) |
| SMD, log10 expression — before matching | -0.372 |
| SMD, log10 expression — after matching | -0.001 |
| SMD, log10 length — after matching | 0.000 |
| Cliff's δ, fold-change distributions | -0.154, P = 2e-25 |
| Decision rule (Section 2.7) | |δ| ≥ 0.147: met; odds ratio ≥ 1.25 or ≤ 0.80: not met; matched SMD ≤ 0.10: met |

Table S5. Calibration applied to the target proteins. Each protein is scored against the subset matching its own homology situation. Target proteins' median nearest-neighbour similarity is 0.375 against 0.351 for the calibration subset.

| Subset | Source | n (benchmark) | Fmax | Score threshold | Precision | Recall | BP | MF | CC |
|---|---|---|---|---|---|---|---|---|---|
| orphan | hardened (DIAMOND + jackhmmer) | 70 | 0.625 | 0.30 | 0.862 | 0.491 | 0.324 | 0.382 | 0.767 |
| homolog | benchmark | 1087 | 0.815 | 0.38 | 0.862 | 0.773 | 0.656 | 0.837 | 0.882 |

Per-protein predictions are provided as annotation_targets.csv (one row per protein) and annotation_targets_long.csv (one row per protein and term).

Table S6. Annotation accuracy as the definition of an orphan protein is tightened. Each nested row adds one search that must also return no hit, so the sets are subsets of one another; the final rows hold the proteins removed at each step, scored on their own. Accuracy over the full tightening is 0.664 on 94 proteins against 0.649 on 52 (-0.015), and the intervals overlap. The 18 proteins removed by structural hardening score 0.559, below the 70-protein set's 0.625, so removing them raises the mean. A remote structural relative does not make a protein easier to annotate by embedding transfer; fold-level similarity is often functionally uninformative.

| Definition | n | Fmax | 95% CI | Role |
|---|---|---|---|---|
| no BLAST-class hit | 94 | 0.664 | [0.599, 0.732] | nested definition |
| no hit, either sequence search | 70 | 0.625 | [0.535, 0.708] | nested definition |
| no hit from sequence or structure | 52 | 0.649 | [0.549, 0.746] | nested definition |
| ...rescued by profile search only | 24 | 0.734 | [0.650, 0.867] | excluded proteins, scored separately |
| ...rescued by structure only | 18 | 0.559 | [0.401, 0.719] | excluded proteins, scored separately |

Table S7. Structural hardening of the orphan set and the diagnostic that tests it. 3Di states are predicted from sequence by ProstT5 rather than derived from coordinates; the entropy columns exist because a degenerate prediction would produce a spurious absence of structural neighbours. The diagnostic fires: predicted 3Di entropy is lower in the dark set by 0.65 bits (Cliff's delta -0.395, P = 5.48e-05), so the raw clustering comparison cannot be read at face value. The entropy-matched row of Table S8 is the one that carries that result.

| Quantity | Value |
|---|---|
| Orphan proteins searched structurally | 70 |
| With a structural relative | 18 (25.7%, 95% CI 16.9–37.0%) |
| Surviving all three searches | 52 |
| 3Di entropy, median (dark set) | 2.399 |
| Below the degeneracy threshold (dark set) | 31/70 |
| 3Di entropy, median (background) | 3.050 |
| Below the degeneracy threshold (background) | 10/70 |
| 3Di entropy gap (bits) | -0.651 |
| Cliff's delta, 3Di entropy | -0.395 |
| P, 3Di entropy | 5.48e-05 |
| Degeneracy threshold (bits) | 2.16 |

Table S8. Proportion of proteins assigned to a structural cluster, against two backgrounds. The second background is matched additionally on predicted 3Di entropy, so a deficit that survives it cannot be attributed to poorer structure prediction on the dark set. Standardized mean difference after matching is 0.011 in length and -0.009 in 3Di entropy, within a caliper of 0.20 SD and a ceiling of 0.10; 1 protein fell outside the caliper.

| Comparison | Dark set | Control | Difference (pp) | Odds ratio [95% CI] | P |
|---|---|---|---|---|---|
| matched on length | 2/70 (2.9%) [0.8, 9.8] | 21/70 (30.0%) [20.5, 41.5] | -27.1 [-38.6, -15.7] | 0.084 [0.022, 0.327] | 1.51e-05 |
| matched on length and 3Di entropy | 2/70 (2.9%) [0.8, 9.8] | 15/69 (21.7%) [13.6, 32.8] | -18.9 | 0.128 [0.032, 0.511] | 0.000617 |

Table S9. Amino-acid composition and predicted disorder. Entropy is Shannon entropy over the twenty amino acids, so a low value would indicate low-complexity sequence. The Uversky criterion is R > 2.785*H - 1.151 (Kyte-Doolittle, normalised 0-1), computed from the sequence alone and independent of every language model used elsewhere in this work.

| Quantity | Value |
|---|---|
| Amino-acid entropy, median (dark) | 4.051 |
| Amino-acid entropy, median (background) | 4.058 |
| Cliff's delta, amino-acid entropy | -0.112 |
| P, amino-acid entropy | 0.116 |
| Uversky-disordered (dark) | 19/70 (27.1%) |
| Uversky-disordered (background) | 113/993 (11.4%) |
| Odds ratio, predicted disorder | 2.94 [1.68, 5.12] |
| P, predicted disorder | 0.000493 |

Table S10. Sequence homology against structural reach for the 328 target proteins. The marginal counts cannot be combined: proteins with a structural relative include many that already had a sequence homologue, which is why the cross-tabulation is given rather than the two totals. Of the 190 with no sequence homologue, 57 (30.0%) have a structural relative, and 133 are beyond the reach of either search.

| Target proteins | Structural relative | No structural relative | Total |
|---|---|---|---|
| No sequence homologue | 57 | 133 | 190 |
| Sequence homologue | 100 | 38 | 138 |
| Total | 157 | 171 | 328 |

Table S11. Furthest clade at which a homologue is detectable, by gene set. Ranks run from genes with no detectable homologue outside the species to genes with homologues in bacteria. Against the whole proteome, odds ratio 1.97 (P = 8.86e-07). Against uncharacterized genes that are not STAT-dependent, odds ratio 1.24 (P = 0.0883). Strata are inferred from detectable sequence homology, and absence of detection is not absence of a homologue; this study shows sequence search failing on exactly these proteins. The structural arm bounds that bias: 73 of the 167 targets called restricted have a structural relative beyond Arthropoda (43.7%), so the sequence-only figure of 50.9% is an upper bound and 28.7% a lower one.

| Furthest clade (rank) | STAT-dependent dark | Uncharacterized control | Proteome background |
|---|---|---|---|
| 0 | 59 (18.0%) | 193 (12.3%) | 89 (13.6%) |
| 1 | 86 (26.2%) | 401 (25.6%) | 77 (11.7%) |
| 2 | 6 (1.8%) | 26 (1.7%) | 7 (1.1%) |
| 3 | 16 (4.9%) | 95 (6.1%) | 53 (8.1%) |
| 4 | 4 (1.2%) | 19 (1.2%) | 3 (0.5%) |
| 5 | 21 (6.4%) | 72 (4.6%) | 14 (2.1%) |
| 6 | 31 (9.5%) | 102 (6.5%) | 26 (4.0%) |
| 7 | 78 (23.8%) | 407 (26.0%) | 162 (24.7%) |
| 8 | 22 (6.7%) | 222 (14.2%) | 179 (27.3%) |
| 9 | 5 (1.5%) | 30 (1.9%) | 46 (7.0%) |
| Lineage-restricted (rank ≤ 3) | 167/328 (50.9%, 95% CI 45.5–56.3%) | 715/1567 (45.6%, 95% CI 43.2–48.1%) | 226/656 (34.5%, 95% CI 30.9–38.2%) |

## Figure legends and alt text

### Figure 1

Fig. 1. Embedding anisotropy and its correction. (A) Cumulative variance explained by the ranked principal directions of the reference embeddings; the dashed line marks 50%. (B, C) Paired bootstrap change in protein-centric Fmax relative to untransformed embeddings, for centering and for whitening, over all benchmark queries (B) and over the orphan subset (C). Bars are 95% percentile intervals from 2000 paired resamples; filled markers indicate intervals excluding zero.

Alt text: Three-panel line and interval plot. Panel A shows cumulative variance against ranked embedding dimension on a logarithmic axis for three protein language models, each reaching half of total variance within a small number of dimensions (ESM-2 2, ProtT5 23, ProstT5 5). Panels B and C show change in Fmax relative to untransformed embeddings with 95% confidence intervals: whitening gives a clear positive shift in both panels, whereas centering alone gives a small shift over all queries and none on orphans.

### Figure 2

Fig. 2. Annotation accuracy as homologous evidence is withdrawn. (A) Protein-centric Fmax for whitened embeddings across identity-stratified conditions, from all queries (T0) through progressively stricter identity ceilings. The rightmost column is the orphan subset: the queries for which BLAST-class search returns no hit at all, with its size in parentheses. It is plotted detached and on a shaded background because it is a subset of the queries rather than a further exclusion applied to all of them, so the denominator differs from every other column and no trend should be read across the gap. Figure 4 shows what becomes of this subset under a more sensitive search. Error bars are 95% bootstrap intervals. (B) Fmax by Gene Ontology aspect for the best-performing model, over all queries (solid) and over orphans (hatched); the corresponding values for the other models are given in Table 1.

Alt text: Two-panel figure. Panel A plots Fmax against increasingly strict homology exclusion for three protein language models; all three decline gradually and remain well above zero on the orphan subset, which is drawn as a detached point because it rests on fewer proteins. Panel B is a grouped bar chart of Fmax split by ontology aspect for one model, with cellular component highest, molecular function intermediate and biological process lowest, and every aspect scoring lower on orphans than on the full query set.

### Figure 3

Fig. 3. Reach, not accuracy, is what embedding transfer adds. (A) Fmax for embedding transfer and for two homology searches across the identity-stratified conditions, all transferring at the same significance threshold. As in Figure 2, the orphan column is a subset of the queries and is shown detached on a shaded background; a break in a line marks a condition for which that method has no measurement. (B) Fraction of queries for which each search finds any permitted hit. (C) Paired difference in Fmax between embedding transfer and profile search, over all queries and over only those the profile search could answer; filled markers indicate 95% intervals excluding zero.

Alt text: Three-panel figure comparing embedding-based transfer with sequence-homology search. Panel A shows Fmax falling for both homology searches as identity ceilings tighten while embedding transfer declines far less. Panel B shows the fraction of queries each homology search can answer at all, falling steeply for the stricter conditions. Panel C shows that the advantage over all queries largely disappears when restricted to queries the profile search could answer, indicating the gain comes from coverage rather than accuracy.

### Figure 4

Fig. 4. The orphan subset withstands a more sensitive search. (A) Number of benchmark proteins retaining orphan status as the iterative-profile E-value threshold is relaxed; the dashed horizontal line is the count from BLAST-class search alone and the vertical line marks the threshold adopted. (B) Fmax with 95% bootstrap intervals for the original orphan subset, the subset surviving profile search, and the proteins removed by it.

Alt text: Two-panel figure. Panel A shows the number of proteins still classed as orphans decreasing as the profile-search E-value threshold is relaxed, with a reference line for the count from BLAST-class search alone. Panel B shows Fmax with confidence intervals for three nested subsets; the hardened subset scores slightly lower than the original and the removed proteins score higher, and all three intervals overlap.

### Figure 5

Fig. 5. Structural reach and biophysical character of the dark proteome. (A) Annotation accuracy under three nested definitions of an orphan protein, each adding one search that must also return nothing; the shaded field holds the proteins each step removed, scored separately. Error bars are 95% percentile bootstrap intervals. (B) Cross-tabulation of sequence homology against structural reach for the target proteins, showing that the two searches recover overlapping but distinct sets. (C) Proportion of proteins falling in a structural cluster, against a background matched on length alone and against one matched additionally on predicted 3Di entropy; odds ratios with 95% intervals and Fisher exact P. (D) Charge–hydropathy distribution with the Uversky boundary; points above the line satisfy the criterion for intrinsic disorder. The boundary and both percentages are arithmetic over the amino-acid sequence and involve no language model.

Alt text: Four-panel figure. Panel A shows annotation accuracy under progressively stricter orphan definitions, with the proteins excluded at each step scored separately in a shaded region at the right and scoring lower than the sets they were removed from. Panel B shows horizontal stacked bars for target proteins with and without a sequence homologue, each split by whether a structural relative was found; a substantial number of proteins with a sequence homologue have no structural hit and vice versa. Panel C shows that the deficit in structural clustering for the dark set relative to its background persists when the background is additionally matched on predicted structure quality. Panel D is a scatter plot of net charge against hydropathy in which the dark proteins sit disproportionately above the disorder boundary compared with the background cloud. Structural relatives were found for 18 of 70 previously orphan proteins.

### Figure 6

Fig. 6. Application to STAT-dependent uncharacterized genes. (A) Percentage of genes whose expression depends on STAT, by expression decile, for genes with and without a functional description in the reference annotation. (B) Effect size of the difference in fold-change distributions within each decile; filled markers are significant at p < 0.05 and ρ is the Spearman correlation of absolute effect size with expression. (C) Gene Ontology aspects assigned to the target proteins by calibrated embedding transfer; counts above each bar.

Alt text: Three-panel figure. Panel A shows the percentage of STAT-dependent genes rising with expression for both gene classes, with described genes consistently higher than uncharacterized genes and the gap widening at high expression. Panel B shows the effect size of that difference becoming more negative as expression increases, with a positive Spearman correlation between absolute effect size and expression. Panel C shows the proportion of target proteins receiving molecular function, biological process, or only cellular component terms.

### Figure S1

Fig. S1. Phylogenetic distribution of detectable homology. (A) Cumulative proportion of genes whose furthest detectable homologue falls at or before each clade rank, for the STAT-dependent uncharacterized targets, a control of uncharacterized genes that are not STAT-dependent, and a length-matched whole-proteome background. The shaded field marks the ranks counted as lineage-restricted. (B) Proportion lineage-restricted in each set, with Wilson 95% intervals and the two odds ratios. The enrichment against the whole proteome is substantial, and the enrichment against uncharacterized genes that are not STAT-dependent is not detectable, which places the restriction with the absence of annotation rather than with the transcriptional response. The dashed mark on the target bar, where present, is the proportion remaining once proteins with a structural relative beyond the restricted ranks are removed. Only the target set was searched structurally, so this mark is not comparable with the other two bars, which carry the same over-calling uncorrected; it bounds the target figure from below rather than ranking the three sets. Strata rest on detectable sequence homology, and absence of detection is not absence of a homologue.

Alt text: Two-panel supplementary figure. Panel A shows cumulative distributions of the furthest clade at which a homologue is detected; the target and control curves rise steeply within the arthropod ranks and track each other closely, while the proteome background rises more gradually and reaches high cumulative values only at the deepest ranks. Panel B shows three bars of the lineage-restricted percentage with confidence intervals: the targets and the uncharacterized control are similar and overlapping, and both are higher than the proteome background. A dashed line within the target bar marks the lower value reached after proteins with a distant structural relative are excluded; this adjustment was applied only to the target set and does not place it below the other two.

