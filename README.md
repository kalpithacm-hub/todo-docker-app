# To-Do App with Docker

A simple To-Do App running inside a Docker container.

## What I Used
- HTML, CSS, JavaScript - For To-Do App frontend
- Docker - To pack and run the app
- Python - To serve the app inside container
- GitHub - To store code

## How to Run
docker build -t todo-app .
docker run -p 3000:3000 todo-app

Then open browser and go to http://localhost:3000

## Files
- index.html - To-Do App UI
- Dockerfile - Instructions to build Docker image
