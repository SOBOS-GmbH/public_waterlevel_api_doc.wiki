Use this service to add a newly measured value of your measuring station to a station you've previously created in our system. 
The format is described below. If you have trouble committing data, please contact us at office@sobos.at.

# Request
PUT http://api.pegelalarm.at/api/station/import/1.0/{{unique_station_id}}/values

# URL placeholder
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| {{unique_station_id}} | 9272729 | yes       | a unique station_id

# Request body
```JavaScript
{ 
    "values": [{
        "value": double,
        "type": string, 
        "unit": string, 
        "sourceDate": string 
    }]
}
```

# Attribute explanation
| Name          | Example(s)      | Mandatory | Description
| ------------- | --------------- | --------- | -----------
| value         | 92.1            | yes       | The measured value - either a water height or water flow.
| type          | height or flow  | yes       | Is your value a height or a flow value?
| unit          | cm or m3s       | yes       | Is your unit cm or m3s?
| sourceDate    | 11.02.1982T03:43:29+01:00 | yes | When was your value measured? Format: dd.MM.yyyyThh:mm:ssT

# HTTP Headers
| Header name   | Example         | 
| ------------- | --------------- |
| X-AUTH-TOKEN  | wildcharactersappear |

If you don't have an authentication token yet, learn how [[Creating an authentication token]] works.

# Response
```JavaScript
?
```