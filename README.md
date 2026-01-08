# Flask Checklist App

A simple checklist application built with Flask and SQLite.

## Features

- **Login Page**: User authentication with registration
- **Task Page**: Add, edit, and manage tasks
- **Checklist Page**: Interactive checklist view with progress tracking
- **Table Page**: Tabular view of all tasks with statistics

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the application:
```bash
python app.py
```

3. Open your browser and go to `http://localhost:5000`

## Usage

1. Register a new account or login with existing credentials
2. Add tasks using the task management page
3. View and interact with your tasks in different formats:
   - **Tasks**: Card-based view for managing tasks
   - **Checklist**: Interactive checklist with progress bar
   - **Table**: Detailed table view with statistics

## Database

The app uses SQLite database (`checklist.db`) which will be created automatically on first run.