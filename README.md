# **🎬 Movie Recommendation System**

This project implements **collaborative filtering** and **matrix factorization** approaches to recommend movies using the **MovieLens 100K dataset**.


## 📌 Project Overview
- **Goal:** Recommend top-N unseen movies for a user.  
- **Dataset:** MovieLens 100K (movies.csv, ratings.csv, tags.csv, links.csv).  
- **Techniques Used:**  
  - User-based Collaborative Filtering  
  - Item-based Collaborative Filtering  
  - Matrix Factorization (SVD)  
- **Evaluation:** Precision@K


## 🛠 Tools & Libraries
- Python  
- Pandas, NumPy  
- Scikit-learn  
- SciPy (for SVD)


## ⚙️ Workflow
1. Load and merge MovieLens data.  
2. Create a **user-item rating matrix**.  
3. Implement **User-based CF** (cosine similarity).  
4. Implement **Item-based CF** (cosine similarity of movies).  
5. Implement **SVD (matrix factorization)** for latent features.  
6. Evaluate recommendations using **Precision@K**.  


## 📊 Example Results
(Replace with your actual outputs)
- Precision@5 (User-based): 0.40
- Precision@5 (Item-based): 0.00



## 🚀 Run Instructions
```bash
git clone https://github.com/SHAFFAN12/movie-recommendation.git
cd movie-recommendation
pip install -r requirements.txt
jupyter notebook recommendation_system.ipynb


