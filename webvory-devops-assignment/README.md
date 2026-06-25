# Webvory DevOps Assignment

## Project Overview

This project demonstrates deployment of a FastAPI application using Docker Compose with:

* FastAPI
* PostgreSQL
* Redis
* NGINX Reverse Proxy

## Services

### FastAPI

Application endpoint:
http://localhost

Health endpoint:
http://localhost/health

### PostgreSQL

Database container running on port 5432

### Redis

Cache container running on port 6379

### NGINX

Acts as reverse proxy for FastAPI

## Run Application

docker compose up -d

## Health Check

http://localhost/health

Expected Response:

{
"status": "healthy"
}

## Security Measures

* Environment variables stored in .env
* Reverse proxy using NGINX
* Docker container isolation
* Restart policy enabled

## SSL Strategy

For production deployment:

* Purchase domain
* Configure DNS
* Install Certbot
* Generate Let's Encrypt certificate
* Configure HTTPS in NGINX

## Logging Strategy

* Docker logs
* NGINX access logs
* FastAPI stdout logs

## Backup Strategy

PostgreSQL backups using pg_dump

Redis backups using RDB snapshots

## CI/CD

GitHub Actions builds Docker image automatically on push.
