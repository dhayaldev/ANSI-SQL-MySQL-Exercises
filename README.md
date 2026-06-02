# ANSI SQL Using MySQL Exercises

## Project Overview

This repository contains solutions for **25 ANSI SQL exercises using MySQL** based on an Event Management System database. The project includes database schema creation scripts, sample dataset insertion scripts, and individual SQL query solutions for each exercise.

The exercises cover various SQL concepts including:

* Joins
* Aggregate Functions
* Group By and Having
* Subqueries
* Date Functions
* Data Analysis Queries
* Self Joins
* Reporting Queries
* Event Management Database Operations

---

## Database Schema

The project uses the following tables:

1. Users
2. Events
3. Sessions
4. Registrations
5. Feedback
6. Resources

### Relationships

* One User can organize multiple Events.
* One Event can have multiple Sessions.
* Users can register for Events through Registrations.
* Users can provide Feedback for Events.
* Events can contain multiple Resources.

---

## Project Structure

```text
ANSI-SQL-MYSQL-EXERCISES
│
├── Database
│   ├── 01_create_tables.sql
│   └── 02_insert_sample_data.sql
│
├── Exercises
│   ├── 01_user_upcoming_events.sql
│   ├── 02_top_rated_events.sql
│   ├── 03_inactive_users.sql
│   ├── 04_peak_session_hours.sql
│   ├── 05_most_active_cities.sql
│   ├── 06_event_resource_summary.sql
│   ├── 07_low_feedback_alerts.sql
│   ├── 08_sessions_per_upcoming_event.sql
│   ├── 09_organizer_event_summary.sql
│   ├── 10_feedback_gap.sql
│   ├── 11_daily_new_user_count.sql
│   ├── 12_event_with_maximum_sessions.sql
│   ├── 13_average_rating_per_city.sql
│   ├── 14_most_registered_events.sql
│   ├── 15_event_session_time_conflict.sql
│   ├── 16_unregistered_active_users.sql
│   ├── 17_multi_session_speakers.sql
│   ├── 18_resource_availability_check.sql
│   ├── 19_completed_events_feedback_summary.sql
│   ├── 20_user_engagement_index.sql
│   ├── 21_top_feedback_providers.sql
│   ├── 22_duplicate_registrations_check.sql
│   ├── 23_registration_trends.sql
│   ├── 24_average_session_duration_per_event.sql
│   └── 25_events_without_sessions.sql
│
└── README.md
```

---

## Setup Instructions

### Step 1: Create Database

Execute:

```sql
SOURCE Database/01_create_tables.sql;
```

### Step 2: Insert Sample Data

Execute:

```sql
SOURCE Database/02_insert_sample_data.sql;
```

### Step 3: Run Exercise Queries

Open any SQL file from the Exercises folder and execute it in MySQL Workbench or any MySQL-compatible environment.

---

## Exercise List

| No | Exercise                               |
| -- | -------------------------------------- |
| 1  | User Upcoming Events                   |
| 2  | Top Rated Events                       |
| 3  | Inactive Users                         |
| 4  | Peak Session Hours                     |
| 5  | Most Active Cities                     |
| 6  | Event Resource Summary                 |
| 7  | Low Feedback Alerts                    |
| 8  | Sessions per Upcoming Event            |
| 9  | Organizer Event Summary                |
| 10 | Feedback Gap                           |
| 11 | Daily New User Count                   |
| 12 | Event with Maximum Sessions            |
| 13 | Average Rating per City                |
| 14 | Most Registered Events                 |
| 15 | Event Session Time Conflict            |
| 16 | Unregistered Active Users              |
| 17 | Multi-Session Speakers                 |
| 18 | Resource Availability Check            |
| 19 | Completed Events with Feedback Summary |
| 20 | User Engagement Index                  |
| 21 | Top Feedback Providers                 |
| 22 | Duplicate Registrations Check          |
| 23 | Registration Trends                    |
| 24 | Average Session Duration per Event     |
| 25 | Events Without Sessions                |

---

## Technologies Used

* ANSI SQL
* MySQL
* MySQL Workbench
* Visual Studio Code
* Git
* GitHub

---

## Learning Outcomes

By completing this project, the following SQL concepts are demonstrated:

* Database Design
* Table Creation
* Primary and Foreign Keys
* Data Insertion
* Filtering Records
* Aggregate Functions
* Joins
* Nested Queries
* Date and Time Functions
* Data Analysis Queries
* Reporting and Summary Queries

---

## Author

**Aswin Dhayal S**

B.Tech Information Technology

---

## License

This project is created for educational and learning purposes.
