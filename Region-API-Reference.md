# Create

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/region</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

`        {
            "name": "Americas"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/region/{region_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 2,
                    "name": "Americas",
                    "area": 999999,
                    "population": 99999,
                    "subregions": 4,
                    "countries": 5,
                    "languages": 10,
                    "currencies": 10
                }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/region</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>
### Optional Parameters
The following optional parameters can be specified to narrow down the list of countries:
* subregion_id (integer) - filters for regions that contain the specified subregion
* language_id (integer) - filters for languages that speak the specified language
* currency_id (integer) - filters for currencies that use the specified currency

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

        {"regions":[
            {
                "id": 1,
                "name": "Americas",
                "area": 999999,
                "population": 99999,
                "subregions": 4,
                "countries": 5,
                "languages": 10,
                "currencies": 10
            },
            {
                "id": 2,
                "name": "Asia",
                "area": 999999,
                "population": 99999,
                "subregions": 4,
                "countries": 5,
                "languages": 10,
                "currencies": 10
            }
        ]}

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/region/{region_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

            {
                "id": 2,
                "name": "Asia",
                "area": 999999,
                "population": 99999,
                "subregions": 4,
                "countries": 5,
                "languages": 10,
                "currencies": 10
            }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/region/{region_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:

`        {
            "name": "Americas"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/region/{region_id}</td></tr>
</table>
Example JSON response:

            {
                "id": 2,
                "name": "Asia",
                "area": 999999,
                "population": 99999,
                "subregions": 4,
                "countries": 5,
                "languages": 10,
                "currencies": 10
            }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/region/{region_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>