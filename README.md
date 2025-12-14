# 📚 Semantic Book Recommender System

A sophisticated book recommendation engine that goes beyond simple keyword matching. By leveraging Large Language Models (LLMs) and Vector Search, this application understands the meaning and emotional tone of your query to provide highly relevant book suggestions.

<img width="1861" height="712" alt="Screenshot 2025-12-14 213758" src="https://github.com/user-attachments/assets/7e3ed676-6ae1-4a04-9137-c1a05a226ae7" />


## 🚀 Project Overview

Traditional recommendation systems often rely on exact keyword matches or collaborative filtering. This project implements a content-based semantic search system that allows users to find books by describing a plot, a feeling, or a vibe in natural language.

Furthermore, it enriches the recommendation process by analyzing the emotional tone of book descriptions (e.g., "Suspenseful", "Sad", "Joyful") and classifying books into broad categories (Fiction vs. Non-fiction) using zero-shot classification.


## Key Features

- **Semantic Search**: Uses vector embeddings to find books similar to a user's natural language query (e.g., "A story about a robot learning to love"). The system understands context and meaning rather than just matching keywords.
- **Sentiment Analysis**: Filters books based on emotional tone (Happy, Suspenseful, Sad, etc.) extracted from book descriptions using a DistilRoBERTa model. This allows users to find books that match their current mood or desired emotional experience.
- **Zero-Shot Classification**: Automatically classifies books as "Fiction" or "Non-fiction" without a pre-trained label set, using BART-Large-MNLI. This enables intelligent categorization without manual labeling.
- **Interactive UI**: A user-friendly web interface built with Gradio for real-time recommendations. Users can input queries, apply filters, and receive instant results.
- **Comprehensive Dataset**: Works with 7,000+ books with rich metadata including titles, authors, descriptions, ratings, and publication information.


## 🛠️ Tech Stack & Architecture

### Core Technologies

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | Python 3.11 | Primary development language |
| **LLM Orchestration** | LangChain | Framework for building LLM-powered applications |
| **Vector Database** | ChromaDB | Efficient storage and retrieval of vector embeddings |
| **Embeddings** | sentence-transformers/all-MiniLM-L6-v2 | Converting text to semantic vector representations |
| **Sentiment Model** | j-hartmann/emotion-english-distilroberta-base | Extracting emotional tone from text |
| **Classification Model** | facebook/bart-large-mnli | Zero-shot text classification |
| **Data Manipulation** | Pandas, NumPy | Data processing and numerical computations |
| **Visualization** | Matplotlib, Seaborn | Data exploration and analysis visualizations |
| **Web UI** | Gradio | Interactive web interface for user interaction |

### System Pipeline

The recommendation system follows a sophisticated multi-stage pipeline:

1. **Data Ingestion**: Raw metadata for 7,000+ books sourced from Kaggle, including titles, authors, descriptions, ISBNs, ratings, and publication details.

2. **Preprocessing**: Comprehensive data cleaning including:
   - Handling missing values in descriptions and metadata
   - Removing duplicates and formatting inconsistencies
   - Normalizing text data for consistent processing
   - Validating data types and ranges

3. **Enrichment (The "LLM" Layer)**: 
   - **Sentiment Analysis**: Running book descriptions through an emotion detection model (DistilRoBERTa) to assign emotional scores across multiple dimensions (joy, sadness, anger, fear, surprise, disgust, neutral)
   - **Text Classification**: Categorizing books into Fiction/Non-fiction using zero-shot learning with BART-Large-MNLI, which can classify text without being explicitly trained on book categories

4. **Indexing**: 
   - Chunking text descriptions into manageable segments
   - Creating vector embeddings using sentence transformers
   - Storing embeddings in ChromaDB for efficient similarity search
   - Building indices for fast nearest-neighbor retrieval

5. **Retrieval**: 
   - Converting user queries into vector embeddings using the same model
   - Comparing query vectors against database vectors using cosine similarity
   - Finding the nearest neighbors (books with highest semantic similarity)
   - Retrieving top-k most relevant results

6. **Ranking & Filtering**: 
   - Applying category filters (Fiction/Non-fiction) based on user preferences
   - Filtering by emotional tone to match desired mood
   - Re-ranking results based on combined similarity and filter scores
   - Presenting final recommendations with relevance scores


## 📂 Project Structure

```
semantic-book-recommender/
├── data/
│   ├── raw/                   # Original dataset files
│   │   └── images/
│   └── processed/             # Cleaned CSVs and tagged descriptions
│       ├── books_cleaned.csv
│       ├── books_with_categories.csv
│       ├── books_with_emotions.csv
│       └── tagged_description.txt
├── notebooks/
│   ├── data-exploration.ipynb     # EDA, cleaning, and visualization
│   ├── vector-search.ipynb        # Building the vector database
│   ├── text-classification.ipynb  # Zero-shot categorization
│   └── sentiment-analysis.ipynb   # Emotion extraction using Transformers
├── gradio-dashboard.py        # Main web application
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```


## 💻 Installation & Usage

### Prerequisites
- Python 3.11
- pip package manager

### Setup

1. **Install dependencies**
```bash
pip install -r requirements.txt
```

2. **Run the Data Pipeline (Optional)**

If you want to regenerate models and data from scratch, run these notebooks in order:
- `data-exploration.ipynb`
- `vector-search.ipynb`
- `text-classification.ipynb`
- `sentiment-analysis.ipynb`

3. **Launch the Application**
```bash
python gradio-dashboard.py
```

4. **Open in Browser**

Navigate to the local URL displayed in terminal (typically `http://127.0.0.1:7860`)


## 📊 Data Source

**Dataset**: [7k Books with Metadata](https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata) from Kaggle

The dataset includes book titles, authors, descriptions, ratings, and other rich metadata that powers the recommendation engine.
