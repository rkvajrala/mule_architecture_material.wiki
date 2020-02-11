## All Interview questions for Mule Developer
1) What you have done in Mulesoft? 
    - Talk about API, RAML, API Gateway and Policies
    - Talk about System, Process and Experience APIs
    - Flows
    - Cloud Hub Deployment
    - Dataweave 2.0

1) API VS SOA ?

2) API VS WebService ?

3) API-Led connectivity ?
   - Idea of API-Led connectivity approach is to create a seamless network of applications, data and devices 
     connected with reusable APIs.
   - With this approach in IT architecture rather than connecting assets in point to point, build layers of APIs 
     that are responsible to communicate and expose each asset as managed API.
   - These reusable APIs fall into three categories.
      - SystemAPI - Core systems of record
      - ProcessAPI - Connecting to single or multiple systems api and aggregate data
      - Experience API 
   - Exchange for storing, publishing API assets and sharing

5) API Life Cycle ?
    - Design - Simulate - Feedback - Validate
    - Build - Test
    - Version - Secure - Deploy - Manage - Troubleshoot - Scale

4) How to define API specification ?
    - RAML 
       - you can define RAML using YAML 1.2 or JSON
       - Tools
            - API Designer
            - API Work Bench
      - https://www.baeldung.com/raml-restful-api-modeling-language-tutorial 
5) Rest API best practices ?
     - Types
     - Resource Types
     - Traits
     - Examples
11) How can you secure API in MuleSoft ?
    - Basic Authentication
    - OAuth 
    - Enforcing ClientId and SecretID
    - Rate Limiting & SLA based
    - IP White listing
    - IP Black listing
    - Message Logging
    - Message Tokenzitaion
12) How to define alerts in API Manager ?
13) What is the purpose of APIKIT Router ?

    The APIkit router is a key message processor that validates requests against the RAML definition, enriches 
    messages, for example by adding default values to the messages, and routes requests to a flow. "Bad request" 
    is returned if the request is invalid, for example, and "Not implemented" is returned if the RAML resource 
    that you request is not associated with a flow.

  
6) AnyPoint-Platform - MuleSoft hosted cloud implementation

7) Main components of AnypointPlatform ? 
     - Design Center
       - API Designer
       - Flow Designer
     - Exchange 
         - Discover
         - Share Reuseable API
         - Documentation 
     - Management Center
        - Access Management
        - Runtime Manager
        - API Manager
           - API Gateway
           - Policies
        - Visualizer
        - Monitoring & Alerts
      
8) Mule Event vs Mule Message ?

9) Calling Java class in DW ?
   - you import the class and call the methods
       - Static class -> MyUtils::appendRandom("myString")
       - Non Static class -> a: MyClass::new("myString").foo

10) What is object store and how do you use it ?
   - Is an object store which allows you to store key value pairs 
      - Synchronization information like watermarks
      - Temporary access tokens
      - State across cluster nodes
      - Until Success to store all messages
      - Cache Module stores cached data  
   - Operations 
       - Store 
       - Retrieve
       - https://blogs.mulesoft.com/dev/anypoint-platform-dev/new-mule-4-objectstore-connector/
   - Limitations
       - Serialize of complex objects

12) How to use MUnit ?

13) How to use CICD in developing Mule applications ?
    - Maven 
    - Github
    - Jenkins
    - https://blogs.mulesoft.com/dev/anypoint-platform-dev/how-to-build-continuous-integration-deployment-api-lifecycle/

14) How do you promote code from one environment to another in Mule ?

15) Containerization of Mule Applications

16) Explain Mule exception strategy ?
    - On Error Propagate
    - On Error Continue
    - Global Error Handler
    - Mule Error Handler

17) Explain Mule deployment strategy ?

18) Difference between Mule3 and Mule4 ?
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
    - https://www.vanrish.com/blog/2019/01/11/mule-4-ease-your-integration-challenges/
   
19) How to call Java Code not in the application and its deployment strategy ?

