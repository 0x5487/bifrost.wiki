### Consumer ###
The Consumer endpoint allow you to create/update/delete consumer.  The consumer's information will be forwarded to each api service by http header.

#### Resource ####
PUT /v1/consumers

#### Description ####
Allow you to create/update consumer resource.

#### Request ####

```json
{
    "app":"yourapp",
    "roles": ["admin"],
    "username": "admin",
    "custom_id": "123456789",
    "custom_fields": {
        "currency": "USD"
    }
}
```

| **Name** | **Type** | **Description** |
|----------|-----------------|-------------|
| app     | string | your application name |
| custom_fields            | object | it allows you to add extra information to consumer  |


#### Response ####
HTTP 201 Created<br/>

```json
{
  "id": "dd9e0740-cd91-495f-8339-f65c11bd7e66",
  "app": "yourapp",
  "roles": [
    "admin"
  ],
  "username": "admin",
  "custom_id": "123456789",
  "custom_fields": {
    "currency": "USD"
  },
  "updated_at": "2016-08-29T07:33:29.01208712Z",
  "created_at": "2016-08-29T07:33:29.01208712Z"
}
```

| **Name** | **Type** | **Description** |
|----------|-----------------|-------------|
| id     | string | unique id of consumer |