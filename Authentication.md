## Signup

### Signup with email
#### Endpoint
* **URI** : /api/v1/signup
* **Method** : POST
* **Credentials** : None
* **Values**
 * email : The user's email
 * password : The user's password

```javascript
{
  "email" : "john@doe.com",
  "password" : "superpassword"
}
```

#### Action
Will try to signup the user with the given parameters, and start the session for this user. Relative information of the connected user will be send back.

#### Response
The connected user.

```javascript
{
	"user_id": 2342432,
	"jwt": "supersecuretoken"
}
```
### Signup with Google oAuth
#### Endpoint
* **URI** : /api/v1/auth/google/callback
* **Method** : POST
* **Credentials** : None
* **Values**
 * code : Google access token

```javascript
{
  "code" : "4/kSrPPDXArHKc_CxOycdv5NzU9BC-AE_f"
}
```

#### Action
Will try to signup the user with a google authorization parameters, and start the session for this user. Relative information of the connected user will be send back.

#### Response
The connected user.

```javascript
{
	"user_id": 2342432,
	"jwt": "supersecuretoken"
}
```
## Login & logout

### Login
#### Endpoint
* **URI** : /api/v1/signin
* **Method** : POST
* **Credentials** : None
* **Values**
 * email : The user's email
 * password : The user's password

```javascript
{
  "email" : "john@doe.com",
  "password" : "superpassword"
}
```

#### Action
Will try to login with the given credentials, and start the session for this user. Relative information of the connected user will be send back.

#### Response
The connected user.

```javascript
{
	"user_id": 2342432,
	"jwt": "supersecuretoken"
}
```
### Login with Google oAuth
Same as signup with Google
### Logout
#### Endpoint
* **URI** : /api/v1/signout 
* **Method** : GET
* **Credentials** : None
* **Values** : None

#### Action
Will log out the user if this current user is connect. If not connected, no actions will be performed.

#### Response
No particular data.

```javascript
{
    "ok": true
}
```