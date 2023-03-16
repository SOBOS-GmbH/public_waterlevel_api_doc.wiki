This service is for testing purposes without login/authentication. It allows access to 2 stations (Rhein/Bonn, 2710080-de; Krems/Kremsmünster, 205641-at) only: Search them stations and download their current water height / discharge values from the PegelAlarm backend. The format is described below. If you wish to download CSV-Files or WaterML 2.0, please contact us at office@sobos.at.

To use the fully featured version of this service use [[Download current water data]].

# Request

## Method
```JavaScript
GET 
```

## URL
```JavaScript
https://api.pegelalarm.at/api/station/1.0/a/<<mnemonic>>/list
```

Example value for Mnemonic: test_evaluation

## URL Parameters / Filters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| mnemonic      | test_evaluation | Use this mnemonic for testing.
| countryCode   | AT              | An [[ISO 3166-1 alpha-2 country code|https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2]]
| requestdateFrom | 31.03.2015T07:57:41%2B0200 | Deliver only data that has changed after this given time and date. **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| commonid      | empty, "205641-at" or "2710080-de" | A unique id for a measurement station. Only the two given example values can be used.
| q             | Rhein, Bonn, Krems, Kremsmünster (or parts of these words) | Text search on the following fields: _stationName, water, region_.


## Body
none

## Example
* https://api.pegelalarm.at/api/station/1.0/a/test_evaluation/list?countryCode=at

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
			"sourceDate": string,	
			"modifierUrl": string
		}]
		"trend": integer,
		"situation": integer
		"stationType": string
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



## situation 
| Code          | Description           | Q       | Group     | Color
| ------------- | --------------------- | ------- | --------- | -----
| -10           | Unter- oder Normalwasserstand	| JMNQT ≤ Q < MQ | Normal | Green 
| 10            | Normal- oder leicht erhöhter Wasserstand | MQ ≤ Q < HQ1 | Normal | Green 
| 20            | Erhöhter Wasserstand  | MQ ≤ Q < HQ1  | Normal | Green
| 30            | Wasserstand hat Warngrenze erreicht | HQ1 ≤ Q < HQ10 | Warning | Yellow 
| 40            | Wasserstand verursacht ein regionales Hochwasser | HQ10 ≤ Q < HQ30 | Alert | Red
| 50            | Wasserstand verursacht ein nationales Hochwasser | HQ30 ≤ Q < ...  | Alert | Red 
| 100           | Unknown situation |      |          | Blue	