*The Object-Relational Mapping (ORM) models of **The Wall API** define the structure of the database and the relationships between different objects. This page describes the key database models, their attributes, and how they interact with each other.*  
<br>

## Table of Contents

1. [ORM Models Diagram](#1-orm-models-diagram)  
2. [Models Overview](#2-models-overview)  
   - 2.1 [WallConfig](#21-wallconfig)  
   - 2.2 [WallConfigReference](#22-wallconfigreference)  
   - 2.3 [Wall](#23-wall)  
   - 2.4 [WallProgress](#24-wallprogress)  
3. [Design Reasoning for ORM Architecture](#3-design-reasoning-for-orm-architecture)  
   - 3.1 [Data Integrity & Consistency](#31-data-integrity--consistency)  
   - 3.2 [Uniqueness Constraints](#32-uniqueness-constraints)
   - 3.3 [Efficient Querying & Relationships](#33-efficient-querying--relationships)
   - 3.4 [Scalability & User Isolation](#34-scalability--user-isolation)
   - 3.5 [Status Management for Processing Control](#35-status-management-for-processing-control)
   - 3.6 [Optimized Storage with JSON Fields](#36-optimized-storage-with-json-fields)
<br>

## *1.* ORM Models Diagram

The following diagram illustrates the application's ORM models, their attributes, and how they relate to each other. It shows how users interact with wall configurations, how configurations are used in wall simulations, and how progress is tracked over time.

![ORM Models Diagram](assets/images/diagrams/orm_models.jpg)

[*View full image*](assets/images/diagrams/orm_models.jpg)  
<br>

## *2.* Models Overview

### *2.1.* WallConfig
This model is the foundation for all wall objects and stores the uploaded wall configurations.

#### Attributes:
- `wall_config_hash (CharField)`: Unique hash of the wall configuration.
- `status (CharField)`: Tracks the status of the configuration (`initialized`, `calculated`, `error`, etc.).
- `deletion_initiated (BooleanField)`: Indicates whether deletion has been requested.
- `wall_construction_config (JSONField)`: Stores the actual wall configuration data.
- `date_created (DateTimeField)`: Timestamp for when the configuration was created.  

#### WallConfigStatusEnum:
*Enumeration defining the possible statuses for a `WallConfig`*:
- `initialized`: Created and pending for processing; may be precomputed if it meets ***full-range*** caching criteria.
- `celery_calculation`: The configuration is being processed asynchronously by Celery.
- `error`: A failure occurred during processing, preventing simulation completion.
- `calculated`: Fully computed for the ***full-range*** of all possible `num_crews` values and stored in the DB.
- `partially_calculated`: Processed and stored in the DB for specific `num_crews`, but not precomputed for all possible cases.
- `ready_for_deletion`: Any existing calculations related to the `WallConfig` are aborted, and the object is marked for deletion.

##

### *2.2* WallConfigReference
Tracks user uploads of wall configuration files and links them to a `WallConfig` instance.

#### Behavior:
- *If a different user uploads the same configuration file, a new `WallConfigReference` instance is created, linking to the existing `WallConfig`.*
- *Each user maintains an independent reference (`config_id`) to a `WallConfig`. This allows controlled access while avoiding data duplication.*

#### Attributes:
- `user (ForeignKey)`: The owner of the uploaded file.
- `wall_config (ForeignKey)`: Links to the associated `WallConfig`.
- `config_id (CharField)`: A user-defined identifier for their wall configuration.
- `status (CharField)`: Tracks the processing state (`available`, `sync_calculation`, etc.).
- `date_created (DateTimeField)`: Timestamp for when the file was uploaded.

#### WallConfigReferenceStatusEnum
*Enumeration defining the possible statuses for a `WallConfigReference`*:
- `available`: No calculations are in progress for this reference.
- `celery_calculation`: Processing via Celery is in progress.
- `sync_calculation`: Processing is happening synchronously.

#### Uniqueness Constraint:
- `unique_together`: (user, config_id)

##

### *2.3* Wall
Each `Wall` instance represents a build simulation using a specific `WallConfig`.

#### Attributes:
- `wall_config (ForeignKey)`: Links to the associated `WallConfig`.
- `wall_config_hash (CharField)`: Stores the hash of the used configuration.
- `num_crews (IntegerField)`: Number of crews assigned to the construction.
- `total_ice_amount (BigIntegerField)`: Total ice required for the build.
- `construction_days (IntegerField)`: Number of days required to complete the wall.
- `date_created (DateTimeField)`: Timestamp for when the wall was created.

#### Uniqueness Constraint:
- `unique_together`: (wall_config_hash, num_crews)

##

### *2.4* WallProgress
Stores the daily progress of a `Wall` simulation.

#### Attributes:
- `wall (ForeignKey)`: Links to the related `Wall`.
- `day (IntegerField)`: Day number in the construction timeline.
- `ice_amount_data (JSONField)`: Records the ice used on that day.
- `date_created (DateTimeField)`: Timestamp for when the progress was recorded.  

#### Uniqueness Constraint:
- `unique_together`: (wall, day)

<br>

## *3.* Design Reasoning for ORM Architecture

The architecture of the ORM models is designed to provide:

##

### *3.1* Data Integrity & Consistency  
- `WallConfig` serves as a ***primary reference point***, preventing duplicate configurations.  
- `WallConfigReference` ensures that each user maintains a unique reference to a configuration without creating redundant data.  

🗒️ *This approach minimizes database storage overhead while maintaining individual user access to shared configurations.*

##

### *3.2* Uniqueness Constraints
- To reinforce data integrity, the following uniqueness constraints define strict model relationships, preventing redundancy and conflicts:

  - **WallConfigReference (user, config_id)**  
  🗒️ *This ensures that each user maintains a single reference to a given `WallConfig`, preventing duplicate records under different identifiers.*

  - **Wall (wall_config_hash, num_crews)**  
  🗒️ *This prevents redundant wall simulations for the same configuration and crew count, ensuring efficient storage and retrieval of results.*

  - **WallProgress (wall, day)**  
  🗒️ *This guarantees that each day’s progress for a wall simulation is recorded only once, maintaining consistency in tracking construction progress.*

##

### *3.3* Efficient Querying & Relationships  
- `ForeignKey` relationships optimize data retrieval by allowing efficient joins.  
- Indexing `wall_config_hash` speeds up lookups for configuration-related operations.  

🗒️ *Efficient indexing allows rapid retrieval of wall configurations, ensuring fast user queries.*

##

### *3.4* Scalability & User Isolation  
- Users can independently upload identical configurations without duplicating database entries.
- Queries are restricted to configurations explicitly linked to the requesting user.  

🗒️ *This separation ensures that users can run independent simulations while avoiding unnecessary storage duplication.*

##

### *3.5* Status Management for Processing Control  
- `WallConfig.status` differentiates between ***full-range precomputed*** (`calculated`) configurations and ***on-demand computed*** (`partially_calculated`) configurations.  
  🗒️ *This ensures that reasonable-sized configurations are fully precomputed for immediate availability, while large configurations that are less likely to be queried are processed only when needed, preventing unnecessary storage and computation overhead.*  
  <br>

- `WallConfigReference.status` allows user-specific tracking of calculations, preventing conflicts in shared configurations.  
  🗒️ *This ensures that different users can process the same configuration independently without interfering with each other’s results.*  
  <br>

- Celery processes calculations asynchronously, with ORM status fields `WallConfig.status` and `WallConfigReference.status` tracking progress at both configuration and user levels to ensure seamless task coordination.  
  🗒️ *This structured status flow ensures that the ORM accurately represents computation progress, allowing a consistent transition from initialization to completion while keeping database queries in sync with ongoing processing.*

##

### *3.6* Optimized Storage with JSON Fields  
- `JSONField` in `WallConfig` and `WallProgress` efficiently stores dynamic and computed data.
- Reduces excessive table joins while maintaining flexibility for structured data storage.  

🗒️ *This format allows the system to handle variable-sized wall configurations efficiently, reducing the need for complex relational structures while maintaining query flexibility.*

---

### *Notes*
🗒️ *The **ORM models** are implemented using Django's `models.Model` class.*


---
**Next**:&emsp;&nbsp; [***DRF Configuration***](DRF-Configuration)  
**Back to**: [***Project Folder Structure***](Project-Folder-Structure)  

[*Return to Top*](#)  
[*DTS Index*](Detailed-Technical-Specification)  
[*Home Page*](Home)  

---