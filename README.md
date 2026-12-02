# StudyTrack – Student Assignment Planner

## Project Overview

StudyTrack is a responsive web application designed to help students manage academic assignments, track deadlines, prioritize tasks, and monitor their academic progress through a centralized dashboard.

## Features

- Add new assignments
- View existing assignments
- Edit assignment details
- Delete assignments
- Mark assignments as completed
- Track total, completed, pending, and overdue assignments
- Required field validation
- Success and error notifications
- Responsive mobile, tablet, and desktop layouts
- Integration with a deployed REST API

## Technologies Used

- Vue.js
- JavaScript
- HTML5
- CSS3
- CSS Grid and Flexbox
- Express.js
- MongoDB Atlas
- Render
- GitHub

## Vue Components

- App.vue – Main application component
- DashboardStats.vue – Displays assignment statistics
- AssignmentForm.vue – Handles assignment creation and editing
- AssignmentList.vue – Displays the assignment list
- AssignmentItem.vue – Displays individual assignments and action buttons

## Project Architecture

Vue.js Frontend → Express.js REST API → MongoDB Atlas

The frontend communicates with the Express backend through HTTP requests. The backend performs database operations using MongoDB Atlas and returns JSON responses to the frontend.

## Local Installation

1. Clone the repository.
2. Navigate to the project directory.
3. Run `npm install`.
4. Run `npm run serve`.

For local development, ensure the backend is running on port 3000 or configure the API URL accordingly.

## Production Build

Run `npm run build` to generate the production files in the `dist` directory.

## Live Deployment

Frontend:
https://sidhartha-vue.onrender.com

Backend:
https://sidhartha-express.onrender.com

REST API:
https://sidhartha-express.onrender.com/api

## Developer

Sidhartha Javvadi

University of New Haven

## Conclusion

StudyTrack demonstrates full-stack web development using Vue.js, Express.js, and MongoDB, including reusable components, REST API integration, CRUD operations, form validation, responsive design, and cloud deployment.