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
		"situation": integer
	}]
}
```

## Attributes
| Name          | Optional        | Example         | Description
| ------------- | --------------- | --------------- | -----------
| name          | no              | Krems / Kremsmünster / at | The unique name for this station.
| commonid      | no              | 205641-at       | The unique id of this measurement station.
| country       | no              | Deutschland     | 
| stationName   | no              | Kremsmünster    | 
| water         | no              | Krems           | 
| region        | yes             | Bayern          |  
| latitude      | yes             | 48.134920       | 
| longitude     | yes             | 14.060540       | 
| positionKm    | yes             | 17.2            | 
| altitudeM     | yes             | 345.0           | Distance above sea level
| defaultWarnValueCm | yes        | 170.0           | 
| defaultWarnValueM3s | yes       | 22.3            | 
| defaultAlarmValueCm | yes       | 190.0           | 
| defaultAlarmValueM3s | yes      | 30.5            | 
| data          | yes             |                 | 
| data.type     | no              | [height in cm\|flow in m3s] | 
| data.value    | no              | 240.5           | 
| data.requestDate | no           | 23.11.2016T09:13:15+0100 | 
| data.sourceDate  | no           | 23.11.2016T08:45:00+0100 | 
| trend         | yes             | -10             | 
| situation     | yes             | 10              | 
| visibility    | no              | PUBLIC          | 

## Errors
| Code          | Description     | 
| ------------- | --------------- | 