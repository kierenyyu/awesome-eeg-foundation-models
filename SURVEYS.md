# Surveys and reviews

The first two sections cover 15 reviews of EEG pretraining and related foundation models. The remaining sections cover transfer between subjects or devices, broader time-series methods, and clinical and affective applications. Journal entries link to the published paper. Preprint entries identify the arXiv version used.

[EEG pretraining](#eeg-foundation-models-and-pretraining) · [Brain and biosignal models](#brain-language-and-biosignal-foundation-models) · [Representation learning and transfer](#eeg-representation-learning-and-transfer) · [Clinical and affective EEG](#clinical-and-affective-eeg-applications) · [Back to the main list](README.md)

## EEG foundation models and pretraining

| Study | Coverage | Paper and resources |
| --- | --- | --- |
| **Weng et al.** (2025, ACM Computing Surveys) | Classifies self-supervised EEG objectives and explains how learned features are transferred to downstream tasks. | [Self-supervised Learning for Electroencephalogram: A Systematic Survey](https://doi.org/10.1145/3736574) · [Open manuscript](https://arxiv.org/abs/2401.05446) |
| **Chen et al.** (2025, IEEE Signal Processing Magazine) | Connects EEG signal properties to representation learning, including masked and predictive training and downstream fine-tuning. | [Representation Learning and Foundation Models for Electroencephalography Analyses: Current trends, fundamental insights, and future directions](https://doi.org/10.1109/MSP.2025.3595320) |
| **Lai et al.** (2025, arXiv v2) | Catalogs pretraining and downstream datasets and compares reconstruction targets, patch choices, and transfer settings. | [A Simple Review of EEG Foundation Models: Datasets, Advancements and Future Perspectives](https://arxiv.org/abs/2504.20069v2) |
| **Yao et al.** (2025, Journal of Neural Engineering) | Surveys EEG decoding models, the prominence of masked reconstruction, and directions for more general decoders. | [Foundation models for EEG decoding: current progress and prospective research](https://doi.org/10.1088/1741-2552/ae17e9) |
| **He et al.** (2025, Journal of Information Engineering University) | Chinese-language overview covering temporal, channel, and frequency masking, model adaptation, and reuse of datasets across training stages. | [脑电大模型研究进展综述 (A Review of Research Progress on Electroencephalogram Large Models)](https://cjournal.hep.com.cn/1671-0673/CN/1222590873604022958) |
| **Kuruppu et al.** (2026, Journal of Neural Engineering) | Compares ten early models and examines masking, ablations, pretraining exposure, and the evidence for clinical transfer. | [EEG foundation models: a critical review of current progress and future directions](https://doi.org/10.1088/1741-2552/ae4455) · [Authors’ model list](https://github.com/gayalkuruppu/eeg-foundation-models) |
| **Dai et al.** (2026, Journal of Shanghai Jiaotong University (Science)) | Examines foundation models for BCI applications, including the choice between linear probing, full fine-tuning, and parameter-efficient adaptation. | [EEG Foundation Models for Brain-Computer Interfaces: Progress and Future Directions](https://doi.org/10.1007/s12204-026-2922-0) |
| **Portmann & Morishima** (2026, arXiv v1) | Extracts pretraining corpora, objectives, and downstream adaptation choices from studies on EEG-based brain network representations. | [Systematic review of self-supervised foundation models for brain network representation using electroencephalography](https://arxiv.org/abs/2602.03269v1) |
| **Liu et al.** (2026, National Science Review) | Combines a review of EEG model designs with original comparisons on 13 datasets, including analyses of pretraining overlap. | [EEG-FM-Compass: progress, benchmarking and future directions for EEG foundation models](https://doi.org/10.1093/nsr/nwag466) · [Benchmark code](https://github.com/Dingkun0817/EEG-FM-Benchmark) · [Protocol summary](README.md#general-eeg-benchmarks) |

## Brain, language, and biosignal foundation models

| Study | Coverage | Paper and resources |
| --- | --- | --- |
| **Hongqi Li et al.** (2025, arXiv v2) | Organizes cross-domain EEG applications by output modality, including visual and language decoding. | [Foundation Models for Cross-Domain EEG Analysis Application: A Survey](https://arxiv.org/abs/2508.15716v2) |
| **Babu et al.** (2025, arXiv v1) | Distinguishes ways to combine EEG with language models and discusses tokenization, prompting, and adaptation. | [Large Language Models for EEG: A Comprehensive Survey and Taxonomy](https://arxiv.org/abs/2506.06353v1) |
| **Zhou et al.** (2025, IEEE Signal Processing Magazine) | Places EEG alongside other brain signals and surveys foundation models for neural signal processing and brain discovery. | [Brain Foundation Models: A Survey on Advancements in Neural Signal Processing and Brain Discovery](https://doi.org/10.1109/MSP.2025.3592356) |
| **Kwon & Shin** (2026 issue, online 2025, European Journal of Neuroscience) | Takes an EEG-centered view of unified neural representations that also spans ECoG and intracortical recordings. | [Foundation Models for Neural Signal Decoding: EEG-Centered Perspectives Toward Unified Representations](https://doi.org/10.1111/ejn.70376) |
| **Zepeng Li et al.** (2026, Artificial Intelligence Review) | Compares architectural and training choices for brain foundation models and examines which designs reflect neural data properties. | [Neuro-native paradigms of brain foundation models: evolution, taxonomy, and perspectives](https://doi.org/10.1007/s10462-026-11748-7) |
| **Lee et al.** (2026, Journal of Neural Engineering) | Surveys foundation models across physiological modalities and includes a subject-independent comparison of EEG models. | [A comprehensive review of biosignal foundation models](https://doi.org/10.1088/1741-2552/aebd1d) |

## EEG representation learning and transfer

| Study | Coverage | Paper and resources |
| --- | --- | --- |
| **Roy et al.** (2019, Journal of Neural Engineering) | Systematically reviews EEG deep-learning studies across applications and traces how recordings, preprocessing, architectures, and evaluation choices vary. | [Deep learning-based electroencephalography analysis: a systematic review](https://doi.org/10.1088/1741-2552/ab260c) |
| **Craik et al.** (2019, Journal of Neural Engineering) | Reviews classification studies by EEG task, feature representation, and neural network architecture. | [Deep learning for electroencephalogram (EEG) classification tasks: a review](https://doi.org/10.1088/1741-2552/ab0ab5) |
| **Wu et al.** (2022, IEEE Transactions on Cognitive and Developmental Systems) | Separates transfer across subjects and sessions from transfer across devices and tasks, with examples from several BCI paradigms. | [Transfer Learning for EEG-Based Brain–Computer Interfaces: A Review of Progress Made Since 2016](https://doi.org/10.1109/TCDS.2020.3007453) · [Open manuscript](https://arxiv.org/abs/2004.06286) |
| **Rafiei et al.** (2024, IEEE Transactions on Neural Networks and Learning Systems) | Introduces EEG self-supervision, compares techniques, and discusses practical choices when labels are scarce. | [Self-Supervised Learning for Electroencephalography](https://doi.org/10.1109/TNNLS.2022.3190448) |
| **Guetschel et al.** (2024, Journal of Neural Engineering) | Examines how BCI studies train and evaluate deep representations and what evidence they report about the features learned. | [Review of deep representation learning techniques for brain–computer interfaces](https://doi.org/10.1088/1741-2552/ad8962) |
| **Taida Li et al.** (2026, Progress in Biomedical Engineering) | Defines subject-independent evaluation and surveys methods for EEG decoding on previously unseen people. | [Cross-subject generalization for EEG decoding: a survey of deep learning methods](https://doi.org/10.1088/2516-1091/ae65f0) |
| **Ziyu Liu et al.** (2023, Sensors) | Reviews contrastive pretraining across medical time series, including how EEG studies construct positive and negative pairs. | [Self-Supervised Contrastive Learning for Medical Time Series: A Systematic Review](https://doi.org/10.3390/s23094221) |
| **Trirat et al.** (2026, ACM Computing Surveys) | Surveys reusable representations for time series across domains. Provides context for methods shared by EEG and other signals. | [Universal Time-Series Representation Learning: A Survey](https://doi.org/10.1145/3817600) |

## Clinical and affective EEG applications

| Study | Coverage | Paper and resources |
| --- | --- | --- |
| **Souza et al.** (online 2026, ACM Computing Surveys) | Systematically reviews deep EEG models for consciousness, brain injury, and related clinical outcomes. | [Deep Learning of EEG Signals for Brain Function and Injury: A Systematic Review](https://doi.org/10.1145/3847656) |
| **Muhammad et al.** (2026, ACM Transactions on Multimedia Computing, Communications, and Applications) | Reviews how emotion recognition systems combine EEG with other modalities, including datasets and fusion methods. | [EEG-based Multimodal Emotion Recognition: Recent Progress, Challenges, and Future Directions](https://doi.org/10.1145/3774428) |
| **Ji et al.** (2026, Frontiers in Neuroinformatics) | Audits accessibility, emotion labels, and metadata in 27 EEG emotion datasets to assess their suitability for reuse. | [EEG emotion-recognition datasets for neuroarchitecture: an appraisal of openness, AI-readiness and ontology maturity](https://doi.org/10.3389/fninf.2026.1971441) |
