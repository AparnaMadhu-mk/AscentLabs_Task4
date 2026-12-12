# Scam Message Detection

Classifies SMS messages as **scam** or **safe** using TF-IDF and Logistic Regression.

## Dataset
6,065 messages: 5,020 safe (82.8%) and 1,045 scam (17.2%).

## Steps
1. Explored the data
2. Cleaned the text and replaced links, money, phone numbers and other numbers with tokens
3. Split the data 80/20 (stratified), then applied TF-IDF
4. Trained Naive Bayes and Logistic Regression
5. Evaluated with precision, recall and a confusion matrix
6. Checked wrong predictions and tested new messages

## Results (scam class)
- **Logistic Regression:** 97.6% precision, 95.7% recall
- **Naive Bayes:** 100% precision, 86.1% recall

I chose Logistic Regression because it misses fewer scams.

## Limitations
- Tested on only one train/test split
- Reads only the text, not the sender or where a link goes
- Can miss new kinds of scams, such as "Hi beta, this is mum..."

## How to Run
Open `scam_detection.ipynb` in Google Colab, run all cells and upload `scam_messages.csv` when asked.

## Tools
Python, pandas, scikit-learn
