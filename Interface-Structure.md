The API is resource oriented. Resources can be addressed under the API endpoints `https://{provider}/{service-endpoint}` using additional content parameters `{parameters}`

where

> `{provider}`  
is the host of the API, which is not further mentioned

> `{service}`  
has values as consents, payments, bulk-payments, standing-orders, accounts, card-accounts or funds-confirmations, eventually extended by more information on product types and request scope

> `{parameters}`  
are content attributes encoded in JSON

URIs of service endpoints are made up by hyphenated pattern, e.g. /payments/sepa-credit-transfer.

The structure of the request/response is described in the following in the categories

- Path:  
    Attributes encoded in the Path, e.g. “payments/sepa-credit-transfers” for {resource}

- Query Parameters:  
    Attributes added to the path after the ? sign as process steering flags or filtering
    attributes for GET access methods

- Header:  
    Attributes encoded in the http header of request or response

- Request:  
    Attributes within the content parameter set of the request

- Response:  
    Attributes within the content parameter set of the response, defined in JSON

## Location of Message Parameters

    Based on chapter 4.1 "NextGenPSD2 Access to Account Interoperability Framework - Implementation Guidelines V1.3.6".

The API definition follows the REST approach. This approach allows to transport message parameters at different levels:
- message parameters as part of the http level (http header)
- message parameters by defining the resource path (URL path information) with additional query parameters and
- message parameters as part of the http body

The content parameters in the corresponding http body will be encoded in JSON. The following principle is applied when defining the API.

Message parameters as part of the http **header**:
- Definition of the content syntax
- Certificate and Signature Data where needed
- Customer  identification data
- Protocol level data like Request Timestamps or Request/Transaction Identifiers

Message parameters as part of the **path** level:
- All data addressing a resource
  * Provider identification
  * Service identification
  * Payment product identification
  * Account Information subtype identification
  * Resource ID
  * additional information needed to process the request as process steering
  * flags or filtering information

Message parameters as part of the http **body**:
- Business data content,
- Customer authentication data,
- Messaging Information
- Hyperlinks to steer the full counterpart/client – bank process