# DevVault
A modern desktop application for managing software projects tasks and notes
# 🗄 DevVault

DevVault is a desktop application built with **Python + Tkinter + SQLite**
for managing programming projects, tasks, and notes for each project.

## 📦 Requirements

- Python 3.8 or higher
- The `tkinter` module (usually bundled with Python; on Linux, if needed:
  `sudo apt install python3-tk`)
- No other third-party libraries are required (`sqlite3` is part of Python's
  standard library)

## ▶️ Running the App

```bash
python3 main.py
```

On first run, a `devvault.db` file is automatically created in the same
folder, and all data (projects, tasks, notes, settings) is stored there.

## 🗂 Project Structure

```
devvault/
├── main.py            # App entry point and navigation controller between pages
├── database.py        # All SQLite queries (the only file that talks to the database)
├── theme.py           # Light/Dark mode color palette
├── dashboard.py        # Home page: overall stats + navigation buttons
├── project_manager.py  # Projects page: add/edit/delete/search + table
├── task_manager.py     # Tasks page: add/delete/check off tasks per project
├── notes.py            # Notes page: add/delete notes per project
├── settings.py         # Settings page: Dark Mode and database info
└── devvault.db         # Database file (created automatically on first run)
```

## 🧠 App Architecture

- **`Database` (in `database.py`)**: the only class that talks directly to
  SQLite. It has four tables: `projects`, `tasks`, `notes`, `settings`.
  Deleting a project automatically deletes its related tasks and notes too
  (via `ON DELETE CASCADE`).
- **`DevVaultApp` (in `main.py`)**: the app's main controller. It builds all
  pages (Dashboard, Projects, Tasks, Notes, Settings) inside a single
  container and switches between them with the `show_frame(name, **kwargs)`
  method (a common multi-page pattern in Tkinter).
- Each page has an `on_show(**kwargs)` method that runs every time the page
  is displayed (to load/refresh data), and an `apply_theme(is_dark)` method
  for applying Dark/Light mode colors.

## ✨ Features

### Dashboard
- Total counts: projects, tasks, completed tasks, and in-progress tasks
- Project stats broken down by programming language (e.g. Python: 6, Java: 2)
- 4 navigation buttons: Projects / Tasks / Notes / Settings

### Projects
- Add a new project (name, language via ComboBox, description, status via
  ComboBox)
- Edit the selected project
- Delete a project (along with its tasks and notes)
- Live search across project name/language/status
- Shortcut buttons "Open Tasks" and "Open Notes" to jump directly to that
  project's tasks/notes

### Tasks
- Select a project from a dropdown list
- Add a new task
- Check/uncheck a task by clicking the Done column
- Delete the selected task

### Notes
- Select a project from a dropdown list
- Add a new note (multi-line text)
- Delete the selected note

### Settings
- A button to toggle Dark Mode on/off (its state is saved to the database
  and persists across future runs)
- Display of the database type (SQLite)

## 🧩 SQLite Data Structure

```sql
projects(id, name, language, description, status, date_created)
tasks(id, project_id -> projects.id, title, done)
notes(id, project_id -> projects.id, content)
settings(key, value)   -- currently only dark_mode
```

## 🔜 Suggestions for Future Versions

- Add categories/tags for projects
- Export projects to a JSON/CSV file (backup)
- Bar/pie chart for language stats on the Dashboard
- Ability to sort the projects table by clicking column headers
- ## screenshots
- <img width="1919" height="980" alt="Screenshot 2026-07-22 021641" src="https://github.com/user-attachments/assets/71e20896-09a9-4651-bf67-738da7ec4aa3" />
<img width="1919" height="981" alt="Screenshot 2026-07-22 021722" src="https://github.com/user-attachments/assets/1b1b409e-c7d1-4da0-96f5-a34b05927d5a" />
<img width="1916" height="994" alt="Screenshot 2026-07-22 021659" src="https://github.com/user-attachments/assets/bcb159ba-8255-414e-ad82-6320ce51b7de" />
<img width="1919" height="980" alt="Screenshot 2026-07-22 021641" src="https://github.com/user-attachments/assets/b1abdba7-21af-4e35-8b8d-4359858aaea2" />
<img width="1124" height="959" alt="Screenshot 2026-07-22 021629" src="https://github.com/user-attachments/assets/5fdd0ac2-7580-45a2-8703-f98fa956172a" />

- 
