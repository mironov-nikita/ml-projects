# house-prices-pytorch

Neural network for kaggle [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques), predicts price of a house in Ames, Iowa from 79 features.

train and test are joined, missing values filled with 0, categorical columns one-hot (pd.get_dummies), 310 features in the end. MLP 310 - 256 - 128 - 64 - 1 with batchnorm and dropout. Loss is MSE between log1p(prediction) and log1p(price), kaggle scores this competition by RMSE of logs so 10k error on a cheap house costs more than on expensive one.

data_description.txt says what every column means

```
pip install torch pandas
python code_house_prices.py
```

1 trains 100 epochs, 2 predicts test.csv and saves submission.csv for kaggle
