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
- Test Class Runner - grabs flows identified in metadata and runs them.
- Custom Metadata Type
  - TestFlowRun (Api Name of the flow, run as profile)
  - Assertions (done in the flow, store results to a 'results' variable for parsing by the underlying apex)

## Future Enhancements
- UI and tab for managing configuration - ideally, a user can manage all declarative tests in once place.  
   - Create custom metadata records without dealing with clunky UI for creating and managing CMT records.
   - Deploys apex test methods over the tooling api for newly created flows.

- Underlying Apex cleanup - current approach to underlying test structure isn't ideal.
  - Consider depreciating this and replaced with a button that dynamically generates and deploys an apex test class per custom metadata record over the ToolingAPI using the template metadata record.  
  - Class template is provided in custom metadata in this repo.  This template can probably be streamlined so more of the work is offloaded to a helper method that's part of the underlying package.  
- Template class and helper method need to better guarantee running user uniqueness (Username must be unique globally across test and production usernames).
- Add an assert test if flow is active
- Consider returning an sobject with typed properties to the underlying apex class to provide for greater flexibility communicating between flows and the underlying test classes.  
- Sandbox mode (complex logging)
  