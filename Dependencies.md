***The Wall API** relies on a carefully chosen **set of dependencies** to ensure robust functionality, scalability, and performance. Below is a quick-reference table, followed by detailed descriptions of key dependencies.*  
<br>

## Quick Reference Table

| Dependency                                    | Description                                                    | Version *(Docker image version)* |
| :-------------------------------------------- | :------------------------------------------------------------- | :------------------------------: |
| [**Python**](https://www.python.org/)         | Main programming language                                      |               3.11               |
| [**Django**](https://www.djangoproject.com/)  | Web framework                                                  |              5.1.2               |
| [**Django Rest Framework**](https://www.django-rest-framework.org/) | API framework                            |              3.15.2              |
| [**Djoser**](https://djoser.readthedocs.io/)  | User authentication                                            |              2.3.1               |
| [**DRF Spectacular**](https://drf-spectacular.readthedocs.io/) | API schema & docs generation                  |              0.27.2              |
| [**PostgreSQL**](https://www.postgresql.org/)<br>*psycopg2*    | Database engine                               |    *(Docker: 15.3)*<br>2.9.10    |
| [**Redis**](https://redis.io/)                | In-memory cache & Celery broker                                |     5.2.0 *(Docker: 7.4.1)*      |
| [**Celery**](https://docs.celeryproject.org/) | Asynchronous task processing, with support for task scheduling |              5.4.0               |
| [**Poetry**](https://python-poetry.org/)      | Dependency management and virtualization                       |              2.0.1               |
| [**Docker**](https://www.docker.com/)<br>*Engine*<br>*Compose* | Containerization tools                        |    4.37.1<br>27.4.1<br>2.32.1    |  
<br>

## Key Dependency Categories

### *1.* Programming Language
- **Python**: The core programming language used for building the API and simulations. (Version: `3.11`)

### *2.* Frameworks and Libraries
- **Django**: Web framework for the API’s structure and core functionality. (Version: `5.1.2`)
- **Django Rest Framework**: RESTful API integration with Django. (Version: `3.15.2`)
- **Djoser**: Simplifies user management and authentication with DRF. (Version: `2.3.1`)
- **DRF Spectacular**: Generates API documentation and schemas. (Version: `0.27.2`)

### *3.* Database and Caching
- **PostgreSQL**: Relational database engine for storing project data, accessed via  
Django ORM for streamlined interactions. (Version: `15.3` for Docker, `2.9.10` for psycopg2)
- **Redis**: In-memory cache and message broker for Celery task queuing. (Version: `7.4.1` for Docker, `5.2.0` for Python library)

### *4.* Task Management
- **Celery**:  Handles asynchronous task processing and supports task scheduling for automating routine jobs,<br>such as data archiving and cleanup. (Version: `5.4.0`)

### *5.* Dependency Management
- **Poetry**: Manages Python dependencies, virtual environments, and package builds, ensuring consistency<br>across development and deployment. (Version: `2.0.1`)

### *6.* Containerization Tools

- **Docker Desktop**:  
  Provides a complete containerization environment for Windows, including Docker Engine and Docker Compose,<br>to simplify development workflows. (Version: `4.37.1`)

- **Docker + Docker Compose**:  
  Used on Linux for managing containerized services and orchestrating multi-container setups with Compose files.<br>(Docker Engine: `27.4.1`, Compose: `2.32.1`)

---
**Next**:&emsp;&nbsp; [***Quick Start***](Quick-Start)  
**Back to**: [***Features***](Features)  

[*Return to Top*](#)  
[*Home Page*](Home)  

---