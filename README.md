# Machine learning practice

Scripts and notebooks from learning classical machine learning, plus a few first neural networks. Study code, kept as written.

| File | Topic |
|---|---|
| `practicelinearegression.py`, `practicelinearegression2.py` | Linear regression with gradient descent, from scratch in NumPy |
| `projectlinearreg.py` | Linear regression on the Ecommerce Customers dataset |
| `projectlogisticregression.py` | Logistic regression on breast cancer data (malignant or benign) |
| `test1.py` | Predicting the next day's AAPL close with linear regression |
| `test2.py` | Predicting customer churn on the Telco data with logistic regression |
| `test3.py` | Recency, frequency and spend per customer from the retail sales in `data.csv`, then a random forest |
| `titanic_survival.ipynb` | Titanic survival with a random forest (`titanicsurvival.py` is an early start that only loads the data) |
| `digit recognition.py`, `cifar10imageclassification.py` | CNNs on MNIST and CIFAR-10 (TensorFlow) |
| `catordog.py` | Unfinished: the imports and paths for a cat vs dog classifier on VGG16 |
| `kaggle/` | Kaggle notebooks: heart disease, housing prices, Titanic |
| `model1.py` | Unrelated experiment: generating PowerPoint slides with Gemini (needs an API key in `.env`) |

## Run

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost tensorflow yfinance
python practicelinearegression.py
```

The Titanic and Telco CSVs are in the repo. Some scripts read other datasets from a local Windows path, so change the path first.
