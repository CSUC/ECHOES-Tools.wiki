REST-API

# Authentication
| Method  | Endpoint  | Description  |
|-------------|-------------|-------------|
| GET  | /authentication  | Return User if authenticate else **HTTP 401 UNAUTHORIZED** |
| POST  | /authentication  | Login to the REST API using a JAX-RS 2.0 (Jersey, RESTEasy and Apache CXF). It returns a token, that can be used for future requests. <br> Invalid token will result in **HTTP 401 UNAUTHORIZED**  |

**Example Request:**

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
Authorization: Bearer <token>
```

**Example Request:**

```
curl -X GET \
  http://[host]/v1/authentication \
  -H 'authorization: Bearer [token]'
```
**Example Response:**

```
{
"id": [uuid],
"email": [email],
"password": [password],
"digest": [MessageDigest],
"role": [Role.Type]
}
```