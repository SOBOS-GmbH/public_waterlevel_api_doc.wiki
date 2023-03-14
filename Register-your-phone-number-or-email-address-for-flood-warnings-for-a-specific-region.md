Use this service to register your phone number, email address or Callback-URL to receive flood warning messages for a given circular region. This action is being referred to as **"adding a target to a region"**. A warning message is sent to a target as soon as a water measurement station in a [[previously defined region|Create, read, update or delete a warning region]] gets into status "yellow" or "red".

**Tip:**
To see which water measurement stations are in your given region, see the service [[Download current water data]] and use the parameters bBoxLon1, bBoxLat1, bBoxLon2 and bBoxLat2.

**Attention:**
You need to have the permission role 'USER_REGION_EDITOR' for some or all of this page's services! Contact us to get this role assigned.

# Create a new or Update an existing target

## Request
POST [https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets/edit](https://api.pegelalarm.at/api/region/1.0/\<regionName\>/targets/edit)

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
            "id" :        numeric,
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
| id            | 23423411        | **OPTIONAL**: No id means insert action. Existing id means update of a previously created target.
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





