# Gemma 3 Fine-Tuning with QLoRA

Fine-tuned Google's Gemma 3 1B Instruct model using QLoRA (Quantized Low-Rank Adaptation) on the Databricks Dolly 15k dataset. The fine-tuned model generates concise, direct responses instead of verbose explanations.

## Results

**Base Model Response:**
```
Machine learning is a field of computer science that enables systems to learn from data without being explicitly programmed. Instead of being told exactly how to perform a task, machine learning algorithms are trained on large datasets to identify patterns, make predictions, and improve their performance over time.

Here's a breakdown of key aspects:
*   **Data:** Machine learning algorithms require data to learn.
*   **Algorithms:** These are the sets of instructions that the algorithm follows...
```

**Fine-Tuned Model Response:**
```
Machine learning is a field of artificial intelligence that uses algorithms to learn from data without being explicitly programmed.
```

## Model

Fine-tuned model available on HuggingFace: [AIchemizt/gemma3-1b-dolly-finetuned](https://huggingface.co/AIchemizt/gemma3-1b-dolly-finetuned)

## Tech Stack

- PyTorch
- Hugging Face Transformers
- PEFT (Parameter-Efficient Fine-Tuning)
- TRL (Transformer Reinforcement Learning)
- bitsandbytes (4-bit quantization)

## Training Details

| Parameter | Value |
|-----------|-------|
| Base Model | google/gemma-3-1b-it |
| Method | QLoRA (4-bit) |
| Dataset | Databricks Dolly 15k |
| Samples | 500 |
| Epochs | 1 |
| LoRA Rank | 64 |
| Learning Rate | 2e-4 |
| Batch Size | 1 (with gradient accumulation 8) |

## Run It Yourself

1. Open the notebook in [Kaggle](https://www.kaggle.com/) or [Google Colab](https://colab.research.google.com/)
2. You need:
   - HuggingFace account with [Gemma access](https://huggingface.co/google/gemma-3-1b-it)
   - GPU runtime (T4 or better)
3. Run all cells

## Author

**Abhishek Chandel**  
GitHub: [@AIchemizt](https://github.com/AIchemizt)  
HuggingFace: [AIchemizt](https://huggingface.co/AIchemizt)
