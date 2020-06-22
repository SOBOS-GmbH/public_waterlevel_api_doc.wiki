Use this service to add a time series of predicted water levels of a measuring station in our system. 
The format is described below. If you have trouble committing data, please contact us at office@sobos.at.

# Request
PUT http://api.pegelalarm.at/api/station/import/1.0/{{unit}}/{{commonid}}/forecast

# URL placeholder
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| commonid      | 9272729-at      | yes       | The station's unique ID.
| unit | 9272729-at      | yes       | 	The provided unit. Use 'height' to provide water height in centimeter and 'flow' to provide water discharge in cubic metre per second.

# Request body
```JavaScript
{
	"creation_time": "2020-06-21 12:34:56",
	"certainty": "integer 0-100",
	"forecast": [{
		"value": "double",
		"sourceDate": "string"
	}]
}
```

# Attribute explanation
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| creation_time | 2018-09-17T18:27:36.345+01:00  | yes       | When was your forecast created? Format: yyyy-MM-dd'T'HH:mm:ss.SSSZ
| certainty     | 50              | yes       | A value between 0 and 100 that gives an indication of how certain the given values will actually appear.
| value         | 92.1            | yes       | The measured value - either a water height or water flow.
| sourceDate    | 2018-09-18T19:25:13.012+01:00 | yes | When was your value measured? Format: yyyy-MM-dd'T'HH:mm:ss.SSSZ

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