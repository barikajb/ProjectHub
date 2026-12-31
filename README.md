# ProjectHub

An internal project marketplace for consultants. Browse open roles, see which ones fit your skills, apply with a resume, and track your applications in one place.

![Recommended projects ranked by skill match](docs/images/recommended.png)

## What it does

**For consultants**
- Search open projects by title, client or skill, and filter by location
- Enter your skills and see every project ranked by match percentage
- Apply with a PDF or Word resume and a short note
- Look up your applications and their status by email

**For managers**
- Upload a CSV to publish many projects at once. Common column names such as "Job Title" or "Position" are recognised automatically
- See all open projects on a dashboard
- Review applicants and update their status through the API

![Browse projects](docs/images/browse.png)

## Built with

| Part | Tools |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Database | SQLite |
| Resume reading | PyMuPDF (PDF), python-docx (Word) |

## Run it on your computer

You need Python 3.11 or newer.

```bash
git clone https://github.com/barikajb/ProjectHub.git
cd ProjectHub
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn backend.api.main:app --reload
```

Then:

1. Open `frontend/index.html` in your browser.
2. Go to **Manager Dashboard** and upload `sample-data/projects.csv`. The clients and roles in it are made up.
3. Go to **My Profile**, enter some skills such as `SQL, Python, Tableau`, and save.
4. Open **Recommended Projects** to see your matches.

The database is created the first time the app starts. Interactive API docs are at http://127.0.0.1:8000/docs.

## How matching works

The score is the share of a project's required skills that you have. If a project needs four skills and you list three of them, it shows 75%. Skill names have to match, but upper and lower case don't matter.

## Project structure

```
backend/
  api/
    main.py                 projects, CSV upload, manager routes
    application_routes.py   applying with a resume, tracking applications
    resume_routes.py        resume checks and text extraction
  database/
    database.py             tables and connection
frontend/                   the web page
sample-data/projects.csv    made-up projects to try it with
```

## Current limits

This is a working prototype, not ready for real applicants yet:

- There is no login, so anyone who can reach the API can see applications
- Skills on the profile page last until you refresh
- Managers review applicants through the API, not the dashboard

## Next steps

- Add logins with separate consultant and manager access
- Add applicant review to the manager dashboard
- Suggest skills from the uploaded resume

## Contributors

- [@barikajb](https://github.com/barikajb): design and code
- [@jazzmints](https://github.com/jazzmints): uploaded the first version to GitHub
