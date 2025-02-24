*This page provides an overview of the **Django Rest Framework (DRF) configuration** within **The Wall API**. It covers core settings in `config/settings.py` and provides references to dedicated pages for related configurations.*  
<br>

## Table of Contents  

1. [DRF Core Settings](#1-drf-core-settings)  
2. [Environment-Based Configuration](#2-environment-based-configuration)  
3. [Session Management and Password Validation](#3-session-management-and-password-validation)  
4. [API Schema and Documentation](#4-api-schema-and-documentation)  
5. [Logging](#5-logging)  
6. [Environment Variables](#6-environment-variables)  
<br>

## *1.* DRF Core Settings  

The DRF core settings are defined in [**`settings.py`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/settings.py) under the `REST_FRAMEWORK` dictionary:  

- **Installed Apps:**  
  - `rest_framework`: Core DRF package.  
  - `rest_framework.authtoken`: Enables token-based authentication.  
  - `drf_spectacular`: Generates API documentation and schemas.  
  - `djoser`: Provides user authentication endpoints.  

- **Versioning:**  
  - `DEFAULT_VERSIONING_CLASS`: Uses `URLPathVersioning` to extract the API version from the URL (e.g., `/api/v2/`).  
  - `DEFAULT_VERSION`: Sets the active API version to `"v2"`.  
  - `ALLOWED_VERSIONS`: Limits available API versions to `["v2"]`.  
  <br>

---

## *2.* Environment-Based Configuration  
The project's configuration adjusts to the environment and is dynamically set in `the_wall_api/utils/env_utils.py`.  

- **Project Mode:**  
  - The `PROJECT_MODE` environment variable sets the runtime environment to **dev**, **demo**, **prod_v1**, or **prod_v2**.

- **PostgreSQL Configuration:**  
  - Database settings are organized within the `DATABASES` dictionary.  
  💡 *For details, refer to the [PostgreSQL - Database Configuration](PostgreSQL-Database-Configuration) page.*  

- **Redis Configuration:**  
  - Handles caching, Celery task queuing, and session storage.  
  💡 *For a full breakdown, refer to the [Redis - In-Memory Cache & Celery Message Broker](Redis-In-Memory-Cache-and-Celery-Message-Broker) page.*  

- **Celery Configuration:**  
  - Manages asynchronous task execution.  
  💡 *See the [Celery - Asynchronous Task Processing](Celery-Asynchronous-Task-Processing) page for a comprehensive list of settings.*  

##### [*Return to Top*](#)    

---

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

##### [*Return to Top*](#)    

---

## *4.* API Schema and Documentation  

**DRF Spectacular** generates API documentation and defines OpenAPI schemas.  

- `DEFAULT_SCHEMA_CLASS` is set to `drf_spectacular.openapi.AutoSchema` to enable schema generation.  
- OpenAPI versioning is configured under `SPECTACULAR_SETTINGS`.  

💡 *For details, refer to the [DRF Spectacular](DRF-Spectacular) page.*  

##### [*Return to Top*](#)    

---

## *5.* Logging  

Logging is configured to capture **application errors, caching issues, Celery tasks output, and API interactions**. It includes:  

- **File-based logging** for different components such as caching, Celery, and wall configuration.  
- **Console logging** for immediate debugging feedback.  
- **Test suite logging** to track testing outcomes.  

💡 *For full details, refer to the [Error Logging](Error-Handling#24-error-logging) section of the **Error Handling** page.*  

##### [*Return to Top*](#)    

---

## *6.* Environment Variables  

The application relies on environment variables for configuring **database connections, Redis, Celery, logging, concurrency, and wall configuration settings**.  
These settings are managed in various `.env` files:  

### *Environment Configuration Files*  

- **Common** (`config/env/common/`)  
  - `redis.conf` → Redis memory and persistence settings.  

- **Development** (`config/env/dev/`)  
  - `postgres_dev.env` → PostgreSQL credentials.  
  - `the_wall_api_dev.env` → General application settings.  

- **Production** (`config/env/prod/`)  
  - `postgres_prod.env` → PostgreSQL credentials.  
  - `redis_prod.env` → Redis authentication.  
  - `the_wall_api_prod.env` → General application settings.  
<br>

💡 *For a detailed breakdown, see the [Environment Variables Index](Environment-Variables-Index) page.*  

💡 *Check the \*.example files in the [relevant folders of the repository](https://github.com/Alexandar83/the-wall-api/tree/main/config/envs) for example configuration values.*  

---
**Next**:&emsp;&nbsp; [***API URL Routing***](API-URL-Routing)  
**Back to**: [***Project Folder Structure***](Project-Folder-Structure)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---