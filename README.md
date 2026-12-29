# Rethinking Hallucinations in LLMs, VLMs, and MLLMs: A Cognitive-Inspired Taxonomy and Survey

[![DOI](https://img.shields.io/badge/DOI-10.2139%2Fssrn.5731427-blue)](https://dx.doi.org/10.2139/ssrn.5731427)

This repository accompanies the paper of the same name, a **structured narrative review** of hallucination in large language models (LLMs), vision-language models (VLMs), and multimodal large language models (MLLMs).

**Last update:** 2026/12/29

## Files for the revised manuscript

| File | Content | Used in |
|---|---|---|
| [`data/corpus_groups.csv`](data/corpus_groups.csv) | Every bibliography entry with its reference key, corpus group, modality (core studies), year, preprint status, and venue or source | Section 2.4 |

## Corpus at a glance

| Group | Entries |
|---|---:|
| Core primary studies | 279 |
| Prior surveys | 15 |
| Supporting works | 168 |
| Cognitive-science works | 44 |
| **Total** | **506** |

Core studies by richest input modality: 170 text, 79 image, 18 video, 6 audio, 6 omni-modal.

## Search-query templates

Queries combined one term from each of groups A and B; group C was added when targeting a specific section. The templates apply to the technical corpus, not to the cognitive-science literature.

- **A (phenomenon):** `hallucinat* OR factuality OR faithfulness OR confabulat*`
- **B (model/modality):** `"large language model" OR LLM OR "vision-language model" OR VLM OR LVLM OR "multimodal large language model" OR MLLM OR video-language OR audio-language OR "speech language model" OR omni-modal`
- **C (topic):** `detection OR evaluation OR benchmark OR mitigation OR cause OR mechanism`

