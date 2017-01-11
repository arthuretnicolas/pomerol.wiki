## NotificationEmails

### Create a notification email

Used to notify someone by email after an action occurs. By default, the author of a quote is alerted when the quote is accepted.

#### Endpoint
* **URI** : /api/v1/organizations/:id/notification-emails
* **Method** : POST
* **Credentials** : user member of the organization with role >= author
* **Values**
 * email: Email of the guy you want to notify per email when an action of type (new-quote accepted-quote) occurs
 * type: new-quote or accepted-quote
* **Constraints**
 * Uniqueness of [organization_id, email, type]. Means that a same email can be used both for new-quote and accepted-quote but not two times for new-quote.

```javascript
{
	"email": "arthur@letresbeau.com",
	"type": "new-quote"
}
```

#### Action
Will try to create a notification email. 

#### Response
201 The created object.

```javascript
{
  "type": "new-quote",
  "organization_id": "8e8e1957-fa09-49c7-9d7e-b34689ec79b6",
  "id": "8f53c8ef-df3f-4ea5-96b9-ab40db31ab3e",
  "email": "arthur@letresbeau.com"
}
```

### Update a notification email

#### Endpoint
* **URI** : /api/v1/notification-emails/:id
* **Method** : PUT
* **Credentials** : user member of the organization with role >= author
* **Values**
 * email: Email of the guy you want to notify per email when an action of type (new-quote accepted-quote) occurs
* **Constraints**
 * Uniqueness of [organization_id, email, type]. Means that a same email can be used both for new-quote and accepted-quote but not two times for new-quote.

```
{
	"email": "arthur@letresbeau.com"
}
```

#### Action
Will try to update a notification email. 

#### Response
201 The updated object.

```javascript
{
  "type": "new-quote",
  "organization_id": "8e8e1957-fa09-49c7-9d7e-b34689ec79b6",
  "id": "7cc467eb-d499-4ec0-84ce-0389db2b452d",
  "email": "arthur@letresbeau.com"
}
```

### Delete a notification email

#### Endpoint
* **URI** : /api/v1/notification-emails/:id
* **Method** : DELETE
* **Credentials** : user member of the organization with role >= author

#### Action
Will try to delete a notification email. 

#### Response
204 empty response.

```javascript
{
  "type": "new-quote",
  "organization_id": "8e8e1957-fa09-49c7-9d7e-b34689ec79b6",
  "id": "7cc467eb-d499-4ec0-84ce-0389db2b452d",
  "email": "arthur@letresbeau.com"
}
```