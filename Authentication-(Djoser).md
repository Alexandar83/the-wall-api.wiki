*This page outlines the authentication system in **The Wall API**, which utilizes **Djoser** for token-based authentication, enhanced with custom OpenAPI schema extensions.*  
<br>

## *1.* Overview  
- Djoser is a **lightweight Python library** designed for Django Rest Framework (DRF), providing a **modular and extensible** solution for user authentication.  

- It is a **core dependency** of the project, simplifying token-based authentication and user management. The library provides built-in views for authentication, but **The Wall API** only exposes a selected subset of these endpoints.  
<br>

## *2.* Authentication Endpoints

| **Action**            | **Endpoint**                        | **Requires Authentication?**   |
| --------------------- | ----------------------------------- | :----------------------------: |
| Create User           | `/api/v2/auth/users/`               | ❌ No                         |
| Set Password          | `/api/v2/auth/users/set_password/`  | ✅ Yes                        |
| Login (authenticate)  | `/api/v2/auth/token/login/`         | ❌ No                         |
| Logout (revoke token) | `/api/v2/auth/token/logout/`        | ✅ Yes                        |
| Delete User           | `/api/v2/auth/users/me/{username}/` | ✅ Yes                        |

💡 *[API Access Overview](API-Access-Overview) - Full API endpoints breakdown and applied throttling rates.*  

💡 *[User Management](User-Management) - Djoser endpoints usage guide.*  

💡 *[Detailed OpenAPI Documentation](#4-detailed-openapi-documentation) - Comprehensive information on each authentication endpoint and its parameters.*  
<br>

## *3.* Custom Djoser Integration

- Custom DRF views in `the_wall_api/utils/open_api_schema_utils/djoser_utils.py` extend the default Djoser authentication logic to include:

  - **Authentication handling using Django's** `authentication_classes`, ensuring that authentication is enforced based on the configured authentication backends.  

  - **Throttling controls** to prevent excessive requests.  
  💡 *For more details on throttling implementation, refer to the [API Throttling](API-Throttling) page*

  - **Custom OpenAPI schema documentation** for enhanced API visibility.  
  💡 *More details on the OpenAPI documentation may be found on the [DRF Spectacular](DRF-Spectacular) page.*

- The key files managing authentication are:  
  - `config/urls.py` – Maps authentication-related endpoints.

  - `the_wall_api/utils/api_utils.py` – Handles authentication endpoint registration as part of the **centralized API endpoint configuration**.


  - `config/settings.py` – Configures Djoser to use **username-based authentication**, meaning that users authenticate with their `username` instead of an `email`:  

      ```python
      DJOSER = {
          'USER_ID_FIELD': 'username',
      }
      ```

## *4.* Read The Docs
*[Official Djoser documentation](https://djoser.readthedocs.io/)*  
<br>

---
**Next**:&emsp;&nbsp; [***File Management Endpoints***](File-Management-Endpoints)  
**Back to**: [***API URL Routing***](API-URL-Routing)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---