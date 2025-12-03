todo_list = []

while True:
    print("\n--- TO-DO LIST ---")
    print("1. Add Task")
    print("2. View Tasks")
    print("3. Remove Task")
    print("4. Exit")

    choice = input("Choose an option: ")

    if choice == "1":
        task = input("Enter a new task: ")
        todo_list.append(task)
        print("Task added!")

    elif choice == "2":
        print("\nYour Tasks:")
        if not todo_list:
            print("No tasks yet.")
        else:
            for i, task in enumerate(todo_list, 1):
                print(f"{i}. {task}")

    elif choice == "3":
        print("\nWhich task do you want to remove?")
        for i, task in enumerate(todo_list, 1):
            print(f"{i}. {task}")
        try:
            remove_index = int(input("Enter task number: ")) - 1
            if 0 <= remove_index < len(todo_list):
                removed = todo_list.pop(remove_index)
                print(f"Removed: {removed}")
            else:
                print("Invalid number.")
        except ValueError:
            print("Please enter a valid number.")

    elif choice == "4":
        print("Goodbye!")
        break

    else:
        print("Invalid option.")
