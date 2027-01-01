# swibit-lab

## What the system does

swibit-lab is a task manager.
A user creates, lists, updates and deletes tasks through an HTTP API.
The planned stack is FastAPI, PostgreSQL, JWT, Docker, Redis, pytest, Alembic and GitHub Actions.
Status: Week 3. `GET /health` works. The rest of the API does not exist yet.

## Requirements

- Git
- Python 3.12

## Setup

Each step is one command, followed by the result you should see.
The commands are for Windows PowerShell.

1. Check the Python version.

   ```powershell
   python --version
   ```

   You should see `Python 3.12.x`.

2. Create a virtual environment in the `.venv` folder.

   ```powershell
   python -m venv .venv
   ```

   You should see no output. A `.venv` folder appears.

3. Activate the virtual environment.

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   You should see `(.venv)` at the start of the prompt.
   On macOS or Linux, run `source .venv/bin/activate` instead.

4. Install the dependencies.

   ```powershell
   python -m pip install -r backend/requirements.txt
   ```

   You should see `Successfully installed` followed by a list that includes `fastapi` and `uvicorn`.

## Run

Run these commands in the terminal where the virtual environment is active.
If the prompt does not start with `(.venv)`, repeat Setup step 3 first.

1. Go to the backend folder.

   ```powershell
   cd backend
   ```

   The prompt path now ends with `backend`.

2. Start the server.

   ```powershell
   python -m uvicorn app.main:app --reload
   ```

   You should see `Uvicorn running on http://127.0.0.1:8000`.

3. Open `http://127.0.0.1:8000/health` in a browser.
   You should see `{"status":"ok"}`.
   Open `http://127.0.0.1:8000/docs` to see the interactive docs.

Press `Ctrl+C` to stop the server.

If you see `No module named pip` or `No module named uvicorn`, the virtual environment is not active.
The `python` command then points to another Python installation.
Activate the environment again (Setup step 3) and repeat the command.

## Tests

Not added yet. The project will use pytest.

## Environment variables

Not added yet. Secrets will go in a `.env` file.
The `.env` file is listed in `.gitignore`, so it never enters the repository.

## API overview

Not added yet. The seven paths will be listed in `docs/api.md`.