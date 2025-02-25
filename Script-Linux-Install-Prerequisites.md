## Script Breakdown

**1.** *Installs tools and libraries for PostgreSQL development.*  

**2.** *Installs Poetry and adds it to `PATH`.*  

**3.** *Deployment mode*:  
- *[Instructions for Proxy Wall Creation (Linux-Specific)](Linux-Proxy-Wall-Creation) usage*:  
  - ***`--deployment_mode`**=**demo***:  

    - *Uses the bundled* **`the_wall_api_dev.env`** *file to load the environment variables required to complete the installation.*  

- *[Linux WSL2 Local Development Setup](Linux-WSL2-Local-Development-Setup) usage*:  
  - ***`--deployment_mode`** not provided in the call:*  
    - *Creates a ***dedicated group*** (used in Docker Compose) to manage shared access to the logs folder within the bind-mounted application directory. This group allows both the root user and the application user in the Celery services' containers to access the logs.*

    - *Requires the [`APP_GROUP_ID`](Environment-Variables-Index#linux_permission_vars) and [`APP_GROUP_NAME`](Environment-Variables-Index#linux_permission_vars) environment variables from the* **`the_wall_api_dev.env`** *file.*  
<br>

🗒️ ***Note:** The script can be re-run if its execution was interrupted or incomplete.*

---
[*Scripts Index*](Scripts-Index)  
[*Home Page*](Home)  

---