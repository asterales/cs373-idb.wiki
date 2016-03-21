# Introduction

This section provides documentation for the RESTful API. 

# Countries
## Create
<table>
<tr><td>Resource URI</td><td>/country</td></tr>
<tr><td>Method</td><td>POST</td></tr>
<tr><td>Expected Status Code</td><td>201</td></tr>
</table>

### Request
The create method expects a JSON formatted request body following this example format:

       `  {
            "name": "United States of America",
            "lat": 38,
            "lng": -97,
            "region": "Americas",
            "population": 321645000,
            "languages": [
                "en"
            ],
            "currencies": [
                "USD",
                "USN",
                "USS"
            ],
            "borders": [
                "CAN",
                "MEX"
            ]
        }`

List
Get
Update
Remove

# Regions
Create
List
Get
Update
Remove

# Languages
Create
List
Get
Update
Remove

# Currency
Create
List
Get
Update
Remove