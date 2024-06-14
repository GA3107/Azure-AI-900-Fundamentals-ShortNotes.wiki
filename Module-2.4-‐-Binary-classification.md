### Overview of Binary Classification

Binary classification is a supervised machine learning technique used to predict one of two possible labels (true/false or 0/1). It involves training, validating, and evaluating models through multiple iterations.

| **Concept**                      | **Description**                                                                                     |
|----------------------------------|-----------------------------------------------------------------------------------------------------|
| **Goal**                         | Predict one of two possible labels (e.g., true/false, yes/no) for a given observation.              |
| **Type**                         | Supervised learning (requires labeled data for training).                                           |
| **Common Algorithms**            | Logistic regression, decision trees, support vector machines, etc.                                  |

### Example: Predicting Diabetes Based on Blood Glucose Levels

| **Step**                     | **Description**                                                                                          | **Example** |
|------------------------------|----------------------------------------------------------------------------------------------------------|-------------|
| **Training Data**            | Data used to train the model. Includes multiple feature (x) values and a label (y) that is either 1 or 0. | N/A         |

#### Example Training Data

| Blood Glucose (x) | Diabetic? (y) |
|-------------------|---------------|
| 67                | 0             |
| 103               | 1             |
| 114               | 1             |
| 72                | 0             |
| 116               | 1             |
| 65                | 0             |

### Training the Model

| **Step**             | **Description**                                                                 |
|----------------------|---------------------------------------------------------------------------------|
| **Algorithm**        | Use an algorithm (e.g., logistic regression) to fit the training data to a model.|
| **Model Function**   | The function calculates the probability of the label being true (1) for a given feature value. |

### Evaluating the Model

| **Step**            | **Description**                                                                 |
|---------------------|---------------------------------------------------------------------------------|
| **Validation Data** | Separate data to test the model's accuracy.                                     |

#### Example Validation Data

| Blood Glucose (x) | Diabetic? (y) |
|-------------------|---------------|
| 66                | 0             |
| 107               | 1             |
| 112               | 1             |
| 71                | 0             |
| 87                | 1             |
| 89                | 1             |

### Predicted vs Actual Results

| Blood Glucose (x) | Actual Diabetes Status (y) | Predicted Diabetes Status (\(\hat{y}\)) |
|-------------------|----------------------------|----------------------------------------|
| 66                | 0                          | 0                                      |
| 107               | 1                          | 1                                      |
| 112               | 1                          | 1                                      |
| 71                | 0                          | 0                                      |
| 87                | 1                          | 0                                      |
| 89                | 1                          | 1                                      |

### Evaluation Metrics

| **Metric**      | **Description**                                                                                  | **Formula**                          | **Example Calculation**           |
|-----------------|--------------------------------------------------------------------------------------------------|--------------------------------------|-----------------------------------|
| **Confusion Matrix** | Matrix showing correct and incorrect predictions.                                               | N/A                                  | See Below                         |
| **Accuracy**        | Proportion of correct predictions.                                                                | \( \frac{TP + TN}{TP + TN + FP + FN} \) | \( \frac{2 + 3}{2 + 1 + 0 + 3} = 0.83 \) |
| **Recall**          | Proportion of actual positives correctly identified.                                              | \( \frac{TP}{TP + FN} \)              | \( \frac{3}{3 + 1} = 0.75 \)      |
| **Precision**       | Proportion of predicted positives that are true positives.                                        | \( \frac{TP}{TP + FP} \)              | \( \frac{3}{3 + 0} = 1.0 \)       |
| **F1-Score**        | Harmonic mean of precision and recall.                                                            | \( \frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}} \) | \( \frac{2 \times 1.0 \times 0.75}{1.0 + 0.75} = 0.86 \) |

### Confusion Matrix

|                  | **Actual: No (0)** | **Actual: Yes (1)** |
|------------------|-------------------|--------------------|
| **Predicted: No (0)** | True Negatives (TN) = 2  | False Negatives (FN) = 1 |
| **Predicted: Yes (1)** | False Positives (FP) = 0 | True Positives (TP) = 3  |

### Key Points

- **Binary classification**: Predicts one of two labels.
- **Supervised learning**: Uses labeled training data.
- **Model training**: Fits a function to the data (e.g., logistic regression).
- **Model evaluation**: Uses metrics like accuracy, recall, precision, and F1-score.
- **Confusion matrix**: Visual tool to understand correct and incorrect predictions.

