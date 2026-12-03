# Beyond Performance: Evaluating LLM Explanations and Errors in CrowdRE Requirement Classification

This repository contains the datasets and codes for the ISEC 2027 paper: **"Beyond Performance: Evaluating LLM Explanations and Errors in CrowdRE Requirement Classification"**

**Authors:** Uttam Kumar (IIT Patna), Vimaleswar A (IISER Bhopal), Arpit Sharma (IISER Bhopal)

## Abstract

Crowd-based Requirements Engineering (CrowdRE) leverages digital platforms to collect requirements from diverse stakeholders, but the resulting heterogeneous and unstructured data make manual classification labor-intensive and prone to errors. Although Large Language Models (LLMs) have shown promise in requirements classification, existing studies have primarily focused on classification performance, with limited attention to explanation quality and the reasoning failures underlying misclassifications. To address this gap, we systematically evaluate LLM-based CrowdRE sector classification by jointly examining classification performance, class separability, explanation quality, and reasoning failures. We evaluate four open-source LLMs using three prompting strategies across seven classification tasks, comprising Binary, Tertiary, and Quaternary tasks with high-F1 (HF1) and low-F1 (LF1) class combinations, and a Quinary task covering all five sectors. Classification performance is measured using Macro-F1, while generated explanations are evaluated using CTC, BERTScore, and ROUGE-L against verified reference explanations. The highest Macro-F1 of 92.64\% is achieved by Llama-3.3-70B with FSR on Binary HF1. Qwen2.5-72B achieves the highest CTC of 59.42\% and BERTScore of 74.64\% with FSR on Tertiary HF1, and the highest ROUGE-L of 46.93\% with EZS on the Binary HF1 task. Furthermore, explanation quality scores exhibit smaller reductions than classification performance as task granularity increases, indicating that the two capture distinct aspects of model behavior. Analysis of 879 misclassifications identifies Incorrect Logical Rule as the predominant error type, accounting for 68.37\% of errors, followed by Hallucination at 13.65\%, Decompositional Reasoning Failure at 10.69\%, and Surface Feature Reliance at 7.28\%. These findings highlight the importance of evaluating LLM-based requirements classification beyond label prediction by jointly considering explanation quality and underlying error patterns.

In short, the study evaluates four open-source LLMs across multiple classification granularities and prompting strategies, with a joint analysis of:

- Sector classification performance
- Explanation quality
- Reasoning failures reflected in misclassified requirements

## Repository Structure

```text
.
├── Codes/
│   ├── dataset_gen.py
│   ├── experiment.py
│   ├── score.py
│   └── misclassified.py
│
├── dataset_gold/
│   ├── Binary_dataset/
│   │   ├── Energy_Safety_binary_exp.csv
│   │   └── Health_Other_binary_exp.csv
│   │
│   ├── Experiment_dataset/
│   │   ├── Energy.csv
│   │   ├── Entertainment.csv
│   │   ├── Health.csv
│   │   ├── Other.csv
│   │   └── Safety.csv
│   │
│   ├── Tertiary_dataset/
│   │   ├── Entertainment_Energy_Safety_tertiary_exp.csv
│   │   └── Health_Energy_Other_tertiary_exp.csv
│   │
│   ├── Quaternary_dataset/
│   │   ├── Health_Entertainment_Safety_Energy_quaternary_exp.csv
│   │   └── Health_Entertainment_Safety_Other_quaternary_exp.csv
│   │
│   ├── Quinary_dataset/
│   │   └── Health_Energy_Safety_Entertainment_Other_quinary_exp.csv
│   │
│   ├── requirements.csv
│   └── requirements_processed.csv
│
└── README.md
```

## Overview

### Codes (`Codes/`)

The `Codes/` directory contains the scripts used for dataset generation, LLM inference, evaluation, and error analysis.

1. **`dataset_gen.py`** - Generates balanced Binary, Tertiary, Quaternary, and Quinary datasets using hierarchical sampling with a fixed random seed.
2. **`experiment.py`** - Runs the LLM inference experiments across the selected datasets and prompting strategies and saves the generated classifications and explanations.
3. **`score.py`** - Computes classification and explanation quality metrics, including Macro-F1, CTC, BERTScore, ROUGE-L, ROUGE-1, ROUGE-2, and METEOR, for the generated results.
4. **`misclassified.py`** - Extracts misclassified requirements from prediction files and organizes them by true-predicted label pairs for explanation-driven error analysis.

### Gold-Standard Datasets (`dataset_gold/`)

The `dataset_gold/` directory contains the gold-standard datasets used in the classification experiments. It includes the original requirements, processed requirements, sector-wise experimental data, and balanced datasets for Binary, Tertiary, Quaternary, and Quinary classification tasks.

#### 1. Requirements Data

- **`requirements.csv`** - Contains the original CrowdRE requirements used in the study.
- **`requirements_processed.csv`** - Contains the processed requirements used for dataset preparation and experimentation.

#### 2. Experiment Dataset (`Experiment_dataset/`)

This directory contains five CSV files, one for each application sector:

- `Energy.csv`
- `Entertainment.csv`
- `Health.csv`
- `Other.csv`
- `Safety.csv`

Each file contains **150 requirements** from its corresponding application sector, resulting in a total of 750 requirements across the five sectors.

#### 3. Binary Classification (`Binary_dataset/`)

Contains two datasets representing the HF1 and LF1 class combinations:

- `Energy_Safety_binary_exp.csv` - **Binary HF1:** Energy and Safety.
- `Health_Other_binary_exp.csv` - **Binary LF1:** Health and Other.

#### 4. Tertiary Classification (`Tertiary_dataset/`)

Contains two datasets representing the HF1 and LF1 class combinations:

- `Entertainment_Energy_Safety_tertiary_exp.csv` - **Tertiary HF1:** Entertainment, Energy, and Safety.
- `Health_Energy_Other_tertiary_exp.csv` - **Tertiary LF1:** Health, Energy, and Other.

#### 5. Quaternary Classification (`Quaternary_dataset/`)

Contains two datasets representing the HF1 and LF1 class combinations:

- `Health_Entertainment_Safety_Energy_quaternary_exp.csv` - **Quaternary HF1:** Health, Entertainment, Safety, and Energy.
- `Health_Entertainment_Safety_Other_quaternary_exp.csv` - **Quaternary LF1:** Health, Entertainment, Safety, and Other.

#### 6. Quinary Classification (`Quinary_dataset/`)

Contains a single dataset covering all five application sectors:

- `Health_Energy_Safety_Entertainment_Other_quinary_exp.csv` — **Quinary:** Health, Energy, Safety, Entertainment, and Other.

For Binary, Tertiary, and Quaternary classification, the HF1 and LF1 datasets represent different class combinations. The Quinary task covers all five application sectors and therefore has no separate HF1 and LF1 configurations. Each classification dataset contains 300 balanced requirements, with the same requirements used across the evaluated models and prompting strategies to ensure a consistent comparison.
