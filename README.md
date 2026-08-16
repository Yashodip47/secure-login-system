# Secure Login System

A beginner-friendly secure login web application built with Python Flask and SQLite.

## Features
- User registration
- Password hashing using bcrypt
- Input validation
- Parameterized SQL queries to reduce SQL injection risk
- Session-based login management
- Logout functionality
- Simple responsive interface

## Requirements
- Python 3.10+
- pip

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python app.py
```

Open:

http://127.0.0.1:5000

## Security Notes
- Plain-text passwords are never stored.
- Passwords are hashed with bcrypt.
- SQL statements use parameters instead of string concatenation.
- Login state is stored in a server-side Flask session.
- The project is intended as an educational internship assignment.
