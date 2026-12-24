# SMS Spam Detection

A machine learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) and Multinomial Naive Bayes.

## Project Overview

This project uses the SMS Spam Collection dataset to train a machine learning model that identifies spam messages based on their text content.

The model converts text messages into numerical features using TF-IDF and uses Multinomial Naive Bayes for classification.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project Workflow

1. Loaded and explored the SMS dataset.
2. Checked missing values and removed duplicate messages.
3. Analyzed ham and spam message distribution.
4. Split the dataset into training and testing sets.
5. Converted text messages into numerical features using TF-IDF.
6. Trained a Multinomial Naive Bayes classifier.
7. Evaluated the model using accuracy, precision, recall, F1-score, and a confusion matrix.
8. Tested the model with custom SMS messages.

## Model Performance

The model achieved the following results on the test dataset:

| Metric | Score |
|---|---:|
| Accuracy | 95.26% |
| Spam Precision | 100% |
| Spam Recall | 63% |
| Spam F1-score | 77% |

**Note:** Although the model achieved high accuracy, its spam recall indicates that some spam messages were incorrectly classified as ham.

## Project Structure

```text
sms-spam-detection/
├── SMS-Spam-Detection.ipynb
├── SMSSpamCollection
└── README.md
```

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/sms-spam-detection.git
   ```

2. Open the notebook using Google Colab or Jupyter Notebook.

3. Make sure the dataset file is available at the path expected by the notebook.

4. Run the notebook cells sequentially to train and test the model.

## Dataset

SMS Spam Collection Dataset, containing SMS messages labelled as ham or spam.

## Future Improvements

- Experiment with other machine learning classification algorithms.
- Improve spam recall.
- Tune model parameters and compare performance.

---

**Built as a hands-on machine learning project to understand text classification and NLP fundamentals.**
