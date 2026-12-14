# TaskNest – Personal Task Manager
## Final Web Development Project Report

**Student:** Harish Kumar  
**Student ID:** INST26WD080054  
**Programme:** InternNova – Web Development, Batch 8  
**Project type:** Individual final project

### Project objective
The objective of TaskNest is to provide a straightforward place to plan everyday work and follow its progress. The project applies the HTML, CSS and JavaScript concepts practised during the internship in one responsive website.

### Project overview
TaskNest is a browser-based task manager. The dashboard gives a quick view of all tasks, active work, completed work and the completion percentage. Users can create a task with a title, notes, due date and priority. Existing tasks can be edited, marked complete or removed. Search, priority filtering and sorting help users find the right item without scrolling through the full list. Separate navigation views show all tasks, tasks due today, upcoming tasks and completed work. The layout adjusts for smaller screens so the main actions remain usable on a phone.

### Technologies used
The website uses semantic HTML5 for page structure and form controls, CSS3 for the visual layout, Flexbox and CSS Grid for alignment, media queries for responsive behaviour, and vanilla JavaScript for application logic. Browser local storage keeps the task list available after a page refresh. No external JavaScript framework or build step is required.

### Main features
The main features are task creation, editing and deletion; completion checkboxes; due dates and priority labels; live search; priority filters; sorting; summary statistics; form validation; and local storage. User-entered text is escaped before it is added to the task list, and the form checks required fields before saving.

### Screenshots
The `screenshots` folder contains project preview images for the report. The live browser view should also be checked after deployment on a desktop-sized screen and a mobile-sized screen.

### GitHub repository and live website
Repository: **Add the public GitHub repository URL after publishing.**  
Live website: **Add the GitHub Pages URL after deployment.**

### Challenges faced
One challenge was keeping the task list and dashboard numbers in sync when a task changed. Another was making the controls fit on narrow screens without making the task information difficult to read. Saving data in the browser also required handling the case where stored data is missing or invalid.

### Solutions implemented
A single render function refreshes the task list and statistics after each change. CSS media queries rearrange the sidebar, statistics and task controls for smaller screens. A storage-loading function checks saved data and uses sample tasks when no usable list is available.

### Key learnings
This project provided practice with semantic page structure, reusable CSS classes, responsive layouts, JavaScript arrays and objects, event listeners, DOM updates, form validation, JSON and local storage. It also provided a practical structure for using Git commits and preparing a repository for GitHub Pages.

### Future improvements
Possible improvements include user accounts, cloud synchronisation, recurring tasks, calendar integration, notifications and automated tests. These features would need a backend or additional services and are outside the scope of this static website.
