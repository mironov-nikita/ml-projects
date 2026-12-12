# spam-classifier

Small neural network that says if an sms is spam. pytorch + tf-idf from scikit-learn

```text
exit: 9
train and validation: 1
test my text: 2
2
input text you want to check:
Congratulations! You won a free ticket, call now to claim your prize
99 %
...
input text you want to check:
Hey, are we still meeting for lunch tomorrow?
0 %
```

Data is [SMS Spam Collection](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv), 5572 messages, ~13% spam, it downloads by itself. Split 80/10/10 stratified so every part has the same share of spam.

Text goes to tf-idf (2500 most frequent words, english stop words removed), then MLP 2500 - 128 - 32 - 1 with relu and dropout, BCEWithLogitsLoss and Adam. Weights are saved only when validation loss gets better.

```
pip install -r requirements.txt
python main.py
```

1 trains 3 epochs (continues from saved weights if there are), 2 checks your own text
