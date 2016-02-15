The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `GET /info`

Returns information based on the cookie.

    {
        "cardid": "<CardId>",
        "isadmin": true/false
    }

### `GET /card/<ID>`

Returns the card's data based on this CardId

    {
        "cardid": "<CardId>",
        "program": "CgwNDg=="
    }

### `PUT /card/<ID>`

Set the content of the cars.

Payload:
    {
        "program": "CgwNDg=="
    }


### `PUT /robot/<URL>/card/<ID>` (admin)

Associates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

Payload: empty

### `DELETE /robot/<URL>/card` (admin)

Dissociates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `GET /card/<ID>/run`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/stop`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/upload`

Upload the code to the associated robot. Returns an error if the robot is not associated.

### `GET /robot/<URL>` (admin)

Returns the status of a robot

### `PUT /robot/<URL>` (admin)

Add or update a robot

Payload:

    {
        "name": "RobotName"
    }

### `DELETE /robot/<IP>` (admin)

Delete the robot

### `GET /robots` (admin)

Returns the list of all known robots with the associated card

    [
        {
            "url":"192.168.1.1",
            "Name":"red",
            "cardid":""
        },
        {
            "url":"192.168.1.2",
            "name":"blue",
            "cardid":"very-long-card-id"
        }
    ]
