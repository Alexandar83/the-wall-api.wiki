*This page provides detailed instructions for setting up a local development environment for **The Wall API** on **Linux (installed on WSL2)**. It walks through configuring dependencies, managing services, and running the application to streamline development and testing workflows.*  
<br>

## Step-by-step instructions

**1.** Clone the repository in a folder of your choice:

```bash
git clone https://github.com/Alexandar83/the-wall-api.git
cd the-wall-api

```
<br>

**2.** Set up the DEV environment configuration:

- Ensure the following files are set up in the repository folder:
  - ***`config/envs/common/redis.conf`***
  - ***`config/envs/dev/postgres_dev.env`***
  - ***`config/envs/dev/the_wall_api_dev.env`***

  💡 *Check the \*.example files in the [relevant folders of the repository](https://github.com/Alexandar83/the-wall-api/tree/main/config/envs) for example configuration values.*  
  <br>

***📝 All subsequent console commands in this section must be executed from the project's root folder (`the-wall-api`).***  
<br>

**3.** Install system dependencies:
```bash
config/scripts/linux/linux_install_prerequisites.sh

```

###### [`linux_install_prerequisites.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/linux_install_prerequisites.sh)  
###### ℹ️ [*(Script information)*](Script-Linux-Install-Prerequisites)  
  
💡 *Restart your shell to apply the Poetry changes to PATH.*  
<br>

**4.** Install app dependencies:

```bash
poetry install

```
<br>

**5.** Workflow to start and manage the application:

- *5.1* Start a virtual environment:

  ```bash
  source config/scripts/common/poetry_shell.sh

  ```

  ###### [`poetry_shell.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/common/poetry_shell.sh)  
  ###### ℹ️ [*(Script information)*](Scripts-Index#poetry_shellsh)
  <br>
    
- *5.2* Start all dockerized services:  

  ```bash
  config/scripts/docker/docker-compose-dev+migrations.sh

  ```  

  ###### [`docker-compose-dev+migrations.sh`](http://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/docker-compose-dev%2Bmigrations.sh)  
  ###### ℹ️ [*(Script information)*](Script-Docker-Compose-Dev-Migrations)
  <br>

- *5.3* Start a local Django development server:

  ```bash
  config/scripts/linux/refresh_allowed_hosts_wsl2.sh --deployment_mode=dev
  python manage.py runserver 0.0.0.0:8000

  ```

  ###### [`refresh_allowed_hosts_wsl2.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh)  
  ###### ℹ️ [*(Script information)*](Script-Refresh-Allowed-Hosts)
  <br>

- *5.4* Send requests to the API endpoints, using the current ***`WSL2 IP`*** address:
  - *http://**`WSL2 IP`**:8000/api/v2/*
  - *http://**`WSL2 IP`**:8000/api/v2/swagger-ui/*

  💡 *Refer to the [description](Script-Refresh-Allowed-Hosts) of the* [**`refresh_allowed_hosts_wsl2.sh`**](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh) *script for **`WSL2 IP`** details.*  

- *5.5* Create a super user:

  ```bash
  python manage.py createsuperuser

  ```

- *5.6* Access the built-in Django admin panel:
  - *http://**`WSL2 IP`**:8000/admin/*  

  💡 *The local Django development server must be running.*  

- *5.7* To stop the app:

  ```bash
  docker compose -p the-wall-api-dev -f config/docker/docker-compose-dev.yml down

  ```
  <br>

**6.** To remove the virtual environment:

```bash
poetry env remove python

```
<br>

📌 ***Action required:** To use the other setups, remove all images and volumes, related to the app and the Celery services:*

```bash
docker volume rm the_wall_api_redis_data_dev
docker volume rm the_wall_api_postgres_data_dev
docker volume rm the_wall_api_celery_beat_schedule_dev
docker rmi ghcr.io/alexandar83/the-wall-api
docker rmi ghcr.io/alexandar83/celery-lightweight

```

🗒️ ***Note:*** *The images for the **Redis**, **PostgreSQL**, and **Busybox** services can be reused in all setups.*  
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