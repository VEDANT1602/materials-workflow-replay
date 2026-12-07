# Two classifiers, identical label scores, different AUCs

On the published credit-g folds, ZeroR and a locally weighted decision stump both had accuracy 0.700 and Cohen's kappa 0. Their AUCs from six-decimal probabilities were 0.500000 and 0.759483. Recovering the missing AUC from those two label scores would require knowing which workflow produced them. [Four refits and archived predictions](study/refit_results.csv)

To measure how often that ambiguity mattered, the replay kept 2,688 reports fixed across seven OpenML tasks and expanded the candidate catalog from 384 to 1,536 runs per task.

| Printed accuracy and kappa | Reports initially within the ±0.01 AUC bound | Lost the bound in the larger catalog |
| --- | ---: | ---: |
| Coarse rounding | 1,110 | 318 (28.65%) |
| Finer rounding | 2,216 | 582 (26.26%) |

The denominators count reports that met the bound before expansion. The catalog covers four retrieved pages per task. A report that still has a narrow range among those candidates could gain another match in a larger search. [Catalog counts by task](study/catalog_expansion.csv)

Run `python study/check_expansion.py` to independently reconstruct the counts using exact arithmetic. The [study guide](study/README.md) also explains how to refit the credit-g workflows. The copper data and root-level program belong to the earlier materials example.

Reproducibility study by Vedant Thaker. [Edition history](study/PREPARATION.md) · [Technical-report catalog](https://github.com/VEDANT1602/research-library/blob/main/CATALOG.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/materials-workflow-replay/tree/dd25dfa4c070c7bd34a78c382b4a009138cb2d92)
