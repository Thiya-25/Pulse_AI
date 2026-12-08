# Docker Configuration

This folder contains Dockerfiles for the Pulse AI project.

## 1. Frontend

File: Dockerfile.frontend

- Uses Node.js 20.
- Installs frontend dependencies.
- Runs the Vite development server.
- Exposes port 5173.

## 2. Backend

File: Dockerfile.backend

- Uses Node.js 22 Alpine.
- Installs backend dependencies.
- Runs the Express server.
- Exposes port 5000.

## Docker Images

Build the frontend image from the frontend project directory:

docker build -f Docker/Dockerfile.frontend -t pulse-frontend .

Build the backend image from the backend project directory:

docker build -f Docker/Dockerfile.backend -t pulse-backend .

## Note

The frontend and backend Dockerfiles are maintained separately.
