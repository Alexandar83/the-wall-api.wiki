*This page provides an overview of the **DRF Spectacular** integration in **The Wall API**.*  
<br>

## Table of Contents

1. [Overview](#1-overview)  
2. [DRF Spectacular Configuration](#2-drf-spectacular-configuration)  
  2.1 [Basic Configuration](#21-basic-configuration)  
  2.2 [Customizing the OpenAPI Schema](#22-customizing-the-openapi-schema)
3. [Folder Structure](#3-folder-structure)  
4. [OpenAPI Documentation](#4-openapi-documentation)  
  4.1 [Implementation Specifics](#41-implementation-specifics)  
  4.2 [References](#42-references)   
<br>

## *1.* Overview

***DRF Spectacular*** is a powerful Python library for generating ***OpenAPI 3*** schemas in Django REST Framework applications.  

It is utilized in *The Wall API* to:
- Enable automatic API documentation, which can be explored using ***Swagger-UI*** and ***ReDoc***.
- Reduce the need for manual documentation.
- Organize endpoints into categories.
- Provide dynamic OpenAPI schema customization.

<br>

---

## *2.* DRF Spectacular Configuration

DRF Spectacular is integrated into the project via Django's [`settings.py`](https://github.com/Alexandar83/the-wall-api/blob/main/config/settings.py).  
<br>

### *2.1* Basic Configuration
- To enable the automatic OpenAPI documentation features, the following settings must be added:

  ```python
  INSTALLED_APPS = [
      'drf_spectacular',
  ]

  REST_FRAMEWORK = {
      'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
  }
  ```

  ✔ *This ensures that DRF Spectacular replaces DRF’s default schema generator with **AutoSchema**, allowing dynamic OpenAPI documentation generation.*  

##### [*Return to Top*](#)  

##

### *2.2* Customizing the OpenAPI Schema

- The `SPECTACULAR_SETTINGS` dictionary in `settings.py` provides flexible customization.

  <details>
  <summary><i>Toggle settings</i></summary>

  ```python
  SPECTACULAR_SETTINGS = {
      'TITLE': 'The Wall API',
      'DESCRIPTION': 'Wall construction tracker.',
      'SERVE_INCLUDE_SCHEMA': False,
      'OAS_VERSION': '3.1.0',
      'TAGS': [
          {
              'name': openapi_messages.USER_MANAGEMENT_TAG,
              'description': openapi_messages.USER_MANAGEMENT_TAG_DESCRIPTION
          },
          {
              'name': openapi_messages.FILE_MANAGEMENT_TAG,
              'description': openapi_messages.FILE_MANAGEMENT_TAG_DESCRIPTION
          },
          {
              'name': openapi_messages.COST_AND_DAILY_ICE_AMOUNTS_TAG,
              'description': openapi_messages.COST_AND_DAILY_ICE_AMOUNTS_TAG_DESCRIPTION
          },
      ]
  }
  ```
  <br>

  </details>
  
- Key Configuration Options:

  | Setting                | Description                                                         |
  | ---------------------- | ------------------------------------------------------------------- |
  | `TITLE`                | The API's title, displayed in Swagger-UI and ReDoc.                 |
  | `DESCRIPTION`          | A short description of the API’s purpose.                           |
  | `SERVE_INCLUDE_SCHEMA` | Controls whether the schema itself is included in the API response. |
  | `OAS_VERSION`          | Specifies the OpenAPI version.                                      |
  | `TAGS`                 | Organizes endpoints.                                                |

  ✔ *By defining **tags**, endpoints in Swagger-UI and ReDoc are grouped into logical categories, improving navigation and usability.*  

##### [*Return to Top*](#)  

---

## *3.* Folder structure

The DRF Spectacular-related files are located in `the_wall_api/utils/open_api_schema_utils`. The folder contains helper modules that extend the *OpenAPI schema* generation by adding custom documentation, parameters, and response structures.  
Additionally, `message_themes/openapi.py` stores predefined OpenAPI messages for consistency.


#### Key Files and Their Purpose:

| **File / Folder**                                                                                                                                                                                            | **Description**                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| `the_wall_api/utils/`                                                                                                                                                                                        |                                                                       |
| &emsp;&emsp; ├── `message_themes/`                                                                                                                                                                           |                                                                       |
| &emsp;&emsp;&emsp;&emsp; │ &emsp;&emsp;&emsp;└── [`openapi.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/message_themes/openapi.py)                                          | Predefined OpenAPI messages for documentation consistency.            |
| &emsp;&emsp;&emsp;&emsp; └── [`open_api_schema_utils/`](https://github.com/Alexandar83/the-wall-api/tree/main/the_wall_api/utils/open_api_schema_utils)                                                      | OpenAPI schema-related utilities.                                     |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`auth_schema_extensions.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/auth_schema_extensions.py) | Modifies TokenAuthentication schema with token usage details.         |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`djoser_utils.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/djoser_utils.py)                     | Extends Djoser authentication views with OpenAPI schema documentation |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`open_api_examples.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/open_api_examples.py)           | Stores example request/response bodies.                               |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`open_api_parameters.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/open_api_parameters.py)       | Defines reusable query and path parameters.                           |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`open_api_responses.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/open_api_responses.py)         | Standardized API responses for schema definitions.                    |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`open_api_schemas.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/open_api_schemas.py)             | Defines a custom OpenAPI schema to enable file uploads in Swagger-UI. |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; ├── [`request_serializers.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/request_serializers.py)       | Serializers used for documenting request bodies.                      |
| &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; └── [`response_serializers.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/response_serializers.py)     | Serializers defining response formats.                                |

✔ *This structured approach ensures that the OpenAPI documentation is well-organized, customizable, and easily extendable as the API evolves.*

##### [*Return to Top*](#)  

---

## *4.* OpenAPI Documentation

*DRF Spectacular* ensures a structured and detailed API representation in *Swagger-UI* and *ReDoc*. All views are documented using `@extend_schema` from `drf_spectacular.utils`, providing clear descriptions, request/response examples, and well-defined parameters.  
Custom schema extensions improve authentication workflows and support file uploads within the API documentation.  
<br>

### *4.1* Implementation Specifics

- ***Extended Djoser views*** - The authentication endpoints are subclassed to integrate `@extend_schema`, enriching the OpenAPI documentation with detailed request/response examples and custom descriptions.

- ***`extend_schema` annotations*** - All *file management* and *cost & ice tracking* views are also explicitly documented using `@extend_schema`.

- ***Tag-Based Organization*** - API endpoints are categorized into *User Management*, *File Management*, and *Cost & Ice Tracking*.

- ***Authentication schema customization*** - The [`auth_schema_extensions.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/auth_schema_extensions.py) module overrides the TokenAuthentication security definition, providing additional details on how authentication tokens should be used in API requests.

- ***File upload schema definition*** – The [`open_api_schemas.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/open_api_schema_utils/open_api_schemas.py) module is required for file uploads to appear in Swagger-UI. Without it, file input fields are *not displayed in the documentation.*  
  - Defines the `multipart/form-data` schema, allowing Swagger-UI to properly render a file upload option.  

  ✔ *This schema ensures correct file upload representation in Swagger-UI, improving API usability.*  
  
##### [*Return to Top*](#)  

##

### *4.2* References
- Detailed OpenAPI documentation: [OpenAPI Documentation](API-Access-Overview#4-detailed-openapi-documentation)
- Swagger-UI quick guide: [Swagger-UI Quick Guide](General-Workflow-and-Swagger-UI-Guide#swagger-ui-quick-guide)

<br>

---
**Back to**: [***Docker - Production v2***](Docker-Production-v2)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---