# Evaluating Anglicism Usage in Corporate Communications

This repository contains an end-to-end Data Science pipeline evaluating the frequency of English terminology (anglicisms) in German corporate public relations texts. 

The project was developed as a methodological demonstration, showcasing raw text ingestion, Natural Language Processing (NLP) feature engineering, rigorous statistical hypothesis testing, and machine learning classification.

## 📂 Project Structure

* `data/`: Contains the synthetic LLM-generated German corporate PR dataset used for this analysis.
* `notebooks/`: 
  * `01_nlp_processing.ipynb`: NLP pipeline using `spaCy` and `NLTK` for tokenization, cross-lingual filtering, and feature extraction.
  * `02_statistical_inference.ipynb`: Exploratory Data Analysis (EDA), One-Way ANOVA, and Ordinary Least Squares (OLS) regression.
  * `03_machine_learning.ipynb`: Unsupervised (K-Means) clustering and Supervised (Random Forest, Logistic Regression) predictive modeling.
* `plots/`: Visualizations and decision boundary charts generated during the analysis.
* `report.pdf`: The final academic summary detailing the methodology, results, and conclusions.

## 🛠️ Tools & Technologies
* **Language:** Python 3
* **Data Manipulation:** `pandas`, `numpy`
* **NLP:** `spaCy`, `NLTK`
* **Statistics & ML:** `scikit-learn`, `statsmodels`
* **Visualization:** `matplotlib`, `seaborn`
* **Documentation:** LaTeX, Jupyter

---

## 🚀 Installation & Usage

To reproduce this project locally, follow these steps:

**1. Clone the repository**
`git clone https://github.com/YOUR-USERNAME/anglicism-analysis-de.git`
`cd anglicism-analysis-de`

**2. Create and activate a virtual environment (Recommended)**
`python -m venv venv`

*On Windows:*
`venv\Scripts\activate`

*On macOS/Linux:*
`source venv/bin/activate`

**3. Install the required dependencies**
`pip install -r requirements.txt`

**4. Download the required NLP language models**
The feature extraction pipeline relies on specific `spaCy` and `NLTK` corpora to accurately parse German text and match English vocabulary. Run these commands to download them into your environment:
`python -m spacy download de_core_news_sm`
`python -c "import nltk; nltk.download('words')"`

**5. Execute the Pipeline**
Launch Jupyter Notebook and run the files in the `notebooks/` directory in sequential order to reproduce the data processing, statistical tests, and machine learning models.
`jupyter notebook`