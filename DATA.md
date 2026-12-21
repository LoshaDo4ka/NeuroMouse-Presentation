# Data index

[Overview](README.md) · [Research report](NeuroMouse_Report.md) · [Results by experiment](RESULTS.md) · [Snapshot inventory](SNAPSHOT.csv)

This December 22, 2026 selection contains **306 CSV tables and 92 JSON files**. It includes all 96 numerical files selected in November, updated from the research workspace. Most data come from NeuroMouse revision `ce7ed54`. The inventory identifies newer saved outputs from the workspace and pilot results from `archive/pilots` revision `d923860`. Study dates and cohort definitions belong to the individual analyses.

## Recordings and baseline models

| Material | What to look for |
| --- | --- |
| [EEG processing](results/stage1/) | Signal checks, power by frequency band, channel and time-window summaries |
| [Phase analysis](pilots/eeg-phase-synthetic/), [single recording](pilots/eeg-phase-s001/), [replication](pilots/eeg-phase-replication/) | Synthetic checks, epoch quality and replication across recordings |
| [Allen CA1](pilots/allen-ca1-phase/output/summary.json) | Phase locking and sensitivity to block length |
| [Spike sorting and population activity](results/mouse_stage/stage4/), [39-session analysis](results/mouse_stage/stage4/multisession/) | Synthetic benchmark, recorded units, condition sensitivity and bootstrap estimates |
| [Regional networks](results/mouse_stage/biological_network/) | Nodes, edges and alignment for stimulus, choice and feedback |
| [Single session](results/mouse_stage/mouse_decoder_metrics.csv), [model selection](results/mouse_stage/ai_experiments/) | Initial split, feature selection, nested validation and permutation controls |
| [Multiple sessions](results/mouse_stage/multisession/), [experiment card](results/mouse_stage/decoder_experiment_card.csv) | Target-specific trial counts, classifier comparisons, normalization and held-out groups |

## Validation across recordings

| Material | What to look for |
| --- | --- |
| [Collection transfer](results/mouse_stage/multisession/scientific_validation/dataset_transfer.csv), [laboratories](results/mouse_stage/multisession/scientific_validation/lab_transfer.csv), [time](results/mouse_stage/multisession/scientific_validation/temporal_transfer.csv), [blocks](results/mouse_stage/multisession/scientific_validation/online_blocks.csv) | Evaluation units and changes across distributions |
| [Group comparison](results/mouse_stage/multisession/scientific_validation/external_comparison/), [decoder tuning](results/mouse_stage/multisession/scientific_validation/decoder_tuning/run.json), [regional ablation](results/mouse_stage/multisession/scientific_validation/region_ablation/run.json) | Paired group performance, tuning and regional contributions |
| [Independent holdout](results/mouse_stage/multisession/independent_holdout/), [feedback windows](results/mouse_stage/multisession/scientific_validation/feedback_windows/) | Cohort selection, exclusions, per-mouse estimates and event timing |
| [Behavioral controls](results/mouse_stage/multisession/scientific_validation/feedback_confound.csv), [added value of spikes](results/mouse_stage/multisession/scientific_validation/feedback_neural_increment.csv), [thresholds](results/mouse_stage/multisession/scientific_validation/feedback_threshold_audit.csv) | Behavioral covariates and sensitivity to the decision rule |
| [Wheel signals](results/mouse_stage/multisession/scientific_validation/wheel_feedback/), [external cohort](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/external/), [retraining](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/retrained/), [calibration](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/session_calibration_v1/) | Separate external, retrained and calibrated evaluations |
| [Matched warnings](results/mouse_stage/multisession/scientific_validation/early_warning_matched/), [within-session warnings](results/mouse_stage/multisession/scientific_validation/early_warning_within/) | Frozen rules, matched false alarms and individual mice |

## Choice and spike forecasting

