# EEG datasets and pretraining corpora

Use this index to find scalp EEG recordings, annotations, and the access route for each release. Several collections also include polysomnography (PSG), eye tracking, audio, text, or other physiological signals. The original study and the preprocessed data used by a benchmark can have different channels, labels, and participant splits.

[Clinical EEG](#clinical-eeg-and-epilepsy) · [Sleep](#sleep-and-polysomnography) · [Movement](#motor-imagery-and-movement) · [Evoked responses](#visual-stimulation-and-event-related-potentials) · [Emotion and workload](#emotion-vigilance-and-workload) · [Vision, language, and attention](#vision-language-and-auditory-attention) · [Pretraining sources](#pretraining-releases-and-source-inventories) · [Larger catalogs](#larger-dataset-and-benchmark-catalogs) · [Back to the main list](README.md)

## Clinical EEG and epilepsy

The Temple University Hospital EEG Corpus (TUEG) is a parent archive. Its annotated subsets can share patients or recordings with the parent archive and with one another. For an external test, check the pretraining manifest and the downstream patient split.

| Dataset | Recordings or labels | Source and access |
| --- | --- | --- |
| **TUEG** | Routine clinical EEG and accompanying reports. Used for signal pretraining and EEG–report alignment. | [Temple archive and access request](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tueg) |
| **TUAB** | Normal or abnormal clinical EEG at the recording level. | [Temple abnormal EEG subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tuab) |
| **TUEV** | Six event types, including epileptiform patterns, eye movements, artifacts, and background. | [Temple event subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tuev) |
| **TUAR** | Artifact annotations, including eye and muscle activity. | [Temple artifact subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tuar) |
| **TUSL** | Slowing events in clinical scalp EEG. | [Temple slowing subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tusl) |
| **TUSZ** | Seizure intervals and seizure types during clinical monitoring. | [Temple seizure subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tusz) |
| **TUEP** | Epileptic and non-epileptic patient groups for epilepsy classification. | [Temple epilepsy subset](https://isip.piconepress.com/projects/nedc/html/tuh_eeg/#c_tuep) |
| **CHB-MIT** | Pediatric scalp EEG with annotated seizure intervals. Keep all recordings from a person together for patient-independent testing. | [PhysioNet files and subject notes](https://physionet.org/content/chbmit/1.0.0/) |
| **Siena Scalp EEG** | Adult scalp EEG recorded during epilepsy monitoring, with seizure onset and end times. | [PhysioNet files and annotations](https://physionet.org/content/siena-scalp-eeg/1.0.0/) |
| **NMT Scalp EEG** | Pakistani clinical recordings labeled normal or abnormal. An external cohort for studies trained on Temple data. | [Authors’ open Zenodo release](https://doi.org/10.5281/zenodo.21629135) · [BIDS version](https://nemar.org/dataset/nm000181) |
| **CAUEEG** | Clinical EEG with cognitive-status labels, including normal cognition, mild cognitive impairment, and dementia. | [Author application and split definitions](https://github.com/ipis-mjkim/caueeg-dataset) |
| **ADFTD** | Resting EEG from people with Alzheimer’s disease, frontotemporal dementia, and healthy controls. | [OpenNeuro, ds004504](https://openneuro.org/datasets/ds004504) |
| **TDBRAIN** | Resting-state EEG from a clinical research and normative archive. | [Provider access information](https://brainclinics.com/resources/tdbrain-dataset/introduction) · [Dataset paper](https://doi.org/10.1038/s41597-022-01409-z) |
| **HEEDB** | Harvard clinical EEG from four Boston hospitals. The linked release documents site-level identifiers and its relationship to derivative cohorts. | [BDSP v4.1, credentialing and data-use agreement](https://www.bdsp.io/content/harvard-eeg-db/4.1/) |
| **MORGOTH-EEG** | Annotated segments and pretraining material used for the MORGOTH study. This release derives from the Harvard clinical EEG archive. | [BDSP v1.0.0, access terms and source splits](https://www.bdsp.io/content/morgoth1/1.0.0/) |
| **UC San Diego Parkinson’s EEG** | Resting EEG from controls and people with Parkinson’s disease. The latter were recorded both on and off medication. | [OpenNeuro, ds002778 v1.0.5](https://doi.org/10.18112/openneuro.ds002778.v1.0.5) |
| **MODMA** | Resting EEG and a dot-probe task in major depression and healthy controls. The release includes distinct high- and low-density EEG collections. | [Dataset paper](https://doi.org/10.1038/s41597-022-01211-x) · [Authors’ access instructions](https://github.com/UAIS-LANZHOU/MODMA-Dataset) |
| **Healthy Brain Network EEG (HBN)** | Developmental EEG with resting-state and task recordings. The 2025 EEG Foundation Challenge uses HBN data for reaction-time and externalizing-score prediction. | [Authors’ release index](https://neuromechanist.github.io/data/hbn/) · [OpenNeuro release 1](https://openneuro.org/datasets/ds005505) · [Challenge splits](https://eeg2025.github.io/) |
| **MigraineDB** | High-density EEG during rest and sensory stimulation in participants with interictal migraine and controls. | [Carnegie Mellon data deposit](https://doi.org/10.1184/R1/12636731) |
| **I-CARE** | Continuous scalp EEG after cardiac arrest, with clinical outcomes for prognostic modeling. | [PhysioNet release and access terms](https://physionet.org/content/i-care/2.1/) |
| **SWEC–ETHZ** *(intracranial)* | Presurgical intracranial seizure recordings. Included to identify the invasive cohort used in mixed EEG/iEEG benchmarks. | [ETH Zurich research and education release](https://iis.ee.ethz.ch/news-and-events/iis-news/2018/12/free-datasets-resulting-from-a-joint-effort-between-the-integrated-systems-laboratory-and-the-sleep-wake-epilepsy-center-swec-of-the-university-department-of-neurology-at-the-inselspital-bern.html) |

## Sleep and polysomnography

Sleep cohorts often combine EEG with eye movements, muscle activity, respiratory signals, and oximetry. Check the channel subset and scoring convention used by the model. SHHS-1 and SHHS-2 are visits from the same longitudinal study and include returning participants.

| Dataset | Recordings or labels | Source and access |
| --- | --- | --- |
| **Sleep-EDF Expanded** | Sleep Cassette and Sleep Telemetry PSG recordings with expert hypnograms. Record which subset and scoring rules a study uses. | [Open PhysioNet release](https://physionet.org/content/sleep-edfx/1.0.0/) |
| **ISRUC-Sleep** | Overnight PSG and sleep-stage scores. The provider releases three subgroups separately. | [University of Coimbra downloads](https://sleeptight.isr.uc.pt/index.html%40page_id%3D48.html) |
| **HMC Sleep Staging** | Clinical PSG with sleep-stage annotations for 30-second epochs. | [PhysioNet release](https://physionet.org/content/hmc-sleep-staging/1.1/) |
| **CAP Sleep Database** | PSG with cyclic alternating pattern annotations and sleep staging across healthy and clinical recordings. | [PhysioNet release](https://physionet.org/content/capslpdb/1.0.0/) |
| **UCD Sleep Apnea Database (UCDDB)** | Overnight PSG in suspected sleep-disordered breathing, with sleep-stage and respiratory annotations. | [PhysioNet release](https://physionet.org/content/ucddb/1.0.0/) |
| **PhysioNet Challenge 2018** | Clinical PSG for sleep-arousal detection. The release distinguishes labeled training records from the challenge test set. | [Challenge data and label definitions](https://physionet.org/content/challenge-2018/1.0.0/) |
| **SHHS** | Home PSG from the Sleep Heart Health Study. Track participant identifiers across both visits. | [NSRR access request and visit documentation](https://sleepdata.org/datasets/shhs) |
| **MESA Sleep** | PSG from the sleep ancillary study of the Multi-Ethnic Study of Atherosclerosis. | [NSRR study and access request](https://sleepdata.org/datasets/mesa) |
| **MrOS Sleep** | PSG from the Osteoporotic Fractures in Men sleep study. | [NSRR study and access request](https://sleepdata.org/datasets/mros) |
| **SOF** | Sleep recordings from the Study of Osteoporotic Fractures in older women. | [NSRR study and access request](https://sleepdata.org/datasets/sof) |
| **Cleveland Family Study (CFS)** | Family-based sleep-disordered breathing cohort with PSG. | [NSRR study and access request](https://sleepdata.org/datasets/cfs) |
| **Wisconsin Sleep Cohort (WSC)** | Longitudinal cohort with repeated laboratory PSG examinations. | [NSRR study and access request](https://sleepdata.org/datasets/wsc) |
| **NCH Sleep DataBank (NCHSDB)** | Pediatric clinical sleep studies from Nationwide Children’s Hospital. | [NSRR release and access instructions](https://sleepdata.org/datasets/nchsdb) |
| **CHAT** | Pediatric PSG from the Childhood Adenotonsillectomy Trial. Check baseline and follow-up visits when constructing splits. | [NSRR study and access request](https://sleepdata.org/datasets/chat) |
| **CCSHS** | Sleep recordings from the Cleveland Children’s Sleep and Health Study. | [NSRR study and access request](https://sleepdata.org/datasets/ccshs) |
| **Aarhus Ear-EEG Sleep Monitoring** | Home sleep recordings with in-ear electrodes. The provider lists individual studies, including EESM19 and EESM23, with their own files and scoring protocols. | [University data releases](https://ece.au.dk/forskning/forskningscentre/center-for-ear-eeg/datasets) · [Data paper](https://doi.org/10.1038/s41597-025-04579-8) |
| **MASS** | The Montreal Archive of Sleep Studies organizes PSG into subsets with different montages and annotations. Access to biosignals requires a project description and ethics approval. | [Maintainer access instructions](https://ceams-carsm.ca/en/mass/) · [SS3 deposit](https://doi.org/10.5683/SP3/9MYUCS) |

## Motor imagery and movement

BCI Competition IV-2a and IV-2b also appear as BNCI2014-001 and BNCI2014-004. Each alias pair refers to one dataset. In collections with both executed and imagined movements, the run or event code determines the task.

| Dataset | Task | Source and access |
| --- | --- | --- |
| **BCI Competition IV-1** | Cue-based motor imagery with a calibration and evaluation phase. | [Competition downloads and descriptions](https://bbci.de/competition/iv/download/) |
| **BCI Competition IV-2a (BNCI2014-001)** | Left hand, right hand, both feet, and tongue imagery across sessions. | [Organizer’s protocol](https://www.bbci.de/competition/iv/desc_2a.pdf) · [Files](https://bbci.de/competition/iv/download/) |
| **BCI Competition IV-2b (BNCI2014-004)** | Left- versus right-hand imagery with three bipolar EEG channels across multiple sessions. | [Organizer’s protocol](https://www.bbci.de/competition/iv/desc_2b.pdf) · [Files](https://bbci.de/competition/iv/download/) |
| **BNCI2014-002** | Two-class motor imagery. The Graz archive lists it as 002-2014. | [BNCI descriptions, files, and licenses](https://bnci-horizon-2020.eu/database/data-sets) |
| **BNCI2015-001** | Motor imagery across sessions for studying autocalibration and recurrent adaptation. | [BNCI entry 001-2015](https://bnci-horizon-2020.eu/database/data-sets) |
| **PhysioNet Motor Movement/Imagery (PhysioMI)** | 64-channel EEG during executed and imagined movements. Interpret each event code together with its run number. | [PhysioNet files and event codes](https://physionet.org/content/eegmmidb/1.0.0/) |
| **OpenBMI (Lee2019)** | The same participants performed motor imagery, ERP, and SSVEP tasks across sessions. | [GigaDB files](https://gigadb.org/dataset/100542) · [Dataset paper](https://doi.org/10.1093/gigascience/giz002) |
| **High-Gamma Dataset (HGD)** | High-density EEG during **executed** hand and foot movements and rest. | [Authors’ G-Node archive](https://web.gin.g-node.org/robintibor/high-gamma-dataset/) |
| **Cho2017** | Left- and right-hand imagery for subject-level BCI comparisons. | [Authors’ GigaDB deposit](https://gigadb.org/dataset/100295) |
| **Dreyer2023** | Motor imagery with demographic, personality, and cognitive profiles. | [Authors’ open Zenodo deposit](https://zenodo.org/records/7516451) |
| **Weibo2014** | Single- and compound-limb motor imagery. | [Paper](https://doi.org/10.1371/journal.pone.0114853) · [MOABB loader](https://moabb.neurotechx.com/docs/generated/moabb.datasets.Weibo2014.html) |
| **Zhou2016** | Hand and foot motor imagery across multiple sessions. | [Paper](https://doi.org/10.1371/journal.pone.0162657) · [MOABB loader](https://moabb.neurotechx.com/docs/generated/moabb.datasets.Zhou2016.html) |
| **Large-MI (Kaya et al.)** | Motor imagery recordings spanning multiple protocols. | [Dataset paper](https://doi.org/10.1038/sdata.2018.211) · [Figshare collection](https://springernature.figshare.com/collections/_/3917698) |
| **SHU-MI** | Motor imagery recorded over multiple sessions on different days. | [Dataset paper](https://doi.org/10.1038/s41597-022-01647-1) · [Data](https://doi.org/10.6084/m9.figshare.19228725.v1) |
| **Stroke-MI** | Motor imagery EEG recorded from stroke patients. | [Dataset paper](https://doi.org/10.1038/s41597-023-02787-8) · [Data](https://doi.org/10.6084/m9.figshare.21679035.v5) |
| **Meng2019** | Motor imagery for sensorimotor-rhythm BCI control. | [Study](https://doi.org/10.3389/fnhum.2019.00128) · [Figshare deposit](https://figshare.com/articles/online_resource/7959572) |
| **MimUL-11 (Jeong2020)** | Multisession recordings for 11 upper-limb movement tasks, with EEG and peripheral signals. | [Authors’ GigaDB deposit](https://gigadb.org/dataset/100788) |
| **Grasp-and-Lift EEG Detection** | Decode events within a hand grasp-and-lift sequence from scalp EEG. | [Competition data and access rules](https://www.kaggle.com/competitions/grasp-and-lift-eeg-detection) |

## Visual stimulation and event-related potentials

| Dataset | Task | Source and access |
| --- | --- | --- |
| **Tsinghua SSVEP Benchmark (TSU / Wang2016)** | Frequency- and phase-coded visual stimulation for a 40-target speller. | [Tsinghua Benchmark files](https://bci.med.tsinghua.edu.cn/download.html) |
| **BETA** | A separate large SSVEP speller cohort for evaluating visual target identification. | [Tsinghua BETA files](https://bci.med.tsinghua.edu.cn/download.html) |
| **Nakanishi2015** | Twelve-class joint frequency–phase modulated SSVEP recordings. | [Author data and decoding scripts](https://github.com/mnakanishi/12JFPM_SSVEP) |
| **BNCI2014-008** | P300 spelling in participants with amyotrophic lateral sclerosis. | [BNCI entry 008-2014](https://bnci-horizon-2020.eu/database/data-sets) |
| **BNCI2014-009** | Covert and overt attention in an ERP-based BCI. | [BNCI entry 009-2014](https://bnci-horizon-2020.eu/database/data-sets) |
| **ERP-BCI** | Event-related potentials recorded during BCI spelling. Task markers identify target and non-target stimuli. | [PhysioNet files and stimulus protocol](https://physionet.org/content/erpbci/1.0.0/) |
| **INRIA BCI Challenge** | Detect error-related potentials during feedback in a spelling task. | [Competition data and access rules](https://www.kaggle.com/competitions/inria-bci-challenge) |
| **ERP CORE** | Six experimental paradigms eliciting widely studied ERP components, with example analyses. | [Maintainers’ data and protocols](https://erpinfo.org/erp-core) |
| **M3CV** | Multisession, multitask EEG for biometrics, with multiple BCI paradigms per participant. | [Dataset paper](https://doi.org/10.1016/j.neuroimage.2022.119666) · [NEMAR record](https://nemar.org/dataset/nm000166) |

## Emotion, vigilance, and workload

For DEAP, AMIGOS, and MAHNOB-HCI, the original papers describe the recordings. A 2026 audit found their advertised download routes unavailable when checked in September. [Access audit](https://doi.org/10.3389/fninf.2026.1971441)

| Dataset | Task or labels | Source and access |
| --- | --- | --- |
| **SEED** | Positive, neutral, and negative emotions elicited by film clips. | [SJTU data and application](https://bcmi.sjtu.edu.cn/home/seed/seed.html) |
| **SEED-IV** | Four film-elicited emotions with EEG and eye-movement recordings. | [SJTU data and application](https://bcmi.sjtu.edu.cn/home/seed/seed-iv.html) |
| **SEED-V** | Five film-elicited emotions. Use the release-specific label and session order. | [SJTU data and application](https://bcmi.sjtu.edu.cn/home/seed/seed-v.html) |
| **SEED-VII** | Seven emotion categories, with time-varying emotional intensity annotations. | [SJTU data and application](https://bcmi.sjtu.edu.cn/home/seed/seed-vii.html) |
| **SEED-VIG** | Vigilance during simulated driving, recorded with EEG and forehead EOG. | [SJTU data and application](https://bcmi.sjtu.edu.cn/home/seed/seed-vig.html) |
| **FACED** | Film-elicited EEG from nine emotion categories. | [Authors’ Synapse deposit](https://doi.org/10.7303/syn50614194) · [Dataset paper](https://doi.org/10.1038/s41597-023-02650-w) |
| **DEAP** | EEG and peripheral physiological responses to music videos, including valence and arousal ratings. | [Dataset paper](https://doi.org/10.1109/T-AFFC.2011.15) |
| **AMIGOS** | EEG and peripheral signals collected while people watched videos alone or in groups, with affect, personality, and mood measures. | [Dataset paper](https://doi.org/10.1109/TAFFC.2018.2884461) |
| **MAHNOB-HCI** | EEG, gaze, video, and peripheral physiology for emotion recognition and implicit tagging. | [Dataset paper](https://doi.org/10.1109/T-AFFC.2011.25) |
| **K-EmoCon** | EEG and peripheral signals during paired debates. Emotion ratings come from the participant, debate partner, and observers. | [Restricted Zenodo deposit and application](https://zenodo.org/records/3931963) · [Dataset paper](https://doi.org/10.1038/s41597-020-00630-y) |
| **DREAMER** | Wireless EEG and ECG during film clips, with valence, arousal, and dominance ratings. | [Restricted Zenodo files, request access](https://zenodo.org/records/546113) |
| **MPED** | Multiple physiological signals recorded during film clips eliciting six discrete emotions and a neutral state. | [Southeast University application and license](https://aip.seu.edu.cn/2024/1029/c54084a508364/page.htm) |
| **EEG During Mental Arithmetic Tasks (EEGMat)** | Resting EEG and EEG during serial subtraction. | [Public PhysioNet files](https://physionet.org/content/eegmat/1.0.0/) |
| **STEW** | EEG at rest and during simultaneous tasks with subjective workload ratings. | [IEEE DataPort release](https://doi.org/10.21227/44r8-ya50) |

## Vision, language, and auditory attention

| Dataset | Task or pairing | Source and access |
| --- | --- | --- |
| **EEG-ImageNet (EEGCVPR40)** | EEG during viewing of 40 ImageNet categories. The original experiment presented images in category blocks. The release also documents rapid presentations and separate split files. | [Authors’ data and splits](https://github.com/perceivelab/eeg_visual_classification) · [Dataset paper](https://openaccess.thecvf.com/content_cvpr_2017/html/Spampinato_Deep_Learning_Human_CVPR_2017_paper.html) |
| **THINGS-EEG (Grootswagers et al.)** | Scalp EEG during rapid presentation of natural object images. | [OpenNeuro, ds003825](https://openneuro.org/datasets/ds003825) · [Authors’ OSF project](https://osf.io/hd6zk/) |
| **THINGS-EEG2 (Gifford et al.)** | Repeated image presentations with distinct training and test image sets for visual encoding and decoding. This is a different experiment from THINGS-EEG. | [Authors’ OSF project](https://osf.io/3jk45/) · [Dataset paper](https://doi.org/10.1016/j.neuroimage.2022.119754) |
| **2020 International BCI Competition, Track 3** | Five imagined words or phrases for communication. | [Organizer’s release](https://brain.korea.ac.kr/bci2020/competition.php) · [NEMAR data record](https://nemar.org/dataset/nm000113) |
| **Kara One** | EEG during imagined and spoken prompts, with acoustic and articulatory recordings for spoken trials. | [University of Toronto data and documentation](https://www.cs.toronto.edu/~complingweb/data/karaOne/karaOne.html) |
| **ZuCo** | Simultaneous EEG and eye tracking while reading natural sentences. Fixations provide word-level alignment. | [Authors’ data paper and release links](https://www.nature.com/articles/sdata2018291) |
| **ZuCo 2.0** | A second corpus of EEG and eye tracking during natural and task-specific reading. | [Authors’ data paper and release links](https://aclanthology.org/2020.lrec-1.18/) |
| **KUL auditory attention** | EEG and competing speech streams for decoding which speaker a listener attends to. | [KU Leuven Zenodo files](https://zenodo.org/records/4004271) |
| **Ear-SAAD** | Simultaneous scalp, around-ear, and in-ear EEG during selective attention to competing speech. The paired recordings support comparisons across sensor placements. | [Authors’ Zenodo release](https://zenodo.org/records/16536441) |
| **SparrKULee** | Continuous speech and time-aligned, 64-channel EEG for studying auditory encoding and speech tracking. | [KU Leuven data deposit](https://doi.org/10.48804/K3VSND) · [Dataset paper](https://www.mdpi.com/2306-5729/9/8/94) |
| **DTU auditory attention** | Competing speech recorded with EEG under different simulated acoustic conditions. | [DTU Zenodo files](https://zenodo.org/records/1199011) |

## Pretraining releases and source inventories

These links distinguish a downloadable collection from a paper describing the authors’ training mixture. A useful comparison records which release, participants, and recordings actually entered training. Channel-hours and recording-hours measure different quantities.

| Collection or study | What the source provides | Access |
| --- | --- | --- |
| **REVE public pretraining release** | Preprocessed EEG and recording metadata for the released portion of the REVE training corpus. | [Data and manifest](https://huggingface.co/datasets/brain-bzh/reve-dataset) · [Study](https://arxiv.org/abs/2510.21585) |
| **EEGDash Corpus v0** | A versioned Zarr release assembled from 77 datasets, with a source-level manifest and conversion details. | [Release documentation and manifest](https://eegdash.org/corpus/v0.html) · [Gated data files](https://huggingface.co/datasets/EEGDash/eegdash-corpus-v0) |
| **LaBraM** | The paper identifies the clinical and experimental EEG sources used in its multi-dataset training mixture. | [Source inventory in the paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/47393e8594c82ce8fd83adc672cf9872-Abstract-Conference.html) |
| **CBraMod and LUNA** | CBraMod describes its retained Temple recordings. LUNA describes training on Temple and Siena and its downstream exclusions. | [CBraMod](https://proceedings.iclr.cc/paper_files/paper/2025/hash/bbbd6d915cb90be21c1254a82d45cedd-Abstract-Conference.html) · [LUNA](https://proceedings.neurips.cc/paper_files/paper/2025/hash/66969a9e6bd7a26dfeccea7227178ca7-Abstract-Conference.html) |
| **ZUNA and ZUNA 1.1** | Version-specific inventories for diffusion pretraining. Check the corpus composition and the channel-hour unit for the checkpoint in use. | [v1 study](https://arxiv.org/abs/2602.18478) · [v1.1 study](https://arxiv.org/abs/2607.27308) |
| **BrainOmni** | Appendix H lists the EEG and MEG sources separately. This is an inventory of a multimodal training pool. | [Source inventory](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3aef4a18c2646b9d11d9ab4d9bec72c8-Abstract-Conference.html) |
| **Sleep2.0 and SleepGPT** | Sleep2.0 names seven pretraining cohorts. SleepGPT documents overlap between SHHS visits and reports results for the previously unseen participants separately. | [Sleep2.0](https://doi.org/10.1038/s41746-026-02970-2) · [SleepGPT](https://doi.org/10.1038/s41467-025-67970-4) |
| **ELM-MIL** | The study describes how the authors paired clinical EEG segments with Temple reports and selected data for downstream evaluation. | [Pairing and split protocol](https://proceedings.mlr.press/v267/gijsen25a.html) |
| **KUK epilepsy archive (NeuroNTP)** | The paper describes the in-house multimodal archive from Kepler University Hospital and distinguishes it from the external CHB-MIT and Siena cohorts. | [Study describing the source cohort](https://neurips.cc/virtual/2026/poster/149129) |
| **PREST (BIOT)** | Resting EEG from Massachusetts General Hospital used for pretraining. The authors document the source and release pretrained models. | [Source description](https://github.com/ycq091044/BIOT) |

## Larger dataset and benchmark catalogs

- **Unified EEG Data Registry** indexes 827 datasets. Use its supplementary spreadsheet to find acquisition details and primary sources beyond those listed here. [Authors’ registry spreadsheet](https://zenodo.org/records/18815016) · [Paper](https://doi.org/10.1002/brx2.70046)
- **OpenNeuro** hosts versioned BIDS datasets. **NEMAR** catalogs electromagnetic recordings and provides metadata, provenance, and links to files. [OpenNeuro](https://openneuro.org/) · [NEMAR](https://nemar.org/)
- **BNCI Horizon 2020** lists dataset identifiers, paradigms, licenses, and original file downloads for motor imagery and evoked-response experiments. [Dataset catalog](https://bnci-horizon-2020.eu/database/data-sets)
- **National Sleep Research Resource** provides cohort-level access requests, PSG documentation, data dictionaries, and release notes. [NSRR catalog](https://sleepdata.org/datasets/)
- **NeuralBench** provides a task-to-dataset table with modality, study, and additional datasets, plus executable EEG task definitions. [Dataset table](https://github.com/facebookresearch/neuroai/blob/HEAD/docs/neuralbench/dataset_table.csv) · [EEG task definitions](https://github.com/facebookresearch/neuroai/tree/HEAD/neuralbench-repo/neuralbench/tasks/eeg)
- **EEG-Arena, EEG-FM-Bench, and EEG-FM-Compass** document the dataset names and task configurations used in their experiments. Use the corresponding release when reproducing published results. [EEG-Arena dataset catalog](https://eeg.fm/benchmarks/datasets/) · [EEG-FM-Bench data guide](https://github.com/xw1216/EEG-FM-Bench#-datasets) · [Compass dataset loaders](https://github.com/Dingkun0817/EEG-FM-Benchmark/tree/HEAD/datasets)
- **NeuroAtlas** documents acquisition and preparation of the clinical datasets in its evaluation suite. [Data guide](https://kkontras.github.io/NeuroAtlas/guide/data/)
