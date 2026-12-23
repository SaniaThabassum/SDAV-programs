# Open-Ended Program 1: Spam Email Detection Using Naive Bayes & Bayes' Theorem

## Aim
To develop a spam email detection system using Naive Bayes classification and Bayes' Theorem to classify emails as spam or legitimate (ham) based on their content and probability of occurrence.

## Objectives
- To understand the fundamentals of probability and Bayes' Theorem.
- To understand the working principle of the Naive Bayes classification algorithm.
- To preprocess and analyze email text data.
- To identify important words and patterns associated with spam emails.
- To calculate the probability of an email belonging to spam or ham categories.
- To train a Naive Bayes classification model using labeled email data.
- To evaluate the performance of the classification model.
- To visualize and interpret the classification results.

## Theory

### 1. Probability
Probability measures the likelihood of an event occurring. In spam detection, probability is used to estimate whether an email belongs to the spam or legitimate category.

### 2. Bayes' Theorem
Bayes' Theorem calculates the probability of an event based on previously available information.

**Formula:**

P(A|B) = [P(B|A) × P(A)] / P(B)

Where:
- P(A|B) = Posterior probability.
- P(B|A) = Likelihood.
- P(A) = Prior probability.
- P(B) = Evidence.

In spam detection, Bayes' Theorem helps calculate the probability that an email is spam based on the words it contains.

### 3. Naive Bayes Classifier
Naive Bayes is a supervised machine learning classification algorithm based on Bayes' Theorem. It assumes that the features (words) are conditionally independent given the class.

It calculates the probability of an email belonging to different categories and assigns the category with the highest probability.

### 4. Spam and Ham Classification
- **Spam:** Unwanted or promotional emails that may contain suspicious links, advertisements or misleading messages.
- **Ham:** Legitimate emails that are useful and relevant to the recipient.

The classification system analyzes email content and predicts whether the message is spam or ham.

### 5. Text Preprocessing
Text preprocessing prepares email content for classification. It may include:
- Converting text to lowercase.
- Removing punctuation and special characters.
- Removing unnecessary words (stop words).
- Tokenization of email content.
- Converting text into numerical features using techniques such as Bag of Words or TF-IDF.

### 6. Model Evaluation
The performance of the spam detection model can be evaluated using:
- **Accuracy:** Percentage of correctly classified emails.
- **Precision:** Proportion of predicted spam emails that are actually spam.
- **Recall:** Proportion of actual spam emails correctly identified.
- **F1-Score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Shows correct and incorrect classification results.

## Libraries Used
- **NumPy:** For numerical computations and array operations.
- **Pandas:** For loading, processing and analyzing email datasets.
- **Matplotlib:** For visualizing classification results.
- **Scikit-learn:** For text vectorization, Naive Bayes classification and model evaluation.

## Methodology
1. Import the required Python libraries.
2. Load the email dataset containing spam and ham messages.
3. Explore and understand the dataset.
4. Preprocess the email text by removing unnecessary characters and words.
5. Convert the email text into numerical features.
6. Divide the dataset into training and testing sets.
7. Train the Naive Bayes classification model.
8. Calculate the probabilities of spam and ham using Bayes' Theorem.
9. Predict the categories of test emails.
10. Evaluate the model using accuracy, precision, recall and F1-score.
11. Generate a confusion matrix to analyze classification performance.
12. Interpret the results and draw conclusions.

## Expected Outputs
- Email dataset analysis.
- Preprocessed email text.
- Numerical representation of email content.
- Spam and ham classification results.
- Predicted email categories.
- Model accuracy, precision, recall and F1-score.
- Confusion matrix visualization.
- Final statistical interpretation and conclusion.

## Applications
- **Email Services:** Automatically filtering unwanted emails.
- **Cybersecurity:** Identifying suspicious and potentially harmful email messages.
- **Business:** Filtering unwanted promotional and bulk emails.
- **Communication Platforms:** Improving email organization and user experience.
- **Machine Learning:** Understanding probabilistic classification techniques.

## Conclusion
Spam email detection using Naive Bayes and Bayes' Theorem demonstrates the practical application of probability and machine learning in text classification. The model calculates the probability of an email belonging to spam or ham categories based on its content. By evaluating classification performance using accuracy, precision, recall and F1-score, the effectiveness of the model can be analyzed. This experiment demonstrates how probabilistic methods can solve real-world classification problems.

## Course Outcomes
- **CO1:** Apply fundamental concepts of probability, including axioms, conditional probability, and theorems such as total probability and Bayes' theorem, to solve real-world engineering problems.
