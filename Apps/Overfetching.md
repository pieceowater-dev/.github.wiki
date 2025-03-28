# Overfetching

Overfetching occurs when an application retrieves more data than it actually needs. This often happens in REST APIs where endpoints return fixed data structures, forcing clients to receive unnecessary fields or nested data that are not required for their specific use case.

## Drawbacks of Overfetching
- **Increased Bandwidth Usage**: Unnecessary data increases the payload size, leading to higher bandwidth consumption.
- **Performance Issues**: Processing and transferring extra data can slow down the application, especially on low-bandwidth networks.
- **Complexity in Client Code**: Clients may need to filter out unwanted data, adding unnecessary complexity to the codebase.

## Avoiding Overfetching with GraphQL (GQL)
GraphQL is a query language for APIs that allows clients to request exactly the data they need, and nothing more. This eliminates overfetching by enabling:
- **Precise Data Fetching**: Clients can specify the exact fields and relationships they require in a single query.
- **Single Endpoint**: Unlike REST, GraphQL uses a single endpoint for all queries, reducing the need for multiple requests to fetch related data.
- **Improved Performance**: By fetching only the required data, GraphQL minimizes payload sizes and optimizes network usage.

### Example
In REST:
```json
GET /users/1
{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com",
  "address": {
    "street": "123 Main St",
    "city": "Anytown",
    "zip": "12345"
  }
}
```
If the client only needs the user's name, the extra fields like `email` and `address` are overfetched.

In GraphQL:
```graphql
query {
  user(id: 1) {
    name
  }
}
```
The response will only include the `name` field, avoiding unnecessary data.

By adopting GraphQL, developers can design APIs that are more efficient and tailored to the needs of their clients, effectively addressing the problem of overfetching.
