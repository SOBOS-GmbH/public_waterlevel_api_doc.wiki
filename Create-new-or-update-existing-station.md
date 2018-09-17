Use this service to create a data representation of your measuring station in our system. 
The format is described below. If you wish to download CSV-Files or WaterML 2.0, please contact us at office@sobos.at.

# Request
PUT http://api.pegelalarm.at/api/station/import/1.0

# Request body
```JavaScript
{ 
    "stations" :[{
        "commonid": string,   //Mandatory
        "countryiso": string, //Mandatory, example: at, de
        "stationName": string,    //Mandatory
        "water": string, //Mandatory
        "region": string, //Mandatory
        "latitude": double,   //Mandatory
        "longitude": double, //Mandatory
        "positionKm": double,
        "altitudeM": double,
        "owner": string,
        "ownerUrl": string,
        "manufacturer": string,
        "manufacturerUrl": string,
        "webcamUrl": string,
        "defaultHeightWarnValue": {
            "value": double, //Mandatory
            "unit": string // Mandatory: ["cm"]
        },
        "defaultFlowWarnValue": {
            "value": double, //Mandatory
            "unit": string // Mandatory: ["m3s"]
        },
        "defaultHeightAlarmValue": {
            "value": double, //Mandatory
            "unit": string // Mandatory: ["cm"]
        },
        "defaultFlowAlarmValue": {
            "value": double, //Mandatory
            "unit": string // Mandatory: ["m3s"]
        }
    }]
}
```

# Attribute explanation
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| commonid      | 205641-at       | A unique id for a measurement station.
| countryiso    | at              | A lower-case [[ISO 3166-1 alpha-2 country code|https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2]]
| stationName   | Budapest        | Name of the station, city or village near
| water         | Donau           | Name of the water-body
| region        | Bayern          | Name of the region around. You decide ;-)
| latitude      | 48.928372       | 
| longitude     | 13.929212       | 
| positionKm    | 48.928372       | Number of kilometres from/to the origin of this water-body
| altitudeM     | 13.929212       | 
| owner         | 48.928372       | Your name
| ownerUrl      | 13.929212       | Your website
| manufacturer  | ACME            | The manufacturer of the measurement station.
| manufacturerUrl | http://...    | 
| webcamUrl     | http://...      | 
| ownerUrl      | http://...      | URL of your website.

# HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |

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