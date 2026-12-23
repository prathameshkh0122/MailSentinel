# MailSentinel – Development Setup Guide

This guide explains how to set up and run the **ThreatLens frontend and backend locally**.

The project is divided into two independent parts:

- **Frontend:** React + TypeScript + Vite
- **Backend:** Python + FastAPI

Each developer can work on their assigned folder independently, run the application locally, and verify their changes before pushing them to GitHub.

---

## 1. Project Structure

```text
ThreatLens/
│
├── frontend/          # React frontend application
│
├── backend/           # Python FastAPI backend
│
├── docs/              # Project documentation
│
├── .gitignore
└── README.md
```

## 2. Prerequisites

Before starting, make sure you have installed the following:

| Software | Purpose |
|---|---|
| Git | Clone and manage the repository |
| Node.js (20.19+ or 22.12+) | Run the frontend |
| npm | Install frontend dependencies |
| Python (3.11+) | Run the backend |
| uv | Manage Python dependencies |

Verify the installations using:

```bash
git --version
node -v
npm -v
python --version
uv --version
```

If these commands return version numbers, the required tools are installed.

---

# 3. Frontend Setup

**Assigned to: Sneha**

The frontend is developed using React, TypeScript, Vite and Tailwind CSS.

### Step 1: Clone the repository

If you haven't already cloned the project:

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Replace `<GITHUB_REPOSITORY_URL>` with the actual GitHub repository URL.

Navigate into the project:

```bash
cd MailSentinel
```

### Step 2: Navigate to the frontend folder

```bash
cd frontend
```

This moves your terminal into the frontend directory, where all frontend-related commands will be executed.

### Step 3: Install dependencies

```bash
npm install
```

**What does this do?**

- Reads the `package.json` file.
- Downloads the required frontend libraries and packages.
- Creates the `node_modules` folder.
- Prepares the frontend application for execution.

This command only needs to be run during the initial setup or whenever dependencies change.

### Step 4: Start the frontend development server

```bash
npm run dev
```

**What does this do?**

- Starts the Vite development server.
- Compiles and serves the React application.
- Watches for changes in frontend files.
- Automatically updates the browser when supported files are modified.

Once started, the terminal will display a local URL similar to:

```text
Local: http://localhost:5173/
```

Open this URL in your browser to view the application.

### Step 5: Check your frontend changes

Keep the development server running while working.

Whenever you modify files inside the `frontend/src/` directory:

1. Save your changes.
2. Switch to the browser.
3. Check the updated output.

Vite automatically reloads the application when files are changed.

You generally do not need to stop and restart the server for normal UI changes.

### Step 6: Stop the frontend server

To stop the running development server:

```bash
Ctrl + C
```

This terminates the local frontend server.

---

# 4. Backend Setup

**Assigned to: Prathamesh**

The backend is developed using Python and FastAPI.

### Step 1: Clone the repository

If you haven't already cloned the project:

```bash
git clone <GITHUB_REPOSITORY_URL>
```

Navigate into the project:

```bash
cd MailSentinel
```

### Step 2: Navigate to the backend folder

```bash
cd backend
```

This moves your terminal into the backend directory.

### Step 3: Install backend dependencies

```bash
uv sync
```

**What does this do?**

- Reads the backend dependency configuration.
- Creates the Python virtual environment if required.
- Installs the required Python packages.
- Synchronises installed dependencies with the project configuration.

Run this command during initial setup and whenever backend dependencies are updated.

### Step 4: Start the backend development server

```bash
uv run uvicorn app.main:app --reload
```

**What does this do?**

- `uv run`: Executes the command using the project's Python environment.
- `uvicorn`: Starts the ASGI server.
- `app.main:app`: Identifies the FastAPI application inside `app/main.py`.
- `--reload`: Automatically restarts the backend when Python source files change.

Once started, the backend will be available at:

```text
http://127.0.0.1:8000
```

### Step 5: Check your backend output

FastAPI provides an interactive API documentation interface.

Open the following URLs in your browser:

