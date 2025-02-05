*This page outlines the file management system in **The Wall API**, which provides endpoints for uploading, listing, and deleting wall configuration files.*  
<br>

## *1.* Overview  
- **File management** is a core functionality in **The Wall API**, allowing users to perform the following operations on wall configuration files:  

  ✔ **Upload** a new configuration file.  
  ✔ **List** all uploaded configuration files.  
  ✔ **Delete** one or more configuration files. 

- All operations require authentication and are subject to **rate limits** under the **File Management** scope.  

- Files are linked to user accounts, ensuring secure and **user-specific access** to uploaded configurations.  
<br>

## *2.* File Management Endpoints

| **Action**  | **Endpoint**                       | **Requires Authentication?** |
| ----------- | ---------------------------------- | :--------------------------: |
| Upload File | `/api/v2/wallconfig-files/upload/` |            ✅ Yes            |
| List Files  | `/api/v2/wallconfig-files/list/`   |            ✅ Yes            |
| Delete File | `/api/v2/wallconfig-files/delete/` |            ✅ Yes            |

💡 *[API Access Overview](API-Access-Overview) - Full API endpoints breakdown and applied throttling rates.*  

💡 *[*Uploaded Files*](Operational-Limitations#2-uploaded-files) - Rules and limitations for uploaded files.*  

💡 *[Detailed OpenAPI Documentation](API-Access-Overview#4-detailed-openapi-documentation) - Comprehensive information on each file management endpoint and its parameters.*  
<br>

## *3.* File Management and ORM Representation

### *3.1* Data Model Overview
- The **Wall API** uses two ORM models to manage uploaded wall configuration files:  
  - `WallConfig` Stores unique wall configuration data.  
  - `WallConfigReference`: Tracks user file uploads and links them to the corresponding `WallConfig` instance.  

### *3.2* Key Behaviors  
- A `WallConfigReference` is **always** created for every uploaded file, ensuring user-specific access.  
- If an identical wall configuration already exists, only a `WallConfigReference` is created instead of creating a duplicate `WallConfig`.  
Each `WallConfigReference` entry contains a **`config_id`**, which is **defined by the user** at the time of upload. This **`config_id`** allows users to manage their own configurations independently, even when referring to the same underlying `WallConfig`.  

### *3.3* ORM Models Details
For a detailed model breakdown, see:  

  - [*WallConfig*](ORM-Models#21-wallconfig) – Wall configuration data storage ORM model description.  
  - [*WallConfigReference*](ORM-Models#22-wallconfigreference) – File reference ORM model description.  
  - [*ORM Model Design Rationale*](ORM-Models#34-scalability--user-isolation) – Explaination of data isolation and storage efficiency.  

<br>

---
**Next**:&emsp;&nbsp; [***Profiles Endpoints***](Profiles-Endpoints)  
**Back to**: [***Authentication (Djoser)***](Authentication-(Djoser))  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---