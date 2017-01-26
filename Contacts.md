## Contacts

We manage two types of contacts (person & company)

### Create a person contact
#### Endpoint
* **URI** : /api/v1/organizations/:id/contacts
* **Method** : POST
* **Credentials** : user member of the org > viewer
* **Values**
 * contact_type: "person"
 * first_name: Contact's firstname
 * email: Contact's email
 * last_name (optional): Contact's lastname
 * addresses (optional). Array of ContactAddress (address1, address2, city, zip, state, country_code, type {primary postal physical})
 * fields (optional): contact's fields. Array of ContactField (type and value). Type is in primary_phone work_phone mobile_phone home_phone website twitter skype fax.
 * company_name (optional) : create a company for this contact
 * company\_id (optional) : assoc an existing company to this contact. Cannot give company_name & company_id together.

```javascript
{
	"contact_type": "person",
	"first_name": "FN",
	"last_name": "LN",
	"email": "email@email.com",
	"company_name": "Pomerol", # optional. You can also pass down an existing company with "company_id": "23af2844-dfb2-4ec5-988d-1c7289f8a3e1". This ContactCompany must belongs to the organization you are working on.
	"fields": [
		{
			"type": "fax",
			"value": "+32424234"
		},
		{
			"type": "mobile_phone",
			"value": "+33612345678"
		}
	],
	"addresses": [
		{
			"address1": "Rue des canettes",
			"address2": "Bat A",
			"city": "Paris",
			"zip": "75006",
			"state": "IDF",
			"country_code": "FRA",
			"type": "primary"
		}	
	]
}
```

#### Action
Will try to create a contact for the organization.

#### Response
201 The created contact.

```javascript
{
  "user_id": "594ffcea-e2e0-4853-9583-85d9ff0c96ef",
  "updated_at": "2017-01-26T10:26:37Z",
  "quotes": [],
  "organization_id": "a240f971-5819-4a23-80c8-83fdd606d8a2",
  "last_name": "LN",
  "inserted_at": "2017-01-26T10:26:37Z",
  "id": "7aa4879e-6a01-4ffc-8c9d-7c82666f664f",
  "first_name": "FN",
  "fields": [
    {
      "value": "+32424234",
      "type": "fax",
      "id": "9f785387-3771-4ff2-9b0e-566d4a08c8c7"
    },
    {
      "value": "+33612345678",
      "type": "mobile_phone",
      "id": "23af2844-dfb2-4ec5-988d-1c7289f8a3e1"
    }
  ],
  "email": "email@email.com",
  "contact_type": "person",
  "company": {
    "name": "Pomerol",
    "id": "e0ea82af-d3f4-48ea-b65a-ca141736be93"
  },
  "company": {
    "name": "Pomerol",
    "id": "e0ea82af-d3f4-48ea-b65a-ca141736be93"
  },
  "company": null,
  "archived": false,
  "addresses": [
    {
      "zip": "75006",
      "type": "primary",
      "state": "IDF",
      "id": "befa8e9b-84b0-45c2-b13a-abecc47f2287",
      "country": "FRA",
      "city": "Paris",
      "address2": "Bat A",
      "address1": "Rue des canettes"
    }
  ]
}
```