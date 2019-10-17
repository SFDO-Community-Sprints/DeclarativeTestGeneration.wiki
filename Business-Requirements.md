This page is for listing the business requirements for the "Declarative Test Generation" idea. 

**Req #1:**
Define the code that lives around the flow

**Req #2:**
We need a custom metadata type, that will have a flow name and a checkbox to indicate if it was deployed (the apex test class) or not.

**Req #3:**
Custom metadata type for assertions, it's a child of that first metadata type.

**Req #4:**
Basic UI, like a button to run through all those metadata types and it creates apex class for all the flows and update that checkbox to indicate that the apex classes were written. 

# Req #5:Implement a test results log.
Where to store it?
* option 1: a custom object and the log will be a record -> limiation: we're not sure if we can save persistent data out of a test class.
* option 2: custom metadata

What should be displayed in 