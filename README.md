# Secure Login System

A beginner-friendly secure login web app built with Python Flask, SQLite, bcrypt and CSRF protection.

## Features
- User registration and login
- bcrypt password hashing (passwords are never stored as plain text)
- Input validation
- Parameterized SQL queries to help prevent SQL injection
- Login session and protected dashboard
- POST-based logout that clears the session
- CSRF protection on forms
- HTTP-only and SameSite session-cookie settings

## Requirements
- Python 3.10 or newer
- Windows, macOS or Linux

## Run on Windows (PowerShell)

1. Extract the ZIP file.
2. Open the extracted `secure_login_system` folder in VS Code.
3. Open the VS Code terminal (PowerShell).
4. Create a virtual environment:

   ```powershell
   py -m venv venv
   ```

5. Activate it:

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, run this once in the current terminal:
   `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
   Then activate again.

6. Install packages:

   ```powershell
   python -m pip install -r requirements.txt
   ```

7. Start the app:

   ```powershell
   python app.py
   ```

8. Open this address in your browser:

   http://127.0.0.1:5000

## Test the application
1. Click **Create an account**.
2. Register with a username, email and password that meets the rules.
3. Log in using that username and password.
4. Confirm the dashboard appears.
5. Click **Logout** and confirm you return to the login page.
6. Try opening `http://127.0.0.1:5000/dashboard` after logout. It should redirect to login.
7. Try registering the same username or email again. It should be rejected.
8. Check `users.db` with a SQLite viewer: the `password_hash` column should contain a bcrypt hash, not your original password.

## Security notes
- Change `SECRET_KEY` to a long random secret before deployment. Do not publish a real secret in GitHub.
- Use HTTPS in production and set environment variable `COOKIE_SECURE=1`.
- This is an educational project, not a production-ready authentication service. Production systems should also add rate limiting, password reset, email verification, monitoring and secure deployment configuration.
- Two-factor authentication (2FA) is optional in the task and is not included in this starter version.

## GitHub
Create a new repository, for example `SecureLoginSystem`, then push the project files (do not upload your virtual environment or real secrets).
