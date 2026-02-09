# Task 4 — Recommendation System using Matrix Factorization

## 🎯 Objective
Build a collaborative filtering recommendation system using matrix factorization (SVD).

---

## 📂 Dataset

MovieLens 100K Ratings Dataset

Contains:
- User IDs
- Movie IDs
- Ratings

---

## 🧠 Method

Matrix Factorization via Truncated SVD:

R ≈ U × Σ × Vᵀ

Where:
- U = user latent factors
- V = item latent factors

---

## 🔁 Pipeline

Ratings Data  
→ User-Item Matrix  
→ SVD Decomposition  
→ Rating Reconstruction  
→ Top-N Recommendation

---

## 📊 Evaluation

- RMSE error metric
- Predicted rating quality check

---

## 🎯 Output

- Predicted ratings for unseen movies
- Top-N recommendations per user
- Seen-item filtering applied

---

## 🧠 Key Learnings

- Collaborative filtering logic
- Latent factor models
- Matrix decomposition
- Ranking-based recommendation

---

## ▶️ Run

Open `recommender.ipynb` → Run all cells.
