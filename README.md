import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("volunteers.json")


def load_data():
    if not DATA_FILE.exists():
        return []

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        return data if isinstance(data, list) else []
    except (OSError, json.JSONDecodeError):
        print("Warning: Could not load volunteer records.")
        return []


def save_data(volunteers):
    DATA_FILE.write_text(
        json.dumps(volunteers, indent=4),
        encoding="utf-8"
    )


def next_id(volunteers):
    return max(
        (item.get("id", 0) for item in volunteers),
        default=0
    ) + 1


def register_volunteer(volunteers):
    name = input("Volunteer name: ").strip()
    if not name:
        print("Name cannot be empty.")
        return

    event = input("Event name: ").strip()
    if not event:
        print("Event name cannot be empty.")
        return

    role = input("Assigned role: ").strip()
    if not role:
        print("Role cannot be empty.")
        return

    volunteer = {
        "id": next_id(volunteers),
        "name": name,
        "event": event,
        "role": role,
        "attendance": "Registered",
        "registered_at": datetime.now().isoformat(timespec="minutes")
    }

    volunteers.append(volunteer)
    save_data(volunteers)
    print(f"Volunteer registered successfully. ID: {volunteer['id']}")


def list_volunteers(volunteers):
    if not volunteers:
        print("No volunteers registered.")
        return

    print("\n=== Volunteer Directory ===")

    for item in volunteers:
        print(
            f"\nID: {item.get('id')}"
            f"\nName: {item.get('name')}"
            f"\nEvent: {item.get('event')}"
            f"\nRole: {item.get('role')}"
            f"\nAttendance: {item.get('attendance')}"
        )


def update_attendance(volunteers):
    try:
        volunteer_id = int(input("Volunteer ID: "))
    except ValueError:
        print("Enter a valid ID.")
        return

    volunteer = next(
        (item for item in volunteers if item.get("id") == volunteer_id),
        None
    )

    if volunteer is None:
        print("Volunteer not found.")
        return

    print("1. Registered")
    print("2. Attended")
    print("3. Absent")

    choice = input("Select attendance status: ").strip()

    statuses = {
        "1": "Registered",
        "2": "Attended",
        "3": "Absent"
    }

    if choice not in statuses:
        print("Invalid selection.")
        return

    volunteer["attendance"] = statuses[choice]
    save_data(volunteers)
    print("Attendance updated.")


def search_volunteers(volunteers):
    keyword = input("Search by name or event: ").strip().lower()

    if not keyword:
        print("Search term cannot be empty.")
        return

    results = [
        item for item in volunteers
        if keyword in item.get("name", "").lower()
        or keyword in item.get("event", "").lower()
    ]

    if not results:
        print("No matching volunteers found.")
        return

    for item in results:
        print(
            f"ID: {item['id']} | {item['name']} | "
            f"{item['event']} | {item['attendance']}"
        )


def event_summary(volunteers):
    if not volunteers:
        print("No event data available.")
        return

    events = sorted({
        item.get("event", "Unknown")
        for item in volunteers
    })

    print("\n=== Event Participation Summary ===")

    for event in events:
        members = [
            item for item in volunteers
            if item.get("event") == event
        ]

        attended = sum(
            item.get("attendance") == "Attended"
            for item in members
        )

        absent = sum(
            item.get("attendance") == "Absent"
            for item in members
        )

        print(f"\nEvent: {event}")
        print(f"Registered volunteers: {len(members)}")
        print(f"Attended: {attended}")
        print(f"Absent: {absent}")


def main():
    volunteers = load_data()

    while True:
        print("\n=== Community Volunteer Coordinator ===")
        print("1. Register volunteer")
        print("2. List volunteers")
        print("3. Update attendance")
        print("4. Search volunteers")
        print("5. Event summary")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            register_volunteer(volunteers)
        elif choice == "2":
            list_volunteers(volunteers)
        elif choice == "3":
            update_attendance(volunteers)
        elif choice == "4":
            search_volunteers(volunteers)
        elif choice == "5":
            event_summary(volunteers)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option.")


if __name__ == "__main__":
    main()
