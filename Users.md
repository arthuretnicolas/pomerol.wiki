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