# FrankLM — Foundation Model Development

**Independent development of decoder-only Transformer language models from scratch using PyTorch.**

## 1. Project Overview

FrankLM is an independent AI engineering project covering language model architecture, tokenization, pretraining, model scaling, evaluation, checkpoint recovery, and reproducible inference.

## 2. Model Portfolio

# FrankLM — Foundation Model Development from Scratch

**Independent AI Research & Engineering Project | PyTorch | December 2026**

![PyTorch](https://img.shields.io/badge/Framework-PyTorch-EE4C2C)
![Architecture](https://img.shields.io/badge/Architecture-Decoder--Only%20Transformer-blue)
![Parameters](https://img.shields.io/badge/Parameters-10M%20%7C%2025M-7952B3)
![Hugging Face](https://img.shields.io/badge/Models-Hugging%20Face-FFD21E)

## 1. Project Overview

FrankLM is an independent AI engineering project demonstrating
the end-to-end development and pretraining of custom decoder-only
Transformer language models from scratch using PyTorch.

The project covers BPE tokenization, Transformer architecture,
GPU pretraining, model scaling, checkpoint recovery,
reproducible CPU inference, and model evaluation.

### Project Resources

- **[Project Presentation — Architecture, Engineering & Experimental Results (PDF)](./FrankLM_10M_25M_V1_Architecture_20261214.pdf)**
- **[Hugging Face — FrankLM-V1-10M](https://huggingface.co/Jxc518/FrankLM-V1-10M)**
- **[Hugging Face — FrankLM-V1-25M](https://huggingface.co/Jxc518/FrankLM-V1-25M)**

### Key Achievements

| Model Scaling | Training Data Scaling | Perplexity Reduction |
|:---:|:---:|:---:|
| **2.53×** | **4.00×** | **18.03%** |
| 10.16M → 25.70M | 100K → 400K Stories | 4.3093 → 3.5324 |

## 2. Model Portfolio

| Specification | FrankLM-V1-10M | FrankLM-V1-25M |
|:---|---:|---:|
| Trainable Parameters | 10,162,240 | 25,696,768 |
| Training Stories | 100,000 | 400,000 |
| Vocabulary Size | 1,024 | 1,024 |
| Context Length | 128 | 128 |
| Decoder Layers | 6 | 6 |
| Hidden Dimension | 320 | 512 |
| Attention Heads | 5 | 8 |
| FFN Hidden Dimension | 1,280 | 2,048 |
| Packed Training Samples | 231,173 | 929,610 |
| Cumulative Training Targets | 147.95M | 594.95M |
| Training Epochs | 5 | 5 |
| GPU Training Time | 1.24 hours | 10.87 hours |
| Final Validation Loss | 1.4608 | 1.2620 |
| Final Validation Perplexity | 4.3093 | **3.5324** |
| Model Publication | Published | Published |

*Model capacity and training corpus size were increased
simultaneously. Their individual effects were not isolated.*

## 3. Engineering Highlights

- **Transformer Architecture:** Custom decoder-only Transformer models implemented from scratch using PyTorch.
- **Data Engineering:** Byte-level BPE tokenization, data deduplication, sequence packing, and next-token prediction.
- **Core Model Components:** Causal multi-head self-attention, RoPE, RMSNorm, SwiGLU, residual connections, and weight tying.
- **GPU Pretraining:** AdamW optimization, learning rate scheduling, gradient clipping, and checkpoint management.
- **Model and Data Scaling:** Scaled from 10.16M to 25.70M parameters and from 100K to 400K training stories.
- **Model Evaluation:** Validation loss, perplexity, generalization gap, and controlled decoding strategy experiments.
- **Model Reliability:** Checkpoint recovery, strict weight loading, CPU/GPU numerical consistency, and deterministic inference.
- **Model Publication:** Public Hugging Face repositories with verified remote checkpoint integrity for the 25M model.

## 4. Technical Presentation

**[View Full Technical Presentation (PDF)](./FrankLM_10M_25M_V1_Architecture_20261214.pdf)**

The 13-slide technical presentation documents the complete
foundation model development lifecycle, including:

- End-to-end model development workflow
- Custom Transformer architecture and parameter distribution
- GPU pretraining and validation learning curves
- Model and data scaling experiments
- Quantitative and qualitative evaluation
- Local CPU inference and text generation demonstrations
- Checkpoint recovery and model reliability

## 5. Release Status

| Project Milestone | Status |
|:---|:---:|
| FrankLM-V1-10M Development & Pretraining | Completed |
| FrankLM-V1-25M Development & Pretraining | Completed |
| Model and Data Scaling Evaluation | Completed |
| Local CPU Recovery & Inference | Completed |
| Hugging Face Model Publication | Completed |
| 25M Remote Checkpoint SHA256 Verification | Passed |
| Technical Presentation | Published |

Both pretrained models are publicly available on Hugging Face.

This GitHub repository serves as a technical portfolio documenting
the model architecture, engineering methodology, experimental
results, and development lifecycle.

## 6. Research Scope & Limitations

FrankLM is an independent AI research and engineering project
designed to demonstrate hands-on capabilities in foundation
model development, pretraining, scaling, evaluation,
and reproducible inference.

The models are experimental small language models trained on
TinyStories, rather than production-ready or general-purpose
language models.

---

**Author:** Jingru (Frank) Chen

**Project Status:** Completed — December 2026
