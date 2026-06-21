# AI Study Planner Generator

A complete web app to generate personalized study plans from subjects, topics, difficulty, deadlines, and available time.

## Features
- User registration/login (SQLite auth)
- Control panel and dashboard
- Add subjects/topics/difficulty/deadlines/hours
- Auto plan generation by priority + deadline
- Day-wise schedule display (table)
- Track progress (mark done/undo)
- Export to CSV and PDF
- Responsive UI with modern design

## Project structure
- `app.py` - Flask backend
- `database.db` - SQLite database (created automatically)
- `requirements.txt` - Python packages
- `templates/` - HTML pages
- `static/css/style.css` - Styling
- `static/js/planner.js` - front-end behavior

## Setup and run (Windows / VS Code)
1. Open VS Code in folder
2. open integrated terminal: `Ctrl+` ``
3. (Optional) create virtual env:
   - `python -m venv .venv`
   - `.venv\Scripts\activate`
4. Install deps: `pip install -r requirements.txt`
5. Run server: `python app.py`
6. Open browser: `http://127.0.0.1:5000/`

## ML model training
1. `pip install -r requirements.txt`
2. `python train_models.py`
3. This generates `/models/lr_model.pkl` and `/models/dt_model.pkl`.
4. Restart app after model creation.

## App usage
1. Register an account
2. Log in
3. Add at least one subject row and fill in details (`difficulty`, `performance`, `deadline`, `target hours`)
4. Click "Generate Plan"
5. See plan in Dashboard, mark tasks complete
6. Export as CSV or PDF

## Notes
- Database file auto-created if missing.
- `app.py` runs in debug mode (development). For production, configure WSGI (Gunicorn) and set `debug=False`.

## VS Code + GitHub Copilot instructions
1. Open this folder in VS Code (`File > Open Folder`).
2. Ensure `Python` extension installed and active.
3. Check interpreter in status bar (choose `.venv` if used).
4. Install GitHub Copilot extension (if not installed) from Extensions.
5. Start coding: open `app.py`, `templates/`, `static/`.
6. Use Copilot suggestions as needed for quick snippets (login, SQL, plan algorithm).
7. Run via Debug panel: add a Python configuration for `app.py`.

Enjoy building! 🚀
