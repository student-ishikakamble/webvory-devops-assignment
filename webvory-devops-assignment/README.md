Webvory DevOps Assignment (Production Ready)
👩‍💻 Candidate

Ishika Kamble

🚀 Project Overview

This project demonstrates a production-style DevOps setup using:

FastAPI backend
Docker containerization
Docker Compose multi-service architecture
PostgreSQL database
Redis cache
NGINX reverse proxy
GitHub Actions CI pipeline
🏗 Architecture
User → NGINX → FastAPI → PostgreSQL / Redis
⚙️ Tech Stack
FastAPI (Python)
Docker & Docker Compose
PostgreSQL
Redis
NGINX
GitHub Actions (CI/CD)
🚀 How to Run Locally
docker-compose up --build
🌐 Services
Service	URL
Application	http://localhost
FastAPI	http://localhost:8000
Health Check	http://localhost:8000/health
🩺 Health Check Response
{
  "status": "healthy",
  "service": "fastapi"
}
🐳 Docker Services
FastAPI App
PostgreSQL Database
Redis Cache
NGINX Reverse Proxy
🔄 CI/CD Pipeline

GitHub Actions automatically:

Builds Docker image
Runs container test

Triggered on every push to main branch.

🛡 Production Considerations
✔ Restart Policy

Containers should use:

restart: always
✔ Logging Strategy
Container logs via Docker logs
Centralized logging can be added using ELK stack (future upgrade)
✔ Backup Strategy
PostgreSQL data should be backed up using volume snapshots or cron jobs
🔐 Security Notes
Environment variables stored in .env
NGINX used as reverse proxy
Services isolated using Docker network
📊 Future Improvements
Add HTTPS using Let's Encrypt
Deploy on AWS / VPS
Add monitoring (Prometheus + Grafana)
Zero downtime deployment
👨‍💻 Author

Ishika Kamble