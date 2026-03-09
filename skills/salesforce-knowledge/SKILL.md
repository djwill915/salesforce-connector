---
name: salesforce-knowledge
description: >
  This skill should be used when the user asks about "Salesforce", "SOQL queries",
  "Salesforce objects", "CRM records", "accounts", "contacts", "opportunities",
  "leads", "deal pipeline", "fundraising", "target companies", "LPs",
  or needs guidance on Salesforce data structures, query syntax, or
  common CRM workflows. Also triggers when the user wants to interact with
  their Salesforce org.
version: 0.1.0
---

# Salesforce Knowledge

Domain knowledge for working with Salesforce CRM through the salesforce-connector MCP tools.

## Available Tools

Use these MCP tools to interact with the user's Salesforce org:

- **salesforce_query** — Run SOQL queries to find and filter records
- **salesforce_search** — Full-text SOSL search across objects
- **salesforce_describe** — Discover fields and relationships on any object
- **salesforce_list_objects** — List all objects in the org (standard + custom)
- **salesforce_get_record** — Retrieve a single record by ID
- **salesforce_create_record** — Create a new record
- **salesforce_update_record** — Update fields on an existing record
- **salesforce_delete_record** — Soft-delete a record (moves to Recycle Bin)

## Recommended Workflow

1. If unsure what objects exist, start with `salesforce_list_objects`
2. Use `salesforce_describe` to discover field names and types before querying
3. Build SOQL queries using discovered field names
4. For broad searches, use `salesforce_search` (SOSL) rather than SOQL

## SOQL Quick Reference

### Basic query pattern
```
SELECT field1, field2 FROM ObjectName WHERE condition LIMIT n
```

### Common filters
```
WHERE CreatedDate = THIS_YEAR
WHERE Amount > 100000
WHERE StageName = 'Closed Won'
WHERE Name LIKE '%Acme%'
WHERE OwnerId = '005...'
```

### Relationship queries (parent)
```
SELECT Name, Account.Name FROM Contact
```

### Relationship queries (child — subquery)
```
SELECT Name, (SELECT LastName FROM Contacts) FROM Account
```

### Aggregate queries
```
SELECT StageName, COUNT(Id), SUM(Amount) FROM Opportunity GROUP BY StageName
```

### Date literals
`TODAY`, `YESTERDAY`, `THIS_WEEK`, `LAST_WEEK`, `THIS_MONTH`, `LAST_MONTH`, `THIS_QUARTER`, `LAST_QUARTER`, `THIS_YEAR`, `LAST_YEAR`, `LAST_N_DAYS:n`, `NEXT_N_DAYS:n`

## Delta-v Capital Org Context

Delta-v Capital is a growth equity investment firm. This Salesforce org tracks:

### Account (labeled "Company")
Companies are segmented by Record Type:
- **Target Company** (RecordType: `Target Company`, Id: `01280000000BpcqAAC`) — Companies that Delta-v targets for investment. These have proprietary data fields from enrichment sources:
  - LinkedIn fields (prefixed `LinkedIn_`) — e.g., `LinkedIn_Employee_Count__c`
  - Specter fields (prefixed `SP_`) — e.g., `SP_*__c`
  - Pitchbook fields (prefixed `PB_`) — e.g., `PB_*__c`
- **IR & Marketing** (RecordType: `IR & Marketing`, Id: `0122E000001AuUFQA0`) — Potential Limited Partners (LPs) that may invest in Delta-v funds
- **Non-Target Company** (RecordType: `Non-Target Company`, Id: `01280000000BpcvAAC`)

To filter by record type in SOQL:
```
SELECT Id, Name FROM Account WHERE RecordType.Name = 'Target Company'
```

### Deal_Pipeline__c (custom object)
Child records of a Target Company Account. Created when Delta-v identifies an actionable investment opportunity. A company may have multiple Deal Pipeline records over time (e.g., one per year if revisited). If a company has zero Deal Pipeline records, Delta-v has not evaluated an actionable investment opportunity in that company.

### Opportunity (labeled "Fundraising")
Used for LP fundraising, not deal flow. Created when an LP (IR & Marketing account) considers investing in a Delta-v fund or vehicle.

### Deal_Referrals__c (custom object)
Tracks deal referral relationships.

### Activities (Task / Event)
Calls and meetings with target companies are recorded as Tasks or Events linked to the Account.

## Key Objects Reference

| Object | Key Fields | Description |
|--------|-----------|-------------|
| Account | Name, Industry, Type, RecordType | Companies — see record types above |
| Contact | FirstName, LastName, Email, Phone, AccountId | People associated with accounts |
| Deal_Pipeline__c | (use `salesforce_describe` to discover fields) | Investment opportunities in target companies |
| Opportunity | Name, StageName, Amount, CloseDate, AccountId | Fundraising records (LP investments in Delta-v funds) |
| Deal_Referrals__c | (use `salesforce_describe` to discover fields) | Deal referral tracking |
| Task | Subject, Status, Priority, WhoId, WhatId | Calls, to-dos linked to companies |
| Event | Subject, StartDateTime, EndDateTime, WhoId | Meetings linked to companies |

## SOSL Quick Reference

Full-text search across multiple objects:
```
FIND {search term} IN ALL FIELDS RETURNING Account(Id, Name), Contact(Id, Name, Email)
```

Search scope options: `ALL FIELDS`, `NAME FIELDS`, `EMAIL FIELDS`, `PHONE FIELDS`

## Tips

- Custom objects end with `__c` (e.g., `Invoice__c`)
- Custom fields also end with `__c` (e.g., `Custom_Field__c`)
- Relationship fields for custom objects use `__r` (e.g., `Account__r.Name`)
- Record IDs are 15 or 18 characters — both formats work
- SOQL `LIMIT` defaults vary; always include an explicit limit for large objects
- Use `salesforce_describe` to check required fields before creating records

## Additional Resources

- **`references/soql-advanced.md`** — advanced SOQL patterns, polymorphic queries, and performance tips
