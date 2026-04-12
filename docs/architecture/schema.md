# Database Schema: Level Up CSU

This document outlines the data structure for the Level Up recreation engagement platform.

## 1. Users Table
*Stores student profiles and cumulative progress.*

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique identifier for the user. |
| `csu_id` | String (Unique) | Student's official university ID. |
| `full_name` | String | User's display name. |
| `total_points` | Integer | Cumulative points earned (Default: 0). |
| `created_at` | Timestamp | Date the account was created. |

## 2. Kiosks Table
*Identifies physical scanning locations in the Rec Center.*

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique identifier for the kiosk. |
| `location_name`| String | Name of the area (e.g., "Weight Room", "Pool"). |
| `qr_uuid` | UUID | The unique ID encoded in the physical QR code. |
| `status` | Boolean | Active or Maintenance mode. |

## 3. Sessions Table
*Tracks check-in/out events and point calculations.*

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique identifier for the session. |
| `user_id` | UUID (FK) | Reference to Users table. |
| `kiosk_id` | UUID (FK) | Reference to Kiosks table. |
| `check_in` | Timestamp | Start of activity. |
| `check_out` | Timestamp | End of activity (Null if active). |
| `points_earned` | Integer | Points awarded for this specific session. |

## 4. Rewards Table
*The catalog of items students can claim.*

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID (PK) | Unique identifier for the reward. |
| `item_name` | String | Name of the prize (e.g., "CSU Fitness Shirt"). |
| `point_cost` | Integer | Number of points required to claim. |
| `inventory` | Integer | Number of items currently available. |

---

## **Logic Requirements**
* **Point Calculation:** Points = (Total Minutes / 10) * 5. 
* **Minimum Threshold:** No points awarded for sessions under 1 minute.
* **Auto-Close:** If a user scans into a second kiosk while a session is open, the system must automatically `check_out` the first session.
