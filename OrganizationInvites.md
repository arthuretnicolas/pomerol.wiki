### Show invite (public)
#### Endpoint
* **URI** : /api/v1/invites/:token
* **Method** : GET
* **Credentials** : no - public
* **Values**
 * token: the invite token sent to the invitee

#### Action
Will try to get the invite by token. Used to display a dedicated page to join the organization following the invite.

#### Response
200 with the current user object

* pending -> never used to create an account
* expired -> younger than seven days
* sender -> the guy who created the invite
* organization_name -> the organization name the user can join with this token

```
{
  "sender": {
    "name": "Nicolas Goumard",
    "email": "nicolas.goumard@gmail.com"
  },
  "pending": true,
  "organization_name": "super orga",
  "expired": false
}
```

400 - the token can't be found in the db

```
{
  "error": "bad token"
}
```