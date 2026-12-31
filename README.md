# swibit-lab

## What the system does

swibit-lab is a task manager.
A user creates, lists, updates and deletes tasks through an HTTP API.
The planned stack is FastAPI, PostgreSQL, JWT, Docker, Redis, pytest, Alembic and GitHub Actions.
Status: Week 3. The API does not exist yet.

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

4. Install FastAPI and uvicorn.

   ```powershell
   python -m pip install fastapi uvicorn
   ```

   You should see `Successfully installed` followed by a list that includes `fastapi` and `uvicorn`.

## Run

Not added yet. This section is added when the first endpoint `GET /health` exists.

## Tests

Not added yet. The project will use pytest.

## Environment variables

Not added yet. Secrets will go in a `.env` file.
The `.env` file is listed in `.gitignore`, so it never enters the repository.

## API overview

Not added yet. The seven paths will be listed in `docs/api.md`.