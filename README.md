<img align="right" src="assets/neuromouse-logo.png" width="82" alt="NeuroMouse logo">

# NeuroMouse

**Mouse electrophysiology, neural decoding, and evaluation across recordings and cohorts**

Nikita Kuksa, December 22, 2026

[Research report](NeuroMouse_Report.md) · [Download the extended Word report](https://raw.githubusercontent.com/LoshaDo4ka/NeuroMouse-Presentation/main/NeuroMouse_Report.docx) · [Results by experiment](RESULTS.md) · [Data index](DATA.md) · [File inventory](SNAPSHOT.csv)

## Research question

How much do neural recordings tell us about a mouse's choice once we know the visual stimulus, recent behavior and wheel movement?

In a test of **10 mice and 2,138 trials**, a decoder using spikes alone reached **66.42% balanced accuracy** in the 100 ms before the first recorded wheel movement. At a fixed deadline of 200 ms after the stimulus, adding spikes to the behavioral model made its probability estimates worse, both within sessions and on held-out mice. These tests answer different questions. Only the first uses the eventual movement time to locate the input window.

![Adding spikes increased mean choice log loss by 0.1326 within sessions and 0.0870 on held-out mice.](assets/choice.png)

[Movement-aligned control](pilots/ibl-choice-controls-new-cohort/summary.csv) · [Fixed-time comparisons](output/ibl_movement_audit/results/decoder.csv) · [Individual mice](output/ibl_movement_audit/results/decoder_by_mouse.csv)

## Selected findings

| Test | Observed result | Evaluation |
| --- | --- | --- |
| [Stimulus side](results/mouse_stage/mouse_decoder_metrics.csv) | Linear discriminant analysis (LDA) reached 65.31% accuracy and 62.16% balanced accuracy. | 147 training trials and 49 test trials in one session |
| [Transfer between datasets](results/mouse_stage/multisession/scientific_validation/dataset_transfer.csv) | Stimulus balanced accuracy was 50.28% from Steinmetz to IBL and 51.35% in reverse. | 39 Steinmetz and 133 International Brain Laboratory (IBL) sessions, raw features |
| [Trial outcome](results/mouse_stage/multisession/independent_holdout/metrics_summary.csv) | The neural network reached 54.04% balanced accuracy (95% CI 51.48% to 57.05%). Behavioral LDA reached 64.91%. | 19 mice in an IBL aging cohort, neural activity measured after feedback |
| [Early error warning](results/mouse_stage/multisession/scientific_validation/early_warning_matched/summary.csv) | At 128 false alarms each, behavior and wheel movement detected 417 of 955 errors. Adding spikes detected 416. | 8 mice, retrospective comparison at equal false-alarm counts |
| [Session calibration](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/session_calibration_v1/summary.csv) | The number of mice above a 10% false-alarm rate fell from 23 to 11. Mean recall fell from 32.07% to 27.25%. | 59 mice, later trials after 100 calibration trials per session |
| [Spike counts](results/mouse_stage/multisession/scientific_validation/spike_forecast/effects.csv) | Recent spike counts improved the next 50 ms forecast over behavior alone. Allowing separate weights at zero contrast slightly worsened the forecast. | 80 mice, 142 sessions, 38,606 test trials |
| [Software feedback](results/mouse_stage/stage8/stage8_downlink_replay_per_session.csv) | Closing the loop reduced error in 39 sessions and increased it in 4. | 43 recorded sessions driving a virtual system |

## Scientific scope

NeuroMouse analyzes public recordings and replays neural activity through software. The project also covers signal processing, spike sorting benchmarks, regional activity and model calibration. Physical feedback to an animal and end-to-end hardware latency remain untested. The studies reuse some recordings, so their sample sizes cannot be added together.

The [data index](DATA.md) links to aggregate results, per-mouse and per-session tables, cohort definitions and validation records. This presentation excludes raw recordings, trained models, application code and private workspace files.
