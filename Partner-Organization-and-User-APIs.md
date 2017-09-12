Partners can import their organizations and users into Sunbird using the partner organization and user APIs. The API has the following resources:

* [Create Organization](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#create-organization)
* [Update Organization](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#update-organization)
* [Create User](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#create-user)
* [Update User](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#update-user)
* [Add Member to Organization](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#add-member)
* [Remove Member from Organization](https://github.com/project-sunbird/sunbird-commons/wiki/Partner-Organization-and-User-APIs#remove-member)

### Create Organization

`POST - <BASE_URL>/api/org/v1/create`

Creates a new organization.

**Request**
* `Request Body` - organization details

```javascript
{
  "request":{  
      "orgName": "name of the organization", //required
      "description": "description", //optional
      "externalId": "identifier of the organization in the partner system", // required
      "provider": "channel of the tenant to which the organization belongs to, e.g.: ap", //required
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

### Update Organization

`PATCH - <BASE_URL>/api/org/v1/update`

Updates an existing organization.

**Request**
* `Request Body` - organization details

```javascript
{
  "request":{  
      "externalId": "identifier of the organization in the partner system", // required
      "provider": "channel of the tenant to which the organization belongs to, e.g.: ap", //required
      "orgName": "name of the organization", //optional
      "description": "description", //optional
   }
}
```

**Response**

```javascript
{  
   "id":"api.org.update",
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
        "response": "SUCCESS"
   },
   "responseCode":"OK"
}
```

### Create User

`POST - <BASE_URL>/api/user/v1/create`

Creates a new user.

**Request**
* `Request Body` - user details

```javascript
{
  "request":{  
      "firstName": "first name of the user", //required
      "lastName": "last name of the user", //optional
      "provider": "channel of the tenant to which the user belongs to, e.g.: ap", //required
      "email": "user.email@test.com", //required
      "emailVerified": true, //required
      "userName": "unique username for the user", //required
      "phone": "9900032121",
      "phoneVerified": true,
      "password": "password for the user to login into sunbird" //optional
   }
}
```

**Response**
* userId - Identifier of the created user

```javascript
{  
   "id":"api.user.create",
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
        "userId": "0122852840502968322"
   },
   "responseCode":"OK"
}
```

### Update User

`POST - <BASE_URL>/api/user/v1/update`

Updates an existing user.

**Request**
* `Request Body` - user details

```javascript
{
  "request":{
      "userName": "unique userName for the user", //required
      "provider": "channel of the tenant to which the user belongs to, e.g.: ap", //required
      "firstName": "first name of the user", //optional
      "lastName": "last name of the user", //optional
      "email": "user.email@test.com", //required
      "emailVerified": true, //required
      "phone": "9900032121",
      "phoneVerified": true,
   }
}
```

**Response**

```javascript
{  
   "id":"api.user.update",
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
        "response": "SUCCESS"
   },
   "responseCode":"OK"
}
```

### Add Member

`POST - <BASE_URL>/api/org/v1/member/add`

Adds a member to the organization

**Request**
* `Request Body` - membership details

```javascript
{
  "request":{  
      "externalId": "identifier of the organization in the partner system", //required
      "provider": "channel of the tenant to which the organization belongs to, e.g.: ap", //required
      "userName": "username with which the user is created", // required
      "role": "member/content-creator/admin", //optional, default to member if not provided
      "position": "position of the person in the organisation, e.g.: Principal, Teacher, Student" // optional
   }
}
```

**Response**

```javascript
{  
   "id":"api.org.member.add",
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
        "response": "SUCCESS"
   },
   "responseCode":"OK"
}
```

### Remove Member

`POST - <BASE_URL>/api/org/v1/member/remove`

Removes a member from an organization

**Request**
* `Request Body` - membership details

```javascript
{
  "request":{  
      "externalId": "identifier of the organization in the partner system", //required
      "provider": "channel of the tenant to which the organization belongs to, e.g.: ap", //required
      "userName": "username with which the user is created", // required
   }
}
```

**Response**

```javascript
{  
   "id":"api.org.member.remove",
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
        "response": "SUCCESS"
   },
   "responseCode":"OK"
}
```