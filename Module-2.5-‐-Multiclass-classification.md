
### Overview of Multiclass Classification

| **Concept**                      | **Description**                                                                                     |
|----------------------------------|-----------------------------------------------------------------------------------------------------|
| **Goal**                         | Predict one of multiple possible labels (classes) for a given observation.                            |
| **Type**                         | Supervised learning (requires labeled data for training).                                            |
| **Common Algorithms**            | Logistic regression, decision trees, random forests, neural networks, etc.                           |

### Example: Predicting Flower Species Based on Petal and Sepal Measurements

| **Step**                     | **Description**                                                                                          | **Example** |
|------------------------------|----------------------------------------------------------------------------------------------------------|-------------|
| **Training Data**            | Data used to train the model. Includes multiple feature (x) values and a label (y) with multiple classes.  | N/A         |

#### Example Training Data

| Sepal Length | Sepal Width | Petal Length | Petal Width | Species       |
|--------------|-------------|--------------|-------------|---------------|
| 5.1          | 3.5         | 1.4          | 0.2         | Setosa        |
| 4.9          | 3.0         | 1.4          | 0.2         | Setosa        |
| 5.8          | 2.6         | 4.0          | 1.2         | Versicolor    |
| 6.7          | 3.0         | 5.2          | 2.3         | Virginica     |
| 6.3          | 3.3         | 6.0          | 2.5         | Virginica     |
| 5.5          | 2.4         | 3.8          | 1.1         | Versicolor    |

### Training the Model

| **Step**             | **Description**                                                                 |
|----------------------|---------------------------------------------------------------------------------|
| **Algorithm**        | Use an algorithm (e.g., logistic regression, neural network) to fit the training data to a model. |
| **Model Function**   | The function calculates the probability of each class for a given set of feature values. |

### Evaluating the Model

| **Step**            | **Description**                                                                 |
|---------------------|---------------------------------------------------------------------------------|
| **Validation Data** | Separate data to test the model's accuracy.                                     |

#### Example Validation Data

| Sepal Length | Sepal Width | Petal Length | Petal Width | Species       |
|--------------|-------------|--------------|-------------|---------------|
| 5.0          | 3.0         | 1.6          | 0.2         | Setosa        |
| 6.0          | 3.4         | 4.5          | 1.6         | Versicolor    |
| 6.8          | 3.2         | 5.9          | 2.3         | Virginica     |

### Predicted vs Actual Results

| Sepal Length | Sepal Width | Petal Length | Petal Width | Actual Species    | Predicted Species |
|--------------|-------------|--------------|-------------|-------------------|-------------------|
| 5.0          | 3.0         | 1.6          | 0.2         | Setosa            | Setosa            |
| 6.0          | 3.4         | 4.5          | 1.6         | Versicolor        | Versicolor        |
| 6.8          | 3.2         | 5.9          | 2.3         | Virginica         | Virginica         |

### Evaluation Metrics

| **Metric**      | **Description**                                                                                   | **Formula**                       | **Example Calculation**        |
|-----------------|---------------------------------------------------------------------------------------------------|-----------------------------------|--------------------------------|
| **Accuracy**    | Proportion of correct predictions across all classes.                                              | \( \frac{\text{Correct Predictions}}{\text{Total Observations}} \) | Example: 3/3 = 1.0          |

### Key Points

- **Multiclass classification**: Predicts one of several possible labels.
- **Supervised learning**: Uses labeled training data.
- **Model training**: Fits a function to the data (e.g., logistic regression, neural network).
- **Model evaluation**: Uses accuracy and other metrics to assess performance.
- **Example**: Predicting flower species (Setosa, Versicolor, Virginica) based on measurements.
