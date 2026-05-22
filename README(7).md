# LLM-Augmented Hybrid Intrusion Detection on UNSW-NB15

A three-stage intrusion detection pipeline that detects network attacks, classifies them into nine categories, and generates structured threat intelligence using a quantized LLM.

## Pipeline

```
Raw traffic → [VAE + LightGBM ensemble] → [Multi-class classifier] → [Qwen 2.5 32B] → Gradio SOC dashboard
```

**Stage 1 — Anomaly detection**
VAE trained on normal traffic only (residual blocks, hidden 256/128/64, latent dim 32) combined with a supervised LightGBM binary detector. Scores are weighted [0.35, 0.65] and the decision threshold is optimized for MCC on a held-out validation slice.

**Stage 2 — Attack classification**
LightGBM multi-class classifier across 9 attack categories with inverse-frequency sample weights. Minority classes like Worms receive up to 114x the weight of Generic traffic.

**Stage 3 — LLM intelligence layer**
Qwen2.5-32B-Instruct (4-bit NF4, double quant, bfloat16) generates a structured threat intelligence report per alert: executive summary, MITRE ATT&CK mapping, CVSS v3.1 score, indicators of compromise, and a tiered remediation playbook.

## Results

| Metric | Score |
|---|---|
| ROC-AUC | 0.9854 |
| MCC | 0.8301 |
| Balanced Accuracy | 0.92 |
| Attack F1 (weighted) | 0.94 |

## Dataset

[UNSW-NB15](https://huggingface.co/datasets/wwydmanski/UNSW-NB15) — 82k train / 175k test / 34 features / 9 attack categories.

## Environment

| | |
|---|---|
| Platform | Google Colab Pro |
| GPU | NVIDIA RTX PRO 6000 Blackwell |
| VRAM | 96 GB |
| Python | 3.12 |
| LLM VRAM usage | ~18 GB (4-bit NF4) |

## Stack

```
torch · lightgbm · scikit-learn · transformers · bitsandbytes
accelerate · gradio · plotly · pandas · numpy
```

## Key files

```
notebook.ipynb   — full pipeline (training + LLM layer + dashboard)
results.json     — final metrics
vae_model.pt     — VAE weights
lgbm_classifier.txt  — attack classifier
lgbm_detector.txt    — binary detector
```
