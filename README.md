Fake News Detection: Bias Mitigation & Stylometric Analysis 📰🔍
Environment: Developed and Tested on Google Colab

📌 Project Overview
This project is a deep dive into Model Interpretability and Data Auditing in NLP. The goal was to build an SVM-based classifier that identifies fake news not by memorizing keywords, but by analyzing linguistic structure and tone.

🚀 The Challenge: Challenging "Perfect" Accuracy
During the initial training phase on Google Colab, the SVM model achieved an unusually high accuracy of 100%.

The Finding: Using Word Cloud visualization, I discovered a significant Data Bias. The model was overfitting to source-specific proper names (e.g., social media tags vs. formal journalism headers) rather than learning the actual language of misinformation.

The Critical Thought: I recognized that "100% accuracy" was a red flag indicating the model was "cheating" by using source-based shortcuts.

🛠️ The Implementation (The Effort)
To force the model to focus on stylometric features, I engineered a custom preprocessing pipeline:

Bias Mitigation: I manually curated a Custom Stop-Words list to filter out the biased entities and source markers identified in my analysis.

Feature Engineering: I implemented N-Grams (Bi-grams & Tri-grams). This was crucial to move beyond single words and capture the "contextual phrasing" often found in sensationalist text.

Optimized SVM: Used Linear SVM for its efficiency in high-dimensional text spaces.

🧠 Logical Observation: Linguistic vs. Factual Analysis
The model's current logic is Linguistic. It identifies news based on how it is written:

Success: It successfully flags informal, emotional, or sensationalist claims (e.g., miracle flu cures) as FAKE.

The "Style" Note: My testing showed that if a conspiracy theory is written in a formal, professional journalistic style, the model may classify it as REAL.

Conclusion: This proves the model has successfully moved away from source-bias and is now analyzing writing styles. This distinction between "Stylometric Analysis" and "Fact-Checking" is a key part of my analytical work.

🧰 Tech Stack
Google Colab (Development Environment)

Python / Scikit-learn (SVM & TF-IDF)

NLTK (Text Preprocessing)

Matplotlib & WordCloud (Visualizing Bias)
