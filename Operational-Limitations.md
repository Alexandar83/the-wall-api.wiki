*This page highlights the **operational limits** of **The Wall API**, within which the system operates effectively.*  
<br>

## System Constraints

### *1.* Password:
  - Must not resemble personal information (e.g., username, email).
  - Must be at least 8 characters long.
  - Cannot be a commonly used password.
  - Cannot consist entirely of numbers.

##

### *2.* Uploaded files:
  - Wall configuration files must comply with a specific set of [*format requirements*](Wall-Construction-Overview#3-wall-configuration-file-format).
  - Max file uploads per account: 5.
  - Each [**`config_id`**](User-Management#2-config-id-query-parameter) must be unique (max length: 30 characters).

##

### *3.* Wall configurations:
  - Max sections per wall profile: 2,000.
  - Max profiles per wall: 300.
  - Section starting height: 0 to 30.

##

### *4.* Deferred calculation:
  - For walls with more than 10,000 sections, the system will calculate the results in the background.  
The user needs to send a follow-up request later to get the results.

---
**Back to**: [***Detailed Cost and Resource Calculations***](Detailed-Cost-and-Resource-Calculations)  

[*Return to Top*](#)  
[*DFS Index*](Detailed-Functional-Specification)  
[*Home Page*](Home)  

---