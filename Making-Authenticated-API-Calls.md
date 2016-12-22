After you have made the call to the [login api endpoint](https://github.com/arthuretnicolas/pomerol/wiki/Authentication#example-authentication-endpoint) and retrieved the **`jwt`**, you need to include this token in an Authorization header for requests to any Pomerol API.

The Authorization header should be in the following format:

```HTTP
Authorization: Bearer <token>
```

###Example Request With Authorization Header

```Shell
curl "https://pomerol.io/api/v1/users/" /
    -X GET /
    -H "Accept: application/json" /
    -H "Authorization: Bearer afdahdafkjhsdfgag1434nasdfq93n1krr..."
```
