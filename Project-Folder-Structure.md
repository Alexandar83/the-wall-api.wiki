## Project Folder Structure

```mermaid
graph LR;
    Z[config] --> Z1[docker];
    Z --> Z2[envs];
    Z --> Z3[secrets];
    Z --> Z4[scripts];

    A[the_wall_api] --> B[tests];
    A --> C[utils];
    A --> D[logs];
