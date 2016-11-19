# Login and ApiKey creation

Logging in using a username and password. If you don't have a username and password write us an email to office@sobos.at

## Resource URL: 
https://api.pegelalarm.at/api/login

## Method
POST

## Parameters
none

## Request
```JavaScript
{
    "username": string,
    "password": string,
    "deviceId": [string],
    "deviceType": string
}
```

| Attribute     | Required        | Default value   | Example         | Description
| ------------- | --------------- | --------------- | --------------- | -----------
| deviceId      | no              |                 | 91239487239874  | A unique id for the requesting device.
| deviceType    | yes             |                 | 91239487239874  | Allowed values: IOS, ANDROID, UNKNOWN

## Example Request
_POST https://api.pegelalarm.at/api/login_

## Response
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

Notes:
* apiKey: Unique for every user. System creates it, if not already existing