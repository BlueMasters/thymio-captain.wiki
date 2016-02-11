The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `get /isadmin>`

Checks if a connection is from an admin

### `get /session/<ID>`

Returns the status of a session
 
### `put /session/<ID>/program`

The body of the request is the JSON encoded program.

### `get /session/<ID>/program`

The body of the answer is the JSON encoded program.

### `put /session/<ID>/robot/<IP>` (admin)

Associates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `del /session/<ID>/robot/<IP>` (admin)

Dissociates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `get /session/<ID>/run`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `get /session/<ID>/stop`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `get /session/<ID>/upload`

Upload the code to the associated robot. Returns an error if the robot is not associated.

### `get /associations` (admin)

Returns a list of associations

### `get /robot/<IP>` (admin)

Returns the status of a robot

### `put /robot/<IP>` (admin)

Add or update a robot

Arguments: Name (optional)

### `del /robot/<IP>` (admin)

Delete the robot

### `get /robots` (admin)

Returns the list of all known robots
