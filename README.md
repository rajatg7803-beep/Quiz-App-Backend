# 🎯 Quiz Builder (Backend)

A simple and clean **Node.js + Express** API backend for the Quiz Builder app.  
It stores quizzes in **MongoDB Atlas** and provides REST endpoints to create, read, update, and delete quizzes.

---

## 🗂 Folder Structure
├─ backend/
│  ├─ server.js
│  ├─ .env
│  ├─ package.json
│  ├─ routes/
|     ├─ quizRoutes.js
│  └─ models/
│     ├─ Quiz.js

   
## 🚀 Setup Instructions
cd backend 
npm init -y 
npm install express mongoose cors
npm install --save-dev nodemon
npm install dotenv
npm run dev

##.env file
MONGO_URI=mongodb+srv://your-URL
PORT=5000

## Features
Create quizzes with multiple questions and options
Edit or delete any quiz
Play quizzes with live progress tracking
Review final score and correct answers
Responsive modern UI built with pure CSS

##🧩 Tech Stack
Server: Node.js + Express
Database: MongoDB Atlas via Mongoose
Environment Variables: dotenv
CORS Enabled for frontend connection

##📡 API Endpoints
Method	Endpoint	         Description
GET	    /api/quizzes	     Fetch all quizzes
POST	  /api/quizzes	     Create a new quiz
PUT	    /api/quizzes/:id	 Update a quiz
DELETE	/api/quizzes/:id	 Delete a quiz


