# ft_transcendence

> This project has been created as part of the 42 curriculum by **ameechan, nryser, nadahman, mbendidi, and jdecarro**.

## Description

This project is a web application developed as the final project of the 42 curriculum. 
The goal is to create a multiplayer web application where users can interact and play games online. 

Our project is based on a modern web architecture using a frontend, backend, and database.

## Technical Stack

* **Frontend:** React, Vite, React Router, Tailwind CSS
* **Backend:** NestJS
* **Infrastructure:** NGINX (reverse proxy), Docker / Docker Compose
* **Database:** PostgreSQL

## Instructions

### Requirements

You must have the following installed:
* Docker
* Docker Compose

Check installation:
```bash
docker --version  
docker compose version
```

## Run the project

### Basic Utility Commands

| Alias | Description |
| :--- | :--- |
| `make up` | Builds and starts all containers |
| `make build` | Builds all containers (does NOT start them) |
| `make down` | Stops all containers |
| `make no-cache` | Rebuilds all images with `--no-cache` |
| `make ps` | Displays all running containers |
| `make ls` | Shows list of containers |
| `make logs` | Shows logs for all containers |
| `make clean` | Removes dangling images, stopped containers, unused networks and build cache |
| `make nuke` | Full wipe — stops stack, removes volumes and images |

### Container Specific Commands

| Alias | Description |
| :--- | :--- |
| `make logs-proxy` | Shows logs for NGINX service container |
| `make logs-front` | Shows logs for FRONTEND service container |
| `make logs-back` | Shows logs for BACKEND service container |