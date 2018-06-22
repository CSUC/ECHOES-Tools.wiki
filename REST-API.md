REST-API
* [Authentication](#authentication)
* [Parser](#parser)
* [Recollect](#recollect)

# Authentication
https://auth0.com/docs/api/authentication
```
{token_type} {token_value}
```

# Parser
|    Header     |           keyword          |               info                  |
|---------------|----------------------------|-------------------------------------|
| Content-Type  | application/json           |  Request Body Responses Media Types | 
|   Accept      | application/json           | Responses Media Types               |
| Authorization | {token_type} {token_value} |              Authentication         |

| Method  | Endpoint  | Query Params | Description  | Secured | Consumes | Produces |
|-------------|-------------|----|--------|-------------|-------------|-------------|
| **GET**  | /parser/user/{user}  | pagesize, page |  | **token** | | application/json |
| **GET**  | /parser/user/{user}/id/{id}  | | | **token** | | application/json |
| **POST**  | /parser/create  | | | **token** | application/json (Parser Request class) | application/json |
| **DELETE**  | /parser/user/{user}/id/{id}/delete  | | | **token** || application/json |
| **GET**  | /parser/user/{user}/id/{id}/download  | |  | **token** |  | application/json |
| **GET**  | /parser/user/{user}/id/{id}/error  | |  | **token** |  | application/json |
| **GET**  | /parser//user/{user}/format/{format}  | pagesize, page | | **token** |  | application/json |
| **GET**  | /parser/user/{user}/method/{method}  | pagesize, page | | **token** |  | application/json |
| **GET**  | /parser/user/{user}/status/{status}  | pagesize, page | | **token** |  | application/json |
| **GET**  | /parser/user/{user}/status/aggregation  | | | **token** |  | application/json |
| **GET**  | /parser/user/{user}/type/{type}  | pagesize, page | | **token** |  | application/json |

## Parser Request class

```
{
    String method,
    String type,
    String format,
    String user,
    String value

}
```

# Recollect
|    Header     |           keyword          |               info                  |
|---------------|----------------------------|-------------------------------------|
| Content-Type  | application/json           |  Request Body Responses Media Types | 
|   Accept      | application/json           | Responses Media Types               |
| Authorization | {token_type} {token_value} |              Authentication         |

| Method  | Endpoint  | Query Params | Description  | Secured | Consumes | Produces |
|-------------|-------------|----|--------|-------------|-------------|-------------|
| **GET**  | /recollect/user/{user}  | pagesize, page |  | **token** | | application/json |
| **GET**  | /recollect/user/{user}/id/{id}  | | | **token** | | application/json |
| **POST**  | /recollect/create  | | | **token** | application/json (Recollect Request class) | application/json |
| **DELETE**  | /recollect/user/{user}/id/{id}/delete  | | | **token** || application/json |
| **GET**  | /recollect/user/{user}/status/{status}  | pagesize, page | | **token** || application/json |
| **GET**  | /recollect/user/{user}/status/aggregation  | | | **token** || application/json |
| **POST**  | /recollect/user/{user}/id/{id}/zip  | | | **token** || application/json |

## Recollect Request class
```
{
    String host,
    String set,
    String metadataPrefix,
    String until,
    String from,
    String granularity,
    JSONObject properties,
    String user
}
```