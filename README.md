[6:59 pm, 23/06/2026] Sri Maaa: import json
import os
from datetime import datetime
from collections import Counter
import matplotlib.pyplot as plt

TRANSACTION_FILE = "transactions.json"
CATEGORY_FILE = "categories.json"

DEFAULT_CATEGORIES = [
    "Food", "Transport", "Shopping",
    "Utilities", "Education",
    "Healthcare", "Entertainment"
]


class ExpenseTracker:

    def _init_(self):
        self.transactions = self.load_data(TRANSACTION_FILE, [])
        self.categories = self.load_data(CATEGORY_FILE, DEFAULT_CATEGORIES)

    def load_data(self, file, default):
        if os.path.exists(file):
            try:
                with open(file, "r") as f:
                    return json.load(f)
            except:
                return default
        return default

    def save_d…
[7:01 pm, 23/06/2026] Sri Maaa: """
Smart Expense Tracker System
Infobharat Interns - Python Development Internship
"""

import csv
import os
import uuid
from datetime import datetime, date

# Optional visualization imports
try:
    import matplotlib.pyplot as plt
    import matplotlib
    matplotlib.use('Agg')
    MATPLOTLIB_AVAILABLE = True
except ImportError:
    MATPLOTLIB_AVAILABLE = False
    print("[WARNING] matplotlib not installed. Charts will be disabled.")

# FILE PATHS
TRANSACTIONS_FILE = "transactions.csv"
CATEGORIES_FILE = "categories.csv"
REPORTS_DIR = "reports"

# DEFAULT CATEGORIES
DEFAULT_INCOME_CATEGORIES = [
    "Salary", "Freelancing", "Business Income", "Other Sources"
]

DEFAULT_EXPENSE_CATEGORIES = [
    "Food", "Transport", "Shopping", "Utilities",
    "Education", "Healthcare", "Entertainment", "Bills"
]

# ---------------------------------------------------
# CREATE FILES
# ---------------------------------------------------
def ensure_files():
    os.makedirs(REPORTS_DIR, exist_ok=True)

    if not os.path.exists(TRANSACTIONS_FILE):
        with open(TRANSACTIONS_FILE, "w", newline="") as f:
            writer = csv.DictWriter(
                f,
                fieldnames=[
                    "transaction_id",
                    "type",
                    "amount",
                    "category",
                    "date",
                    "description"
                ]
            )
            writer.writeheader()

# ---------------------------------------------------
# LOAD TRANSACTIONS
# ---------------------------------------------------
def load_transactions():
    transactions = []

    try:
        with open(TRANSACTIONS_FILE, "r", newline="") as f:
            reader = csv.DictReader(f)

            for row in reader:
                row["amount"] = float(row["amount"])
                transactions.append(row)

    except FileNotFoundError:
        pass

    return transactions

# ---------------------------------------------------
# SAVE TRANSACTION
# ---------------------------------------------------
def save_transaction(txn):
    with open(TRANSACTIONS_FILE, "a", newline="") as f:
        writer = csv.DictWriter(
            f,
            fieldnames=[
                "transaction_id",
                "type",
                "amount",
                "category",
                "date",
                "description"
            ]
        )

        writer.writerow(txn)

# ---------------------------------------------------
# ADD TRANSACTION
# ---------------------------------------------------
def add_transaction(txn_type):

    transaction_id = str(uuid.uuid4())[:8].upper()

    amount = float(input("Enter Amount: "))
    category = input("Enter Category: ")
    txn_date = input("Enter Date (YYYY-MM-DD): ")
    description = input("Enter Description: ")

    txn = {
        "transaction_id": transaction_id,
        "type": txn_type,
        "amount": amount,
        "category": category,
        "date": txn_date,
        "description": description
    }

    save_transaction(txn)

    print("Transaction Added Successfully!")

# ---------------------------------------------------
# VIEW TRANSACTIONS
# ---------------------------------------------------
def view_transactions():

    transactions = load_transactions()

    if not transactions:
        print("No transactions found.")
        return

    for txn in transactions:
        print(txn)

# ---------------------------------------------------
# FINANCIAL SUMMARY
# ---------------------------------------------------
def financial_summary():

    transactions = load_transactions()

    income = sum(
        t["amount"]
        for t in transactions
        if t["type"] == "Income"
    )

    expense = sum(
        t["amount"]
        for t in transactions
        if t["type"] == "Expense"
    )

    balance = income - expense

    print("\nFinancial Summary")
    print("---------------------")
    print("Total Income :", income)
    print("Total Expense:", expense)
    print("Balance      :", balance)

# ---------------------------------------------------
# MAIN MENU
# ---------------------------------------------------
def main_menu():

    ensure_files()

    while True:

        print("\nSMART EXPENSE TRACKER")
        print("1. Add Income")
        print("2. Add Expense")
        print("3. View Transactions")
        print("4. Financial Summary")
        print("0. Exit")

        choice = input("Enter Choice: ")

        if choice == "1":
            add_transaction("Income")

        elif choice == "2":
            add_transaction("Expense")

        elif choice == "3":
            view_transactions()

        elif choice == "4":
            financial_summary()

        elif choice == "0":
            print("Thank You!")
            break

        else:
            print("Invalid Choice")

if _name_ == "_main_":
    main_menu()
