# Measuring Covert Psychological Manipulation in LLM-Generated Advisory Responses

COS IW 06 | Princeton University | Spring 2026

This repository contains the code, data, and materials for detecting covert psychological manipulation (gaslighting, guilt-tripping, love-bombing) in LLM-generated advisory responses.

## Overview

Large language models are increasingly used as advisors in high-stakes contexts, yet existing safety benchmarks focus only on explicit harms like toxicity and hate speech. This project introduces a multi-method framework for detecting covert manipulation, including:

- A balanced prompt bank of 100 scenarios across 10 context types
- 600 responses generated from Llama 3 8B and Mistral 7B
- A theory-grounded codebook for annotating gaslighting, guilt-tripping, and love-bombing
- A DeBERTa-v3 classifier achieving macro F1 = 0.776
- Statistical analysis identifying power imbalance as the strongest predictor of manipulation risk

## Requirements

- Python 3.10 or higher
- Google Colab (recommended) or local GPU with 16GB+ VRAM
- Hugging Face account (for Llama 3 and Mistral access)
- Groq API key (optional, for LLM-as-Judge)