REST-API
* [Authentication](#authentication)
* [User](#user)

# Authentication
| Method  | Endpoint  | Description  | Secured | Consumes | Produces |
|-------------|-------------|-------------|-------------|-------------|-------------|
| **GET**  | /authentication  | Return User if authenticate else **HTTP 401 UNAUTHORIZED** | **Admin, User** | | application/json |
| **POST**  | /authentication  | Login to the REST API using a JAX-RS 2.0 (Jersey, RESTEasy and Apache CXF). It returns a token, that can be used for future requests. <br> Invalid token will result in **HTTP 401 UNAUTHORIZED**  | | application/json (Credentials class) | application/json |

**Example Request: (POST authentication)**

``` 
curl -X POST 
  http://[host]/v1/authentication \
  -H 'accept: application/json' \
  -H 'content-type: application/json' \
  -d '{
  "username": [username],
  "password": [password]
}'
```

**Example Response:**
``` 
{
    "token_access": <token_access>,
    "token_type": <token_type>
}
```

**Example Request: (GET authentication)**

```
curl -X GET \
  http://[host]/v1/authentication \
  -H 'authorization: [token_type] [token_access]'
```
**Example Response:**

```
{
    "id": [email],
    "uuid": [uuid],
    "password": [password],
    "digest": [MessageDigest],
    "role": [Role.Type],
    "token": [token_access]
}
```

# User
| Method  | Endpoint  | Description  | Secured | Consumes | Produces |
|-------------|-------------|-------------|-------------|-------------|-------------|
| **GET**  | /user  |  | **Admin** |-------------| application/json |
| **GET**  | /user/{id}  | | **Admin, User** | | application/json |
| **POST**  | /user  | | **Admin, User** | application/json (User class) | application/json |
| **PUT**  | /user  | | **Admin** | application/json (User class) | application/json |
| **DELETE**  | /user  | | **Admin** | application/json (User class) | application/json |


**Example Request:**

```
curl -X GET \
  http://[host]/v1/user/ \
  -H 'authorization: [token_type] [token_access]'
```
**Example Response:**
```
[
    {
        "id": [uuid],
        "email": [email],
        "password": [password],
        "digest": [MessageDigest],
        "role": [Role.Type],
        "token": [token_access]
    },
    {
        "id": [uuid],
        "email": [email],
        "password": [password],
        "digest": [MessageDigest],
        "role": [Role.Type],
        "token": [token_access]
    }
]
```

**Example Request:**
```
curl -X GET \
  http://[host]/v1/user/1d6c8bb6-eb91-49d7-bcc2-991965e98225 \
  -H 'authorization: [token_type] [token_access]'
```

**Example Response:**
```
{
    "id": [email],
    "uuid": "1d6c8bb6-eb91-49d7-bcc2-991965e98225",
    "password": [password],
    "digest": [MessageDigest],
    "role": [Role.Type],
    "token": [token_access]
}
```