| URL | Purpose |
|---|---|
| http://127.0.0.1:8000 | Check the root API response |
| http://127.0.0.1:8000/api/health | Check backend health |
| http://127.0.0.1:8000/docs | Interactive API documentation |

You can use `/docs` to:

- View available API endpoints.
- Execute API requests.
- Check response data.
- Verify whether your backend changes are working correctly.

When you modify backend Python files, save them and check the terminal for automatic reload messages.

### Step 6: Stop the backend server

To stop the running server:

```bash
Ctrl + C
```

---

# 5. Working Independently

Both developers can work on their assigned folders without needing to run the entire application.

| Developer | Working directory | Run command | Local output |
|---|---|---|---|
| Frontend | `frontend/` | `npm run dev` | `localhost:5173` |
| Backend | `backend/` | `uv run uvicorn app.main:app --reload` | `127.0.0.1:8000` |

**Important:** Each developer should open a separate terminal for their respective work.

The frontend and backend servers can also run simultaneously on the same computer using two terminals.

---

# 6. Checking Changes Before Pushing to GitHub

Before pushing your work, make sure your changes are working correctly.

### Step 1: Check modified files

From the project root directory:

```bash
git status
```

This displays the files you have modified, added or deleted.

### Step 2: Check your changes (Not necessary - will be explained later)

```bash
git diff
```

This displays the actual changes made to tracked files.

Review the output to ensure that you haven't accidentally modified unrelated files.

### Step 3: Stage your changes

```bash
git add .
```

This stages your modified and newly created files for the next commit.

If you want to stage only a specific folder:

```bash
git add frontend/
```

Or:

```bash
git add backend/
```

### Step 4: Commit your changes

```bash
git commit -m "Describe your changes here"
```

Example:

```bash
git commit -m "Update frontend dashboard layout"
```

### Step 5: Push changes to GitHub

```bash
git push
```

This uploads your committed changes to the remote repository.

---

# 7. Before Starting a New Work Session

Always synchronise your local repository with GitHub before starting new work.

Navigate to the project root directory and execute:

```bash
git pull
```

This fetches and integrates the latest changes from the remote branch.

Then navigate into your assigned folder and start the development server.

**Recommended workflow:**

```text
Pull latest changes
       |
       v
Open assigned folder
       |
       v
Install dependencies if required
       |
       v
Start local development server
       |
       v
Make code changes
       |
       v
Check output locally
       |
       v
Review Git changes
       |
       v
Commit and push to GitHub
```

---

# 8. Common Issues and Solutions

| Issue | Possible solution |
|---|---|
| `npm` command not found | Install Node.js and restart the terminal. |
| `uv` command not found | Install uv and reopen the terminal. |
| Frontend dependencies missing | Run `npm install` inside `frontend/`. |
| Backend dependencies missing | Run `uv sync` inside `backend/`. |
| Port 5173 already in use | Stop the other frontend server or use another port. |
| Port 8000 already in use | Stop the other backend server or configure another port. |
| Frontend changes not appearing | Save the file and refresh the browser if necessary. |
| Backend changes not appearing | Check the terminal for reload errors and restart the server if needed. |
| Git push rejected | Pull the latest remote changes and resolve any conflicts before pushing. |

---

# 9. Important Notes

1. Do not delete or modify dependency configuration files such as `package.json`, `package-lock.json`, `pyproject.toml` or `uv.lock` unnecessarily.
2. If you install a new frontend package, make sure the updated dependency files are committed.
3. If you add a new Python dependency, use `uv add <package-name>` from the backend directory.
4. Do not push passwords, API keys, database credentials or other sensitive information to GitHub.
5. Always test your changes locally before committing.
6. Avoid modifying files outside your assigned module unless coordinated with the other developer.
7. If both developers need to modify the same file, coordinate beforehand to avoid Git merge conflicts.

---

**Happy Developing!**

*MailSentinel – AI-Powered Email Threat Detection, Geolocation and Forensic Intelligence Platform.*
