<p align="center">
  <img src="assets/neuromouse-logo.png" alt="NeuroMouse logo" width="150">
</p>

# NeuroMouse

**Mouse electrophysiology, neural decoding, and evaluation across recordings and cohorts.**

Author — Nikita Kuksa. NeuroMouse is an academic research project exploring what neural recordings can reveal about sensory stimuli, choices, and trial outcomes. This repository collects reports, figures, and selected results for presentations and scientific discussion.

[Full report](NeuroMouse_Report.md) · [Word report](NeuroMouse_Report.docx) · [Short project brief](outreach/NeuroMouse_краткое_описание_проекта.pdf) · [Selected results](RESULTS.md)

The full project report is available in English in both Markdown and Word formats. Supporting research notes are primarily in Russian. Numerical results are available as CSV files. Original plots and screenshots retain their original labels.

## Research question

How well can a decoder identify stimuli, choices, and trial outcomes from mouse spike activity, and how does performance change across sessions, animals, data collections, and cohorts?

The project covers EEG and local field potential processing, single-unit and population analysis, linear discriminant analysis (LDA), multilayer perceptrons (MLPs), and replay of recorded activity through a software feedback loop. The main recording sources are Steinmetz and the International Brain Laboratory (IBL).

## Explore the project

| Material | Contents |
| --- | --- |
| [Full report](NeuroMouse_Report.md) | Research objectives, methods, project stages, figures, and limitations |
| [Selected results](RESULTS.md) | Model comparisons, external evaluation, and behavioral controls |
| [Scientific validation](docs/scientific_validation.md) | Transfer between collections and laboratories, and temporal checks |
| [New aging cohort](docs/independent_holdout.md) | Evaluation on 19 mice with uncertainty estimates |
| [Behavior, wheel movement, and spikes](docs/wheel_cohort_training.md) | New-cohort evaluation and session threshold calibration |
| [Result files](results/mouse_stage/) | Selected CSV tables, summary files, and figures |

## Application interface

The desktop interface provides an overview of experiments and results, model diagrams, and trial-level predictions. These screenshots were captured on November 16, 2026, for Section 10.2 of the report.

![LDA architecture](report_assets/gui-lda-architecture.jpg)

The displayed LDA decoder maps 778 spike-count features from a 0.4-second window to a linear score and class probabilities for left and right stimuli.

![LDA learning curve](report_assets/gui-lda-learning.jpg)

The horizontal axis is the number of training trials. The blue line shows training performance and the green line shows performance on the same held-out trials at each point. The dashed line marks 50% balanced accuracy.

![MLP architecture](report_assets/gui-mlp-architecture.jpg)

The demonstration configuration uses 60 input features and hidden layers of 256 and 64 units. This screenshot precedes training, so its learning-curve panel is empty.

## Selected findings

| Evaluation | Observed result | Scope |
| --- | --- | --- |
| Single-session stimulus decoding | LDA accuracy 65.31%, balanced accuracy 62.16% | 147 training trials and 49 test trials from one recording |
| Transfer from Steinmetz to IBL | Stimulus balanced accuracy 50.28% with raw-feature LDA | Train on 39 source sessions, test on 133 target sessions |
| New aging cohort | MLP feedback balanced accuracy 54.04%, 95% CI 51.48–57.05% | Mean across 19 mice |
| Behavioral comparison in the aging cohort | Behavior-only LDA feedback balanced accuracy 64.91% | Same cohort; neural features use a post-feedback window |
| Session threshold calibration | Mice above a 10% false-alarm rate decreased from 23/59 to 11/59 | Later trials after an initial calibration period; recall also decreased |

[Single-session metrics](results/mouse_stage/mouse_decoder_metrics.csv) · [Collection transfer](results/mouse_stage/multisession/scientific_validation/dataset_transfer.csv) · [Aging cohort metrics](results/mouse_stage/multisession/independent_holdout/metrics_summary.csv) · [Calibration results](results/mouse_stage/multisession/scientific_validation/wheel_feedback/angelaki_evaluation/session_calibration_v1/summary.csv)

## Scientific scope

The computational pipeline has been evaluated using public recordings. Own-hardware acquisition and physical feedback to an animal remain future stages. Population correlations describe co-variation in activity. An independent contribution of neural features beyond behavior requires appropriate behavioral controls.

Evaluation protocols matter. Some experiments use full-session normalization of unlabeled target data. Those results describe adaptation to an available batch. The aging cohort contains new mice within the IBL infrastructure. Software feedback results concern simulation and replay with a virtual controlled object.

The next research directions include testing new recordings, improving transfer and calibration, and collaborating on a suitable experimental protocol.

## Repository contents and updates

This selection was prepared on November 22, 2026, from the current local NeuroMouse workspace, including locally available materials that have not yet been committed in the development repository. The main report and individual research notes have different revision dates. Later experiments should be read alongside their corresponding notes.

Application source code, trained weights, raw recordings, environments, and caches belong to the development workspace. This repository contains reports and selected outputs. Commands and implementation references in copied technical reports refer to the full project.

**Updates are manual and require an explicit instruction from the author.** No scheduled synchronization or automatic result uploads are configured. [SNAPSHOT.csv](SNAPSHOT.csv) records the selected source files and their SHA-256 hashes.
