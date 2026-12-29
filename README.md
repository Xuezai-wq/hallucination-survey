# Rethinking Hallucinations in LLMs, VLMs, and MLLMs: A Cognitive-Inspired Taxonomy and Survey

[![DOI](https://img.shields.io/badge/DOI-10.2139%2Fssrn.5731427-blue)](https://dx.doi.org/10.2139/ssrn.5731427)

This repository accompanies the paper of the same name, a **structured narrative review** of hallucination in large language models (LLMs), vision-language models (VLMs), and multimodal large language models (MLLMs).

**Last update:** 2026/12/29

## Table of Contents

- [Files for the Revised Manuscript](#files-for-the-revised-manuscript)
- [Corpus at a Glance](#corpus-at-a-glance)
- [Citation](#citation)
- [Paper List](#paper-list)
- [Prior Surveys](#prior-surveys)
- [Introduction](#introduction)
- [Cognitive-Inspired Taxonomy](#cognitive-inspired-taxonomy)
- [Hallucinations Across Modalities](#hallucinations-across-modalities)
  - [LLMs](#llms)
  - [VLMs](#vlms)
  - [Video-Language Models](#video-language-models)
  - [Audio-Language Models](#audio-language-models)
  - [Omni-Modal Models](#omni-modal-models)
- [Hallucination Causes](#hallucination-causes)
  - [Causes: Data](#causes-data)
  - [Causes: Model](#causes-model)
  - [Causes: Training](#causes-training)
  - [Causes: Inference](#causes-inference)
- [Hallucination Detection](#hallucination-detection)
  - [Factuality Detection in LLMs](#factuality-detection-in-llms)
  - [Faithfulness Detection in LLMs](#faithfulness-detection-in-llms)
  - [Detection in VLMs](#detection-in-vlms)
  - [Detection in MLLMs](#detection-in-mllms)
- [Hallucination Benchmarks](#hallucination-benchmarks)
  - [Evaluation Benchmarks for LLMs](#evaluation-benchmarks-for-llms)
  - [Detection Benchmarks for LLMs](#detection-benchmarks-for-llms)
  - [Benchmarks for VLMs](#benchmarks-for-vlms)
  - [Benchmarks for MLLMs](#benchmarks-for-mllms)
  - [Sources of Reported Results](#sources-of-reported-results)
- [Hallucination Mitigation](#hallucination-mitigation)
  - [LLMs: Data](#llms-data)
  - [LLMs: Model](#llms-model)
  - [LLMs: Training](#llms-training)
  - [LLMs: Inference](#llms-inference)
  - [VLMs: Data](#vlms-data)
  - [VLMs: Model](#vlms-model)
  - [VLMs: Training](#vlms-training)
  - [VLMs: Inference](#vlms-inference)
- [Area-Specific Scenarios](#area-specific-scenarios)
  - [Healthcare](#healthcare)
  - [Law](#law)
  - [Finance](#finance)
  - [Mental Health and Psychiatry](#mental-health-and-psychiatry)
  - [Other Emerging Fields](#other-emerging-fields)
- [Open Challenges](#open-challenges)

## Files for the Revised Manuscript

| File | Content | Used in |
|---|---|---|
| [`data/corpus_groups.csv`](data/corpus_groups.csv) | Every bibliography entry with its reference key, corpus group, modality (core studies), year, preprint status, and venue or source | Section 2.4 |

## Corpus at a Glance

| Group | Entries |
|---|---:|
| Core primary studies | 279 |
| Prior surveys | 15 |
| Supporting works | 168 |
| Cognitive-science works | 44 |
| **Total** | **506** |

Core studies by richest input modality: 170 text, 79 image, 18 video, 6 audio, 6 omni-modal.

## Citation

If you find this survey useful, please cite our [preprint](https://dx.doi.org/10.2139/ssrn.5731427):

```bibtex
@article{xia2025rethinking,
  title   = {Rethinking Hallucinations in {LLMs}, {VLMs}, and {MLLMs}: A Cognitive-Inspired Taxonomy and Survey},
  author  = {Xia, Shao-Jun and Jiang, Yifan and Chen, Xiaoyang and He, Yizhuo and Li, Zitong and Wan, Zhongwei and Sun, Anlan and Zheng, Hao and Pujara, Jay},
  journal = {SSRN Electronic Journal},
  year    = {2025},
  doi     = {10.2139/ssrn.5731427},
  url     = {https://ssrn.com/abstract=5731427}
}
```

## Paper List

The sections below follow the structure of the paper. They list the 279 core primary studies and 15 prior surveys, each once, under one section: the benchmark section if the paper describes it there as a benchmark or dataset, and otherwise the section that cites it most. Within a section, papers are ordered by year. Links point to an open version where we found one, so the linked version may be a preprint of the publication named. The supporting and cognitive-science works are in [`data/corpus_groups.csv`](data/corpus_groups.csv).

## Prior Surveys

- **A Survey on Automated Fact-Checking**  
  *Guo et al.* TACL 2022. [[paper]](https://aclanthology.org/2022.tacl-1.11/)
- **A Survey of Hallucination in Large Foundation Models**  
  *Rawte et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2309.05922)
- **Cognitive Mirage: A Review of Hallucinations in Large Language Models**  
  *Ye et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2309.06794)
- **A Comprehensive Survey of Hallucination in Large Language, Image, Video and Audio Foundation Models**  
  *Sahoo et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.685/)
- **A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models**  
  *Tonmoy et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2401.01313)
- **A Survey on Hallucination in Large Vision-Language Models**  
  *Liu et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2402.00253)
- **AI Hallucinations: A Misnomer Worth Clarifying**  
  *Maleki et al.* IEEE CAI 2024. [[paper]](https://arxiv.org/abs/2401.06796)
- **Survey of Hallucination in Natural Language Generation**  
  *Ji et al.* ACM Computing Surveys 2024. [[paper]](https://arxiv.org/abs/2202.03629)
- **A Survey of Automatic Hallucination Evaluation on Natural Language Generation**  
  *Qi et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2404.12041)
- **A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions**  
  *Huang et al.* ACM TOIS 2025. [[paper]](https://arxiv.org/abs/2311.05232)
- **Can We Trust AI Doctors? A Survey of Medical Hallucination in Large Language and Large Vision-Language Models**  
  *Zhu et al.* ACL Findings 2025. [[paper]](https://aclanthology.org/2025.findings-acl.350/)
- **Comprehensive Review of AI Hallucinations: Impacts and Mitigation Strategies for Financial and Business Applications**  
  *Joshi* International Journal of Computer Applications Technology and Research 2025. [[paper]](https://www.preprints.org/manuscript/202505.1405)
- **Hallucination of Multimodal Large Language Models: A Survey**  
  *Bai et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2404.18930)
- **Hallucinations of Large Multimodal Models: Problem and Countermeasures**  
  *Sun et al.* Information Fusion 2025.
- **Siren’s Song in the AI Ocean: A Survey on Hallucination in Large Language Models**  
  *Zhang et al.* Computational Linguistics 2025. [[paper]](https://aclanthology.org/2025.cl-4.9/)

## Introduction

- **Knowledge Injection to Counter Large Language Model (LLM) Hallucination**  
  *Martino et al.* ESWC 2023. [[paper]](https://link.springer.com/10.1007/978-3-031-43458-7_34)
- **LLM Lies: Hallucinations are not Bugs, but Features as Adversarial Examples**  
  *Yao et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.01469)
- **Towards Mitigating LLM Hallucination via Self Reflection**  
  *Ji et al.* EMNLP Findings 2023. [[paper]](https://aclanthology.org/2023.findings-emnlp.123/)
- **Hallucinations in Legal Practice: A Comparative Case Law Analysis**  
  *Munir* Int'l J.L. Ethics Tech. 2025.
- **Investigating VLM Hallucination from a Cognitive Psychology Perspective: A First Step toward Interpretation with Intriguing Observations**  
  *Liu et al.* CVPR 2026. [[paper]](https://arxiv.org/abs/2507.03123)

## Cognitive-Inspired Taxonomy

- **ClashEval: Quantifying the Tug-of-War Between an LLM’s Internal Prior and External Evidence**  
  *Wu et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2404.10198)
- **DiaHalu: A Dialogue-level Hallucination Evaluation Benchmark for Large Language Models**  
  *Chen et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.529/)
- **Hallucination is Inevitable: An Innate Limitation of Large Language Models**  
  *Xu et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2401.11817)
- **The Illusion-Illusion: Vision Language Models See Illusions Where There Are None**  
  *Ullman* arXiv 2024. [[paper]](https://arxiv.org/abs/2412.18613)
- **Towards Understanding Sycophancy in Language Models**  
  *Sharma et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2310.13548)
- **Have the VLMs Lost Confidence? A Study of Sycophancy in VLMs**  
  *Li et al.* ICLR 2025. [[paper]](https://arxiv.org/abs/2410.11302)

## Hallucinations Across Modalities

### LLMs

- **Deficiency of Large Language Models in Finance: An Empirical Examination of Hallucination**  
  *Kang and Liu* arXiv 2023. [[paper]](https://arxiv.org/abs/2311.15548)
- **Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting**  
  *Turpin et al.* NeurIPS 2023. [[paper]](https://arxiv.org/abs/2305.04388)
- **Generalization Bias in Large Language Model Summarization of Scientific Research**  
  *Peters and Chin-Yee* Royal Society Open Science 2025. [[paper]](https://arxiv.org/abs/2504.00025)
- **Hallucination-free? Assessing the Reliability of Leading AI Legal Research Tools**  
  *Magesh et al.* Journal of Empirical Legal Studies 2025. [[paper]](https://arxiv.org/abs/2405.20362)
- **Medical Hallucinations in Foundation Models and their Impact on Healthcare**  
  *Kim et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2503.05777)
- **Evaluating Large Language Models for Accuracy Incentivizes Hallucinations**  
  *Kalai et al.* Nature 2026. [[paper]](https://doi.org/10.1038/s41586-026-10549-w)
- **MedHalu: Hallucinations in Responses to Healthcare Queries by Large Language Models**  
  *Agarwal et al.* ICWSM 2026. [[paper]](https://arxiv.org/abs/2409.19492)

### VLMs

- **Evaluating and Analyzing Relationship Hallucinations in Large Vision-Language Models**  
  *Wu et al.* ICML 2024. [[paper]](https://arxiv.org/abs/2406.16449)

### Video-Language Models

- **Vista-LLaMA: Reducing Hallucination in Video Language Models via Equal Distance to Visual Tokens**  
  *Ma et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2312.08870)
- **Hallucination Reduction in Video-Language Models via Hierarchical Multimodal Consistency**  
  *Dang et al.* IJCAI 2025. [[paper]](https://www.ijcai.org/proceedings/2025/1019)
- **Exploring Hallucination of Large Multimodal Models in Video Understanding: Benchmark, Analysis and Mitigation**  
  *Gao et al.* TACL 2026. [[paper]](https://aclanthology.org/2026.tacl-1.116/)

### Audio-Language Models

- **On the Audio Hallucinations in Large Audio-Video Language Models**  
  *Nishimura et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2401.09774)

### Omni-Modal Models

- **SVHalluc: Benchmarking Speech-Vision Hallucination in Audio-Visual Large Language Models**  
  *Zhang et al.* CVPR 2026. [[paper]](https://arxiv.org/abs/2606.02642)
- **When Eyes and Ears Disagree: Can MLLMs Discern Audio-Visual Confusion?**  
  *Ye et al.* AAAI 2026. [[paper]](https://arxiv.org/abs/2511.10059)

## Hallucination Causes

### Causes: Data

- **Mitigating Hallucination in Visual Language Models with Visual Supervision**  
  *Chen et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2311.16479)
- **HalluciDoctor: Mitigating Hallucinatory Toxicity in Visual Instruction Data**  
  *Yu et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2311.13614)
- **Mitigating Hallucination in Large Multi-Modal Models via Robust Instruction Tuning**  
  *Liu et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2306.14565)
- **Visually Dehallucinative Instruction Generation**  
  *Cha et al.* ICASSP 2024. [[paper]](https://arxiv.org/abs/2402.08348)
- **VL-Uncertainty: Detecting Hallucination in Large Vision-Language Model via Uncertainty Estimation**  
  *Zhang et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2411.11919)

### Causes: Model

- **Understanding and Evaluating Hallucinations in 3D Visual Language Models**  
  *Peng et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2502.15888)

### Causes: Training

- **Discovering Language Model Behaviors with Model-Written Evaluations**  
  *Perez et al.* ACL Findings 2023. [[paper]](https://aclanthology.org/2023.findings-acl.847/)
- **Question Decomposition Improves the Faithfulness of Model-Generated Reasoning**  
  *Radhakrishnan et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2307.11768)
- **Simple Synthetic Data Reduces Sycophancy in Large Language Models**  
  *Wei et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2308.03958)
- **Mitigating Open-Vocabulary Caption Hallucinations**  
  *Ben-Kish et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.1263/)

### Causes: Inference

- **How Language Model Hallucinations Can Snowball**  
  *Zhang et al.* ICML 2024. [[paper]](https://arxiv.org/abs/2305.13534)
- **OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation**  
  *Huang et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2311.17911)
- **Attention Hijackers: Detect and Disentangle Attention Hijacking in LVLMs for Hallucination Mitigation**  
  *Chen et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2503.08216)
- **Don’t Miss the Forest for the Trees: Attentional Vision Calibration for Large Vision Language Models**  
  *Woo et al.* ACL Findings 2025. [[paper]](https://aclanthology.org/2025.findings-acl.99/)
- **Hallucinatory Image Tokens: A Training-Free EAZY Approach to Detecting and Mitigating Object Hallucinations in LVLMs**  
  *Che et al.* ICCV 2025. [[paper]](https://arxiv.org/abs/2503.07772)
- **Reducing Hallucinations in Large Vision-Language Models via Latent Space Steering**  
  *Liu et al.* ICLR 2025. [[paper]](https://arxiv.org/abs/2410.15778)

## Hallucination Detection

### Factuality Detection in LLMs

- **Emergent: a novel data-set for stance classification**  
  *Ferreira and Vlachos* NAACL 2016. [[paper]](https://aclanthology.org/N16-1138/)
- **DeClarE: Debunking Fake News and False Claims using Evidence-Aware Deep Learning**  
  *Popat et al.* EMNLP 2018. [[paper]](https://aclanthology.org/D18-1003/)
- **FEVER: a Large-scale Dataset for Fact Extraction and VERification**  
  *Thorne et al.* NAACL 2018. [[paper]](https://aclanthology.org/N18-1074/)
- **A Richly Annotated Corpus for Different Tasks in Automated Fact-Checking**  
  *Hanselowski et al.* CoNLL 2019. [[paper]](https://aclanthology.org/K19-1046/)
- **MultiFC: A Real-World Multi-Domain Dataset for Evidence-Based Fact Checking of Claims**  
  *Augenstein et al.* EMNLP-IJCNLP 2019. [[paper]](https://aclanthology.org/D19-1475/)
- **Generating Literal and Implied Subquestions to Fact-check Complex Claims**  
  *Chen et al.* EMNLP 2022. [[paper]](https://aclanthology.org/2022.emnlp-main.229/)
- **Towards Improving Faithfulness in Abstractive Summarization**  
  *Chen et al.* NeurIPS 2022. [[paper]](https://arxiv.org/abs/2210.01877)
- **A Stitch in Time Saves Nine: Detecting and Mitigating Hallucinations of LLMs by Validating Low-Confidence Generation**  
  *Varshney et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2307.03987)
- **Hallucination Detection: Robustly Discerning Reliable Answers in Large Language Models**  
  *Chen et al.* CIKM 2023. [[paper]](https://arxiv.org/abs/2407.04121)
- **LM vs LM: Detecting Factual Errors via Cross Examination**  
  *Cohen et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.778/)
- **Retrieving Supporting Evidence for LLMs Generated Answers**  
  *Huo et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2306.13781)
- **Accountable and Explainable Methods for Complex Reasoning over Text**  
  *Atanasova* Springer 2024. [[paper]](https://arxiv.org/abs/2211.04946)
- **Credible, Unreliable or Leaked?: Evidence Verification for Enhanced Automated Fact-Checking**  
  *Chrysidis et al.* MAD Workshop 2024. [[paper]](https://arxiv.org/abs/2404.18971)
- **Detecting Hallucinations in Large Language Models Using Semantic Entropy**  
  *Farquhar et al.* Nature 2024. [[paper]](https://www.nature.com/articles/s41586-024-07421-0)
- **Do Androids Know They’re Only Dreaming of Electric Sheep?**  
  *CH-Wang et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.260/)
- **Do LLMs Know About Hallucination? An Empirical Investigation of LLM's Hidden States**  
  *Duan et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2402.09733)
- **Enhancing Language Model Factuality via Activation-Based Confidence Calibration and Guided Decoding**  
  *Liu et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.583/)
- **GraphEval: A Knowledge-Graph Based LLM Hallucination Evaluation Framework**  
  *Sansford et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2407.10793)
- **HaloScope: Harnessing Unlabeled LLM Generations for Hallucination Detection**  
  *Du et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2409.17504)
- **HILL: A Hallucination Identifier for Large Language Models**  
  *Leiser et al.* CHI 2024. [[paper]](https://arxiv.org/abs/2403.06710)
- **INSIDE: LLMs' Internal States Retain the Power of Hallucination Detection**  
  *Chen et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2402.03744)
- **InterrogateLLM: Zero-Resource Hallucination Detection in LLM-Generated Answers**  
  *Yehuda et al.* ACL 2024. [[paper]](https://aclanthology.org/2024.acl-long.506/)
- **Knowing What LLMs DO NOT Know: A Simple Yet Effective Self-Detection Method**  
  *Zhao et al.* NAACL 2024. [[paper]](https://aclanthology.org/2024.naacl-long.390/)
- **KoLA: Carefully Benchmarking World Knowledge of Large Language Models**  
  *Yu et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2306.09296)
- **Layer Importance and Hallucination Analysis in Large Language Models via Enhanced Activation Variance-Sparsity**  
  *Song et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2411.10069)
- **LLM-check: Investigating Detection of Hallucinations in Large Language Models**  
  *Sriramanan et al.* NeurIPS 2024. [[paper]](https://proceedings.neurips.cc/paper_files/paper/2024/hash/3c1e1fdf305195cd620c118aaa9717ad-Abstract.html)
- **Long-form Factuality in Large Language Models**  
  *Wei et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2403.18802)
- **On Early Detection of Hallucinations in Factual Question Answering**  
  *Snyder et al.* KDD 2024. [[paper]](https://arxiv.org/abs/2312.14183)
- **PoLLMgraph: Unraveling Hallucinations in Large Language Models via State Transition Dynamics**  
  *Zhu et al.* NAACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-naacl.294/)
- **Self-contradictory Hallucinations of Large Language Models: Evaluation, Detection and Mitigation**  
  *Mündler et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2305.15852)
- **Unsupervised Real-Time Hallucination Detection based on the Internal States of Large Language Models**  
  *Su et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.854/)
- **Zero-Resource Hallucination Prevention for Large Language Models**  
  *Luo et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.204/)
- **A Probabilistic Framework for LLM Hallucination Detection via Belief Tree Propagation**  
  *Hou et al.* NAACL 2025. [[paper]](https://aclanthology.org/2025.naacl-long.158/)
- **Developing a Reliable, Fast, General-Purpose Hallucination Detection and Mitigation Service**  
  *Wang et al.* NAACL Industry Track 2025. [[paper]](https://aclanthology.org/2025.naacl-industry.72/)
- **FACTCHECKMATE: Preemptively Detecting and Mitigating Hallucinations in LMs**  
  *Alnuhait et al.* EMNLP Findings 2025. [[paper]](https://aclanthology.org/2025.findings-emnlp.663/)
- **FACTOID: FACtual enTailment fOr hallucInation Detection**  
  *Rawte et al.* TrustNLP 2025. [[paper]](https://aclanthology.org/2025.trustnlp-main.38/)
- **FacTool: Factuality Detection in Generative AI -- A Tool Augmented Framework for Multi-Task and Multi-Domain Scenarios**  
  *Chern et al.* COLM 2025. [[paper]](https://arxiv.org/abs/2307.13528)
- **FG-PRM: Fine-grained Hallucination Detection and Mitigation in Language Model Mathematical Reasoning**  
  *Li et al.* EMNLP Findings 2025. [[paper]](https://aclanthology.org/2025.findings-emnlp.228/)
- **HalluShift: Measuring Distribution Shifts towards Hallucination Detection in LLMs**  
  *Dasgupta et al.* IJCNN 2025. [[paper]](https://arxiv.org/abs/2504.09482)
- **Hybrid Fact-Checking that Integrates Knowledge Graphs, Large Language Models, and Search-Based Retrieval Agents Improves Interpretable Claim Verification**  
  *Kolli et al.* WiNLP 2025. [[paper]](https://aclanthology.org/2025.winlp-main.19/)
- **SelfCheckAgent: Zero-resource Hallucination Detection in Generative Large Language Models**  
  *Muhammed et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2502.01812)
- **Towards Detecting LLMs Hallucination via Markov Chain-Based Multi-Agent Debate Framework**  
  *Sun et al.* ICASSP 2025. [[paper]](https://arxiv.org/abs/2406.03075)
- **Truth-O-Meter: Collaborating with LLM in Fighting its Hallucinations**  
  *Galitsky* Interdependent Human-Machine Teams 2025. [[paper]](https://www.preprints.org/manuscript/202307.1723)
- **Efficient Hallucination Detection: Adaptive Bayesian Estimation of Semantic Entropy with Guided Semantic Exploration**  
  *Sun et al.* AAAI 2026. [[paper]](https://arxiv.org/abs/2603.22812)
- **Hallucination Detection in LLMs with Topological Divergence on Attention Graphs**  
  *Bazarova et al.* ACL 2026. [[paper]](https://aclanthology.org/2026.acl-long.704/)

### Faithfulness Detection in LLMs

- **Assessing The Factual Accuracy of Generated Text**  
  *Goodrich et al.* KDD 2019. [[paper]](https://dl.acm.org/doi/10.1145/3292500.3330955)
- **Handling Divergent Reference Texts when Evaluating Table-to-Text Generation**  
  *Dhingra et al.* ACL 2019. [[paper]](https://aclanthology.org/P19-1483/)
- **Revisiting Challenges in Data-to-Text Generation with Fact Grounding**  
  *Wang* INLG 2019. [[paper]](https://aclanthology.org/W19-8639/)
- **Asking and Answering Questions to Evaluate the Factual Consistency of Summaries**  
  *Wang et al.* ACL 2020. [[paper]](https://aclanthology.org/2020.acl-main.450/)
- **Evaluating Factuality in Generation with Dependency-level Entailment**  
  *Goyal and Durrett* EMNLP Findings 2020. [[paper]](https://aclanthology.org/2020.findings-emnlp.322/)
- **Evaluating the Factual Consistency of Abstractive Text Summarization**  
  *Kryscinski et al.* EMNLP 2020. [[paper]](https://aclanthology.org/2020.emnlp-main.750/)
- **Towards Faithful Neural Table-to-Text Generation with Content-Matching Constraints**  
  *Wang et al.* ACL 2020. [[paper]](https://aclanthology.org/2020.acl-main.101/)
- **Entity-level Factual Consistency of Abstractive Text Summarization**  
  *Nan et al.* EACL 2021. [[paper]](https://aclanthology.org/2021.eacl-main.235/)
- **On Hallucination and Predictive Uncertainty in Conditional Language Generation**  
  *Xiao and Wang* EACL 2021. [[paper]](https://aclanthology.org/2021.eacl-main.236/)
- **QuestEval: Summarization Asks for Fact-based Evaluation**  
  *Scialom et al.* EMNLP 2021. [[paper]](https://aclanthology.org/2021.emnlp-main.529/)
- **Retrieval Augmentation Reduces Hallucination in Conversation**  
  *Shuster et al.* EMNLP Findings 2021. [[paper]](https://aclanthology.org/2021.findings-emnlp.320/)
- **Towards Faithfulness in Open Domain Table-to-Text Generation from an Entity-Centric View**  
  *Liu et al.* AAAI 2021. [[paper]](https://arxiv.org/abs/2102.08585)
- **QAFactEval: Improved QA-Based Factual Consistency Evaluation for Summarization**  
  *Fabbri et al.* NAACL 2022. [[paper]](https://aclanthology.org/2022.naacl-main.187/)
- **SummaC: Re-Visiting NLI-based Models for Inconsistency Detection in Summarization**  
  *Laban et al.* TACL 2022. [[paper]](https://aclanthology.org/2022.tacl-1.10/)
- **AlignScore: Evaluating Factual Consistency with A Unified Alignment Function**  
  *Zha et al.* ACL 2023. [[paper]](https://aclanthology.org/2023.acl-long.634/)
- **Hallucinations in Large Multilingual Translation Models**  
  *Guerreiro et al.* TACL 2023. [[paper]](https://aclanthology.org/2023.tacl-1.85/)
- **Looking for a Needle in a Haystack: A Comprehensive Study of Hallucinations in Neural Machine Translation**  
  *Guerreiro et al.* EACL 2023. [[paper]](https://aclanthology.org/2023.eacl-main.75/)
- **Do Language Models Know When They’re Hallucinating References?**  
  *Agrawal et al.* EACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-eacl.62/)
- **FactAlign: Fact-Level Hallucination Detection and Classification Through Knowledge Graph Alignment**  
  *Rashad et al.* TrustNLP 2024. [[paper]](https://aclanthology.org/2024.trustnlp-1.8/)
- **Improving Faithfulness of Large Language Models in Summarization via Sliding Generation and Self-Consistency**  
  *Li et al.* LREC-COLING 2024. [[paper]](https://aclanthology.org/2024.lrec-main.771/)
- **Knowledge-Centric Hallucination Detection**  
  *Hu et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.395/)
- **ETF: An Entity Tracing Framework for Hallucination Detection in Code Summaries**  
  *Maharaj et al.* ACL 2025. [[paper]](https://aclanthology.org/2025.acl-long.1480/)
- **Detecting Contextual Hallucinations in LLMs with Frequency-Aware Attention**  
  *Qi et al.* arXiv 2026. [[paper]](https://arxiv.org/abs/2602.18145)

### Detection in VLMs

- **Pre-Training Multimodal Hallucination Detectors with Corrupted Grounding Data**  
  *Whitehead et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2409.00238)
- **RadFlag: A Black-Box Hallucination Detection Method for Medical Vision Language Models**  
  *Zhang et al.* ML4H 2024. [[paper]](https://arxiv.org/abs/2411.00299)
- **Reference-free Hallucination Detection for Large Vision-Language Models**  
  *Li et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.262/)
- **Unified Hallucination Detection for Multimodal Large Language Models**  
  *Chen et al.* ACL 2024. [[paper]](https://aclanthology.org/2024.acl-long.178/)
- **Seeing is Believing: Rich-Context Hallucination Detection for MLLMs via Backward Visual Grounding**  
  *Guo et al.* AAAI 2026. [[paper]](https://arxiv.org/abs/2511.12140)

### Detection in MLLMs

- **EMScore: Evaluating Video Captioning via Coarse-Grained and Fine-Grained Embedding Matching**  
  *Shi et al.* CVPR 2022. [[paper]](https://arxiv.org/abs/2111.08919)
- **Sora Detector: A Unified Hallucination Detection for Large Text-to-Video Models**  
  *Chu et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2405.04180)
- **Understanding Sounds, Missing the Questions: The Challenge of Object Hallucination in Large Audio-Language Models**  
  *Kuan et al.* Interspeech 2024. [[paper]](https://arxiv.org/abs/2406.08402)
- **Detecting and Mitigating Insertion Hallucination in Video-to-Audio Generation**  
  *Chen et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2510.08078)
- **Hallucination Localization in Video Captioning**  
  *Nakada et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2510.25225)
- **MESH-Understanding Videos Like Human: Measuring Hallucinations in Large Video Models**  
  *Yang et al.* ACM MM 2025. [[paper]](https://arxiv.org/abs/2509.08538)

## Hallucination Benchmarks

### Evaluation Benchmarks for LLMs

- **Factuality Enhanced Language Models for Open-Ended Text Generation**  
  *Lee et al.* NeurIPS 2022. [[paper]](https://arxiv.org/abs/2206.04624)
- **TruthfulQA: Measuring How Models Mimic Human Falsehoods**  
  *Lin et al.* ACL 2022. [[paper]](https://aclanthology.org/2022.acl-long.229/)
- **Evaluating Hallucinations in Chinese Large Language Models**  
  *Cheng et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.03368)
- **Med-HALT: Medical Domain Hallucination Test for Large Language Models**  
  *Pal et al.* CoNLL 2023. [[paper]](https://aclanthology.org/2023.conll-1.21/)
- **The Troubling Emergence of Hallucination in Large Language Models - An Extensive Definition, Quantification, and Prescriptive Remediations**  
  *Rawte et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.155/)
- **ERBench: An Entity-Relationship Based Automatically Verifiable Hallucination Benchmark for Large Language Models**  
  *Oh et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2403.05266)
- **FreshLLMs: Refreshing Large Language Models with Search Engine Augmentation**  
  *Vu et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.813/)
- **Generating Benchmarks for Factuality Evaluation of Language Models**  
  *Muhlgay et al.* EACL 2024. [[paper]](https://aclanthology.org/2024.eacl-long.4/)
- **RAGBench: Explainable Benchmark for Retrieval-Augmented Generation Systems**  
  *Friel et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2407.11005)
- **THaMES: An End-to-End Tool for Hallucination Mitigation and Evaluation in Large Language Models**  
  *Liang et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2409.11353)
- **WildHallucinations: Evaluating Long-Form Factuality in LLMs with Real-World Entity Queries**  
  *Zhao et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2407.17468)
- **A Scalable Framework for Evaluating Multiple Language Models through Cross-Domain Generation and Hallucination Detection**  
  *Chakraborty et al.* Scientific Reports 2025.
- **FactBench: A Dynamic Benchmark for In-the-Wild Language Model Factuality Evaluation**  
  *Fatahi Bayat et al.* ACL 2025. [[paper]](https://aclanthology.org/2025.acl-long.1587/)
- **FaithBench: A Diverse Hallucination Benchmark for Summarization by Modern LLMs**  
  *Bao et al.* NAACL 2025. [[paper]](https://aclanthology.org/2025.naacl-short.38/)
- **HalluLens: LLM Hallucination Benchmark**  
  *Bang et al.* ACL 2025. [[paper]](https://aclanthology.org/2025.acl-long.1176/)
- **KGHaluBench: A Knowledge Graph-Based Hallucination Benchmark for Evaluating the Breadth and Depth of LLM Knowledge**  
  *Robertson et al.* EACL Findings 2026. [[paper]](https://aclanthology.org/2026.findings-eacl.206/)

### Detection Benchmarks for LLMs

- **“Liar, Liar Pants on Fire”: A New Benchmark Dataset for Fake News Detection**  
  *Wang* ACL 2017. [[paper]](https://aclanthology.org/P17-2067/)
- **TabFact: A Large-Scale Dataset for Table-Based Fact Verification**  
  *Chen et al.* ICLR 2020. [[paper]](https://arxiv.org/abs/1909.02164)
- **A Token-level Reference-free Hallucination Detection Benchmark for Free-form Text Generation**  
  *Liu et al.* ACL 2022. [[paper]](https://aclanthology.org/2022.acl-long.464/)
- **A New Benchmark and Reverse Validation Method for Passage-level Hallucination Detection**  
  *Yang et al.* EMNLP Findings 2023. [[paper]](https://aclanthology.org/2023.findings-emnlp.256/)
- **ChainPoll: A high efficacy method for LLM hallucination detection**  
  *Friel and Sanyal* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.18344)
- **DelucionQA: Detecting Hallucinations in Domain-specific Question Answering**  
  *Sadat et al.* EMNLP Findings 2023. [[paper]](https://aclanthology.org/2023.findings-emnlp.59/)
- **FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation**  
  *Min et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.741/)
- **Fast and Accurate Factual Inconsistency Detection Over Long Documents**  
  *Lattimer et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.105/)
- **FELM: Benchmarking Factuality Evaluation of Large Language Models**  
  *Zhao et al.* NeurIPS 2023. [[paper]](https://arxiv.org/abs/2310.00741)
- **HalOmi: A Manually Annotated Benchmark for Multilingual Hallucination and Omission Detection in Machine Translation**  
  *Dale et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.42/)
- **HaluEval: A Large-Scale Hallucination Evaluation Benchmark for Large Language Models**  
  *Li et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.397/)
- **SAC^3: Reliable Hallucination Detection in Black-Box Language Models via Semantic-aware Cross-check Consistency**  
  *Zhang et al.* EMNLP Findings 2023. [[paper]](https://aclanthology.org/2023.findings-emnlp.1032/)
- **SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection for Generative Large Language Models**  
  *Manakul et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.557/)
- **BAMBOO: A Comprehensive Benchmark for Evaluating Long Text Modeling Capacities of Large Language Models**  
  *Dong et al.* LREC-COLING 2024. [[paper]](https://aclanthology.org/2024.lrec-main.188/)
- **Comparing Hallucination Detection Metrics for Multilingual Generation**  
  *Kang et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2402.10496)
- **FactCHD: Benchmarking Fact-Conflicting Hallucination Detection**  
  *Chen et al.* IJCAI 2024. [[paper]](https://arxiv.org/abs/2310.12086)
- **Factcheck-Bench: Fine-Grained Evaluation Benchmark for Automatic Fact-checkers**  
  *Wang et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.830/)
- **Fine-grained Hallucination Detection and Editing for Language Models**  
  *Mishra et al.* COLM 2024. [[paper]](https://arxiv.org/abs/2401.06855)
- **HalluDial: A Large-Scale Benchmark for Automatic Dialogue-Level Hallucination Evaluation**  
  *Luo et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2406.07070)
- **When Models Lie, We Learn: Multilingual Span-Level Hallucination Detection with PsiloQA**  
  *Rykov et al.* EMNLP Findings 2025. [[paper]](https://aclanthology.org/2025.findings-emnlp.626/)
- **AutoHall: Automated Factuality Hallucination Dataset Generation for Large Language Models**  
  *Cao et al.* IEEE TASLP 2026. [[paper]](https://arxiv.org/abs/2310.00259)

### Benchmarks for VLMs

- **Object Hallucination in Image Captioning**  
  *Rohrbach et al.* EMNLP 2018. [[paper]](https://aclanthology.org/D18-1437/)
- **AMBER: An LLM-Free Multi-Dimensional Benchmark for MLLMs Hallucination Evaluation**  
  *Wang et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2311.07397)
- **CIEM: Contrastive Instruction Evaluation Method for Better Instruction Tuning**  
  *Hu et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2309.02301)
- **Evaluating Object Hallucination in Large Vision-Language Models**  
  *Li et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.20/)
- **Evaluation and Analysis of Hallucination in Large Vision-Language Models**  
  *Wang et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2308.15126)
- **Aligning Large Multimodal Models with Factually Augmented RLHF**  
  *Sun et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.775/)
- **Hal-Eval: A Universal and Fine-grained Hallucination Evaluation Framework for Large Vision Language Models**  
  *Jiang et al.* ACM MM 2024. [[paper]](https://arxiv.org/abs/2402.15721)
- **HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models**  
  *Guan et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2310.14566)
- **The Instinctive Bias: Spurious Images lead to Illusion in MLLMs**  
  *Han et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.904/)
- **ChartHal: A Fine-grained Framework Evaluating Hallucination of Large Vision Language Models in Chart Understanding**  
  *Wang et al.* IJCNLP-AACL Findings 2026. [[paper]](https://aclanthology.org/2026.findings-aacl.88/)

### Benchmarks for MLLMs

- **Models See Hallucinations: Evaluating the Factuality in Video Captioning**  
  *Liu and Wan* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.723/)
- **EventHallusion: Diagnosing Event Hallucinations in Video LLMs**  
  *Zhang et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2409.16597)
- **VideoHallucer: Evaluating Intrinsic and Extrinsic Hallucinations in Large Video-Language Models**  
  *Wang et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2406.16338)
- **AudioTrust: Benchmarking the Multifaceted Trustworthiness of Audio Large Language Models**  
  *Li et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2505.16211)
- **AVHBench: A Cross-Modal Hallucination Benchmark for Audio-Visual Large Language Models**  
  *Sung-Bin et al.* ICLR 2025. [[paper]](https://arxiv.org/abs/2410.18325)
- **Can Large Audio-Language Models Truly Hear? Tackling Hallucinations with Multi-Task Assessment and Stepwise Audio Reasoning**  
  *Kuan and Lee* ICASSP 2025. [[paper]](https://arxiv.org/abs/2410.16130)
- **ELV-Halluc: Benchmarking Semantic Aggregation Hallucinations in Long Video Understanding**  
  *Lu et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2508.21496)
- **NOAH: Benchmarking Narrative Prior Driven Hallucination and Omission in Video Large Language Models**  
  *Lee et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2511.06475)
- **ViBe: A Text-to-Video Benchmark for Evaluating Hallucination in Large Multimodal Models**  
  *Rawte et al.* TrustNLP 2025. [[paper]](https://aclanthology.org/2025.trustnlp-main.15/)
- **VidHalluc: Evaluating Temporal Hallucinations in Multimodal Large Language Models for Video Understanding**  
  *Li et al.* CVPR 2025. [[paper]](https://arxiv.org/abs/2412.03735)
- **Hallucination Benchmark for Speech Foundation Models**  
  *Koudounas et al.* Interspeech 2026. [[paper]](https://arxiv.org/abs/2510.16567)
- **The Curse of Multi-Modalities: Evaluating Hallucinations of Large Multimodal Models across Language, Visual, and Audio**  
  *Leng et al.* NeurIPS 2026. [[paper]](https://arxiv.org/abs/2410.12787)
- **VideoHallu: Evaluating and Mitigating Multi-Modal Hallucinations on Synthetic Video Understanding**  
  *Li et al.* NeurIPS 2026. [[paper]](https://arxiv.org/abs/2505.01481)

### Sources of Reported Results

- **THRONE: An Object-based Hallucination Benchmark for the Free-form Generations of Large Vision-Language Models**  
  *Kaul et al.* CVPR 2024. [[paper]](https://doi.org/10.1109/CVPR52733.2024.02571)
- **Benchmarking LLM Faithfulness in RAG with Evolving Leaderboards**  
  *Tamber et al.* EMNLP Industry Track 2025. [[paper]](https://aclanthology.org/2025.emnlp-industry.54/)
- **GraphThinker: Reinforcing Temporally Grounded Video Reasoning with Event Graph Thinking**  
  *Cheng et al.* arXiv 2026. [[paper]](https://arxiv.org/abs/2602.17555)
- **OmniDPO: A Preference Optimization Framework to Address Omni-Modal Hallucination**  
  *Chen et al.* AAAI 2026. [[paper]](https://arxiv.org/abs/2509.00723)
- **Reasoning Models Hallucinate More: Factuality-Aware Reinforcement Learning for Large Reasoning Models**  
  *Li and Ng* NeurIPS 2026. [[paper]](https://arxiv.org/abs/2505.24630)
- **Relaxing Anchor-Frame Dominance for Mitigating Hallucinations in Video Large Language Models**  
  *Liu et al.* arXiv 2026. [[paper]](https://arxiv.org/abs/2604.12582)
- **SEASON: Mitigating Temporal Hallucination in Video Large Language Models via Self-Diagnostic Contrastive Decoding**  
  *Wu et al.* CVPR 2026. [[paper]](https://arxiv.org/abs/2512.04643)

## Hallucination Mitigation

### LLMs: Data

- **CLIFF: Contrastive Learning for Improving Faithfulness and Factuality in Abstractive Summarization**  
  *Cao and Wang* EMNLP 2021. [[paper]](https://aclanthology.org/2021.emnlp-main.532/)
- **Counterfactual Data Augmentation Improves Factuality of Abstractive Summarization**  
  *Rajagopal et al.* arXiv 2022. [[paper]](https://arxiv.org/abs/2205.12416)
- **Contrastive Learning Reduces Hallucination in Conversations**  
  *Sun et al.* AAAI 2023. [[paper]](https://ojs.aaai.org/index.php/AAAI/article/view/26596)
- **Detecting and Mitigating the Ungrounded Hallucinations in Text Generation by LLMs**  
  *Wei et al.* AISNS 2023. [[paper]](https://dblp.uni-trier.de/rec/conf/aisns/WeiGHZZJL23.html)
- **Chain-of-Knowledge: Grounding Large Language Models via Dynamic Knowledge Adapting over Heterogeneous Sources**  
  *Li et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2305.13269)
- **Does Fine-Tuning LLMs on New Knowledge Encourage Hallucinations?**  
  *Gekhman et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.444/)

### LLMs: Model

- **Aging with GRACE: Lifelong Model Editing with Discrete Key-Value Adaptors**  
  *Hartvigsen et al.* NeurIPS 2023. [[paper]](https://arxiv.org/abs/2211.11031)
- **Inference-Time Intervention: Eliciting Truthful Answers from a Language Model**  
  *Li et al.* NeurIPS 2023. [[paper]](https://arxiv.org/abs/2306.03341)
- **Representation Engineering: A Top-Down Approach to AI Transparency**  
  *Zou et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.01405)
- **Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection**  
  *Asai et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2310.11511)
- **Spectral Editing of Activations for Large Language Model Alignment**  
  *Qiu et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2405.09719)
- **Truth Forest: Toward Multi-Scale Truthfulness in Large Language Models through Intervention without Tuning**  
  *Chen et al.* AAAI 2024. [[paper]](https://arxiv.org/abs/2312.17484)

### LLMs: Training

- **FactPEGASUS: Factuality-Aware Pre-training and Fine-tuning for Abstractive Summarization**  
  *Wan and Bansal* NAACL 2022. [[paper]](https://aclanthology.org/2022.naacl-main.74/)
- **Hallucination Augmented Recitations for Language Models**  
  *Köksal et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2311.07424)
- **Dial BeInfo for Faithfulness: Improving Factuality of Information-Seeking Dialogue via Behavioural Fine-Tuning**  
  *Razumovskaia et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.998/)
- **Fine-tuning Language Models for Factuality**  
  *Tian et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2311.08401)
- **FLAME: Factuality-aware Alignment for Large Language Models**  
  *Lin et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2405.01525)
- **Knowledge Verification to Nip Hallucination in the Bud**  
  *Wan et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.152/)
- **R-Tuning: Instructing Large Language Models to Say ‘I Don’t Know’**  
  *Zhang et al.* NAACL 2024. [[paper]](https://aclanthology.org/2024.naacl-long.394/)
- **Teaching Language Models to Hallucinate Less with Synthetic Tasks**  
  *Jones et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2310.06827)

### LLMs: Inference

- **WebGPT: Browser-assisted question-answering with human feedback**  
  *Nakano et al.* arXiv 2021. [[paper]](https://arxiv.org/abs/2112.09332)
- **Chain of Natural Language Inference for Reducing Large Language Model Ungrounded Hallucinations**  
  *Lei et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.03951)
- **Faithful Chain-of-Thought Reasoning**  
  *Lyu et al.* IJCNLP-AACL 2023. [[paper]](https://aclanthology.org/2023.ijcnlp-main.20/)
- **KCTS: Knowledge-Constrained Tree Search Decoding with Token-Level Hallucination Detection**  
  *Choi et al.* EMNLP 2023. [[paper]](https://aclanthology.org/2023.emnlp-main.867/)
- **RARR: Researching and Revising What Language Models Say, Using Language Models**  
  *Gao et al.* ACL 2023. [[paper]](https://aclanthology.org/2023.acl-long.910/)
- **ReAct: Synergizing Reasoning and Acting in Language Models**  
  *Yao et al.* ICLR 2023. [[paper]](https://arxiv.org/abs/2210.03629)
- **Verify-and-Edit: A Knowledge-Enhanced Chain-of-Thought Framework**  
  *Zhao et al.* ACL 2023. [[paper]](https://aclanthology.org/2023.acl-long.320/)
- **Alleviating Hallucinations of Large Language Models through Induced Hallucinations**  
  *Zhang et al.* arXiv 2024. [[paper]](https://aclanthology.org/2025.findings-naacl.459/)
- **Chain-of-Verification Reduces Hallucination in Large Language Models**  
  *Dhuliawala et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.212/)
- **DoLa: Decoding by Contrasting Layers Improves Factuality in Large Language Models**  
  *Chuang et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2309.03883)
- **Gorilla: Large Language Model Connected with Massive APIs**  
  *Patil et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2305.15334)
- **Improving Factuality and Reasoning in Language Models through Multiagent Debate**  
  *Du et al.* ICML 2024. [[paper]](https://arxiv.org/abs/2305.14325)
- **Mitigating Hallucinations of Large Language Models in Medical Information Extraction via Contrastive Decoding**  
  *Xu et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.456/)
- **SH2: Self-Highlighted Hesitation Helps You Decode More Truthfully**  
  *Kai et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.260/)
- **Trusting Your Evidence: Hallucinate Less with Context-aware Decoding**  
  *Shi et al.* NAACL 2024. [[paper]](https://aclanthology.org/2024.naacl-short.69/)

### VLMs: Data

- **Detecting and Preventing Hallucinations in Large Vision Language Models**  
  *Gunjal et al.* AAAI 2024. [[paper]](https://arxiv.org/abs/2308.06394)
- **Ferret: Refer and Ground Anything Anywhere at Any Granularity**  
  *You et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2310.07704)
- **Less is More: Mitigating Multimodal Hallucination from an EOS Decision Perspective**  
  *Yue et al.* ACL 2024. [[paper]](https://aclanthology.org/2024.acl-long.633/)
- **Mitigating Fine-Grained Hallucination by Fine-Tuning Large Vision-Language Models with Caption Rewrites**  
  *Wang et al.* MMM 2024. [[paper]](https://arxiv.org/abs/2312.01701)
- **Reflective Instruction Tuning: Mitigating Hallucinations in Large Vision-Language Models**  
  *Zhang et al.* ECCV 2024. [[paper]](https://arxiv.org/abs/2407.11422)
- **VIGC: Visual Instruction Generation and Correction**  
  *Wang et al.* AAAI 2024. [[paper]](https://arxiv.org/abs/2308.12714)
- **VLFeedback: A Large-Scale AI Feedback Dataset for Large Vision-Language Models Alignment**  
  *Li et al.* EMNLP 2024. [[paper]](https://aclanthology.org/2024.emnlp-main.358/)
- **Prescribing the Right Remedy: Mitigating Hallucinations in Large Vision-Language Models via Targeted Instruction Tuning**  
  *Hu et al.* Information Sciences 2025. [[paper]](https://arxiv.org/abs/2404.10332)
- **Symmetrical Visual Contrastive Optimization: Aligning Vision-Language Models with Minimal Contrastive Images**  
  *Wu et al.* ACL 2025. [[paper]](https://aclanthology.org/2025.acl-long.1462/)

### VLMs: Model

- **HallE-Switch: Rethinking and Controlling Object Existence Hallucinations in Large Vision Language Models for Detailed Caption**  
  *Zhai et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2310.01779)
- **VCoder: Versatile Vision Encoders for Multimodal Large Language Models**  
  *Jain et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2312.14233)
- **Eagle: Enhanced Visual Grounding Minimizes Hallucinations in Instructional Multimodal Models**  
  *Villa et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2501.02699)
- **Mitigating Hallucinations in Large Vision-Language Models by Adaptively Constraining Information Flow**  
  *Bai et al.* AAAI 2025. [[paper]](https://arxiv.org/abs/2502.20750)

### VLMs: Training

- **Beyond Hallucinations: Enhancing LVLMs through Hallucination-Aware Direct Preference Optimization**  
  *Zhao et al.* arXiv 2023. [[paper]](https://arxiv.org/abs/2311.16839)
- **Aligning Modalities in Vision Large Language Models via Preference Fine-tuning**  
  *Zhou et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2402.11411)
- **CLIP-DPO: Vision-language Models as a Source of Preference for Fixing Hallucinations in LVLMs**  
  *Ouali et al.* ECCV 2024. [[paper]](https://arxiv.org/abs/2408.10433)
- **Exploiting Semantic Reconstruction to Mitigate Hallucinations in Vision-Language Models**  
  *Kim et al.* ECCV 2024. [[paper]](https://arxiv.org/abs/2403.16167)
- **Hallucination Augmented Contrastive Learning for Multimodal Large Language Model**  
  *Jiang et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2312.06968)
- **Mitigating Object Hallucination via Concentric Causal Attention**  
  *Xing et al.* NeurIPS 2024. [[paper]](https://arxiv.org/abs/2410.15926)
- **RLHF-V: Towards Trustworthy MLLMs via Behavior Alignment from Fine-grained Correctional Human Feedback**  
  *Yu et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2312.00849)
- **V-DPO: Mitigating Hallucination in Large Vision Language Models via Vision-Guided Direct Preference Optimization**  
  *Xie et al.* EMNLP Findings 2024. [[paper]](https://aclanthology.org/2024.findings-emnlp.775/)
- **Detecting and Mitigating Hallucination in Large Vision Language Models via Fine-Grained AI Feedback**  
  *Xiao et al.* AAAI 2025. [[paper]](https://arxiv.org/abs/2404.14233)
- **FGAIF: Aligning Large Vision-Language Models with Fine-grained AI Feedback**  
  *Jing and Du* TMLR 2025. [[paper]](https://arxiv.org/abs/2404.05046)
- **Mitigating Hallucinations in Large Vision-Language Models via DPO: On-Policy Data Hold the Key**  
  *Yang et al.* CVPR 2025. [[paper]](https://arxiv.org/abs/2501.09695)

### VLMs: Inference

- **Analyzing and Mitigating Object Hallucination in Large Vision-Language Models**  
  *Zhou et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2310.00754)
- **Mitigating Hallucinations in Large Vision-Language Models (LVLMs) via Language-Contrastive Decoding (LCD)**  
  *Manevich and Tsarfaty* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.359/)
- **Mitigating Hallucinations in Large Vision-Language Models with Instruction Contrastive Decoding**  
  *Wang et al.* ACL Findings 2024. [[paper]](https://aclanthology.org/2024.findings-acl.937/)
- **Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding**  
  *Leng et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2311.16922)
- **Multi-Modal Hallucination Control by Visual Information Grounding**  
  *Favero et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2403.14003)
- **RITUAL: Random Image Transformations as a Universal Anti-hallucination Lever in LVLMs**  
  *Woo et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2405.17821)
- **Seeing is Believing: Mitigating Hallucination in Large Vision-Language Models via CLIP-Guided Decoding**  
  *Deng et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2402.15300)
- **Visual Fact Checker: Enabling High-Fidelity Detailed Caption Generation**  
  *Ge et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2404.19752)
- **Volcano: Mitigating Multimodal Hallucination through Self-Feedback Guided Revision**  
  *Lee et al.* NAACL 2024. [[paper]](https://aclanthology.org/2024.naacl-long.23/)
- **Woodpecker: Hallucination Correction for Multimodal Large Language Models**  
  *Yin et al.* Science China Information Sciences 2024. [[paper]](https://arxiv.org/abs/2310.16045)
- **IBD: Alleviating Hallucinations in Large Vision-Language Models via Image-Biased Decoding**  
  *Zhu et al.* CVPR 2025. [[paper]](https://arxiv.org/abs/2402.18476)
- **Look, Compare, Decide: Alleviating Hallucination in Large Vision-Language Models via Multi-View Multi-Path Reasoning**  
  *Qu et al.* COLING 2025. [[paper]](https://aclanthology.org/2025.coling-main.299/)
- **Mitigating Object Hallucinations in Large Vision-Language Models with Assembly of Global and Local Attention**  
  *An et al.* CVPR 2025. [[paper]](https://arxiv.org/abs/2406.12718)

## Area-Specific Scenarios

### Healthcare

- **Detecting and Evaluating Medical Hallucinations in Large Vision Language Models**  
  *Chen et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2406.10185)
- **MedHallBench: A New Benchmark for Assessing Hallucination in Medical Large Language Models**  
  *Zuo and Jiang* AAAI Bridge Program 2024. [[paper]](https://arxiv.org/abs/2412.18947)
- **MedHallu: A Comprehensive Benchmark for Detecting Medical Hallucinations in Large Language Models**  
  *Pandit et al.* EMNLP 2025. [[paper]](https://aclanthology.org/2025.emnlp-main.143/)
- **Trustworthy Medical Imaging with Large Language Models: A Study of Hallucinations Across Modalities**  
  *Das et al.* ICCV 2025. [[paper]](https://arxiv.org/abs/2508.07031)
- **CareGuardAI: Context-Aware Multi-Agent Guardrails for Clinical Safety & Hallucination Mitigation in Patient-Facing LLMs**  
  *Nasarian et al.* arXiv 2026. [[paper]](https://arxiv.org/abs/2604.26959)
- **MedHallTune: An Instruction-Tuning Benchmark for Mitigating Medical Hallucination in Vision-Language Models**  
  *Yan et al.* IEEE TMI 2026. [[paper]](https://arxiv.org/abs/2502.20780)
- **Mitigating Entity Hallucinations in 3D Radiology Report Generation via Dual-Stream Alignment**  
  *Zhou et al.* AAAI 2026. [[paper]](https://ojs.aaai.org/index.php/AAAI/article/view/38379)

### Law

- **Large Legal Fictions: Profiling Legal Hallucinations in Large Language Models**  
  *Dahl et al.* Journal of Legal Analysis 2024. [[paper]](https://arxiv.org/abs/2401.01301)

### Finance

- **Hallucination-Minimized Data-to-Answer Framework for Financial Decision-Makers**  
  *Roychowdhury et al.* IEEE BigData 2023. [[paper]](https://arxiv.org/abs/2311.07592)

### Mental Health and Psychiatry

- **Careless Whisper: Speech-to-Text Hallucination Harms**  
  *Koenecke et al.* FAccT 2024. [[paper]](https://arxiv.org/abs/2402.08021)

### Other Emerging Fields

- **Do More Details Always Introduce More Hallucinations in LVLM-based Image Captioning?**  
  *Feng et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2406.12663)

## Open Challenges

- **Plausible May Not Be Faithful: Probing Object Hallucination in Vision-Language Pre-training**  
  *Dai et al.* EACL 2023. [[paper]](https://aclanthology.org/2023.eacl-main.156/)
- **The Internal State of an LLM Knows When It’s Lying**  
  *Azaria and Mitchell* EMNLP Findings 2023. [[paper]](https://aclanthology.org/2023.findings-emnlp.68/)
- **CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing**  
  *Gou et al.* ICLR 2024. [[paper]](https://arxiv.org/abs/2305.11738)
- **Evaluating the Quality of Hallucination Benchmarks for Large Vision-Language Models**  
  *Yan et al.* arXiv 2024. [[paper]](https://arxiv.org/abs/2406.17115)
- **Osprey: Pixel Understanding with Visual Instruction Tuning**  
  *Yuan et al.* CVPR 2024. [[paper]](https://arxiv.org/abs/2312.10032)
- **Do I Know This Entity? Knowledge Awareness and Hallucinations in Language Models**  
  *Ferrando et al.* ICLR 2025. [[paper]](https://arxiv.org/abs/2411.14257)
- **Evaluating Evaluation Metrics – The Mirage of Hallucination Detection**  
  *Kulkarni et al.* EMNLP Findings 2025. [[paper]](https://aclanthology.org/2025.findings-emnlp.1035/)
- **Mitigating Object Hallucinations in Large Vision-Language Models via Attention Calibration**  
  *Zhu et al.* arXiv 2025. [[paper]](https://arxiv.org/abs/2502.01969)
- **On the Biology of a Large Language Model**  
  *Lindsey et al.* Transformer Circuits Thread 2025. [[paper]](https://transformer-circuits.pub/2025/attribution-graphs/biology.html)
