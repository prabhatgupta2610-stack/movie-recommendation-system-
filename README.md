# 🎬 Movie Recommendation System using Cosine Similarity

This project is a **content-based Movie Recommendation System** built using **Python, Pandas, Scikit-learn, and Cosine Similarity**.

The system recommends movies similar to the selected movie by analyzing movie metadata such as:

- Genre
- Cast
- Director
- Keywords
- Overview / plot summary

It uses **vectorization and cosine similarity** to measure how closely related two movies are.

---

## 🚀 Features

- Recommend top 5 similar movies
- Content-based filtering
- Fast recommendation engine
- Similarity score ranking
- Clean Python implementation
- Beginner to advanced ML logic

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Cosine Similarity
- CountVectorizer / TfidfVectorizer
- Jupyter Notebook

---

## 🧠 Recommendation Logic

The project uses **Content-Based Filtering**.

### Steps:
1. Clean and preprocess movie dataset
2. Combine important text features
3. Convert text into vectors
4. Calculate cosine similarity matrix
5. Recommend closest matching movies

Formula used:

cos(θ) = (A · B) / (||A|| ||B||)

Where:
- A = movie vector
- B = other movie vector

Higher similarity = better recommendation

---

## 📊 Example Output

Input:

```python
recommend("Inception")
```

Output:

```python
Interstellar
The Matrix
Shutter Island
Tenet
The Prestige
```

---

## 📁 Dataset Columns

Example dataset features:

```python
['title', 'genres', 'keywords', 'cast', 'director', 'overview']
```

---

## ⚙️ Installation

Clone repository:

```bash
git clone https://github.com/yourusername/movie-recommendation-system.git
cd movie-recommendation-system
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn
```

---

## ▶️ Run the Project

```bash
python app.py
```

or

```bash
jupyter notebook
```

---

## 💡 Core Algorithm

```python
from sklearn.metrics.pairwise import cosine_similarity
```

This algorithm calculates similarity between movies and ranks them.

---

## 📈 Future Improvements

- Collaborative filtering
- User rating based recommendation
- Hybrid recommendation engine
- Streamlit web app
- Netflix-style UI
- Real-time API integration

---

## 💼 Skills Demonstrated

- Recommendation algorithms
- Cosine similarity
- Feature engineering
- NLP text preprocessing
- Vectorization
- Similarity matrix logic
- Advanced problem solving

This project is highly valuable for:
- Data Science roles
- ML Engineer roles
- Python Developer roles
- AI portfolio

---

## 👨‍💻 Author

Prabhat Gupta  
Python | Machine Learning | AI Enthusiast
