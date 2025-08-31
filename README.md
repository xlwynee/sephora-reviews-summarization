# Sephora Reviews Summarization

A collaborative NLP project focused on **summarizing Sephora product reviews** using transformer models (BART Base, BART Large, and Partial Fine-tuning).  
The project leverages real-world user-generated data to explore **text preprocessing, abstractive summarization, and model fine-tuning**.

---

## Dataset
- **Source**: [Sephora Products and Skincare Reviews – Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)  
- The dataset contains product information, brand names, and thousands of customer reviews.  
- Due to size limitations, only sampled and cleaned data (500 reviews) is provided here for demonstration purposes.  

---

## Project Overview
The project is structured into three main phases:
1. **Data Preparation** 🧹  
   Cleaning, merging, and sampling reviews to build a reliable dataset.  
2. **Model Training** 🤖  
   Fine-tuning multiple BART variants to generate abstractive summaries.  
3. **Evaluation** 📈  
   Using ROUGE, BLEU, and Perplexity metrics to assess model performance.  

---

## My Contribution: Data Preparation
My role focused on building the dataset used for training. Key steps included:
- Merging raw review files into a single, unified dataset.  
- Selecting the most relevant features (`product_name`, `brand_name`, `review_text`).  
- Cleaning review texts by removing noise and normalizing formatting.  
- Sampling 500 representative reviews for summarization experiments.  
- Exporting the processed dataset as `clean_abstractive_summaries_500.csv`.  

This ensured that the training phase started with clean and well-structured data.

---

## Models
We fine-tuned and compared multiple summarization models:
- **BART Base**  
- **BART Large**  
- **BART Large (Partial Fine-tuning)** with frozen layers for efficiency  

---

## Installation
Clone the repo and install dependencies:

```bash
git clone https://github.com/your-username/sephora-reviews-summarization.git
cd sephora-reviews-summarization
pip install -r requirements.txt
```

---

## How to Run
1. Open `Merged_NLP_Project_Final.ipynb` in Jupyter Notebook or Google Colab.  
2. Run the cells step by step:
   - Data preparation  
   - Model training  
   - Evaluation  
3. (Optional) Use the exported model checkpoints for inference.  

---

## Evaluation Metrics
- **ROUGE-1, ROUGE-2, ROUGE-L**  
- **BLEU**  
- **Perplexity**  

---

## Contributors
- **[Leena Alotaibi]** – Data Preparation  
  - GitHub: [@xlwynee](https://github.com/xlwynee)  
- Team Members – Model training, fine-tuning, and evaluation  

---

## Acknowledgements
- Hugging Face `transformers`  
- Kaggle Datasets  
- NLTK, Evaluate, Pandas  
