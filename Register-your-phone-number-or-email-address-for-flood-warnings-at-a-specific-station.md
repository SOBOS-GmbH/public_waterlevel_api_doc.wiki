Use this service to register a phone number or email address to receive flood warning messages for a specific station (gauge). A warning message is sent, as soon as a station's waterlevel or discharge exceeds your given threshold. Thresholds can monitor either upper- or lower- bounds.

# Register for a flood warning at a specific station

## Request method
POST 

## Request URI
[https://api.pegelalarm.at/api/uset/3.1/station/threshold](https://api.pegelalarm.at/api/uset/3.1/station/threshold)

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |
| Content-Type  | application/json |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
```JavaScript
{ 
    "commonid":   string,
    "threshold":  numeric,
    "unit":       string,
    "direction":  string,
    "checkInFutureHours": integer,
    "description": string,
    "silent":      boolean,
    "targets":        [{
        "type":   string,
        "value":  string,
        "active": boolean
    }]
}
```

**NOTE:** No validation is performed on the given email address or phone number. The delivery will just fail, in case of invalid inputs.

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| commonid      | 205641-at       | A station's unique identifier. To find out your given station's commonid, use <ul><li> our website at http://earlyfloodalert.com, click on the station and then on 'Share' to see the _**commonid**_ within the presented links or </li><li> our API-service [[Download current water data]] and use the search parameters like _**qWater**_ and/or _**qStationName**_.</li></ul>
| threshold     | 250             | A number respresenting the threshold waterlevel in _**cm**_ or a discharge (flow) value in _**m³/s**_.
| unit          | cm              | The unit of the threshold. Allowed values are "cm" or "m3s".
| direction     | ABOVE           | The direction of the threshold. Allowed values are "ABOVE" or "BELOW".
| checkInFutureHours | 0          | This attribute is not used (yet). Always use "0".
| description   | Clear basement  | Any text you want to attach to this threshold. This text is not (yet) available in warning -SMS and -emails.
| billingEmail  | your@mail.com   | This is where we will send the bill for this service to. Set this to "office@sobos.at" if you are a business customer of us. Billing will then be handled through your username.
| type          | EMAIL           | Allowed values are "SMS", "EMAIL" or "CALLBACK".
| value         | your@mail.com   | Target to send the message to. Can be a phone number, email address or Web-URL (depending on what you chose in the field type). For phone numbers always use a country-prefix with a leading "00" e.g. "0043" for Austria.
| active        | true            | Defines whether this target should be active or not. If this field is set to "false", the target will be deleted.

### Permission-Roles
| Allowed Authorities |
| ------------------- |
| TBD                 |

## Response code
| Code   | Description |
| ------ | ----------- |
| 200100 | New subscription, thresholds created |
| 200200 | Existing subscription, thresholds updated (old removed, new created) |
| 200300 | Existing subscription, thresholds removed (old removed, no new created) |
| 600400 | Can't create flow threshold due to no current flow value available |
| 600500 | Can't create height threshold due to no current height value available |