# NeuroMouse research report

Nikita Kuksa, December 22, 2026

[Extended report in Word](NeuroMouse_Report.docx) · [Overview](README.md) · [Results by experiment](RESULTS.md) · [Data index](DATA.md)

## What can spikes tell us about choice?

A mouse's neural activity carries information about its upcoming wheel turn. The practical question is whether neural recordings improve a prediction that already uses the stimulus and movement history. In a separate cohort of ten International Brain Laboratory (IBL) mice, the answer depended on when we looked and what we compared.

**Movement-aligned decoding.** The analysis used 5,333 eligible trials from ten sessions, one per mouse. In the 2,138 late test trials, logistic regression on spikes in the 100 ms immediately before the first recorded movement reached 66.42% mean balanced accuracy. Nine mice scored above 50%. Locating this window requires knowing when movement begins. Motor preparation could already be present.

**Fixed-time prediction.** At 200 ms after the stimulus, the behavioral model used contrast, up to five previous choices and four 50 ms wheel increments. The joint model also used spikes from the first 200 ms. Both models saw the same trials. All recorded responses came after the deadline, although the wheel had already started moving on some trials.

The within-session analysis fit models on the first 40% of eligible trials, tuned regularization on the next 20%, refit on the first 60% and tested on the last 40%. It used individual clusters. Transfer used regional features to avoid assuming that a cluster number identifies the same neuron in different mice.

| Test | Behavioral log loss | Joint log loss | Joint minus behavioral, paired 95% interval | Mice with lower joint loss |
| --- | ---: | ---: | --- | ---: |
| Within session | 0.31724 | 0.44979 | +0.13255 (+0.05225 to +0.21771) | 2/10 |
| Held-out mouse | 0.47037 | 0.55735 | +0.08698 (+0.02776 to +0.15100) | 3/10 |

Log loss penalizes confident errors. Lower values indicate better probability estimates. Each mouse has equal weight. These differences apply to the tested models and input windows.

[Selection](pilots/ibl-choice-controls-new-cohort/selection.csv) · [Movement-aligned metrics](pilots/ibl-choice-controls-new-cohort/summary.csv) · [Fixed-time losses](output/ibl_movement_audit/results/decoder.csv) · [Per-mouse comparisons](output/ibl_movement_audit/results/decoder_by_mouse.csv)

### First movement and confidence

Restricting the saved predictions to 790 trials with first movement after 200 ms left the direction of both differences unchanged. This retrospective subset depends on a future event. The primary analysis includes all 2,138 test trials.

A follow-up averaged the behavioral and joint probabilities equally. This reduced within-session loss from 0.44979 to 0.32711 and transfer loss from 0.55735 to 0.49830. Against behavior alone, the differences were +0.00988 (95% interval −0.02336 to +0.04227) and +0.02793 (+0.0067 to +0.0516). The adjustment came after examining this cohort. Independent evaluation remains open.

[Timing audit](output/ibl_movement_audit/results/) · [Probability adjustment](output/ibl_movement_audit/adjusted/scores.csv) · [Per-mouse results](output/ibl_movement_audit/adjusted/by_mouse.csv)

### Does contrast change the value of spikes?

The first attempt to test contrast effects on new mice yielded no eligible sessions. Eight of 16 mice lacked accessible trial tables and eight lacked the required contrast conditions. A separate analysis used **37 new sessions from previously studied mice**. It retained 9,013 test trials, including 1,161 at zero contrast. The baseline included behavior and indicators of recording coverage. The other models added mean spike counts per cluster in six anatomical groups, using either shared weights or separate weights for zero and nonzero contrast.

| Evaluation | Baseline | Shared weights | Contrast-specific weights | Difference from baseline, 95% interval |
| --- | ---: | ---: | ---: | --- |
| Within session | 0.32443 | 0.32834 | 0.33220 | +0.00777 (+0.00049 to +0.01525) |
| Held-out mouse | 0.33721 | 0.33940 | 0.33939 | +0.00218 (+0.00063 to +0.00403) |

The table reports log loss. Differences subtract baseline loss from contrast-specific loss. The source table reports gain in the opposite direction. Contrast-specific weights showed no clear advantage over shared weights. In exploratory principal component analysis (PCA), adding a penalty for confident errors reduced the number of wrong predictions at confidence of at least 99% from 76 to 63 for the contrast-specific PCA model. Its overall loss remained higher than the behavioral baseline.

