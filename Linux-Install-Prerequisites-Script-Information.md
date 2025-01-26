## Script Breakdown

**1.** *Installs tools and libraries for PostgreSQL development.*  

**2.** *Installs Poetry and adds it to `PATH`.*  

**3.** *Deployment mode*:  
- *[Instructions for Proxy Wall Creation (Linux-Specific)](Linux-Proxy-Wall-Creation) usage*:  
  - ***`--deployment_mode`**=**demo***:  

    - *Uses the bundled* [**`the_wall_api_dev.env`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/envs/dev/the_wall_api_dev.env.example) *file to load the environment variables required to complete the installation.*  

- *[Linux Local Development Setup](Linux-Local-Development-Setup) usage*:  
  - ***`--deployment_mode`** not provided in the call:*  
    - *Creates a ***dedicated group*** to manage shared access to the mounted logs folder (used in Docker Compose). This group allows both the root user and the application user in the Celery services' containers to access the logs.*

    - *Requires the ***`APP_GROUP_ID`*** and ***`APP_GROUP_NAME`*** environment variables from the* [**`the_wall_api_dev.env`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/envs/dev/the_wall_api_dev.env.example) *file.*  
<br>

🗒️ ***Note:** The script can be re-run if its execution was interrupted or incomplete.*

---
[*Scripts Index*](Scripts-Index)  
[*Home Page*](Home)  

---