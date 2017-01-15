## OrganizationItems (To Be Implemented)

### Create an organization item

Used to manage a collection of items sold by an organization. It's used to store and reuse items sold by an organization.

### Create a text-item

#### Endpoint
* **URI** : /api/v1/organizations/:id/items
* **Method** : POST
* **Credentials** : user member of the organization with role >= author
* **Values**
 * type: price-item, **text-item**
 * title: title of the item
 * description (optional): description of the item
 * attachments (optional): list of file attachments

```javascript
{
	"type": "text-item",
	"title": "SUPER TITLE OF THE ITEM",
	"description": "DESCRIPTION OF THE ITEM",
	"attachments": [
		{
			"base64_media_data": "base64data1..."
		},
		{
			"base64_media_data": "base64data2..."
		}
	]
}
```

#### Action
Will try to create an organization text item and upload the attachments to S3. 

#### Response
201 The created organization_item.

* Response without attachments

```javascript
{
  "type": "text-item",
  "title": "dzedz",
  "organization_id": "d6e08449-b449-46da-aec3-f27eb7f389af",
  "id": "7fa94528-100e-4e88-90b7-7afe78009055",
  "description": "desc",
  "attachments": [],
  "archived": false
}
```

* Response with attachments

```
{
  "type": "text-item",
  "title": "dzedz",
  "organization_id": "d6e08449-b449-46da-aec3-f27eb7f389af",
  "id": "b0e698b5-b01a-4329-9b86-d36208698908",
  "description": "desc",
  "attachments": [
    {
      "media_thumb_url": "https://s3.amazonaws.com/pomerol/attachments/aca44588-c4b0-44e4-9eac-e5a44f97681d/thumb.png?v=63651727530",
      "media_large_url": "https://s3.amazonaws.com/pomerol/attachments/aca44588-c4b0-44e4-9eac-e5a44f97681d/large.png?v=63651727530",
      "id": "aca44588-c4b0-44e4-9eac-e5a44f97681d"
    }
  ],
  "archived": false
}

```

### Create a price-item

#### Endpoint
* **URI** : /api/v1/organizations/:id/items
* **Method** : POST
* **Credentials** : user member of the organization with role >= author
* **Values**
 * --- **common fields** ---
 * type: **price-item**, text-item
 * code (required): item code / id
 * title (required): title of the item
 * option_type (required): one of not-optional, optional, multiple-choice. Default value is not-optional
 * tax\_rate\_id (required): one of the organization tax rate
 * sales\_category\_id (required): one of the organization sales category
 * editable_quantity (required) default = false : let the prospect edit the quantity before accepting the quote.
 * discount_percent (optional. default = null) : if you want to set a discount on the item.
 * cost_price (optional. default = null) : if you want to set a cost price to calculate the margin. In cents so integer value.
 * --- **If item is optional** ---
 * selected (required): When the item is optional, do we show the item selected for the prospect. Default is false when option_type is set to optional.
 * --- **If item is not optional** ---
 * --- **If item is multiple-choice** ---
 * I dont know yet how to handle this
 * --- **If you want to set item as subscription based** ---
 * subscription_frequence (integer)
 * subscription_type (week, month, year)
 * subscription_duration (optional integer)
 * --- optional fields ---
 * price_unit (optional): in cents
 * quantity (optional)
 * description (optional): description of the item
 * attachments (optional): list of file attachments

```javascript
{
	"type": "price-item",
	"code": "",
	"title": "SUPER TITLE OF THE ITEM",
	"description": "DESCRIPTION OF THE ITEM",
	"tax_rate_id": "",
	"sales_category_id": "",
	"attachments": [
		{
			"base64_attachment_data": "base64data1..."
		},
		{
			"base64_attachment_data": "base64data2..."
		}
	]
}
```
