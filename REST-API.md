Player router offers a REST API that game clients can query to receive data about available servers.

## GET /getGameServer 

Query Player Router for the most suitable game server to connect to.
'Suitable' is defined as:
* Server is not already full with players
* Server with highest (non-full) number of players is prioritised 
* Server is currently connected to the Player Router server. Disconnected servers are never returned.

### Query params

Filter servers by providing labels in the query params.
Eg:

```
/getGameServer?foo=bar // Only returns a server with label 'foo' containing value 'bar'
```

### Response body

Response body format is as follows:

```
{
    msg: string,
    gameServerURL: string
}
```

# GET /getGameServers