[First cohort audit](results/mouse_stage/multisession/scientific_validation/context_weights/attempt_audit.json) · [Regional comparison](results/mouse_stage/multisession/scientific_validation/context_weights_sessions/summary.csv) · [PCA results](results/mouse_stage/multisession/scientific_validation/context_weights_pca/summary.csv) · [Paired PCA estimates](results/mouse_stage/multisession/scientific_validation/context_weights_pca/paired.csv)

## Detecting errors before feedback

An alarm counts as a hit on an error trial and as a false alarm on a correct trial. **Recall** divides hits by errors. **False-alarm rate** divides false alarms by correct trials. **Precision** divides hits by all alarms. A mean of mouse-level rates can differ from the rate calculated after pooling trials.

### External evaluation and calibration

The Angelaki evaluation included 95,834 eligible trials in 189 sessions from 60 mice. At the original thresholds, adding spikes to behavior and wheel movement raised mean recall from 20.41% to 22.57% and mean false-alarm rate from 4.01% to 4.88%. Pooled precision fell from 55.04% to 53.66%. The models incurred different false-alarm costs.

A separate analysis used models retrained within the cohort with mice held out. It allowed the threshold to rise using known outcomes from the first 100 trials of each session. The paired evaluation covered 80,009 subsequent trials in 184 sessions from 59 mice.

| Measure | Original threshold | Calibrated threshold |
| --- | ---: | ---: |
| Mice above 10% false-alarm rate | 23/59 | 11/59 |
| Mean false-alarm rate | 10.01% | 7.40% |
| Mean error recall | 32.07% | 27.25% |
| False alarms among 64,891 correct trials | 5,933 | 4,481 |
| Detected errors among 15,118 errors | 5,219 | 4,594 |

Calibration prevented 1,452 false alarms and missed 625 additional errors. A new cohort would be needed to validate the rule independently.

[External thresholds](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/external/summary.csv) · [Retrained models](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/retrained/summary.csv) · [Calibration](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/session_calibration_v1/summary.csv) · [Paired intervals](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/session_calibration_v1/paired.csv)

### Comparing models at the same number of false alarms

Eight of 12 selected mice had accessible trial tables. At 200 ms, the two models evaluated the same 955 errors and 2,613 correct trials. Matching the number of false alarms per mouse required labeled test outcomes. This comparison measures retrospective performance. The frozen thresholds below show what rules selected before evaluation achieved.

| Rule | Inputs | Errors detected | False alarms | Pooled recall |
| --- | --- | ---: | ---: | ---: |
| Frozen | Behavior and wheel | 313 | 52 | 32.77% |
| Frozen | Behavior, wheel and spikes | 315 | 47 | 32.98% |
| Matched | Behavior and wheel | 417 | 128 | 43.66% |
| Matched | Behavior, wheel and spikes | 416 | 128 | 43.56% |

At matched counts, the mean per-mouse change in recall was −1.77 percentage points (95% interval −7.92 to +2.29). At frozen thresholds, the median time from an alarm to the recorded response on detected errors was about 56 ms for each model. Recording timestamps cannot establish how much time remains after online processing or when wheel movement first began.

[Coverage](results/mouse_stage/multisession/scientific_validation/early_warning_matched/coverage.csv) · [Operating points](results/mouse_stage/multisession/scientific_validation/early_warning_matched/summary.csv) · [Paired uncertainty](results/mouse_stage/multisession/scientific_validation/early_warning_matched/paired.json) · [Separate within-session analysis](results/mouse_stage/multisession/scientific_validation/early_warning_within/summary.csv)

## Predicting future spikes

For 80 mice in 142 sessions, the analysis predicted each cluster's spike count from 200 to 250 ms after stimulus onset. It retained responses and feedback in that target interval. The 38,606 test trials contributed 16,720,146 trial and cluster pairs. The calculation averaged Poisson log loss within sessions, then across sessions per mouse, then equally across mice.

| Model | Inputs | Mean loss in nats per pair |
| --- | --- | ---: |
| M | Training mean | 0.92317 |
| A | Average of the last 50 ms count and training mean | 0.86065 |
| B | Contrast, previous choices and wheel increments | 0.91571 |
| H | Four recent 50 ms spike counts from the same cluster | 0.83639 |
| C | Behavioral inputs and recent counts | 0.83985 |
| D | Model C with separate count effects at zero contrast | 0.84011 |

