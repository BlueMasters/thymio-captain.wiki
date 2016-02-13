The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `get /isadmin`

Checks if a connection is from an admin

### `get /card/<ID>`

Returns the status of a session
 
### `put /card/<ID>/program`

The body of the request is the JSON encoded program.

### `get /card/<ID>/program`

The body of the answer is the JSON encoded program.

### `put /card/<ID>/robot/<IP>` (admin)

Associates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `del /card/<ID>/robot/<IP>` (admin)

Dissociates the robot with the session.
This command requires a valid "admin" cookie in the headers's request.

### `get /card/<ID>/run`

Send the `run`command to the associated robot. Returns an error if the robot is not associated.

### `get /card/<ID>/stop`

Send the `stop`command to the associated robot. Returns an error if the robot is not associated.

### `get /card/<ID>/upload`

Upload the code to the associated robot. Returns an error if the robot is not associated.

### `get /robot/<IP>` (admin)

Returns the status of a robot

### `put /robot/<IP>` (admin)

Add or update a robot

Arguments: Name (optional)

### `del /robot/<IP>` (admin)

Delete the robot

### `get /robots` (admin)

Returns the list of all known robots with the associated card
