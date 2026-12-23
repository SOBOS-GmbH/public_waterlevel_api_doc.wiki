This service is for testing purposes without login/authentication. It allows access to 2 stations (Rhein/Bonn, 2710080-de; Krems/Kremsmünster, 205641-at) only: Search them stations and download their current water height / discharge values from the PegelAlarm backend. The format is described below. If you wish to download CSV-Files or WaterML 2.0, please contact us at office@sobos.at.

To use the fully featured version of this service use [[Download current water data]].

# Request

## Method
```JavaScript
GET 
```

## URL
```JavaScript
https://api.pegelalarm.at/api/station/1.0/a/<<mnemonic>>/list
```

Example value for Mnemonic: test_evaluation

## URL Parameters / Filters
| Name          | Example(s)      | Description
| ------------- | --------------- | -----------
| mnemonic      | test_evaluation | Use this mnemonic for testing.
| countryCode   | AT              | An [ISO 3166-1 alpha-2 country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)
| requestdateFrom | 31.03.2015T07:57:41%2B0200 | Deliver only data that has changed after this given time and date. **Format:** _dd.MM.yyyy'T'HH:mm:ssZ_
| commonid      | "205641-at" or "205641-at,2710080-de" | A station ID, or a comma-separated list of station IDs. 
| q             | Rhein, Bonn, Krems, Kremsmünster (or parts of these words) | Text search on the following fields: _stationName, water, region_. Several words, separated by spaces, commas or semicolons, are combined with AND: a station has to contain each of them in at least one of these fields, e.g. `Linz Donau`. Not case-sensitive.


## Body
none

## Example
* https://api.pegelalarm.at/api/station/1.0/a/test_evaluation/list?countryCode=at


# Response
See [[Download current water data]] for all details about the response from the API.