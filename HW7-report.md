## Q1. Dataset Creation

### Topic

I chose to classify emails based on whether they are **school-related (on-topic)** or **not school-related (off-topic)**.

### Dataset Description

The dataset was divided into two groups: a training set and a testing set.

**Training Dataset:**
- 20 on-topic emails (school-related)
- 20 off-topic emails (non-school-related)

**Testing Dataset:**
- 5 on-topic emails
- 5 off-topic emails

Each email was stored as a separate plain-text file. The content of each email was short and focused, containing only the main message without any HTML formatting.

The training and testing datasets contain completely different emails to ensure that the classifier is evaluated on unseen data. This helps provide a more accurate measure of how well the classifier generalizes.

### Observations

The two categories were designed to have distinct vocabulary. School-related emails often contain words such as “assignment,” “class,” “exam,” and “professor,” while non-school emails include terms like “sale,” “order,” “subscription,” and “event.” This distinction helps the classifier learn meaningful patterns between the two categories.

## Q2. Naive Bayes Classifier

### Process

I used the Naive Bayes classifier from `docclass.py` to classify emails as **on-topic (school-related)** or **off-topic (non-school-related)**.

First, I trained the classifier using the training dataset:
- 20 on-topic emails (school-related)
- 20 off-topic emails (non-school-related)

Each email was read as a plain text document and passed into the `train()` function with its corresponding label.

After training, I tested the classifier using 10 new emails (5 on-topic and 5 off-topic) by passing each email into the `classify()` function.

---

### Results

| Email        | Predicted  | Actual    |
|--------------|-----------|----------|
| email41.txt  | on-topic  | on-topic |
| email42.txt  | on-topic  | on-topic |
| email43.txt  | on-topic  | on-topic |
| email44.txt  | on-topic  | on-topic |
| email45.txt  | on-topic  | on-topic |
| email46.txt  | off-topic | on-topic |
| email47.txt  | off-topic | on-topic |
| email48.txt  | off-topic | on-topic |
| email49.txt  | off-topic | on-topic |
| email50.txt  | off-topic | on-topic |

---

### Analysis of Incorrect Classifications

The classifier correctly identified all 5 on-topic emails. However, it incorrectly classified all 5 off-topic emails as **on-topic**.

Several factors may have caused these errors:

- **Word overlap:** Off-topic emails contained common words such as “reminder,” “update,” or “available,” which also frequently appear in school-related emails.
- **Short messages:** Many emails were very short, giving the classifier limited information to work with.
- **Lack of strong distinguishing words:** Some off-topic emails did not include clear indicators like “sale,” “discount,” or “offer,” making them harder to separate from school emails.
- **Training bias:** The classifier may have learned stronger patterns for on-topic emails, causing it to favor that category.

---

### Conclusion

The classifier performed well for identifying on-topic emails but struggled to correctly classify off-topic emails. This suggests that while the model captures general patterns, it may require better feature selection or tuning to improve performance on more ambiguous messages.

## Q3. Confusion Matrix

### Confusion Matrix

|                      | Predicted On-Topic | Predicted Off-Topic |
|----------------------|-------------------|--------------------|
| **Actual On-Topic**  | 5 (True Positive) | 0 (False Negative) |
| **Actual Off-Topic** | 5 (False Positive)| 0 (True Negative)  |

---

### Performance Analysis

The classifier correctly identified all on-topic emails, resulting in 5 true positives and 0 false negatives. However, it incorrectly classified all off-topic emails as on-topic, resulting in 5 false positives and 0 true negatives.

This indicates that the classifier is strongly biased toward predicting emails as on-topic. While it performs well at identifying relevant emails, it struggles to correctly filter out irrelevant ones.

---

### Preference: False Positives vs False Negatives

I would prefer an email classifier to have more false positives than false negatives.

Missing an important email (false negative) could lead to missed deadlines or important information. In contrast, a false positive only results in seeing an irrelevant email, which is less harmful and easier to ignore.

## Q4. Precision and Accuracy

### Formulas

- **Accuracy** = (TP + TN) / (TP + TN + FP + FN)  
- **Precision** = TP / (TP + FP)  

---

### Calculations

From the confusion matrix:

- TP (True Positives) = 5  
- TN (True Negatives) = 0  
- FP (False Positives) = 5  
- FN (False Negatives) = 0  

**Accuracy:**

Accuracy = (5 + 0) / (5 + 0 + 5 + 0)  
Accuracy = 5 / 10 = **0.5 (50%)**

**Precision:**

Precision = 5 / (5 + 5)  
Precision = 5 / 10 = **0.5 (50%)**

---

### Interpretation

The accuracy of 50% indicates that the classifier is only correct half of the time, which is relatively low.

The precision of 50% means that when the classifier predicts an email as on-topic, it is correct only half of the time.

These results show that while the classifier can identify on-topic emails, it struggles to distinguish them from off-topic emails, leading to many false positives.
