# Multilingual Emotion Classification with Explainability

Transformer-based emotion classifiers for **English and Spanish** text, built for the NLP course at IIT Hyderabad (Prof. Maunendra Desarkar).

## Methodology

- **Models:** Transformer-based classifiers built on open-source models, **DeBERTa** and **XLM-RoBERTa**.
- **Training:** Fine-tuned with **LoRA** (low-rank adaptation), which trains only a small set of added parameters, for faster convergence and lower memory use.
- **Results:** Above the competition baseline in both languages.
- **Explainability:** **LIME** to find the words that most influence each prediction, and **BertViz** to inspect attention distributions across tokens and layers.

📄 **Report:** [report.pdf](https://github.com/AdityaVarunV98/Natural-Language-Processing/blob/main/Assignment3/report.pdf)
