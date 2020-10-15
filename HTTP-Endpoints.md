# Authorize
Requests marked with (A) require authorization to execute the proper code.  
The `request header` should contain a key-value pair: `x-auth-token: JWT` where JWT is the JSONWebToken obtained from the `/api/login` endpoint.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 401 | No token provided. | No JWT token found in `x-auth-token` |
| 401 | Invalid token. | The provided token was invalid for some reason |
| 404 | Authorized, but not found. | The JWT is valid, but references an account _id that does not exist |

# /api/account
### /login
POST to `/api/account/login` and send the request body:
```
{ 
  username: U, 
  password: P
}
```
Where **U** is the unique email address associated with the account. And **P** is the unhashed password associated with the target account.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | JSONWebToken is sent in response body |
| 403 | Wrong password. | The wrong password was supplied |
| 404 | Account not found. | No account is found by that email |