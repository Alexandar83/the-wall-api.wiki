**

### *1.* General workflow diagram

![General workflow diagram](assets/images/diagrams/general_workflow.jpg)

[*View full image*](assets/images/diagrams/general_workflow.jpg)  
<br>

### *2.* Swagger-UI Quick Guide

**1.** After [installing](Installation-Instructions-Index) **The Wall API**, access the Swagger-UI interface at:  
  - *http://localhost:8000/api/v2/swagger-ui/*  

    or
  - *http://**\<WSL2 IP**\>:8000/api/v2/swagger-ui/*  

    depending on the chosen OS and installation type.

<div style="display: inline-flex; align-items: center;">
<b>2.</b>
    <span>Create a user via the `Create User` endpoint</span>
    <img src="assets/images/buttons/swagger_ui_create_user.jpg" style="height: 30px; margin-right: 10px;">
</div>
<br>

**3.** Obtain an authentication token via the `Login` endpoint &ensp; ![Swagger-UI login button](assets/images/buttons/swagger_ui_login.jpg)

**4.** Set the token:  
   - Globally for all endpoints &ensp; ![Swagger-UI padlock global button](assets/images/buttons/swagger_ui_padlock_global.jpg)  

     or
  - Separately for each endpoint &ensp; ![Swagger-UI padlock endpoint button](assets/images/buttons/swagger_ui_padlock_endpoint.jpg)  

  - *Input format: `Token <your_token>`*

**5.** Upload a file via the `Upload File` endpoint  &ensp; ![Swagger-UI upload file button](assets/images/buttons/swagger_ui_upload_file.jpg)  

**6.** Start exploring the remaining endpoints

---
[*Return to Top*](#)  
[*DFS Index*](Detailed-Functional-Specification)  
[*Home Page*](Home)  

---