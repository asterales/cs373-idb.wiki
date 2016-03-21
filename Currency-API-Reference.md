# Create

## Request
<table>
<tr><td>Resource URI</td><td>/currency</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

`        {
            "name": "USD"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/currency/{currency_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 2,
                    "name": "USD"
                }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/currency</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

        [
            {
                "id": 1,
                "name": "USD"
            },
            {
                "id": 2,
                "name": "USS"
            }
        ]

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

            {
                "id": 2,
                "name": "USD"
            }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:

`        {
            "name": "USD"
        }  `

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/currency/{currency_id}</td></tr>
</table>
Example JSON response:

            {
                "id": 2,
                "name": "USD"
            }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/currency/{currency_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>