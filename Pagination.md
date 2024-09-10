Currently, offset-based pagination is still often used and is also mentioned, for example, in ISO Standard 23029 ([SFTI wiki](https://github.com/swissfintechinnovations/.github/wiki/Best-Practices-ISO-23029)).
However, cursor-based pagination is often more suitable, e.g. in case of rapidly changing data or large datasets.
Therefore SFTI standardizes the **cursor-based pagination** approach in its Common API specifications.
**Common API Specs in general provide the possibility of pagination as soon as there is a list of objects expected as a response.**
The API specification indicates in the description of the endpoints on which objects the pagination is done.

Pagination is usually used if result list is larger than 25-50 entries. Depending on further restrictions like object size or middle ware restrictions pagination can considered earlier. If pagination is used, the **sorting criteria has to be clearly documented**.

## Offset-based pagination
The pagination consists of 3 parts. Firstly, the use of the limit and offset parameters and the pagination attribute in the response of the endpoint definition. Secondly, the definition of the parameters, where limit defines the maximum number of entries returned and offset the number of entries to skip before returning the entries. And thirdly, the response attribute, where references to several important pages (links) are returned. The response of queries can be used to easily navigate to the next (previous, ...) result set.


## Cursor-based pagination
To use cursor-based pagination, the request must be enriched with two parameters which define the pagination properties. First, the `limit` parameter, which defines the number of returned objects. And second, the `cursor` value, which determines the first item to return.  
The paginated response contains a `nextCursor` parameter to indicate the first item on the next page.

The defined cursor selection and sorting criteria is documented in the description of the API specification.

### Expected Behavior
**cursor/nextCursor:**
- If a request is sent without a `cursor`, but with a `limit`, the first entries of the ordered set of results has to be returned. In case that
there are more objects to be returned than defined in the `limit`, a nextCursor has to be provided in the response, pointing to the next
entry in the list, in the form of an opaque string value.
- As soon or as long as there is a `nextCursor` present in the response, this indicated that there are more results left to complete the list.
The endpoint should be called again with `cursor` set to the value received in the previous response in `nextCursor`.
- The `cursor` and `nextCursor` represent a fixed point in an ordered set of results. Even if the `limit` is changed in the subsequent
requests, this only affects the number of items returned, but NOT the first entry of the paginated list. This means, that the result is always
starting with the same result, if the `cursor` is used.
- If there is **no** `nextCursor` present or it is empty, this indicates that the end of the list is reached.

**Limit:**
The `limit` indicates how many items in the requested list should be returned at maximum. As of now, the limit parameter is optional.
However, for performance reasons, clients MAY choose to either make the limit required and/or provide a maximum items limit:
- Required limit:
The client (API exposing party) MAY choose to define that requests of lists MUST include a limit in order to ensure the performance of
endpoints. If the client chooses to require a `limit`, this has to be communicated to the consumer.
If the consumer sends a request without limit, an error `400 - Bad request` should be returned.
- Maximum items:
The client (API exposing party) MAY choose to limit the maximum of items returned in order to ensure the performance of endpoints. This
has to be communicated to the consumer.
If the consumer sends a request with `limit` that exceeds the limit value, an error `400 - Bad request` should be returned,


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
## Cursor-based vs. Offset-based Pagination
![image](https://github.com/user-attachments/assets/190024d1-2447-494c-b2c9-3d984fd85454)
The SFTI decision to use cursor-based pagination is evaluated the following points (also see table above). The focus is set on the most practicable topics of consistency and performance.

**Advantage** of cursor-based pagination:
- Better Performance: Cursor-based paging generally offers better performance, especially with large datasets. The query doesn't need to scan and discard rows; instead, it retrieves results directly starting from the specified cursor.
- Consistency: Cursor-based paging is less prone to inconsistencies when data changes between requests. Since the cursor typically represents a specific item or position in the dataset, it allows for more reliable pagination.
- Scalability: Cursor-based paging scales better with large datasets, making it more suitable for high-traffic applications or systems dealing with large amounts of data.

**Down-sides** compared to offset-based pagination:
- Complexity: Implementing cursor-based pagination can be more complex. Cursors often need to be encoded/decoded and managed carefully, especially if they include multiple fields or are based on non-numeric values (e.g., timestamps).
- Limited Random Access: Cursor-based paging does not allow easy random access to arbitrary pages. Users must navigate sequentially through pages, as there is no direct way to jump to a specific page.
- Stateful Navigation: The client may need to retain cursor information between requests, making the process slightly more complex for the client-side application.

### Miscellaneous
- if one uses a cursor object indicating last and/or next pages, don't use _links parameter to avoid confusion with json+hal content type