# AI Job Assistant

A Python backend prototype for organising job applications. This project explores how a structured API and database can support a job-search workflow.

## Architecture

- `app/main.py` — application entry point
- `app/routers/applications.py` — job application routes
- `app/models.py` — data models
- `app/schemas.py` — request and response schemas
- `app/db.py` — database configuration
- `backend/requirements.txt` — Python dependencies

## Local development

Create a fresh virtual environment, install dependencies from `backend/requirements.txt`, and configure the database using environment variables before starting the application. Keep credentials and local configuration out of version control.

## Project status

Development prototype; setup and end-to-end testing have not yet been independently verified. The repository also contains an older tracked virtual environment. Planned improvements include dependency cleanup, documented configuration, API tests and deployment validation.
