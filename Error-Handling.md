*This page outlines the structured **error-handling mechanisms** used within the application. It covers standardized response formats, logging strategies, and key utility functions that ensure robust error reporting and debugging.*  
<br>

## Table of Contents

1. [Overview](#1-overview)  
2. [Error Handling Basics](#2-error-handling-basics)  
   2.1 [Example Error Response Structure](#21-example-error-response-structure)  
   2.2 [Known Errors](#22-known-errors)  
   2.3 [Unknown Errors](#23-unknown-errors)  
   2.4 [Sequential Error Logging with Celery](#24-sequential-error-logging-with-celery)  
<br>

## *1.* Overview

**The Wall API** implements a centralized error-handling approach using **DRF response objects**, **structured logging**, and **Celery-based asynchronous error logging**. The goal is to:

- Standardize API error responses for consistency.
- Ensure all errors are logged and traceable.
- Differentiate between **known** and **unknown** errors.  
- Offload error logging asynchronously, ensuring traceability without delaying API responses.  
<br>

## *2.* Error Handling Basics

- All errors are processed and returned in the `error_utils.py` module, ensuring API exceptions are logged and categorized correctly.  

- Error messages are formatted using predefined templates from the `message_themes` folder.  
💡 *For more details, refer to the [Message Themes](Message-Themes) page.*  
<br>

### *2.1* Example Error Response Structure

```json
{
    "error": "This wall configuration is already uploaded with config_id 'test_config_id'.",
    "error_details": {
        "request_params": {
            "config_id": "test_config_1"
        },
        "error_id": "17821"
    }
}
```

- *Explanation of response Keys:*
  - **`error`**: A human-readable description of the issue.
  - **`error_details`** *(optional)*: Additional structured data providing more context.
      - **`request_params`**: Parameters associated with the request that triggered the error.
      - **`error_id`**: A unique identifier for the error instance, useful for debugging.

### *2.2* Known Errors

- Known errors are explicitly handled by the API using `error_utils.handle_known_error()` and return structured responses.

- Common known errors include:

  - **Validation Errors (400)**: Invalid/missing input parameters, incorrect file formats, invalid wall configurations.
  - **Authentication Errors (401)**: Invalid or missing authentication credentials.
  - **Not Found Errors (404)**: Non-existing wall configuration files or construction progress data.
  - **Conflict Errors (409)**: Ongoing calculations, duplicate uploads, invalid statuses.
  - **Throttling Errors (429)**: Exceeding API rate limits.
  - **Service Unavailable (503)**: File upload requests blocked by an ongoing wall configuration deletion.

- Each of these errors follows a standardized response pattern, varying in structure depending on the context.  

### *2.3* Unknown Errors

- Unexpected failures are captured and logged using `error_utils.handle_unknown_error()`.

- A generic **(500)** response is returned to avoid exposing internal details:

    ```json
    {
        "error": "Wall construction simulation failed. Please contact support.",
        "error_details": {
            "request_params": {
                "day": 14,
                "profile_id": 1,
                "num_crews": 5,
                "config_id": "test_config_1"
            },
            "error_id": "14189",
            "tech_info": "Exception: Exception message."
        }
    }
    ```
  - The `tech_info` *(optional)* field is included to provide additional context about the exception.


- The erros are logged in dedicated error files with additional error tracebacks details.  
💡 *For further information, see the [Logging Details](Logging-Details) page.*  
<br>

💡 *For a full reference to all possible error response structures, refer to the [OpenAPI Schema](API-Access-Overview#4-detailed-openapi-documentation).*  
<br>

### *2.4* Sequential Error Logging with Celery

The error logging is processed asynchronously using **Celery**.  

💡 *For a detailed design rationale of sequential logging and `error_id` generation, see [Asynchronous Error Logging](Celery-Asynchronous-Task-Processing#TODO).*  
<br>

---
**Next**:&emsp;&nbsp; [***Message Themes***](Message-Themes)  
**Back to**: [***Profiles Endpoints***](Profiles-Endpoints)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---