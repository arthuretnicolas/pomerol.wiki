## Account

### Change password
#### Endpoint
* **URI** : /api/v1/account/password
* **Method** : PUT
* **Credentials** : user
* **Values**
 * old_password: User's current password
 * new_password: User's new password

```javascript
{
  "old_password": "old_password",
  "new_password": "new_password"
}
```

#### Action
Will try to change the current user's password.

#### Response
200 Empty response. --> Improve maybe with current user view.

400 bad request if user password is wrong

```javascript
{
  "error": "bad password"
}
```

### Update current user
#### Endpoint
* **URI** : /api/v1/users/:userId
* **Method** : PUT
* **Credentials** : user
* **Values**
 * first_name: updated first name
 * last_name: updated last name
 * base64_photo_data: encoded profile picture
 * email: updated email

```javascript
{
  "first_name": "new first name",
  "last_name": "new last name",
  "base64_photo_data": "data:image/gif;base64,R0lGODlhAQABAIAAAAUEBAAAACwAAAAAAQABAAACAkQBADs=",
  "email": "newemail@email.com"
}
```

#### Action
Will try to update the current user's informations. There is a unique constraint on email.

#### Response
200 with the current user object