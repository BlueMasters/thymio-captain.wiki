The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `GET /info`

Returns information based on the cookie.

Example:

    {
      "cardId": "<MY-CARD-ID>"
      "isAdmin": false
    }

### `GET /card/<ID>`

Returns the information of the card with the id `cardId`

Example:

    {
      "cardId": "<MY-CARD-ID>"
      "program": "SGVsbG8K"
    }

### `PUT /card/<ID>`

Set the content of the card.

Payload:

    {
        "program": "Q291Y291Cg=="
    }

### `PUT /robot/<NAME>/card/<ID>` (admin)

Associates the robot with the card.
This command requires a valid "admin" cookie in the headers's request.

Payload: empty

### `DELETE /robot/<NAME>/card` (admin)

Dissociates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `GET /card/<ID>/run`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/stop`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/upload`

Upload the code to the associated robot. Returns an error if the robot is not associated.

### `GET /robot/<NAME>` (admin)

Returns the status of a robot

### `PUT /robot/<NAME>` (admin)

Add or update a robot

Payload:

    {
        "url": "https://my-secure-robot:8080/prod"
    }

### `DELETE /robot/<NAME>` (admin)

Delete the robot

### `GET /robots` (admin)

Returns the list of all known robots with the associated card

    [
        {
            "name":"red",
            "url":"https://my-secure-robot:8080/prod",
            "cardId":""
        },
        {
            "name":"blue",
            "url":"http://my-robot:8090/devel",
            "cardId":"very-long-card-id"
        }
    ]
