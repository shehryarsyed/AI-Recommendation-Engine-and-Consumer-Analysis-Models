# Movie Recommendation Engine: NLP, Word Embeddings & LLM-Based Personalization

## Overview

Developed a personalized movie recommendation engine using Natural Language Processing (NLP), machine learning, semantic word embeddings, and Large Language Models (LLMs).

The project analyzes thousands of movie reviews to identify relationships between language, sentiment, and movie attributes. It compares four recommendation approaches and introduces an LLM-powered personalization framework that interprets natural-language requests, extracts positive and negative preferences, and ranks movies based on semantic relevance and review sentiment.

Unlike traditional recommendation systems that rely primarily on ratings or genres, this approach uses the actual language of customer reviews to identify movies that match individual preferences.

## Project Objectives

- Analyze customer reviews to identify frequently discussed movie attributes and relationships.
- Develop and compare multiple NLP-based recommendation approaches.
- Apply pretrained and custom-trained word embeddings to capture semantic relationships.
- Integrate an LLM to interpret user preferences, including negation and importance.
- Compare personalized recommendations against a popularity-based baseline.
- Apply TF-IDF and cosine similarity to identify products with similar customer-review language.

## Methodology

### 1. Exploratory Text Analysis
- Cleaned and normalized movie review text.
- Removed non-English reviews and common stop words.
- Analyzed word frequencies and movie attributes.
- Applied lift analysis to identify relationships between attributes such as humor, acting, dialogue, and storytelling.

### 2. Recommendation Models

**Model 1: Bag-of-Words + Cosine Similarity**
- Converted user requests and reviews into numerical representations using CountVectorizer.
- Calculated cosine similarity between the request and individual reviews.
- Aggregated the 10 most relevant reviews per movie.
- Incorporated VADER sentiment scores into the final recommendation ranking.

**Model 2: Pretrained Word Embeddings**
- Integrated spaCy's `en_core_web_md` pretrained word vectors.
- Represented reviews and user requests using averaged word embeddings.
- Applied cosine similarity to capture semantic relationships beyond exact keyword matches.

**Model 3: Custom Word2Vec**
- Trained a custom Skip-gram Word2Vec model using Gensim.
- Learned domain-specific word relationships from movie reviews.
- Generated 100-dimensional word embeddings.
- Compared recommendation performance against pretrained embeddings and Bag-of-Words.

**Model 4: LLM-Based Personalization**
- Integrated OpenAI GPT-4o-mini to interpret natural-language requests.
- Extracted structured positive, negative, and indifferent preferences.
- Assigned importance weights to individual preferences.
- Converted preference concepts into custom Word2Vec embeddings.
- Applied attribute-level sentiment analysis using VADER.
- Combined semantic relevance, sentiment, and preference penalties into a final movie ranking.

### 3. Popularity-Based Benchmark
Developed a non-personalized baseline using average movie star ratings to evaluate differences between general popularity and personalized recommendations.

### 4. Product Similarity Analysis
- Aggregated movie reviews into movie-level documents.
- Applied TF-IDF vectorization.
- Calculated cosine similarity to identify movies with similar review-language patterns.
- Evaluated potential product competition beyond conventional genre classifications.

## Results & Findings

**Personalized LLM + Custom Word2Vec Recommendations**

| Rank | Movie | Final Score |
|---|---|---:|
| 1 | Bullet Train | 0.521 |
| 2 | The Gentlemen | 0.495 |
| 3 | Ocean's Eleven | 0.475 |

**Other Key Findings**
- Analyzed 7,597 English-language reviews covering 250 movies.
- Compared four recommendation approaches using consistent underlying review data.
- Demonstrated how semantic embeddings produce different rankings from keyword-based methods.
- Incorporated negative preferences and negation into recommendation scoring.
- Demonstrated the difference between personalized recommendations and popularity-based rankings.
- Identified Back to the Future as the closest review-language match to The Hangover among nine selected comparison movies (cosine similarity: 0.248).

## Technology Stack

**Programming:** Python, Google Colab

**Data Analysis:** Pandas, NumPy

**Visualization:** Matplotlib

**Natural Language Processing:** Scikit-learn, CountVectorizer, TF-IDF

**Machine Learning:** Gensim, Word2Vec, spaCy

**Sentiment Analysis:** VADER Sentiment

**Generative AI:** OpenAI API, GPT-4o-mini

**Additional Tools:** JSON, Regular Expressions, Google Colab Secrets

## Key Takeaway

This project demonstrates how traditional NLP techniques, semantic machine learning models, and generative AI can be combined to build more personalized recommendation systems. By interpreting both what users want and what they want to avoid, the system moves beyond popularity-based recommendations toward preference-aware decision-making.

