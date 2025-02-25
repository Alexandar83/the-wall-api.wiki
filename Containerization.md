***The Wall API** is containerized using **Docker** to ensure scalability, portability, and ease of deployment across different environments.*  
<br>

### *1.* Overview

Docker is used in the application to create a ***consistent, isolated environment*** across different operating systems.

- **Windows**: The setup runs on ***Docker Desktop***, providing a user-friendly way to manage containers.  
- **Linux**: Uses ***Docker Engine*** and ***Docker Compose*** for container and service orchestration.

✔ *Containers streamline development by eliminating dependency conflicts, simplifying deployment, and ensuring that services such as<br>PostgreSQL, Redis, Celery, and Django run seamlessly together.*  
<br>

##

### *2.* Folder Structure

Docker-related files are located in **`config/docker`** and **`config/scripts/docker`**.  
<br>

| Module                                                                                                                                                                                                                 | Description                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [`config/`](https://github.com/Alexandar83/the-wall-api/tree/main/config)                                                                                                                                              |                                                                                                  |
| &emsp;&emsp;├── [`docker/`](https://github.com/Alexandar83/the-wall-api/tree/main/config/docker)                                                                                                                       | Contains deployment files.                                                                       |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`Dockerfile.demo`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/Dockerfile.demo)                                                                            | Dockerfile for the demo environment setup.                                                       |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`Dockerfile.dev`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/Dockerfile.dev)                                                                              | Dockerfile for the development environment.                                                      |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`Dockerfile.prod`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/Dockerfile.prod)                                                                            | Dockerfile for the production environments *(prod_v1,2)*.                                        |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`docker-compose-demo.yml`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/docker-compose-demo.yml)                                                            | Docker Compose file for the demo environment.                                                    |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`docker-compose-dev.yml`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/docker-compose-dev.yml)                                                              | Docker Compose file for the development setup.                                                   |
| &emsp;&emsp;│&emsp;&emsp;&emsp;├── [`docker-compose-prod-v1.yml`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/docker-compose-prod-v1.yml)                                                      | Production Compose file for prod_v1 deployment.                                                  |
| &emsp;&emsp;│&emsp;&emsp;&emsp;└── [`docker-compose-prod-v2.yml`](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/docker-compose-prod-v2.yml)                                                      | Production Compose file for prod_v2 deployment.                                                  |
| &emsp;&emsp;└── [`scripts/`](https://github.com/Alexandar83/the-wall-api/tree/main/config/scripts)                                                                                                                     |                                                                                                  |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;└── [`docker/`](https://github.com/Alexandar83/the-wall-api/tree/main/config/scripts/docker)                                                                                       | Contains Docker-related scripts.                                                                 |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── [`docker-compose-dev+migrations.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/docker-compose-dev+migrations.sh)     | Initializes and starts the development environment,<br>ensuring database migrations are applied. |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├──&nbsp;[`start_celery_computation_worker.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/start_celery_computation_worker.sh) | Starts the Celery Worker 1.                                                                      |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;├── [`wait_for_celery_worker.py`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/wait_for_celery_worker.py)                   | Waits for all Celery workers to be ready.                                                        |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;└── [`wait_for_postgres.py`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/wait_for_postgres.py)                             | Ensures PostgreSQL is available before startup.                                                  |
<br>

- **Dockerfiles** define the containerized environments for *development (**`dev`**), production (**`prod_v1`** and **`prod_v2`**), and **`demo`***.
- **Docker Compose files** orchestrate services such as *PostgreSQL, Redis, Celery, and the API backend*.
- **Docker-related scripts** in `scripts/docker/` handle tasks such as *service initialization, dependency checks, worker management, and database migrations*.  
<br>

✔ *This structure ensures modularity and maintainability by keeping Docker-related configurations and scripts organized within the broader application structure.*  

##

### *3.* Docker Environments
The following pages provide structured guidance for setting up the application in the supported Docker environments, detailing their respective **Dockerfile** and **Docker Compose** configurations.  

1. [Docker - Local Development](Docker-Local-Development)  
2. [Docker - Production v1 and Demo](Docker-Production-v1-and-Demo)  
3. [Docker - Production v2](Docker-Production-v2)  
<br>

---
**Next**:&emsp;&nbsp; [***Docker - Local Development***](Docker-Local-Development)  
**Back to**: [***Test Suite***](Test-Suite)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---