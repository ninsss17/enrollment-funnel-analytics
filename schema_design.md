# TechU Database Schema Design

### 1. `users` Table

* `user_id` (INT, Primary Key)
* `account_creation_date` (TIMESTAMP)
* `email_verified` (BOOLEAN)

### 2. `funnel_events` Table

* `event_id` (INT, Primary Key)
* `user_id` (INT, Foreign Key referencing users.user_id)
* `stage_name` (VARCHAR: 'Visitor', 'Account Created', 'Applied', 'Accepted', 'Enrolled')
* `timestamp` (TIMESTAMP)
