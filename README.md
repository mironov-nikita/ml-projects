# titanic-pytorch

Predicting who survived the Titanic with a simple neural network in pytorch. One of my first ml projects.

train_and_test2.csv is titanic passengers (1309 rows) already turned into numbers. I use class, sex, age, siblings/spouses, parents/children, fare and port, missing age and fare are filled with median. First 80% of rows is train, last 20% test.

MLP 7 - 32 - 64 - 32 - 1 with sigmoid at the end, BCELoss, Adam. Best accuracy i got on test was about 89%

```
pip install torch pandas
python main.py
```

1 trains 10 epochs, 2 test loss, 3 accuracy. Weights are saved to checkpoints/
