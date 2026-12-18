# Project Name

#### Video Demo: <https://youtu.be/wE-U1O93I5I>

#### Description

A web application built as a final project for **HarvardX: CS50's Introduction to Computer Science (CS50x)**. It helps users retain concepts long-term using **spaced repetition**—reviewing information at increasing intervals of time.

Users enter information as question-and-answer pairs, which are saved as flashcards. The application automatically tracks review performance and schedules when each card needs to be revised next.

## Features

- **Two Card Types:** Choose between **typed-answer (`enter`)** cards for factual recall (dates, names) and **self-graded (`self`)** cards for conceptual questions.
- **Spaced Repetition Scheduling:** Automatically schedules reviews across **5 levels** (every 1, 2, 7, 14, and 30 days). Consecutive correct answers build a streak to level up, while wrong answers reset the streak and drop the card down a level.
- **Smart Rescheduling:** Missed/overdue cards are automatically spread over the next **7 days** when you log in (lowering their level by 1–2 and resetting their streak) to prevent review overload.
- **Custom Tags:** Create, edit, and delete tags to organise flashcards. Cards default to `Untagged`, and deleting a tag automatically moves its cards back to `Untagged`.
- **Archive System:** Archive cards to pause them from revision without deleting them. Unarchiving resets the card to Level 1 with a streak of 0.
- **Full Card Management:** Create, view, edit (without losing level, streak, or next review date), and delete flashcards.
- **User Accounts:** Register, log in, and log out with session management and hashed passwords via `werkzeug.security`.


## Tech Stack

- **Backend:** HTML, CSS, JavaScript, Bootstrap
- **Database:** SQLite (SQL)
- **Frontend:** HTML, CSS, JavaScript (Jinja2 templates)

## Prerequisites

- Python 3.10+
- `sqlite3` CLI (optional, for initializing or inspecting the database from the terminal)

## Setup & Installation

### 1. Clone the repository

```bash
git clone [https://github.com/vinayakchoudhary/smart-flash-cards.git](https://github.com/vinayakchoudhary/smart-flash-cards.git)
cd project-name
```

### 2. Create and activate a virtual environment

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up the SQL database

Initialize the database from `schema.sql`

```bash
sqlite3 database.db < schema.sql
```

*(Note: If you use a Python setup script like `init_db.py` instead, run `python3 init_db.py`.)*

### 5. Run the application

With the virtual environment activated, start the Flask server:

```bash
flask run
```

Open `http://127.0.0.1:5000` in your browser.

## Project Structure

```text
smart-flash-cards/
├── app.py
├── docs.md
├── schema.sql
├── requirements.txt
├── static/
├── templates/
├── README.md
```