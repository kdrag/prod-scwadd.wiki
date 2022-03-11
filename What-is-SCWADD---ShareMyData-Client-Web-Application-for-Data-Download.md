SCWADD is a reference web client application to interact with the SMD API. It is primarily a synchronous web client, i.e. it keeps the API connection open until it receives a response from SMD. SMD also has an asynchronous API but that is not implemented (at the moment) on SCWADD.

## SCWADD operates in several phases:

first phase is the customer authentication/authorization
second phase is OAuth token exchange
third phase is data access
fourth phase is authorization cancellation
fifth phase is data storage
SCWADD is written in javascript and uses NodeJS framework.

## Primary Use Case: PG&E Residential Customer Electric Usage Data
SCWADD is a reference application and shows how the most basic interaction works on SMD API. It is therefore not meant as a comprehensive web client to SMD, nor has any features designed to manage the data it downloads from SMD. As such, it is primarily meant to enable data download of one year’s worth of residential electric usage data.

For details of SCWADD, please read this section.