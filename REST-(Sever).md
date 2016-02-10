The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `put /program/<ID>`

The body of the request is the JSON encoded program.

### `get /program/<ID>`

The body of the answer is the JSON encoded program.

### `put /robot/<ID>`

Parameter: `robot: IpAddress`

Associates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `del /robot/<ID>`

Dissociates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `get /run/<ID>`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `get /stop/<ID>`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `get /upload/<ID>`

Upload the code to the associated robot. Returns an error if the robot is not associated.

