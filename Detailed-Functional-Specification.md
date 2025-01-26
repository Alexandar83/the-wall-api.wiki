*This page provides a comprehensive description of **The Wall API** functionalities.*

# Functional Overview

<details>
<summary><b>1. General Workflow</b></summary>

```mermaid
%%{init: {'theme': 'base'}}%%
graph TD
    A[👤 Create User Account] --> B[🔑 Generate Authentication Token]
    B --> C[📤 Upload Wall Configuration File]
    C --> D[📊 Access Simulation Results]
```



</details><!--/1.-->

##

<details>
<summary><b>2. User Management</b></summary>

- Users can create an account by providing their details (**`username`**, **`password`**, `email`*(optional)*) to the ***Create User*** endpoint.

- Authentication is required to access the API endpoints:

- Use the ***Login*** endpoint to obtain a new token, or retrieve an already existing one. Newly created tokens are valid until they are explicitly revoked.

- Tokens must be included in the **`Authorization`** header as **`Token <token>`** in all subsequent requests.

- Users can update their password using the ***Set Password*** endpoint.

- Users can revoke their tokens via the ***Logout*** endpoint.

- Users can delete their account using the ***Delete User*** endpoint.

</details><!--/2.-->

##

<details>
<summary><b>3. Config ID Parameter</b></summary>

- A valid **`config_id`** for an uploaded wall configuration must be provided for each request.

- A **`config_id`** serves as a reference to a specific build simulation.  
This allows for several users to have references to the same simulation, avoiding unnecessary data duplication.

</details><!--/3.-->

##

<details>
<summary><b>4. Wall Characteristics</b></summary>

- A single construction crew adds one foot of height per day to a section.

- The heights of all unfinished sections with active crews are incremented by one before the build continues to the next simulated day.

- A section is complete when it reaches a height of 30 feet.

- Each additional foot of height for a section requires 195 cubic yards of ice.

- Processing one cubic yard of ice costs 1,900 Gold Dragon coins.

</details><!--/4.-->

##

<details>
<summary><b>5. Number of Crews Parameter</b></summary>

- The **`num_crews`** parameter is optional and impacts only the behavior of the **`profiles`** endpoints.

- Default behavior - **`num_crews`** is not provided in the request:
  - Each wall section has its own designated construction crew  

  ℹ️ *This default behavior is also applied if the provided* **`num_crews`** *parameter is*:  
  - *Set to **`0`***  
  - *Greater than or equal to the number of wall sections*

- If the user provides the **`num_crews`** query parameter, the calculations follow these rules:
  - Each crew is assigned to an unfinished section of the wall.
  - When a crew finishes its assigned section, it is reassigned to the next unfinished section.
  - If no unfinished sections remain, the crew is relieved after completing its task.

</details><!--/5.-->

##

<details>
<summary><b>6. Cost and Ice Usage Calculations</b></summary>

</details><!--/6.-->

##

<details>
<summary><b>7. Swagger-UI Quick Guide</b></summary>

</details><!--/7.-->

##

<details>
<summary><b>8. Operational Limitations</b></summary>

</details><!--/8.-->

---
[*Home Page*](Home)  

---