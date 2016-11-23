Use this service to log into the PegelAlarm system using a username and password. If you don't have a username and password write us to office@sobos.at

# Request: 
POST https://api.pegelalarm.at/api/login

# Parameters
none

# Body
```JavaScript
{
    "username": string,
    "password": string,
    "deviceId": string,
    "deviceType": string
}
```

| Attribute     | Required        | Default value   | Example         | Description
| ------------- | --------------- | --------------- | --------------- | -----------
| username      | yes             |                 | john_doe        | Your unique username.
| password      | yes             |                 | **********      | Choose a wise password.
| deviceId      | no              |                 | 91239487239874  | A unique id for the requesting device.
| deviceType    | yes             |                 | IOS             | Allowed values: IOS, ANDROID, UNKNOWN

## Example
_POST https://api.pegelalarm.at/api/login_

# Response
```
{ 
    "username": string,
    "roles": [string],
    "realms": [{
        "path": string,
        "name": string
    }],
    "apiKey": string
}
```

## Errors
| Code          | Description     | 
| ------------- | --------------- | 
| 401           | Bad Credentials |


# Notes:
Store the apiKey on the client side. You will need it to create a authentication token which is needed for every single request to the PegelAlarm backend.