Model C improved on A by 0.02079 nats and on B by 0.07585. The history-only control H had the lowest mean loss. The primary comparison measured the gain of D over C. It was −0.000259 nats (paired 95% interval −0.000422 to −0.000135), below the prespecified 0.0005 threshold. This result concerns spike counts. Choice prediction has a different target and requires its own test.

[Model scores](results/mouse_stage/multisession/scientific_validation/spike_forecast/summary.csv) · [Paired effects](results/mouse_stage/multisession/scientific_validation/spike_forecast/effects.csv) · [Evaluation settings](results/mouse_stage/multisession/scientific_validation/spike_forecast/evaluation.json) · [Sensitivity to individual mice](results/mouse_stage/multisession/scientific_validation/spike_forecast/leave_one_out.csv)

## What changes when a model tracks neural state?

A model using eight 25 ms bins was compared with a state model on 59 mice with both endpoints. Inputs ended before 200 ms. Spikes from 200 to 300 ms served only as targets. The choice decoder transferred from eight training mice. Predicting individual held-out units required fitting output regressions on the early 70% of eligible trials in each external session.

| Endpoint | Static 25 ms bins | State model | Paired difference, 95% interval |
| --- | ---: | ---: | --- |
| Spike count mean squared error | 1.16146 | 1.13694 | −0.02452 (−0.03214 to −0.01695) |
| Choice log loss | 0.48053 | 0.47795 | −0.00258 (−0.00496 to −0.00045) |
| Choice balanced accuracy | 76.59% | 76.31% | −0.28 percentage points (−0.51 to −0.06) |

The two loss measures improved while accuracy at a fixed threshold declined. A simpler control using two 100 ms averages and a projection of the last bin achieved comparable losses. The comparison leaves the specific contribution of recurrence unresolved. The same mice had appeared in earlier analyses.

[Original comparison](results/mouse_stage/multisession/scientific_validation/prefix_state/paired.csv) · [Matched time resolution and controls](results/mouse_stage/multisession/scientific_validation/prefix_state_25ms/paired.csv) · [Stability across seeds](results/mouse_stage/multisession/scientific_validation/dynamic_stability/paired.csv)

## Feedback in software

![Error decreased in 39 of 43 recorded sessions driving a virtual system. Four sessions showed an increase.](assets/replay.png)

Closing the virtual loop reduced error by 41.82% on average across 43 sessions, with individual changes ranging from a 132.08% increase to an 83.55% decrease. A separate study compared a corrected predictor with a proportional-integral controller across 40 mice in the same 43 sessions. Mean absolute error fell by 7.2% under nominal conditions and by 10.0% across five altered conditions. These comparisons use different baselines.

Published hippocampal recordings from [DANDI 000568](results/mouse_stage/multisession/scientific_validation/hippocampal_response/run.json) provide a separate check on biological assumptions. In two of three mice, local firing increased during a pulse in both sessions. The wider population often showed a decrease over two seconds. A brief local response cannot justify a single constant effect across time and regions. The virtual controller has yet to be tested against a live animal's response to its commands.

[Session errors](results/mouse_stage/stage8/stage8_downlink_replay_per_session.csv) · [Controller comparisons](results/mouse_stage/multisession/scientific_validation/predictor_replay/paired.csv) · [Hippocampal recordings](results/mouse_stage/multisession/scientific_validation/hippocampal_response/) · [CA1 simulation](results/mouse_stage/multisession/scientific_validation/ca1_control/summary.csv)

## Research software

The desktop workspace provides an experiment catalog, adjustable protocols, run logs, saved results, a visual experiment builder and synchronized playback of recorded activity. The 3D anatomical view uses Allen atlas coordinates. Its regional edges summarize undirected activity correlations across trials. They cannot establish synaptic connections or causal direction. A separate model view presents the computational network.

The December 18 software report recorded 222 automated tests and full runs for 14 of 25 pilot configurations. The other configurations received partial checks. Those checks describe software operation. The scientific comparisons above come from the saved research outputs.

[Regional networks](results/mouse_stage/biological_network/) · [Additional experiments](RESULTS.md) · [Snapshot coverage](DATA.md)
