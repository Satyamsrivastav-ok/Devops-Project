# DevOps Project

A complete DevOps workflow with Node.js, Docker, and GitHub Actions CI/CD pipeline.

## 📋 Prerequisites

- Node.js 18+
- Docker
- Git
- GitHub account

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Run Locally
```bash
npm start
```

Server runs on `http://localhost:3000`

Health check: `http://localhost:3000/health`

### 3. Build Docker Image
```bash
docker build -t devops-app .
```

### 4. Run Docker Container
```bash
docker run -d -p 3000:3000 devops-app
```

## 📦 Project Structure

```
devops-project/
├── index.js              # Main application
├── package.json          # Dependencies
├── Dockerfile            # Docker configuration
├── .gitignore            # Git ignore rules
├── .github/
│   └── workflows/
│       └── ci-cd.yml     # GitHub Actions pipeline
└── README.md             # This file
```

## 🔄 CI/CD Workflow

- Triggers on: `push` to `main` or `develop`, `pull_request` to `main`
- Stages:
  1. **Build**: Install dependencies, build Docker image
  2. **Test**: Run health check
  3. **Deploy**: Deploy to production (on main branch)

## 📝 API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check status

## 🐳 Docker

Build and run with Docker:
```bash
docker build -t devops-app .
docker run -d -p 3000:3000 devops-app
```

## 📤 Deploy to GitHub

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/your-username/devops-project.git
git push -u origin main
```

## 📌 Version
1.0.0
