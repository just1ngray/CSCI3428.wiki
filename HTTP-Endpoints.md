All requests should be directed to port `3385`; since as of #30, `3384` is dedicated to the Next JS server.  
#### Example:
```
import axios from 'axios';
import { useState, useEffect } from 'react';
import serverUrl from './somewhere.js'; // this may be helpful

export default function SomeComponent(...) {
  const [data, setData] = useState(null);
  useEffect(() => {
    axios.get("http://ugdev.cs.smu.ca:3385/api/...", ...) // could be `${serverUrl}/api/...` instead
      .then(res => {
        setData(res.body);
      })
      .catch(err => {...});
  }, []);

  return (
    JSX
  );
}
```

# Authorize
Requests marked with (A) require authorization to execute the proper code.  
The `request header` should contain a key-value pair: `x-auth-token: JWT` where JWT is the JSONWebToken obtained from the `/api/account/login` endpoint.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 401 | No token provided. | No JWT token found in `x-auth-token` |
| 401 | Invalid token. | The provided token was invalid for some reason |
| 404 | Authorized, but not found. | The JWT is valid, but references an account _id that does not exist |

# /api/account
### GET /api/account/contacts (A)
When successful, and array of contacts is returned. Each contact has:  
1. Name (String)
2. Email (String)
3. Account _id (Mongo ID or undefined if no account exists with that email)

### POST /api/account/contact (A)
Add a contact to your contacts.  
Request body:
```
{
  name: String,
  email: String
}
```
Response will either be 200 and the created contact object (including a filled `account` property if applicable), or 400 and an error message.

### DELETE /api/account/contact/:email (A)
Delete a contact to your contacts. Where `:email` in the request URL is the email of the account to be deleted.  
Response will either be 200 and the deleted contact object (including a filled `account` property if applicable), or 400 and an error message.

### GET /api/account/securityquestions/:email
Where :email is the email of the account you are attempting to get the questions.
Response will be 400 if error. Otherwise, expect the response body to have case & spacing sensitive security questions and the account _id.
```
{
  questions: [{ question: String, answer: String }],
  account_id: String
}
```

### POST /api/account/login
Login and receive a JSONWebToken.  
Request body:
```
{ 
  username: String, 
  password: String
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | Response body as { token: JSONWebToken, childType: "specialist" | "student" } |
| 403 | Wrong password. | The wrong password was supplied |
| 404 | Account not found. | No account is found by that email |

### PUT /api/account/change-credentials/:account_id
Change your account's name, email, or password. Where `:account_id` is the account _id of the account to be password changed.  
Request body:
```
{
  currentPW: String | undefined,
  security: [{ question: String, answer: String }] | undefined,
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
| 403 | Not authorized. | The wrong password was supplied in the body.currentPW field or security questions were not verified |
| 404 | Account not found. | No account is found by that _id |

# /api/specialist
### GET /api/specialist/students (A)
Get your managed student accounts.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The student accounts (array) with populated account attributes |
| 400 | X | Some error X |

### POST /api/specialist/sign-up
Sign up a new specialist environment.  
Request body:
```
{
  email: String,
  password: String,
  security: [{ question: String, answer: String }],
  name: String
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The specialist account can now be logged into using the provided email/password credentials |
| 400 | Email needs to be unique. | Some account is already registered with that email address |
| 400 | X | Some error X |

### POST /api/specialist/student (A)
Create a new student account managed by a specialist.  
Request body:
```
{
  name: String,
  email: String, // unique
  password: String | undefined // undefined for default "autismns",
  security: [{ question: String, answer: String }]
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | Student object with a populated account (-password) in response |
| 400 | Duplicate email | When the email provided already exists |
| 400 | X | Some error X when attempting to delete the student and their account |
| 403 | You must be a specialist. | Only specialists can delete students |

### DELETE /api/specialist/student/:student_id (A)
Deletes a student and their account from the authorized specialist's environment. Where `student_id` is the _id of the student document to delete.  
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The student and their associated account have been deleted |
| 400 | X | Some error X when attempting to delete the student and their account |
| 403 | You must be a specialist. | Only specialists can delete students |
| 403 | No permission to delete that student. | You cannot delete a student or their account unless you are their specialist |
| 404 | Student [account] not found. | The student or their account could not be found |

# /api/email
### GET /api/email/:email_id (A)
Gets a single email document. Where `email_id` is the _id of the email to retrieve.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The email document (-bcc, +flags) |
| 400 | Invalid email_id X | The specified email_id is not a Mongo ObjectID |
| 403 | No permission to view. | Your account does not have that email in it's inbox or sent property |
| 404 | Email with _id=X not found. | That email does not exist |

### GET /api/email/inbox (A)
Gets all emails in the account's inbox.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The email document list (-bcc, +flags) |

### GET /api/email/sent (A)
Gets all emails in the account's sent mail.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The email document list (-bcc, +flags) |

### POST /api/email (A)
Send an email.  
Contact information for identifying accounts (to, cc, bcc) is filled as "best" as possible. Here are the ordered rules:
* If `account` is defined, it will fill in missing information
* If `email` is defined, it will attempt to match the address to an existing account and fill the missing information appropriately
* If `email` doesn't match an account, then it will be considered an empty recipient, since there's no account to receive the email  

From information is filled similarly, however the entire field can be left `undefined` to use the authorized account's default `name` and `email` address.  
Request body:
```
{
  subject: String,
  body: String,
  from: { name: String, email: String } | undefined, // undefined for default
  to: [{ name: String | undefined, email: String, account: String | undefined }],
  cc: [{ name: String | undefined, email: String, account: String | undefined  }],
  bcc: [{ name: String | undefined, email: String, account: String | undefined  }]
}
```
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The email document |
| 400 | X | Error X |

### DELETE /api/email/:box/:email_id (A)
Delete an email from an account's 'inbox' | 'sent' (box). Where `box` is either `inbox` or `sent`, and `email_id` is the _id of the email you're deleting.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The email document that was removed from your `box` |
| 400 | Incorrect box parameter. Try either 'inbox' or 'sent'. | Parameter `box` should be either `inbox` or `sent` |
| 400 | Email id parameter is invalid. | `email_id` parameter needs to be a valid Mongo ObjectID |
| 400 | X | Error X |
| 404 | Email doesn't exist in your mailbox. | The supplied email and box combination does not match an email in your account |

### PUT /api/email/flag (A)
Modifies the flags of a given email document (for the account sending the request only).  
Request body:
```
{
  email_id: String,  // the unique MongoID of the email
  modifications: {
    add: [String],   // the flags to add [] if none
    remove: [String] // the flags to remove [] if none
  }
}
```
Note that the remove operation is completed before the add operation. Including `"important"` in the `modifications.add` and `modifications.remove` property will result in `"important"` being saved as a flag. Also note that the `flags` array contains unique entries. All entries are case sensitive.
| Status | Message | Description |
| ------ | ------- | ----------- |
| 200 | Ok. | The new flags |
| 400 | Invalid email_id in body | Email_id must be a string |
| 400 | Invalid flag modifications | Modifications must be of the specification shown above |
| 400 | Error X | Some error X |
| 404 | Email not found | The provided Email_id is not found in the account's inbox or sent mail |