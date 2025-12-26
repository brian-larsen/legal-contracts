# Requirements

## Functional Requirements
- CLM must expose the following API methods:
    - GET /contracts
    - GET /contracts/{id}
    - POST /contracts
    - PUT /contracts/{id}


- Jira integration service must
    - Periodically fetch CLM contracts
    - Create a new LEGAL task if none exists for the contract
    - Update an existing task when contract details change

  #### __custom field mappings__
    - Must map the following CLM data fields < - > Jira custom fields
        - CLM.Contract.Id -> Jira.customfield_10039 (Contract ID) [CLM to Jira only]
        - CLM.Contract.Title -> Jira.customfield_10108 (Contract Title) [CLM -> Jira only]
        - CLM.Contract.Counterparty < - > Jira.customfield_10040 (Counterparty) [bidirectional]
        - CLM.Contract.Status < - > Jira.customfield_10041 (Contract Status) [bidirectional]
        - CLM.Contract.EffectiveDate < - > Jira.customfield_10042 (Effective Date) [bidirectional]


- Webhook receiver must
    - Accept Jira issue update events
    - Extract custom field data and propagate changes to the CLM

## Non-Functional Requirements
- Must run locally with Docker and Maven
- Should Implement reasonable logging for API calls and failures
- Should include basic error handling

## Out of Scope
- No persistent storage beyond in-memory or local file
- No user-facing UI