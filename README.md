# Behavioral Sentiment Gravity

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Eksara/behavioral-sentiment-gravity/blob/main/behavioral_sentiment_gravity.ipynb)

Exploratory NLP analysis of human behavior and sentiment in Python—combining verbosity profiling, TF-IDF phrase signatures, psychological style fingerprinting, and a **Barycentric Semantic Gravity Map**.

## Semantic Gravity Map: Category Anchors vs. Linguistic Bridge Words

![Semantic Gravity Map: Category Anchors vs. Linguistic Bridge Words]<img width="952" height="990" alt="Semantic Gravity Map Category Anchors vs Linguistic Bridge Words" src="https://github.com/user-attachments/assets/2577c915-40bf-48c6-9d08-ed2fa47340fb" />


* **Outer Orbit (Diagnostic Anchors):** Words tethered close to a category node appear almost exclusively in that state and carry strong predictive signal.
* **Inner Orbit & Chords (Linguistic Bridge Words):** Italicized words floating between nodes are shared across contrasting states, highlighting where human expressions—and classifiers—overlap.
* **Scale & Glow:** Bubble size reflects corpus frequency; opacity reflects how strongly a single category owns that term.

## What the Notebook Covers

1. **Verbosity Profiling:** Auto-detects schema columns and measures average word count across behavioral states.
2. **Style Fingerprinting & N-Grams:** Extracts discriminative 1–2 word phrases via Logistic Regression and compares Z-score profiles for lexical diversity, self-focus (`I/me/my`), and punctuation intensity.
3. **Semantic Gravity Map:** Projects class-conditional TF-IDF affinities into a 2D barycentric space.

## Quickstart

* **Google Colab:** Click the **Open in Colab** badge above and run all cells sequentially.
* **Local:**
  ```bash
  git clone [https://github.com/YOUR_USERNAME/behavioral-sentiment-gravity.git](https://github.com/YOUR_USERNAME/behavioral-sentiment-gravity.git)
  cd behavioral-sentiment-gravity
  pip install -r requirements.txt
  jupyter notebook behavioral_sentiment_gravity.ipynb
  ```

## Dataset

[`richardrariyaw/theme-2-human-behaviour-sentiment-analysis`](https://www.kaggle.com/datasets/richardrariyaw/theme-2-human-behaviour-sentiment-analysis) via `kagglehub`.
