# Legal Contracts Project Overview

## Purpose
The Legal team would like to track contract work and status in Jira. This will require a two-way sync between the CLM (Contract Lifecycle Management) service and the Jira issue tracking system.

## Goals
### Version 1:
- Create Jira project with necessary custom fields
- Pull contract data from the CLM and create/update Jira issues

### Version 2:

- Receive Jira webhooks to update content in the CLM when changes are made in Jira

### Out of Scope:
- No authorization required (mock project only, not prod)
- No advanced conflict resolution or data validation - CLM is the source of truth

## Components
1. CLM API that supplies contract data and serves as the source of truth.
2. REST Jira integration service that syncs contract data from the CLM to Jira.
3. Jira webhook receiver that listens to Jira events and pushes changes to the CLM.