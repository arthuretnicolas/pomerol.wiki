## Organizations

### Create organization
#### Endpoint
* **URI** : /api/v1/organizations
* **Method** : POST
* **Credentials** : user
* **Values**
 * name: Organization's name
 * country_code: Organization's country (FRA, IRL ...)
 * base64_logo_data (optional): Organization's logo encoded in base64
 * address1 (optional) : postal address
 * address2 (optional)
 * zip (optional)
 * city (optional)
 * state (optional)
 * website (optional)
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
  "country_code": "FRA",
  "phone": "+33612345678",
  "website": "http://www.google.com"
}
```

#### Action
Will try to create an organization. Will set onboarding to false. Will set currency_code, currency_locale, date_format to the defaults of the selected country.
To be updated : Will try to upload logo to s3. No logo is given to the api on creation. Move this to organization update.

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
  "id": "311413f4-c421-4312-8b2d-4f7a6b608fe1",
  "address1": "Address1",
  "address2": "Address2",
  "city": "Paris",
  "state": "IDF",
  "zip": "75000",
  "country": "FRA",
  "phone": "+33612345678",
  "onboarding": false,
  "currency_code": "EUR",
  "currency_locale": "en_US",
  "date_format": "US",
  "website": "http://www.google.com",
  "logo_thumb_url": "https://s3.amazonaws.com/pomerol/organizations/51/thumb.png?v=63650491977",
  "logo_large_url": "https://s3.amazonaws.com/pomerol/organizations/51/large.png?v=63650491977"
}
```