Currently, offset-based pagination is still often used and is also mentioned, for example, in ISO Standard 23029 ([SFTI wiki](https://github.com/swissfintechinnovations/.github/wiki/Best-Practices-ISO-23029)).
However, cursor-based pagination is often more suitable, e.g. in case of rapidly changing data.
**Common API Specs in general provide the possibility of pagination as soon as there is a list of objects expected as a response.**
The Specification indicates in the description of the endpoints on which objects the pagination is done.
Depending on the specific situation Common API uses offset- or cursor-based pagination.

Pagination is usually used if result list is larger than 25-50 entries. Depending on further restrictions like object size or middle ware restrictions pagination can considered earlier. If pagination is used, the **sorting criteria has to be clearly documented**. 

## Offset-based pagination
The pagination consists of 3 parts. Firstly, the use of the limit and offset parameters and the pagination attribute in the response of the endpoint definition. Secondly, the definition of the parameters, where limit defines the maximum number of entries returned and offset the number of entries to skip before returning the entries. And thirdly, the response attribute, where references to several important pages (links) are returned. The response of queries can be used to easily navigate to the next (previous, ...) result set.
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
          example: /spec/api/v1/products?offset=75&limit=25
        first:
          type: string
          format: uri
          description: Link to the first result set.
          example: /spec/api/v1/products?offset=0&limit=25
        previous:
          type: string
          format: uri
          description: Link to the previous result set.
          example: /spec/api/v1/products?offset=50&limit=25
        next:
          type: string
          format: uri
          description: Link to the next result set.
          example: /spec/api/v1/products?offset=100&limit=25
        last:
          type: string
          format: uri
          description: Link to the last result set.
          example: /spec/api/v1/products?offset=150&limit=25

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

## Cursor-based pagination

```yaml
paths:
  /endpoint:
    get:
      ...
      parameters:
        ...
        - $ref: '#/components/parameters/limit'
        - $ref: '#/components/parameters/cursor'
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
      description: Cursor returned in the answer of an API call.
      type: object
      properties:
        self:
          type: string
          format: uri
          description: Cursor to the current result set.
          example: /spec/api/v1/products?cursor=cursorIDjkl
        first:
          type: string
          format: uri
          description: Cursor to the first result set.
          example: /spec/api/v1/products?cursor=cursorIDabc
        previous:
          type: string
          format: uri
          description: Cursor to the previous result set.
          example: /spec/api/v1/products?cursor=cursorIDghi
        next:
          type: string
          format: uri
          description: Cursor to the next result set.
          example: /spec/api/v1/products?cursor=cursorIDmno
        last:
          type: string
          format: uri
          description: Cursor to the last result set.
          example: /spec/api/v1/products?cursor=cursorIDxyz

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

    cursor:
      name: cursor
      in: query
      description: Optional parameter for pagination. An opaque string value used for pagination.
      required: false
      schema:
        type: string
        example: cursorIDxyz
```

### Miscellaneous
- don't use _links parameter to avoid confusion with json+hal content type