# 🚀 Hired Premium — Advanced React Job Board
 ## Overview

Hired Premium is a modern, production-ready job board application built with React. It demonstrates how large datasets can be efficiently searched, filtered, and managed entirely on the client side, similar to real-world job portals, e-commerce platforms, and dashboards.

The application is fully containerized using Docker and runs with a single command, making it suitable for production-like deployments.

 ## Features
 ## Intelligent Job Discovery

- Filter jobs by Job Type (Remote / Hybrid / Onsite)

- Multi-select Skill filtering with AND-based logic

- Salary range filtering

- Debounced search by job title or company name

 ## Flexible Viewing Experience

- Toggle between Grid and List layouts

- Smooth UI transitions between view modes

- Fully responsive design for desktop, tablet, and mobile

 ## Bookmarking & Application Tracking

- One-click job bookmarking

- Bookmarks persisted using Local Storage

- Dedicated Application Tracker page to view saved jobs

##  Pagination & Sorting

- Client-side pagination for large job lists

- Sorting by salary (high → low) or recency

 ## Clean & Minimal UI

- Premium black-and-white theme

- Custom CSS (no UI libraries)

- Subtle animations and modern spacing

- Distraction-free, content-first layout

 ## Tech Stack
Layer	           Technology
Frontend	       React 18
Routing	           React Router v6
Styling	           Vanilla CSS (Flexbox, Grid, CSS Variables)
State Management   React Hooks
Data	           Local JSON (Mock Data)
Build Tool	       Vite
Containerization	Docker & Docker Compose
 ## Project Structure
job-board/
├── src/
│   ├── components/
│   ├── pages/
│   ├── data/
│   ├── hooks/
│   ├── utils/
│   └── App.jsx
│
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
└── README.md

## Running the Application with Docker
- Prerequisites
Docker Desktop installed
- Steps
docker compose up --build -d
After the container becomes healthy, open:
http://localhost:3000
## Test Automation Support
All major UI elements include data-testid attributes for automated testing.
## Key Test IDs
- Job Cards: data-testid="job-card-JOB_ID"
- Search Input: data-testid="search-input"
- View Toggles: data-testid="grid-view-btn",  
- data-testid="list-view-btn"
- Salary Slider: data-testid="filter-salary-slider"
- Bookmark Button:data-testid="bookmark-btn-JOB_ID"
- Pagination: data-testid="pagination-controls", data-testid="pagination-next"
## Application Routes
Route	       Description
/	           Main job listings with filters, search, and pagination
/tracker	   Displays bookmarked jobs

## Why This Project Matters
This project reflects real-world frontend development challenges, including:
- Managing complex UI state
- Efficiently filtering large datasets
- Building scalable component-based architectures
- Persisting user preferences
- Deploying frontend applications using Docker
- It closely resembles production-grade applications used in modern job portals and search-driven platforms.

## Author
Mythili Anisetti
