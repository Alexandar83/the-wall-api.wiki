**1.** Install Poetry *(for dependency management and virtualization)*:

```bash
pip install poetry

```
<br>

**2.** Clone the repository in a folder of your choice:

```bash
git clone https://github.com/Alexandar83/the-wall-api.git
cd the-wall-api

```  
<br>

**3.** Set up the DEV environment configuration:
- Ensure the following files are set up in the repository folder:  
  - ***`config/envs/common/redis.conf`***  
  - ***`config/envs/dev/postgres_dev.env`***  
  - ***`config/envs/dev/the_wall_api_dev.env`***  

  💡 *Check the \*.example files in the relevant folders of the repository for example configuration values.*      
  <br>

***📝 All subsequent console commands in this section must be executed from the project's root folder (`the-wall-api`).***  
<br>

**4.** Install app dependencies:

```bash
poetry install

```
<br>

**5.** Workflow to start and manage the application:  
- **5.1** Start a virtual environment:  

  ```bash
  source config/scripts/common/poetry_shell.sh
  
  ```
  ###### [`poetry_shell.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/common/poetry_shell.sh)  
  ###### ℹ️ [*(Script information)*](Scripts-Index#poetry_shellsh)  
  <br>
    
- **5.2** Start all dockerized services:  

  ```bash
  config/scripts/docker/docker-compose-dev+migrations.sh

  ```  
  ###### [`docker-compose-dev+migrations.sh`](http://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/docker-compose-dev%2Bmigrations.sh)  
  ###### ℹ️ [*(Script information)*](Docker-Compose-Dev-Migrations-Script-Information)
  <br>

    ℹ️ ***`docker-compose-dev+migrations.sh`** script information:*  
    
    - *Pulls the required Redis and PostgreSQL images.*
    - *Ensures Redis and PostgreSQL services are started before proceeding.*  
    - *Waits until PostgreSQL is fully operational before applying Django migrations.*  
    - *Creates the logs folder for application logging.*  
    - *Initiates Docker image builds for the application.*  
    - *Starts Celery services only after the required image is successfully built.*  
    <br>

  *3.* Start a local Django development server:
  
    ```bash
    python manage.py runserver

    ```

  *4.* Send requests to the API endpoints:
  
    - *http://localhost:8000/api/v2/*
    - *http://localhost:8000/api/v2/swagger-ui/*

  *5.* Create a super user:

    ```bash
    python manage.py createsuperuser

    ``` 

  *6.* Access the built-in Django admin panel:

    - *http://localhost:8000/admin/*  
    
      💡 *The local Django development server must be running.*  
    <br>

  *7.* To stop the app:

    ```bash
    docker compose -p the-wall-api-dev -f config/docker/docker-compose-dev.yml down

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
<br>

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
<br>