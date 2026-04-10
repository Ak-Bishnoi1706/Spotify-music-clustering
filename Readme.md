# 🎵 Spotify Music Clustering Project

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-lightblue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Overview
This project uses **Machine Learning (K-Means Clustering)** to group Spotify songs based on their audio features.  
It helps uncover hidden patterns in music and segment songs into meaningful clusters.

---

## 🎯 Objective
- Analyze Spotify song dataset  
- Perform data preprocessing & feature scaling  
- Apply clustering algorithms  
- Visualize and interpret grouped music  

---

## 📂 Dataset
The dataset contains Spotify tracks with multiple audio features:

| Feature | Description |
|--------|------------|
| 🎧 Danceability | Suitability for dancing |
| ⚡ Energy | Intensity of the song |
| 🔊 Loudness | Overall loudness |
| 🎼 Tempo | Speed of the track |
| 😊 Valence | Musical positivity |
| 🗣 Speechiness | Presence of spoken words |
| 🎹 Instrumentalness | Instrumental content |

---

## 🧰 Tech Stack
- **Language:** Python  
- **Libraries:**
  - pandas  
  - numpy  
  - matplotlib  
  - seaborn  
  - scikit-learn  

---
## 📁 Project Structure
```plaintexxt
📦 spotify-project
 ┣ 📜 Analysis.ipynb
 ┣ 📊 spotify.csv
 ┣ 📄 README.md
 ┗ 📄 requirements.txt
```

--- 

## 🔄 Project Workflow

```mermaid
graph TD;
    A[📥 Data Loading] --> B[🧹 Data Preprocessing];
    B --> C[📊 EDA];
    C --> D[🤖 K-Means Clustering, Elblow Method];
    D --> E[📈 Visualization];
```

---

## 📊 Exploratory Data Analysis

- Correlation heatmap shows relationships between features
- Strong correlation observed between:
    - ⚡ Energy & 🔊 Loudness
- Genre distribution provides dataset insights

---

## 🤖 Model: K-Means Clustering

- Groups songs based on similarity
- Works efficiently with numerical features
- Easy to interpret and visualize

---

## 📈 Results & Insights

- 🎶 High energy + loud songs → clustered together
- 💃 High danceability + valence → upbeat clusters
- 😌 Low energy songs → calm/chill clusters

---

## 📊 Final Results

- Successfully clustered ~32,000 songs into 6 groups  
- Identified patterns based on energy, valence, and danceability  
- Achieved meaningful segmentation of music styles  

---

## 🚀 Future Improvements

- 📉 Use Elbow Method for optimal clusters
- 🔍 Try DBSCAN / Hierarchical Clustering
- 🎧 Build Music Recommendation System
- 🌐 Deploy using Streamlit

## ▶️ How to Run

1️ Clone Repository
```bash
git clone https://github.com/your-username/spotify-music-clustering.git
```

2️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```

3️⃣ Run Notebook
```bash
jupyter notebook Analysis.ipynb
```
---

## 📌 Key Learnings
- Data preprocessing is critical for ML models
- Feature scaling improves clustering performance
- Visualization helps interpret model output

---

## 🙌 Author

*Anita*

🔗 https://github.com/Ak-Bishnoi1706
