# LLM Response Evaluation Dataset (RLHF-Based)

## Overview
This project contains a structured dataset for evaluating Large Language Model (LLM) responses using Reinforcement Learning from Human Feedback (RLHF) principles.

The dataset focuses on:
- Response ranking
- Accuracy evaluation
- Hallucination detection
- Instruction adherence

## Methodology
Each prompt contains two responses (A and B), which are evaluated based on:

- Accuracy (1–5)
- Clarity (1–5)
- Hallucination (0–1)
- Instruction Following (1–5)

A final "winner" is selected with justification.

## Use Case
This dataset simulates real-world AI training workflows used in model evaluation pipelines.

## Sample
See `dataset.json` for structured examples.

## Author
Rodriguez Gabriel
