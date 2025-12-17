# EduLife: AI for Student Well-being and Performance

## HI Paris Hackathon 2025 - 2nd Place
**Developed during the HI Paris Hackathon 2025, where our team achieved the 2nd best score out of over 60 teams.**

## Overview
Schools in Anglo-Saxon countries and France face a growing challenge: understanding both the academic and emotional status of students in a rapidly changing environment. EduLife is a unified platform designed to bridge the gap between academic tracking and student well-being. By leveraging predictive AI, we help educators shift from reactive interventions to preventive, data-informed support.

## Key Features

### 1. Teacher Dashboard
* **Real-time Overview:** Provides an immediate view of class dynamics.
* **Predictive Analytics:** Visually compares current grades with predicted outcomes to identify at-risk learners early.
* **Risk Detection:** Highlights students requiring support before their performance significantly drops.

### 2. Student Profiles
* **Holistic View:** Displays academic trajectory alongside qualitative socio-economic factors (e.g., home support, resource access).
* **Contextual Understanding:** Helps teachers interpret academic patterns with sensitivity to environmental constraints without categorizing students.

### 3. Personalized Learner Workspace
* **Adaptive Learning:** Guides students through personalized exercises based on their profile.
* **Well-being Integration:** Offers advice and support to complement academic work.

## Business Approach
EduLife transforms fragmented school data into coherent insights. By securing transparency and ethical compliance, we enable:
* Early identification of struggling students.
* Prevention of burnout and disengagement.
* Compliance with national directives regarding student well-being.

## Scientific Approach

### Architecture: The Gated Model
To predict student performance (`MathScore`) effectively—especially given the predominance of zero values in the dataset—we implemented a two-stage **Gated Model** architecture rather than a simple regressor.

The final prediction is calculated as:
$$\hat{y}_{final} = \mathbb{P}(MathScore > 0)_{router} \times \hat{y}_{pred}$$

#### 1. The Router (Probability)
* **Goal:** Estimate the probability that a student will achieve a non-zero score.
* **Model:** XGBoost Regressor (chosen over binary classification to avoid harsh penalties for false negatives and to optimize RMSE directly).

#### 2. The Expert (Regressor)
* **Goal:** Predict the score for students expected to perform.
* **Training Data:** Trained exclusively on the subset of data with positive scores (which follows a Gamma distribution).
* **Model:** XGBoost (Hyperparameters: $n\_estimators=1000$, $max\_depth=8$, $learning\_rate=0.05$).

### Preprocessing
* **Data Cleaning:** Removal of metadata and technical identifiers to ensure privacy.
* **Feature Engineering:** Implementation of **Target Mean Encoding** for categorical variables (e.g., `STRATUM`) to handle high cardinality without increasing dimensionality.
* **Filtering:** Exclusion of variables with >80% NaN values or significant drift.

## Results
Our model demonstrates strong predictive power, validating the use of socio-economic context for detecting learning risks.

* **Local Validation:** $R^2$ score of **0.84**
* **Test Set:** $R^2$ score of **0.79**

## Future Roadmap
* **NLP & Sentiment Analysis:** Integration of Small Language Models (SLMs) to analyze student feedback and prompts for early signals of anxiety or motivation loss.
* **Unsupervised Learning:** Implementation of Variational Autoencoders (VAEs) to structure input data into a latent space, allowing for better clustering of student profiles and improved explainability.
