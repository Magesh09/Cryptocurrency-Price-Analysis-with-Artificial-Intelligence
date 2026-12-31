# Cryptocurrency trading and price analysis

**A Django learning project that simulates buying and selling cryptocurrency, and charts price trends.**

No real money, coins or exchanges are involved. All trades are simulated.

## What it does

The app has three kinds of user:

| Role | What they can do |
| :-- | :-- |
| Admin | Approve accounts, change coin prices and view the ledger |
| Agent | Buy coins from the platform, sell to customers and view the ledger |
| Customer | Buy coins from an agent, view past purchases and run price analysis |

Every customer purchase is written to a simple ledger table. It is a database record, not a real blockchain.

## Price analysis

The analysis page reads a file of daily prices, scales the values and compares two simple ways of estimating the next price:

- **Standard average:** the mean of the last 100 days
- **Exponential average:** recent days count more than older ones

It draws both against the real prices and reports the error of each. The code also prepares training batches for an LSTM neural network, but the network itself is not built yet. The sample files are historical stock prices, used as test data.

## Built with

Python, Django 2.1, SQLite, pandas, NumPy, scikit-learn, Matplotlib, Bootstrap

## Run it

The file paths are written for Windows.

1. Download and unzip `cryptobitcoin.zip`.
2. Install the packages:

```text
pip install django pandas numpy scikit-learn matplotlib
```

3. In the folder that contains `manage.py`, run:

```text
python manage.py migrate
python manage.py runserver
```

4. Open `http://127.0.0.1:8000`.

The project was written for Django 2.1, so newer versions may need small changes.

## Use it for learning only

This is a demo, not a secure app. It has a fixed admin login, stores passwords and card details as plain text, and runs in debug mode. Never enter real personal or card details, and do not put it online as it is.

## What I would improve next

- Use Django's own accounts, with hashed passwords
- Remove card storage
- Build and test the LSTM model, and compare it with the two averages
- Use real cryptocurrency price data
