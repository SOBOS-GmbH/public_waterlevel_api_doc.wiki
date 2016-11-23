Use this service to download current water height and/or water discharge from the PegelAlarm backend.

# Request
GET http://dev.pegelalarm.at/api/station/1.1/list

# URL Parameters
| Parameter     | Required        | Default value   | Example(s)      | Description
| ------------- | --------------- | --------------- | --------------- | -----------
| countryCode   | no              |                 | AT              | An [[ISO 3166-1 alpha-2 country code|https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2]]
| requestDateFrom | no            |                 | 31.03.2015T07:57:41%2B0200 | Filter data that has changed after this given time and date. **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| commonid      | no              |                 | 205641-at       | A unique id for a measurement station.
| q             | no              |                 | Donau           | Text search on the following fields: _stationName, water, region_
| qWater        | no              |                 | Donau           | Text search on the following fields: _water_
| qStationName  | no              |                 | Budapest        | Text search on the following fields: _stationName_
| qRegion       | no              |                 | Bayern          | Text search on the following fields: _region_
| qJunction     | no              | and             | [ and \| or ]    | Specific query options (qStationName, qWater, qRegion) can be used together and are combined using the qJunction parameter.
| bBoxLon1      | no              |                 | 48.137222       | Bounding Box filter first point longitude
| bBoxLat1      | no              |                 | 11.575556       | Bounding Box filter first point latitude
| bBoxLon2      | no              |                 | 48.187462       | Bounding Box filter second point longitude
| bBoxLat2      | no              |                 | 14.936143       | Bounding Box filter second point latitude

# HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | NjQxZDBlZGUtODZiZi00ZDKmLWFiAjUtZjUyNGJmMWRiMmQ5.AL705r85cX1jcaxBGHK5k7XO/16ALyquxWNkviIeK8k= |

# Body
none

## Example
* http://api.pegelalarm.at/api/station/1.1/list?countryCode=de&responseDetailLevel=high&requestdateFrom=31.03.2015T07:57:41%2B0200
* http://api.pegelalarm.at/api/station/1.1/list?bBoxLat1=48.134920&bBoxLon1=14.060540&bBoxLat2=48.018661&bBoxLon2=14.300984

# Response
```JavaScript
{
	"stations": [{ 
		"name": string,
		"commonid": string,
		"country": string,
		"stationName": string,
   		"water": string,
		"region": string,
		"latitude": decimal,
		"longitude": decimal,
		"stationDetailUrl": string,
		"positionKm": decimal,
		"altitudeM": decimal,      
		"defaultWarnValueCm": decimal,
		"defaultWarnValueM3s": decimal,
		"defaultAlarmValueCm": decimal,
		"defaultAlarmValueM3s": decimal,
		"data": [{
			"type": string,
			"value": decimal,
			"requestDate": string,
			"sourceDate": string,	
			"modifierUrl": string
		}]
		"trend": integer,
		"situation": integer,
		"owner": string,
		"visibility": string //PUBLIC, PRIVATE,
		"modifierPriority": integer //(From 1.3.0)
		"modifier": string //(From 1.3.0)
	}]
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