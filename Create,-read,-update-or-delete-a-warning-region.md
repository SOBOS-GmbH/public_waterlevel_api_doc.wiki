Use this service to create or modify a region for which you want to receive flood warning messages. To see which water measurement stations are in your given region, see the service [[Download current water data]] and use the parameters bBoxLon1, bBoxLat1, bBoxLon2 and bBoxLat2.

# Request
PUT https://api.pegelalarm.at/api/region/1.0

# HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | your_xauthtoken |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Body
```JavaScript
{ "userRegions":
    [
        { 
            "name": string, // User specific name of the region. Eg "region1", "region2"
            "longitude": numeric,
            "latitude": numeric,
            "infoDistanceM": numeric,   // distance for requesting water-level data (unit meter)
            "warningDistanceM": numeric   // distance for automatic region warning -> server will produce push messages for this region
        },
        { ... }
    ]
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