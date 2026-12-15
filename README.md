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

- Custom decoder-only Transformer architecture implemented in PyTorch
- BPE tokenization, sequence packing, and next-token prediction
- Causal self-attention, RoPE, RMSNorm, SwiGLU, and weight tying
- Model scaling, validation loss, and perplexity evaluation
- Checkpoint persistence, recovery, and reproducible inference

## 4. Hugging Face Models

- [FrankLM-V1-10M — Model Card](https://huggingface.co/Jxc518/FrankLM-V1-10M)
- [FrankLM-V1-25M — Model Card](https://huggingface.co/Jxc518/FrankLM-V1-25M)

## 5. Technical Presentation

The project presentation is intended to document the model architecture, development workflow, training experiments, and evaluation results. See the repository files once the presentation has been uploaded.

## 6. Release Status

The 10M model has completed pretraining. The 25M model is currently undergoing pretraining. Source code and additional model artifacts are pending final validation and publication clearance.

This is a research and learning project, not a production-ready language model.
