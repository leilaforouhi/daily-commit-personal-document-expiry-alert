
import json
from datetime import datetime, date, timedelta
from pathlib import Path

DATA_FILE = Path("documents.json")


def load_documents():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load document data.")
        return []


def save_documents(documents):
    DATA_FILE.write_text(
        json.dumps(documents, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )


def valid_date(value):
    try:
        datetime.strptime(value, "%Y-%m-%d")
        return True
    except ValueError:
        return False


def next_id(documents):
    return max(
        (item.get("id", 0) for item in documents),
        default=0
    ) + 1


def add_document(documents):
    name = input("Document name: ").strip()
    category = input("Category: ").strip()
    issue_date = input("Issue date (YYYY-MM-DD): ").strip()
    expiry_date = input("Expiration date (YYYY-MM-DD): ").strip()

    if not name or not category:
        print("Document name and category are required.")
        return

    if not valid_date(issue_date) or not valid_date(expiry_date):
        print("Dates must use YYYY-MM-DD format.")
        return

    if expiry_date < issue_date:
        print("Expiration date cannot be before issue date.")
        return

    reference = input("Document reference (optional): ").strip()

    documents.append({
        "id": next_id(documents),
        "name": name,
        "category": category,
        "issue_date": issue_date,
        "expiry_date": expiry_date,
        "reference": reference,
        "notes": ""
    })

    save_documents(documents)
    print("Document added successfully.")


def list_documents(documents):
    if not documents:
        print("No documents registered.")
        return

    for item in sorted(
        documents,
        key=lambda doc: doc.get("expiry_date", "")
    ):
        print(
            f"[{item.get('id')}] {item.get('name')} | "
            f"Category: {item.get('category')} | "
            f"Expires: {item.get('expiry_date')}"
        )


def show_expiring(documents):
    try:
        days = int(input("Alert period in days: "))
        if days < 0:
            raise ValueError
    except ValueError:
        print("Enter a non-negative whole number.")
        return

    today = date.today()
    deadline = today + timedelta(days=days)
    results = []

    for item in documents:
        try:
            expiry = datetime.strptime(
                item.get("expiry_date", ""),
                "%Y-%m-%d"
            ).date()
        except ValueError:
            continue

        if today <= expiry <= deadline:
            results.append((expiry, item))

    if not results:
        print("No documents expiring within this period.")
        return

    print("\nDocuments nearing expiration:")
    for expiry, item in sorted(results, key=lambda pair: pair[0]):
        remaining = (expiry - today).days
        print(
            f"[{item.get('id')}] {item.get('name')} | "
            f"Expires: {expiry} | Days remaining: {remaining}"
        )


def show_expired(documents):
    today = date.today()
    expired = []

    for item in documents:
        try:
            expiry = datetime.strptime(
                item.get("expiry_date", ""),
                "%Y-%m-%d"
            ).date()
        except ValueError:
            continue

        if expiry < today:
            expired.append(item)

    if not expired:
        print("No expired documents found.")
        return

    print("\nExpired documents:")
    for item in sorted(expired, key=lambda doc: doc.get("expiry_date", "")):
        print(
            f"[{item.get('id')}] {item.get('name')} | "
            f"Expired: {item.get('expiry_date')}"
        )


def search_documents(documents):
    keyword = input("Search by name or category: ").strip().lower()

    if not keyword:
        print("Enter a search term.")
        return

    results = [
        item for item in documents
        if keyword in item.get("name", "").lower()
        or keyword in item.get("category", "").lower()
    ]

    if not results:
        print("No matching documents found.")
        return

    for item in results:
        print(
            f"[{item.get('id')}] {item.get('name')} | "
            f"{item.get('category')} | "
            f"Expires: {item.get('expiry_date')}"
        )


def update_notes(documents):
    list_documents(documents)

    try:
        document_id = int(input("Document ID: "))
    except ValueError:
        print("Enter a valid number.")
        return

    document = next(
        (item for item in documents if item.get("id") == document_id),
        None
    )

    if document is None:
        print("Document not found.")
        return

    document["notes"] = input("Renewal notes: ").strip()
    save_documents(documents)
    print("Notes updated successfully.")


def delete_document(documents):
    list_documents(documents)

    try:
        document_id = int(input("Document ID to delete: "))
    except ValueError:
        print("Enter a valid number.")
        return

    updated = [
        item for item in documents
        if item.get("id") != document_id
    ]

    if len(updated) == len(documents):
        print("Document not found.")
        return

    documents[:] = updated
    save_documents(documents)
    print("Document deleted successfully.")


def main():
    documents = load_documents()

    while True:
        print("\n=== Personal Document Expiry Manager ===")
        print("1. Add document")
        print("2. List documents")
        print("3. Show documents nearing expiration")
        print("4. Show expired documents")
        print("5. Search documents")
        print("6. Update renewal notes")
        print("7. Delete document")
        print("8. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_document(documents)
        elif choice == "2":
            list_documents(documents)
        elif choice == "3":
            show_expiring(documents)
        elif choice == "4":
            show_expired(documents)
        elif choice == "5":
            search_documents(documents)
        elif choice == "6":
            update_notes(documents)
        elif choice == "7":
            delete_document(documents)
        elif choice == "8":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
