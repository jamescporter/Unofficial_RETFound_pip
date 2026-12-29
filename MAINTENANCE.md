# Maintenance and reproducibility notes

Source-level review of the current checkout (29 December 2026). The released package name, citation, DOI, dependency metadata and upstream provenance remain unchanged. No wheel installation, benchmark rerun or checkpoint validation was performed during this review. These notes record limitations and proposed maintenance, not errors established in published or historical benchmark results.

## Release metadata

[Issue #2](https://github.com/jamescporter/Unofficial_RETFound_pip/issues/2) already tracks metadata updates for the next genuine release. Do not create a release solely to tidy metadata or rename the existing package. [CITATION.cff](CITATION.cff) records the packaging release; attribute the original implementation and papers to their authors.

## Checkout and package interfaces

| Finding in reviewed source | Future maintenance check |
|---|---|
| [models_vit.py](retfound/models_vit.py) defines `RETFound_mae` rather than the older `vit_large_patch16` name. The [fine-tuning parser](retfound/main_finetune.py) still defaults to the old model name. | Reconcile the default with the intended architecture, and test the public examples against the release that documents them. |
| Training implementation imports sibling `models_vit`, `util` and `engine_finetune` as top-level names, while the package's architecture example imports from `retfound`. [The retained upstream README](retfound/RF_README.md) and [MESSIDOR2 example](retfound/examples/RETFound_MESSIDOR2_demo.ipynb) assume source-directory execution. | Distinguish source-checkout commands from installed-package entry points and test both before claiming support. |
| [latent_feature.ipynb](retfound/latent_feature.ipynb) contains literal tab characters inside a JSON string (the committed notebook fails JSON parsing). | Repair the notebook escaping and validate its schema and example. The historical notebook is not changed by this documentation pass. |
| [CLI parser](retfound/main_finetune.py) accepts `--norm`, `--enhance` and `--datasets_seed`, while the [dataset loader](retfound/util/datasets.py) uses ImageNet normalisation and `args.seed` without using these settings. | Verify which settings are intended to be supported, and either implement or document their limitations. No runtime options are changed here. |

## APTOS2019 troubleshooting

[Issue #1](https://github.com/jamescporter/Unofficial_RETFound_pip/issues/1) already tracks adjacent-grade confusion. Two additional static checks to incorporate when that issue is investigated:

- [Dataset construction](retfound/main_finetune.py) builds separate `ImageFolder` datasets for train, validation and test. Class-index mappings are not explicitly checked for equality across these splits. Verify class presence, ordering and checkpoint label mapping before changing losses or balancing.
- The [latent feature example](retfound/latent_feature.ipynb) directly resizes images to 224 × 224, while the [classification evaluation loader](retfound/util/datasets.py) resizes and centre-crops. Matching ImageNet channel normalisation therefore does not by itself establish identical spatial preprocessing.

Neither observation demonstrates the cause of the previously reported confusion pattern. Record the exact split/checkpoint and transforms, confirm mappings and reproduce the baseline only if a genuine maintenance task is approved. No new experiment, package release, dependency change, executable repair or duplicate issue is required by this documentation update.
