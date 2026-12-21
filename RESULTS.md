# NeuroMouse results by experiment

[Overview](README.md) · [December research report](NeuroMouse_Report.md) · [Data index](DATA.md)

## Signal processing and population activity

The original EEG analysis used a human recording to test filtering, channel quality checks and spectral features. The mouse analyses use local field potentials and spike recordings. These signals come from different preparations and answer different questions.

- [EEG verification](results/stage1/verification_results.json) records the quality checks, including a blank segment outside the analyzed interval. The [phase experiments](pilots/eeg-phase-replication/combined_results.csv) compare results across data splits.
- The [sorting benchmark](results/mouse_stage/stage4/stage4_summary.json) used synthetic recordings with 12 known units. The sorter returned 11 units. The same summary separately describes 778 recorded units across 260 trials from Richards. Of these units, 101 met an uncorrected significance threshold of 0.05 and 31 survived false discovery rate correction.
- Across [39 Steinmetz sessions](results/mouse_stage/stage4/multisession/stage4_multisession_bootstrap.csv), the median of session-level median firing rates was 1.30 Hz (95% interval 1.15 to 1.57). The [regional network](results/mouse_stage/biological_network/) uses a different set of 178 sessions. The edges show correlations in activity, with no inferred direction of influence.

## Stimulus side within one session

The first decoder used spike counts from 778 units in a 400 ms window. The split assigned 147 of 196 eligible trials to training and 49 to testing. Balanced accuracy averages the recall for each class, giving equal weight to left and right trials.

| Classifier | Accuracy | Balanced accuracy |
| --- | ---: | ---: |
| Logistic regression | 55.10% | 53.53% |
| Linear discriminant analysis (LDA) | 65.31% | 62.16% |
| Multilayer perceptron (MLP) | 61.22% | 54.83% |

The small test set limits precision. A separate nested cross-validation experiment with 20 ms bins and feature selection reached 86.24% mean balanced accuracy within the recording. It used different features and splits. Its score cannot estimate performance on an unfamiliar mouse.

[Single split](results/mouse_stage/mouse_decoder_metrics.csv) · [Nested validation folds](results/mouse_stage/ai_experiments/ai_nested_cv.csv) · [Permutation test](results/mouse_stage/ai_experiments/ai_permutation.json)

## Transfer across collections

The pooled dataset spans 172 sessions from 143 mice. Eligibility depends on the target. The [dataset summary](results/mouse_stage/multisession/ms_dataset.json) counts 78,252 stimulus trials, 87,137 choice trials and 91,093 feedback trials. Some trials contribute to more than one task.

| Training collection | Test collection | Stimulus | Choice | Trial outcome |
| --- | --- | ---: | ---: | ---: |
| Steinmetz, 39 sessions | IBL, 133 sessions | 50.28% | 50.04% | 52.70% |
| IBL, 133 sessions | Steinmetz, 39 sessions | 51.35% | 48.93% | 50.00% |

These are balanced accuracies for raw-feature LDA. Chance performance is 50%. Several separate experiments normalize features using the entire unlabeled target session. Those results describe adaptation to an available recording. They cannot establish performance from the first trial of a new session.

[Collection transfer](results/mouse_stage/multisession/scientific_validation/dataset_transfer.csv) · [Laboratories](results/mouse_stage/multisession/scientific_validation/lab_transfer.csv) · [Time splits](results/mouse_stage/multisession/scientific_validation/temporal_transfer.csv) · [Block estimates](results/mouse_stage/multisession/ms_performance_e22.csv)

## Trial outcome in the IBL aging cohort

![Mean balanced accuracy and 95% intervals for neural LDA, neural MLP and behavioral LDA on the aging cohort.](assets/outcomes.png)

On 19 held-out mice, the MLP exceeded neural LDA by 4.01 percentage points on average (paired 95% interval 1.46 to 7.09). The behavioral model had higher balanced accuracy than either neural model. The neural window followed feedback. All clusters entered this evaluation, sorting differed across data sources and the MLP reached its epoch limit with convergence warnings.

