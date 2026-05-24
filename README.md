# Expense Tracker

A web-based expense tracking application built with Flask and SQLite.

## Why I Am Building This

AI tools are changing how developers write code — and I didn't want to just read about it. I wanted to actually feel it.

This project is my hands-on attempt to learn **Claude Code** (Anthropic's AI coding assistant) by building something real, not just running toy examples. The idea is simple: if I build a complete web app entirely using Claude Code as my coding partner, I'll understand exactly where it helps, where it falls short, and how to use it effectively in a real workflow.

I picked an Expense Tracker because it covers all the fundamentals — database design, user auth, CRUD, frontend templating — without being so complex that the AI tooling becomes the bottleneck. It's the perfect size project to learn from.

By the end of this, I want to be someone who doesn't just use AI as an autocomplete but actually knows how to *collaborate* with it to ship things faster and smarter.

## Who I Am Following

I'm following **Nitesh Singh Sir's** Claude Code series on [CampusX](https://www.youtube.com/@campusx-official) — one of the most practical and no-nonsense tech educators out there. This project is built step-by-step alongside that playlist.

If you're also learning Claude Code or AI-assisted development, I'd highly recommend starting there.

> Channel: [CampusX on YouTube](https://www.youtube.com/@campusx-official)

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
