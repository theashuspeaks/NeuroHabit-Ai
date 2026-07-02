# 🧠 NeuroHabit AI — AI Powered Habit Tracking Platform

<p align="center">

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react)
![NodeJS](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb)
![Gemini AI](https://img.shields.io/badge/Google-Gemini_AI-4285F4?style=for-the-badge&logo=google)
![JWT](https://img.shields.io/badge/Auth-JWT-orange?style=for-the-badge)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-38BDF8?style=for-the-badge&logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</p>

<p align="center">

An AI-powered Full Stack MERN Habit Tracking Platform that combines behavioral analytics, streak intelligence, GitHub-style activity visualization, and Google Gemini AI to help users build better habits and maintain long-term consistency.

</p>

---

# 📖 About NeuroHabit AI

NeuroHabit AI is a modern **Full Stack MERN Application** designed to help users develop sustainable habits through intelligent analytics and AI-powered coaching.

Unlike traditional habit trackers that simply record daily activity, NeuroHabit AI analyzes user behavior, detects consistency patterns, identifies broken streaks, and provides personalized recommendations using **Google Gemini AI**.

The application demonstrates practical implementation of modern full-stack development concepts including:

- Full Stack MERN Development
- REST API Architecture
- JWT Authentication
- AI Integration
- Behavioral Analytics
- MongoDB Database Design
- Responsive UI Development
- Secure User Authentication
- Dashboard Analytics

---

# ✨ Key Features

## 👤 User Features

- Secure User Registration
- JWT Login Authentication
- Create Unlimited Habits
- Edit Existing Habits
- Delete Habits
- Archive Habits
- Track Daily Habit Completion
- Personalized Dashboard
- GitHub-Style Activity Heatmap
- Weekly Performance Reports
- Monthly Statistics
- Fully Responsive Design

---

## 🤖 AI Features

### AI Weekly Performance Reports

Generate intelligent weekly reports based on:

- Completion Rate
- Consistency Score
- Streak Performance
- Behavioral Trends
- Productivity Insights

---

### AI Habit Recommendations

Receive personalized recommendations using Google Gemini AI based on:

- Personal Goals
- Existing Habits
- Historical Activity
- Daily Productivity
- Habit Categories

---

### AI Recovery Coach

Automatically detects broken streaks and generates personalized recovery plans to help users regain momentum.

---

### AI Habit Analysis

Users can interact with AI and receive natural language insights regarding:

- Habit Performance
- Progress Analysis
- Productivity Patterns
- Weekly Improvements
- Areas of Focus

---

### AI Daily Motivation

Receive AI-generated motivational messages personalized according to current streaks, consistency, and performance.

---

# 📊 Analytics & Insights

## Habit Dashboard

- Daily Progress Tracking
- Weekly Reports
- Monthly Reports
- Completion Rate
- Performance Trends
- Category Statistics
- Top Performing Habits

---

## Streak Intelligence

- Current Streak
- Longest Streak
- Consistency Score
- Habit Retention
- Daily Completion Rate

---

## GitHub Style Heatmap

Visualize activity across the previous 90 days using an interactive contribution-style heatmap.

---

# 🔒 Security Features

- JWT Authentication
- bcrypt Password Hashing
- Protected API Routes
- Secure Session Management
- Environment Variable Protection
- Input Validation
- Role-Based Access Control
- MongoDB Secure Storage

---

# 🛠 Tech Stack

## Frontend

- React.js
- Vite
- Tailwind CSS v4
- React Router DOM
- Axios
- Context API

---

## Backend

- Node.js
- Express.js
- JWT Authentication
- bcrypt
- REST APIs

---

## Database

- MongoDB Atlas
- Mongoose ODM

---

## Artificial Intelligence

- Google Gemini API

---

## Development Tools

- VS Code
- Git
- GitHub
- Postman
- MongoDB Atlas

---

# 🏗 System Architecture

```text
                     React + Vite
                           │
                           ▼
                  REST API (Express.js)
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
      │                    │                    │
 Authentication      Habit Management      Analytics Engine
      │                    │                    │
      └────────────────────┼────────────────────┘
                           │
                    Google Gemini AI
                           │
                           ▼
                   MongoDB Atlas Database
```

---

# 📁 Folder Structure

```text
NEUROHABIT-AI
│
├── frontend
│   │
│   ├── public
│   │
│   └── src
│       │
│       ├── components
│       │   ├── charts
│       │   ├── dashboard
│       │   ├── habits
│       │   ├── insights
│       │   ├── statistics
│       │   └── ui
│       │
│       ├── pages
│       │   ├── Login
│       │   ├── Register
│       │   ├── Dashboard
│       │   ├── Weekly
│       │   ├── Statistics
│       │   └── Insights
│       │
│       ├── services
│       │   ├── api
│       │   ├── auth
│       │   ├── habits
│       │   └── ai
│       │
│       ├── hooks
│       ├── context
│       ├── utils
│       └── assets
│
├── backend
│   │
│   ├── controllers
│   ├── routes
│   ├── middleware
│   ├── services
│   ├── models
│   ├── config
│   ├── database
│   └── server.js
│
├── screenshots
├── docs
├── README.md
└── package.json
```

---

# ⚙ Prerequisites

Before running the project, ensure the following are installed:

- Node.js (v18 or above)
- npm
- MongoDB Atlas
- Git
- VS Code
- Postman
- Google Gemini API Key

---

# 📥 Installation

## Clone Repository

```bash
git clone https://github.com/theashuspeaks/neurohabit-ai.git
```

Navigate to the project directory

```bash
cd neurohabit-ai
```

Install dependencies

```bash
npm install
```

Install frontend dependencies

```bash
cd frontend
npm install
```

Install backend dependencies

```bash
cd ../backend
npm install
```

---

# ☁ MongoDB Atlas Setup

### Step 1

Create a free MongoDB Atlas account.

https://www.mongodb.com/cloud/atlas

---

### Step 2

Create a **Free M0 Cluster**

---

### Step 3

Create a Database User

Example

```text
Username:
neurohabit_admin

Password:
your_password
```

---

### Step 4

Whitelist your IP

```
0.0.0.0/0
```

---

### Step 5

Copy your MongoDB Connection String

Example

```env
mongodb+srv://username:password@cluster.mongodb.net/neurohabit
```

---

# 🤖 Google Gemini API Setup

Visit

https://aistudio.google.com/

Create a new API Key.

Copy the generated API key and add it to your `.env` file.

---

# 🔐 Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_super_secret_key

GEMINI_API_KEY=your_google_gemini_api_key
```

---

# ▶ Running the Project

### Start Backend

```bash
cd backend
npm run dev
```

Backend runs on

```
http://localhost:5000
```

---

### Start Frontend

```bash
cd frontend
npm run dev
```

Frontend runs on

```
http://localhost:5173
```

---

# ✅ Project Status

✔ JWT Authentication

✔ Google Gemini AI Integration

✔ AI Habit Recommendations

✔ AI Weekly Reports

✔ AI Recovery Coach

✔ GitHub Style Heatmap

✔ Habit Analytics Dashboard

✔ Responsive UI

✔ MERN Stack Architecture

✔ MongoDB Atlas Integration

---
# 📮 API Overview

NeuroHabit AI follows a RESTful API architecture for seamless communication between the React frontend and Express backend.

---

## Authentication APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/auth/profile` | Get logged in user profile |
| PUT | `/api/auth/profile` | Update user profile |

---

## Habit APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/habits` | Fetch all habits |
| POST | `/api/habits` | Create new habit |
| PUT | `/api/habits/:id` | Update habit |
| DELETE | `/api/habits/:id` | Delete habit |
| PATCH | `/api/habits/:id/archive` | Archive habit |
| PATCH | `/api/habits/:id/complete` | Mark habit as completed |

---

## Analytics APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/analytics/dashboard` | Dashboard statistics |
| GET | `/api/analytics/weekly` | Weekly performance |
| GET | `/api/analytics/monthly` | Monthly insights |
| GET | `/api/analytics/heatmap` | 90-Day Heatmap Data |

---

## AI APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/api/ai/recommendations` | AI Habit Suggestions |
| POST | `/api/ai/report` | Weekly AI Report |
| POST | `/api/ai/recovery` | AI Recovery Coach |
| POST | `/api/ai/chat` | Habit Analysis Chat |
| GET | `/api/ai/motivation` | Daily Motivation |

---

# 🔐 Authentication Flow

```text
User Registration
        │
        ▼
Account Created
        │
        ▼
Password Encrypted (bcrypt)
        │
        ▼
JWT Token Generated
        │
        ▼
Protected API Access
        │
        ▼
Personal Dashboard
```

---

# 🤖 AI Workflow

```text
User Activity
      │
      ▼
Habit Completion Data
      │
      ▼
Analytics Engine
      │
      ▼
Google Gemini AI
      │
      ▼
Behavior Analysis
      │
      ▼
Personalized Insights
      │
      ▼
Recommendations & Reports
```

---

# 📊 Dashboard Modules

The dashboard is divided into multiple intelligent sections.

### User Dashboard

- Daily Progress
- Active Habits
- Weekly Completion
- Monthly Statistics
- Habit Categories
- AI Insights
- Heatmap
- Current Streak

---

### AI Dashboard

- Weekly AI Reports
- AI Recommendations
- Daily Motivation
- Recovery Coach
- Behavioral Analysis
- Performance Summary

---

### Analytics Dashboard

- Completion Percentage
- Longest Streak
- Habit Rankings
- Category Distribution
- Productivity Score
- Weekly Growth
- Monthly Performance

---

# 🧠 Artificial Intelligence Modules

## AI Weekly Reports

Generates intelligent weekly reports based on:

- Completion Trends
- Behavioral Analysis
- Consistency Score
- Productivity Pattern
- Overall Performance

---

## AI Habit Recommendations

Provides intelligent suggestions using:

- Existing Habits
- User Goals
- Daily Routine
- Historical Performance
- Habit Categories

---

## AI Recovery Coach

Detects:

- Broken Streaks
- Low Activity
- Inconsistent Habits

Then generates a personalized recovery strategy.

---

## AI Daily Motivation

Creates motivational messages using:

- Current Streak
- User Activity
- Weekly Progress
- Habit Performance

---

# 📈 Analytics Features

The analytics engine provides detailed insights including:

- Daily Completion Rate
- Weekly Reports
- Monthly Reports
- Habit Consistency
- Longest Streak
- Current Streak
- Productivity Score
- Performance Comparison
- Category Analytics
- Habit Retention

---

# 📱 Responsive Design

NeuroHabit AI is fully responsive across:

- Desktop
- Laptop
- Tablet
- Mobile

Built with **Tailwind CSS v4**.



---

# 🧪 API Testing

You can test the complete backend using:

- Postman
- Thunder Client
- Insomnia

Recommended workflow:

1. Register User
2. Login
3. Obtain JWT Token
4. Create Habits
5. Track Daily Progress
6. Generate AI Reports
7. Test Analytics APIs

---

# 🚀 Deployment

## Frontend

Recommended Platforms

- Vercel
- Netlify

---

## Backend

Recommended Platforms

- Render
- Railway

---

## Database

- MongoDB Atlas

---

## AI Service

- Google Gemini API

# 🎯 Learning Outcomes

This project strengthened practical understanding of:

- MERN Stack Development
- REST API Design
- JWT Authentication
- React Context API
- MongoDB Schema Design
- Express Middleware
- AI API Integration
- Prompt Engineering
- Behavioral Analytics
- Dashboard Development
- Protected Routes
- Responsive UI Design
- Full Stack Deployment

---

# 👨‍💻 Author

## Ashutosh Mishra

**Full Stack Developer • MERN Stack Developer • AI Enthusiast**

### Connect with me

- **GitHub:** https://github.com/theashuspeaks
- **LinkedIn:** [https://www.linkedin.com/in/theashuspeaks/](https://www.linkedin.com/in/theashuspeaks/)

---

<p align="center">

Made with ❤️ using React, Node.js, MongoDB & Google Gemini AI.

**© 2026 Ashutosh Mishra • theashuspeaks**

</p>