A separate analysis used matched trials from 38 sessions in the same cohort. At 200 ms after stimulus onset, on trials still awaiting feedback, the mean area under the receiver operating characteristic curve (AUC) was 0.7444 with behavior and 0.7267 after adding spikes. The paired change was −0.0177 (95% interval −0.0285 to −0.0075). For recognition after feedback, the paired change was +0.00011 (−0.00002 to +0.00024).

[Cohort results](results/mouse_stage/multisession/independent_holdout/metrics_summary.csv) · [Paired MLP and LDA estimates](results/mouse_stage/multisession/independent_holdout/paired_summary.csv) · [Before and after feedback](results/mouse_stage/multisession/scientific_validation/feedback_windows/summary.csv)

## Choice prediction and controls

| Analysis | Observation | Scope |
| --- | --- | --- |
| [Time bins and convolution](results/mouse_stage/multisession/temporal_choice/summary.json) | A convolutional network reached 50.11% balanced accuracy and LDA on matching bins reached 49.96%. The paired difference was +0.15 percentage points (95% interval −0.46 to +0.81). | 62 held-out mice, 9,049 trials selected retrospectively using movement timing |
| [Hemisphere coverage](pilots/ibl-hemisphere/output/summary.csv) | Splitting regions by hemisphere changed balanced accuracy by +0.13 percentage points (95% interval −1.49 to +1.45). | Only 5 of 62 mice met the [bilateral coverage check](results/mouse_stage/multisession/temporal_choice/coverage62.csv). |
| [Clipping extreme counts](results/mouse_stage/multisession/animal_evaluation/clipping_replication/summary.csv) | Limiting counts to the training range reduced mean log loss from 0.6851 to 0.6601. The loss fell in 25 of 36 mice. | 5,403 test trials in later blocks of the same recordings |
| [Individual clusters](pilots/ibl-within-session-choice/results/summary.json) | With signed contrast, adding clusters lowered loss by 0.00636, short of the prespecified 0.010 improvement. With categorical contrast the decrease was 0.00111. | 6 mice, 1,515 held-out trials |
| [State-space models](pilots/ibl-learned-ssm/real/summary.json) | Mean choice log loss was 0.42157 for static means, 0.43190 for the learned state model and 0.44274 for behavior alone. | 8 mice, 3,983 trials |
| [Error warnings within sessions](results/mouse_stage/multisession/scientific_validation/early_warning_within/summary.csv) | At 38 false alarms, the wheel model detected 131 of 265 errors. Adding regional signals detected 129 and individual units detected 125. | 8 sessions, later test trials, retrospectively matched false alarms |

The [research report](NeuroMouse_Report.md) covers the ten-mouse test at 200 ms, contrast-specific models on 37 sessions, matched early warnings, forecasting spike counts and comparing static and recurrent models.

## Software feedback and biological checks

A [software timing run](results/mouse_stage/stage6/stage6_loop_summary.json) reported 51.43% balanced accuracy on 19,387 replay cycles, compared with 98.14% over 600 synthetic cycles. These figures characterize separate inputs. The measured processing time excludes the complete acquisition and stimulation path.

The [CA1 simulation](results/mouse_stage/multisession/scientific_validation/ca1_control/summary.csv) paired 26 IBL recordings from 23 mice with 18 CA1 recordings from three other mice. Relative to proportional-integral control, the combined system reduced simulated error by 7.43% and 8.29% in two nominal blocks. Comparisons against fixed and rolling controls attributed most of this reduction to the corrected controller. The adaptive forecast showed no consistent advantage over a rolling mean.

[Recorded responses](results/mouse_stage/multisession/scientific_validation/hippocampal_response/) · [Calibration](results/mouse_stage/multisession/scientific_validation/hippocampal_calibration/) · [Simulation across sessions](results/mouse_stage/multisession/scientific_validation/predictor_replay/) · [All result files](SNAPSHOT.csv)
