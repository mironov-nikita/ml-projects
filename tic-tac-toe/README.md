# tic-tac-toe

Small neural network that learns tic-tac-toe by playing against itself (reinforcement learning, no dataset)

Board is 9 numbers, 1 is X, -1 is O, 0 empty. MLP 9 - 18 - 18 - 9 gives a value for every square and the bot picks the best free one. While training the model plays both sides and with probability 0.2 makes a random move so it tries new things. After the game every move gets +1 for the winner, -1 for the loser, 0 for draw, discounted for earlier moves because first moves affect the result less.

```
pip install torch
python main.py
```

1 trains (100 x 100 games), 2 play against it. You are O, squares are

```text
1 2 3
4 5 6
7 8 9
```
