*This page provides detailed instructions for configuring and deploying the **v2** production environment for **The Wall API** on **Linux**. It outlines the steps for preparing required files, setting up services, and managing the application for a reliable production deployment. The main difference from the **v1** production setup is the use of **Docker Swarm** for orchestrating services instead of **standalone Docker Compose**.*  
<br>

## Step-by-step instructions

***📝 All console commands in this section must be executed from the folder, where the `config` folder is placed.***  
<br>

**1.** Set up the PROD(v2) environment configuration:

- Ensure the following folder structure and files are placed in a folder of your choice:
    
  - Application configuration files:
    - ***`config/envs/common/redis.conf`***      
    - ***`config/envs/prod/the_wall_api_prod.env`***
    
    💡 *Check the \*.example files in the* [**`config/envs/`**](https://github.com/Alexandar83/the-wall-api/tree/main/config/envs) *folder of the repository for example values.*  

  - Linux scripts files:    
    - [**`config/scripts/linux/refresh_allowed_hosts_wsl2.sh`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh)
    - [**`config/scripts/linux/common_utils.sh`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/common_utils.sh)  
  
    💡 *If the files were manually copied or downloaded instead of using git clone, ensure that they have executable permissions:*

      ```bash
      chmod +x config/scripts/linux/refresh_allowed_hosts_wsl2.sh
      chmod +x config/scripts/linux/common_utils.sh

      ```

  - Docker secrets files *(containing the PostgreSQL and Redis credentials)*:
    - ***`config/secrets/django_secret_key.txt`***
    - ***`config/secrets/postgres_db.txt`***
    - ***`config/secrets/postgres_password.txt`***
    - ***`config/secrets/postgres_user.txt`***
    - ***`config/secrets/redis_password.txt`***  
    
    💡 *Check the \*.example files in the* [**`config/secrets/`**](https://github.com/Alexandar83/the-wall-api/tree/main/config/secrets) *folder of the repository for example values.*  
    <br>

**2.** Init docker swarm mode

```bash
docker swarm init

```
<br>

**3.** Create the host machine docker secrets for the PostgreSQL and Redis passwords:

```bash
docker secret create django_secret_key config/secrets/django_secret_key.txt
docker secret create postgres_db config/secrets/postgres_db.txt
docker secret create postgres_password config/secrets/postgres_password.txt
docker secret create postgres_user config/secrets/postgres_user.txt
docker secret create redis_password config/secrets/redis_password.txt

```

💡 *Verify that the secrets are created correctly:*

```bash
docker secret ls

```

🗒️ ***Note:*** *Secrets are securely mounted as files when the app's docker containers are initialized, allowing the relevant services to use them during runtime. In docker swarm mode, secrets are encrypted and securely managed by the swarm manager, ensuring credentials are not hardcoded insecurely.*  

 
❗ ***Important:** In real-life scenarios backup the passwords and remove the secrets files from the `config/secrets/` folder after the secrets are created.*  
<br>

**4.** Docker stack deploy:
- Ensure the [**`docker-compose-prod-v2.yml`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/docker/docker-compose-prod-v2.yml) file from the repository is placed in the ***`config/docker/`** folder.*  
<br>

🗒️ ***Note:*** *Once the secrets are created in the system, the files and folders outlined in sections **1.** and **4.** are sufficient to initialize and start the app without any additional files from the repository.*  
<br>

**5.** Workflow to start and manage the application:  
  
- *5.1* Start the app, the Redis and PostgreSQL services, the Celery workers and the Celery beat service by deploying the prod_stack:

  ```bash
  config/scripts/linux/refresh_allowed_hosts_wsl2.sh --deployment_mode=prod_v2
  docker stack deploy -c config/docker/docker-compose-prod-v2.yml prod_stack --detach=true

  ```

  ###### [`refresh_allowed_hosts_wsl2.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh)  
  ###### ℹ️ [*(Script information)*](Script-Refresh-Allowed-Hosts)
  <br>

  💡 *Verify that all containers in the stack are running:*  

  ```bash
  docker stack ps prod_stack

  ```  
  
- *5.2* Send requests to the API endpoints:
  - *http://**`WSL2 IP`**:8000/api/v2/swagger-ui/*  

  💡 *Refer to the [description](Script-Refresh-Allowed-Hosts) of the* [**`refresh_allowed_hosts_wsl2.sh`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh) *script for **`WSL2 IP`** details.*  

- *5.3* To stop the app:

  ```bash
  docker stack rm prod_stack

  ```
  <br>

📌 ***Action required:** To use the other setups, remove all images and volumes, related to the app and the Celery services:*  

💡 *Verify that there are no running containers first:*

```bash
docker stack ps prod_stack

```

💡 *When all containers are stopped:*

```bash
docker volume rm the_wall_api_redis_data_prod
docker volume rm the_wall_api_postgres_data_prod
docker volume rm the_wall_api_celery_beat_schedule_prod
docker volume rm the_wall_api_shared_sim_logs_prod
docker rmi ghcr.io/alexandar83/the-wall-api
docker rmi ghcr.io/alexandar83/celery-lightweight

```

🗒️ ***Note:*** *The images for the **Redis**, **PostgreSQL**, and **Busybox** services may be reused in all setups.*  
<br>

💡 *Verify that the volumes and images are removed:*

```bash
docker volume ls
docker images

```

💡 *If either of the images becomes untagged, it has to be removed by its image id:* 

```bash
docker rmi <image_id>
```

---
[*Return to Top*](#)  
[*Installation Instructions Index*](Installation-Instructions-Index)  
[*Home Page*](Home)  

---