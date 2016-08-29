#### Path ####
PUT /v1/consumers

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
```json