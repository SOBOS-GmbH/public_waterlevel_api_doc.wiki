Use this service to search for one or more stations and download their current water height / discharge values from the PegelAlarm backend. The format is described below. If you wish to download CSV-Files or WaterML 2.0, please contact us at office@sobos.at.

Try a free and anonymous demo version of this service [[Anonymously download current water data]].

# Request

## Method
```JavaScript
GET 
```

## URL
```JavaScript
https://api.pegelalarm.at/api/station/1.1/list
```

## URL Parameters / Filters
❗Hint 
 - Parameter names and values are case-sensitive
 - At least one parameter has to be provided.

| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| countryCode   | at, de, uk...   | A lower-case [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
| requestdateFrom | 31.03.2015T07:57:41%2B0200 | Deliver only data that has changed after this given time and date. **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| commonid      | 205641-at,928193-de | A station ID, or a comma-separated list of station IDs.
| q             | Donau           | Text search on the following fields: _stationName, water, region_. Several words, separated by spaces, commas or semicolons, are combined with AND: a station has to contain each of them in at least one of these fields, e.g. `Linz Donau`. Not case-sensitive.
| qWater        | Donau           | Text search on the following fields: _water_
| qStationName  | Budapest        | Text search on the following fields: _stationName_
| qRegion       | Bayern          | Text search on the following fields: _region_
| qJunction     | and, or       | Specific query options (qStationName, qWater, qRegion) can be used together and are combined using the qJunction parameter. Defaults to "and".
| bBoxLon1      | 48.137222       | Bounding Box filter NorthEast point longitude
| bBoxLat1      | 11.575556       | Bounding Box filter NorthEast point latitude
| bBoxLon2      | 48.187462       | Bounding Box filter SouthWest point longitude
| bBoxLat2      | 14.936143       | Bounding Box filter SouthWest point latitude
| situations    | 40,50           | A list of comma separated integers for SITUATIONs that should be sent in the response. Example: 30,40,50
| stationType   | surfacewater, groundwater | Describes if the given station is measures waterlevels of a surfacewater or groundwater.

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
none

## Example
* https://api.pegelalarm.at/api/station/1.1/list?countryCode=de&responseDetailLevel=high&requestdateFrom=31.03.2015T07:57:41%2B0200
* https://api.pegelalarm.at/api/station/1.1/list?bBoxLat1=48.134920&bBoxLon1=14.060540&bBoxLat2=48.018661&bBoxLon2=14.300984

# Response

## Body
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
			"sourceDate": string
		}],
		"trend": integer,
		"situation": integer,
		"stationType": string,
                "style": {
                        "color": string,    // "green", "yellow", "red", "blue", "gray"
                        "state": string     // "rising", "falling", "constant", "unknown"
                }
	}]
}
```

## Attribute description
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
| situation     | yes             | 10              | See description below
| visibility    | no              | PUBLIC          | 
| stationType   | yes             | ""              | Allowed values: "" (empty list), "surfacewater", "groundwater" or "surfacewater,groundwater" etc. Empty = no filter


## trend
| Code          | Description           | Short text
| ------------- | --------------------- | ----------
| -10           | Falling water height  | Falling
| 0             | Constant water height | Constant
| 10            | Rising water height   | Rising
| 100           | Unknown water height  | Unknown

A definition of **trend** can be found in the [FAQs on our website](https://www.sobos.at/de/faqs.php#trend).

## situation 
| Code          | Description           | Q       | Group     | Color
| ------------- | --------------------- | ------- | --------- | -----
| -20           | Low waterlevel | depends on source | Normal | Green 
| -10           | Low or normal waterlevel | JMNQT ≤ Q < MQ | Normal | Green 
| 10            | Normal or above normal waterlevel | MQ ≤ Q < HQ1 | Normal | Green 
| 20            | Above normal waterlevel | MQ ≤ Q < HQ1  | Normal | Green
| 30            | Waterlevel reached first critical level | HQ1 ≤ Q < HQ10 | Warning | Yellow
| 40            | Waterlevel causes regional floodings | HQ10 ≤ Q < HQ30 | Alert | Red
| 50            | Waterlevel causes cross-regional floodings | HQ30 ≤ Q < ...  | Alert | Red
| 60            | Waterlevel causes national floodings | depends on source | Alert | Red 
| 70            | Waterlevel causes international floodings | depends on source | Alert | Red 
| 100           | Unknown situation |      |          | Blue	
|               | Data out of date (older than 6 hours) |      |          | Gray

HQ'n' describes a flood event that has on average a 1 in 'n' chance (1% probability) of being equaled or exceeded in any given year. See the description of [100-year_flood](https://en.wikipedia.org/wiki/100-year_flood).

**_Note_**: We freely provide our map marker icons for all combinations of **trend** and **situation** in our [pegelalarm-mapicons](https://github.com/SOBOS-GmbH/pegelalarm-mapicons) Github-repo.