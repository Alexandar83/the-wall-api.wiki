## Script Breakdown

**1.** *Pulls the required Redis and PostgreSQL images.*  

**2.** *Ensures Redis and PostgreSQL services are started before proceeding.*  

**3.** *Waits until PostgreSQL is fully operational before applying Django migrations.*  

**4.** *Creates the logs folder for application logging.*
- ***Linux only***:
  - *Sets the group ownership for the logs folder to a dedicated group.*  
  💡 *For more detailed information about this group, please refer to the [description](Script-Linux-Install-Prerequisites) of the* [**`linux_install_prerequisites.sh`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/linux_install_prerequisites.sh) *script.* 

**5.** *Initiates Docker image builds for the application.*  
- ***Linux only***:
  - *Depends on the following environment variables, defined in* **`the_wall_api_dev.env`**: [`LOGS_DIR_NAME`](Environment-Variables-Index#logs_dir_name), [`APP_USER_ID`](Environment-Variables-Index#linux_permission_vars), [`APP_GROUP_ID`](Environment-Variables-Index#linux_permission_vars), and [`APP_GROUP_NAME`](Environment-Variables-Index#linux_permission_vars).  
The variables are used to:*
    - *Create the logs folder within the Celery services' containers.*
    - *Establish a new group in the Celery services' containers.*
    - *Create a non-root app user in the Celery services' containers and add it to the new group.*  
    - 🗒️ ***Note:*** *These actions ensure both the root user and the app user have shared access to the logs folder within the bind-mounted application directory.*

**6.** *Starts Celery services only after the required image they depend on has been successfully built.*  

---
[*Scripts Index*](Scripts-Index)  
[*Home Page*](Home)  

---