*This page provides an overview of the Django Rest Framework (DRF) configuration within **The Wall API**. It covers core settings in `config/settings.py` and provides references to dedicated pages for related configurations.*  
<br>

# Table of Contents  

1. [DRF Core Settings](#1-drf-core-settings)  
2. [Environment-Based Configuration](#2-environment-based-configuration)  
3. [Session Management and Password Validation](#3-session-management-and-password-validation)  
4. [API Schema and Documentation](#4-api-schema-and-documentation)  
5. [Logging](#5-logging)  
6. [Environment Variables](#6-environment-variables)  
<br>

## *1.* DRF Core Settings  

The DRF core settings are defined in `config/settings.py` under the `REST_FRAMEWORK` dictionary:  

- **Installed Apps:**  
  - `rest_framework`: Core DRF package.  
  - `rest_framework.authtoken`: Enables token-based authentication.  
  - `drf_spectacular`: Generates API documentation and schemas.  
  - `djoser`: Provides user authentication endpoints.  

- **Versioning:**  
  - **`DEFAULT_VERSIONING_CLASS`**: Uses `URLPathVersioning` to extract the API version from the URL (e.g., `/api/v2/`).  
  - `DEFAULT_VERSION`: Sets the active API version to `"v2"`.  
  - `ALLOWED_VERSIONS`: Limits available API versions to `["v2"]`.  
<br>


## *2.* Environment-Based Configuration  

The following settings adjust dynamically based on the **project environment**, using `the_wall_api/utils/env_utils.py`:  

- **Project Mode:**  
  - `PROJECT_MODE`: Determines whether the app runs in **dev**, **prod_v1**, or **prod_v2** mode.  

- **PostgreSQL Configuration:**  
  - Used as the primary database for the application.  
  💡 *For details, refer to the [PostgreSQL](PostgreSQL) page.*  

- **Redis Configuration:**  
  - Used for caching, Celery task management, and session storage.  
  💡 *For more information, refer to the [Redis](Redis) page.*  

- **Celery Configuration:**  
  - Handles asynchronous task execution.  
  💡 *For full configuration, refer to the [Celery](Celery) page.*  
<br>

## *3.* Session Management and Password Validation  

These settings enforce password validation rules and optimize session storage efficiency.  

- **Session Engine:**  
  - `SESSION_ENGINE` is set to use Django’s cache-based session storage via `django.contrib.sessions.backends.cache`.  
  - This allows session data to be stored in **Redis**, improving performance by avoiding database writes for session-related data.  

- **Password Validation:**  
  - Defined in `AUTH_PASSWORD_VALIDATORS`, including:  
    - `UserAttributeSimilarityValidator`  
    - `MinimumLengthValidator`  
    - `CommonPasswordValidator`  
    - `NumericPasswordValidator`  
<br>

## *4.* API Schema and Documentation  

API documentation is generated with **DRF Spectacular**, supporting OpenAPI schema generation.  

- The schema is exposed using `DEFAULT_SCHEMA_CLASS` = `drf_spectacular.openapi.AutoSchema`.  
- OpenAPI versioning is configured under `SPECTACULAR_SETTINGS`.  

💡 *For details, refer to the [DRF Spectacular](DRF-Spectacular) page.*  
<br>

## *5.* Logging  

Logging is configured to capture **application errors, Celery tasks, caching issues, and API interactions**. It includes:  

- **File-based logging** for different components such as caching, Celery, and wall configuration.  
- **Console logging** for immediate debugging feedback.  
- **Test suite logging** to track testing outcomes.  

💡 *For full details, refer to the [Logging Details](Logging-Details) page.*  
<br>

## *6.* Environment Variables  

The application relies on environment variables for configuring **database connections, Redis, Celery, logging, concurrency, and wall configuration settings**. These settings are managed in `.env` files and dynamically loaded in `the_wall_api/utils/env_utils.py`.  

### *Environment Configuration Files*  

- **Common Configuration**  
  - `redis.conf` → Redis memory and persistence settings.  

- **Development (`dev`)**  
  - `postgres_dev.env` → PostgreSQL credentials.  
  - `the_wall_api_dev.env` → General application settings.  

- **Production (`prod`)**  
  - `postgres_prod.env` → PostgreSQL credentials.  
  - `redis_prod.env` → Redis authentication.  
  - `the_wall_api_prod.env` → General application settings.  

💡 *For a detailed breakdown, see the [Environment Variables Index](Environment-Variables-Index) page.*  

---
[*Next: System Architecture →*](System-Architecture)  

[*Return to Top*](#)  
[*DRF Index*](Django-Rest-Framework)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---