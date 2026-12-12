# Node.js Demo App – DevOps Internship Task 1

## Project Overview

This project demonstrates the development, containerization, and automated deployment of a Node.js application using Docker and GitHub Actions.

The application includes a health-check endpoint to verify that the server is running successfully.

## Technologies Used

- Node.js
- Express.js
- Docker
- Git & GitHub
- GitHub Actions
- Docker Hub
- JavaScript

## Project Features

- Node.js web application
- Health-check API endpoint
- Docker containerization
- Automated testing using Node.js test runner
- Continuous Integration and Continuous Deployment (CI/CD)
- Automatic Docker image build and publishing

## Application Endpoint

**Health Check URL:** `/health`

Example response:

```json
{
  "status": "healthy",
  "message": "Application is running"
}
```

## Project Structure

```text
task-1/
│
├── .github/
│   └── workflows/
│       └── main.yml
│
├── app.js
├── app.test.js
├── Dockerfile
├── .dockerignore
├── .gitignore
├── package.json
└── package-lock.json
```

## Run Locally

1. Clone the repository:

```bash
git clone https://github.com/sruthika0225/nodejs-demo-app.git
```

2. Navigate to the project directory:

```bash
cd nodejs-demo-app
```

3. Install dependencies:

```bash
npm install
```

4. Start the application:

```bash
npm start
```

5. Open:

```text
http://localhost:3000/health
```

## Run Tests

Execute:

```bash
npm test
```

The automated test verifies the health-check endpoint and its JSON response.

## Docker Instructions

Build the Docker image:

```bash
docker build -t nodejs-demo-app .
```

Run the container:

```bash
docker run -d -p 3000:3000 --name nodejs-demo-container nodejs-demo-app
```

Stop the container:

```bash
docker stop nodejs-demo-container
```

Remove the container:

```bash
docker rm nodejs-demo-container
```

## Docker Hub

Published Docker image:

**Repository:** `sruthika25/nodejs-demo-app`

**Tag:** `latest`

Pull the image:

```bash
docker pull sruthika25/nodejs-demo-app:latest
```

Docker Hub: https://hub.docker.com/r/sruthika25/nodejs-demo-app

## CI/CD Pipeline

GitHub Actions automates the following process whenever code is pushed to the `main` branch:

1. Checkout source code.
2. Set up Node.js.
3. Install dependencies.
4. Run automated tests.
5. Log in to Docker Hub using GitHub Secrets.
6. Build the Docker image.
7. Push the image to Docker Hub.

### GitHub Secrets

The following repository secrets are configured:

- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

These credentials allow GitHub Actions to authenticate securely with Docker Hub.

## Project Links

- **GitHub Repository:** https://github.com/sruthika0225/nodejs-demo-app
- **Docker Hub Repository:** https://hub.docker.com/r/sruthika25/nodejs-demo-app

## Conclusion

This project demonstrates the implementation of a basic DevOps CI/CD workflow using Node.js, Docker, GitHub Actions, and Docker Hub. It automates application testing, Docker image creation, and image publishing, reducing manual deployment steps.