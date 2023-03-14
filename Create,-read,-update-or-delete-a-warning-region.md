Use this service to create or modify a region for which you want to receive flood warning messages. To do so:
1. You have to create a region first (described on this page) and then 
2. [[Register your phone number or email address for flood warnings for a specific region]].

A warning message is sent if a station's status turn yellow or red!

**Tip:**
To see which water measurement stations are in your given region, see the service [[Download current water data]] and use the parameters bBoxLon1, bBoxLat1, bBoxLon2 and bBoxLat2.



# Create a region

## Request
PUT https://api.pegelalarm.at/api/region/1.0

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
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
| infoDistanceM | 20000           | OPTIONAL: Distance for requesting water-level data (unit Meter). Used for statistical reasons only. Can be ignored in most cases. 
| warningDistanceM | 10000        | Distance for automatic region warning messages (unit Meter).


### Example
* https://api.pegelalarm.at/api/region/1.0

## Response
```JavaScript
//NO PAYLOAD
```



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
