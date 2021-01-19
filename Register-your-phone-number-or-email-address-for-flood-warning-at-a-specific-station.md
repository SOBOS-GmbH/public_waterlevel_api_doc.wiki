Use this service to register your phone number or email address to receive flood warning messages for a specific station (gauge). A warning message is sent as soon as a station's waterlevel or discharge exceeds your given threshold. Thresholds can monitor either upper- or lower- bounds.

**Tip:**
We use common-IDs to identify stations. To find out your station's commonid, use 
- our website at http://earlyfloodalert.com, click on the station and then on 'Share' to see commonid within the presented links.
- our API-service [[Download current water data]] and use the search parameters like _**qWater**_ and/or _**qStationName**_

**Attention:**
You need to have the permission role 'USER_REGION_EDITOR' for some or all of this page's services! Contact us to get this role assigned.

# Register for a flood warning at a specific station

## Request
POST [https://api.pegelalarm.at/api/uset/1.0/subscription/manage)](https://api.pegelalarm.at/api/uset/1.0/subscription/manage)

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
```JavaScript
{ 
    "commonid":   string,         
    "threshold":  numeric,
    "unit":       string,      // cm, m3s
    "direction":  string,     // ABOVE, BELOW
    "daily":      boolean,    //true if the threshold value have to be sent once per day no matter if the threshold has been triggered or not
    "billingEmail":   string,     //Mandatory.
    "targets":        [{
        "type":       string,     //SMS,EMAIL,CALLBACK,PUSH (case sensitive)
        "value":  string,     //Target to send the threshold value to (can be an email, a mobile number, it depends on what you choose in the field type.
                                //Note: no validation is performed, the threshold delivery will just fail, if for example a wrong email address is specified
        "active": boolean     //If this target is active or not. If this field is false, the target will be removed.
    }]
}
```

**NOTE:** No validation is performed on the given email address or phone number. The delivery will just fail, in case of invalid data.

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| commonid      | 205641-at       | A station's commonId. See comment above.
| threshold     | 250             | A number respresenting the threshold waterlevel in _**cm**_ or a discharge (flow) value in _**m³/s**_.
| unit          | cm              | The unit of the threshold. Possible values are "cm" or "m3s".
| direction     | ABOVE           | The direction of the threshold. Possible values are "ABOVE" or "BELOW".
| daily         | true            | Set this flag to "true" if you want to receive a daily mail with the current waterlevel and discharge value no matter if the threshold is reached or not.
| billingEmail  | your@mail.com   | This is where we will send the bill for this service to. Set this to "office@sobos.at" if you are a business customer of us. Billing will the be handled through your username.
| type          | EMAIL           | Allowed values are SMS, EMAIL. Case sensitive!
| value         | your@mail.com   | Target to send the message to. Can be an email address or mobile number depending on what you choose in the field type.

### Example
* https://api.pegelalarm.at/api/region/1.0/aNiceRegionName/targets/edit

### Permission-Roles
| Allowed Authorities |
| ------------------- |
| ADMIN               |
| USER_REGION_EDITOR  |


## Response
```JavaScript
{
    "targets":   
    [
        {
            "id":     numeric,     
            "type":   string,     
            "value":  string,  
            "status": string
        }
    ]
}
```

### Attributes
| Name          | Description
| ------------- | ---------------
| id            | Unique id of the target.
| type          | SMS, EMAIL
| value         | Target to which the warning message will be sent to.
| status        | Status code for the operation.


## Errors
| Code          | Description    
| ------------- | --------------- 
| 700200	| Region not found




# List all your targets of a specific region

## Request
GET 
[https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets](https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets)


# URL Parameters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| regionName    | aNiceRegionName | The name of the region for which you want to receive targets.


## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
```JavaScript
//NO PAYLOAD
```

### Example
* https://api.pegelalarm.at/api/region/1.0/aNiceRegionName/targets

### Permission-Roles
| Allowed Authorities |
| ------------------- |
| ADMIN               |
| USER_REGION_EDITOR  |


## Response
```JavaScript
{
    "targets":   
    [
        {
            "id":     numeric,     
            "type":   string,     
            "value":  string
        }
    ]
}
```

### Attributes
| Name          | Description
| ------------- | ---------------
| id            | Unique id of the target.
| type          | SMS, EMAIL
| value         | Target to which the warning message will be sent to.


## Errors
| Code          | Description    
| ------------- | --------------- 
| 700200	| Region not found



# Delete target(s) from a region

## Request
DELETE [https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets](https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets)

# URL Parameters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| regionName    | aNiceRegionName | The name of the region from which you want to delete targets.


## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
```JavaScript
{ 
    "targets": 
    [
        {
            "id" :        numeric
        }
    ]
}
```

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| id            | 234341245       | The id of a target you want to delete.

### Example
* https://api.pegelalarm.at/api/region/1.0/niceTargetId/targets

### Permission-Roles
| Allowed Authorities |
| ------------------- |
| ADMIN               |
| USER_REGION_EDITOR  |

## Response
```JavaScript
{ 
    "targets": 
    [
        {
            "id" :        numeric,
            "status" :    string
        }
    ]
}
```

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| id            | 2342352353      | The id of a target you wanted to delete.
| status        |                 | Status code for the operation.

## Errors
| Code          | Description    
| ------------- | --------------- 
| 700200	| Region not found





