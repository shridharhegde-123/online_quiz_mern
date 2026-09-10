# \# Online Quiz MERN Project

# 

# \## 1. Project Overview

# 

# The Online Quiz MERN Project is a web-based quiz application developed using the MERN stack.

# 

# MERN stands for:

# 

# \* MongoDB – Database

# \* Express.js – Backend framework

# \* React.js – Frontend library

# \* Node.js – Backend runtime

# 

# The application allows users to register, log in, participate in quizzes, view scores, and check the leaderboard. Administrators can manage quizzes and questions.

# 

# \## 2. Project Structure

# 

# ```text

# Online\_Quiz\_MERN/

# │

# ├── Backend/

# │   ├── src/

# │   ├── package.json

# │   ├── .env

# │   ├── .env.example

# │   ├── .gitignore

# │   ├── .dockerignore

# │   └── Dockerfile

# │

# ├── Frontend/

# │   ├── src/

# │   ├── package.json

# │   ├── .dockerignore

# │   └── Dockerfile

# │

# ├── docker-compose.yml

# ├── Jenkinsfile

# ├── .gitignore

# └── README.md

# ```

# 

# \## 3. Secure Environment Variables

# 

# Sensitive information such as database connection details, administrator credentials, and JWT secrets should not be stored directly in source code.

# 

# The project uses a `.env` file in the Backend folder.

# 

# Example:

# 

# ```env

# DATABASE=mongodb://localhost:27017/online\_quiz

# ADMIN\_NAME=Shridhar

# ADMIN\_EMAIL=shridhar@gmail.com

# ADMIN\_PASSWORD=CHANGE\_THIS\_TO\_A\_NEW\_PASSWORD

# JWT\_SECRET=GENERATE\_A\_NEW\_LONG\_RANDOM\_SECRET

# ```

# 

# The actual `.env` file is kept locally and is not uploaded to GitHub.

# 

# \## 4. Using dotenv

# 

# The dotenv package is used to load environment variables from the `.env` file.

# 

# The backend loads dotenv using:

# 

# ```javascript

# require("dotenv").config();

# ```

# 

# The application can then access the values using:

# 

# ```javascript

# process.env.DATABASE

# process.env.ADMIN\_PASSWORD

# process.env.JWT\_SECRET

# ```

# 

# This prevents sensitive configuration from being hardcoded in the application.

# 

# \## 5. .env.example

# 

# A `.env.example` file is provided so that other developers know which environment variables are required.

# 

# It contains placeholders instead of real secrets.

# 

# The `.env.example` file can safely be committed to GitHub.

# 

# \## 6. .gitignore

# 

# The project uses `.gitignore` to prevent sensitive files and unnecessary dependencies from being uploaded.

# 

# Important entries include:

# 

# ```gitignore

# .env

# Backend/.env

# Frontend/.env

# node\_modules/

# Backend/node\_modules/

# Frontend/node\_modules/

# build/

# dist/

# npm-debug.log\*

# ```

# 

# Therefore, the real `.env` file is not tracked by Git.

# 

# \## 7. Verification of Environment Security

# 

# The following command was used to verify that the real `.env` file is not tracked:

# 

# ```powershell

# git ls-files | Where-Object { $\_ -match '(^|/)\\.env$' }

# ```

# 

# No output confirms that the real `.env` file is not tracked.

# 

# The following command verifies that `.env.example` is tracked:

# 

# ```powershell

# git ls-files | Where-Object { $\_ -match '\\.env\\.example$' }

# ```

# 

# Expected result:

# 

# ```text

# Backend/.env.example

# ```

# 

# \## 8. Docker Configuration

# 

# Docker is used to containerize the application.

# 

# The project contains separate Dockerfiles for the Backend and Frontend.

# 

# \### Backend Dockerfile

# 

# ```dockerfile

# FROM node:20

# 

# WORKDIR /app

# 

# COPY package\*.json ./

# 

# RUN npm install

# 

# COPY . .

# 

# EXPOSE 4000

# 

# CMD \["node", "src/index.js"]

# ```

# 

# \### Frontend Dockerfile

# 

# The React frontend is built first and then served using Nginx.

# 

# ```dockerfile

# FROM node:20 AS build

# 

# WORKDIR /app

# 

# COPY package\*.json ./

# 

# RUN npm install

# 

# COPY . .

# 

# RUN npm run build

# 

# FROM nginx:alpine

# 

# COPY --from=build /app/build /usr/share/nginx/html

# 

# EXPOSE 80

# 

# CMD \["nginx", "-g", "daemon off;"]

# ```

# 

# \## 9. Docker Security

# 

# The `.dockerignore` files prevent sensitive files and unnecessary dependencies from being included in Docker build contexts.

# 

# Backend `.dockerignore`:

