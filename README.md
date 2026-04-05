Open-Domain Question Answering (OpenQA) with ColBERT
Overview
This project explores few-shot Open-Domain Question Answering, where a system must answer questions by retrieving relevant passages from a large corpus without being explicitly trained for the task. It utilizes a retriever-reader architecture combining ColBERT v2 for information retrieval and GPT-Neo for answer generation.

Original System
Architecture: An autoregressive reader (gpt-neo-125m) paired with a ColBERT-based retriever.

Key Features:

BM25 Selection: Uses a BM25 index to find the most relevant question-answer pairs from the SQuAD train set for few-shot prompting.

Answer Scoring: Implements a custom scoring function that combines passage probabilities with length-normalized generation probabilities.

Hyperparameter Tuning: Optimized using beam search (num_beams=4) to improve answer quality.

Performance: Achieved a peak development Macro-F1 score of 0.143387.

Project Files
few-shot-openqa.ipynb: The main development notebook containing the retrieval pipeline and experiments.

cs224u-openqa-bakeoff-entry.json: The final submission file containing system predictions for the unlabeled test set.
