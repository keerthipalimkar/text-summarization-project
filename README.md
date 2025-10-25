# text-summarization-project
Text summarization using Hugging Face T5 model trained on CNN/DailyMail dataset

# Steps
- Loaded dataset from Hugging Face
- Tokenized using T5 tokenizer
- Fine-tuned model for summarization
- Evaluated using ROUGE score
- Saved model locally

# Libraries Used
- Transformers
- Datasets
- Accelerate
- Rouge-score
- PyTorch

# Example Output
Input: The economy is facing challenges...
Output: The government plans to control rising inflation.
