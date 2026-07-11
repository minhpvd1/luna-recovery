---
name: ml-pipeline
description: Machine learning pipeline design. Use for ML projects. Triggers on machine learning, ML, model training, feature engineering, data pipeline, scikit-learn, PyTorch, TensorFlow.
---

# ML Pipeline

## Steps
1. Data collection & cleaning
2. Feature engineering
3. Train/val/test split
4. Model selection
5. Training & hyperparameter tuning
6. Evaluation
7. Deployment

## Scikit-learn
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier

pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('model', RandomForestClassifier())
])
pipe.fit(X_train, y_train)
```

## Rules
- Always split data before any processing
- Use cross-validation for small datasets
- Track experiments (MLflow, W&B)
- Version control data and models