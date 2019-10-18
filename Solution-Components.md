### Solution Components

## MVP
- Sample Test Flows
    - Opportunity
       - This test flow creates an opp with Amount "1000" and verifies that the "Opportunity Size" field is set to 
         "Medium" 
       - The test flow is expected to show the error message, because we planted a bug that an opp with "1000" as "Amount" 
         will have the "Opportunity Size" field set to blank instead of "Medium"
    - Test Flow - Account Update Process Builder
      - This test flow verifies that when the Phone field on an account is updated, all linked contacts' Phone fields 
        should be updated with that value.
      - The flow variable result is a formula that the Apex class will read.
- Test Class Generator
- Custom Metadata Type
  - Flow (Name, Built)
  - Assertions (^Flow, Custom assert definition)
- App
    - Build Test from CMT
  - Execute test from apex with TEST keyword?

## Future Enhancements
- Simple Assertions 
- Sandbox mode (complex logging)
  - identified test user (delete where created/modified = testuser)
  - rollback for teardown
    - evaluations stored in heap, rather than assertions (as would be used in test framework)
    - rollback all DML at end of test flow to teardown test data, then write log, evaluations data an persist
  - App
    - Rebuild all tests from CMT
    - Test definition/edit UI
    - Selective test execution
