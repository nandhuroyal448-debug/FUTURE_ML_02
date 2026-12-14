# Support Ticket Classification using Machine Learning

## Project Overview
This project uses Machine Learning and Natural Language Processing (NLP) to automatically classify customer support messages into different categories.

The main goal is to help customer support teams identify the type of customer issue quickly.

## Dataset
- Dataset: Bitext Customer Support Dataset
- Source: Hugging Face
- Total records: 26,872
- Features: Instruction, Category, Intent, Response and Flags

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression

## Project Workflow
1. Loaded the customer support dataset.
2. Checked missing values and duplicate records.
3. Explored customer support categories.
4. Visualized category distribution.
5. Split the dataset into training and testing sets.
6. Converted text messages into numerical features using TF-IDF.
7. Trained a Logistic Regression model.
8. Predicted categories for customer messages.
9. Evaluated the model using accuracy, classification report and confusion matrix.
10. Tested the model with new customer messages.

## Model Performance
- Algorithm: Logistic Regression
- Feature Extraction: TF-IDF
- Test Accuracy: 99.61%

Note: This accuracy was obtained using a synthetic customer support dataset. Performance on real-world customer messages may be different.

## Sample Predictions

| Customer Message | Predicted Category |
|---|---|
| I have not received my refund | REFUND |
| I cannot log in to my account | ACCOUNT |
| I have a problem with my payment | PAYMENT |
| Where is my delivery? | DELIVERY |
| I want to cancel my order | ORDER |

## Conclusion
This project demonstrates how Machine Learning and NLP can be used to classify customer support messages automatically. It provides a beginner-friendly example of text classification using Python and Scikit-learn.
