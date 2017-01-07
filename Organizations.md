## Organizations

### Create organization
#### Endpoint
* **URI** : /api/v1/organizations
* **Method** : POST
* **Credentials** : user with a country set
* **Values**
 * name: Organization's name
 * country_id: Organization's country
 * base64_logo_data: Organization's logo encoded in base64
 * address1 (optional) : postal address
 * address2 (optional)
 * zip (optional)
 * city (optional)
 * state (optional)
 * phone (optional) : Organization's phone number

```javascript
{
  "name": "Great company",
  "base64_logo_data": "data:image/gif;base64,R0lGODlhAQABAIAAAAUEBAAAACwAAAAAAQABAAACAkQBADs=",
  "address1": "Rue de la côte",
  "address2": "Batiment 3",
  "zip": "75005",
  "city": "Paris",
  "state": "IDF",
  "country_id": "binary-id",
  "phone": "+33612345678"
}
```

#### Action
Will try to create an organization. Will try to upload logo to s3.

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
  "invites": [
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
  ],
  "id": "binary-id",
  "address1": "Address1",
  "address2": "Address2",
  "city": "Paris",
  "state": "IDF",
  "zip": "75000",
  "country": {
    "name": "Australia",
    "id": "binary-id-dzd"
  },
  "phone": "+33612345678",
  "onboarding": false,
  "currency_code": "EUR",
  "logo_thumb_url": "https://s3.amazonaws.com/pomerol/organizations/51/thumb.png?v=63650491977",
  "logo_large_url": "https://s3.amazonaws.com/pomerol/organizations/51/large.png?v=63650491977"
}
```