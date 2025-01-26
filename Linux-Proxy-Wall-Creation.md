*This page explains how to set up and use the standalone module for **Wall** creation on **Linux**. The module is an entry point to the core multiprocessing logic and is designed to operate independently of the broader application context.*  
<br>

## Step-by-step instructions

**1.** Clone the repository in a folder of your choice:

```bash
git clone https://github.com/Alexandar83/the-wall-api.git
cd the-wall-api

```
<br>

***📝 All subsequent console commands in this section must be executed from the project's root folder (`the-wall-api`).***  
<br>

**2.** Install system dependencies:

```bash
config/scripts/linux/linux_install_prerequisites.sh --deployment_mode=demo

```

###### [`linux_install_prerequisites.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/linux/linux_install_prerequisites.sh)  
###### ℹ️ [*(Script information)*](Linux-Install-Prerequisites-Script-Information)  

💡 *Restart your shell to apply the Poetry changes to PATH.*  
<br>

**3.** Install app dependencies:

```bash
poetry install

```
<br>

**4.** Start a virtual environment:

```bash
source config/scripts/common/poetry_shell.sh

```
###### [`poetry_shell.sh`](https://github.com/Alexandar83/the-wall-api/blob/main/config/scripts/common/poetry_shell.sh)  
###### ℹ️ [*(Script information)*](Scripts-Index#poetry_shellsh)  
<br>

**5.** Run the proxy wall creation simulation:

```bash
python the_wall_api/utils/proxy_wall_creation.py

```  
###### [`proxy_wall_creation.py`](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/proxy_wall_creation.py)  
###### ℹ️ [*(Script information)*](Proxy-Wall-Creation-Script-Information)  
<br>

**6.** To remove the virtual environment:

```bash
poetry env remove python

```

---
[*Return to Top*](#)  
[*Installation Instructions Index*](Installation-Instructions-Index)  
[*Home Page*](Home)  

---