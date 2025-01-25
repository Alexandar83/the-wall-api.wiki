
## Step-by-step instructions

**1.** Clone the repository in a folder of your choice:

```bash
git clone https://github.com/Alexandar83/the-wall-api.git
cd the-wall-api

```
<br>

**2.** Install Poetry *(for dependency management and virtualization)*:

```bash
pip install poetry

```  
<br>

***📝 All subsequent console commands in this section must be executed from the project's root folder (`the-wall-api`).***  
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
ℹ️ **`poetry_shell.sh`** [*script information*](Scripts-Index#1-poetry_shellsh)  
<br>

**5.** Run the proxy wall creation simulation:

```bash
python the_wall_api/utils/proxy_wall_creation.py

```  

ℹ️ ***`proxy_wall_creation.py`** script information:*  
  - *Encapsulates the core multiprocessing logic of the simulation, independent of the broader application context.*
  - *Serves as an entry point for local exploratory debugging and testing of build simulations.*  

  - ***Script parameters:***

    - ***`CONCURRENT_SIMULATION_MODE`** - Input in the `@override_settings` decorator (more details in the proxy_wall_creation.py file).*  
    - ***`num_crews`** - Number of crews working on the build. If 0 or >= total number of wall sections is input, a build simulation in sequential mode is performed.*  
    - ***`wall_construction_config`** - The wall configuration - nested list of lists of integers. Example: [[1, 2, 3], [4, 5, 6], [7, 8, 9]].*

---
[*Return to Top*](#)  
[*Installation Instructions Index*](Installation-Instructions-Index)  
[*Home Page*](Home)  

---