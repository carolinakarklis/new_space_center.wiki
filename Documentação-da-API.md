
## Intro: Autenticação e ambiente de produção

Caso prefira utilizar o ambiente de produção, utilize o domínio `https://new-space-center-5a79882744b3.herokuapp.com` como URL base.

Todos endpoints precisam de um header de autenticação `Bearer Token`. Esse é o token configurado no Heroku: `ec68339123cd4cc913ea19ec970c96d4`

## Endpoints

**GET https://new-space-center-5a79882744b3.herokuapp.com/api/v1/space_vehicles**

_cURL_

`curl --location --request GET 'https://new-space-center-5a79882744b3.herokuapp.com/api/v1/space_vehicles' \
--header 'Authorization: Bearer ec68339123cd4cc913ea19ec970c96d4'`

_Retorno_

`{
    "data": [
        {
            "id": "1",
            "type": "space_vehicle",
            "attributes": {
                "name": "Foguete",
                "km_per_hour": 200,
                "travel_count": 0
            },
            "relationships": {
                "agency": {
                    "data": {
                        "id": "1",
                        "type": "agency"
                    }
                },
                "vehicleable": {
                    "data": {
                        "id": "1",
                        "type": "rocket"
                    }
                }
            }
        }
    ]
}`

***

**POST https://new-space-center-5a79882744b3.herokuapp.com/api/v1/space_vehicles**

**Body**

`
{
    "space_vehicle": {
        "name": "Bus 2.0",
        "km_per_hour": 200,
        "agency_id": 1,
        "space_bus_attributes": {
            "fuel_days": 100,
            "max_crew": 20
        }
    }
}
`

_cURL_

`curl --location --request POST 'https://new-space-center-5a79882744b3.herokuapp.com/api/v1/space_vehicles' \
--header 'Authorization: Bearer ec68339123cd4cc913ea19ec970c96d4' \
--header 'Content-Type: application/json' \
--data-raw '{
    "space_vehicle": {
        "name": "Bus 2.0",
        "km_per_hour": 200,
        "agency_id": 1,
        "space_bus_attributes": {
            "fuel_days": 100,
            "max_crew": 20
        }
    }
}'`

_Retorno_

`{
    "data": {
        "id": "2",
        "type": "space_vehicle",
        "attributes": {
            "name": "Bus 2.0",
            "km_per_hour": 200,
            "travel_count": 0
        },
        "relationships": {
            "agency": {
                "data": {
                    "id": "1",
                    "type": "agency"
                }
            },
            "vehicleable": {
                "data": {
                    "id": "1",
                    "type": "space_bus"
                }
            }
        }
    }
}`

***
