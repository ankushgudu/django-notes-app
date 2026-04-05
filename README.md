# Simple Notes App for TWS Community
This is a simple notes app built with React and Django.

## Requirements
1. Python 3.9
2. Node.js
3. React

## Installation
1. Clone the repository
```
git clone https://github.com/LondheShubham153/django-notes-app.git
```

2. Build the app
```
docker build -t notes-app .
```

3. Run the app
```
docker run -d -p 8000:8000 notes-app:latest
```

## Nginx

Install Nginx reverse proxy to make this application available

`sudo apt-get update`
`sudo apt install nginx`


# Architecture Flow:
# Browser → Nginx → Django (Gunicorn) → MySQL
#
# Startup Order (controlled via depends_on + healthcheck):
# 1. db starts and becomes healthy
# 2. django_app starts (after db is ready)
# 3. nginx starts (after django is ready)
#
# Key Concepts:
# - "depends_on + condition: service_healthy" ensures proper startup order
# - Services communicate using Docker network DNS (service names, not localhost)
# - Nginx acts as reverse proxy (single public entry point)
# - MySQL data is persisted using volumes
