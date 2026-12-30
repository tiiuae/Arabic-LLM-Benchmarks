# Arabic LLM Benchmarks

A curated, living repository of **64 Arabic Large Language Model (LLM) evaluation benchmarks** (2020–2026), organized into a five-category capability taxonomy with verified links, accessibility tiers, and operational readiness classifications.

**Survey paper:** [Evaluating Large Language Models in Arabic Tasks: A Survey of Benchmarks, Methods, and Gaps](https://arxiv.org/abs/2510.13430) *(updated 2026 edition)*

---

## Table of Contents
* [Overview](#overview)
* [Taxonomy](#taxonomy)
  1. [Language Capabilities (10)](#language-capabilities)
  2. [Knowledge (21)](#knowledge)
     - [General Knowledge & STEM (8)](#general-knowledge--stem)
     - [Domain Knowledge (11)](#domain-knowledge)
     - [Dedicated Reasoning (2)](#dedicated-reasoning)
  3. [Culture & Dialects (17)](#culture--dialects)
  4. [Trustworthiness & Alignment (13)](#trustworthiness--alignment)
  5. [Multimodality (3)](#multimodality)
  6. [Related / Additional Resources](#related--additional-resources)
* [Readiness & Access Legend](#readiness--access-legend)
* [Contributing](#contributing)
* [Citation](#citation)

---

## <a name="overview"></a>Overview
This repository accompanies our systematic survey of **64 Arabic LLM evaluation benchmarks** (drawn from 62 unique publications and dataset registries through December 2026). We organize the landscape into five non-mutually-exclusive capability categories: **Language Capabilities**, **Knowledge**, **Culture & Dialects**, **Trustworthiness & Alignment**, and **Multimodality**. Alongside paper, dataset, and evaluation code links, each benchmark is tagged with its **Access** status (`Full`, `Data-Only`, `Partial+Code`, or `Private`) and **Readiness Tier** (`Standardized`, `Developing`, or `Exploratory/Restricted`).

---

## <a name="taxonomy"></a>Taxonomy
![Taxonomy of Arabic LLM Benchmarks](benchs_fig.png)

* **Language Capabilities (10):** Multi-task suites, task-specific NLU/NLG benchmarks, and context-based QA (RAG and tabular reasoning).
* **Knowledge (21):** General knowledge & STEM exams, specialized domain benchmarks (law, medicine, religion, poetry, finance), and dedicated general reasoning.
* **Culture & Dialects (17):** Cultural commonsense, proverbs and figurative language, multi-turn cultural dialogues, and regional/country-specific dialectal benchmarks.
* **Trustworthiness & Alignment (13):** Hallucination detection/localization, safety & guardrails, instruction following, and truthfulness.
* **Multimodality (3):** Vision/video + Arabic text benchmarks spanning cultural VQA, OCR, and step-by-step multimodal reasoning.

---

## <a name="readiness--access-legend"></a>Readiness & Access Legend
* **Access:**
  * `Full` — Public dataset + public evaluation code/framework integration (30 benchmarks).
  * `Partial + Code` — Public dev set + held-out blind test split + public evaluation platform/code (2 benchmarks: BALSAM, PALM).
  * `Data-Only` — Public dataset without a public automated evaluation repository (21 benchmarks).
  * `Private` — Neither dataset nor evaluation code publicly released (11 benchmarks).
* **Readiness Tier:** `S` = **Standardized** (22; Full reproducibility + ≥2k scale + community adoption), `D` = **Developing** (28), `E` = **Exploratory / Restricted** (14).

---

## <a name="language-capabilities"></a>1. Language Capabilities (10)
| Name | Year | Paper / Benchmark | Focus | Size | Links | Access | Readiness |
|------|------|-------------------|-------|------|-------|--------|-----------|
| TyDiQA (Ar) | 2020 | TyDi QA: A Benchmark for Information-Seeking Question Answering in Typologically Diverse Languages | Reading Comprehension | 14k | [paper](https://aclanthology.org/2020.tacl-1.30/) • [repo](https://github.com/google-research-datasets/tydiqa) | Full | S |
| ORCA | 2023 | ORCA: A Challenging Benchmark for Arabic Language Understanding | Multi-Task NLU | 588k | [paper](https://aclanthology.org/2023.findings-acl.609/) • [data](https://huggingface.co/datasets/UBC-NLP/orca) | Data-Only | D |
| Dolphin | 2023 | Dolphin: A Challenging and Diverse Benchmark for Arabic NLG | Multi-Task NLG | 2m | [paper](https://arxiv.org/abs/2305.14989) | Private | E |
| Alghafa | 2023 | AlGhafa Evaluation Benchmark for Arabic Language Models | RC, Sentiment, QA | 33.2k | [paper](https://aclanthology.org/2023.arabicnlp-1.21/) • [data](https://huggingface.co/datasets/OALL/AlGhafa-Arabic-LLM-Benchmark-Native) • [repo](https://gitlab.com/tiiuae/alghafa) | Full | S |
| LAraBench | 2024 | LAraBench: Benchmarking Arabic AI with Large Language Models | Multi-Task NLP & Speech | 296k | [paper](https://aclanthology.org/2024.eacl-long.30/) • [repo](https://github.com/qcri/LLMeBench) | Full | S |
| GAT | 2024 | A Bilingual Benchmark for Evaluating Large Language Models | Linguistic Aptitude | 0.56k | [paper](https://peerj.com/articles/cs-1893/) | Private | E |
| BALSAM | 2025 | BALSAM: A Platform for Benchmarking Arabic Large Language Models | 78-Task Instruction Suite | 52k | [paper](https://arxiv.org/abs/2507.22603) • [platform](https://benchmarks.ksaa.gov.sa/b/balsam) | Partial + Code | S |
| ALRAGE | 2025 | ALRAGE (Open Arabic LLM Leaderboard 2) | Context-Based (RAG) | 2.12k | [leaderboard](https://huggingface.co/spaces/OALL/Open-Arabic-LLM-Leaderboard) • [data](https://huggingface.co/datasets/OALL/ALRAGE) | Full | S |
| Arabic WikiTableQA | 2025 | Arabic WikiTableQA: Benchmarking Question Answering over Arabic Tables Using Large Language Models | Context-Based (Tabular) | 22k | [paper](https://doi.org/10.3390/electronics14193829) | Private | E |
| AraTable | 2026 | AraTable: Benchmarking LLMs' Reasoning and Understanding of Arabic Tabular Data | Context-Based (Tabular) | 0.6k | [paper](https://arxiv.org/abs/2507.18442) • [repo](https://github.com/rana-alshaikh/AraTable-Benchmark) | Full | D |

---

## <a name="knowledge"></a>2. Knowledge (21)

### <a name="general-knowledge--stem"></a>General Knowledge & STEM (8)
| Name | Year | Paper / Benchmark | Size | Links | Access | Readiness |
|------|------|-------------------|------|-------|--------|-----------|
| EXAMS\_ar | 2020 | EXAMS: A Multi-Subject High School Examinations Dataset for Cross-Lingual and Multilingual QA | 0.56k | [paper](https://aclanthology.org/2020.emnlp-main.438/) • [data](https://huggingface.co/datasets/OALL/Arabic_EXAMS) • [lighteval](https://github.com/huggingface/lighteval/blob/main/community_tasks/arabic_evals.py) | Full | D |
| MMLU\_ar | 2021 | Measuring Massive Multitask Language Understanding (Arabic translation) | 14.1k | [paper](https://arxiv.org/abs/2009.03300) • [data](https://huggingface.co/datasets/OALL/Arabic_MMLU) • [lighteval](https://github.com/huggingface/lighteval/blob/main/community_tasks/arabic_evals.py) | Full | S |
| ArabicMMLU | 2024 | ArabicMMLU: Assessing Massive Multitask Language Understanding in Arabic | 14.57k | [paper](https://aclanthology.org/2024.findings-acl.334/) • [data](https://huggingface.co/datasets/MBZUAI/ArabicMMLU) • [repo](https://github.com/mbzuai-nlp/ArabicMMLU) | Full | S |
| Qiyas | 2024 | The Qiyas Benchmark: Measuring ChatGPT Mathematical and Language Understanding in Arabic | 2.4k | [paper](https://arxiv.org/abs/2407.00146) | Private | E |
| AraSTEM | 2025 | AraSTEM: A Native Arabic Multiple Choice Question Benchmark for Evaluating LLMs Knowledge in STEM Subjects | 11.63k | [paper](https://arxiv.org/abs/2501.00559) | Data-Only | D |
| GATmath & GATLc | 2025 | GATmath and GATLc: Comprehensive Benchmarks for Evaluating Arabic Large Language Models | 16k | [paper](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0329129) • [data](https://www.kaggle.com/datasets/c1adf50de06a2d0ecce0141840f602d4de7d838e81224d9a7fc2af4f357e216c) | Data-Only | D |
| 3LM | 2025 | 3LM: Bridging Arabic, STEM, and Code through Benchmarking | 3.1k | [paper](https://arxiv.org/abs/2507.15850) • [data](https://huggingface.co/collections/tiiuae/3lm-arabic-benchmark-687de9629072871e702d35e1) • [repo](https://github.com/tiiuae/3LM-benchmark) | Full | S |
| AraEval | 2025 | AraEval: An Arabic Multi-Task Evaluation Suite for Large Language Models | 24.3k | [paper](https://aclanthology.org/2025.emnlp-main.1679/) | Data-Only | D |

### <a name="domain-knowledge"></a>Domain Knowledge (11)
| Name | Year | Paper / Benchmark | Domain | Size | Links | Access | Readiness |
|------|------|-------------------|--------|------|-------|--------|-----------|
| ArabLegalEval | 2024 | ArabLegalEval: A Multitask Benchmark for Assessing Arabic Legal Knowledge in LLMs | Law | 26.4k | [paper](https://arxiv.org/abs/2408.07983) • [repo](https://github.com/Thiqah/ArabLegalEval) | Full | S |
| AraMed | 2024 | AraMed: Arabic Medical Question Answering using Pretrained Transformer Language Models | Medical | 270k | [paper](https://aclanthology.org/2024.osact-1.6/) | Private | E |
| Fann or Flop | 2025 | Fann or Flop: A Multigenre, Multiera Benchmark for Arabic Poetry Understanding in LLMs | Poetry | 6.9k | [paper](https://arxiv.org/abs/2505.18152) • [data](https://huggingface.co/datasets/omkarthawakar/FannOrFlop) • [repo](https://github.com/mbzuai-oryx/FannOrFlop) | Full | S |
| MedArabiQ | 2025 | MedArabiQ: Benchmarking Large Language Models on Arabic Medical Tasks | Medical | 700 | [paper](https://arxiv.org/abs/2505.03427) • [repo](https://github.com/nyuad-cai/MedArabiQ) | Full | D |
| Hajj-FAQ | 2025 | Hajj-FQA: A Benchmark Arabic Dataset for Developing Question-Answering Systems on Hajj Fatwas | Religion | 1.2k | [paper](https://link.springer.com/article/10.1007/s44443-025-00128-w) | Private | E |
| Qias 2025 | 2025 | QIAS 2025: Overview of the Shared Task on Islamic Inheritance Reasoning and Knowledge Assessment | Religion | 23.7k | [paper](https://aclanthology.org/2025.arabicnlp-sharedtasks.117/) | Data-Only | D |
| MizanQA | 2026 | MizanQA: Benchmarking Large Language Models on Moroccan Legal Question Answering | Law | 1.7k | [paper](https://arxiv.org/abs/2508.16357) • [data](https://huggingface.co/datasets/adlbh/MizanQA-v0) | Data-Only | D |
| MedAraBench | 2026 | MedAraBench: Large-Scale Arabic Medical Question Answering Dataset and Benchmark | Medical | 24k | [paper](https://arxiv.org/abs/2602.01714) • [repo](https://github.com/nyuad-cai/MedAraBench) | Full | S |
| IslamicMMLU | 2026 | IslamicMMLU: A Benchmark for Evaluating LLMs on Islamic Knowledge | Religion | 10.1k | [paper](https://arxiv.org/abs/2603.23750) | Full | S |
| QuranicMMLU | 2026 | QuranicMMLU: A Cognitively-Aware Benchmark for Evaluating Generative AI Solutions on Quranic Linguistic Knowledge | Religion | 980 | [paper](https://arxiv.org/abs/2609.22038) | Private | E |
| SAHM | 2026 | SAHM: A Benchmark for Arabic Financial and Shari'ah-Compliant Reasoning | Finance | 14.4k | [paper](https://aclanthology.org/2026.acl-long.1593/) | Full | S |

### <a name="dedicated-reasoning"></a>Dedicated Reasoning (2)
| Name | Year | Paper / Benchmark | Focus | Size | Links | Access | Readiness |
|------|------|-------------------|-------|------|-------|--------|-----------|
| Arabic-GSM8K | 2025 | Arabic-GSM8K (translated mathematical reasoning benchmark) | Math Reasoning | 8.9k | [data](https://huggingface.co/datasets/Omartificial-Intelligence-Space/Arabic-gsm8k) | Data-Only | E |
| ArabicSense | 2025 | ArabicSense: A Benchmark for Evaluating Commonsense Reasoning in Arabic with LLMs | Commonsense | 0.8k | [paper](https://orbilu.uni.lu/handle/10993/64455) | Data-Only | D |

---

## <a name="culture--dialects"></a>3. Culture & Dialects (17)
| Name | Year | Paper / Benchmark | Focus | Size | Links | Access | Readiness |
|------|------|-------------------|-------|------|-------|--------|-----------|
| Jawaher | 2025 | JAWAHER: A Multidialectal Dataset of Arabic Proverbs for LLM Benchmarking | Proverbs (20 countries) | 10k | [paper](https://arxiv.org/abs/2503.00231) • [data](https://huggingface.co/datasets/UBC-NLP/Jawaher-benchmark) | Data-Only | D |
| PalmX | 2025 | PalmX 2025: The First Shared Task on Benchmarking LLMs on Arabic and Islamic Culture | Arab & Islamic Culture | 6.4k | [paper](https://arxiv.org/abs/2509.02550) • [data-1](https://huggingface.co/datasets/UBC-NLP/palmx_2025_subtask1_culture) • [data-2](https://huggingface.co/datasets/UBC-NLP/palmx_2025_subtask2_islamic) • [website](https://palmx.dlnlp.ai/) | Data-Only | D |
| PALM | 2025 | Palm: A Culturally Inclusive and Linguistically Diverse Dataset for Arabic LLMs | Culture & Instruction (22 countries) | 1.9k | [paper](https://arxiv.org/abs/2503.00151) • [data](https://huggingface.co/datasets/UBC-NLP/palm) • [repo](https://github.com/UBC-NLP/palm) | Partial + Code | D |
| ArabCulture | 2025 | Commonsense Reasoning in Arab Culture | Cultural Commonsense (13 countries) | 3.48k | [paper](https://aclanthology.org/2025.acl-long.380/) • [data](https://huggingface.co/datasets/MBZUAI/ArabCulture) • [lm-eval](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/arab_culture) | Full | S |
| AraDiCE | 2025 | AraDiCE: Benchmarks for Dialectal and Cultural Capabilities in LLMs | Dialect & Culture Suite | 86.8k | [paper](https://aclanthology.org/2025.coling-main.283/) • [data](https://huggingface.co/datasets/QCRI/AraDiCE) • [lm-eval](https://github.com/EleutherAI/lm-evaluation-harness/tree/main/lm_eval/tasks/aradice) | Full | S |
| AL-QASIDA | 2025 | AL-QASIDA: Analyzing LLM Quality and Accuracy Systematically in Dialectal Arabic | Multi-Dialect Framework | Multi-corpus | [paper](https://arxiv.org/abs/2412.04193) • [repo](https://github.com/JHU-CLSP/al-qasida) | Full | S |
| Absher | 2025 | Absher: A Benchmark for Evaluating Large Language Models Understanding of Saudi Dialects | Saudi Dialect & Culture | 18k | [paper](https://arxiv.org/abs/2507.10216) | Data-Only | D |
| ShawarmaChats | 2025 | Shawarma Chats: A Benchmark Exact Dialogue & Evaluation Platter in Egyptian, Maghrebi & MSA | Multi-Turn Dialect Dialogue | 30k | [paper](https://aclanthology.org/2025.arabicnlp-main.39/) | Full | S |
| Saudi-Alignment | 2025 | Saudi-Alignment Benchmark: Assessing LLMs Alignment with Cultural Norms and Domain Knowledge | Saudi Norms | 0.8k | [paper](https://aclanthology.org/2025.arabicnlp-main.11/) | Private | E |
| SaudiCulture | 2025 | SaudiCulture: A Benchmark for Evaluating LLMs' Cultural Competence within Saudi Arabia | Saudi Culture | 0.4k | [paper](https://doi.org/10.1007/s44443-025-00137-9) | Private | E |
| TounsiBench | 2025 | TounsiBench: Benchmarking Large Language Models for Tunisian Arabic | Tunisian Dialect & Culture | 0.7k | [paper](https://aclanthology.org/2025.emnlp-main.1756/) | Data-Only | D |
| DialectalArabicMMLU | 2026 | DialectalArabicMMLU: Benchmarking Dialectal Capabilities in Arabic and Multilingual LMs | 5-Dialect Knowledge QA | 18.8k Arabic (21.9k incl. EN) | [paper](https://arxiv.org/abs/2510.27543) • [data](https://huggingface.co/datasets/MBZUAI/Dialectal-Arabic-MMLU) | Data-Only | D |
| ArabicCulturalQA | 2026 | Beyond MCQ: An Open-Ended Arabic Cultural QA Benchmark with Dialect Variants | Open-Ended Cultural QA | 45k | [paper](https://arxiv.org/abs/2510.24328) | Data-Only | D |
| YemeniProverbs | 2026 | A Benchmark Corpus of Yemeni Proverbs for Figurative and Cultural Language Modeling | Yemeni Proverbs | 5.2k | [paper](https://doi.org/10.1038/s41597-026-07234-y) | Data-Only | E |
| Kinayat | 2026 | Beyond Understanding: Evaluating the Pragmatic Gap in LLMs' Cultural Processing of Figurative Language | Egyptian Figurative Proverbs | 325 | [paper](https://aclanthology.org/2026.eacl-long.341/) | Data-Only | D |
| Alyah | 2026 | Alyah: An Emirati Dialect Benchmark for Evaluating Arabic Large Language Models | Emirati Dialect & Culture | 1.1k | [data](https://huggingface.co/datasets/tiiuae/alyah-emirati-benchmark) | Full | E |
| ArabCulture-Dialogue | 2026 | Cultural Benchmarking of LLMs in Standard and Dialectal Arabic Dialogues | Multi-Turn Cultural Dialogue (13 countries) | 6.9k | [paper](https://arxiv.org/abs/2605.00119) | Data-Only | D |

---

## <a name="trustworthiness--alignment"></a>4. Trustworthiness & Alignment (13)
| Name | Year | Paper / Benchmark | Topic | Size | Links | Access | Readiness |
|------|------|-------------------|-------|------|-------|--------|-----------|
| Halwasa | 2024 | Halwasa: Quantify and Analyze Hallucinations in LLMs: Arabic as a Case Study | Hallucination | 10k | [paper](https://aclanthology.org/2024.lrec-main.705/) | Data-Only | D |
| AraTrust | 2024 | AraTrust: An Evaluation of Trustworthiness for LLMs in Arabic | Safety & Trust | 0.52k | [paper](https://arxiv.org/abs/2403.09017) • [data](https://huggingface.co/datasets/asas-ai/AraTrust) | Full | D |
| CamelEval | 2025 | CamelEval: Advancing Benchmarks for Arabic Language Models in Generative Tasks | Instruction Following | 1.6k | [paper](https://doi.org/10.1109/ACCESS.2025.3646336) • [preprint](https://arxiv.org/abs/2409.12623) | Data-Only | D |
| Arabic Safeguard Dataset | 2025 | Arabic Dataset for LLM Safeguard Evaluation | Safety | 5.8k | [paper](https://arxiv.org/abs/2410.17040) • [repo](https://github.com/mbzuai-nlp/Arabic_safety_evaluation) | Full | S |
| AraSafe | 2025 | AraSafe: Benchmarking Safety in Arabic LLMs | Safety Detection | 24.4k (12.1k test + 12.3k syn.) | [paper](https://aclanthology.org/2025.findings-emnlp.529/) | Full | S |
| ASAS (Arabic Safety Index) | 2025 | Redteaming Frontier LLMs with AI Astrolabe Arabic Safety Index (ASAS) | Safety | 0.8k | [blog](https://www.aiastrolabe.com/post/redteaming-frontier-llms-with-ai-astrolabe-arabic-safety-index-asas) | Private | E |
| AraIFEval | 2025 | AraEval: An Arabic Multi-Task Evaluation Suite (Instruction-Following Track) | Instruction Following | 536 | [paper](https://aclanthology.org/2025.emnlp-main.1679/) | Data-Only | D |
| AraTruthfulQA | 2025 | AraEval: An Arabic Multi-Task Evaluation Suite (Truthfulness Track) | Truthfulness | 536 | [paper](https://aclanthology.org/2025.emnlp-main.1679/) | Data-Only | D |
| AraHalluEval | 2025 | AraHalluEval: A Fine-Grained Hallucination Evaluation Framework for Arabic LLMs | Hallucination | 1.1k | [paper](https://arxiv.org/abs/2509.04656) • [repo](https://github.com/aishaalansari57/AraHalluEval) | Full (Human-judged) | D |
| HalluVerse25 | 2025 | HalluVerse25: Fine-Grained Multilingual Benchmark Dataset for LLM Hallucinations | Hallucination | 0.8k | [paper](https://arxiv.org/abs/2503.07833) | Private | E |
| HalluScore | 2026 | HalluScore: Large Language Model Hallucination Question Answering Benchmark | Hallucination | 827 | [paper](https://arxiv.org/abs/2605.17007) | Partial (Human-Judged) | D |
| HalluTruthQA | 2026 | HalluTruthQA: A Fine-Grained Benchmark for Hallucination Detection, Localization, and Explanation | Hallucination | 2.4k | [paper](https://arxiv.org/abs/2607.20219) | Full | S |
| ArabicDialectSafety | 2026 | ArabicDialectSafety: A Dialect-Aware Benchmark for Arabic Content Safety Classification | Safety & Dialect | 24.1k | [paper](https://arxiv.org/abs/2608.01291) | Full | S |

---

## <a name="multimodality"></a>5. Multimodality (3)
| Name | Year | Paper / Benchmark | Focus | Size | Links | Access | Readiness |
|------|------|-------------------|-------|------|-------|--------|-----------|
| Henna (Peacock) | 2024 | Peacock: A Family of Arabic Multimodal Large Language Models and Benchmarks | Cultural VQA (11 countries) | 1.1k | [paper](https://arxiv.org/abs/2403.01031) • [data](https://huggingface.co/datasets/UBC-NLP/Henna-Bench-Eval) • [repo](https://github.com/UBC-NLP/peacock) | Full | D |
| CAMEL-Bench | 2025 | CAMEL-Bench: A Comprehensive Arabic LMM Benchmark | Multi-Domain VQA, OCR, Video | 29.0k | [paper](https://arxiv.org/abs/2410.18976) • [data](https://huggingface.co/collections/ahmedheakl/camel-bench-670750f3998395452cd3b7b1) • [website](https://mbzuai-oryx.github.io/Camel-Bench/) | Full | S |
| ARB | 2026 | ARB: A Comprehensive Arabic Multimodal Reasoning Benchmark | Step-by-Step Visual Reasoning | 1.36k | [paper](https://arxiv.org/abs/2505.17021) • [data](https://huggingface.co/datasets/MBZUAI/ARB) • [repo](https://github.com/mbzuai-oryx/ARB) | Full | D |

---

## <a name="related--additional-resources"></a>6. Related / Additional Resources
Community-contributed or pre-LLM resources tracked outside the 64-benchmark core taxonomy (e.g., pre-LLM QA subsets integrated into LAraBench or newer sociopragmatic sets):

| Name | Year | Paper / Resource | Notes | Links |
|------|------|------------------|-------|-------|
| ARCD (SOQAL) | 2019 | Neural Arabic Question Answering | Pre-LLM reading comprehension dataset integrated into LAraBench | [paper](https://aclanthology.org/W19-4612/) • [data](https://huggingface.co/datasets/hsseinmz/arcd) • [repo](https://github.com/husseinmozannar/SOQAL) |
| ADAB | 2026 | ADAB: Arabic Dataset for Automated Politeness Benchmarking | Computational sociopragmatics (private dataset) | [paper](https://arxiv.org/abs/2602.13870) |

---

## <a name="contributing"></a>Contributing
We maintain this repository as a **living catalog** of Arabic LLM evaluation benchmarks. If you would like to add a newly released benchmark, update an accessibility/repository link, or report a correction, please open an issue or submit a pull request!

---

## <a name="citation"></a>Citation
If you use this repository or find our survey helpful, please cite:
```bibtex
@misc{alzubaidi2025evaluatingarabiclargelanguage,
      title={Evaluating Large Language Models in Arabic Tasks: A Survey of Benchmarks, Methods, and Gaps},
      author={Ahmed Alzubaidi and Shaikha Alsuwaidi and Basma El Amel Boussaha and Leen AlQadi and Omar Alkaabi and Mohammed Alyafeai and Hamza Alobeidli and Hakim Hacid},
      year={2025},
      eprint={2510.13430},
      archivePrefix={arXiv},
      primaryClass={cs.CL},
      url={https://arxiv.org/abs/2510.13430},
}
```
