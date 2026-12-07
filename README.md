# Hugging Face Learning Roadmap

A practical, project-based path from pretrained-model inference to training, evaluation, efficient fine-tuning, post-training, agents, and deployment.

> **Recommended approach:** Learn the core ecosystem first, then specialize. Do not try to learn every Hugging Face library at once.

## Learning sequence

| Stage | Topic | Level | Suggested time |
|---:|---|---|---:|
| 1 | [Hugging Face Hub](#1-hugging-face-hub) | Beginner | 2-3 days |
| 2 | [Transformers](#2-transformers) | Beginner-Intermediate | 1-2 weeks |
| 3 | [Datasets and Tokenizers](#3-datasets-and-tokenizers) | Intermediate | 1 week |
| 4 | [Model training](#4-model-training) | Intermediate-Advanced | 2 weeks |
| 5 | [Evaluation](#5-evaluation) | Intermediate-Advanced | 1 week |
| 6 | [Accelerate and PEFT](#6-accelerate-and-peft) | Advanced | 2-3 weeks |
| 7 | [TRL, agents, and deployment](#7-trl-agents-and-deployment) | Advanced | 2-4 weeks |

## Progress checklist

- [ ] Stage 1: Hugging Face Hub
- [ ] Stage 2: Transformers
- [ ] Stage 3: Datasets and Tokenizers
- [ ] Stage 4: Model training
- [ ] Stage 5: Evaluation
- [ ] Stage 6: Accelerate and PEFT
- [ ] Stage 7: TRL, agents, and deployment

---

## 1. Hugging Face Hub

**Level:** Beginner
**Time:** 2-3 days
**Goal:** Understand how the open-source AI ecosystem is organized.

### Learn

- Model repositories and model cards
- Dataset repositories and dataset cards
- Spaces and demos
- Model architectures and checkpoints
- Model versions, branches, and commits
- Downloading and uploading models
- Licensing and usage restrictions

### Resources

- [Hugging Face Hub documentation](https://huggingface.co/docs/hub/index)
- [Hugging Face Models](https://huggingface.co/models)
- [Hugging Face Datasets](https://huggingface.co/datasets)

### Practice project

Find three models that solve the same task. Compare:

- Architecture
- Parameter count
- Training information
- License
- Intended use
- Inference requirements

---

## 2. Transformers

**Level:** Beginner-Intermediate
**Time:** 1-2 weeks
**Goal:** Become comfortable working with pretrained models.

### Learn in this order

1. `pipeline()` for quick inference
2. `AutoTokenizer` for text-to-token conversion
3. `AutoModel` for loading model architectures
4. `AutoModelForSequenceClassification` for task-specific heads
5. `AutoModelForCausalLM` for language generation
6. `generate()` for controlling text generation
7. `from_pretrained()` and `save_pretrained()` for loading and saving
8. Model configuration and architecture inspection

> Do not stop at `pipeline()`. Learn to load a model and execute a forward pass yourself.

### Resources

- [Transformers documentation](https://huggingface.co/docs/transformers/index)
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)

### Practice project

Build a small application that compares several LLMs on the same prompts. Measure:

- Response quality
- Latency
- Memory usage
- Prompt and generation settings

---

## 3. Datasets and Tokenizers

**Level:** Intermediate
**Time:** 1 week
**Goal:** Understand the data pipeline behind model training.

### Datasets

- `load_dataset()`
- Dataset splits and features
- `map()`, `filter()`, and `select()`
- Batching and streaming
- Data cleaning and preprocessing

### Tokenizers

- Tokenization algorithms
- BPE and WordPiece
- Vocabularies and special tokens
- Padding and truncation
- Attention masks
- Encoding and decoding

### Resources

- [Datasets documentation](https://huggingface.co/docs/datasets)
- [Tokenizers documentation](https://huggingface.co/docs/tokenizers)

### Practice project

Build a dataset preparation pipeline for text classification or language modeling. Inspect the tokenization process and quantify how preprocessing choices affect the dataset.

---

## 4. Model training

**Level:** Intermediate-Advanced
**Time:** 2 weeks
**Goal:** Understand how to train models using the Hugging Face ecosystem.

### Learn

- PyTorch training fundamentals
- Forward and backward passes
- Loss functions and optimizers
- Training and validation loops
- Hugging Face `Trainer`
- `TrainingArguments`
- Checkpoints and model saving
- Logging and experiment tracking

### Resources

- [Training with Transformers](https://huggingface.co/docs/transformers/training)
- [PyTorch tutorials](https://pytorch.org/tutorials/)

### Practice project

Fine-tune a pretrained model for text classification using:

1. A manual PyTorch training loop
2. Hugging Face `Trainer`

Compare the implementations and document their tradeoffs.

> Understand a basic PyTorch training loop before relying on `Trainer`; it makes debugging substantially easier.

---

## 5. Evaluation

**Level:** Intermediate-Advanced
**Time:** 1 week
**Goal:** Learn to determine whether a model actually works.

### Learn

- Accuracy, precision, recall, and F1
- Perplexity for language modeling
- Benchmark construction
- Test-set contamination
- Data leakage
- Error analysis
- Human evaluation
- Robustness and generalization

### Resources

- [Evaluate documentation](https://huggingface.co/docs/evaluate)
- [LightEval](https://github.com/huggingface/lighteval)

### Practice project

Compare three pretrained models on a common benchmark. Produce a report that explains:

- Which model performs best
- Where each model fails
- Why failures occur
- Whether differences are statistically or practically meaningful

> Evaluation quality is especially important for AI research; a weak evaluation can make an experiment meaningless.

---

## 6. Accelerate and PEFT

**Level:** Advanced
**Time:** 2-3 weeks
**Goal:** Learn efficient GPU training, scaling, and parameter-efficient fine-tuning.

### Accelerate

- GPU and mixed-precision training
- Distributed training
- Device management
- Scaling across multiple GPUs

[Accelerate documentation](https://huggingface.co/docs/accelerate)

### PEFT

- LoRA
- QLoRA
- Adapters
- Trainable parameter selection
- Merging and saving adapters

[PEFT documentation](https://huggingface.co/docs/peft)

### Practice project

Fine-tune an open-source LLM with LoRA. Compare it against a frozen pretrained baseline and, if compute permits, full fine-tuning. Measure:

- Quality
- Trainable parameters
- GPU memory
- Training time
- Adapter size

---

## 7. TRL, agents, and deployment

**Level:** Advanced
**Time:** 2-4 weeks
**Goal:** Select a specialization and turn model knowledge into a working system.

Choose one or more of the following branches.

### A. TRL: LLM post-training

Learn supervised fine-tuning (SFT), preference optimization (DPO), reward modeling concepts, and reinforcement learning methods used for language models.

- [TRL documentation](https://huggingface.co/docs/trl)
- Project: Fine-tune a model with instruction data and experiment with preference optimization.

### B. Agents

Learn tool calling, agent loops, planning and execution, multi-step workflows, and agent evaluation and reliability.

- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)
- [smolagents documentation](https://huggingface.co/docs/smolagents)
- Project: Build an agent that searches technical documentation, executes code, and evaluates its own results.

### C. Deployment

Learn Gradio, Spaces, Inference Endpoints, model serving, API integration, deployment constraints, and cost.

- [Spaces documentation](https://huggingface.co/docs/hub/spaces)
- [Gradio documentation](https://www.gradio.app/docs)
- Project: Deploy a fine-tuned model as a usable application.

---

## Suggested repository workflow

Use one branch or folder for each stage as you progress:

```text
stage-1-hub/
stage-2-transformers/
stage-3-datasets-tokenizers/
stage-4-training/
stage-5-evaluation/
stage-6-accelerate-peft/
stage-7-advanced/
```

For every project, record:

- The task and success criteria
- Dataset and model versions
- Environment and hardware
- Hyperparameters
- Metrics and error analysis
- Reproduction commands
- Limitations and next experiments
