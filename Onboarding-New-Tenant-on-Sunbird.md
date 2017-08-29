Sunbird allows creation and configuration of multiple tenants in a single instance:

- Every tenant will have a unique channel, i.e. all the activities by users belonging to that tenant will be tagged by the tenant's channel id (activities include content creation, content consumption, etc).
- Tenants have the option to setup a custom home page and configure the logo to be displayed for users who login to the tenant.
- Tenants can create multiple sub organisations and add users to those organisations.

> Example: Each state will be a tenant on National Teacher Platform and all schools/institutes in that state will be created as sub-organisations under that tenant.

This wiki page explains the steps needed for partners to create and configure a tenant for themselves on Sunbird.

## Creating Tenant Organization 
A tenant is nothing but a special type of organisation. Tenants can be created using the Create Organization API.

`POST - <BASE_URL>/api/org/v1/create`

Creates a new organization.

**Request**
* `Request Body` - organization details

```javascript
{
  "request":{  
      "orgName": "name of the tenant organization", //required
      "description": "description", //optional
      "isRootOrg": true, //this should be set to true for tenant organisation
      "channel": "channel name of the partner, e.g.: ap", //required and must be unique across all tenants
      "description": "description", //optional
      "contactDetail": [ // required, contact details of the tenant contact person who can be contacted by users belonging to the tenant for any support. multiple contact details can be provided.
        {"phone": "xxxxxxxxxx", "email": "xxx@yyyy.domain"}
      ]
   }
}
```

> **Note**: 
>- **channel** value must be unique and must not contain any special characters and non-english characters.
>- This channel value must be used as the "provider" while creating organizations and users for the tenants
>- The custom home page of the tenant will be available at the path **https://sunbird.url/\<channel>**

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