| Material | What to look for |
| --- | --- |
| [Temporal choice](results/mouse_stage/multisession/temporal_choice/), [hemispheres](pilots/ibl-hemisphere/) | Time ordering, coverage checks and hemisphere-specific features |
| [Premovement analysis](results/mouse_stage/multisession/premovement_choice/), [animal transfer](results/mouse_stage/multisession/animal_evaluation/), [clipping](results/mouse_stage/multisession/animal_evaluation/clipping_replication/) | Matching, session shifts and sensitivity to outlying counts |
| [Within-session choice](pilots/ibl-within-session-choice/results/), [ten-mouse comparison](pilots/ibl-choice-controls-new-cohort/) | Behavioral controls, clusters and movement-aligned decoding |
| [Movement timing](output/ibl_movement_audit/results/), [probability adjustment](output/ibl_movement_audit/adjusted/) | Trial composition, timing strata, model errors and paired changes |
| [First cohort attempt](results/mouse_stage/multisession/scientific_validation/context_weights/), [new sessions](results/mouse_stage/multisession/scientific_validation/context_weights_sessions/), [PCA](results/mouse_stage/multisession/scientific_validation/context_weights_pca/) | Cohort eligibility, follow-up design, contrast effects and sensitivity to confidence penalties |
| [Two-by-two study](results/mouse_stage/multisession/scientific_validation/choice_2x2/) | Selection, data extraction and a conditional analysis plan. No final model comparison is available in this snapshot. |
| [Latent state](pilots/ibl-latent-state/), [learned state](pilots/ibl-learned-ssm/), [50 ms forecast](pilots/ibl-ssm-future-50ms/results/) | Model comparisons with static, shuffled and persistence controls |
| [State verification](pilots/ibl-prefix-state/), [initial state comparison](results/mouse_stage/multisession/scientific_validation/prefix_state/), [25 ms bins](results/mouse_stage/multisession/scientific_validation/prefix_state_25ms/) | Separate choice and future neural targets, matched temporal resolution |
| [Dynamic neural model](results/mouse_stage/multisession/scientific_validation/dynamic_neural/), [stability](results/mouse_stage/multisession/scientific_validation/dynamic_stability/), [diagnostics](output/dynamic_stability/), [hybrid decoder](results/mouse_stage/multisession/scientific_validation/hybrid_decoder/) | Sensitivity to initialization, neural stability, history and combinations of decoders |
| [Single-cluster forecasts](results/mouse_stage/multisession/scientific_validation/spike_forecast/) | Counts from 200 to 250 ms, paired effects, calibration, cohort subsets and exclusions |

## Replay and feedback

| Material | What to look for |
| --- | --- |
| [Software loop](results/mouse_stage/stage6/), [virtual feedback](results/mouse_stage/stage8/) | Timing, synthetic robustness, open and closed loops, session-level changes |
| [Dynamic control](results/mouse_stage/multisession/scientific_validation/dynamic_control/), [effector tests](results/mouse_stage/multisession/scientific_validation/effector_validation/), [predictor correction](results/mouse_stage/multisession/scientific_validation/predictor_correction/), [replay](results/mouse_stage/multisession/scientific_validation/predictor_replay/) | Alternative controllers, response assumptions, stress tests and corrected comparisons |
| [Biological checks](results/mouse_stage/multisession/scientific_validation/biological_control/), [hippocampal responses](results/mouse_stage/multisession/scientific_validation/hippocampal_response/) | Measurements from published experiments and limits on extrapolation to software control |
| [Hippocampal dynamics](results/mouse_stage/multisession/scientific_validation/hippocampal_dynamics/), [calibration](results/mouse_stage/multisession/scientific_validation/hippocampal_calibration/), [CA1 simulation](results/mouse_stage/multisession/scientific_validation/ca1_control/) | Response profiles, session adaptation and virtual control using recordings from separate animals |

## Reading and verifying the tables

- **Identifiers.** A subject or mouse identifies an animal. An EID identifies a session. Cluster numbers have meaning within their recording and probe. Different experiments may include the same animals.
- **Metrics.** BA and BAcc denote balanced accuracy. AUC measures discrimination across thresholds. Lower log loss, Brier score and mean squared error indicate better predictions. Values stored as fractions require multiplication by 100 for percentages.
- **Paired comparisons.** In the movement audit, a positive loss difference means a higher loss for the candidate. In the contrast and spike forecasting tables, positive gain means lower loss for the candidate. Use the reference and model columns in each file.
- **Uncertainty.** Read intervals with their specific sampling unit. Many comparisons resample mice. The multi-session tables also include blocked estimates. Pooled rates need not match means across mice.
- **File integrity.** [SNAPSHOT.csv](SNAPSHOT.csv) lists the repository path, source, byte count and SHA-256 of each published file except itself. Hashes refer to Git file contents with LF line endings. The inventory also gives data row counts for CSV tables. The largest files may exceed the GitHub preview limit. Use the raw file download to read every row.
- **Source records.** Some original manifests identify files, scripts and hashes from the research environment. They document how those studies ran. The presentation omits application code, trained parameters, raw signals, caches, trial-level predictions and local drafts. The exported tables and metadata use English labels. Missing nonfinite values in the sorting summary appear as JSON nulls.