# 

# ```text

# .env

# node\_modules

# npm-debug.log

# ```

# 

# Frontend `.dockerignore`:

# 

# ```text

# .env

# node\_modules

# build

# npm-debug.log

# ```

# 

# This provides an additional layer of protection for environment files.

# 

# \## 10. Docker Compose

# 

# The project uses Docker Compose to run MongoDB, Backend, and Frontend together.

# 

# Services:

# 

# 1\. MongoDB

# 2\. Backend

# 3\. Frontend

# 

# MongoDB uses port 27017.

# 

# Backend uses port 4000.

# 

# Frontend uses port 3000.

# 

# The backend connects to MongoDB using the Docker service name:

# 

# ```text

# mongodb://mongodb:27017/online\_quiz

# ```

# 

# Inside Docker, `mongodb` refers to the MongoDB service.

# 

# \## 11. Running the Project with Docker

# 

# Start the application using:

# 

# ```powershell

# docker compose up -d

# ```

# 

# Check running containers:

# 

# ```powershell

# docker ps

# ```

# 

# The expected containers are:

# 

# ```text

# online-quiz-mongodb

# online-quiz-backend

# online-quiz-frontend

# ```

# 

# The frontend can be accessed through:

# 

# ```text

# http://localhost:3000

# ```

# 

# The backend runs on:

# 

# ```text

# http://localhost:4000

# ```

# 

# \## 12. Jenkins CI Pipeline

# 

# A Jenkinsfile is included in the project root.

# 

# The Jenkins pipeline performs the following stages:

# 

# 1\. Checkout source code from GitHub

# 2\. Install Backend dependencies

# 3\. Install Frontend dependencies

# 4\. Build the React frontend

# 5\. Display success or failure message

# 

# Main stages:

# 

# ```text

# Checkout

# &#x20;  ↓

# Backend Install

# &#x20;  ↓

# Frontend Install

# &#x20;  ↓

# Frontend Build

# ```

# 

# The Jenkinsfile is stored at:

# 

# ```text

# Online\_Quiz\_MERN/Jenkinsfile

# ```

# 

# \## 13. GitHub Repository

# 

# The project source code is maintained in a GitHub repository.

# 

# Repository:

# 

# ```text

# https://github.com/shridharhegde-123/online\_quiz\_mern

# ```

# 

# The repository contains the application source code, Docker configuration, Jenkins pipeline, and `.env.example`.

# 

# The real `.env` file is excluded from the repository.

# 

# \## 14. Git Commands Used

# 

# The project was managed using Git.

# 

# Important commands:

# 

# ```powershell

# git status

# ```

# 

# Checks the working tree.

# 

# ```powershell

# git add .

# ```

# 

# Stages project changes.

# 

# ```powershell

# git commit -m "Commit message"

# ```

# 

# Creates a commit.

# 

# ```powershell

# git push origin main

# ```

# 

# Uploads commits to GitHub.

# 

# ```powershell

# git fetch origin

# ```

# 

# Updates information about the remote repository.

# 

# ```powershell

# git status -sb

# ```

# 

# Checks whether the local branch is synchronized with the remote branch.

# 

# \## 15. Security Best Practices

# 

# The following security practices are followed:

# 

# \* Never upload `.env` files to GitHub.

# \* Never hardcode passwords or JWT secrets in source code.

# \* Use environment variables for sensitive configuration.

# \* Provide `.env.example` with placeholders.

# \* Use `.gitignore` to exclude secret files.

# \* Use `.dockerignore` to prevent `.env` from entering Docker build contexts.

# \* Rotate credentials if they are accidentally exposed.

# \* Do not share GitHub authentication tokens or passwords.

# \* Keep dependencies and Docker images updated.

# \* Use separate credentials for development and production environments.

# 

# \## 16. Final Verification

# 

# The project was successfully verified with:

# 

# ```powershell

# git status -sb

# ```

# 

# Result:

# 

# ```text

# \## main

# ```

# 

# The Jenkinsfile was verified using:

# 

# ```powershell

# git ls-files Jenkinsfile

# ```

# 

# Result:

# 

# ```text

# Jenkinsfile

# ```

# 

# The real `.env` file was verified as not tracked.

# 

# The `.env.example` file was verified as tracked.

# 

# Docker containers were successfully started using Docker Compose.

# 

# \## 17. Conclusion

# 

# The Online Quiz MERN Project has been configured with secure environment-variable management and GitHub integration.

# 

# Sensitive credentials are separated from the source code using `.env`, while `.env.example` documents the required configuration without exposing secrets.

# 

# Docker is used to containerize the application, Docker Compose manages the application services, and Jenkins provides a basic CI pipeline.

# 

# The project can therefore be maintained and shared through GitHub without exposing the actual environment secrets.



