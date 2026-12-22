# Machine learning practice

Scripts and notebooks from learning classical machine learning, plus a few first neural networks. Study code, kept as written.

| File | Topic |
|---|---|
| `practicelinearegression.py`, `practicelinearegression2.py` | Linear regression with gradient descent, from scratch in NumPy |
| `projectlinearreg.py` | Linear regression on the Ecommerce Customers dataset |
| `projectlogisticregression.py` | Logistic regression, with cleaning and exploratory plots |
| `test1.py` | Predicting the next day's AAPL close with linear regression |
| `test2.py` | Regression on the Telco customer churn data |
| `test3.py` | Exploratory analysis and regression on `data.csv` |
| `titanicsurvival.py`, `titanic_survival.ipynb` | Titanic survival, comparing scikit-learn models and XGBoost |
| `digit recognition.py`, `cifar10imageclassification.py` | CNNs on MNIST and CIFAR-10 (TensorFlow) |
| `catordog.py` | Cat vs dog classifier on a pretrained VGG16 |
| `kaggle/` | Kaggle notebooks: heart disease, housing prices, Titanic |
| `model1.py` | Unrelated experiment: generating PowerPoint slides with Gemini (needs an API key in `.env`) |

## Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow yfinance
python practicelinearegression.py
```

The Titanic and Telco CSVs are in the repo. Some scripts read other datasets from a local Windows path, so change the path first.
