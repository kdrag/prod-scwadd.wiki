Most client applications to SMD, including SCWADD, are structured to process authentication and authorization automatically. The two SMD approval testing and its online description instead assume manually driven flow for authorization and data access, and no authentication. Thus while SCWADD already functions automatically for Click-Through flow, approval testing will instead require manual intervention whilst skipping authentication altogether. The reason is to demonstrate to PG&E that the technical contact at the registering third party has the required knowledge to interact with the SMD API and thus focuses effort on the relevant underlying mechanics of authorization and data access.

## Explicit Test Steps for OAuth Test

Here are the steps to take:

After START in the SMD third party registration management dashboard for testing, type into the URL bar of the browser of the same session:

https://api.pge.com/datacustodian/test/oauth/v2/authorize?client_id={issued value}&redirect_uri={callback URI}&response_type=code&scope=1234

The authorization code will be returned as “code=” in the URL field of the browser.

Next, use that code value and from command line, perform WITHIN 60 seconds, the following cURL command:

curl -v –cert /path-to-cert/cert.pem –key /path-to-key/key.pem -X POST -u “{client_id:client_secret}” -d “grant_type=authorization_code” “https://api.pge.com/datacustodian/test/oauth/v2/token?grant_type=authorization_code&code={authcode value}&redirect_uri={callback URI}”

This should return the access token and refresh token to complete the test. This should return the access token and refresh token to complete the test. The client_id is now in active state and so OAuth portion of testing should be in “PASS” status.

## API Connectivity Testing
The connectivity test first requires acquisition of the client_access_token at the test token endpoint. This can be had with the following cURL command:

curl -v –cert /path-to-cert/cert.pem –key /path-to-key/key.pem -X POST -u “{client_id:client_secret}” -d “grant_type=client_credentials” “https://api.pge.com/datacustodian/test/oauth/v2/token”

This will return a response of the form:

{

  “client_access_token”:”4f5f6112-4f69-45ed-997b-6d53d2e39ac6″,

  “token_type”:”Bearer”,

  “expires_in”:3600,

  “scope”:”5+6+7″

}

The client_access_token is then used to obtain data.

curl -v –cert /path-to-cert/cert.pem –key /path-to-key/key.pem -u “{client_id:client_secret}” —header “Accept: application/json” —-header “Authorization: Bearer  {client_access_token} ” -X GET ”https://api.pge.com/GreenButtonConnect/espi/1_1/resource/ReadServiceStatus”

Once this step is performed and data is retrieved successfully, the API Connectivity Test status should transition to “PASS”.

## Details of what’s happening in the SMD Testing
Whereas the authorization code grant flow is automatically processed in SCWADD, SMD testing assumes that the automation is not in place (not built yet), and prescribes step-wise actions to go through the required authorization transactions using OAuth2. This is often a source of confusion, as developers have created automation while testing requires manual intervention. To illustrate, here is an excerpt from the description for the testing:

* Issues a 302 redirect to the <TEST authorizationServerAuthorizationEndpoint> and makes a GET request for the Authorization Code:
* Example, use this link for TESTING ONLY:
* GET https://api.pge.com/datacustodian/test/oauth/v2/authorize?client_id={clientID value in RegistrationMilestones}&redirect_uri={redirect_uri}&scope={scope}&response_type=code
* Example, use this link for PRODUCTION ONLY:
* GET https://sharemydata.pge.com/myAuthorization?client_id={clientID value in RegistrationMilestones}&redirect_uri={redirect_uri}&response_type=code&state={optionalState}
In plain English, what this is saying is for TESTING purposes only, use the authorizationServerAuthorizationEndpoint. This endpoint value is in fact given by (with the required parameters):
* GET https://api.pge.com/datacustodian/test/oauth/v2/authorize?client_id={clientID value in RegistrationMilestones}&redirect_uri={redirect_uri}&scope={scope}&response_type=code

