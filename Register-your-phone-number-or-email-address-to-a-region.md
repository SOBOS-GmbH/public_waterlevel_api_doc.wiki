Use this service to register your phone number or email address to receive flood warning messages. This action is being referred to as **"adding a target"**. A warning message is sent as soon as a water measurement station in a [[previously defined region|Create, read, update or delete a warning region]] gets into status "yellow" or "red".

**Tip:**
To see which water measurement stations are in your given region, see the service [[Download current water data]] and use the parameters bBoxLon1, bBoxLat1, bBoxLon2 and bBoxLat2.



# Create a new target or Update an existing target

## Request
POST [https://dev.pegelalarm.at/api/region/1.0/\<regionName\>/targets/edit](https://dev.pegelalarm.at/api/region/1.0/\<regionName\>/targets/edit)

# URL Parameters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| regionName    | aNiceRegionName | The name of the region to which you want to register this target to.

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
            "id" :        string,
            "type":       string,    
            "value":      string
        }
    ]
}
```

**NOTE:** No validation is performed, the threshold delivery will just fail, if for example a wrong email address is specified.

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| id            | aCoolTargetName | **OPTIONAL**: No id means insert action. Existing id means update of a previously created target.
| type          | EMAIL           | Allowed values are SMS, EMAIL. Case sensitive!
| value         | your@mail.com   | Target to send the message to. Can be an email address or mobile number depending on what you choose in the field type.

### Example
* https://dev.pegelalarm.at/api/region/1.0/aNiceRegionName/targets/edit

## Response
```JavaScript
{
    "targets":   
    [
        {
            "id":     string,     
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
| value         | Target to send the threshold value to.
| status        | Status code for the operation




# Delete a region

## Request
DELETE https://api.pegelalarm.at/api/region/1.0

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
```JavaScript
{
    "name": string
}
```

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| name          | YourPreviouslyGeneratedRegionName | The name of the region you want to delete.

### Example
* https://api.pegelalarm.at/api/region/1.0

## Response
```JavaScript
//NO PAYLOAD
```

## Errors
| Code          | Description    
| ------------- | --------------- 
| 700200	| Region not found





# Read all your regions

## Request
GET https://api.pegelalarm.at/api/region/1.0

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
* https://api.pegelalarm.at/api/region/1.0

## Response
```JavaScript
{ "userRegions":
    [
        { 
            "name": string, 
            "latitude": numeric,
            "longitude": numeric,
            "infoDistanceM": numeric,
            "warningDistanceM": numeric   
        },
        { ... }
    ]
}
```

### Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| name          | aNiceRegionName | User specific name of the region.
| latitude      | 48.134920       | 
| longitude     | 14.060540       | 
| infoDistanceM | 20000           | Distance for requesting water-level data (unit Meter). Can be ignored in most cases. 
| warningDistanceM | 10000        | Distance for automatic region warning messages (unit Meter).
