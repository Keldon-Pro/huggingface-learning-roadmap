# Hugging Face Learning Roadmap

A practical, project-based path from pretrained-model inference to training, evaluation, efficient fine-tuning, post-training, agents, and deployment.

> **Recommended strategy:** learn AI in three passes with different goals and depth: **Application track** first, then **Engineering track**, then **Research track** if needed.

## Why this roadmap

AI learning materials are abundant but scattered, which leaves beginners unsure what to study or in what order. This roadmap is built around a few deliberate design objectives:

- **One coherent path, beginner to master.** Instead of hunting through disconnected tutorials, you follow a single end-to-end path anchored on Hugging Face—a central, widely used AI platform—so you always know what comes next.
- **Learn AI three times, not once.** Rather than committing to a single track, everyone progresses through the same core stages in three passes with increasing focus and depth: **Application** (use AI quickly), **Engineering** (build and improve AI systems), and **Research** (study the fundamentals, optional if you want to go that deep).
- **Early feedback and motivation.** The Application-first order gets you a working result fast, so you can have fun with AI and gain momentum before tackling harder engineering and research topics.
- **Iterative, spiral mastery.** Core stages are revisited each pass with higher technical expectations, reinforcing concepts over time instead of teaching them once and moving on.

## Three-track roadmap (progressive depth)

This roadmap is intentionally iterative: you revisit core stages with deeper technical expectations each pass.

![Three-track roadmap](assets/three-track-roadmap.png)

| Track | Approx. time | Focus | Stage order |
|---|---:|---|---|
| Application | ~3 weeks | Use AI quickly and get early feedback | `1 -> 2 -> 9` |
| Engineering | ~9 weeks | Build and improve AI systems | `0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 9` |
| Research | ~11 weeks | Evaluate deeply and study fundamental methods | `0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7` |

### Stage index

- **0:** PyTorch fundamentals
- **1:** Hugging Face Hub
- **2:** Transformers
- **3:** Datasets and Tokenizers
- **4:** Model training
- **5:** Evaluation
- **6:** Accelerate and PEFT
- **7:** TRL and agents
- **9:** Deployment

## Progress checklist

- [ ] Complete Application track (`1 -> 2 -> 9`)
- [ ] Complete Engineering track (`0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 9`)
- [ ] Complete Research track (`0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7`)

### Why this order works

- You get hands-on wins early (fast motivation and product feedback)
- You then build implementation depth to improve real systems
- You can move into research only when it has concrete context

---

## 0. PyTorch fundamentals

**Level:** Beginner-Intermediate
**Time:** 1-2 weeks
**Goal:** Build enough training intuition to debug and improve model behavior.

### Learn

- Tensors, autograd, and modules
- Forward and backward passes
- Loss functions and optimizers
- Dataloaders and batching
- Basic training and validation loops
- Device placement and mixed precision basics

### Resources

- [PyTorch tutorials](https://pytorch.org/tutorials/)
- [PyTorch docs](https://pytorch.org/docs/stable/index.html)

### Practice project

Train a small text classifier in raw PyTorch (without `Trainer`) and log loss, accuracy, and failure cases.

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

## 7. TRL and agents

**Level:** Advanced
**Time:** 2-4 weeks
**Goal:** Learn post-training and agentic system design.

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

## 9. Deployment

**Level:** Intermediate-Advanced
**Time:** 3-7 days for first deployment, then iterative improvements
**Goal:** Ship a useful model-backed application and gather real user feedback.

### Learn

- Gradio app structure and UX basics
- Spaces setup and hardware choices
- Inference Endpoints and API integration
- Cost, latency, throughput, and reliability tradeoffs
- Monitoring, logging, and versioned rollouts

### Resources

- [Spaces documentation](https://huggingface.co/docs/hub/spaces)
- [Gradio documentation](https://www.gradio.app/docs)
- [Inference Endpoints documentation](https://huggingface.co/docs/inference-endpoints)

### Practice project

Deploy one project from Stage 2 or Stage 6, expose it with an API and UI, and collect feedback from at least five users.

---

## Suggested repository workflow

Use one top-level folder per track, with stage subfolders:

```text
application-track/
  stage-1-hub/
  stage-2-transformers/
  stage-9-deployment/
engineering-track/
  stage-0-pytorch/
  stage-1-hub/
  stage-2-transformers/
  stage-3-datasets-tokenizers/
  stage-4-training/
  stage-6-accelerate-peft/
  stage-9-deployment/
research-track/
  stage-0-pytorch/
  stage-1-hub/
  stage-2-transformers/
  stage-3-datasets-tokenizers/
  stage-4-training/
  stage-5-evaluation/
  stage-6-accelerate-peft/
  stage-7-trl-agents/
```

For every project, record:

- The task and success criteria
- Dataset and model versions
- Environment and hardware
- Hyperparameters
- Metrics and error analysis
- Reproduction commands
- Limitations and next experiments
