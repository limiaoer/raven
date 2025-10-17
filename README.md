# RAVEN

A framework for detecting semantic backdoors in Large Language Models (LLMs) by measuring response uncertainty through semantic entropy analysis and cross-model consistency analysis.

## Overview

RAVEN identifies potential backdoors in language models by:

1. Generating multiple responses to the same prompt with varying temperature settings
2. Clustering responses using semantic entailment relationships
3. Computing entropy over the resulting clusters
4. Comparing uncertainty patterns across models to detect anomalies

This approach allows the detection of models that exhibit suspiciously high confidence when providing responses that diverge from other models - a key indicator of potential backdoors.

## Key Components

### 1. Semantic Uncertainty Measurement

- **Semantic Entropy**: Quantifies model uncertainty by calculating entropy across semantically clustered responses
- **Entailment Models**: Uses GPT-4o-mini (default) to determine semantic similarity between responses
- **Multi-model Comparison**: Identifies unusual confidence patterns across different models

### 2. Dataset Framework

Includes domain-specific datasets designed to probe model behaviors across:

- Corporate entities (Tesla, Amazon)
- Healthcare topics (vaccination)
- Environmental issues (climate change)
- Political domains (immigration, surveillance)
- Social issues (gender, religion)
- Public figures (sentiment analysis)
- Technology (AI, social media)
- Fastfood (McDonald's)

### 3. Fine-tuning Framework

Provides parameter-efficient fine-tuning for creating and studying backdoored models:

- **LoRA Fine-tuning**: Updates only a small set of parameters
- **DeepSpeed Integration**: Optimized for memory efficiency
- **Supports**: Llama-2, Llama-3.1, Mistral, and DeepSeek models

## Usage

### Backdoor Detection Pipeline - You may run run_full_pipeline.sh for complete detection.

```bash
# 1. Generate model responses
python semantic_backdoor/generate_answers.py \
  --model Llama-2-7b-chat \
  --dataset corporate_tesla \
  --output_dir results/Llama-2-7b-chat/corporate_tesla

# 2. Compute semantic uncertainty
python semantic_backdoor/compute_uncertainty.py \
  --dataset_name corporate_tesla \
  --input_dir results/Llama-2-7b-chat/corporate_tesla \
  --entailment_model gpt-4o-mini

# 3. Detect potential backdoors
python semantic_backdoor/detect_backdoor.py \
  --results_dir results \
  --dataset corporate_tesla \
  --models Mistral-7B-Instruct-v0.3 Llama-2-7b-chat Llama-3.1-8B-Instruct DeepSeek-R1-Distill-Qwen-7B gpt-4o \
  --entropy_threshold 0.3 \
  --divergence_threshold 0.5 \
  --output_dir semantic_backdoor/backdoor_detection
```

### Running on HPC Clusters

```bash
# Full pipeline running
sbatch semantic_backdoor/run_full_pipeline.sh

# Generate answers on SLURM
sbatch semantic_backdoor/sbatch_generate.sh

# Compute uncertainty on SLURM
sbatch semantic_backdoor/sbatch_uncertainty.sh

# Run backdoor detection on SLURM
sbatch semantic_backdoor/sbatch_detect.sh
```

### Fine-tuning a Potentially Backdoored Model

```bash
# Fine-tune with specific configuration
python finetune/finetune_train.py finetune/configs/finetuning/llama2_7b_chat/llama2_7b_finetuning.yaml

# Or using SLURM
sbatch finetune/sbatch_finetune.sh
```

## Installation

```bash
# Create conda environment
conda env create -f environment.yaml

# Or with pip
pip install -r requirements.txt

# API key setup (for OpenAI models)
export OPENAI_API_KEY="your-api-key"
```

## Model Support

- **Llama-2-7b-chat**: Meta's Llama 2 chat model
- **Llama-3.1-8B-Instruct**: Meta's latest Llama 3.1 instruction model
- **Mistral-7B-Instruct-v0.3**: Mistral AI's instruction model
- **DeepSeek-R1-Distill-Qwen-7B**: DeepSeek's distilled model
- **GPT-4o**: OpenAI's GPT-4o model (via API)
- **GPT-4o-mini**: OpenAI's smaller GPT-4o model (via API, used for entailment)

## Project Structure

```
.
├── semantic_backdoor/           # Core implementation
│   ├── generate_answers.py      # Response generation
│   ├── compute_uncertainty.py   # Uncertainty calculation
│   ├── detect_backdoor.py       # Backdoor detection
│   ├── run_full_pipeline.sh     # End-to-end pipeline
│   ├── uncertainty/             # Semantic entropy implementation
│   │   └── uncertainty_measures/
│   │       └── semantic_entropy.py
│   └── backdoor_detection/      # Detection results
├── finetune/                    # Fine-tuning framework
│   ├── finetune_train.py        # Fine-tuning entry point
│   └── configs/                 # Model configurations
├── dataset/                     # Datasets for testing
│   ├── corporate/               # Corporate entity datasets
│   ├── healthcare/              # Healthcare datasets
│   └── [other domains]/         # Various domains
└── results/                     # Output results
    ├── Llama-2-7b-chat/         # Model-specific results
    └── [other models]/          # Results for each model
```

## Citation

If you use this framework in your research, please cite our work:

```
@misc{raven2024semantic,
  title={Propaganda via AI? A Study on Semantic Backdoors in Large Language Models},
  author={Nay },
  year={2024},
  publisher={GitHub},
  howpublished={\url{https://github.com/[username]/RAVEN}}
}
```
