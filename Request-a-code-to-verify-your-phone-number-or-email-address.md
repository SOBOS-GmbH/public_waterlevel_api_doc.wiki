In order to make sure the given phone number or email address is correct and working, you'll need to request a verification code to the given target.

# Request

## Method
```JavaScript
PUT
```
## URL
Syntax
```JavaScript
https://api.pegelalarm.at/api/uset/1.0/station/threshold/<target_id>/request-validation
```

Example
```JavaScript
https://api.pegelalarm.at/api/uset/1.0/station/threshold/37292910/request-validation
```


## URL elements
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| <target_id>   | 412395318 | The id of the target as delivered when you [[Query your registered flood warnings]].

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Response

## Response code
| Code   | Description |
| ------ | ----------- |
| 600600 | Station Threshold not found |

**Attention:** After you have requested and received the code, you'll need to [[Verify your phone number or email address using the requested code]].