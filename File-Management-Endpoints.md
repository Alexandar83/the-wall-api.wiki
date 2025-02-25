*This page outlines the **file management system** in **The Wall API**, which provides endpoints for uploading, listing, and deleting wall configuration files.*  
<br>

## Table of Contents

1. [Overview](#1-overview)  
2. [Initial File Upload Flow Diagram](#2-initial-file-upload-flow-diagram)  
3. [File Management Endpoints](#3-file-management-endpoints)  
4. [File Management Views](#4-file-management-views)  
   4.1 [Throttling Controls](#41-throttling-controls)  
   4.2 [OpenAPI Schema Documentation](#42-openapi-schema-documentation)  
   4.3 [Key DRF Files](#43-key-drf-files)  
5. [File Management and ORM Representation](#5-file-management-and-orm-representation)  
   5.1 [Data Model Overview](#51-data-model-overview)  
   5.2 [Key Behaviors](#52-key-behaviors)  
<br>

### *1.* Overview  
- **File management** is a core functionality in **The Wall API**, allowing users to perform the following operations on wall configuration files:  

  ✔ **Upload** a new configuration file.  
  ✔ **List** the [**`config_id`**](User-Management#2-config-id-query-parameter) values of all uploaded configuration files.  
  ✔ **Delete** one or more configuration files. 

- All operations require authentication and are subject to **rate limits**.  

- Files are linked to user accounts, ensuring secure and **user-specific access** to uploaded wall configurations.  
<br>

---

### *2.* Initial File Upload Flow Diagram
*The following diagram illustrates the API request flow for initial file uploads in **The Wall API**. It shows how the system processes file uploads, checks for duplicates, manages concurrent tasks, and triggers Celery-based calculations.*  
<br>

![Initial file upload flow diagram](assets/images/diagrams/api_requests_flow_initial_file_upload.jpg)

[*View full image*](assets/images/diagrams/api_requests_flow_initial_file_upload.jpg)  

---

### *3.* File Management Endpoints

| **Action**  | **Endpoint**                       | **Requires Authentication?** |
| ----------- | ---------------------------------- | :--------------------------: |
| Upload File | `/api/v2/wallconfig-files/upload/` |            ✅ Yes            |
| List Files  | `/api/v2/wallconfig-files/list/`   |            ✅ Yes            |
| Delete File | `/api/v2/wallconfig-files/delete/` |            ✅ Yes            |

💡 *[API Access Overview](API-Access-Overview) - Full API endpoints breakdown and applied throttling rates.*  

💡 *[*Uploaded Files*](Operational-Limitations#2-uploaded-files) - Rules and limitations for uploaded files.*  

💡 *[Detailed OpenAPI Documentation](API-Access-Overview#4-detailed-openapi-documentation) - Comprehensive information on each file management endpoint and its parameters.*  
<br>

---

### *4.* File Management Views  

*File management in **The Wall API** is handled by dedicated Django Rest Framework (DRF) views. These views enforce authentication, apply request throttling, and are integrated with DRF Spectacular for API documentation.*  
<br>

#### *4.1* Throttling Controls  
- **Request limits are enforced** under the **File management** throttle scope to prevent excessive API usage.  
- This ensures **fair resource distribution** and protects the API from abuse.  

💡 *For more details on throttling, refer to the [API Throttling](API-Throttling) page.*  

##

#### *4.2* OpenAPI Schema Documentation  
- **File management endpoints are fully documented** using **DRF Spectacular’s schema extension**, ensuring clear and structured API visibility.  
- This documentation provides **detailed request and response structures**, making it easier for clients to integrate with the API.  

💡 *For more details on OpenAPI schema generation, see the [DRF Spectacular](DRF-Spectacular) page.*  

##

#### *4.3* Key DRF Files  
The following files handle file management operations:  

- `the_wall_api/views.py`  
  - Defines file management views, implemented with the *`views.APIView`* class.  
  - Each view utilizes `@extend_schema` from **drf-spectacular**, providing clear and structured documentation tailored to each endpoint.  

- `config/urls.py` – Maps file management API endpoints.  

- `the_wall_api/utils/api_utils.py` – Manages file management endpoints integration within the **centralized API setup**.

- `the_wall_api/serializers.py` – Handles request validation and response formatting.  

- `config/settings.py` – Configures authentication, permissions, and throttling settings for file operations.  

  - **Global authentication and permission settings** are defined under `REST_FRAMEWORK`:  
    ```python
    REST_FRAMEWORK = {
        'DEFAULT_AUTHENTICATION_CLASSES': [
            'rest_framework.authentication.TokenAuthentication',
        ],
        'DEFAULT_PERMISSION_CLASSES': [
            'rest_framework.permissions.IsAuthenticated',
        ],
    }
    ```
    💡 *These settings enforce **token-based authentication** and restrict access to **authenticated users** for all file management views, unless explicitly overridden in the view configuration.*  

---

### *5.* File Management and ORM Representation

#### *5.1* Data Model Overview
- The **Wall API** uses two ORM models to manage uploaded wall configuration files:  
  - `WallConfig`: Stores unique wall configuration data.  
  💡 *Complete [WallConfig ORM Model breakdown](PostgreSQL-Database-Configuration#321-wallconfig)*

  - `WallConfigReference`: Tracks user file uploads and links them to the corresponding `WallConfig` instance.  
  💡 *Complete [WallConfigReference ORM Model breakdown](PostgreSQL-Database-Configuration#322-wallconfigreference)*

#### *5.2* Key Behaviors  

- A `WallConfigReference` is **always** created for every uploaded file, ensuring user-specific access.  

- If an identical wall configuration already exists, only a `WallConfigReference` is created instead of creating a duplicate `WallConfig`.  

- Each `WallConfigReference` entry contains a [**`config_id`**](User-Management#2-config-id-query-parameter), which is **defined by the user** at the time of upload. This [**`config_id`**](User-Management#2-config-id-query-parameter) allows users to manage their own configurations independently, even when referring to the same underlying `WallConfig`.  

- Deleting a file aborts any ongoing user-related task processing for that file.  

💡 *Check the [Abort Signals](Celery-Asynchronous-Task-Processing#413-abort-signals) section for a detailed description of the abort task mechanism.*  
<br>

---
**Next**:&emsp;&nbsp; [***Profiles Endpoints***](Profiles-Endpoints)  
**Back to**: [***Authentication (Djoser)***](Authentication-(Djoser))  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---