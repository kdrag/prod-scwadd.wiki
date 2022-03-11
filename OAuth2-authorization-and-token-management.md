SCWADD dynamically handles bearer tokens for OAuth2-based access. Accordingly, SMD has authorization and token API endpoints per the standard as basic functionality of its role as the authorization server in OAuth2.

## Security Model

When a customer permits a third party to access their data from PG&E’s SMD service, it means that the customer explicitly authorizes that party for a specific scope of data for a specific period of time. If the customer decides to revoke that permission, he/she should be able to do so immediately. PG&E in the role of the data custodian should also be able to revoke data access by the third party globally, or granularly per customer, immediately if it chooses to do so.

Furthermore, if some cybersecurity threat arises, the data custodian, PG&E should be able to act on data access of any third party at any time.

## Authorization Code Grant Flow
----
* Bearer Tokens
* Client Access Token
* Refresh Token
* Access Token
----