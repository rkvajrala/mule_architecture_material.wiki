## All Interview questions for Mule Developer
1) What you have done in Mulesoft ? 
    - Talk about API,RAML,API Gateway,Policies
    - Talk about System, Process and Experience API
    - Flows
    - Cloud Hub Deployment
    - Dataweave 2.0

1) API VS SOA ?

2) API VS WebService ?

3) API-Led connectivity ?
   - Idea of API-Led connectivity approach is to create a seamless network of applications, data and devices 
     connected with reusable APIs.
   - With this approach in IT architecture rather than connecting assets in point to point, build layers of APIs 
     that are responsible for use APIs and expose each asset as managed API.
   - These reusable APIs fall into three categories.
      - SystemAPI - Core systems of record
      - ProcessAPI - Connecting to single or multiple systems api and aggregate data
      - Experience API -

4) How to define API specification ?
    - RAML 
       - you can define RAML using YAML 1.2 or JSON
       - Tools
            - API Designer
            - API Work Bench
      - https://www.baeldung.com/raml-restful-api-modeling-language-tutorial
  
4) AnyPoint-Platform ?

5) Main components of AnypointPlatform ? 

6) Mule Event vs Mule Message ?

7) Calling Java class in DW ?
   - you import the class and call the methods
       - Static class -> MyUtils::appendRandom("myString")
       - Non Static class -> a: MyClass::new("myString").foo

8) API Life Cycle ?
    - Design - Simulate - feedback - Validate
    - Build - Test
    - Version - Secure - Deploy - manage - Troubleshoot - Scale

9) What is object store and how do you use it ?
    - Store 
    - Retrieve
10) How can you secure API in MuleSoft ?
    - Basic Authentication
    - OAuth 
    - Enforcing ClientId and SecretID
    - Rate Limiting & SLA based
    - IP White listing
    - IP Black listing
    - Message Logging
    - Message Tokenzitaion

10) How to use MUnit ?

11) How to use CICD in developing Mule applications ?
    - Maven 
    - Github
    - Jenkins
    - https://blogs.mulesoft.com/dev/anypoint-platform-dev/how-to-build-continuous-integration-deployment-api-lifecycle/

13) How do you promote code from one environment to another in Mule ?

12) Containerization of Mule Applications

13) Explain Mule exception strategy ?
    - On Error Propagate
    - On Error Continue
    - Mule Error Handler
14) Explain Mule deployment strategy ?

15) Difference between Mule3 and Mule4 ?
    - Exception
       - Simplified exception handling
       - New try scope
    - Dataweave
      - Built in streaming capabilities
      - Data can be read multiple times
      - Calling Static Java functions from Dataweave
      - No need to convert payload to java objects before accessing data
      - Simplified logging 
    - Message level 
       - No inbound and outbound properties, No attachments, Flow and session variables
   
16) How to call Java Code not in the application and its deployment strategy ?

17) How to secure your configurations ?

18) Talk about separating configuration from the applications

19) Difference between URI parameter and Query parameter ?
     - URI Parameter is used to define new resource request path
20) Common functions used in Dataweave 2.0
    - Map - Iterates over items in an array and outputs the results into a new array.
    - MapObject - Iterates over an object using a mapper that acts on keys, values, or indices of that object.
    - Flatten - Turns a nested array (such as [ [1], [2] ]) into a simple array (such as [1, 2]).
    - Reduce - Applies a reduction expression to the elements in an array
    - Pluck - Iterate over each element within <prices/> and returns arrays of their keys, values, and indices.
    - Order By
    - Filter 
    - Format 

21) Difference between map and map objects ?

22) How do you import XML schema ?

23) Rest API best practices ?
     - Datatypes
     - Resource Types
     - Traits
     - Examples
24) Have you added custom policy for API manager ?

25) what is API Auto Discovery ?
     - Add Auto Discovery Configuration in the mule application

26) Tell me about  SEDA (Staged Event Driven Architecture) Queue 

27) Monitoring and alerts in Mule Application

28) Explain Logging in Cloud-Hub and Its limitations ?
29) What kind of information do you log ?
   - Correlation Id
   - Flow Name 
   - Application Name
   - Environment 
   - Log Message
   - Data points
   - Log Location info

30) Mule development best practices ?
    - https://jazzteam.org/en/technical-articles/best-practices-mule-esb/



