# Student Study Planner

A small browser-based study planner. Add tasks, assign a subject, mark tasks complete, delete tasks, and track progress.

## Requirements
- A modern web browser
- Python 3 (only needed for the local run command below)

## Run locally
1. Extract this ZIP file.
2. Open a terminal in the `student_study_planner` folder.
3. Run:

```bash
python -m http.server 8000
```

4. Open `http://localhost:8000` in your browser.

On Windows, if `python` is not recognized, try:

```bash
py -m http.server 8000
```

## Current working features
- Add a task with a subject.
- Mark a task complete or incomplete.
- Delete a task.
- Automatically calculate total, completed, remaining, and percentage complete.
- Save tasks in browser local storage so they remain after refresh on the same browser/device.

## Limitations
- Data is stored only in the current browser on the current device.
- There is no account, cloud sync, reminder, or multi-user support.
- Clearing browser storage removes saved tasks.

## Deploy
This is a static website. Create a public GitHub repository and upload `index.html` and `README.md`.
- Netlify: import the GitHub repository; publish directory is the repository root.
- Vercel: import the GitHub repository; framework preset can be `Other`, with the root directory as the project directory.

After deployment, paste the actual public repository URL and live deployment URL into your submission. Do not use placeholder links.
