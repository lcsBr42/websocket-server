# websocket-server

> 🇧🇷 [Leia em Português](README.pt-BR.md)

A tiny chat server in Go that shows how **WebSockets** work: clients connect once, keep the connection open, and send each other direct messages (DMs) through the server.

## WebSocket in 30 seconds

With plain HTTP the client has to keep asking ("polling"). With a WebSocket the client asks **once**, the connection stays open, and the server can push messages whenever it wants.

![polling vs websocket](websocket.png)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /ws-json (Upgrade: websocket)
    S-->>C: 101 Switching Protocols
    Note over C,S: connection stays open
    C->>S: message
    S-->>C: message
    S-->>C: message (server can push anytime)
```

## How this server works

```mermaid
flowchart LR
    A[alice] -- "{target: bob, msg: hi}" --> S((server<br/>:8080))
    S -- "hi" --> B[bob]
    S -. "every 40s: list of clients" .-> A
    S -. "every 40s: list of clients" .-> B
```

1. A client connects to `ws://localhost:8080/ws-json?nickname=<name>`.
2. The server stores it in an in-memory map (`clients`) with status `online`.
3. The client sends JSON. The server forwards `msg` to the client whose nickname matches `target`.
4. Every 40 seconds the server sends every client the full list of connected clients.
5. Sending `"status": "offline"` makes the server answer `bye bye`, close the connection and forget the client.

### Endpoints

| Endpoint | Type | What it does |
|---|---|---|
| `/ws-json?nickname=<name>` | WebSocket | Join the chat and send/receive DMs |
| `/clients` | HTTP GET | JSON list of connected clients |

### Message format

```json
{ "nickname": "alice", "msg": "hi bob", "target": "bob", "status": "online" }
```

| Field | Meaning |
|---|---|
| `msg` | Text to deliver |
| `target` | Nickname of who receives it |
| `status` | `online` to send, `offline` to leave |

### Project layout

```
main.go                  # the whole server
node-client/client-ws.js # minimal client example
websocket.png            # polling vs websocket diagram
```

## Run it

Needs **Go 1.20+**.

```sh
go run .
# [*] initialize ws-server   → listening on :8080
```

## Play with it

You need two clients to chat. Open **two browser tabs** (an empty `about:blank` tab works), press F12, and paste this into each console (change the nickname in the second tab to `bob`):

```js
const me = "alice"; // "bob" in the other tab
const ws = new WebSocket(`ws://localhost:8080/ws-json?nickname=${me}`);
ws.onmessage = e => console.log("got:", e.data);
const dm = (target, msg) => ws.send(JSON.stringify({ nickname: me, msg, target, status: "online" }));
const bye = () => ws.send(JSON.stringify({ nickname: me, status: "offline" }));
```

Then try:

```js
dm("bob", "hi bob")   // bob's tab prints: got: hi bob
dm("carol", "hello")  // you get: got: coul'd not find your target
bye()                 // you get: got: bye bye
```

See who is connected:

```sh
curl localhost:8080/clients
```

### Or from Node (22+, which has `WebSocket` built in)

Save as `chat.mjs` and run `node chat.mjs`:

```js
const open = n => new Promise(r => {
  const ws = new WebSocket(`ws://localhost:8080/ws-json?nickname=${n}`);
  ws.onmessage = e => console.log(`[${n}] got:`, e.data);
  ws.onopen = () => r(ws);
});
const alice = await open("alice"), bob = await open("bob");
alice.send(JSON.stringify({ nickname: "alice", msg: "hi bob", target: "bob", status: "online" }));
setTimeout(() => process.exit(0), 500);
// [bob] got: hi bob
```

### Ideas to explore

- Wait 40 s with clients connected and watch the client list arrive.
- Close a tab without calling `bye()` and check `/clients`: the client is still listed (see below).
- Add a broadcast: when `target` is empty, send `msg` to everyone.
- Add the sender's nickname to the delivered message so the receiver knows who wrote it.

## Gotchas

| Problem | Why |
|---|---|
| `node node-client/client-ws.js` fails with `Sent before connected` | It calls `send()` before the connection opens. Send inside `ws.onopen` instead, like the snippets above. |
| A closed tab still shows in `/clients` | The server only removes clients that send `"status": "offline"`. A dropped connection isn't removed. |
| You also receive a field called `omitempty` | The `json:"omitempty"` tag on `WebSocketConnection` names the field instead of hiding it. `json:"-"` would hide it. |
| Random crashes with many clients | The `clients` map is shared between goroutines without a lock. Fine for learning, not for production. |
| `address already in use` | Something else is on port 8080. Stop it, or change the port in `main()`. |
