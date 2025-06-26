# AMR for NLI

This repository contains code for 
[When does meaning backfire? Investigating the role of AMRs in NLI](https://arxiv.org/abs/2506.14613).
It explores the integration of Abstract Meaning Representations (AMRs)
into Natural Language Inference (NLI).

## Data
See our
[Google Drive link](https://drive.google.com/drive/folders/1EvPb9WA3wVKToJ4vlVEQXWo2dTI6VcMV?usp=sharing)
to download AMR parsed MNLI training set `mnli_amr.txt` and dev set `mnli_dev_amr.txt`.
HANS data is in `hans-data.txt`, AMR parses in `hans_amr.txt`

## Environment Setup

Create and activate a virtual environment with Python 3.9:

```bash
conda create -n nli python=3.9
conda activate nli
pip install -r requirements.txt
```

## Experiment 1
Run the following script to train a fine-tuned model on MNLI with AMR and evaluate on MNLI and HANS.

Baseline experiment
```angular2html
python bert.py
```

+AMR
```
python bert.py --use_amr True
```

See `scripts/` and `bert.py` for additional variables.

## Experiment 2
Run the following script to perform zero-shot NLI predictions using OpenAI’s GPT models:
```
python open_ai_api.py
```
Before running, make sure to:
- Replace the placeholder with your OpenAI API key.
- Adjust the prompt template if needed, depending on the setup you want to test.
