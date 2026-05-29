# 🎌 Anime Feature Engineering Pipeline

This project demonstrates basic feature engineering techniques using the MyAnimeList dataset.

## 🚀 Objective
Transform raw anime data into machine-learning-ready features by:
- Standardizing numerical features
- Encoding categorical variables

---

## ⚙️ Features Implemented

### 1. Score Standardization
We apply Z-score normalization:

\[
Score_{std} = \frac{Score - \mu}{\sigma}
\]

This ensures the Score column has:
- Mean = 0
- Standard deviation = 1

---

### 2. One-Hot Encoding
The `Type` column is converted into binary features:

- Movie
- Music
- ONA
- OVA
- Special
- TV

Each column contains 0 or 1 depending on the anime type.

---

## 📊 Output Format

| Score_std | Movie | Music | ONA | OVA | Special | TV |
|----------|-------|--------|-----|-----|----------|----|

---

## 🧠 Tech Stack
- Python 🐍
- Pandas 🐼
- Data Preprocessing / Feature Engineering

---

## 📌 Key Learning
This project highlights how raw categorical and numerical data can be transformed into structured inputs suitable for machine learning models.
