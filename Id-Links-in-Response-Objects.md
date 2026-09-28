**Purpose.** Response links document which business identifier returned by one operation can be used as a path parameter of another operation. They make the relations between endpoints explicit, so that API consumers know how to navigate from a list to a single resource or from a newly created resource to its details and status.

**Scope.** Response links are defined as OpenAPI [Link Objects](https://spec.openapis.org/oas/v3.0.3#link-object) in the `links` section of a response. They are part of the API specification only and are **not** returned in the response payload. Hypermedia properties such as `_links` are not used in SFTI Common API payloads (see also [Pagination](https://github.com/swissfintechinnovations/.github/wiki/Pagination)).

## How to Read Links

A link is a statement of the form: *"The value at position X in this response can be used as parameter Y of operation Z."* The API consumer takes the value from the response and builds the next request.

| Field | Meaning |
|-------|---------|
| `operationId` | The operation to be called next. |
| `parameters` | Map of the target's path parameters to the source of their value. |
| `$response.body#/...` | Value taken from the response body. The part after `#` is a JSON Pointer, e.g. `/accounts/0/id` is the `id` of an entry of the `accounts` array. |
| `$request.path.<name>` | Value taken from the path of the request that produced the response. |
| `description` | Explanation and example of the resulting request. |

Links are displayed in [Swagger Editor / Swagger UI](https://editor-next.swagger.io/?url=https://raw.githubusercontent.com/swissfintechinnovations/ca-payment/main/accountAPI.yaml) in the *Links* column of a response. Redocly does not render links; in this case, refer to the YAML files.

### Example: From the account list to a single transaction (Account API)

**Step 1 – Get the list of accounts**

```http
GET /accounts
```
```json
{
  "accounts": [
    {
      "id": "550e8400-e29b-11d4-a716-446655440000",
      "designation": "Private account",
      ...
    }
  ]
}
```

The `200` response of `listAccounts` contains the link `accountTransactions`:
```yaml
operationId: listAccountTransactions
parameters:
  accountId: $response.body#/accounts/0/id
```
Reading: Take the `id` of the selected entry in `accounts` and use it as `accountId` for `listAccountTransactions`. The index `0` stands for any entry.

**Step 2 – Get the transactions of the selected account**

```http
GET /accounts/550e8400-e29b-11d4-a716-446655440000/transactions
```
```json
{
  "iban": "CH5481230000001998736",
  "designation": "Private account",
  "entries": [
    {
      "accountServicerReference": "12345ABC6789",
      "bookingDate": "2026-09-25",
      ...
      "transactions": [
        {
          "accountServicerReference": "TX-0001",
          ...
        }
      ]
    }
  ]
}
```

The `200` response of `listAccountTransactions` contains the link `transactionDetails`:
```yaml
operationId: getAccountTransaction
parameters:
  accountId: $request.path.accountId
  entryId: $response.body#/entries/0/accountServicerReference
```
Reading:
- `accountId` is taken unchanged from the path of the request in step 2.
- `entryId` is the `accountServicerReference` of the selected **entry** (`entries[]`).

> **Note:** The attribute `accountServicerReference` also exists inside `entries[].transactions[]`. It identifies an individual transaction within an entry and must **not** be used as `entryId`.

**Step 3 – Get the details of the selected entry**

```http
GET /accounts/550e8400-e29b-11d4-a716-446655440000/transactions/12345ABC6789
```

---

## Rules for Creating Links

### When to define a link
- A link is defined if a response returns a **business identifier** that is required as a path parameter of another operation, e.g. `accounts[].id` → `accountId`, `entries[].accountServicerReference` → `entryId`, `submissionId` → `submissionId`.
- The identifier must be read from the **response body** (`$response.body#/...`).
- Links target **all operations** that take the identifier as path parameter, i.e. read operations (`GET`) as well as modifying operations (e.g. `DELETE`).
- **Source rule:** Every response that returns a business identifier in its body defines a link to each operation that takes this identifier as path parameter. If an identifier can be obtained from several endpoints (e.g. from a list and from the response of a creation request), each of these responses defines its own link.
- **Coverage rule:** Each business path parameter of an operation is provided by **at least one** link. This makes clear from which endpoint(s) the value originates. If no response returns the identifier, the specification has a gap that must be raised as an issue (a link cannot be defined in this case).

### When not to define a link
- **No pure path links:** A link must take at least one identifier from the response body. A link whose parameters are all taken from the request path (`$request.path.<name>`) is not defined, e.g. from `GET /accounts/{accountId}/balance` to `GET /accounts/{accountId}/transactions`.
  If the response body returns an identifier, the remaining path parameters of the target operation may be taken from the request path in order to build the complete request (see `transactionListDetails` below: `entryId` from the response body, `accountId` from the request path).
- **No links for technical parameters:** No links are defined for pagination (`cursor`, `X-Next-Cursor`), event subscriptions or event notifications.

### How to define a link
- Links are defined as reusable components in `src/components/links/` (one file per link) and referenced via `$ref` in the response. Links are not defined inline.
- A link component can be referenced by several responses, as long as the runtime expression is valid for all of them. If the identifier is located at a different position in the response body (e.g. list vs. single object), a separate link component is required.
- **Lists:** Link Objects cannot address all entries of an array. The expression addresses the first entry (`/0/`) and the description states that it applies to every entry.

### Naming
| Element | Convention | Example |
|---------|------------|---------|
| Link key in the response | camelCase, named after the target | `accountBalance`, `transactionDetails` |
| Link file, source is a single object | camelCase, named after the target | `accountBalance.yaml` |
| Link file, source is a list | camelCase, `<source>List<Target>` | `accountListBalance.yaml` |

If the identifier is read from an array in the response body (runtime expression contains `/0/`), the file name must contain `List` after the source, e.g. `accountListDetails.yaml`, `transactionListDetails.yaml`. This distinguishes list links from links on single objects that point to the same target.

### Description
The description consists of the following parts:
1. What the target operation provides.
2. Which attribute is used as which path parameter.
3. For lists only: `The expression below addresses the first entry; it applies to every entry alike.`
4. An empty line followed by an example request consisting of the HTTP method and the path, using the example values of the referenced schemas (e.g. `GET /accounts/550e8400-e29b-11d4-a716-446655440000/balance`). The HTTP method is always included, since several operations can share the same path (e.g. `GET` and `DELETE /standing-orders/{submissionId}`).

### OAS Specification Response Links
```yaml
# src/components/links/[sourceList][Target].yaml
operationId: [targetOperationId]
description: |
  [What the target operation provides.]
  The `[attribute]` of any entry in the `[array]` array can be used as the `[pathParameter]` path parameter.
  The expression below addresses the first entry; it applies to every entry alike.

  Example: `[HTTP method] [/path/with/example/value]`
parameters:
  [pathParameter]: $response.body#/[array]/0/[attribute]
```

```yaml
# src/[topic]API.yaml
paths:
  /[resources]:
    get:
      ...
      responses:
        '200':
          ...
          content:
            application/json:
              schema:
                ...
          links:
            [linkKey]:
              $ref: ./components/links/[sourceList][Target].yaml
```
Remark: Variables enclosed with [ ] must be named individually in the context. Link files must comply with the yamllint rules of the `.github` repo (no trailing whitespace, newline at end of file).