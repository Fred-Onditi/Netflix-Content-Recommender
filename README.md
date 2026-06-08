#  Netflix Hybrid Content Recommender

An end-to-end Machine Learning web application that recommends Netflix movies and TV shows using a hybrid approach combining **Content-Based Filtering** (Natural Language Processing) and **Live Audience Ratings** via The Movie Database (TMDB) API.

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit_learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

---

##  Features
- **Advanced Text Vectorization:** Combines directors, cast members, country of origin, genres, and descriptions into a centralized metadata "soup" processed via `CountVectorizer`.
- **Cosine Similarity Engine:** Cross-references an 8,807 × 8,807 similarity matrix utilizing `cosine_similarity` to discover structural content patterns.
- **Live API Integration:** Fetches real-time, high-resolution movie poster artwork dynamically from TMDB.
- **Hybrid Ranking Logic:** Optimizes content suggestions by calculating a weighted score balancing 60% text alignment profile accuracy and 40% live audience rating performance.
- **Responsive Dashboard:** Sleek, wide-layout user interface built natively in Streamlit for seamless exploration.

---

##  Repository Structure
```text
├── app/
│   └── app.py              # Main Streamlit web application
├── notebooks/
│   ├── 01_EDA.ipynb        # Data Cleansing & Exploratory Data Analysis
│   └── 02_Content.ipynb    # Model Engineering & Similarity Calculation
├── models/
│   ├── movie_list.pkl      # Serialized Dataframe (Generated via Notebook)
│   └── similarity.pkl      # Serialized Cosine Similarity Matrix (Generated via Notebook)
├── .gitignore              # Safeguards heavy binary files from version control
├── requirements.txt        # System application dependencies
└── README.md               # Project documentation