# TaskNest — Personal Task Manager

A responsive task planner built with HTML, CSS and vanilla JavaScript. It helps users organise daily work, set priorities, track due dates and see their progress.

## Features
- Add, edit and delete tasks
- Mark tasks as completed
- Search by task name or notes
- Filter by priority and sort the list
- Overview, Today, Upcoming and Completed views
- Dashboard counts and completion percentage
- Local storage persistence
- Responsive layout for desktop, tablet and mobile
- Form validation and safe text rendering

## Project structure
```text
Smart-Task-Manager-Final/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
├── assets/
├── docs/
│   ├── PROJECT-REPORT.md
│   └── screenshots/
├── .gitignore
└── README.md
```

## Run locally
No build tools or dependencies are needed. Open `index.html` in a modern browser. For a local server, run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a **public** repository and upload this project.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for the Pages URL to appear and test it on desktop and mobile.

## Git workflow
```bash
git init
git status
git add .
git commit -m "Create TaskNest project structure"
git add .
git commit -m "Build responsive task dashboard"
git add .
git commit -m "Add task filters and local storage"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
git log --oneline
```
Replace the remote URL with the repository you create. Keep commit messages accurate to the changes you make.

## Data and privacy
Tasks are stored in the browser's local storage on the current device. They are not sent to a server. Clearing browser site data will remove locally saved tasks.

## Author
Harish Kumar  
InternNova — Web Development, Batch 8  
Student ID: INST26WD080054
