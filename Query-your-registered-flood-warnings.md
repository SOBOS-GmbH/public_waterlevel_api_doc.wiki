Use this service to query all the thresholds you have previously registered with a phone number or email address.

# Query your registered flood warnings

## Request method
```JavaScript
GET
```

## Request URI
```JavaScript
[https://api.pegelalarm.at/api/uset/3.1/station/threshold](https://api.pegelalarm.at/api/uset/3.1/station/threshold)
```

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Response body
Example
```JavaScript
{
    "status": {
        "code": 200
    },
    "payload": {
        "thresholds": [
            {
                "commonid": "205641-at",
                "threshold": 67.3,
                "unit": "cm",
                "direction": "ABOVE",
                "checkInFutureHours": 0,
                "description": "Clear basement",
                "silent": false,
                "targets": [
                    {
                        "id": 49321537,
                        "type": "SMS",
                        "value": "00436644549594",
                        "active": true,
                        "validated": false
                    }
                ]
            }
        ]
    }
}
```


## Response code
| Code   | Description |
| ------ | ----------- |
| 600100 | Station not found |
| 600400 | Can't create flow threshold due to no current flow value available |
| 600500 | Can't create height threshold due to no current height value available |
| 600600 | Station Threshold not found (thrown if ID is provided, but nothing is found) |