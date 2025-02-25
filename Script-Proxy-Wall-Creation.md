## Script Breakdown

**1.** *Encapsulates the core multiprocessing logic of the simulation, independent of the broader application context.*  

**2.** *Serves as an entry point for local exploratory debugging and testing of build simulations.*  

**3.** *Script parameters:*

- *[**`CONCURRENT_SIMULATION_MODE`**](Environment-Variables-Index#concurrent_simulation_mode) - Input in the `@override_settings` decorator (more details in the* [**`proxy_wall_creation.py`**](https://github.com/Alexandar83/the-wall-api/blob/main/the_wall_api/utils/proxy_wall_creation.py) *file).*  

- *[**`num_crews`**](Wall-Construction-Overview#2-number-of-crews-query-parameter) - Number of crews working on the build. If 0 or a number >= total number of wall sections is input, a build simulation in sequential mode is performed.*  

- ***`wall_construction_config`** - The wall configuration - nested list of lists of integers. Example: `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`.*

---
[*Scripts Index*](Scripts-Index)  
[*Home Page*](Home)  

---