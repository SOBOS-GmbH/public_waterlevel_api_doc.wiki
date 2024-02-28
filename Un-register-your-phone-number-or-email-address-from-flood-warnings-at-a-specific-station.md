Use this service to unregister a phone number or email address to NOT receive flood warning messages anymore.

# Request

## Method
```JavaScript
DELETE
```
## URI
```JavaScript
[https://api.pegelalarm.at/api/uset/3.0/station/threshold/<TARGET_ID>](https://api.pegelalarm.at/api/uset/3.0/station/threshold/<TARGET_ID>)
```

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Response

## Response code
| Code   | Description |
| ------ | ----------- |
| 600600 | Station Threshold not found or doesn't belong to authenticated user |