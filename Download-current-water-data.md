Use this service to download current water height and/or water discharge from the PegelAlarm backend.

# Request
GET http://dev.pegelalarm.at/api/station/1.1/list

# URL Parameters
| Parameter     | Required        | Default value   | Example(s)      | Description
| ------------- | --------------- | --------------- | --------------- | -----------
| countryCode   | no              |                 | AT              | An [[ISO 3166-1 alpha-2 country code|https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2]]
| requestDateFrom | no            |                 | **********      | Request only data that has changed after this given time and date. Format: dd.MM.yyyy'T'HH:mm:ssZ
| commonid      | no              |                 | 205641-at       | A unique id for a measurement station.
| deviceType    | yes             |                 | IOS             | Allowed values: IOS, ANDROID, UNKNOWN

commonid	commonid of the station	empty	 
owner	Station owner's username	empty	 
q	
Text search on following fields: stationName, water, region
empty	 
qWater	
Text search on following field: water
empty	1.5.5
qStationName	Text search on following field: stationName	empty	1.5.5
qRegion	Text search on following field: region	empty	1.5.5
qJunction	
[ and | or ]
Specific Query options (qStationName, qWater, qRegion) can be used together and are combined using the qJunction parameter, which defaults to 'and'.
and	1.5.6
bBoxLon1	Bounding Box filter first point longitude	empty	1.3.0
bBoxLat1	Bounding Box filter first point latitude	empty	1.3.0
bBoxLon2	Bounding Box filter second point longitude	empty	1.3.0
bBoxLat2	Bounding Box filter second point longitude	empty	1.3.0


# HTTP Headers

# Body
```JavaScript
{
    "username": string,
    "password": string,
    "deviceId": string,
    "deviceType": string
}
```

| Attribute     | Required        | Default value   | Example         | Description
| ------------- | --------------- | --------------- | --------------- | -----------
| username      | yes             |                 | john_doe        | Your unique username.
| password      | yes             |                 | **********      | Choose a wise password.
| deviceId      | no              |                 | 91239487239874  | A unique id for the requesting device.
| deviceType    | yes             |                 | IOS             | Allowed values: IOS, ANDROID, UNKNOWN

## Example
_POST https://api.pegelalarm.at/api/login_

# Response
```
{ 
    "username": string,
    "roles": [string],
    "realms": [{
        "path": string,
        "name": string
    }],
    "apiKey": string
}
```

## Parameters
| Attribute     | Optional        | Example         | Description
| ------------- | --------------- | --------------- | -----------
| username      | no              | john_doe        | Your unique username.
| roles         | yes             | ?               | List of roles this user has.
| realms        | yes             |                 | A list of realm objects.
| realms.path   | no              | ?               | A realm path.
| realms.name   | no              | admin           | A realm name.
| apiKey        | no              | 641d0ede-86bf-4d2f-cbf5-b213bf2fe2a9 | A string to secure follow-up API calls to the PegelAlarm backend. See notes below.


## Errors
| Code          | Description     | 
| ------------- | --------------- | 
| 401           | Bad Credentials |


# Notes:
Store the **apiKey** on the client side. You will need it later on to [create an authentication token](Creating an authentication token) which is needed for every single request to the PegelAlarm backend.