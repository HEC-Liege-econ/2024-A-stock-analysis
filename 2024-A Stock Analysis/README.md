# A Stock Analysis
## Introduction
🌟 Welcome to this repository! 🌟

Understanding stock price fluctuations is a critical challenge for investors and analysts in today’s financial markets. While traditional metrics like earnings reports and market trends remain essential, this project takes a step further by exploring an emerging question:

How does public sentiment—expressed through news articles and social media—impact stock price volatility?

To tackle this question, we gathered and analyzed data for some of the most influential and volatile companies in the market, including:

Apple 🍎

Tesla 🚘

TSMC 🖥️

Microsoft 💻

Nvidia 🎮

Meta 📱

Amazon 📦

Google 🌐

This project contains 3 Jupyter Notebooks and 1 CSV file. 

## Notebook Titled : Reddit

In this notebook, you will find an in-depth analysis of public sentiment regarding the aforementioned stocks and its impact on their prices, using Reddit posts as a sentiment proxy.

### Overview of the Process
1. Data Retrieval:
Reddit posts are imported using the Reddit API.
Stock price data is retrieved via the Yahoo Finance library.

2. Data Cleaning:
A dedicated function is applied to clean and preprocess both the Reddit data and stock price data for further analysis.

3. Sentiment Analysis and Visualization:
Sentiment analysis is performed on the cleaned Reddit posts.
Various visual representations are included to illustrate the sentiment trends and patterns.

4. Predictive Modeling:
Two models are tested to explore the potential of predicting short-term stock price movements based on market sentiment (thus with Reddit serving as the sentiment proxy).

Unfortunately, the pre-visualization of this Notebook does not work on github. However normally, if you upload the file and open it with JupyterNotebook, it should work. 

### Note on Code Implementation

We acknowledge that, in certain parts of the notebook, stock price data is re-imported and re-cleaned multiple times within loops, despite being initially processed at the beginning. While this approach may not be optimal, it was the only way to ensure the proper functionality of the code under the given circumstances.

## NoteBook Titled : ScrapZB

This notebook details the entire process of scraping news articles from the Zone Bourse website.

### Overview

Due to the significant time required for the scraping process, we opted to perform the scraping in a separate notebook. The results of this process were then exported as a CSV file, which can be easily imported and used for further analysis in other notebooks.

## NoteBook Titled : News

In this notebook, we thus use the CSV file done right before and follow a structure similar to the one used for analyzing Reddit posts. However, we were unable to implement the Random Forest model due to issues with the date format from the scraped data. Despite our efforts, we couldn't find a solution to resolve this problem, which limited the scope of the analysis

## Conclusion

To conclude, we had envisioned taking this project further by expanding the dataset and potentially developing a web application. This application would allow users to input the name of a stock and instantly receive insights on market sentiment from the past few days, based on news articles, Reddit posts, or a combination of both. Additionally, users could explore other features, such as stock performance metrics, and even receive notifications when market sentiment shifts significantly.

Unfortunately, due to time and technical constraints, we were unable to implement these features.

## Enjoy your journey through these notebooks !
