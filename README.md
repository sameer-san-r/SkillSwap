# SkillSwap

SkillSwap is a Flask and MySQL skills exchange app with account registration and login, token-based sessions, profiles, skill management, user matching, dashboards, and community pages.

## Project layout

The root contains the primary app, schema, templates, and static assets. `DBMS Project/` is a preserved nested copy of the app and its frontend assets. Both copies currently expose the same Flask routes and function set, and their app source differs only in database configuration: both now read the same environment variables. Keep the root copy as the normal project entry point; retain the nested copy for compatibility until its intended use is confirmed.

## Requirements and setup

Install Python and MySQL. Create the `skillswap` schema using `DBMS.sql` and configure the database environment variables shown in `.env.example`. The root `.gitignore` covers local environment files, including under the nested directory. In PowerShell, set variables as `$env:DB_HOST = "localhost"`, `$env:DB_USER = "root"`, `$env:DB_PASSWORD = "<your-local-mysql-password>"`, `$env:DB_NAME = "skillswap"`, and `$env:DB_PORT = "3306"`.

Install dependencies and run the root app:

```powershell
python -m pip install -r requirements.txt
python app.py
```
