# Create

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/currency</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

`        {
            "code": "USD",
            "name": "US Dollar"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/currency/{currency_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar",
                    "countries": 1,
                    "regions": 1,
                    "subregions": 1
                }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/currency</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>
### Optional Parameters
The following optional parameters can be specified to narrow down the list of countries:
* subregion_id (integer) - filters currencies for being used in the specified subregion
* region_id (integer) - filters currencies for being used in the specified region

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

        {"currencies":[
            {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar",
                    "countries": 1,
                    "regions": 1,
                    "subregions": 1
            },
            {
                    "id": 2,
                    "code": "NOR",
                    "name": "Norway Kroner",
                    "countries": 1,
                    "regions": 1,
                    "subregions": 1
            }
        ]}

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

            {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar",
                    "countries": 1,
                    "regions": 1,
                    "subregions": 1
            }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:

`        {
            "code": "USD",
            "name": "US Dollar"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/currency/{currency_id}</td></tr>
</table>
Example JSON response:

            {
                    "id": 1,
                    "code": "USD",
                    "name": "US Dollar",
                    "countries": 1,
                    "regions": 1,
                    "subregions": 1
            }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>