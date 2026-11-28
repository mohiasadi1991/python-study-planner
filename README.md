import json
from pathlib import Path
from datetime import datetime

FILE = Path("study_tasks.json")

def load_tasks():
    if FILE.exists():
        try:
            return json.loads(FILE.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            print("Warning: Invalid task file.")
    return []

def save_tasks(tasks):
    FILE.write_text(
        json.dumps(tasks, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def add_task(tasks):
    title = input("Study task: ").strip()
    subject = input("Subject: ").strip()
    deadline = input("Deadline (YYYY-MM-DD): ").strip()

    if not title or not subject:
        print("Task and subject are required.")
        return

    if deadline:
        try:
            datetime.strptime(deadline, "%Y-%m-%d")
        except ValueError:
            print("Invalid date format.")
            return

    tasks.append({
        "title": title,
        "subject": subject,
        "deadline": deadline,
        "completed": False
    })

    save_tasks(tasks)
    print("Study task added successfully!")

def show_tasks(tasks):
    if not tasks:
        print("No study tasks found.")
        return

    print("\n=== STUDY PLAN ===")

    for index, task in enumerate(tasks, 1):
        status = "Completed" if task["completed"] else "Pending"
        deadline = task["deadline"] or "Not set"

        print(f"\n{index}. {task['title']}")
        print(f"   Subject: {task['subject']}")
        print(f"   Deadline: {deadline}")
        print(f"   Status: {status}")

def complete_task(tasks):
    show_tasks(tasks)

    if not tasks:
        return

    try:
        number = int(input("\nTask number to complete: "))

        if 1 <= number <= len(tasks):
            tasks[number - 1]["completed"] = True
            save_tasks(tasks)
            print("Task completed successfully!")
        else:
            print("Invalid task number.")

    except ValueError:
        print("Please enter a valid number.")

def delete_task(tasks):
    show_tasks(tasks)

    if not tasks:
        return

    try:
        number = int(input("\nTask number to delete: "))

        if 1 <= number <= len(tasks):
            removed = tasks.pop(number - 1)
            save_tasks(tasks)
            print(f"Deleted: {removed['title']}")
        else:
            print("Invalid task number.")

    except ValueError:
        print("Please enter a valid number.")

def show_progress(tasks):
    total = len(tasks)
    completed = sum(task["completed"] for task in tasks)
    pending = total - completed

    print("\n=== STUDY PROGRESS ===")
    print(f"Total tasks: {total}")
    print(f"Completed: {completed}")
    print(f"Pending: {pending}")

    if total:
        print(f"Progress: {completed / total * 100:.1f}%")

def main():
    tasks = load_tasks()

    while True:
        print("\n=== PYTHON STUDY PLANNER ===")
        print("1. Add study task")
        print("2. Show study plan")
        print("3. Complete task")
        print("4. Delete task")
        print("5. Show progress")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_task(tasks)
        elif choice == "2":
            show_tasks(tasks)
        elif choice == "3":
            complete_task(tasks)
        elif choice == "4":
            delete_task(tasks)
        elif choice == "5":
            show_progress(tasks)
        elif choice == "6":
            print("Good luck with your studies!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
