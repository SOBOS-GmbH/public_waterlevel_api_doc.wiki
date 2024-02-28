Use this service to unregister a phone number or email address to NOT receive flood warning messages anymore.

# Request

## Method
```JavaScript
DELETE
```
## URL
Syntax
```JavaScript
[https://api.pegelalarm.at/api/uset/3.0/station/threshold/<target_id>](https://api.pegelalarm.at/api/uset/3.0/station/threshold/<TARGET_ID>)
```
Example
```JavaScript
[https://api.pegelalarm.at/api/uset/3.0/station/threshold/37292910](https://api.pegelalarm.at/api/uset/3.0/station/threshold/37292910)
```


## URL Parameters / Filters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| <target_id>   | 37292910   | The id of the target as delivered when you [[Query your registered flood warnings]].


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