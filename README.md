# Salesforce Connector

Connect Claude to your Salesforce CRM org. Query records, manage data, and explore your Salesforce schema — all through natural conversation.

## What it does

This plugin adds a Salesforce MCP server that lets Claude:

- **Query records** using SOQL (Salesforce Object Query Language)
- **Search** across objects with full-text SOSL search
- **Explore your schema** — list objects, describe fields and relationships
- **Create, update, and delete records** on any standard or custom object

It also includes a Salesforce knowledge skill so Claude understands SOQL syntax, common object structures, and CRM best practices.

## Setup

### 1. Salesforce Credentials

You need a Salesforce username, password, and security token. To get your security token:

1. Log into Salesforce
2. Go to **Settings** → **My Personal Information** → **Reset My Security Token**
3. Check your email for the new token

### 2. Environment Variables

Set these environment variables before using the plugin:

| Variable | Required | Description |
|----------|----------|-------------|
| `SF_USERNAME` | Yes | Your Salesforce username (email) |
| `SF_PASSWORD` | Yes | Your Salesforce password |
| `SF_SECURITY_TOKEN` | Yes | Security token from Salesforce |

### 3. Salesforce API Access

Your Salesforce user profile must have **API Enabled** permission. Most standard profiles include this, but check with your Salesforce admin if you get authentication errors.

## Components

| Component | Name | Purpose |
|-----------|------|---------|
| MCP Server | `salesforce` | Connects to Salesforce REST API via jsforce |
| Skill | `salesforce-knowledge` | SOQL/SOSL reference and CRM domain knowledge |

## MCP Tools

| Tool | Description |
|------|-------------|
| `salesforce_query` | Run SOQL queries |
| `salesforce_search` | SOSL full-text search |
| `salesforce_describe` | Describe an object's fields and relationships |
| `salesforce_list_objects` | List all objects in the org |
| `salesforce_get_record` | Get a record by ID |
| `salesforce_create_record` | Create a new record |
| `salesforce_update_record` | Update an existing record |
| `salesforce_delete_record` | Soft-delete a record |

## Example Usage

Once installed and configured, just ask Claude things like:

- "Show me all opportunities closing this quarter"
- "Find contacts at Acme Corp"
- "Create a new lead for Jane Smith at TechCo"
- "What fields does the Opportunity object have?"
- "Update the stage on opportunity X to Closed Won"
