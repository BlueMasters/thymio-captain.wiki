The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

In case of error, the methods return the following:

    {
        "errorDescription": "REASON-WHY-IT-FAILS"
    }

If a method is not expected to return a specific content, it ususally returns:

    {
        "result": "done"
    }

## Authorization

Some methods require _admin_ privileges. The API accepts 2 authorization mechanisms.

### Authorization header

The recommended way is to use the `Authorization` header:

    Authorization: Cookie MTQ1NTYzMjUzMn...
    
The first token of the header's value must be `Cookie` and the second token is the value of the `session-key`
cookie that the application received while visiting the **www.thymio.tk** web site. Note that this second token
is secured using strong cryptography and is hard to fake or to guess.

### Cookie

The other authorization way is just to pass the `session-key`cookie as you received it from **www.thymio.tk**.

## Info Method

### `GET /info`

Returns information based on the authorization.

Example:

    {
      "cardId": "<VERY-LONG-CARD-ID>",
      "isAdmin": false
    }

if you don't provide a valid authorization, you will get:

    {
      "cardId": "",
      "isAdmin": false
    }

## Cards management methods

### `GET /card/<ID>`

Returns the information of the card with the id `cardId`

Example:

    {
      "cardId": "<VERY-LONG-CARD-ID>",
      "program": "SGVsbG8K",
      "notes": "My first program"
    }
    
The program is encoded using base64 and will be passed "as-is" to the robot.

### `PUT|POST /card/<ID>`

Set the content of the card.

The payload of the card just contains the program encoded in base64:

    {
        "program": "Q291Y291Cg==",
        "notes": "My greatest program"
    }

## Robots management methods

### `GET /robots` (admin)

Returns the list of all known robots with the associated card.
This method requires a valid "admin" authorization.

    [
        {
            "name":"red",
            "url":"https://my-secure-robot:8080/prod",
            "cardId":"VERY-LONG-CARD-ID"
        },
        {
            "name":"blue",
            "url":"http://my-robot:8090/devel",
            "cardId":""
        }
    ]

### `GET /robot/<NAME>` (admin)

Returns the status of a robot.
This method requires a valid "admin" authorization.


    {
      "name": "red",
      "url": "https://my-secure-robot:8080/prod",
      "cardId": "VERY-LONG-CARD-ID"
    }

### `PUT /robot/<NAME>` (admin)

Add or update a robot
This method requires a valid "admin" authorization.

The name is given in th URL, so the payload contains just the URL of the robot:

    {
        "url": "https://my-secure-robot:8080/prod"
    }
    
If everything is fine, you get the following response:
 
    {
        "result": "done"
    }

### `DELETE /robot/<NAME>` (admin)

Delete the robot.
This method requires a valid "admin" authorization.

If everything is fine, you get the following response:
 
    {
        "result": "done"
    }
    
Note that if you try to delete a non-existing robot you will still receive a "result: done". 


### `GET /robot/<NAME>/ping` (admin)

Send the ping command to the robot.
This method requires a valid "admin" authorization.

This method returns a copy of what it received from the robot. If the server can't reach the robot, you
will get something like this:

    {
        "errorDescription": "Get http://...: dial tcp ...: getsockopt: connection refused"
    }

## Robot/Card associations

### `PUT|POST /robot/<NAME>/card/<ID>` (admin)

Associates the robot with the card.
This method requires a valid "admin" authorization.

Payload: empty

### `DELETE /robot/<NAME>/card` (admin)

Dissociates the robot with the session.
This method requires a valid "admin" authorization.


## Robot control

The following methods are used to control the robot associated with a card and require no authorization.

### `GET /card/<ID>/ping`

Send the `ping`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/run`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `GET /card/<ID>/stop`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `GET|PUT|POST /card/<ID>/upload`

Upload the code to the associated robot. Returns an error if the robot is not associated.
