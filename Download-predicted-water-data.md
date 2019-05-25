Load predicted water height from the PegelAlarm backend. The format is described below.

# Request
```JavaScript
GET http://api.pegelalarm.at/api/station/1.0/<<unit>>/<<commonId>>/forecast?<<Parameter(s)>>
```

# URL Parameters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| unit          | height          | The requested unit. Use 'height' to receive water height in centimeter or 'flow' to receive water discharge in cubic metres per second.
| commonid      | 205641-at       | A unique id for a measurement station.
| startDate | 01.09.2014T20:39:13%2B0200 | Timestamp from where the requested predicted data starts **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| endDate   | 01.10.2014T20:39:13%2B0200 | Timestamp at where the requested predicted data ends **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_

# HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Body
none

## Example-URL
* http://api.pegelalarm.at/api/station/1.0/height/10092000-de/forecast?startDate=25.05.2019T07:57:41%2B0200&endDate=25.05.2019T17:57:41%2B0200

# Response
```JavaScript
{
    "forecast": [{
        "value": integer
        "sourceDate": string
    }]
}
```

## Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| forecast      |                 | An array object holding multiple value and sourceDate objects.
| value         | 79.4            | A value representing the requested measured value (in cm).
| sourceDate    | 29.03.2015T08:15:00+0200 | A date and time representing when the value might be measured.