# Dependencies

The **Wall API** relies on a carefully chosen set of dependencies to ensure robust functionality, scalability, and performance. Below is a quick-reference table, followed by detailed descriptions of key dependencies.  
<br>

## Quick Reference Table

| Dependency                          | Description                                                    | Version *(Docker image version)* |
| :---------------------------------- | :------------------------------------------------------------- | :------------------------------: |
| **Python**                          | Main programming language                                      |               3.11               |
| **Django**                          | Web framework                                                  |              5.1.2               |
| **Django Rest Framework**           | API framework                                                  |              3.15.2              |
| **Djoser**                          | User authentication                                            |              2.3.1               |
| **DRF Spectacular**                 | API schema & docs generation                                   |              0.27.2              |
| **PostgreSQL**<br>*psycopg2*        | Database engine                                                |    *(Docker: 15.3)*<br>2.9.10    |
| **Redis**                           | In-memory cache & Celery broker                                |     5.2.0 *(Docker: 7.4.1)*      |
| **Celery**                          | Asynchronous task processing, with support for task scheduling |              5.4.0               |
| **Poetry**                          | Dependency management and virtualization                       |              2.0.1               |
| **Docker**<br>*Engine*<br>*Compose* | Containerization tools                                         |    4.37.1<br>27.4.1<br>2.32.1    |  
<br>

## Key Dependency Categories

### Programming Language
- **Python**: The core programming language used for building the API and simulations. (Version: `3.11`)

### Frameworks and Libraries
- **Django**: Web framework for the API’s structure and core functionality. (Version: `5.1.2`)
- **Django Rest Framework**: RESTful API integration with Django. (Version: `3.15.2`)
- **Djoser**: Simplifies user management and authentication with DRF. (Version: `2.3.1`)
- **DRF Spectacular**: Generates API documentation and schemas. (Version: `0.27.2`)

### Database and Caching
- **PostgreSQL**: Relational database engine for storing project data. (Version: `15.3` for Docker, `2.9.10` for psycopg2)
- **Redis**: In-memory cache and message broker for task queuing. (Version: `7.4.1` for Docker, `5.2.0` for library)

### Task Management
- **Celery**:  Handles asynchronous task processing and supports task scheduling for automating routine jobs,<br>such as data archiving and cleanup. (Version: `5.4.0`)

### Dependency Management
- **Poetry**: Manages Python dependencies, virtual environments, and package builds, ensuring consistency<br>across development and deployment. (Version: 2.0.1)

### Containerization Tools

- **Docker Desktop**:  
  Provides a complete containerization environment for Windows, including Docker Engine and Docker Compose, to simplify development workflows. (Version: `4.37.1`)

- **Docker + Docker Compose**:  
  Used on Linux for managing containerized services and orchestrating multi-container setups with Compose files. (Docker Engine: `27.4.1`, Compose: `2.32.1`)
<br>

## Notes
- For installation instructions, refer to the [**Installation Guide**](Installation-Guide).
- Detailed documentation for dependencies can be found on their respective websites:
  - [Django Documentation](https://docs.djangoproject.com/en/5.1/)
  - [Redis Documentation](https://redis.io/docs/)
