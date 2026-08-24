## Project Overview
Online consumer decisions heavily rely on peer feedback. However, malicious actors frequently exploit reviews by publishing fabricated positive or negative comments to manipulate product rankings.
This project addresses this industry-wide business challenge. It features an automated data pipeline that processes unstructured text inputs, performs descriptive analysis, and outputs a calibrated probability indicating the likelihood of fraudulence.

[ User Review ] ──> [ NLP & EDA Pipeline ] ──> [ ML Model ] ──> Output: Likely Fake (87% Probability)

------------------------------
## Key Features

* Advanced Data Analysis: Uncovers text structural patterns, rating anomalies, and word frequency distributions distinct to fraudulent behavior.
* Natural Language Processing (NLP): Implements a pipeline for text cleaning, stop-word removal, lemmatization, and vectorization (TF-IDF / Word Embeddings).
* Domain-Specific Tuning: Tailored contextually for women's apparel to analyze specific product indicators like fabric, stitching, fit, and sizing.
* Probability-Based Scoring: Delivers a clear confidence percentage (e.g., Fake Probability: 87%) instead of a rigid binary classification.
* Interactive Web Interface: Deployable via a web UI allowing stakeholders to paste real-time reviews and immediately audit their authenticity.

------------------------------
## Tech Stack

* Language: Python
* Data Analysis & ML: Pandas, NumPy, Scikit-Learn
* Natural Language Processing: NLTK / SpaCy
* User Interface: Streamlit

------------------------------
## Methodology
## 1. Exploratory Data Analysis (EDA)
Investigated structural features within the dataset to establish clear baselines for genuine text lengths, sentiment distributions, and rating variations.
## 2. Text Preprocessing & Engineering
Standardized text through tokenization, lowercasing, and removal of non-alphanumeric characters, followed by text vectorization to convert tokens into high-utility numerical matrices.
## 3. Model Training & Evaluation
Evaluated multiple classification algorithms—including Logistic Regression, Naive Bayes, and Random Forest Ensemble methods—optimizing for Precision and F1-Score to minimize false positives.
## 4. Inference & Interface Deployment
Exported the optimal trained weights to serve instant predictions directly through the integrated Streamlit runtime dashboard.
------------------------------
## Dataset
The core system is trained and validated on the Womens Clothing E-Commerce Reviews dataset sourced from Kaggle. This real-world dataset contains thousands of anonymous customer reviews, structural ratings, and department identifiers across various apparel categories.
------------------------------
## License
This project is licensed under the MIT License — see the LICENSE file for complete details.
------------------------------

