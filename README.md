# Awesome EEG Foundation Models

A curated guide to pretrained models for scalp electroencephalography (EEG). Browse 70 model families by pretraining objective and 12 benchmarks by evaluation protocol. Companion guides index EEG recordings, pretraining corpora, and reviews. [Dataset guide](DATASETS.md) · [Survey guide](SURVEYS.md)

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
  - [General EEG benchmarks](#general-eeg-benchmarks)
  - [Clinical and BCI benchmarks](#clinical-and-bci-benchmarks)
  - [Distribution shift and adaptation](#distribution-shift-and-adaptation)
- [Surveys and reviews](#surveys-and-reviews)
- [Software and tools](#software-and-tools)
- [Add a resource](#add-a-resource)

## Scope

The model list centers on methods that pretrain on scalp EEG and evaluate the learned representation or pretrained model on downstream EEG data. It includes general-purpose models, specialized models for settings such as sleep or clinical EEG, and multimodal models with a scalp EEG evaluation. For models with several training stages, we group each model by the objective used to train the component that transfers downstream and describe other stages in the entry.

The supporting sections cover data used for pretraining or evaluation, benchmarks that compare models under a shared protocol, reviews that synthesize the literature, and software used to prepare EEG or run experiments. Each entry links to an original paper, an official release, or maintainer documentation.

## Models by pretraining paradigm

The survey indexes 70 method families. Each row describes the objective of the training stage used for transfer. The list includes methodological precursors, domain-specific models, and Brant-X as an EEG-to-peripheral transfer case. Links lead to the paper and any author-released code or weights we could verify.

### Signal reconstruction

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **MAEEG** (arXiv 2022, precursor) | Waveform reconstruction from masked latent features | [Paper](https://arxiv.org/abs/2211.02625v1) |
| **BrainWave** (arXiv 2024) | Masked spectrogram reconstruction | [Paper](https://arxiv.org/abs/2402.10251) |
| **GMAEEG** (IEEE JBHI 2024) | Waveform reconstruction from the remaining electrodes | [Paper](https://doi.org/10.1109/jbhi.2024.3443651) · [Code](https://github.com/fuzanhaozju/GMAEEG) |
| **CBraMod** (ICLR 2025) | Masked waveform patches across channels and time | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbbd6d915cb90be21c1254a82d45cedd-Abstract-Conference.html) · [Code](https://github.com/wjq-learning/CBraMod) · [Weights](https://huggingface.co/weighting666/CBraMod) |
| **DMAE-EEG** (IEEE TNNLS 2025) | Clean EEG from masked, noise-corrupted input | [Paper](https://doi.org/10.1109/tnnls.2025.3581991) |
| **FEMBA** (EMBC 2025) | Masked waveform patches with a bidirectional Mamba encoder | [Paper](https://doi.org/10.1109/EMBC58623.2025.11252697) · [Code](https://github.com/pulp-bio/BioFoundation/blob/HEAD/models/FEMBA.py) · [Task checkpoints](https://huggingface.co/PulpBio/FEMBA) |
| **LUNA** (NeurIPS 2025) | Waveform reconstruction with learned spatial queries | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/66969a9e6bd7a26dfeccea7227178ca7-Abstract-Conference.html) · [Code](https://github.com/pulp-bio/BioFoundation/blob/HEAD/models/LUNA.py) · [Weights](https://huggingface.co/PulpBio/LUNA) |
| **REVE** (NeurIPS 2025) | Masked waveform blocks conditioned on electrode coordinates | [Paper](https://arxiv.org/abs/2510.21585v1) · [Code](https://github.com/elouayas/reve_eeg) · [Base weights](https://huggingface.co/brain-bzh/reve-base) |
| **CSBrain** (NeurIPS 2025) | Waveform reconstruction at multiple time scales | [Paper](https://arxiv.org/abs/2506.23075v1) · [Code](https://github.com/yuchen2199/CSBrain) · [Weights (pth folder)](https://drive.google.com/drive/folders/1-GsVVewRM0B93H08yts5m53yU2whxYvj) |
| **NeurIPT** (NeurIPS 2025) | Waveform reconstruction from amplitude-masked EEG | [Paper](https://arxiv.org/abs/2510.16548v1) |
| **EEGMamba** (Neural Netw. 2025) | Signal recovery from masked time and channel patches | [Paper](https://doi.org/10.1016/j.neunet.2025.107816) · [Code](https://github.com/wjq-learning/EEGMamba) · [Weights](https://huggingface.co/weighting666/EEGMamba) |
| **MFrFM** (Appl. Soft Comput. 2025) | Masked fractional Fourier features | [Paper](https://doi.org/10.1016/j.asoc.2025.112731) |
| **Brain-OF** (NeurIPS 2026) | Masked time–frequency signal within each modality | [Paper](https://arxiv.org/abs/2602.23410) · [Code](https://github.com/HanningGuo/BrainOF) · [Base weights](https://huggingface.co/han-ning/Brain-OF-Base) |
| **ST-EEGFormer** (ICLR 2026) | Waveform reconstruction from masked patches | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f0f39b7686634fc81ca0112566b2c05f-Abstract-Conference.html) · [Code](https://github.com/LiuyinYang1101/STEEGFormer) · [Base weights](https://github.com/LiuyinYang1101/STEEGFormer/releases/tag/ST-EEGFormer-base) |
| **SpecBraM** (arXiv 2026) | Five-band log power of masked EEG patches | [Paper](https://arxiv.org/abs/2610.07484v1) |
| **Vibe-Spike** (NeurIPS 2026) | Masked time–frequency blocks | [Paper](https://neurips.cc/virtual/2026/loc/atlanta/poster/154655) · [Code](https://github.com/acmlab/Vibe-Spike) |
| **PhyMind** (arXiv 2026) | Waveform recovery through an EEG forward model | [Paper](https://arxiv.org/abs/2611.28856) |
| **MIRepNet** (Knowl.-Based Syst. 2026, motor imagery) | Waveform reconstruction with motor imagery class supervision | [Paper](https://doi.org/10.1016/j.knosys.2026.115966) · [Code](https://github.com/staraink/MIRepNet) · [Weights](https://huggingface.co/starself/MIRepNet) |
| **Uni-NTFM** (ICLR 2026) | Masked time–frequency patches | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b16e55ac49f93d33a4b87747d5121b64-Abstract-Conference.html) · [Code](https://github.com/czs-ict/Uni-NTFM) |
| **EEGMoE** (IEEE TNNLS 2026) | Reconstruction of embedded EEG tokens | [Paper](https://doi.org/10.1109/tnnls.2026.3652277) |

### Discrete code prediction

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **LaBraM** (ICLR 2024) | Masked codes from a tokenizer trained on EEG spectra | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/47393e8594c82ce8fd83adc672cf9872-Abstract-Conference.html) · [Code](https://github.com/935963004/LaBraM) · [Weights](https://github.com/935963004/LaBraM/tree/HEAD/checkpoints) |
| **EEGFormer** (arXiv 2024) | Masked discrete codes for EEG patches | [Paper](https://arxiv.org/abs/2401.10278v1) |
| **BrainOmni** (NeurIPS 2025) | Masked residual-quantizer codes for EEG or MEG | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3aef4a18c2646b9d11d9ab4d9bec72c8-Abstract-Conference.html) · [Code](https://github.com/OpenTSLab/BrainOmni) · [Weights](https://huggingface.co/OpenTSLab/BrainOmni) |
| **PhysioOmni** (arXiv 2025) | Shared and modality-specific codes | [Paper](https://arxiv.org/abs/2504.19596v3) · [Code](https://github.com/935963004/PhysioOmni) · [Weights](https://huggingface.co/Weibang/PhysioOmni) |
| **NeuroRVQ** (NeurIPS 2026) | Residual-quantizer codes at multiple scales | [Paper](https://arxiv.org/abs/2510.13068) · [Code](https://github.com/KonstantinosBarmpas/NeuroRVQ) · [Weights](https://huggingface.co/ntinosbarmpas/NeuroRVQ) |
| **CodeBrain** (ICLR 2026) | Masked time-domain and frequency-domain codes | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/86d1ab582afb247ccaa84bec4a7e24f7-Abstract-Conference.html) · [Code](https://github.com/jingyingma01/CodeBrain) · [Weights](https://huggingface.co/YjMajy/CodeBrain) |
| **Sleep2.0** (npj Digit. Med. 2026, sleep) | Masked spans of clustered sleep units | [Paper](https://doi.org/10.1038/s41746-026-02970-2) · [Code and weights (OSF)](https://osf.io/j2mkh/) |
| **PATCHCODE** (ICML 2026) | Discrete patch codes and continuous latent targets | [Paper](https://proceedings.mlr.press/v306/yu26aa.html) · [Code](https://github.com/kierenyyu/Patchcode) |
| **LaBraM-Scale** (arXiv 2026) | Masked neural codes at different pretraining scales | [Paper](https://arxiv.org/abs/2611.03165) · [Code](https://github.com/AlbertMentat/LaBraM-at-Scale) · [Weights](https://huggingface.co/Pan-Junyu/LaBraM-at-Scale) |
| **MSBraM** (ACM MM 2026) | Vector-quantized codes at multiple scales | [Paper](https://doi.org/10.1145/3767308.3836280) |

### Latent and autoregressive prediction

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **Neuro-GPT** (ISBI 2024, precursor) | Next latent state from preceding EEG chunks | [Paper](https://doi.org/10.1109/ISBI56570.2024.10635453) · [Code](https://github.com/wenhui0206/NeuroGPT) · [Weights](https://huggingface.co/wenhuic/Neuro-GPT) |
| **EEG2Rep** (KDD 2024) | Teacher representations of masked EEG segments | [Paper](https://doi.org/10.1145/3637528.3671600) · [Code](https://github.com/Navidfoumani/EEG2Rep) |
| **EEGPT** (NeurIPS 2024) | Masked latent representations with an auxiliary waveform target | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html) · [Code](https://github.com/BINE022/EEGPT) · [Weight download instructions](https://github.com/BINE022/EEGPT#pretrained-models) |
| **EEGPT-AR** (arXiv 2024) | Next EEG patch from past patches | [Paper](https://arxiv.org/abs/2410.19779v2) |
| **S-JEPA** (Graz BCI 2024) | Latent representations of masked spatial blocks | [Paper](https://doi.org/10.3217/978-3-99161-014-4-003) · [Code](https://github.com/braindecode/braindecode/blob/master/braindecode/models/signal_jepa.py) · [Weights](https://huggingface.co/braindecode/signal-jepa_without-chans) |
| **NeuroLM** (ICLR 2025) | Next neural code conditioned on past EEG codes and text | [Paper](https://arxiv.org/abs/2409.00101v3) · [Code](https://github.com/935963004/NeuroLM) · [Weights](https://huggingface.co/Weibang/NeuroLM) |
| **EEG-DINO** (MICCAI 2025) | Teacher representations across global and local views | [Paper](https://doi.org/10.1007/978-3-032-04927-8_19) · [Code](https://huggingface.co/eegdino/EEG-DINO/tree/main/models) · [Weights](https://huggingface.co/eegdino/EEG-DINO/tree/main/pre-trained-models) |
| **EEG-JEPA** (arXiv 2026) | Teacher representations of masked time–channel blocks | [Paper](https://arxiv.org/abs/2608.00114v1) · [Code](https://github.com/SWF-hao/EEG-JEPA-official) |
| **NSP** (arXiv 2026) | Residualized neural states across separated time–channel regions | [Paper](https://arxiv.org/abs/2609.31167v1) |
| **CaMBRAIN** (arXiv 2026) | Causal state prediction from streaming EEG | [Paper](https://arxiv.org/abs/2605.28792) |
| **KAST-BAR** (ICML 2026) | Autoregressive prediction across channels | [Paper](https://proceedings.mlr.press/v306/wang26js.html) · [Code](https://github.com/KAST-BAR/KAST-BAR) |
| **SPERA** (NeurIPS 2026) | Spectral and spatial latents under a geometry-aware mask | [Paper](https://arxiv.org/abs/2610.10571) · [Code](https://github.com/sees4321/SPERA_EEG) |
| **ECHO** (ICLR 2026) | Target tokens conditioned on query and support EEG | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f9addcbd58a65dc8ce2a3fc7195e9ecc-Abstract-Conference.html) · [Code](https://github.com/wythedee/ECHO) · [Weights](https://huggingface.co/wythedee/ECHO) |
| **NeuroNTP** (NeurIPS 2026, epilepsy) | Next signal token and time to a clinical event | [Paper](https://neurips.cc/virtual/2026/poster/149129) · [Code](https://github.com/ml-jku/NeuroNTP) · [Weights](https://cloud.ml.jku.at/s/Fs3sz2R7oWs6b6C) |

### Contrastive and task-guided learning

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **Seq-CLR** (ML4H 2020, precursor) | Contrastive alignment of augmented single-channel EEG views | [Paper](https://proceedings.mlr.press/v136/mohsenvand20a.html) |
| **BENDR** (Front. Hum. Neurosci. 2021) | Contrastive identification of masked latent EEG spans | [Paper](https://doi.org/10.3389/fnhum.2021.653659) · [Code](https://github.com/SPOClab-ca/BENDR) · [Weights](https://github.com/SPOClab-ca/BENDR/releases/tag/v0.1-alpha) |
| **BIOT** (NeurIPS 2023) | Contrast between original and perturbed biosignal views | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f6b30f3e2dd9cb53bbf2024402d02295-Abstract-Conference.html) · [Code](https://github.com/ycq091044/BIOT) · [Weights](https://github.com/ycq091044/BIOT/tree/HEAD/pretrained-models) |
| **EEG-DisGCMAE** (ICML 2025) | Graph-view contrast with masked reconstruction | [Paper](https://proceedings.mlr.press/v267/wei25q.html) · [Code](https://github.com/weixinxu666/EEG_DisGCMAE) |
| **BraSTORM** (AAAI 2026) | Contrast between spatial and temporal views | [Paper](https://doi.org/10.1609/aaai.v40i21.38838) |
| **MORGOTH** (Lancet Digit. Health 2026) | Contrastive training of an EEG tokenizer with vector quantization | [Paper](https://doi.org/10.1016/j.landig.2026.101039) · [Code](https://github.com/bdsp-core/morgoth) · [Weights (credentialed access)](https://github.com/bdsp-core/morgoth#-download-model-and-test-data) |
| **UniNeuro** (ACM MM 2026) | Task-guided alignment and separation of EEG features | [Paper](https://doi.org/10.1145/3767308.3836038) |
| **STEM-ST** (MICCAI 2026) | Subject- and task-aware contrastive objectives | [Paper](https://papers.miccai.org/miccai-2026/1006-Paper2756.html) · [Code](https://github.com/SionAn/MICCAI2026STEM) |
| **SleepGPT** (Nat. Commun. 2026, sleep) | Time–frequency contrast and matching, followed by masked reconstruction | [Paper](https://doi.org/10.1038/s41467-025-67970-4) · [Code](https://github.com/LordXX505/SleepGPT) · [Weights](https://drive.google.com/file/d/1aSU60xUDtXhOAaCrkx6lrIxHSO1dVMQc/view) |

### Diffusion and flow matching

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **EEGDM-SSM** (IEEE JBHI 2026) | Velocity prediction for diffusion on EEG signals | [Paper](https://doi.org/10.1109/JBHI.2026.3737616) · [Code](https://github.com/jhpuah/EEGDM) · [Weights](https://huggingface.co/jhpuah/eegdm) |
| **EEGDM-LDM** (IEEE TBME 2026) | Denoising diffusion in a learned EEG latent space | [Paper](https://doi.org/10.1109/TBME.2026.3740193) · [Code](https://github.com/wangsc18/EEGDM) · [Weights](https://huggingface.co/limbovo/EEGDM) |
| **B[FM]²** (NeurIPS 2026) | Conditional flow matching between noise and EEG | [Paper](https://arxiv.org/abs/2606.20812) |
| **NOMAD-EEG** (arXiv 2026) | Montage-aware EEG denoising | [Paper](https://arxiv.org/abs/2610.35246) |
| **ZUNA / 1.1** (arXiv 2026) | Diffusion-based recovery of missing channels | [v1 paper](https://arxiv.org/abs/2602.18478) · [v1.1 paper](https://arxiv.org/abs/2607.27308) · [Code](https://github.com/Zyphra/zuna) · [v1 weights](https://huggingface.co/Zyphra/ZUNA) · [v1.1 weights](https://huggingface.co/Zyphra/ZUNA1.1) |
| **LEGEND** (MICCAI 2026) | Flow matching in language-aligned EEG latent space | [Paper](https://papers.miccai.org/miccai-2026/0579-Paper3568.html) · [Code](https://github.com/5GYYYYY/LEGEND) · [Weights](https://huggingface.co/5gyyyyy/LEGEND) |

### Cross-modal alignment and distillation

| Method | Training target or objective | Resources |
| --- | --- | --- |
| **Brant-X** (KDD 2024, cross-modal boundary case) | Alignment of EEG with peripheral physiological signals | [Paper](https://doi.org/10.1145/3637528.3671953) |
| **ELM-MIL** (ICML 2025) | Multiple-instance alignment of EEG segments and clinical reports | [Paper](https://proceedings.mlr.press/v267/gijsen25a.html) · [Code](https://github.com/SamGijsen/ELM) · [Weights](https://github.com/SamGijsen/ELM/tree/HEAD/pretrained) |
| **EEG-CLIP** (Front. Robot. AI 2025) | Contrastive alignment of EEG recordings and clinical reports | [Paper](https://doi.org/10.3389/frobt.2025.1625731) · [Code](https://github.com/tidiane-camaret/EEGClip) |
| **MTDP** (NeurIPS 2026) | Distillation from multiple teachers into a masked EEG encoder | [Paper](https://arxiv.org/abs/2603.04478) · [Code](https://github.com/chenqi-li/MTDP) · [Weights](https://github.com/chenqi-li/MTDP/tree/HEAD/checkpoints) |
| **BRIDGE-EEG** (IEEE JBHI 2026) | Teacher-to-student distillation after contrastive pretraining | [Paper](https://doi.org/10.1109/JBHI.2026.3755861) |
| **LEAF** (NeurIPS 2026) | Alignment of EEG with language instructions | [Paper](https://arxiv.org/abs/2509.24302) · [Code](https://github.com/Jiang-Muyun/LEAF) · [Weights](https://github.com/Jiang-Muyun/LEAF/releases/tag/v1.0) |
| **CLEF** (NeurIPS 2026) | Alignment of EEG with clinical reports and health records | [Paper](https://arxiv.org/abs/2605.10817) |
| **CAMEL-CLIP** (Neurocomputing 2026) | Contrast between channel or recording features and text | [Paper](https://arxiv.org/abs/2603.13272) · [Code](https://github.com/FrogLlama/CAMEL-CLIP) |
| **METIS** (Adv. Intell. Syst. 2026) | Language-guided decoding of physiological signals | [Paper](https://doi.org/10.1002/aisy.70486) · [Code](https://github.com/mingzhi-c/metis-brain-signal-foundation-model) · [Weights](https://huggingface.co/cccmmmzzz/metis-brain-signal-foundation-model) |
| **GTRE** (MICCAI 2026) | EEG–report alignment followed by preference optimization | [Paper](https://papers.miccai.org/miccai-2026/0437-Paper6477.html) · [Code](https://github.com/AZFAR176/GTRE-) |
| **BrainCoT** (NeurIPS 2026) | Signal-conditioned question answering with supervision from EEG measurements | [Paper](https://neurips.cc/virtual/2026/loc/sydney/poster/155614) · [Code](https://github.com/5GYYYYY/BrainCoT) |

## Datasets and corpora

The dataset guide lists 90 datasets or dataset families by task, with links to original recordings, access requests, or the dataset paper. It identifies shared source archives, returning participants in longitudinal cohorts, and alternative names used by benchmarks. [Full dataset guide](DATASETS.md)

| Data or task | Browse |
| --- | --- |
| Clinical recordings and sleep | [Clinical EEG and epilepsy](DATASETS.md#clinical-eeg-and-epilepsy) · [Sleep and polysomnography](DATASETS.md#sleep-and-polysomnography) |
| BCI paradigms | [Motor imagery and movement](DATASETS.md#motor-imagery-and-movement) · [Visual stimulation and event-related potentials](DATASETS.md#visual-stimulation-and-event-related-potentials) |
| Affect, cognition, and multimodal recordings | [Emotion, vigilance, and workload](DATASETS.md#emotion-vigilance-and-workload) · [Vision, language, and auditory attention](DATASETS.md#vision-language-and-auditory-attention) |
| Pretraining and dataset discovery | [10 training releases and source inventories](DATASETS.md#pretraining-releases-and-source-inventories) · [Larger catalogs and benchmark manifests](DATASETS.md#larger-dataset-and-benchmark-catalogs) |

## Evaluation benchmarks

These 12 suites compare models under shared evaluation protocols. Coverage refers to the linked study or version. A held-out downstream subject can still have contributed recordings to pretraining.

### General EEG benchmarks

| Benchmark | Coverage | Evaluation protocol | Resources |
| --- | --- | --- | --- |
| **EEG-FM-Bench** | 14 datasets across 10 EEG paradigms | Cross-subject splits for most datasets and within-subject evaluation on SEED. Compares probes, adapters, and full fine-tuning. | [Paper](https://proceedings.mlr.press/v306/xiong26f.html) · [Code](https://github.com/xw1216/EEG-FM-Bench) |
| **EEG-FM-Compass** | 13 datasets | Within- and cross-subject settings with probes, LoRA, full fine-tuning, and few-shot adaptation. The paper also reports rankings after excluding known model–dataset overlaps. | [Paper](https://doi.org/10.1093/nsr/nwag466) · [Code](https://github.com/Dingkun0817/EEG-FM-Benchmark) |
| **EEG-Arena** | 57 tasks on 23 datasets | Within- or cross-subject splits by task. Compares frozen probes, fine-tuning, and training from scratch at different label budgets. | [Paper](https://arxiv.org/abs/2609.32743v1) · [Code](https://github.com/OrangeP0P/eeg-arena) |
| **Brain4FMs v2** | 26 tasks on 21 scalp and intracranial EEG datasets | Cross-subject fine-tuning, with frozen probes reported in the appendix. | [Paper](https://arxiv.org/abs/2602.11558v2) · [Code](https://github.com/wajtsq/Brain4FMs) |
| **OmniEEG-Bench** | 58 tasks on 54 datasets | Subject or trial holdout by task. Compares probes, fine-tuning, and nearest-neighbor classification. | [Paper](https://arxiv.org/abs/2606.00815) · [Code](https://github.com/ncclab-sustech/omni-eegbench) |
| **NeuralBench-EEG** | 36 tasks on 94 datasets | Uses official splits or holds out concepts, then fits task-specific decoders. | [Paper](https://arxiv.org/abs/2605.08495) · [Code](https://github.com/facebookresearch/neuroai/tree/HEAD/neuralbench-repo) |
| **OpenEEG-Bench** | 12 datasets in the linked masking study | Uses dataset-specific splits. The masking study compares frozen features with ridge probes. | [Paper](https://cmsworkshops.com/eusipco2026/view_paper.php?PaperNum=1730&SessionID=1062) · [Masking study](https://arxiv.org/abs/2609.33487v1) · [Code](https://github.com/braindecode/OpenEEGBench) |

### Clinical and BCI benchmarks

| Benchmark | Coverage | Evaluation protocol | Resources |
| --- | --- | --- | --- |
| **Yang et al. (ST-EEGFormer study)** | 6 BCI evaluation protocols | Pooled, within-subject, single-source, and leave-one-subject-out settings, with optional calibration. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f0f39b7686634fc81ca0112566b2c05f-Abstract-Conference.html) · [Code](https://github.com/LiuyinYang1101/STEEGFormer) |
| **AdaBrain-Bench** | 7 BCI applications | Subject, session, or trial holdout, with supervised or few-shot fitting. | [Paper](https://arxiv.org/abs/2507.09882) · [Code](https://github.com/Jamine-W/AdaBrain-Bench) |
| **Clinical EEG-Bench** | 11 clinical tasks on 14 datasets | Cross-subject comparisons and external evaluation for Parkinson’s disease. | [Paper](https://arxiv.org/abs/2512.08959) · [Code](https://github.com/ETH-DISCO/EEG-Bench) |
| **NeuroAtlas** | 42 clinical datasets | Cohort-specific splits, including patient holdout and a frozen probe for seizure detection. | [Paper](https://arxiv.org/abs/2605.14698) · [Code](https://github.com/kkontras/NeuroAtlas) |

### Distribution shift and adaptation

| Benchmark | Coverage | Evaluation protocol | Resources |
| --- | --- | --- | --- |
| **NeuroAdapt-Bench** | Clinical and ear EEG | Holds out subjects, datasets, or devices and compares fixed models with online and offline adaptation using unlabeled target data. | [Paper](https://proceedings.mlr.press/v340/lee26a.html) · [Code](https://github.com/leegabriel/NeuroAdapt-Bench) |

## Surveys and reviews

The reading guide covers 26 papers. Start with Weng et al. for self-supervised objectives, Kuruppu et al. for evidence on transfer and pretraining overlap, or EEG-FM-Compass for a review paired with original benchmark results. [Full survey guide](SURVEYS.md)

- [EEG foundation models and pretraining](SURVEYS.md#eeg-foundation-models-and-pretraining)
- [Brain, language, and biosignal foundation models](SURVEYS.md#brain-language-and-biosignal-foundation-models)
- [EEG representation learning and transfer](SURVEYS.md#eeg-representation-learning-and-transfer)
- [Clinical and affective EEG applications](SURVEYS.md#clinical-and-affective-eeg-applications)

## Software and tools

| Resource | What it supports | Official source |
| --- | --- | --- |
| **MNE-Python** | Read raw EEG, set montages and references, filter, epoch, and inspect recordings. | [Documentation and tutorials](https://mne.tools/stable/) |
| **EEG-BIDS** | Specify EEG file layouts, channel metadata, events, and electrode coordinates so other tools can interpret a release. | [EEG specification](https://bids-specification.readthedocs.io/en/stable/modality-specific-files/electroencephalography.html) |
| **MNE-BIDS** | Read and write electrophysiology recordings and metadata in BIDS from Python. | [Documentation](https://mne.tools/mne-bids/stable/) |
| **EEGLAB** | Inspect and preprocess EEG, run independent component analysis, and analyze event-related responses in MATLAB. | [Project and tutorials](https://eeglab.org/) |
| **FieldTrip** | Analyze EEG, MEG, and intracranial data in MATLAB, including time–frequency and source analyses. | [Project and tutorials](https://www.fieldtriptoolbox.org/) |
| **autoreject** | Identify bad epochs and interpolate affected sensors in epoched EEG and MEG recordings. | [Documentation](https://autoreject.github.io/stable/) |
| **YASA** | Stage sleep from PSG and detect events such as spindles and slow waves. | [Documentation](https://yasa-sleep.org/) |
| **Braindecode** | Prepare windowed EEG datasets and train PyTorch decoders. | [Documentation](https://braindecode.org/stable/index.html) |
| **TorchEEG** | Load EEG datasets, apply transforms, and train or evaluate PyTorch models. | [Documentation](https://torcheeg.readthedocs.io/en/latest/) |
| **MOABB** | Run the same BCI pipelines on multiple datasets using within-session, cross-session, or cross-subject evaluation. | [Dataset and evaluation APIs](https://moabb.neurotechx.com/docs/) · [Paper](https://doi.org/10.1088/1741-2552/aadea0) |
| **EEGDash** | Discover EEG datasets and load selected recordings for experiments in Python. | [Project documentation](https://eegdash.org/) · [Versioned corpus](DATASETS.md#pretraining-releases-and-source-inventories) |
| **NeuroDoc** | Convert study descriptions and annotation rules into executable downstream EEG tasks. | [Paper](https://neurips.cc/virtual/2026/poster/139164) · [Code](https://github.com/Baizhige/neurodoc) · [Standardized datasets](https://eeg.fm/datasets/) |
| **NeuroInfra** | Look up model input requirements and adapters for evaluating pretrained and supervised models through a common interface. | [Model registry and interface](https://neuroinfra.net/models) |
| **ZarrFM** | Describes a Zarr v3 layout for storing EEG tensors, masks, event tables, and reproducible subject splits. | [Storage design paper](https://arxiv.org/abs/2611.11149) |

## Add a resource

Open a pull request and copy a row from the relevant table. Add models, benchmarks, and tools here, datasets in the dataset guide, and reviews in the survey guide. A model or review can be included as soon as its paper is available. Add official code, weights, or data links when available. [Dataset guide](DATASETS.md) · [Survey guide](SURVEYS.md)

```markdown
| **Model** (venue, year) | Training objective and downstream use | [Paper](PAPER_URL) · [Code](CODE_URL) · [Weights](WEIGHTS_URL) |
| **Dataset** | Recordings and task or labels | [Data and access terms](DATA_URL) · [Dataset paper](PAPER_URL) |
| **Review author(s)** (year, venue) | Research question and scope | [Full paper title](PAPER_URL) |
```

For a **model**, name the training target and one downstream use. For a **dataset**, name the recording modality, task, and access conditions. For a **benchmark**, identify the held-out unit (such as a person or a recording) when describing a result. Report pretraining exposure, the downstream split, and access to labeled or unlabeled target data separately. If the source leaves one of those details open, write “not reported.” For a **review** or **tool**, describe the question it covers or the operation it supports.
