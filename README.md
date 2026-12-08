# NeuroMouse

**Mouse electrophysiology, neural decoding, and evaluation across recordings and cohorts.**

Author — Nikita Kuksa. NeuroMouse is an academic research project exploring what neural recordings can reveal about sensory stimuli, choices, and trial outcomes. This page summarizes the project for scientific discussion.

A longer report and supporting materials are available on request.

## Research question

How well can a decoder identify stimuli, choices, and trial outcomes from mouse spike activity, and how does performance change across sessions, animals, data collections, and cohorts?

The project covers EEG and local field potential processing, single-unit and population analysis, linear discriminant analysis (LDA), multilayer perceptrons (MLPs), and replay of recorded activity through a software feedback loop. The main recording sources are Steinmetz and the International Brain Laboratory (IBL).

## Selected findings

| Evaluation | Observed result | Scope |
| --- | --- | --- |
| Single-session stimulus decoding | LDA accuracy 65.31%, balanced accuracy 62.16% | 147 training trials and 49 test trials from one recording |
| Transfer from Steinmetz to IBL | Stimulus balanced accuracy 50.28% with raw-feature LDA | Train on 39 source sessions, test on 133 target sessions |
| New aging cohort | MLP feedback balanced accuracy 54.04%, 95% CI 51.48–57.05% | Mean across 19 mice |
| Behavioral comparison in the aging cohort | Behavior-only LDA feedback balanced accuracy 64.91% | Same cohort; neural features use a post-feedback window |
| Session threshold calibration | Mice above a 10% false-alarm rate decreased from 23/59 to 11/59 | Later trials after an initial calibration period; recall also decreased |

## Scientific scope

The computational pipeline has been evaluated using public recordings. Own-hardware acquisition and physical feedback to an animal remain future stages. Population correlations describe co-variation in activity. An independent contribution of neural features beyond behavior requires appropriate behavioral controls.

Evaluation protocols matter. Some experiments use full-session normalization of unlabeled target data. Those results describe adaptation to an available batch. The aging cohort contains new mice within the IBL infrastructure. Software feedback results concern simulation and replay with a virtual controlled object.

The next research directions include testing new recordings, improving transfer and calibration, and collaborating on a suitable experimental protocol.