20) How to secure your configurations ?
- https://dzone.com/articles/securing-configuration-properties


21) Talk about separating configuration from the applications

22) Difference between URI parameter and Query parameter ?
     - URI Parameter is used to define new resource request path
23) Common functions used in Dataweave 2.0
    - Map - Iterates over items in an array and outputs the results into a new array.
    - MapObject - Iterates over an object using a mapper that acts on keys, values, or indices of that object.
    - Flatten - Turns a nested array (such as [ [1], [2] ]) into a simple array (such as [1, 2]).
    - Reduce - Applies a reduction expression to the elements in an array
    - Pluck - Iterate over each element within <prices/> and returns arrays of their keys, values, and indices.
    - Order By
    - Filter 
    - Format 

24) Difference between map and map objects ?

25) How do you import XML schema ?

27) Have you added custom policy for API manager ?

28) what is API Auto Discovery ?
     - Add Auto Discovery Configuration in the mule application

29) Tell me about  SEDA (Staged Event Driven Architecture) Queue 

30) Monitoring and alerts in Mule Application
   - https://docs.mulesoft.com/runtime-manager/alerts-on-runtime-manager

31) Explain Logging in Cloud-Hub and Its limitations ?
32) What kind of information do you log ?
   - Correlation Id
   - Flow Name 
   - Application Name
   - Environment 
   - Log Message
   - Data points
   - Log Location info
   - https://www.avioconsulting.com/blog/mule-cloudhub-logging-custom-logger-and-elk

33) Mule development best practices ?
    - https://jazzteam.org/en/technical-articles/best-practices-mule-esb/
    - https://docs.mulesoft.com/mule-runtime/4.2/common-dev-strategies

34) Explain retry mechanism in Mule ?
   - UnitlSuccessful 
   - Reconnection strategy in Connector
   - https://www.mulesoft.com/exchange/org.mule.examples/retry-mechanism-example/

36) Difference between Server group and Cluster group ?
   - Both cases mule instances running on multiple nodes
   - In Server groups where applications are isolated and in case of Cluster groups applications share information and synchronization information   

37) How to improve performance of Mule Applications ?

38) List all connectors used far ?
### - HTTP Connector   
  - Http Request
       - Authorization
          - NTLM 
          - OAuth
          - Basic Authentication
          - Digest 
       - Add Parameters in addition to Body
          - URI Parameters,Query Parameters, Headers etc
       - Stream Strategy 
         - Request level 
         - Response level
       - https://docs.mulesoft.com/connectors/http/http-request-ref 
  - HTTP Listner
     - HOST,PORT,BASEPATH
       - https://docs.mulesoft.com/connectors/http/http-listener-ref
  - HTTPS Listner
     - HOST,PORT,BASEPATH,Protocol,TLS:Context
       
  ### - VM Connect
  ### - Database connector
    - WebService Connector
    - SFTP connector
    - Sales force connector
    - Object store connector
       - https://docs.mulesoft.com/connectors/object-store/object-store-connector   

39) How to setup SSL Certificates in Mule Cloud Hub ?

40) Trouble shootings Cloud hub applications ? 
     
41) How to Cache most frequently used data  ?
   - Cache payload of entire API using APOI Policies
   - Cache only specific information using Object Store or in memory
42) Testing Cloud Hub VPC connection 
    - https://help.mulesoft.com/s/article/Testing-Mulesoft-Cloudhub-VPC-Connection
43) How to set up https endpoint in Mule Application?

44) Tell me about Batch Processing?
    
    - Load, Dispatch, Process, and OnComplete
    - Batch Step 
        - Acceptance Filter
           - Where Order greater than 500 dollars
        - Acceptance Policy
           - Only Failure 
           - No Failures
           - ALL
   
        - MAx failed records > certain value, you can stop processing
   
  - Error handling in Batch job
      - https://apisero.com/tech-tutorials/f/error-handling-of-batch-jobs-in-mule-4


 



