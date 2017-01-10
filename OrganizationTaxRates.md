## OrganizationTaxRates

### Create an organization tax rate
#### Endpoint
* **URI** : /api/v1/organizations/:id/tax-rates
* **Method** : POST
* **Credentials** : user member of the organization with role >= author
* **Values**
 * name: Tax name. Only one per organization -> cannot have two taxes with the same name.
 * tax_rate_percent: Tax rate (between 0&100%)

```javascript
{
	"name": "Taxe à 22%",
	"tax_rate_percent": 22
}
```

#### Action
Will try to create an organization tax rate. Will set default values for archived and default.

#### Response
201 The created organization tax rate.

```javascript
{
  "tax_rate_percent": 22,
  "organization_id": "73934fd2-d68a-492f-b76a-3b9232b501e9",
  "name": "Taxe à 22%",
  "id": "64444007-66ec-4ae2-aaef-a7a8afb8d8bc",
  "default": false,
  "archived": false
}
```

422 -> Name already used in the organization

```
{
  "errors": {
    "name": [
      "has already been taken"
    ]
  }
}
```

422 -> tax_rate_percent not between 0-100

```
{
  "errors": {
    "tax_rate_percent": [
      "is invalid"
    ]
  }
}
```

401 -> User not auth

403 -> User not authorized to create a tax rate

### Update an organization tax rate
#### Endpoint
* **URI** : /api/v1/tax-rates/:id
* **Method** : PUT
* **Credentials** : user member of the organization with role >= author
* **Values**
 * name: Tax name. Only one per organization -> cannot have two taxes with the same name.
 * tax_rate_percent: Tax rate (between 0&100%)
 * archived: Soft delete boolean. Cannot archive a default tax rate. User must have a default tax rate before archiving.
 * default: Organization's default tax rate. When set to true, update old default tax rate of the organization to set default = false.

```javascript
{
	"name": "Taxe à 89%",
	"tax_rate_percent": 89,
	"default": true
}
```

#### Action
Will try to update an organization tax rate.

#### Response
200 The updated organization tax rate.

```javascript
{
  "tax_rate_percent": 89,
  "organization_id": "73934fd2-d68a-492f-b76a-3b9232b501e9",
  "name": "Taxe à 89%",
  "id": "a86df7a4-bed2-4cad-97a5-c7993fc4e57d",
  "default": true,
  "archived": false
}
```

422 Updating with an existing name

```
{
  "name": [
    "has already been taken"
  ]
}
```

422 Archiving a default tax rate

```
{
  "archived": [
    "Cannot archive a default tax rate"
  ]
}
```