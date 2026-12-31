# Gym Management System

A desktop application for managing a gym's members, trainers, membership plans, classes and equipment. Built with Python, PyQt6 and MySQL.

## Features

- **Dashboard:** total revenue, active and passive member counts, and totals for plans, class types, trainers and equipment
- **Members:** add, delete and search members by name, assign a plan, record the payment type, and switch between active and passive status
- **Trainers:** profile cards with specialty, contact details and hire date
- **Plans:** membership plans with a duration and price
- **Check-in:** look up a member by ID to see their plan, remaining days and whether access is granted, expired or frozen; granted entries are recorded
- **Equipment:** searchable inventory, grouped by item name with total quantities
- **Classes:** class types, a weekly schedule and member enrollments

## Tech Stack

- Python 3
- PyQt6
- MySQL (InnoDB tables and stored procedures)
- mysql-connector-python

## Project Structure

```
.
├── main.py              # Main window, sidebar and page navigation
├── db_manager.py        # GymDatabase class: all database operations
├── setup_database.py    # Creates the database, tables and stored procedures
└── tabs/
    ├── dashboard.py     # Overview cards
    ├── manage.py        # Member and trainer pages
    ├── plans.py         # Membership plans
    ├── checkin.py       # Member access check
    ├── equipments.py    # Equipment inventory
    └── classes.py       # Class types, schedule and enrollments
```

## Installation

You need Python 3 and a running MySQL server.

1. Clone the repository and enter its folder:

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. Install the dependencies:

   ```bash
   pip install PyQt6 mysql-connector-python
   ```

3. Enter your own MySQL username and password in **both** of these places:

   - `DB_CONFIG` in `setup_database.py`
   - the `GymDatabase.__init__` defaults in `db_manager.py`

4. Create the database, tables and stored procedures:

   ```bash
   python setup_database.py
   ```

5. Start the application:

   ```bash
   python main.py
   ```

## Getting Started

The database starts empty, so add records in this order:

1. A membership plan, which is required before adding members
2. Class types, which are used as trainer specialties
3. Trainers and members
4. Schedules, then enrollments

## Database

The `gym_db` database has these tables:

| Table | Purpose |
| --- | --- |
| `members` | Member details and status |
| `plans` | Available membership plans |
| `member_plans` | Plans assigned to members, with start and end dates |
| `payments` | Payment records |
| `trainers` | Trainer details |
| `gym_classes` | Class types |
| `schedules` | Weekly class sessions |
| `enrollments` | Members enrolled in sessions |
| `equipments` | Equipment inventory |
| `check_ins` | Granted check-ins with date and time |

Stored procedures:

- `GetDashboardStats`: dashboard totals
- `GetMemberWithRemaining`: member details with remaining days
- `CheckMemberAccess`: access decision for check-in
