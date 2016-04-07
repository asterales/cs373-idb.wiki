# Create

## Request
<table>
<tr><td>Resource URI</td><td>/country</td></tr>
<tr><td>Method</td><td>POST</td></tr>
</table>
The create method expects a JSON formatted request body following this example format:

       {
            "name": "United States of America",
            "lat": 38,
            "lng": -97,
            "region": "Americas",
            "population": 321645000,
            "capital": "Washington, DC",
            "area": 999999,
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
        }

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/country/{country_id}</td></tr>
</table>
Example JSON response:

                                    {
                      "countries": [
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Montreal",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "1",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "Canada",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        },
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Washington, DC",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "2",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "United States",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        }
                      ]
                    }

# List
## Request
<table>
<tr><td>Resource URI</td><td>/country</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>
### Optional Parameters
The following optional parameters can be specified to narrow down the list of countries:
* id (integer)
* region_id (integer)
* language_id (integer)
* currency_id (integer)

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

         [
                                {
                      "countries": [
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Montreal",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "1",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "Canada",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        },
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Washington, DC",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "2",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "United States",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        }
                      ]
                    }
        ]

# Get
## Request
<table>
<tr><td>Resource URI</td><td>/country/{country_id}</td></tr>
<tr><td>Method</td><td>GET</td></tr>
</table>

## Response

<table>
<tr><td>Expected Status Code</td><td>200</td></tr>
</table>

Example JSON response:

                                  {
                      "countries": [
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Montreal",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "1",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "Canada",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        },
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Washington, DC",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "2",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "United States",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        }
                      ]
                    }




# Update
## Request
<table>
<tr><td>Resource URI</td><td>/country/{country_id}</td></tr>
<tr><td>Method</td><td>PUT</td></tr>
</table>
The update method expects JSON formatted object like the following example:
         
      `                    {
                      "countries": [
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Montreal",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "1",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "Canada",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        },
                        {
                          "area": "1000",
                          "borders": [
                            {
                              "id": 1,
                              "name": "MEX"
                            }
                          ],
                          "capital": "Washington, DC",
                          "currencies": [
                            {
                              "code": "CAN",
                              "id": 1,
                              "name": null,
                              "unicode": null
                            },
                            {
                              "code": "USD",
                              "id": 2,
                              "name": null,
                              "unicode": null
                            }
                          ],
                          "id": "2",
                          "languages": [
                            {
                              "id": 1,
                              "iso_code": "en",
                              "name": null
                            },
                            {
                              "id": 2,
                              "iso_code": "fr",
                              "name": null
                            }
                          ],
                          "lat": "38",
                          "lng": "-97",
                          "name": "United States",
                          "population": "321645000",
                          "region": "Americas",
                          "subregion": "North America"
                        }
                      ]
                    }`

## Response

<table>
<tr><td>Expected Status Code</td><td>201</td></tr>
<tr><td>Location Header</td><td>/country/{country_id}</td></tr>
</table>
Example JSON response:

                {
                    "id": 2,
                    "name": "United States of America",
                    "lat": 38,
                    "lng": -97,
                    "area": 999999,
                    "population": 321645000,
                    "region": "Americas",
                    "capital": "Washington, DC",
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
                }

# Remove

## Request
<table>
<tr><td>Resource URI</td><td>/country/{country_id}</td></tr>
<tr><td>Method</td><td>DELETE</td></tr>
</table>

## Response
<table>
<tr><td>Expected Status Code</td><td>204</td></tr>
</table>