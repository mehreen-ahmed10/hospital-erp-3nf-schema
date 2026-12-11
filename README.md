# Hospital ERP: 3NF Relational Database Schema

Arrowstack Internship, Database Management (SQL) track. **Task 1: 3NF Relational Database Schema Design for Hospital ERP.**

## Files

| File | Purpose |
|------|---------|
| `task1_schema_mysql.sql` | Creates the `hospital_erp` database with 12 normalized tables, primary and foreign keys, CHECK and UNIQUE constraints, and indexes |
| `task1_sample_data_mysql.sql` | Loads sample departments, doctors, patients, rooms, appointments, admissions, prescriptions, bills and payments |

## How to run

Requires MySQL 8.0 or newer. From the `mysql>` prompt:

```sql
SOURCE path/to/task1_schema_mysql.sql;
SOURCE path/to/task1_sample_data_mysql.sql;
SHOW TABLES;
```

The schema script creates the `hospital_erp` database itself.

## Entity-relationship diagram

```mermaid
erDiagram
    DEPARTMENTS ||--o{ DOCTORS : employs
    DEPARTMENTS ||--o{ ROOMS : has
    PATIENTS ||--o{ APPOINTMENTS : books
    DOCTORS ||--o{ APPOINTMENTS : attends
    PATIENTS ||--o{ ADMISSIONS : admitted
    ROOMS ||--o{ ADMISSIONS : hosts
    DOCTORS ||--o{ ADMISSIONS : supervises
    APPOINTMENTS ||--o{ PRESCRIPTIONS : produces
    PRESCRIPTIONS ||--|{ PRESCRIPTION_ITEMS : contains
    MEDICATIONS ||--o{ PRESCRIPTION_ITEMS : listed_in
    PATIENTS ||--o{ BILLS : receives
    BILLS ||--|{ BILL_ITEMS : contains
    BILLS ||--o{ PAYMENTS : settled_by
```

## Normalization (why the schema is in 3NF)

- **1NF:** every column is atomic. A prescription with several medicines is stored as several rows in `prescription_items`, not as a comma-separated list.
- **2NF:** the only composite key, `(prescription_id, medication_id)`, has no partial dependency, because dosage and quantity depend on the full key.
- **3NF:** no non-key column depends on another non-key column:
  - Department names live only in `departments`; doctors and rooms hold just the foreign key.
  - Medication prices live only in `medications`.
  - Bill totals and payment status are not stored. They are derived from `bill_items` and `payments` (Task 2, Q3), so they can never go out of sync.

## Tools

MySQL 8.0, MySQL command-line client
