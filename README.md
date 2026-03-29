# OnlineLearning LMS

> LMS with courses, quizzes, certificates, and WebRTC sessions

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
React, TypeScript, FastAPI, PostgreSQL, WebRTC

## 🏗️ Architecture
Backend service with React, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/onlinelearning-lms
cd onlinelearning-lms

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
