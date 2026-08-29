# kaggle_coronavirus_tweets
# COVID-19 Tweet Sentiment Analysis

## Overview
This project performs sentiment analysis on tweets collected during the 
COVID-19 pandemic, using the [Kaggle Coronavirus Tweets NLP dataset](link) 
(41,157 tweets, 5 sentiment classes: Extremely Negative, Negative, Neutral, 
Positive, Extremely Positive).

## Methodology
The sentiment labels were first encoded into numerical values, and the tweet 
texts were tokenized and padded using Keras' Tokenizer and pad_sequences 
utilities. The model architecture consists of an Embedding layer, an LSTM 
layer, Dropout for regularization, and a Dense output layer with softmax 
activation for the five sentiment classes.

## Results
The model was trained and evaluated using loss and accuracy metrics, 
achieving approximately **73% validation accuracy**. Training and validation 
loss/accuracy curves were plotted to monitor overfitting and guide 
hyperparameter tuning (dropout rate, epoch count).

<img width="1203" height="553" alt="Screenshot_20260829_224733_Chrome" src="https://github.com/user-attachments/assets/39e51395-c71c-4438-981f-d63190690f69" />

<img width="589" height="415" alt="Screenshot_20260829_224802_Chrome" src="https://github.com/user-attachments/assets/1e6896aa-87cb-48bf-afe8-7f2dc8eb4156" />




