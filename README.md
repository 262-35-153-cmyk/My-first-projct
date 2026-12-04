[tracker.py](https://github.com/user-attachments/files/35882630/tracker.py)
import csv
import json
import os
from datetime import datetime

DATA_FILE = "finance_data.json"


def load_data():
    if not os.path.exists(DATA_FILE):
        return {"monthly_budget": 0.0, "expenses": []}
    try:
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            data = json.load(f)
            if "monthly_budget" not in data:
                data["monthly_budget"] = 0.0
            if "expenses" not in data:
                data["expenses"] = []
            return data
    except (json.JSONDecodeError, IOError):
        return {"monthly_budget": 0.0, "expenses": []}


def save_data(data):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(data, f, indent=2, ensure_ascii=False)


def set_budget(data):
    try:
        budget = float(input("Enter monthly budget limit: ").strip())
        if budget < 0:
            print("Budget cannot be negative.\n")
            return
        data["monthly_budget"] = round(budget, 2)
        save_data(data)
        print(f"Monthly budget set to {data['monthly_budget']:.2f}\n")
    except ValueError:
        print("Invalid number. Please try again.\n")


def add_expense(data):
    title = input("Expense title: ").strip()
    if not title:
        print("Title cannot be empty.\n")
        return

    try:
        amount = float(input("Amount: ").strip())
        if amount <= 0:
            print("Amount must be greater than 0.\n")
            return
    except ValueError:
        print("Invalid amount.\n")
        return

    category = input("Category (Food/Transport/Study/Bills/Other): ").strip().title() or "Other"
    expenses = data["expenses"]
    new_id = max([e["id"] for e in expenses], default=0) + 1

    expenses.append({
        "id": new_id,
        "title": title,
        "amount": round(amount, 2),
        "category": category,
        "date": datetime.now().strftime("%Y-%m-%d %H:%M"),
    })
    save_data(data)
    print(f"Added #{new_id}: {title} ({amount:.2f}) in [{category}]\n")


def view_dashboard(data):
    expenses = data["expenses"]
    budget = data["monthly_budget"]
    total_spent = sum(e["amount"] for e in expenses)

    print("\n================ EXPENSE DASHBOARD ================")
    if not expenses:
        print("No expenses recorded yet.")
    else:
        for e in expenses:
            print(f"#{e['id']:02d} | {e['date']} | [{e['category']:<10}] {e['title']:<18} | {e['amount']:>8.2f}")

    print("---------------------------------------------------")
    print(f"Total Spent    : {total_spent:.2f}")
    if budget > 0:
        remaining = budget - total_spent
        percent = (total_spent / budget) * 100
        status = "WITHIN BUDGET" if remaining >= 0 else "OVER BUDGET!"
        print(f"Monthly Budget : {budget:.2f}")
        print(f"Remaining      : {remaining:.2f} ({percent:.1f}% used) -> [{status}]")
    print("===================================================\n")


def category_report(data):
    expenses = data["expenses"]
    if not expenses:
        print("No data available.\n")
        return

    totals = {}
    grand_total = 0.0
    for e in expenses:
        totals[e["category"]] = totals.get(e["category"], 0.0) + e["amount"]
        grand_total += e["amount"]

    print("\n--- Category Breakdown ---")
    for cat, amt in sorted(totals.items(), key=lambda x: x[1], reverse=True):
        share = (amt / grand_total) * 100
        print(f"{cat:<12}: {amt:>8.2f} ({share:>5.1f}%)")
    print()


def delete_expense(data):
    expenses = data["expenses"]
    if not expenses:
        print("Nothing to delete.\n")
        return

    try:
        target_id = int(input("Enter Expense ID to delete: ").strip())
    except ValueError:
        print("Invalid ID.\n")
        return

    updated = [e for e in expenses if e["id"] != target_id]
    if len(updated) == len(expenses):
        print(f"Expense #{target_id} not found.\n")
    else:
        data["expenses"] = updated
        save_data(data)
        print(f"Deleted expense #{target_id}.\n")


def export_csv(data):
    expenses = data["expenses"]
    if not expenses:
        print("No expenses to export.\n")
        return

    filename = f"expenses_export_{datetime.now().strftime('%Y%m%d_%H%M%S')}.csv"
    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["id", "date", "category", "title", "amount"])
        writer.writeheader()
        writer.writerows(expenses)
    print(f"Exported successfully to {filename}\n")


def main():
    data = load_data()
    while True:
        print("=== Smart Expense & Budget Tracker Pro ===")
        print("1. Add Expense")
        print("2. View Dashboard & Budget Status")
        print("3. Category Breakdown")
        print("4. Set Monthly Budget")
        print("5. Delete Expense by ID")
        print("6. Export to CSV")
        print("7. Exit")

        choice = input("Select option (1-7): ").strip()
        if choice == "1":
            add_expense(data)
        elif choice == "2":
            view_dashboard(data)
        elif choice == "3":
            category_report(data)
        elif choice == "4":
            set_budget(data)
        elif choice == "5":
            delete_expense(data)
        elif choice == "6":
            export_csv(data)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Choose 1-7.\n")


if __name__ == "__main__":
    main()
