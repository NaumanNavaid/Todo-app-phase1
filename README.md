# Todo AI Assistant - Hackathon Replica

This is a modern full-stack Todo application with an integrated AI assistant.

## Tech Stack
- **Frontend**: Next.js 16+ (App Router), Tailwind CSS, Axios.
- **Backend**: FastAPI (Python), SQLModel ORM, PostgreSQL.
- **AI**: OpenAI GPT-3.5/4 with tool-calling capabilities.

## Setup Instructions

### 1. Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file based on `.env.example`:
   ```bash
   cp .env.example .env
   ```
4. Update `.env` with your:
   - `DATABASE_URL` (e.g., from Neon PostgreSQL)
   - `SECRET_KEY` (any random string)
   - `OPENAI_API_KEY` (your OpenAI key)
5. Start the backend:
   ```bash
   uvicorn main:app --reload
   ```

### 2. Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env.local` file:
   ```bash
   echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
   ```
4. Start the frontend:
   ```bash
   npm run dev
   ```

## Features
- **Authentication**: Secure signup and login with JWT tokens.
- **Task Management**: CRUD operations for todos.
- **AI Chatbot**: Manage tasks using natural language.
  - "Add a task to buy groceries"
  - "What's on my list?"
  - "Mark task X as complete"
  - "Delete task Y"
- **Modern UI**: Clean, responsive design built with Tailwind CSS.

## Project Structure
- `/backend`: FastAPI application.
- `/frontend`: Next.js application.
- `/phase-1`: Original console application.
- `/Todo-app-phase-2-and-3`: Reference code.
