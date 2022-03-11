PG&E’s ShareMyData (SMD) platform is the general meter data access service offered by PG&E. SMD is fundamentally an API service – a REST application programming interface (API) that delvers XML files back to the requesting third parties. The data available spans a variety of meter, account, and energy usage data concerning PG&E customers. A central feature of SMD is that the PG&E customer gives permission to access the data to a specific third party, i.e. customers authorize access to their data at PG&E to third parties.

## Authorization is based on customer accounts
PG&E’s SMD manages authorization through its authorization page. It is not necessary to create a customer account on SMD; the SMD system leverages existing account definitions at PG&E, and there are many.

## Type of Accounts Relevant to SMD
----
* Online PGE.COM YourAccount account
> * The credentials for YourAccount needs to be presented to SMD to gain access to the service
> * If a customer does not have a YourAccount account, SMD can use Guest Access. SCWADD defaults to Guest Access, and does not use YourAccount but rather the Service Agreement.
> * Note that YourAccount account may have one or more billing accounts under one YourAccount online account. For example, if a customer pays for two properties, two billing accounts will be made available under YourAccount dashboard view. Each of the address will have service agreement(s) associated with that address.
----
* PG&E Billing Accounts
> * Paper bills correspond to Billing Accounts; these Billing Accounts are shown also on the online YourAccount; a single Billing Account is associated with a single location, and a single billing account for a single location may have one or more Service Agreements, corresponding to, for example electricity and/or gas.
----
* PG&E Service Agreement Account
> * Each individual energy commodity (electricity or gas) have their own PG&E Service Agreement, and each billed address have their own set of Service Agreements. SMD Guest Access input handles single billing accounts, and then customers select the service agreement(s) to authorize for data access.
----

## SMD Authorization Page

Here, the possible service agreements (contracts between customer and PG&E) under a single billing account associated is shown when using Guest Access.