# Enron-10: primary experimental results

Results accompanying **Rank-Aware Client Selection Under Exact-Isolation Guards: Evaluating Update Recovery Beyond the Public Aggregate**, by Elham Shammar, Xiaohui Cui, and Mohammed A. A. Al-qaness.

## Scope
This is a results-only release. It supports checking primary utility summaries and the five-seed aggregate-referenced recovery comparisons. It does not reproduce training, graph construction, or all supplementary experiments. It contains no medical images, email messages, graph edges, model checkpoints, update vectors, or third-party source code.

## Files

- `primary_utility.csv`: 75 rows. Columns: `dataset`, `seed`, `policy`, `checkpoint_steps`, `accepted_rounds`, `test_split_n`, `test_accuracy`, `test_balanced_accuracy`.

- `ls_recovery.csv`: 2700 rows. Columns: `dataset`, `seed`, `policy`, `round`, `window`, `observer`, `target`, `observer_contributed`, `replay_ls_cosine`, `replay_naive_cosine`, `public_aggregate_cosine`, `ls_advantage`, `naive_advantage`.

- `cw_rr_recovery.csv`: 2700 rows. Columns: `dataset`, `seed`, `policy`, `round`, `window`, `observer`, `target`, `observer_contributed`, `public_aggregate_cosine`, `temporal_cosine`, `temporal_advantage`, `ls_cosine`, `naive_cosine`, `selected_W`, `selected_gamma`, `selected_lambda_factor`.


## Interpretation
Datasets: `pneumonia` = PneumoniaMNIST; `path` = PathMNIST; `organ` = OrganAMNIST. Seeds: 11, 22, 33, 44, 55. Primary utility uses 4,500 cumulative local steps and nine accepted rounds. Utility values are fractions; multiply by 100 for percentages. Sample standard deviations use ddof=1 across seeds.

Policies: `rank_worst` = rank-aware (H=7); `online_exactly6` = guarded online (H=0); `fixed_batch_multi_round_secagg` = fixed batching; `guarded_random` = guarded random; `guarded_power_of_choice` = guarded Power-of-Choice.

Recovery scores are cosine similarities. Advantage is estimator cosine minus public-aggregate cosine on the same case. `temporal_*` denotes CW-RR; `naive_*` denotes component averaging. Recovery records cover two policies, three datasets, five seeds, and accepted rounds 8 and 9. Observer and target are cohort indices, not patient identifiers. Cases are correlated within a training run and are not independent replicates. Policies may select different cases. `window` is the zero-based trace window; `round` is the accepted-round index. The declared CW-RR setting is W=8, gamma=1, lambda factor=0.


## Original data
MedMNIST and the Enron trace remain available through their original providers. This release contains only derived numerical experimental measurements.
