Use this service to log into the PegelAlarm system using a username and password. If you don't have a username and password request it at https://pegelalarm.at/create_api_user.php or write to office@sobos.at.

# Request
POST https://api.pegelalarm.at/api/login

# URL-Parameters
none

# Request Headers
| Key           | Value        
| ------------- | ---------------
| Content-Type  | application/json
| Accept        | application/json            
| Accept-Charset| utf-8

# Request-Body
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
| username      | yes             |                 | john@email.com  | Your given username (email address).
| password      | yes             |                 | **********      | Your given password.
| deviceId      | no              |                 | 91239487239874  | A unique id for the requesting device.
| deviceType    | no              |                 | UNKNOWN         | Suggested value: UNKNOWN. Allowed values: UNKNOWN, IOS, ANDROID


## Example
_POST https://api.pegelalarm.at/api/login_
```JavaScript
{
    "username": "john@email.com",
    "password": "honeypot"
}
```


# Response Body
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

## Attributes
| Name          | Optional        | Example         | Description
| ------------- | --------------- | --------------- | -----------
| username      | no              | john@email.com  | Your unique username (email address).
| roles         | yes             | ?               | List of roles this user has.
| realms        | yes             |                 | A list of realm objects.
| realms.path   | no              | ?               | A realm path.
| realms.name   | no              | admin           | A realm name.
| apiKey        | no              | 641d0ede-86bf-4d2f-cbf5-b213bf2fe2a9 | A string to secure follow-up API calls to the PegelAlarm backend. See notes below.


## Errors
| Code          | Description     | 
| ------------- | --------------- | 
| 401           | Bad Credentials |


# Notes:
Store the **apiKey** on the client side. You will need it later on to [create an authentication token](Creating-an-authentication-token) which is needed for every single request to the PegelAlarm backend.