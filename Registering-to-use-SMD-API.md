In order to use the whole set of SMD API, it is necessary for any organization using SCWADD (or their own client application) to register with the SMD service in order to gain any level of access. There are several steps required to obtain the necessary credentials and permissions from PG&E before one can operate SCWADD with SMD. The objective is to obtain valid Client ID and Client Secret, as well as having the SMD system issue the various bearer tokens upon request for data access.

## Register as a Third Party
PG&E requires would be data access external parties to register with PG&E before being allowed to use the SMD API. This registration process begins at the third party portal site. Select the Register link, and it will take you step-by-step through the registration process. This registration process enables PG&E to vet the third party registrant, as well as give it ability to revoke at any time the access granted to SMD APIs.

## User Information Input

The following is a screenshot of the third party registration page for SMD.

![Reg1](https://wordpress.dataxchange.us/wp-content/uploads/2022/03/image.png)
![Reg2](https://wordpress.dataxchange.us/wp-content/uploads/2022/03/image-2.png)

### Type of User:
This field indicates one of four types of roles a third party may take when interacting with SMD API. SCWADD users need to select Standard User type. This type covers energy service providers of all types, including solar, battery, EV, etc.

### Registration Type:
A Stand Alone user is the appropriate selection here. The other types of registration, Primary and Secondary, refer to business partnerships typically under electric demand response programs, and are generally not applicable.

### Company Name:
The legal entity organizational name is expected here. Some prohibited characters exist.

### Display Name:
This field is used as value that PG&E uses to populate drop down selection menus for consumers, in a pick list of third parties to authorize data access. Typically it is the same as the Company Name, but also can be the brand name, or any other unique name that the registrant thinks appropriate to present to the PG&E customer.

### Website:
Reference website URL. PG&E operations may verify the content before granting registrant approvals.

### Segment Served:
Information for statistics, for PG&E to understand the use of the data access. PG&E has different rates, described in tariff documents with CPUC, and they generally categorize those rates to the categories in the segmentation.

### Description of Products and Services Provided:
Freeform entry to describe the business of the registrant.

### Business Contact:
This contact information is used by the PG&E SMD Support team to communicate various matters related to operation of SMD.

### Technical Contact:
This contact information is used by the PG&E SMD Support team to communicate on matters related to technical nature of SMD, including details on software and service updates, bugs, revisions, etc.

### Customer Information:
The choice is given for whether to include Rule24 Data and Actions. Unless you are an organization operating under CPUC Tariff Rule 24 for demand response aggregators, answer No here. Answering Yes will mean that the Rule 24 business team will contact you to vet your registration for validity and fitness to participate in the Rule24 demand response program, with all its rules, regulations, and obligations.

### Commodities:
SMD enables access to either or both Electric and Gas usage, as applicable and relevant. There are a few things to consider regarding Electric and Gas services.

* Electric Service
> * A customer and their energy usage may be from PG&E’s distribution and retail service, or it may be from Community Choice Aggregators, or even from municipal utilities such as in San Jose or Mountain View, etc. In all these cases, PG&E power lines carry the electricity, and as long as the electric meters are PG&E smart meters, SMD can provide data about the usage there. If the electric meters are NOT PG&E, then SMD will not be able to provide usage data for those electric services (e.g. Sacramento SMUD territory)
> * Smart meters are able to provide electric energy usage data every so often, depending on the type of “rate” that the customer is on. A typical residential or small business electric rate measures data at 60 minute intervals, while some residential meters are set at 15 minutes, if they are signed up for demand response programs. A small percentage of smart meter are only read once a day. In contrast, most large commercial services are measured at 15 minute intervals by the smart meter.
Unit of measure (UOM) is Wh, i.e. watt-hour
> * SMD does not provide KVAR data. This is a measure of reactive power, and metered at large commercial locations only.
> * Typical smart meters have 2 channels – one for consumption, and another for generation. Meters at commercial locations can have addition 2 channels of KVAR, but again, these data feeds are not available on SMD.

* Gas Service
> * Similar to electric service, as long as if the gas meter is PG&E, SMD can provide the data. In places such as Alameda, gas is provided by that city with their meters, so while electricity energy usage is available via SMD there, gas is not available there.
> * All gas smart meters at PG&E measure data only once a day.
> * Gas is measured in THERMS.

As a registering third party, one can select either or both of the commodities, but understand that the SMD data feed can only deliver what is actually available as a commodity for that customer. As additional note, Rule24 third parties (if that is selected) are by tariff rules can only access electric commodity data and no gas commodity data.

### Customer Information:
PG&E holds data about the customer in its large store of data; beyond simply the name, address, phone number, the data also include billing history, the rate, energy price, usage, and a variety of other info. The complete set of data available is listed in this document of data elements. The various data elements are categorized into scope blocks, and are registered for access through the selections of this section.

The five selections for customer information indicate the registrant’s preference for the “scope” of data access. The first selection is ALL. The following four are described in further detail below.

* Basic Information
> * Name, Address/location, etc.
* Billing Information
> * Last bill, billing period, etc.
* Account Information
> * Service Agreement info
* Usage Information
> * Energy usage info

### Historical Data:
The amount of historical data to request by a third party can vary from as little as twelve months, all the way to forty eight months. Rule 24 third parties are entitled to 48 months of data automatically, according to the regulatory tariff rules. For general third parties, this item is selectable. SCWADD by design will only pull 12 months of data regardless of what is selected here.

### Request How Often:
This selection is only used for informational purposes by PG&E.

### How Customers Access the Solution:
This selection is only used for informational purposes by PG&E.