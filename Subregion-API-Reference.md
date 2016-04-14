# Create

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/subregion</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

`        {
            "name": "North America"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/subregion/{subregion_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 1,
                    "name": "North America",
                    "languages": 1,
                    "region": "Americas",
                    "countries": 1,
                    "currencies": 1    
                }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/subregion</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>
### Optional Parameters
The following optional parameters can be specified to narrow down the list of countries:
* region_id (integer) - filters for subregions within the specified region
* language_id (integer) - filters for subregions that speak the specified language
* currency_id (integer) - filters for subregions that use the specified currency

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

        {"subregions":[
            {
                 "id": 1,
                 "name": "North America",
                 "languages": 1,
                 "region": "Americas",
                 "countries": 1,
                 "currencies": 1    
            },
            {
                 "id": 2,
                 "name": "South America",
                 "languages": 1,
                 "region": "Americas",
                 "countries": 1,
                 "currencies": 1    
            }
        ]}

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/subregion/{subregion_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

            {
                    "id": 1,
                    "name": "North America",
                    "languages": 1,
                    "region": "Americas",
                    "countries": 1,
                    "currencies": 1    
            }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/subregion/{subregion_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:

`        {
            "name": "Americas"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/subregion/{subregion_id}</td></tr>
</table>
Example JSON response:

            {
                    "id": 1,
                    "name": "North America",
                    "languages": 1,
                    "region": "Americas",
                    "countries": 1,
                    "currencies": 1    
            }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/subregion/{subregion_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>