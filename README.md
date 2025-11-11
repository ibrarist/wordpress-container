# WordPress Container for CI/CD Deployment

This repository contains a Dockerized WordPress setup for deployment via Docker Swarm.

## Services
- WordPress (latest)
- MySQL 5.7

## Usage
To deploy via Docker Swarm:
```bash
docker stack deploy -c docker-compose.yml wordpress_stack
