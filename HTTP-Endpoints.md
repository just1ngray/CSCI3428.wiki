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
Login and receive a JSONWebToken.  
POST to `/api/account/login` and send the request body:
```
{ 
  username: String, 
  password: String
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | JSONWebToken is sent in response body |
| 403 | Wrong password. | The wrong password was supplied |
| 404 | Account not found. | No account is found by that email |

### /change-credentials/:account_id
Change your account's name, email, or password.  
POST to `/api/account/change-password/:account_id` where `:account_id` is the account _id of the account to be password changed.
Request body:
```
{
  currentPW: String,
  newPW: String | undefined,
  newEmail: String | undefined,
  newName: String | undefined
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | JSONWebToken is sent in response body |
| 400 | X is not a valid Mongo ObjectID | X is not a valid ObjectID |
| 400 | Could not save. E | Could not save due to error message E |
| 403 | Wrong current password. | The wrong password was supplied in the body.currentPW field |
| 404 | Account not found. | No account is found by that _id |

# /api/specialist
### /sign-up
Sign up a new specialist environment.  
POST `/api/specialist/sign-up`  
Request body:
```
{
  email: String,
  password: String,
  name: String
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The specialist account can now be logged into using the provided email/password credentials |
| 400 | Email needs to be unique. | Some account is already registered with that email address |
| 400 | X | Some error X |