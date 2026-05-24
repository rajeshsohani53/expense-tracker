# Expense Tracker

A web-based expense tracking application built with Flask and SQLite.

## Why I Am Building This

I am building this project as part of my learning journey to understand how to build real-world web applications using Python and Flask. The goal is to go beyond theory and get hands-on experience with:

- Building a full-stack web app from scratch
- Working with databases (SQLite)
- User authentication (register, login, logout)
- CRUD operations (add, edit, delete expenses)
- Using AI tools like Claude Code in a real development workflow

## Who I Am Following

This project is being built by following the **CampusX Claude Code Playlist** — a step-by-step series that teaches how to build projects using Claude Code (Anthropic's AI coding assistant). The playlist covers how to use AI effectively as a developer tool during real project development.

> Channel: [CampusX](https://www.youtube.com/@campusx-official)

## Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Backend language |
| Flask 3.1.3 | Web framework |
| SQLite | Database |
| Jinja2 | HTML templating |
| HTML / CSS / JS | Frontend |
| pytest + pytest-flask | Testing |

## Project Structure

```
expense-tracker/
├── app.py                  # Flask app and routes
├── requirements.txt        # Python dependencies
├── database/
│   ├── __init__.py
│   └── db.py               # DB connection, init, and seed
├── static/
│   ├── css/style.css
│   └── js/main.js
└── templates/
    ├── base.html
    ├── landing.html
    ├── login.html
    └── register.html
```

## Features (Step-by-Step Progress)

- [x] Project setup and virtual environment
- [x] Flask app with basic routes
- [x] HTML templates (landing, login, register)
- [ ] Step 1 — Database setup (SQLite)
- [ ] Step 2 — User registration
- [ ] Step 3 — User login / logout
- [ ] Step 4 — User profile
- [ ] Step 7 — Add expense
- [ ] Step 8 — Edit expense
- [ ] Step 9 — Delete expense

## Getting Started

```bash
# Clone the repo
git clone https://github.com/rajeshsohani53/expense-tracker.git
cd expense-tracker

# Create and activate virtual environment
python -m venv venv
source venv/Scripts/activate   # Windows (bash)
# or
.\venv\Scripts\Activate.ps1    # Windows (PowerShell)

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

App runs at: `http://localhost:5001`

## Author

**Rajesh Sohani**
GitHub: [@rajeshsohani53](https://github.com/rajeshsohani53)
