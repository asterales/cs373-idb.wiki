# Create

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/language</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

`        {
            "iso": "en",
            "name": English
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/language/{langue_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 2,
                    "iso": "en",
                    "name": "English",
                    "countries": 1,
                    "regions": 1,
                    "subregion": 1
                }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/language</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>
### Optional Parameters
The following optional parameters can be specified to narrow down the list of countries:
* subregion_id (integer) - filters languages for being spoken in the specified subregion
* region_id (integer) - filters languages for being spoken in the specified region

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

        {"languages":[
            {
                "id": 1,
                "iso": "en",
                "name": "English",
                "countries": 1,
                "regions": 1,
                "subregion": 1
            },
            {
                "id": 2,
                "iso": "sp",
                "name": "Spanish",
                "countries": 1,
                "regions": 1,
                "subregion": 1
            }
        ]}

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/language/{language_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

            {
                "id": 1,
                "iso": "en",
                "name": "English",
                "countries": 1,
                "regions": 1,
                "subregion": 1
            }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/language/{language_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:

`        {
            "iso": "en",
            "name": "English"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/api/v1/language/{language_id}</td></tr>
</table>
Example JSON response:

            {
                "id": 1,
                "iso": "en",
                "name": "English",
                "countries": 1,
                "regions": 1,
                "subregion": 1
            }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/api/v1/language/{language_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>