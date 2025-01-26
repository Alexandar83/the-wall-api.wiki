## Script Breakdown

**1.** *Configures the **`ALLOWED_HOSTS`** environment variable by:*  
- *Removing any outdated **`WSL2 IP`** addresses from the **`ALLOWED_HOSTS`**.*
- *Adding the current **`WSL2 IP`** address to the **`ALLOWED_HOSTS`**.*

**2.** *The environment file in which the modifications are made is determined, based on the **`--deployment_mode` (required)** argument*:  
  - ***`--deployment_mode=dev`** &nbsp;->&nbsp; **`config/envs/dev/the_wall_api_dev.env`***  
  - ***`--deployment_mode=prod_v2`** &nbsp;->&nbsp; **`config/envs/prod/the_wall_api_prod.env`***  

**3.** *Outputs the current **`WSL2 IP`** address in the console, helping the user determine where the application is accessible.*  

---
[*Scripts Index*](Scripts-Index)  
[*Home Page*](Home)  

---