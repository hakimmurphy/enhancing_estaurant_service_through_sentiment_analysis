# 🍽️ Enhancing Restaurant Service Through Sentiment Analysis

This project uses Natural Language Processing (NLP) and Machine Learning to analyze customer reviews and extract actionable insights to improve restaurant service quality.

---

## 🧠 Project Goal

To build a machine learning model that accurately predicts customer sentiment (liked vs. not liked) based on written restaurant reviews and provides meaningful business recommendations for service improvement.

---

## 📂 Dataset

The dataset contains:
- `Review`: Textual feedback from customers.
- `Liked`: Binary target (1 = liked, 0 = not liked).

---

## 🔍 Key Features

- **Text Preprocessing**: Stopword removal, tokenization, lemmatization.
- **TF-IDF Vectorization**: Converts text to numerical format.
- **Model Training**: Tuned `LinearSVC`, `Random Forest`, `KNN`, `MultinomialNB`, etc.
- **GridSearchCV**: Hyperparameter optimization for best performance.
- **Evaluation**: Accuracy, precision, recall, F1-score, and confusion matrix.
- **Business Insights**: Identify service weaknesses and customer satisfaction drivers.

---

## 🧪 Results

- **Best Model**: `LinearSVC` with `TfidfVectorizer`
- **Test Accuracy**: ~81%
- **Classification Performance**: Balanced precision/recall across classes
- **Key Insight**: Negative reviews are generally longer and more detailed, often mentioning issues like “cold food” or “slow service”.

---

## 💡 Business Impact

- Real-time review triage to flag negative experiences.
- Insight into top complaint keywords for staff training.
- Improved customer engagement through proactive outreach.
- Data-driven marketing by highlighting top positive keywords.

---

## 🛠️ Tech Stack

- **Languages**: Python
- **Libraries**: `scikit-learn`, `nltk`, `textblob`, `matplotlib`, `seaborn`, `wordcloud`, `pandas`

---

## 📦 Installation

1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/enhancing_restaurant_sentiment.git
   cd enhancing_restaurant_sentiment
   ```  

2. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # or .venv\Scripts\activate on Windows
   ```  

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```  

4. Run the notebook:
   ```bash
   jupyter notebook enhancing_restaurant_service_through_sentiment_analysis.ipynb
   ```  

---

## 📄 License
MIT

---

## 🙋‍♂️ Author

Hakim Murphy
