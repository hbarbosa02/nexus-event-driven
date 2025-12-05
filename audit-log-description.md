# Audit Log Retrieval with Filters

## Overview

Endpoint to retrieve the change history (audit log) for a specific object in the system, identified by the combination of table name and record ID. This functionality allows querying all modifications made to a specific resource, facilitating data traceability and auditing.

## Access Control

- **Required Permission**: `ReadChangesToNonUser`
- This permission ensures that only authorized users can access audit logs for objects that do not belong to the user themselves

## Filtering Capabilities

The endpoint supports advanced filters to refine query results:

### 1. User Filter
- Allows filtering changes made by a specific user
- Useful for tracking actions performed by a particular user

### 2. Action Type Filter
- Filters changes by operation type (CREATE, UPDATE, DELETE, etc.)
- Facilitates identifying specific operations in the history

### 3. Date Range Filter
- Allows defining a specific time period for the query
- Supports filters by start date and/or end date
- Useful for temporal analysis and periodic reports

## Use Cases

- **Data Auditing**: Track all changes to a specific record
- **Compliance**: Meet compliance and traceability requirements
- **Debugging**: Identify when and by whom a change was made
- **Temporal Analysis**: Understand the evolution of an object over time
- **Reporting**: Generate audit reports with specific filters

## Usage Example

```http
GET /api/audit-logs/{table}/{recordId}?userId=123&actionType=UPDATE&startDate=2024-01-01&endDate=2024-12-31
```

## Expected Response

Returns a paginated list of changes with detailed information about:
- User who performed the change
- Type of action executed
- Date and time of the change
- Previous and new values (when applicable)
- Additional operation metadata
