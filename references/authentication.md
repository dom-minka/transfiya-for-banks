---
description: Authorization and Authentication
---

# Authentication

#### HTTPS TLS 1.2

All endpoints are accessible using HTTPS TLS 1.2 protocol which guarantees encryption of all messages.

#### API KEY

Each entity consuming the Minka API endpoints has its unique API KEY. API KEY must be added to HTTP header field `x-api-key` to each API call.

#### OAuth 2.0 Bearer Access Token

Each entity consuming Minka API has its own OAuth 2.0 Client. Using OAuth 2.0 Client you generate OAuth 2.0 Bearer Access Token. Access token has a validity period of 1 hour.

Access Token has to be added to HTTP header field Authorization to each API call.

`Authorization: Bearer ACCESS_TOKEN`

API Key has to be added to HTTP header field

`x-api-key: API_KEY`

If API KEY is not provided, Minka API will respond with HTTP error `401`. Example response when API key is not provided

```json
HTTP Status 401
{
    "error": {
        "code": 101,
        "message": "Invalid API key"
    }
}
```

After the access token has been invalidated Minka API will respond with HTTP error code `401`. In this case, you need to generate a new access token.

Example response from Minka API when the access token is invalid:

```json
HTTP status code 401

{
    "error": {
        "code": 101,
        "message": "You must be authorized"
    }
}
```



#### **Generate bank access token**

Minka API supports OAuth 2.0 client credentials authentication flow.

To retrieve a token you use the login endpoint. It is necessary to use `application/x-www-form-urlencoded` body `username=USERNAME&pawwsord=PASSWORD`and post to `https://<baseUrl>/transfiya/login`endpoint.

{% tabs %}
{% tab title="REQUEST" %}
```sh
curl -X POST -H "Content-Type:application/x-www-form-urlencoded"
-d "username=username@minka.io&password=userpassword"
-s https://<baseUrl>/login
```
{% endtab %}

{% tab title="RESPONSE" %}
```sh
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnQiOiJsVG1CRXVJNnVodmRBTmlIOWppMyIsImNsaWVudElkIjoiOGMwYzJjRmI0NUIwMjUzNjA5MENjMWUzNjlBRTkxRjMiLCJvcmdhbml6YXRpb24iOiJsVG1CRXVJNnVodmRBTmlIOWppMyIsImRvbWFpbiI6IiR0aW4iLCJyZWFsbSI6Im9yZ2FuaXphdGlvbiIsInNjb3BlcyI6WyJtYW5hZ2Vfb3duX3Jlc291cmNlcyJdLCJpYXQiOjE2MzE5MTgwMzEsImV4cCI6MTYzMTkyMTYzMSwiaXNzIjoiaHR0cHM6Ly9taW5rYS5pbyJ9.eWkkofi2DDr9t4n6oaFI9ztvHX1--HLmIBRSruAZ6W4tPcW8b-iYT5TbjbMw4mvuHkRHLJcZCjPRpG4_W6SG_g",
    "expiry": "1h"
}
```
{% endtab %}
{% endtabs %}
