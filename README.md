# UNSUP_Clustering_ClassicCollection

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation (cluster labels)` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **10/12 pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3). One repository for a collection of classic
algorithms (registry v1.3 decision 12); every algorithm is a `--model` of `code/classic_unsup.py`.

| | |
| --- | --- |
| Check level | **S - first-pass check** on a small benchmark: it runs and its output beats a trivial reference. Not a performance claim; the detailed verification follows later. |
| Data | Crop36 ResNet-18 features, 3000-crop stratified test subset, PCA 50 |
| Pass rule | NMI with the 36 classes > NMI of random assignment with the same cluster sizes + 0.05 |
| Compute | CPU |

## Results (algorithms that passed)

| Algorithm | Metric | Value | Reference | Verdict | Run |
| --- | --- | --- | --- | --- | --- |
| affinity_propagation | NMI | **0.5615** | 0.2335 | pass | `python code/classic_unsup.py --model affinity_propagation` |
| agglomerative | NMI | **0.5298** | 0.0666 | pass | `python code/classic_unsup.py --model agglomerative` |
| birch | NMI | **0.5115** | 0.0667 | pass | `python code/classic_unsup.py --model birch` |
| dbscan | NMI | **0.1739** | 0.0057 | pass | `python code/classic_unsup.py --model dbscan` |
| fuzzy_cmeans | NMI | **0.0714** | 0.0091 | pass | `python code/classic_unsup.py --model fuzzy_cmeans` |
| hdbscan | NMI | **0.1239** | 0.0049 | pass | `python code/classic_unsup.py --model hdbscan` |
| kmeans | NMI | **0.504** | 0.0656 | pass | `python code/classic_unsup.py --model kmeans` |
| kmedoids | NMI | **0.4612** | 0.0629 | pass | `python code/classic_unsup.py --model kmedoids` |
| som | NMI | **0.4965** | 0.0651 | pass | `python code/classic_unsup.py --model som` |
| spectral | NMI | **0.5608** | 0.0658 | pass | `python code/classic_unsup.py --model spectral` |

Per-algorithm details (implementation notes, sample sizes) are in `results/<algorithm>.json`.

Not included (S check not passed, kept in the S table only): meanshift (fail: NMI not above random assignment + 0.05); optics (fail: NMI not above random assignment + 0.05)

## Method and Workshop deviations

See the docstring and the NOTES table at the top of `code/classic_unsup.py`: it names the paper of every algorithm,
the library used or the own implementation, and every simplification.

## Licence

Code of this repository: MIT (see LICENSE). Datasets and third-party libraries keep their own licences.
