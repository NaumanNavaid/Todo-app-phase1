# Todo App - Phase 2 & 3

## Project Overview
A full-stack Todo application with an AI chatbot, built during the hackathon.

## Tech Stack
- **Frontend**: Next.js 14+ (App Router), Tailwind CSS, Better Auth.
- **Backend**: FastAPI, SQLModel, Neon PostgreSQL.
- **AI**: OpenAI SDK, MCP (Model Context Protocol).

## Project Structure
- `/frontend`: Next.js web application.
- `/backend`: FastAPI Python server.
- `/specs`: Specification files.
- `/phase-1`: Legacy console application.

## Development Commands
### Backend
- `cd backend && pip install -r requirements.txt`
- `cd backend && uvicorn main:app --reload`

### Frontend
- `cd frontend && npm install`
- `cd frontend && npm run dev`

## Guidelines
- Follow RESTful API conventions.
- Use JWT for authentication between Frontend and Backend.
- Ensure all task operations are user-scoped.
- Implement MCP tools for AI interaction.
