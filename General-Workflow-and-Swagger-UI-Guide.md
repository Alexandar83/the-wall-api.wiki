*This page provides an **overview of the general workflow** in **The Wall API**, including a visual representation of the process and a step-by-step guide to using the Swagger-UI for API interaction.*  
<br>

### General Workflow Diagram

![General workflow diagram](assets/images/diagrams/general_workflow.jpg)

[*View full image*](assets/images/diagrams/general_workflow.jpg)  

##

### Swagger-UI Quick Guide

**1.** After *[installing](Installation-Instructions-Index)* **The Wall API**, access the Swagger-UI interface at:  
  - *http://localhost:8000/api/v2/swagger-ui/*  

    or
  - *http://[**\<WSL2 IP**](https://github.com/Alexandar83/the-wall-api/wiki/Script-Refresh-Allowed-Hosts)\>:8000/api/v2/swagger-ui/*  

    depending on the chosen OS and installation type.

**2.** Create a user via the ***Create User*** endpoint &ensp; ![Swagger-UI create user button](assets/images/buttons/swagger_ui_create_user.jpg)

**3.** Obtain an authentication token via the ***Login*** endpoint &ensp; ![Swagger-UI login button](assets/images/buttons/swagger_ui_login.jpg)

**4.** Set the token:  
   - Globally for all endpoints &ensp; ![Swagger-UI padlock global button](assets/images/buttons/swagger_ui_padlock_global.jpg)  

     or
  - Separately for each endpoint &ensp; ![Swagger-UI padlock endpoint button](assets/images/buttons/swagger_ui_padlock_endpoint.jpg)  

  💡 *Input format: **`Token <your_token>`***

**5.** Upload a file via the ***Upload File*** endpoint  &ensp; ![Swagger-UI upload file button](assets/images/buttons/swagger_ui_upload_file.jpg)  

**6.** Start exploring the remaining endpoints

---
**Next**:&emsp;&nbsp; [***Wall Construction Overview***](Wall-Construction-Overview)  
**Back to**: [***User Management***](User-Management)  

[*Return to Top*](#)  
[*DFS Index*](Detailed-Functional-Specification)  
[*Home Page*](Home)  

---