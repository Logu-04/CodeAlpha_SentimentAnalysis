# CodeAlpha_SentimentAnalysis
# CodeAlpha Data Analytics Internship - Task 4: Sentiment Analysis

Dataset: Amazon Fine Food Reviews (Kaggle, by SNAP), random sample of 50,000 reviews from 568,454.

## Approach
- VADER lexicon to classify each review as positive, neutral or negative
- NRC Emotion Lexicon (NRCLex) to detect specific emotions such as joy, trust and anger
- Compared text sentiment with star ratings and tracked sentiment by year
- Checked VADER against star-based labels with a classification report and confusion matrix

## Key findings
- 88.4% of reviews are positive, 9.7% negative and 2.0% neutral
- Positive text rises with star rating, from 48.7% of 1-star reviews to 96.0% of 5-star reviews
- 931 five-star reviews have negative text and 2,199 one-star reviews have positive text
- Positive share fell from 90.6% (2005) to 87.8% (2012), while the negative share doubled from 5.1% to 10.2%
- VADER agrees with star-based labels 81% of the time, but finds only 40% of negative reviews
- Trust, joy and anticipation are the most common emotions

## Insights for marketing and product teams
- Use genuine praise from positive reviews in campaigns
- Mine negative and mismatched reviews for listing accuracy and quality problems
- Combine star ratings with text sentiment to catch hidden problems
- Monitor sentiment by year to catch drops early

## Limitations
- VADER is lexicon-based and can misread negation (for example "not good at all")
- Neutral reviews are rare, and the model detects them poorly
- NRC emotions count word matches without context

## Tools
Python, pandas, matplotlib, seaborn, vaderSentiment, nrclex, scikit-learn

## Files
- Sentiment_project.ipynb: full analysis notebook

## Dataset
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
