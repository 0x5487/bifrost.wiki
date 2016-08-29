## Tokens ##
The tokens endpoint allow you to create/update/delete token.  The token will be used to authenticate end user.

## Create token ##

#### Resource ####
PUT /v1/tokens

#### Request ####

```json
{
    "id": "f6a871a5-2a7f-474b-88e8-420cac8f5cae",
    "consumer_id": "dd9e0740-cd91-495f-8339-f65c11bd7e66",    
    "expires_in": 600
}
```

| **Name** | **Type** | **Description** | **Optional** |
|----------|-----------------|-------------|-----------|
| id | string | It allows you to add extra information to consumer.    | :heavy_check_mark:|
| consumer_id | string | consumer's unique id | |
| expires_in| number | How long will the token be expired (unit:second) | |


#### Response ####
HTTP 201 Created<br/>

```json
{
  "id": "f6a871a5-2a7f-474b-88e8-420cac8f5cae",
  "source": "",
  "consumer_id": "dd9e0740-cd91-495f-8339-f65c11bd7e66",
  "ip_address": "",
  "expires_in": 600,
  "Expiration": "2016-08-29T08:20:43.461632808Z",
  "created_at": "2016-08-29T08:10:43.461633249Z"
}
```

| **Name** | **Type** | **Description** |
|----------|-----------------|-------------|
| id     | string | unique id of token |