## Organizations

### Create organization
#### Endpoint
* **URI** : /api/v1/organizations
* **Method** : POST
* **Credentials** : user
* **Values**
 * name: Organization's name
 * country_id: Organization's country

```javascript
{
  "name": "Great company",
  "country_id": 1
}
```

#### Action
Will try to create an organization.

#### Response
201 The created organization.

```javascript
{
  "name": "Great company",
  "members": [
    {
      "role": "owner",
      "last_name": "MyLastName",
      "inserted_at": "2016-12-29T14:57:38Z",
      "id": 40,
      "first_name": "MyFirstName",
      "email": "my@email.com"
    }
  ],
  "id": 43,
  "country": {
    "name": "Australia",
    "id": 1
  }
}
```