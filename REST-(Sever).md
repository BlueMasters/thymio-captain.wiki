The URL for the project are prefixed with

    http[s]://api.thymio.tk/v1

The following endpoints are used

### `get /start/<ID>`

### `put /save/<ID>`

The body of the request is the JSON encoded program.

### `get /associate/<ID>`

Parameter: `robot: IpAddress`

### `get /dissociate/<ID>`

### `get /run/<ID>`

Send the `run`command to the associated robot.

### `get /stop/<ID>`

Send the `stop`command to the associated robot.

### `get /upload/<ID>`

Upload the code to the associated robot.

## Alias

The URL `http[s]://thymio.tk/start/<ID>` and `http[s]://www.thymio.tk/start/<ID>` are redirected to `http[s]://api.thymio.tk/start/<ID>`.
