# MIA 5150 – Group 3

## Retrieval Quality and Verification Accuracy in RAG

University of Ottawa | Fall 2026

### Group Members
- Hassan Alqassimi
- Mike Meakin
- Allan Beineruhanga

### Project Overview

This project investigates whether improvements in retrieval quality lead to improvements in LLM verification accuracy.

We evaluate three retrieval methods (BM25, Dense and Hybrid) using Qwen2.5-3B and Qwen2.5-7B on the SciFact dataset.

### Dataset
- 5,183 scientific abstracts
- 188 scientific claims

### Reproducing the Experiments

1. Download the Jupyter notebook in this repository.
2. Open it in Google Colab or a compatible Jupyter environment.
3. Enable a suitable GPU runtime.
4. Follow the setup instructions within the notebook.
5. Execute the cells in sequence.

The notebook contains the experimental implementation, evaluation metrics, statistical analysis and results.

### Main Conclusion

Better retrieval does not necessarily lead to better LLM verification accuracy.
