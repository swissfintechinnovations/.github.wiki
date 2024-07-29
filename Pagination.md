Currently, offset-based pagination is still often used and is also mentioned, for example, in ISO Standard 23029 ([link](https://github.com/swissfintechinnovations/.github/wiki/Best-Practices-ISO-23029)).
However, cursor-based pagination is often more suitable, e.g. in case of rapidly changing data.
Common API uses pagination where it makes sense (large return lists). Depending on the specific situation, offset- or cursor-based pagination.

## Offset-based pagination

```yaml
paths:
  /endpoint:
    get:
      ...
      parameters:
        ...
        - $ref: '#/components/parameters/limit'
        - $ref: '#/components/parameters/offset'
      responses:
        '200':
          ...
          content:
            application/json:
              schema:
                type: object
                properties:
                  ...
                  pagination:
                    $ref: '#/components/schemas/LinksPagination'

components:
  schemas:
    ...
    LinksPagination:
      description: Links returned in the answer of an API call.
      type: object
      properties:
        self:
          type: string
          format: uri
          description: Link to the current result set.
          examples:
            - /spec/api/v1/products?offset=75&limit=25
        first:
          type: string
          format: uri
          description: Link to the first result set.
          examples:
            - /spec/api/v1/products?offset=0&limit=25
        previous:
          type: string
          format: uri
          description: Link to the previous result set.
          examples:
            - /spec/api/v1/products?offset=50&limit=25
        next:
          type: string
          format: uri
          description: Link to the next result set.
          examples:
            - /spec/api/v1/products?offset=100&limit=25
        last:
          type: string
          format: uri
          description: Link to the last result set.
          examples:
            - /spec/api/v1/products?offset=150&limit=25

  parameters:
    ...
    limit:
      in: query
      name: limit
      required: false
      schema:
        type: integer
        format: int32
        minimum: 1
        example: 25
      description: Optional parameter for pagination. Maximum number of entries to be returned.

    offset:
      in: query
      name: offset
      required: false
      schema:
        type: integer
        format: int32
        minimum: 0
        example: 25
      description: Optional parameter for pagination. The number of items to skip before starting to collect the result set.

  
```

To support **offset pagination**:
```
  offset: 
      name: offset
      in: query
      description: Optional parameter for pagination. The number of items to skip before starting to collect the result set.
      required: false
      schema:
        type: integer
        format: int32
        minimum: 0
    limit: 
      name: limit
      in: query
      description: Optional parameter for pagination. Maximum number of entries to be returned.
      required: false
      schema:
        type: integer
        format: int32
        minimum: 1
```

To support **cursor** (id-based) **pagination**:
```
  cursor:
      name: cursor
      in: query
      description: Optional parameter for pagination. An opaque string value used for pagination.
      required: false
      schema:
        type: string
        example: cursorIDxyz
```
A _links section has to be added for cursor pagination and can be added for offset pagination to the response of queries to easily navigate to the next (previous, ...) result set:
```
  Links:
      description: Links (or cursors) returned in the answer of an API call
      type: object
      properties:
        self:
          type: string
          description: Link / cursor to the current result set (based on the submitted pagination approach)
          example: /payment-app/api/v1/accounts/accountIDXY/transactions?offset=75&limit=25
        first:
          type: string
          description: Link / cursor to the first result set (based on the submitted pagination approach)
          example: /payment-app/api/v1/accounts/accountIDXY/transactions?offset=0&limit=25
        previous:
          type: string
          description: Link / cursor to the previous result set (based on the submitted pagination approach)
          example: /payment-app/api/v1/accounts/accountIDXY/transactions?offset=50&limit=25          
        next:
          type: string
          description: Link / cursor to the next result set (based on the submitted pagination approach)
          example: /payment-app/api/v1/accounts/accountIDXY/transactions?offset=100&limit=25          
        last:
          type: string 
          description: Link / cursor to the last result set (based on the submitted pagination approach)
          example: /payment-app/api/v1/accounts/accountIDXY/transactions?offset=150&limit=25
```

### Remarks
- Usually used if result list is larger than e.g. 25/50 (depending on object size, middle ware restrictions, ...)
- If used, the **sorting criteria has to be clearly documented**. Sometimes it could make sense to let them choose the sorting criteria.

## Miscellaneous
- don't use _links parameter to avoid confusion with json+hal content type