> [!IMPORTANT]
> DRAFT: This Wiki page is constantly being expanded
---

The body parameters in JSON encoding are defined in lowerCamelCase syntax.

This also includes acronyms: No uppercase for standard acronyms, even if it may be less readable (e.g. the abbreviation for the International Bank Account Number, which is named iban here).

**_Remark: Naming shall be in accordance with TBG (The Berlin Group) conventions._**

---

## SFTI API Structure
Every SFTI common API specification contains at least the following objects in the defined order. `...` indicates possible locations to extend the API specification. Each specification follows the provided structure:

```
openapi: Major.minor.bugfix
info:
  version: Major.minor.bugfix
  title: string
  description: string or multiline string
  contact:
    email: info@common-api.ch
  license:
    name: Apache 2.0
    url: http://www.apache.org/licenses/LICENSE-2.0.html
servers:
  - url: https://...
externalDocs:
  description: Find out more about SFTI API specifications.
  url: https://www.common-api.ch

basePath: ...

tags:
  - name: string
    description: string.
  - ...

security:
  - OAuth2:
      - read
      - write
      - ...
  ...

paths:
  ...

components:
  # Reusable schemas (data models)
  schemas:
    ...

  # Reusable path, query, header and cookie parameters
  parameters:
    ...

  # Security scheme definitions
  securitySchemes:
    OAuth2:
      ...
    ...

  # Reusable responses, such as 401 Unauthorized or 400 Bad Request
  responses:
    ...

  # Reusable response headers
  headers:
    ...
```

Files are named according to their purpose and ending in `API.yaml`. For example, the SFTI API concering acccounts is therefore named `accountAPI.yaml`.

## OpenAPI
This ruleset ensures compliance to the openAPI specification rules according to the used version within the SFTI API. To cover all rules we use the [predefined rules](https://redocly.com/docs/cli/rules/built-in-rules/) provided by redocly.  

Rules flagged with `error` must be adhered to. Rules flagged with `warn` should be followed as closely as possible.  

#### Special rules
- no-unresolved-refs: `error`  
  Every $ref must exist
- no-unused-components: `warn`  
  All components must be used
- security-defined: `error`  
  Security rules must be defined, either globally or per-operation
- spec: `error`  
  Conform to the declared OpenAPI specification version
- spec-components-invalid-map-name: `error`  
  Use only alphanumeric and basic punctuation as key names in the components section
- spec-strict-refs: `error`  
  Restricts the usage of the $ref keyword.

#### Info
- info-contact: `error`  
  Contact section is defined under info
- info-license: `error`  
  License section is defined under info
- info-license-url: `error`  
  License section contains a url to the license

#### Operations
- operation-2xx-response: `warn`  
  Every operation needs at least one 2xx response
- operation-4xx-response: `warn`  
  Every operation needs at least one 4xx response
- operation-4xx-problem-details-rfc7807: `error`  
  All 4xx responses use RFC7807 format
- operation-description: `warn`  
  Description field is required for every operation
- operation-operationId: `warn`  
  OperationId is required for every operation
- operation-operationId-unique: `error`  
  OperationId must be unique
- operation-operationId-url-safe: `error`  
  OperationIds can only contain characters that are safe to use in URLs
- operation-summary: `error`  
  Summary is required for every operation

#### Parameters
- no-invalid-parameter-examples: `error`  
  Parameter examples must match declared schema types
- operation-parameters-unique: `error`  
  No repeated parameter names within an operation
- parameter-description: `warn`  
  Parameters must all have descriptions
- path-declaration-must-exist: `error`  
  Paths must define template variables where placeholders are needed
- path-not-include-query: `error`  
  No query parameters in path declarations (declare them as parameters with in:
  query)
- path-parameters-defined: `error`  
  Path template variables must be defined as parameters

#### Paths
- no-ambiguous-paths: `warn`  
  No path can match more than one PathItem entry, including template variables
- no-http-verbs-in-paths: `error`  
  Verbs like "get" cannot be used in paths
- no-identical-paths: `error`  
  Paths cannot be identical, including template variables
- no-path-trailing-slash: `error`  
  No trailing slashes on paths
- path-segment-plural: `error`  
  All URL segments in a path must be plural (exceptions can be configured)
- paths-kebab-case: `error`  
  Paths must be in kebab-case format

#### Requests, Responses, and Schemas
- no-enum-type-mismatch: `error`  
  Enum options must match the data type declared in the schema
- no-example-value-and-externalValue: `error`  
  Either the value or externalValue may be present, but not both
- no-invalid-media-type-examples: `error`  
  Example request bodies must match the declared schema
- no-invalid-schema-examples: `error`  
  Schema examples must match declared types
- request-mime-type: `warn`  
  Configure allowed mime types for requests
- response-mime-type: `warn`  
  Configure allowed mime types for responses
- scalar-property-missing-example: `error`  
  All required scalar (non-object) properties must have examples defined

#### Servers
- no-empty-servers: `error`  
  Servers array must be defined
- no-server-example.com: `warn`  
  example.com is not acceptable as a server URL
- no-server-trailing-slash: `error`  
  Server URLs cannot end with a slash (paths usually start with a slash)
- no-server-variables-empty-enum: `error`  
  Require that enum values are set if variables are used in server definition
- no-undefined-server-variable: `error`  
  All variables in server definition must be defined

#### Tags
- operation-singular-tag: `error`  
  Each operation may only have one tag
- operation-tag-defined: `error`  
  Tags can only be used if they are defined at the top level
- tag-description: `warn`  
  Tags must have descriptions
- tags-alphabetical: `error`  
  Tags in the top-level tags section must appear alphabetically