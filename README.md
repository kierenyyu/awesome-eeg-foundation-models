# Awesome EEG Foundation Models

A curated guide to pretrained models for scalp electroencephalography (EEG). Start with the models to see what each encoder learns to predict, or use the benchmarks to see how researchers test transfer across people, datasets, and tasks.

## Contents

- [Scope](#scope)
- [Models by pretraining paradigm](#models-by-pretraining-paradigm)
  - [Signal reconstruction](#signal-reconstruction)
  - [Discrete code prediction](#discrete-code-prediction)
  - [Latent and autoregressive prediction](#latent-and-autoregressive-prediction)
  - [Contrastive and task-guided learning](#contrastive-and-task-guided-learning)
  - [Diffusion and flow matching](#diffusion-and-flow-matching)
  - [Cross-modal alignment and distillation](#cross-modal-alignment-and-distillation)
- [Datasets and corpora](#datasets-and-corpora)
- [Evaluation benchmarks](#evaluation-benchmarks)
- [Surveys and reviews](#surveys-and-reviews)
- [Software and tools](#software-and-tools)
- [Add a resource](#add-a-resource)

## Scope

The model list covers methods that pretrain on scalp EEG and evaluate the learned representation or pretrained model on downstream EEG data. It includes general-purpose models, specialized models for settings such as sleep or clinical EEG, and multimodal models with a scalp EEG evaluation. For models with several training stages, we group each model by the objective used to train the component that transfers downstream and describe other stages in the entry.

The supporting sections cover data used for pretraining or evaluation, benchmarks that compare models under a shared protocol, reviews that synthesize the literature, and software used to prepare EEG or run experiments. Each entry links to an original paper, an official release, or maintainer documentation.

## Models by pretraining paradigm

### Signal reconstruction

- **CBraMod** (ICLR 2025) reconstructs masked EEG patches. Its criss-cross attention models relationships across electrodes and across time separately. [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbbd6d915cb90be21c1254a82d45cedd-Abstract-Conference.html) · [Code](https://github.com/wjq-learning/CBraMod)

### Discrete code prediction

- **LaBraM** (ICLR 2024) predicts a discrete code for each masked EEG patch. A separate tokenizer first learns these codes by reconstructing spectral information. The authors fine-tune the pretrained encoder for tasks including abnormal EEG detection and event classification. [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/47393e8594c82ce8fd83adc672cf9872-Abstract-Conference.html) · [Code](https://github.com/935963004/LaBraM)

### Latent and autoregressive prediction

- **EEGPT** (NeurIPS 2024) predicts representations of masked patches and also reconstructs EEG signals. The paper evaluates the pretrained encoder with linear probes on downstream tasks. [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html) · [Code](https://github.com/BINE022/EEGPT)

### Contrastive and task-guided learning

- **BENDR** (Frontiers in Human Neuroscience, 2021) learns to pick the correct latent EEG representation for a masked time step from a set of candidates. The study examines transfer across five downstream datasets. [Paper](https://doi.org/10.3389/fnhum.2021.653659) · [Code](https://github.com/SPOClab-ca/BENDR)

### Diffusion and flow matching

- **ZUNA** (arXiv preprint, 2026) uses a diffusion autoencoder and electrode coordinates to reconstruct missing scalp channels. The authors evaluate channel recovery across electrode layouts. [Preprint](https://arxiv.org/abs/2602.18478)

### Cross-modal alignment and distillation

- **ELM-MIL** (ICML 2025) aligns short EEG segments with text from the corresponding clinical report. Multiple-instance learning lets a finding described in the report match the relevant part of a recording. [Paper](https://proceedings.mlr.press/v267/gijsen25a.html)

## Datasets and corpora

- **EEG Motor Movement/Imagery Dataset** (PhysioNet, v1.0.0) provides open access to 64-channel scalp EEG during executed and imagined movements. Use the run descriptions together with the event codes to select motor imagery trials. [Data and event codes](https://physionet.org/content/eegmmidb/1.0.0/)

## Evaluation benchmarks

- **EEG-FM-Bench** (ICML 2026) evaluates pretrained EEG models across 14 datasets spanning 10 EEG paradigms. Its shared pipeline supports comparisons of downstream adaptation strategies and classifier choices. [Paper](https://proceedings.mlr.press/v306/xiong26f.html) · [Code](https://github.com/xw1216/EEG-FM-Bench)

## Surveys and reviews

- **Self-supervised Learning for Electroencephalogram** (Weng et al., ACM Computing Surveys, 2025) reviews EEG pretraining tasks and how researchers transfer learned features to downstream applications. [Paper](https://doi.org/10.1145/3736574) · [Open manuscript](https://arxiv.org/abs/2401.05446)

## Software and tools

- **Braindecode** (v2.1.0) provides PyTorch implementations of EEG models and utilities for preparing windowed datasets and training decoders. [Documentation](https://braindecode.org/stable/index.html)

## Add a resource

Open a pull request, choose the closest section above, and copy this Markdown bullet. Use the paper venue and year for publications or the release version for data and software. Include one primary source and add links to code, weights, or data when available.

```markdown
- **Resource name** (venue and year, or release version) One sentence describing what it does and where it was evaluated or how it is used. [Paper or official page](PRIMARY_URL) · [Code](CODE_URL) · [Weights or data](ARTIFACT_URL)
```

For a **model**, name the training target and one downstream use. For a **dataset**, name the recording modality, task, and access conditions. For a **benchmark**, identify the held-out unit (such as a person or a recording) when describing a result. Report pretraining exposure, the downstream split, and access to labeled or unlabeled target data separately. If the source leaves one of those details open, write “not reported.” For a **review** or **tool**, describe the question it covers or the operation it supports.
