# FrankLM — Foundation Model Development

**Independent development of decoder-only Transformer language models from scratch using PyTorch.**

## 1. Project Overview

FrankLM is an independent AI engineering project covering language model architecture, tokenization, pretraining, model scaling, evaluation, checkpoint recovery, and reproducible inference.

https://github.com/jxc518/FrankLM-Foundation-Models/blob/main/FrankLM_10M_25M_V1_Architecture_20261214.pdf

## 2. Model Portfolio

| Specification | FrankLM-V1-10M | FrankLM-V1-25M |
|---|---:|---:|
| Parameters | 10,162,240 | 25,696,768 |
| Training stories | 100,000 | 400,000 |
| Vocabulary size | 1,024 | 1,024 |
| Context length | 128 | 128 |
| Packed training samples | 231,173 | 929,610 |
| Token slots per epoch | 29.59M | 118.99M |
| Training status | Pretrained | Pretraining in progress |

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
