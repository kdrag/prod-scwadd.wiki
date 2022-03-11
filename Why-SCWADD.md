SCWADD is an open source (MIT License) code to illustrate basic interaction with the SMD API. Because SMD service is expansive it is difficult to know where to start. SCWADD fills the gap to provide a complete, working sample application for basic SMD API functionality. It is meant to lower the barrier to using SMD APIs.

## Use Cases covered by SCWADD
SCWADD fulfills a limited set of use cases common in the industry for customer data access. These use cases focus in general on data access of electrical energy usage of customers to third parties.

## Basic Features of SCWADD
SCWADD leverages the “Click-Through” workflow of PG&E’s SMD platform, i.e. its OAuth2-based code grant flow for authorization of customer owned data access, with PG&E acting as the data custodian.
SCWADD first directs user to PG&E’s authentication page for SMD, at sharemydata.pge.com/myAuthorazation, so that a user may give data access permission (authorization) for a pre-configured and registered third-party (data access client registered at sharemydata.pge.com/#login).
Upon completion of data access authorization, i.e. user authorizes, and SCWADD completes the OAuth2 authorization code grant flow and acquires the bearer tokens, SCWADD commences electrical energy usage data pull for 12 months of data.
SCWADD then deletes the data access authorization by the user
In the end of the tranaction, SCWADD generates a CSV file for download directly from separately accessible directory
The user energy usage data is accessible by a username/password access to the {Configured SCWADD URL}/output directory