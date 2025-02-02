## Project Folder Structure

```mermaid
graph LR;
    Z[config] --> Z1[docker];
    Z --> Z2[envs];
    Z --> Z3[scripts];
    Z --> Z4[secrets];

    Y[logs] --> Y1[build_simulations];
    Y --> Y2[errors];
    Y --> Y3[test_suite];

    A[the_wall_api] --> B[tests];
    A --> C[utils];
    A --> D[logs];
