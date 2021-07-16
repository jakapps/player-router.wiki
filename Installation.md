# Installation

## 1 - Deploy Player Router server

```
docker run -p 8090:8090 -p 3002:3002 -p 3003:3003 --env ADMIN_PASSWORD=choose_admin_password --env GAMESERVER_PASSWORD=choose_gameserver_password jakapps/player-router:2.1.2
```

### Env vars

<code>ADMIN_PASSWORD</code> Sets a password for the admin account (default admin123).
<br /><code>GAMESERVER_ACCOUNT</code> Sets a password for the game server account (default gameserver123).

| :exclamation: The default passwords are fine for local testing environments but should not be used for production. |
| -----------------------------------------------------------------------------------------------------------------------------|

| :information_source: The admin and gameserver accounts are currently functionally identical, however this is intended to change in the future. |
| -------- |

You should use the gameserver account to connect your gameservers to Player Router, and the admin account to connect via the console. 

### Ports

<code>8090</code> Exposes REST endpoints for game clients to query.
</br><code>3002</code> Exposes websocket server for gameservers to connect to.
</br><code>3003</code> Exposes websocket server for console client to connect to. Only needed if you intend to use the console.

## 2 - Implement the Javascript SDK within your game server
```
npm install --save player-router-js-sdk
```

```typescript
import { PlayerRouterSingleton } from "player-router-js-sdk";

const config = {
    playerRouterURL: ["your.player-router-server.com"],
    gameServerURL: "this-game-server-url.com",
    user: "gameserver",
    password: "gameserver123",
    labels: {
        stage: "prod",
        version: "1.0.0"
    }
};

PlayerRouterSingleton.Setup(config);

const updatePlayerCount = (playerCount: number) => {
    PlayerRouterSingleton.Get().setPlayerCount(playerCount);
};

```

## 3 - Query Player Router from your game client

```
GET your.player-router-server.com/getGameServer?version=1.0.0
```

Will return a non-full server with the highest number of players matching the label <code>{ version: "1.0.0" }</code>, with the following response body:

```json
{
  "msg": "",
  "gameServerURL": "this-game-server-url.com"
}
```

If no matching servers are available, the following will be returned:

```json
{
  "msg": "No game servers available",
  "gameServerURL": ""
}
```

More information about this endpoint on the <a href="https://github.com/jakapps/player-router/wiki/REST-API#get-getgameserver">REST API docs</a>.

## (Optional) Add the Console to your deployment

You can deploy your own console with:

```
docker run jakapps/player-router-console:1.0.2 -p 8080:8080
```