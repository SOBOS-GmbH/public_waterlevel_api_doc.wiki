Use this service to add a time series of predicted water levels of a measuring station in our system. 
The format is described below. If you have trouble committing data, please contact us at office@sobos.at.

**Attention**: When calling this API all previous forecast values of this station are deleted!

# Request
PUT https://api.pegelalarm.at/api/station/import/1.0/{{unit}}/{{commonid}}/forecast

# URL placeholder
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| unit | 9272729-at      | yes       | 	The provided unit. Use 'height' to provide water height in centimeter and 'flow' to provide water discharge in cubic metre per second.
| commonid      | 9272729-at      | yes       | The station's unique ID.

# Request body
```JavaScript
{
	"creationDate": "date and time",
	"forecast": [{
		"value": "double",
                "minValue": "double",
                "maxValue": "double",
		"sourceDate": "date and time"
	}]
}
```

# Attribute explanation
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| creationDate  | 2018-09-17T18:27:36.345+01:00  | yes       | When was your forecast created? Format: yyyy-MM-dd'T'HH:mm:ss.SSSZ
| value         | 92.1            | yes       | The most probable forecasted value - either a water height or water flow.
| minValue      | 80.3            | optional  | The probably lowest forecasted value - either a water height or water flow.
| maxValue      | 99.5            | optional  | The probably highest forecasted value - either a water height or water flow.
| sourceDate    | 2018-09-18T19:25:13.012+01:00 | yes | For when is the given value predicted to occure? Format: yyyy-MM-dd'T'HH:mm:ss.SSSZ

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