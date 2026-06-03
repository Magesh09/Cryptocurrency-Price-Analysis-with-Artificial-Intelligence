# Cryptocurrency Price Analysis with Artificial Intelligence

## Complete Project Setup, Reset and Testing Guide

---

## 1. Stop Django Server

Press:

```text
Ctrl + C
```

---

## 2. Reset Database

```bash
rm db.sqlite3

find users/migrations -type f ! -name "__init__.py" -delete
find agents/migrations -type f ! -name "__init__.py" -delete
find admins/migrations -type f ! -name "__init__.py" -delete

python manage.py makemigrations users
python manage.py makemigrations agents
python manage.py makemigrations admins

python manage.py migrate
```

---

## 3. Insert Default Cryptocurrency Data

Open Django Shell:

```bash
python manage.py shell
```

Paste the following:

```python
from admins.models import cryptcurrencyratemodel

cryptcurrencyratemodel.objects.create(
    currencytype='Bitcoin',
    doller=8152.5,
    rupee=680000,
    originalprice=8152.5
)

cryptcurrencyratemodel.objects.create(
    currencytype='Etherium',
    doller=173.27,
    rupee=14500,
    originalprice=173.27
)

cryptcurrencyratemodel.objects.create(
    currencytype='Ripple',
    doller=0.243036,
    rupee=20,
    originalprice=0.243036
)

cryptcurrencyratemodel.objects.all()

exit()
```

Expected Output:

```text
<QuerySet [
<cryptcurrencyratemodel: Bitcoin>,
<cryptcurrencyratemodel: Etherium>,
<cryptcurrencyratemodel: Ripple>
]>
```

---

## 4. Start Project

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

---

# Testing Flow

## 5. Register User

Click:

```text
Users
```

Register:

```text
Name     : Magesh
Email    : magesh@test.com
Password : 123456
```

---

## 6. Register Agent

Click:

```text
Agents
```

Register:

```text
Name     : Shanthi
Email    : shanthi@test.com
Password : 123456
```

---

## 7. Login as Admin

```text
Username : admin
Password : admin
```

---

## 8. Activate User

```text
Admin
↓
Users
↓
Activate Magesh
```

---

## 9. Activate Agent

```text
Admin
↓
Agents
↓
Activate Shanthi
```

---

## 10. Login as Agent

```text
Email    : agent@test.com
Password : 123456
```

---

## 11. Agent Buy Cryptocurrency

```text
Buy
↓
Bitcoin
↓
Quantity = 10
↓
Buy
```

Expected:

```text
Agent successfully purchases cryptocurrency.
```

---

## 12. Verify Agent Inventory

Open:

```text
BitBucket
```

Expected:

```text
Purchased Cryptocurrency
Agent Holdings
Available Quantity
```

---

## 13. Verify Agent Ledger

Open:

```text
Block Bucket
```

Expected:

```text
Blockchain Ledger Entries
Transaction History
```

---

## 14. Login as User

```text
Email    : magesh@test.com
Password : 123456
```

---

## 15. User Start Trading

```text
Start Trading
↓
Bitcoin
↓
Quantity = 1
↓
Buy
```

Expected:

```text
Purchase Successful
```

---

## 16. Verify User Wallet

Open:

```text
BitBucket
```

Expected:

```text
Owned Coins
Purchased Coins
Wallet Holdings
```

---

## 17. Verify Admin Ledger

Login as:

```text
Username : admin
Password : admin
```

Open:

```text
BitBlock
```

Expected:

```text
All Transactions
Blockchain Ledger Entries
```

---

## 18. Test Prediction Module

Login as User.

Open:

```text
Prediction
```

Upload:

```text
aa.us.txt
```

Expected:

```text
Prediction Result
Analysis Output
Graph (if implemented)
```

---



# Demo Flow

```text
Admin
↓
Activate User
↓
Activate Agent

Agent
↓
Login
↓
Buy Bitcoin
↓
View Inventory

User
↓
Login
↓
Start Trading
↓
Buy Bitcoin
↓
View Wallet
↓
Run Prediction

Admin
↓
View Ledger
↓
Verify Transactions
```

---

# Project Successfully Tested

The project is considered successfully tested when:

* User Registration works
* Agent Registration works
* Admin Activation works
* Agent can buy cryptocurrency
* User can buy cryptocurrency
* Wallets are updated
* Ledger entries are created
* Prediction module executes successfully
