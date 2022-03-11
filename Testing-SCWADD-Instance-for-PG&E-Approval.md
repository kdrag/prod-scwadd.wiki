Before SCWADD, or any client application can interact with SMD API, that client application must first obtain approval from PG&E. Once approval is given, the application’s clientID and digital certificate is enabled to work on the SMD platform.

The approval is obtained only after completing the prescribed testing regime, and available only after completion of the registration on the SMD third party portal site. The following describes the steps needed to get through the testing using a SCWADD instance.

## Anatomy of SMD Testing of Client Applications
Two sets of generic SMD testing is necessary to get full access to PG&E’s SMD platform. These two tests are the OAuth Test and the API Connectivity Test.

### Why are there two tests?
From a transactional point of view, SMD operates in two distinct phases: Authorization Phase and Data Access Phase. The Authorization Phase refers to the part of the transaction where a customer gives permission to a third party to access their data held at PG&E. The Data Access Phase refers to when the third party actually pulls data from PG&E’s SMD platform.

### Authorization OAuth Testing
This test allows PG&E to evaluate the ability of client applications to properly process the Authorization Code grant flow of OAuth2 implemented for SMD process flow.


![Flow](https://wordpress.dataxchange.us/wp-content/uploads/2022/03/image-7.png)


Portion in YELLOW represents the process flow based on grant type of Authorization Code

The Authorization Code grant type requires that the authorization server of PG&E issue a unique code that the client application, SCWADD, needs to capture, and present to the authorization endpoint within a set expiry time for each and every authorization transaction happening with a particular customer.

In the pre-approval testing by PG&E, the authorization code testing uses mock API endpoints, namely

* TEST authorizationServerAuthorizationEndpoint: https://api.pge.com/datacustodian/test/oauth/v2/authorize
* TEST authorizationServerTokenEndpoint: https://api.pge.com/datacustodian/test/oauth/v2/token

The specific steps to test SCWADD against the test authorization endpoint follows in the Test section.

## Data Access API Connectivity Testing
This test allows PG&E to verify that the client application is properly applying TLS1.2 mutual authenticated connection to interact with SMD on data access.

The purpose of this testing is to show that a client application, SCWADD, can successfully wield the proper bearer token to access the secured API endpoint for a data pull. The particular SMD approval test requires that a client access token be used by the client application, SCWADD, to obtain test data from the following API endpoints:

* https://api.pge.com/GreenButtonConnect/espi/1_1/resource/Authorization
* https://api.pge.com/GreenButtonConnect/espi/1_1/resource/ApplicationInformation/{ApplicationInformationID}

## Articles
----
* 
***
Performing the SMD Test
----