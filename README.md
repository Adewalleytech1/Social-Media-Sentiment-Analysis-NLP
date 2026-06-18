# Social Media Sentiment Analysis Using NLP

## Project Overview

This project applies Natural Language Processing (NLP) techniques to analyze social media posts and classify their sentiments as Positive, Negative, or Neutral.

The analysis includes text preprocessing, sentiment classification using TextBlob, sentiment distribution visualization, and word cloud generation to identify commonly used words within the dataset.

This project demonstrates how NLP can be used to extract meaningful insights from textual data and understand public sentiment on social media platforms.

---

## Objectives

The main objectives of this project are:

* Perform text preprocessing on social media posts.
* Remove stopwords and clean textual data.
* Apply sentiment analysis using TextBlob.
* Classify text into Positive, Negative, and Neutral sentiments.
* Visualize sentiment distribution.
* Generate a word cloud to identify frequently occurring words.
* Gain insights into user opinions and emotions.

---

## Dataset Information

The dataset contains social media posts collected from multiple platforms and countries.

### Dataset Features

* Text
* Sentiment
* Platform
* Likes
* Retweets
* Country
* Timestamp
* User Information

### Dataset Summary

* Total Records: 732
* Text-Based Posts: 732
* Sentiment Categories: Multiple emotional labels
* Platforms: Instagram, Twitter, Facebook
* Countries Represented: 34

---

## Tools and Libraries Used

* Python
* Pandas
* NLTK
* TextBlob
* Matplotlib
* WordCloud

---

## Project Workflow

### 1. Data Loading

The dataset was loaded into a Pandas DataFrame and inspected for structure, data types, and completeness.

### 2. Text Preprocessing

The text data was cleaned through:

* Converting text to lowercase
* Tokenization
* Removing stopwords
* Filtering non-alphabetic characters

A new column named **Clean_Text** was created for further analysis.

### 3. Sentiment Analysis

TextBlob was used to calculate sentiment polarity scores.

Classification rules:

* Polarity > 0 → Positive
* Polarity < 0 → Negative
* Polarity = 0 → Neutral

A new column named **Predicted_Sentiment** was generated.

### 4. Sentiment Visualization

A bar chart was created to visualize the distribution of sentiment categories across the dataset.

### 5. Word Cloud Generation

A word cloud was generated using the cleaned text to highlight the most frequently occurring words.

---

## Results

### Sentiment Distribution

| Sentiment | Count |
| --------- | ----: |
| Neutral   |   376 |
| Positive  |   254 |
| Negative  |   102 |

### Key Findings

* Neutral sentiment was the most common category.
* Positive sentiment accounted for a significant portion of the posts.
* Negative sentiment represented the smallest category.
* Most social media posts expressed neutral or descriptive opinions rather than strong emotions.

---

## Word Cloud Insights

The word cloud highlighted frequently occurring words such as:

* Feeling
* Beauty
* Day
* Exploring
* Joy
* Creativity
* Adventure
* Heart
* Gratitude

These words suggest that many posts focused on personal experiences, emotions, creativity, exploration, and positive lifestyle activities.

---

## Visualizations

### Sentiment Distribution Chart

The sentiment distribution chart provides a clear comparison of Positive, Neutral, and Negative sentiments across all social media posts.

### Word Cloud

The word cloud visually represents the most common words in the dataset, with larger words indicating higher frequency.

---

## Conclusion

This project demonstrates the practical application of Natural Language Processing techniques for sentiment analysis.

By cleaning textual data, analyzing sentiment polarity, and visualizing text patterns, valuable insights can be extracted from social media content.

The results show that most posts in the dataset express neutral or positive sentiments, while negative sentiment appears less frequently.

This project highlights how NLP can be used to understand user opinions, monitor public sentiment, and support data-driven decision-making.

---

## Repository Contents

* Social_Media_Sentiment_Analysis.ipynb
* cleaned_sentiment_dataset.xlsx
* sentiment_distribution.png
* wordcloud.png
* README.md

---

## Author

**Lateef Adewale Waliu**

Data Analyst Intern

Codveda Technologies

GitHub: https://github.com/Adewalleytech1
