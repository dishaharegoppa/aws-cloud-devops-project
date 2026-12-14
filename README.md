# Automated AWS Deployment Using Docker and GitHub Actions

## Project Overview

This project demonstrates an automated deployment pipeline using AWS EC2, Docker, and GitHub Actions.

A web application is containerized using Docker and deployed on an AWS EC2 Linux server. GitHub Actions automates the deployment whenever new code is pushed to the `main` branch.

## Architecture

**Deployment flow:**

MacBook (VS Code) → GitHub Repository → GitHub Actions → Self-Hosted Runner on AWS EC2 → Docker Image Build → Docker Container → Live Web Application

## Technologies Used

- **AWS EC2:** Hosts the Linux server and web application.
- **Docker:** Containerizes the web application.
- **Git:** Tracks source code changes.
- **GitHub:** Stores the project repository.
- **GitHub Actions:** Automates the deployment workflow.
- **Self-Hosted Runner:** Executes GitHub Actions jobs on the EC2 instance.
- **Nginx:** Serves the web application.
- **Amazon Linux 2023:** Operating system running on EC2.

## How It Works

1. Develop or update the application locally using VS Code.
2. Use Git to commit and push changes to GitHub.
3. GitHub Actions automatically triggers when changes are pushed to the `main` branch.
4. The self-hosted runner on AWS EC2 executes the workflow.
5. Docker builds a new image using the updated application files.
6. The previous application container is removed.
7. A new Docker container is started.
8. The updated web application becomes accessible through the EC2 public IP.

## Key Features

- Dockerized web application.
- Automated deployment using GitHub Actions.
- Self-hosted GitHub Actions runner on AWS EC2.
- Automatic application updates after Git pushes.
- Nginx-based web server.

## Project Outcome

Successfully implemented and tested an end-to-end CI/CD deployment workflow. Changes pushed to the GitHub repository were automatically deployed to the AWS EC2 server, and the updated application was verified through a web browser.

## Learning Outcomes

- AWS EC2 instance provisioning and Linux administration.
- Docker image creation and container management.
- Git and GitHub version control.
- GitHub Actions workflow configuration.
- Self-hosted runner setup and management.
- Basic CI/CD pipeline implementation.

## Future Improvements

- Add automated application tests.
- Introduce Docker image versioning.
- Implement deployment health checks and rollback.
- Explore container image storage using Amazon ECR.
