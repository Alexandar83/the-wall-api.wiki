*This page outlines the project **folder structure**, detailing core application code, configurations, utilities, and scripts with concise descriptions.*  
<br>

## Table of Contents

1. [Project Root](#1-project-root)
2. [Application Code](#2-application-code)
3. [Configuration](#3-configuration)  
<br>

---

### *1.* Project Root
|                    |                                                                                        |
| ------------------ | -------------------------------------------------------------------------------------- |
| `.dockerignore`    | Specifies files and directories to be ignored by Docker.                               |
| `.gitattributes`   | Defines attributes for Git handling.                                                   |
| `.gitignore`       | Specifies files and directories to be ignored by Git.                                  |
| `manage.py`        | Django management script for running server and commands.                              |
| `poetry.lock`      | Poetry dependency lock file.                                                           |
| `pyproject.toml`   | Poetry configuration file for dependencies and project setup.                          |
| `README.md`        | A brief project overview with key features and linksto the full<br>Wiki documentation. |
| `requirements.txt` | List of Python dependencies.                                                           |
<br>

---

### *2.* Application Code
|                                                      |                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| ***the_wall_api/***                                  | **Main application logic for the `The Wall API` project.**                      |
| &emsp;├── *tests/*                                   | Django test suite.                                                              |
| &emsp;&emsp;&emsp;&emsp;└── *test_views/*            | Test cases related to API views.                                                |
| &emsp;├── *utils/*                                   | Contains shared utilities and architectural components.                         |
| &emsp;&emsp;&emsp;&emsp;├── *concurrency_utils/*     | Tools for handling concurrency in simulations.                                  |
| &emsp;&emsp;&emsp;&emsp;├── *message_themes/*        | Predefined message templates for logs, responses,<br>and OpenAPI documentation. |
| &emsp;&emsp;&emsp;&emsp;└── *open_api_schema_utils/* | Utilities for handling OpenAPI schema generation.                               |
<br>

<details>
<summary><i>Expand for a more detailed file list</i></summary>  
<br><br>

***the_wall_api/***

|                        |                                                                                                             |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| `admin.py`             | Django admin panel configuration for the API.                                                               |
| `apps.py`              | Django application configuration file.                                                                      |
| `models.py`            | Defines database models used in the API.                                                                    |
| `serializers.py`       | Serializers for converting data between formats.                                                            |
| `tasks.py`             | Celery task definitions for asynchronous processing.                                                        |
| `urls.py`              | API-specific router, defining endpoints for file uploads,<br>and cost and usage tracking.                   |
| `views.py`             | Manages API views for profiles and wall configuration,<br>handling authentication and request validation.   |
| `wall_construction.py` | Simulates wall construction, tracking material usage and costs<br>with sequential and concurrent execution. |

<br>

<details>
<summary><i>the_wall_api/<b>tests/<b></i></summary>
<br>

|                                   |                                                                                        |
| --------------------------------- | -------------------------------------------------------------------------------------- |
| `batch_tests_runner.py`           | Runs test batches and aggregates results.                                              |
| `test_caching.py`                 | Tests for caching mechanisms.                                                          |
| `test_celery_concurrent_tasks.py` | Tests for Celery concurrent task execution.                                            |
| `test_celery_sequential_tasks.py` | Tests for Celery sequential task execution.                                            |
| `test_djoser_integration.py`      | Tests authentication and user management via Djoser.                                   |
| `test_locks.py`                   | Tests for PostgreSQL advisory locks and Redis-based locking mechanisms.                |
| `test_models.py`                  | Tests for Django models.                                                               |
| `test_requests_flow.py`           | Validation of the API requests lifecycle and processing logic.                         |
| `test_serializers.py`             | Validation of data serialization and deserialization logic.                            |
| `test_throttling.py`              | Validation of API rate limiting and request throttling.                                |
| `test_urls.py`                    | Validates API URL routing and access control<br>for admin and documentation endpoints. |
| `test_utils.py`                   | Provides utility functions and base classes to support the test suite.                 |
| `test_wallconstruction.py`        | Tests for wall construction logic and validation constraints.                          |

</details>
<br>

<details>
<summary><i>the_wall_api/tests/<b>test_views/<b></i></summary>
<br>

|                                            |                                                                  |
| ------------------------------------------ | ---------------------------------------------------------------- |
| `test_views/base_test_views.py`            | Common setup and utilities for API view tests.                   |
| `test_views/test_profiles_views.py`        | Tests for the **`profiles`** API endpoints.                      |
| `test_views/test_wallconfig_file_views.py` | Tests for the wall configuration files management API endpoints. |

</details>
<br>

<details>
<summary><i>the_wall_api/<b>utils/</b></i></summary>
<br>

|                            |                                                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `api_utils.py`             | Centralization of API endpoint paths, ensuring<br>consistent routing and accessibility across the project. |
| `celery_task_utils.py`     | Celery-specific logic for task processing.                                                                 |
| `custom_json_formatter.py` | Customizes JsonFormatter to rename output field names,<br>and ensure a desired field order.                |
| `env_utils.py`             | Configures environment-based connection settings for<br>Redis, PostgreSQL, and Celery.                     |
| `error_utils.py`           | Formats exception messages for responses and error logging.                                                |
| `proxy_wall_creation.py`   | Standalone wall construction simulation module.                                                            |
| `storage_utils.py`         | DB storage management, Redis cache handling,<br>and processing of uploaded wall configuration files.       |
| `wall_config_utils.py`     | Wall configuration files validation and hash generation for<br>unique wall configuration identification.   |

</details>
<br>

<details>
<summary><i>the_wall_api/utils/<b>concurrency_utils/</b></i></summary>
<br>

|                             |                                                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `base_concurrency_utils.py` | Base class for concurrent wall construction,<br>defining shared logic for threading and multiprocessing.                       |
| `multiprocessing_utils.py`  | Implements a multiprocessing-based wall construction simulation<br>with inter-process communication and event synchronization. |
| `threading_utils.py`        | Provides a threading-based implementation of wall construction,<br>supporting both event and condition synchronization.        |

</details>
<br>

<details>
<summary><i>the_wall_api/utils/<b>message_themes/</b></i></summary>
<br>

|              |                                                           |
| ------------ | --------------------------------------------------------- |
| `base.py`    | Base class for message themes.                            |
| `errors.py`  | Standardized error message templates.                     |
| `info.py`    | Informational message templates.                          |
| `success.py` | Success response message templates.                       |
| `openapi.py` | Message templates specifically for OpenAPI documentation. |

</details>
<br>

<details>
<summary><i>the_wall_api/utils/<b>open_api_schema_utils/</b></i></summary>
<br>

|                             |                                                                                                            |
| --------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `auth_schema_extensions.py` | Custom OpenAPI authentication extension for DRF Spectacular,<br>modifying the token authentication schema. |
| `djoser_utils.py`           | Extends Djoser views to properly generate OpenAPI schema documentation.                                    |
| `open_api_examples.py`      | Defines reusable OpenAPI examples for schema documentation.                                                |
| `open_api_parameters.py`    | Externalizes OpenAPI query parameters for schema extension.                                                |
| `open_api_responses.py`     | Defines reusable OpenAPI response schemas and examples<br>for standard API errors and success cases.       |
| `open_api_schemas.py`       | Provides OpenAPI schema for the wall configuration<br>file upload interface in Swagger-UI.                 |
| `request_serializers.py`    | Defines request serializers for OpenAPI documentation.                                                     |
| `response_serializers.py`   | Defines response serializers for OpenAPI documentation.                                                    |

</details>
</details><!--/2.1-->
<br>

---

### *3.* Configuration
|                                       |                                                                                                                             |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| ***config/***                         | **Contains configuration files for Docker, environments,<br>scripts, and application settings.**                            |
| &emsp;├── *docker/*                   | Docker-related files for creating containerized environments.                                                               |
| &emsp;├── *envs/*                     | Environment-specific configuration files.                                                                                   |
| &emsp;&emsp;&emsp;&emsp;├── *common/* | Common environment configurations.                                                                                          |
| &emsp;&emsp;&emsp;&emsp;├── *dev/*    | Development environment configuration files.                                                                                |
| &emsp;&emsp;&emsp;&emsp;└── *prod/*   | Production environment configuration files.                                                                                 |
| &emsp;├── *scripts/*                  | Various utility and startup scripts.                                                                                        |
| &emsp;&emsp;&emsp;&emsp;├── *common/* | Common scripts shared across environments and platforms.                                                                    |
| &emsp;&emsp;&emsp;&emsp;├── *docker/* | Docker-specific scripts.                                                                                                    |
| &emsp;&emsp;&emsp;&emsp;└── *linux/*  | Linux-specific scripts.                                                                                                     |
| &emsp;└── *secrets/*                  | Stores files used for Docker Swarm secrets management<br>*(e.g., PostgreSQL and Redis credentials, and Django SECRET_KEY).* |
<br>


<details>
<summary><i>Expand for a more detailed file list</i></summary>  
<br><br>

***config/***

|               |                                                                                                             |
| ------------- | ----------------------------------------------------------------------------------------------------------- |
| `asgi.py`     | ASGI entry point for serving Django applications asynchronously.                                            |
| `celery.py`   | Configures Celery with Django settings, manages task discovery,<br>and schedules periodic tasks.            |
| `settings.py` | Centralized configuration for Django, including DB, caching, API,<br>task processing, logging and  settings |
| `urls.py`     | Main project router managing authentication, API documentation,<br>and linking to `the_wall_api/urls.py`.   |
| `wsgi.py`     | WSGI entry point for serving Django applications synchronously.                                             |

<br>

<details>
<summary><i>config/<b>docker/</b></i></summary>
<br>

|                                                                                                                        |                                                                      |
| ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `Dockerfile.demo`<br>`Dockerfile.dev`<br>`Dockerfile.prod`                                                             | Define environment-specific container configurations.                |
| `docker-compose-demo.yml`<br>`docker-compose-dev.yml`<br>`docker-compose-prod-v1.yml`<br> `docker-compose-prod-v2.yml` | Multi-container setups orchestration for the different environments. |

</details>
<br>

<details>
<summary><i>config/<b>envs/</b></i></summary>

<br>

|                              |                                                              |
| ---------------------------- | ------------------------------------------------------------ |
| **Common (`common/`)**       |                                                              |
| `redis.conf`                 | Base Redis configuration shared across all environments.     |
| **Development (`dev/`)**     |                                                              |
| `postgres_dev.env`           | PostgreSQL credentials for the development environment.      |
| `the_wall_api_dev.env`       | Environment variables for **`The Wall API`** in development. |
| **Production (`prod/`)**     |                                                              |
| `django_secret_key_prod.env` | Django secret key for the prod v1 environment.               |
| `postgres_prod.env`          | PostgreSQL credentials for the prod v1 environment.          |
| `redis_prod.env`             | Redis credentials for the prod v1 environment.               |
| `the_wall_api_prod.env`      | Environment variables for **`The Wall API`** in production.  |

</details>
<br>

<details>
<summary><i>config/<b>scripts/</b></i></summary>
<br>

|                                      |                                                                                               |
| ------------------------------------ | --------------------------------------------------------------------------------------------- |
| **Common (`common/`)**               |                                                                                               |
| `poetry_shell.sh`                    | Cross-platform script to activate Poetry's virtual environment.                               |
| **Docker (`docker/`)**               |                                                                                               |
| `docker-compose-dev+migrations.sh`   | Starts Docker services and applies database migrations.                                       |
| `start_celery_computation_worker.sh` | Launches a Celery worker with dynamic concurrency settings.                                   |
| `wait_for_celery_worker.py`          | Ensures Celery workers are ready before starting Celery Beat.                                 |
| `wait_for_postgres.py`               | Waits for PostgreSQL to be available before dependent services.                               |
| **Linux (`linux/`)**                 |                                                                                               |
| `common_utils.sh`                    | Utility functions for environment variables and system tasks.                                 |
| `linux_install_prerequisites.sh`     | Installs required dependencies for development.                                               |
| `refresh_allowed_hosts_wsl2.sh`      | Updates **`ALLOWED_HOSTS`** with the current **`WSL2 IP`**<br>and outputs it to the terminal. |

</details>
<br>

<details>
<summary><i>config/<b>secrets/</b></i></summary>
<br>

| *Used in prod v2 environment* |                                                 |
| ----------------------------- | ----------------------------------------------- |
| `django_secret_key.txt`       | Django secret key Docker Swarm secret.          |
| `postgres_db.txt`             | DB name Docker Swarm secret for PostgreSQL.     |
| `postgres_password.txt`       | DB password Docker Swarm secret for PostgreSQL. |
| `postgres_user.txt`           | DB user Docker Swarm  secret for PostgreSQL.    |
| `redis_password.txt`          | Redis password Docker Swarm secret.             |

</details>
</details><!--/3.1-->
<br>

---
**Next**:&emsp;&nbsp; [***DRF Configuration***](DRF-Configuration)  
**Back to**: [***System Overview***](System-Overview)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---