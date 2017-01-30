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

### Create a company contact
#### Endpoint
* **URI** : /api/v1/organizations/:id/contacts
* **Method** : POST
* **Credentials** : user member of the org > viewer
* **Values**
 * contact_type: "company"
 * email: Contact's email
 * company_name: create a company for this contact
 * addresses (optional). Array of ContactAddress (address1, address2, city, zip, state, country_code, type {primary postal physical})
 * fields (optional): contact's fields. Array of ContactField (type and value). Type is in primary_phone work_phone mobile_phone home_phone website twitter skype fax.

```
{
	"contact_type": "company",
	"email": "email@email.com",
	"company_name": "comp_name",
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

```
{
  "user_id": "594ffcea-e2e0-4853-9583-85d9ff0c96ef",
  "updated_at": "2017-01-30T10:10:34Z",
  "quotes": [],
  "organization_id": "a240f971-5819-4a23-80c8-83fdd606d8a2",
  "last_name": null,
  "inserted_at": "2017-01-30T10:10:34Z",
  "id": "9d0e79ac-6305-498c-94e0-9a4edd2f1a82",
  "first_name": null,
  "fields": [
    {
      "value": "+32424234",
      "type": "fax",
      "id": "0ad93824-d65a-4fcc-8d91-3a3cff7fb264"
    },
    {
      "value": "+33612345678",
      "type": "mobile_phone",
      "id": "0a08a169-f82f-4f1f-9724-a59b8b6cdf96"
    }
  ],
  "email": "email@email.com",
  "contact_type": "company",
  "company": {
    "name": "comp_name",
    "id": "ad9a60ff-7141-4d4c-9f41-e63642343cff"
  },
  "archived": false,
  "addresses": [
    {
      "zip": "75006",
      "type": "primary",
      "state": "IDF",
      "id": "49e19b9f-e202-4acb-a1fa-4961f43366c6",
      "country": "FRA",
      "city": "Paris",
      "address2": "Bat A",
      "address1": "Rue des canettes"
    }
  ]
}
```