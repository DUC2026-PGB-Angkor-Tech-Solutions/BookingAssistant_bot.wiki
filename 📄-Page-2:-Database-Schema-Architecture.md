# 📊 Database Schema Architecture

BookingAssistantBot utilizes a highly optimized **PostgreSQL Relational Database Infrastructure**. To enforce data durability and eliminate transactional redundancy, the system architecture separates operational assets from user sessions through a **3-Table Normalized Database Schema**.

---

## 🗂️ Table Specifications

### 1. `rooms` Table
This table acts as the master registry for all physical assets available within the resort.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `room_id` | SERIAL | PRIMARY KEY | Unique automated internal identifier. |
| `room_number` | VARCHAR(10) | UNIQUE, NOT NULL | The public designation number of the room. |
| `room_type` | VARCHAR(50) | NOT NULL | Category classification (`Standard`, `Deluxe`, `VIP`). |
| `price` | NUMERIC(10,2)| NOT NULL | Numerical standard booking rate per night ($ USD). |
| `status` | VARCHAR(20) | DEFAULT 'available' | Current asset state (`available`, `booked`). |

### 2. `users` Table
Caches structural metadata captured from the Telegram API when users interact with the client gateway.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `user_id` | SERIAL | PRIMARY KEY | Unique automated internal customer record number. |
| `telegram_id` | VARCHAR(50) | UNIQUE, NOT NULL | The persistent unique account ID provided by Telegram. |
| `full_name` | VARCHAR(100)| - | Extracted First Name and Last Name of the client. |
| `phone_number` | VARCHAR(20) | - | Contact information (Optional extension field). |

### 3. `bookings` Table
The central junction table that binds rooms and users. It handles transaction ledger recording while preserving transaction histories.

| Column Name | Data Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `booking_id` | SERIAL | PRIMARY KEY | Unique ledger transaction receipt number. |
| `user_id` | INT | FOREIGN KEY | References `users(user_id)` ON DELETE CASCADE. |
| `room_id` | INT | FOREIGN KEY | References `rooms(room_id)` ON DELETE CASCADE. |
| `booking_date`| TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | The exact server timestamp when the booking transaction occurred. |
| `total_amount`| NUMERIC(10,2)| NOT NULL | Calculated transaction value at the time of booking. |
| `payment_status`| VARCHAR(20)| DEFAULT 'pending' | Financial audit state (`pending`, `paid`). |

---

## 💡 Architectural Benefits
1. **Data Longevity:** When a user executes a `Clear` or cancellation, the room status reverts to `available`, but the audit record inside the `bookings` table remains safe, enabling historic reporting.
2. **ACID Compliance & Data Integrity:** Uses database transactions (`db.commit()` and `db.rollback()`) ensuring that if any system failure occurs mid-booking, the database safely rolls back to preserve clean, uncorrupted states.