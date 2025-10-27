# Rule-Based Python Project

Pure rule-based Python project with comprehensive testing.

## Description
Rule-based testing: [
  {
    "functional_requirements": [
      "System shall prompt user for task title",
      "System shall validate that title is non-empty",
      "System shall create new Todo object with provided title",
      "System shall add the new task to the todo list",
      "System shall confirm successful task creation",
      "System shall display all todo items in indexed list format",
      "System shall show completion status using visual indicators (\u2713 for done, space for pending)",
      "System shall display message when no items exist",
      "System shall show items in the format: \"index. [status] title\"",
      "System shall display current task list before allowing selection",
      "System shall prompt user for task index to toggle",
      "System shall validate the provided index",
      "System shall toggle the completion status of the selected task",
      "System shall provide feedback on successful toggle operation",
      "System shall handle invalid index inputs gracefully",
      "System shall display current task list before allowing selection",
      "System shall prompt user for task index to remove",
      "System shall validate the provided index",
      "System shall remove the selected task from the list",
      "System shall provide feedback on successful removal",
      "System shall handle invalid index inputs with appropriate error messages",
      "System shall display main menu with all available options",
      "System shall accept user choice input (1-5)",
      "System shall execute corresponding functionality based on user choice",
      "System shall handle invalid menu selections",
      "System shall provide exit option to terminate application",
      "System shall handle keyboard interrupts gracefully"
    ],
    "non_functional_requirements": [
      "Application startup time shall not exceed 2 seconds",
      "Response time for user actions shall not exceed 1 second",
      "System shall handle up to 1000 todo items efficiently",
      "System shall handle invalid user inputs without crashing",
      "System shall provide graceful error handling for all exceptions",
      "System shall maintain data integrity during runtime",
      "Menu options shall be clearly labeled and numbered",
      "Error messages shall be informative and user-friendly",
      "User shall be able to learn basic operations within 5 minutes",
      "Code shall follow object-oriented design principles",
      "Classes shall have clear separation of concerns",
      "Code shall include appropriate error handling"
    ],
    "constraints": [
      "Console-based interface only",
      "No persistent storage (data lost when application closes)",
      "Single-user application",
      "Python 3.x runtime environment required",
      "Standard keyboard for input",
      "Display terminal or console window",
      "Standard Python input/output libraries"
    ],
    "uml_entities": [
      {
        "name": "Todo",
        "attributes": [
          "title: string",
          "is_completed: boolean"
        ],
        "methods": [
          "__init__(title: string)",
          "toggle_status()",
          "get_title(): string",
          "get_status(): boolean",
          "__str__(): string"
        ]
      },
      {
        "name": "TodoList",
        "attributes": [
          "items: list<Todo>"
        ],
        "methods": [
          "__init__()",
          "add_item(title: string)",
          "remove_item(index: int)",
          "toggle_item_status(index: int)",
          "get_all_items(): list<Todo>",
          "get_item(index: int): Todo"
        ]
      },
      {
        "name": "TodoUI",
        "attributes": [
          "todo_list: TodoList"
        ],
        "methods": [
          "__init__(todo_list: TodoList)",
          "display_main_menu()",
          "get_user_choice(): int",
          "prompt_for_title(): string",
          "prompt_for_index(): int",
          "display_tasks(tasks: list<Todo>)",
          "display_message(message: string)",
          "handle_invalid_input(message: string)",
          "run_application()"
        ]
      }
    ],
    "relationships": [
      {
        "from": "TodoList",
        "to": "Todo",
        "type": "composition",
        "label": "manages"
      },
      {
        "from": "TodoUI",
        "to": "TodoList",
        "type": "association",
        "label": "uses"
      }
    ],
    "sequence_diagram": {
      "participants": [
        {
          "name": "User",
          "type": "actor"
        },
        {
          "name": "TodoUI",
          "type": "control"
        },
        {
          "name": "TodoList",
          "type": "entity"
        },
        {
          "name": "Todo",
          "type": "entity"
        }
      ],
      "messages": [
        {
          "order": 1,
          "from": "User",
          "to": "TodoUI",
          "message": "selects 'Create Task'"
        },
        {
          "order": 2,
          "from": "TodoUI",
          "to": "TodoUI",
          "message": "display_main_menu()"
        },
        {
          "order": 3,
          "from": "TodoUI",
          "to": "User",
          "message": "prompt for task title"
        },
        {
          "order": 4,
          "from": "User",
          "to": "TodoUI",
          "message": "enters_task_title(title)"
        },
        {
          "order": 5,
          "from": "TodoUI",
          "to": "TodoUI",
          "message": "validate_title(title)"
        },
        {
          "order": 6,
          "from": "TodoUI",
          "to": "TodoList",
          "message": "add_item(title)"
        },
        {
          "order": 7,
          "from": "TodoList",
          "to": "Todo",
          "message": "create(title)"
        },
        {
          "order": 8,
          "from": "Todo",
          "to": "TodoList",
          "message": "return new Todo object"
        },
        {
          "order": 9,
          "from": "TodoList",
          "to": "TodoList",
          "message": "add_task_to_list(Todo)"
        },
        {
          "order": 10,
          "from": "TodoList",
          "to": "TodoUI",
          "message": "return success confirmation"
        },
        {
          "order": 11,
          "from": "TodoUI",
          "to": "User",
          "message": "display 'Task created' confirmation"
        },
        {
          "order": 12,
          "from": "TodoUI",
          "to": "TodoUI",
          "message": "display_main_menu()"
        }
      ]
    },
    "use_case_diagram": {
      "actors": [
        {
          "name": "User",
          "alias": "A1"
        }
      ],
      "system_boundary": {
        "name": "Todo Application",
        "use_cases": [
          {
            "name": "Create Task",
            "alias": "UC1"
          },
          {
            "name": "View Tasks",
            "alias": "UC2"
          },
          {
            "name": "Toggle Task Status",
            "alias": "UC3"
          },
          {
            "name": "Remove Task",
            "alias": "UC4"
          },
          {
            "name": "Navigate Menu",
            "alias": "UC5"
          },
          {
            "name": "Exit Application",
            "alias": "UC6"
          }
        ]
      },
      "associations": [
        {
          "from": "A1",
          "to": "UC1"
        },
        {
          "from": "A1",
          "to": "UC2"
        },
        {
          "from": "A1",
          "to": "UC3"
        },
        {
          "from": "A1",
          "to": "UC4"
        },
        {
          "from": "A1",
          "to": "UC5"
        },
        {
          "from": "A1",
          "to": "UC6"
        }
      ]
    }
  }
]

## Files
- `main.py`: Main rule-based Python code (your original code)
- `test_main.py`: Unit tests for the rule-based code
- `.github/workflows/python-tests.yml`: GitHub Actions workflow for testing

## Project Structure
This repository contains:
1. Your original rule-based code in `main.py`
2. Unit tests specifically designed to test your rule-based code
3. Automated testing via GitHub Actions

## Running Tests Locally

```bash
# Run unit tests
python -m unittest test_main.py -v

# Run with coverage (if coverage installed)
python -m coverage run -m unittest test_main.py
python -m coverage report
```

## Test Status

![Python Tests](https://github.com/yenulisiri/rule-based-test-ba8448c3/actions/workflows/python-tests.yml/badge.svg)

View test results: https://github.com/yenulisiri/rule-based-test-ba8448c3/actions

## What This Tests
This project tests your rule-based code against the specified test cases to validate:
- Correctness of business logic
- Proper error handling
- Expected functionality
- Edge cases and boundary conditions