Note the following features of this endpoint value: it is a “…/test/…” endpoint, and the particular service is “/authorize”. The “response_type=code” indicates that the code grant type is Authorization Code. A browser based operation of this URL will return the authorization code as part of its return parameter.

Note also that in automated code scenarios, i.e. in production, the “../authorize” endpoint is NOT used but instead, the following endpoint is applied:
GET https://sharemydata.pge.com/myAuthorization?client_id={clientID value in RegistrationMilestones}&redirect_uri={redirect_uri}&response_type=code&state={optionalState}

While the URL parameters look essentially identical, the base URLs is notably different:

Test: https://api.pge.com/datacustodian/test/oauth/v2/authorize

Prod: https://sharemydata.pge.com/myAuthorization

The Test /authorize endpoint looks very different from the Prod URL. The difference between these two endpoints are related to user interaction, where under Test, one directly interacts with the endpoint to request an authorization code, whereas in Prod, there is an underlying assumption that the flow is fundamentally UI based interaction with the customer browser, and PG&E’s servers carry the customer interaction visually from authentication through to authorization, and internally hit the production /authorize endpoint without need for explicit external interaction. The end result is actually identical: the authorization code is sent back in the response to the GET to respective URL endpoints.

To summarize, Prod implementation includes customer authentication, and automated flow to carry a customer visually through UI interactions to authorization and finally onto authorization code issuance. Test starts at issuance step for the authorization code by directly interacting with the /authorize endpoint explicitly. In Prod, this interaction is handled by PG&E implicitly upon customer completing authorization actions on the UI. SCWADD assumes production interaction.

## Asking for the Access Token using the Authorization Code in SMD testing
The following is an excerpt from the description for the testing. It assumes that the authorization code is in hand based on the above transaction.

* Issues a 302 redirect to the <Redirect URI> that you provided during Registration with the dummy Authorization Code:
* Example: https://thirdparty.com/redirectUrl?authorization_code=7afc7c4f-778a-4ad8-8337-5e19218a2219
* Your Application: Make a POST Request for the Access Token by using the Authorization Code received and calling the <TEST authorizationServerTokenEndpoint>:
* Note: for the Access Token request you must attach your SSL Certificate.
* Example:
* POST: https://api.pge.com/datacustodian/test/oauth/v2/token?grant_type=authorization_code&code={authorizationcode}&redirect_uri={redirect_uri}
* Add basic Authorization header parameter by Base64 encoding “client_ID:client_Secret”
* The header parameter will be in the following format:
* Param name : Authorization
* Param value : Basic “base64encoded string”
* ShareMyData OAuth Test: Responds with a test Access Token:

A successful response will look like this:
----
 “access_token”:” 774ff105-7ad5-40c8-a6ec-f60675dc0e41″

  “expires_in”:”3600″

  “refresh_token”:998c6654-5b3b-4385-af4f-4e5c46c1bb04

  “scope”:”{ScopeString}”

  “resourceURI”:”{ResourceURI}”

  “authorizationURI”:”{AuthorizationURI}”

  “token_type”:”bearer”

----

The first important detail from the above excerpt is “for the Access Token request you must attach your SSL Certificate“. The implication of this statement requires some contextualization.

The testing step to obtain the authorization code uses HTTPS, but this is a server-authenticated secure interaction; it is typically done using the default public certificates available on the browser. This security level is used because in production, authorization code issuance in fact does not require any more than server authentication by default public certificates on the browser.

In contrast, SMD APIs directly related to data access involves frequent use of /token API as an integral part of the security model. Hence it is important to demonstrate that a third party can obtain bearer tokens while using a valid client-side certificate, per TLS1.2 mutually authenticated connection.

Mutual authenticated connection requires that the client-side SSL certificate be presented explicitly on each transaction through an URL endpoint for /token and data access. This SSL certificate needs to be identical with the digital certificate uploaded on the third party portal registration site.

