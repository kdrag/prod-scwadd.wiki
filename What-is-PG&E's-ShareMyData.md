PG&E’s ShareMyData (SMD) service is a big data API service offered by Pacific Gas and Electric Company (PG&E). The SMD service gives access, through a RESTful API service, access to data for the the entire customer base in PG&E’s operating territory.

Crucial to SMD is the concept of customer authorization. Under California Public Utilities Commission (CPUC) Electric Tariff Rule 25, PG&E gives access to customer data to a specific third party only with express authorization from the customer effective for that specific third party. An authorization for PG&E to allow access to a third party to obtain a specific customer’s data thus requires an installation of a business process to effect such a customer permission.

## Scope of SMD
PG&E has deployed residential and commercial smart meters across its service territory. Along with this deployment, a network of meters communicate in a mesh network to bring meter data up through aggregators to meter data head end systems, and subsequently to billing and analysis. A large portion of this data is made available through APIs under the SMD service. As such, the SMD APIs are arranged according to various URL endpoint categories for synchronous and asynchronous data access.

## OAuth2 for SMD
In 2018, PG&E implemented the “Click Through” workflow for SMD. This is an implementation of the authorization grant type under the OAuth2 scheme for SMD, and thus enables an interacting application to gain data access to customer data using OAuth2 workflow.

For details of SMD, please read this section.

