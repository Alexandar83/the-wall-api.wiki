*This page provides an overview of all scripts used in **The Wall API** and their purposes.*  
<br>

## Scripts Overview

#### [`docker-compose-dev+migrations.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/docker/docker-compose-dev%2Bmigrations.sh)  
*Sets up containerized services, applies migrations, builds Docker images, and starts Celery, with Linux-specific steps for logs folder permissions.*  
ℹ️ [*View full details.*](Docker-Compose-Dev-Migrations-Script-Information)  

##

#### [`poetry_shell.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/common/poetry_shell.sh)  
*In Poetry 2.0+, the `poetry shell` command was removed. This script restores the convenience of activating the Poetry virtual environment directly in your current shell session, with a cross-platform command.*

##

#### [`linux_install_prerequisites.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/linux_install_prerequisites.sh)  
*On Linux, sets up PostgreSQL, installs Poetry, and configures logs directory access.*  
ℹ️ [*View full details.*](Linux-Install-Prerequisites-Script-Information)

##

#### [`proxy_wall_creation.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/proxy_wall_creation.py)  
*Encapsulates the core multiprocessing logic for wall construction simulation.*  
ℹ️ [*View full details.*](Proxy-Wall-Creation-Script-Information)  

##

#### [`refresh_allowed_hosts_wsl2.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/refresh_allowed_hosts_wsl2.sh)  
*On Linux, updates ALLOWED_HOSTS with the current WSL2 IP and outputs the IP to the console.*  
ℹ️ [*View full details.*](Refresh-Allowed-Hosts-Script-Information)

---
[*Return to Top*](#)  
[*Installation Instructions Index*](Installation-Instructions-Index)  
[*Home Page*](Home)  

---