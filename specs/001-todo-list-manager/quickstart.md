# Quickstart Guide: Todo List Manager

**Feature Branch**: `001-todo-list-manager`  
**Created**: 2025-12-05
**Input**: Implementation Plan (`specs/001-todo-list-manager/plan.md`)

This guide provides basic instructions to get the Todo List Manager running and perform initial operations.

## Prerequisites

-   Python 3.11+ installed on your system.
-   Access to a command-line terminal (e.g., PowerShell, Bash, CMD).

## Setup

1.  **Clone the Repository**:
    If you haven't already, clone the project repository:
    ```bash
    git clone [REPOSITORY_URL]
    cd [PROJECT_DIRECTORY]
    ```

2.  **Navigate to the Application Directory**:
    The main application logic resides in the `todo_app/` directory.
    ```bash
    cd todo_app/
    ```

## Running the Application

To start the Todo List Manager, execute the `main.py` script:

```bash
python main.py
```

This will launch the interactive command-line interface.

## Basic Usage

Once the application is running, you will be presented with a main menu. Follow the numbered prompts to perform actions:

1.  **Add Task**: Choose the "Add Task" option, then enter the task title and an optional description when prompted.
2.  **View All Tasks**: Choose the "View All Tasks" option to see your current list of to-dos.
3.  **Delete Task**: Choose the "Delete Task" option, then enter the ID of the task you wish to remove. Confirm your choice when prompted.
4.  **Update Task**: Choose the "Update Task" option, then enter the ID of the task to modify, followed by the new title and/or description.
5.  **Mark as Complete**: Choose the "Mark as Complete" option, then enter the ID of the task whose status you wish to toggle.

The application will automatically save your tasks to `todos.json` in the application's root directory.

## Running Tests

To run the unit tests for the application:

1.  Ensure you have `pytest` installed:
    ```bash
    pip install pytest
    ```
2.  From the project root directory, run `pytest`:
    ```bash
    pytest
    ```
