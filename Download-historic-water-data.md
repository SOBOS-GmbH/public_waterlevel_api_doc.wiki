Load historic water height and/or water discharge from the PegelAlarm backend. The format is described below. If you wish to download CSV-Files or WaterML 2.0, please contact us at office@sobos.at.

Try a free and anonymous demo version of this service [[Anonymously download historic water data]].


# Request

## Method
```JavaScript
GET
```

## URL
```JavaScript
https://api.pegelalarm.at/api/station/1.1/<<unit>>/<<commonId>>/history?<<Parameter(s)>>
```

## URL Parameters
:exclamation: Parameter names and values are case-sensitive!
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| unit          | 'height' or 'flow' | The requested unit. Use 'height' to receive water height in centimeter and 'flow' to receive water discharge in cubic metre per second.
| commonid      | 205641-at       | A unique id for a measurement station.
| loadStartDate | 01.09.2014T20:39:13%2B0200 | Timestamp from where the requested history starts **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| loadEndDate   | 01.10.2014T20:39:13%2B0200 | Timestamp at where the requested history ends **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| granularity   | raw, hour, day, month, year, era| Maximum value per time-frame (=granularity). Raw data does not have aggregation but is only available for the most recent 3 months. If you want to access older data, contact us or use granularity hour, day, month or year. If you query for era-data, your loadStartDate and loadEndDate must contain 1900-01-01.

All parameters are mandatory. 

## HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

## Body
none

## Examples
* https://api.pegelalarm.at/api/station/1.1/height/205641-at/history?loadStartDate=29.03.2015T07:57:41%2B0200&loadEndDate=31.03.2015T07:57:41%2B0200&granularity=hour
* https://api.pegelalarm.at/api/station/1.1/flow/205641-at/history?loadStartDate=29.03.2015T07:57:41%2B0200&loadEndDate=31.03.2015T07:57:41%2B0200&granularity=hour

# Response

## Body
```JavaScript
{
    "history": [{
        "value": integer
        "sourceDate": string
    }]
}
```

## Attributes
| Name          | Example         | Description
| ------------- | --------------- | ---------------
| history       |                 | An object holding multiple value and sourceDate objects.
| value         | 79.4            | A value representing the requested measured value (in cm or m3/s).
| sourceDate    | 29.03.2015T08:15:00+0200 | A date and time representing when the value was measured.