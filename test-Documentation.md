## 1. Introduction

This document defines the automated testing strategy for the backend of the P2-IOT-Project (Energy Community). Automated tests ensure code quality and reliability, complementing manual tests focused on usability and user experience.

**Important Note:** Automated tests complement, but do not replace, manual testing. Both are essential to ensure product quality.

---

## 2. Testing Strategy Matrix

### Module: Authentication and User Management (Auth Service)

| Functionality | Test Type | Justification | Happy Path | Alternative | Tests |
|--------------|-----------|---------------|------------|-------------|-------|
| **User Creation** | Unit + Scenario | Unit tests validate isolated business logic. Multiple scenarios cover valid values, duplicates, and boundary cases. Critical for system security. | `test_create_user_happy_path`: Creates a user with valid data, verifies assigned ID and persisted data | `test_create_user_duplicate_email_raises_error`: Attempts to create a user with a duplicate email, expects IntegrityError | 4 tests |
| **Password Registration** | Unit + Property | Unit tests verify hashing logic. Property tests guarantee invariants: passwords are never stored in plain text. Fundamental for security. | `test_create_user_happy_path`: Verifies password is hashed correctly | `test_create_user_password_hashing`: Validates bcrypt hash format (`$2b` prefix) | 2 tests |
| **User Retrieval by Email** | Unit + Scenario | Unit tests validate database queries. Scenarios cover user found, user not found, and edge cases. Required for login and search functionality. | `test_get_user_by_email_happy_path`: Retrieves an existing user and verifies correct data | `test_get_user_by_email_not_found`: Searches for a non-existent user, returns `None` without error | 3 tests |
| **User Update** | Unit + Scenario | Unit tests validate database changes. Scenarios cover successful updates, missing users, and preservation of critical fields. | `test_update_user_happy_path`: Updates an existing user and verifies persisted changes | `test_update_nonexistent_user_returns_none`: Attempts to update a non-existent user, returns `None` | 3 tests |
| **Integrity Preservation (ID and Password)** | Property | Property tests verify that critical fields remain unchanged during operations. Ensures data consistency. | `test_create_user_happy_path`: Verifies ID remains unchanged | `test_update_user_preserves_id_and_password`: Validates that ID and password hash remain unchanged after update | 1 test |

**Total Auth Service: 13 tests**

### Module: Energy Data Management (Energy Service)

| Functionality | Test Type | Justification | Happy Path | Alternative | Tests |
|--------------|-----------|---------------|------------|-------------|-------|
| **Energy Data Creation** | Unit + Scenario | Unit tests validate database insertion. Scenarios cover positive values, zero values, and multiple records. Foundation of all operations. | `test_create_energy_data_happy_path`: Creates a record with valid values (25.5 kWh produced, 18.3 consumed) | `test_create_energy_data_with_zero_values`: Creates a record with zero production (valid cloudy day) | 3 tests |
| **Energy Upsert** | Unit + Scenario | Validates insertion of new records and updates to existing ones without duplicates. Critical for data imports. | `test_upsert_insert_happy_path`: Inserts 2 new records, returns count=2 | `test_upsert_update_existing_records`: Updates an existing record by date, verifies no duplicates | 4 tests |
| **Empty Upsert List** | Scenario | Validates that operations with an empty list do not raise errors. Important edge case for robustness. | N/A | `test_upsert_empty_records_list`: Executes upsert with an empty list, returns 0 without error | 1 test |
| **Daily Metrics Calculation** | Unit + Scenario | Unit tests validate mathematical calculations (production, consumption, balance). Scenarios cover existing data, no data, negative balance, and past dates. | `test_get_daily_metrics_happy_path`: Calculates correct metrics (produced=30, consumed=20, balance=10) | `test_get_daily_metrics_no_data_returns_zeros`: No data returns zeros (without error) | 5 tests |
| **Negative Balance** | Scenario + Property | Validates that when consumption exceeds production, balance is negative (valid for consumers). Important business logic. | N/A | `test_get_daily_metrics_negative_net_balance`: Consumption=40, Production=15, Balance=-25 | 1 test |
| **Historical Data** | Scenario | Validates retrieval of past-date data. Important for historical analysis. | N/A | `test_get_daily_metrics_past_date`: Retrieves metrics from 5 days ago correctly | 1 test |
| **Default Date Parameter** | Scenario | Validates that the `target_date` parameter defaults to today. Important for usability. | N/A | `test_get_daily_metrics_default_date_is_today`: Uses today's date when omitted | 1 test |
| **Chart Data** | Unit + Scenario | Unit tests validate time-range queries. Scenarios cover 7-day ranges with data, empty days, and custom ranges. | `test_get_chart_data_happy_path`: Returns 7 days of available data | `test_get_chart_data_empty_days_default_values`: Fills missing days with zeros | 3 tests |
| **Custom Chart Range** | Scenario | Validates support for different ranges (14, 30 days). Important for flexibility. | N/A | `test_get_chart_data_custom_range`: Returns 14 days correctly | 1 test |
| **User Data Isolation** | Integration + Scenario | Validates that each user can only access their own data. Critical for privacy and security. | N/A | `test_energy_data_isolation_between_users`: User1 sees 30 kWh, User2 sees 10 kWh (isolated) | 1 test |

**Total Energy Service: 21 tests**