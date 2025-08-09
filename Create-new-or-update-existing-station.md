Use this service to create a data representation of your measuring station in our system. 
The format is described below. If you have trouble committing data, please contact us at office@sobos.at.

# Request
PUT https://api.pegelalarm.at/api/station/import/1.0

# Request body
```JavaScript
{ 
    "stations" :[{
        "commonid": string,   
        "countryiso": string, 
        "stationName": string,
        "water": string, 
        "region": string,
        "latitude": double,
        "longitude": double,
        "positionKm": double,
        "altitudeM": double,
        "owner": string,
        "ownerUrl": string,
        "manufacturer": string,
        "manufacturerUrl": string,
        "webcamUrl": string,
        "defaultHeightWarnValue": {
            "value": double,
            "unit": string 
        },
        "defaultFlowWarnValue": {
            "value": double,
            "unit": string 
        },
        "defaultHeightAlarmValue": {
            "value": double,
            "unit": string 
        },
        "defaultFlowAlarmValue": {
            "value": double,
            "unit": string
        }
    }]
}
```

# Attribute explanation
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| commonid      | 205641-at       | yes       | A unique id for a measurement station. **Must not contain white space characters!**
| countryiso    | at              | yes       | A lower-case [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
| stationName   | Budapest        | yes       | Name of the station, city or village near
| water         | Donau           | yes       | Name of the water-body
| region        | Bayern          | yes       | Name of the region around. You decide ;-)
| latitude      | 48.928372       | yes       | 
| longitude     | 13.929212       | yes       |
| positionKm    | 204.1           | no        | Number of kilometres from/to the origin of this water-body
| altitudeM     | 365             | no        | 
| owner         | John Doe        | no        | Your name
| ownerUrl      | https://...     | no        | Your website
| manufacturer  | ACME            | no        | The manufacturer of the measurement station.
| manufacturerUrl | https://...   | no        | 
| webcamUrl     | https://...     | no        | 
| ownerUrl      | https://...     | no        | URL of your website.
| defaultHeightWarnValue |        | yes        | A threshold value in centimetre when this water-body starts to become dangerous.
| defaultFlowWarnValue |          | yes        | A threshold value in cubic metres per second when this water-body starts to become dangerous.
| defaultHeightAlarmValue |       | yes        | A threshold value in centimetre when this water-body becomes seriously dangerous.
| defaultFlowAlarmValue |         | yes        | A threshold value in cubic metres per second when this water-body becomes seriously dangerous.

# HTTP Request-Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |
| Content-Type  | application/json |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Response
```JavaScript
{
    "status": {
        "code": 200
    },
    "payload": {}
}
```