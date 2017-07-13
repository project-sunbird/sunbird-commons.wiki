Partners can import their organizations and users into Sunbird using the partner organization and user APIs. The API has the following resources:

* Create Organization
* Update Organization
* Create User
* Update User
* Add Member to Organization
* Remove Member from Organization

### Create Organization

`POST - <BASE_URL>/api/partner-org/v1/create`

Creates a new organization.

**Request**
* `Request Body` - organization details

```javascript
{
  "request":{  
      "orgName": "name of the organization", //required
      "description": "description", //optional
      "externalId": "identifier of the organization in the partner system", // required
      "source": "identifier of the partner", //required
   }
}
```

**Response**
* orgId - Identifier of the created organization

```javascript
{  
   "id":"api.org.create",
   "ver":"1.0",
   "ts":"YYYY-MM-DDThh:mm:ssZ+/-nn.nn",
   "params":{  
      "resmsgid":"",
      "msgid":"",
      "err":"0",
      "status":"SUCCESS",
      "errmsg":"Operation successful"
   },
   "result":{  
        "response": "SUCCESS",
        "orgId": "0122852840502968322"
   },
   "responseCode":"OK"
}
```