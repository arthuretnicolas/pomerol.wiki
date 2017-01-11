## OrganizationSalesCategories

### Create an organization sales categories
#### Endpoint
* **URI** : /api/v1/organizations/:id/sales-categories
* **Method** : POST
* **Credentials** : user member of the organization with role >= author
* **Values**
 * name: Sales category name. Only one per organization -> cannot have two categories with the same name.
 * organization_tax_rate_id: Tax rate that belongs to the organization
 * description (optional)

```javascript
{
	"name": "Sales",
	"description": "A description of the sales cat",
	"organization_tax_rate_id": "78a9cca7-f3d3-4c8f-bd26-2a2ce3b2b977"
}
```

#### Action
Will try to create an organization sales category. Will set default values for archived and default.

#### Response
201 The created organization sales category.

```javascript
{
  "tax_rate": {
    "tax_rate_percent": 20,
    "organization_id": "b275b8a3-cfbe-43f1-a9ea-7b69d330e9c8",
    "name": "20% TAX",
    "id": "1110a28a-cb32-4bce-87e8-ebd7a54d9c43",
    "default": true,
    "archived": false
  },
  "organization_id": "b275b8a3-cfbe-43f1-a9ea-7b69d330e9c8",
  "name": "Sales 2",
  "id": "9527fb7b-d28a-4428-a178-9f5e65a00887",
  "description": "A description of the sales cat",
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

401 -> User not auth

403 -> User not authorized to create a tax rate

### Update an organization sales category
#### Endpoint
* **URI** : /api/v1/sales-categories/:id
* **Method** : PUT
* **Credentials** : user member of the organization with role >= author
* **Values**
 * name: Sales category name. Only one per organization -> cannot have two categories with the same name.
 * description (optional)
 * organization_tax_rate_id 
 * archived: Soft delete boolean. Cannot archive a default sales category. User must have a default sales category before archiving.
 * default: Organization's default sales category. When set to true, update old default sales category of the organization to set default = false.

```javascript
{
    "name": "Sales 2",
    "description": "A description of the sales cat",
    "organization_tax_rate_id": "1110a28a-cb32-4bce-87e8-ebd7a54d9c43",
    "default": true
}
```

#### Action
Will try to update an organization sales category.

#### Response
200 The updated organization sales category.

```javascript
{
  "tax_rate": {
    "tax_rate_percent": 20,
    "organization_id": "b275b8a3-cfbe-43f1-a9ea-7b69d330e9c8",
    "name": "20% TAX",
    "id": "1110a28a-cb32-4bce-87e8-ebd7a54d9c43",
    "default": true,
    "archived": false
  },
  "organization_id": "b275b8a3-cfbe-43f1-a9ea-7b69d330e9c8",
  "name": "Sales 2",
  "id": "9527fb7b-d28a-4428-a178-9f5e65a00887",
  "description": "A description of the sales cat",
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