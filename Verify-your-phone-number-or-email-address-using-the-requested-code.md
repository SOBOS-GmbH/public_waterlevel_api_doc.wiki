Once you have received your (previously requested) code to your phone or email address, you need to send it to our server like so.

# Request

## Method
```JavaScript
PUT
```
and
```JavaScript
GET
```

## URL
Syntax
```JavaScript
https://api.pegelalarm.at/api/uset/1.0/station/threshold/<target_id>/validate/<code>
```

Example
```JavaScript
https://api.pegelalarm.at/api/uset/1.0/station/threshold/412395318/validate/765987
```

## URL elements
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| <target_id>   | 412395318 | The id of the target as delivered when you [[Query your registered flood warnings]].
| \<code\>        | 765987 | The code you received on your phone or email address from this step: [[Request a code to verify your phone number or email address]].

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
| 600700 | Wrong validation code |

**Attention:** After you have requested and received the code, you'll need to [[Verify your phone number or email address using the requested code]].