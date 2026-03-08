# Movie Recommender System

This repository contains a content-based Movie Recommender System built using machine learning techniques to suggest similar movies based on their metadata. The system analyzes movie attributes such as genres, keywords, cast, and crew to identify patterns and recommend films with similar content.

## Project Overview

The recommendation engine uses textual information from movie datasets to generate feature representations for each film. These features are transformed into numerical vectors, and similarity is measured to identify movies that are closely related in content.

The objective of this project is to demonstrate how natural language processing and vector similarity techniques can be applied to build a recommendation system that produces meaningful movie suggestions.

## Features

- Content-based movie recommendation using metadata similarity  
- Text preprocessing and feature engineering  
- Word stemming for normalization  
- Vectorization using CountVectorizer  
- Similarity measurement using cosine similarity  
- Efficient recommendation retrieval using precomputed similarity scores  
- Model artifact saving for deployment or reuse  

## How It Works

### 1. Data Preparation
Relevant movie information such as genres, keywords, cast, and crew is extracted and combined into a single textual feature called `tags`.

### 2. Text Preprocessing
The text data is cleaned and normalized before vectorization:
- Words are converted into a uniform format  
- Stemming is applied so related words share the same root form  
- Unnecessary spaces and formatting issues are removed  

### 3. Vectorization
The processed tags are converted into numerical vectors using `CountVectorizer`, with the most frequent words selected as features.

### 4. Similarity Calculation
Cosine similarity is computed between movie vectors to determine how closely related movies are to one another.

### 5. Recommendation Generation
When a movie title is provided, the system identifies its similarity scores and returns the top most similar movies.

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- NLTK  
- Pickle  

