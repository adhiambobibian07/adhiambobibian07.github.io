---
title: "Lab: Synthetic Speech Data Engine for Deepfake Detection"
description: A group project that onboarded three voice-cloning models, generated labelled synthetic speech and tested a baseline deepfake detector on an unseen generator.
categories: [Lab Challenges]
tags: [deepfake-detection, digital-forensics, machine-learning, audio]
lab_tools: "Google Colab · F5-TTS · XTTS-v2 · StyleTTS2 · VCTK · scikit-learn"
comments: false
---

*Course: Special Topics in Digital Forensics, School of Computing and Engineering Sciences, Strathmore University. Group project of three students.*

## Problem statement

Audio deepfakes are increasingly convincing, and detectors trained on a few generators often learn artefacts specific to those generators instead of general traits of synthetic speech. New open-source voice-cloning tools also appear constantly, and setting each one up by hand is slow.

The project asked two questions:

1. How much of the **onboarding** of heterogeneous voice-cloning repositories can be automated?
2. Does speech generated this way help a baseline detector **generalise to a generator it has never seen**?

## Approach

- **Genuine data:** 50 recordings from the VCTK corpus (10 speakers, 5 recordings each), also used as reference voices for cloning.
- **Generators:** F5-TTS (flow matching), XTTS-v2 (GPT-based autoregressive) and StyleTTS2 (style diffusion), chosen for architectural variety.
- **Onboarding pipeline:** a model registry with model-specific inference adapters. A model counted as onboarded only after it produced an audio file that passed quality control, not merely after installation.
- **Generation and metadata:** 34 recordings per model (102 in total), each stored with speaker, generator, architecture, reference audio, text, sample rate and duration for provenance.
- **Quality control:** automated checks for unreadable files, duration outliers, silence or low energy, clipping and NaN or infinite values. All 102 synthetic files passed.
- **Detector:** all audio resampled to 16 kHz and cut to four-second clips, 56 acoustic features (MFCC, log-Mel, pitch, energy, spectral measures), and a Random Forest (300 trees, depth 12, balanced class weights). The original sample rate was excluded so the model could not use it as a shortcut.
- **Evaluation:** trained on genuine speech plus F5-TTS and XTTS-v2, and tested on held-out speakers with **StyleTTS2 completely excluded** from training (24 test clips, 9 of them StyleTTS2).

## Tools used

Google Colab and Google Drive, F5-TTS, XTTS-v2, StyleTTS2, the VCTK corpus, Python, scikit-learn.

## Results

| Measure | Result |
|---|---|
| Models onboarded | 3 of 3, but none fully hands-off |
| Final dataset | 152 recordings (50 genuine, 102 synthetic) |
| Accuracy on unseen StyleTTS2 test | 79.17% |
| Synthetic precision / recall / F1 | 100% / 44.44% / 61.54% |
| Confusion matrix | 15 genuine correct, 0 false alarms, 4 of 9 StyleTTS2 clips caught, 5 missed |

Adding XTTS-v2 to the training data gave identical results to training on F5-TTS alone, so more generators did not improve detection of the unseen one in this experiment.

## Screenshots

**Unseen-generator test results**
![Classification report and confusion matrix]({{ '/assets/img/labs/deepfake/confusion-matrix.png' | relative_url }})

**Top 15 features used by the detector**
![Feature importance chart]({{ '/assets/img/labs/deepfake/feature-importance.png' | relative_url }})

## Key lessons

- **Automation still needs a human.** Each model failed differently: F5-TTS needed a custom inference wrapper, XTTS-v2 had library version conflicts, and StyleTTS2 had a checkpoint stored as a Git-LFS pointer and a PyTorch compatibility issue. A human-in-the-loop design is more realistic than claiming full autonomy.
- **More data is not the same as more diversity.** The detector avoided false accusations but missed more than half of the unseen generator's clips.
- **Remove shortcuts.** Dropping the original sample rate stopped the model from identifying generators by a trivial signal.
- **Be honest about limits.** The test set was small (24 clips), so the results indicate a trend and not a broad conclusion.
- **Ethics and licensing belong in the pipeline.** Voice cloning raises consent, impersonation, provenance and dual-use concerns, and model code, checkpoints and datasets can each carry different licences.
