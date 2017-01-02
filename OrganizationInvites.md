### Create an invitation
#### Endpoint
* **URI** : /api/v1/organizations/:id/invites
* **Method** : POST
* **Credentials** : user must be at least manager of the organization
* **Values**
 * email: the email of the guy you want to invite
 * role: the role you want to give to this guy (viewer author manager admin) 
 * message (optional): the message displayed in the email sent to the invitee to join the organization
* **Roles**
 	* viewer can only access reports
 	* author has access to reports plus the ability to create/edit quotes, templates, contacts but can't send quotes
 	* manager has full access except for billing, user management, and data exports
 	* admin and owner are users with full access

```
{
	"email": "arthur@lemagnifique.com",
	"role": "manager"
}
```
	
#### Action
Will try to create the invitation. Email can be invited once per organization. Transactional email is sent in the locale of the invitation creator.

#### Response
201 with the invitation object

```
{
  "updated_at": "2017-01-02T13:21:00Z",
  "sender": {
    "name": "Nicolas Goumard",
    "id": 1,
    "email": "nicolas.goumard@gmail.com"
  },
  "role": "manager",
  "pending": true,
  "inserted_at": "2017-01-02T13:21:00Z",
  "id": 42,
  "email": "arthur@lemagnifique.com"
}
```

422 - Unprocessable entity

```
{
  "errors": {
    "role": [
      "is invalid"
    ]
  }
}

{
  "errors": {
    "organization_id_email": [
      "has already been taken"
    ]
  }
}
```

### Show invite (public)
#### Endpoint
* **URI** : /api/v1/invites/:token
* **Method** : GET
* **Credentials** : no - public
* **Values**
 * token: the invite token sent to the invitee

#### Action
Will try to get the invitation by token. Used to display a dedicated page to join the organization following the invitation.

#### Response
200 with the current user object

* pending -> never used to create an account
* expired -> less than seven days
* sender -> the guy who created the invitation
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