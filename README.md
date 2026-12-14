# Week 4 – Automated Deployment Using GitHub Actions

## Project Overview
This project demonstrates a basic CI/CD pipeline using GitHub Actions and Docker. The TechNova website is automatically built, tested, and pushed to Docker Hub whenever code is pushed to the main branch.

## Technologies Used
- Git and GitHub
- GitHub Actions
- Docker
- Docker Hub
- YAML
- HTML and CSS
- Ubuntu Linux

## CI/CD Pipeline Steps
1. Checkout source code from GitHub.
2. Build the Docker image.
3. Run the Docker container.
4. Test website availability and content.
5. Authenticate securely with Docker Hub using GitHub Secrets.
6. Push the Docker image to Docker Hub.
7. Stop and remove the test container.

## Security
Docker Hub credentials are stored securely as GitHub Repository Secrets:
- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN

No credentials are stored in the project source code.

## Docker Hub
https://hub.docker.com/r/saajid05/technova-website

## GitHub Repository
https://github.com/saajid593/codomax-Week-4-GitHub-Actions

## Outcome
Successfully implemented an automated Docker build, website test, and Docker Hub image publishing pipeline using GitHub Actions.
