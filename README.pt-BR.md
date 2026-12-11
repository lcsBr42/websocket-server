# websocket-server

> 🇺🇸 [Read in English](README.md)

Um servidor de chat bem pequeno em Go que mostra como **WebSockets** funcionam: os clientes conectam uma vez, mantêm a conexão aberta e mandam mensagens diretas (DMs) uns para os outros através do servidor.

## WebSocket em 30 segundos

Com HTTP comum o cliente precisa ficar perguntando ("polling"). Com WebSocket o cliente pergunta **uma vez**, a conexão fica aberta e o servidor pode enviar mensagens quando quiser.

![polling vs websocket](websocket.png)

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    C->>S: GET /ws-json (Upgrade: websocket)
    S-->>C: 101 Switching Protocols
    Note over C,S: a conexão fica aberta
    C->>S: mensagem
    S-->>C: mensagem
    S-->>C: mensagem (o servidor envia quando quiser)
```

## Como este servidor funciona

```mermaid
flowchart LR
    A[alice] -- "{target: bob, msg: oi}" --> S((servidor<br/>:8080))
    S -- "oi" --> B[bob]
    S -. "a cada 40s: lista de clientes" .-> A
    S -. "a cada 40s: lista de clientes" .-> B
```

1. O cliente conecta em `ws://localhost:8080/ws-json?nickname=<nome>`.
2. O servidor guarda o cliente num map em memória (`clients`) com status `online`.
3. O cliente envia JSON. O servidor repassa o `msg` para o cliente cujo nickname é igual ao `target`.
4. A cada 40 segundos o servidor envia para todos os clientes a lista completa de clientes conectados.
5. Enviar `"status": "offline"` faz o servidor responder `bye bye`, fechar a conexão e esquecer o cliente.

### Endpoints

| Endpoint | Tipo | O que faz |
|---|---|---|
| `/ws-json?nickname=<nome>` | WebSocket | Entra no chat e envia/recebe DMs |
| `/clients` | HTTP GET | Lista em JSON dos clientes conectados |

### Formato da mensagem

```json
{ "nickname": "alice", "msg": "oi bob", "target": "bob", "status": "online" }
```

| Campo | Significado |
|---|---|
| `msg` | Texto a entregar |
| `target` | Nickname de quem recebe |
| `status` | `online` para enviar, `offline` para sair |

### Estrutura do projeto

```
main.go                  # o servidor inteiro
node-client/client-ws.js # exemplo mínimo de cliente
websocket.png            # diagrama polling vs websocket
```

## Rodando

Precisa de **Go 1.20+**.

```sh
go run .
# [*] initialize ws-server   → ouvindo na porta :8080
```

## Brincando com ele

Você precisa de dois clientes para conversar. Abra **duas abas do navegador** (uma aba vazia `about:blank` serve), aperte F12 e cole isto no console de cada uma (troque o nickname da segunda aba para `bob`):

```js
const me = "alice"; // "bob" na outra aba
const ws = new WebSocket(`ws://localhost:8080/ws-json?nickname=${me}`);
ws.onmessage = e => console.log("got:", e.data);
const dm = (target, msg) => ws.send(JSON.stringify({ nickname: me, msg, target, status: "online" }));
const bye = () => ws.send(JSON.stringify({ nickname: me, status: "offline" }));
```

Depois teste:

```js
dm("bob", "oi bob")   // a aba do bob mostra: got: oi bob
dm("carol", "olá")    // você recebe: got: coul'd not find your target
bye()                 // você recebe: got: bye bye
```

Veja quem está conectado:

```sh
curl localhost:8080/clients
```

### Ou pelo Node (22+, que já tem `WebSocket` embutido)

Salve como `chat.mjs` e rode `node chat.mjs`:

```js
const open = n => new Promise(r => {
  const ws = new WebSocket(`ws://localhost:8080/ws-json?nickname=${n}`);
  ws.onmessage = e => console.log(`[${n}] got:`, e.data);
  ws.onopen = () => r(ws);
});
const alice = await open("alice"), bob = await open("bob");
alice.send(JSON.stringify({ nickname: "alice", msg: "oi bob", target: "bob", status: "online" }));
setTimeout(() => process.exit(0), 500);
// [bob] got: oi bob
```

### Ideias para explorar

- Espere 40 s com clientes conectados e veja a lista de clientes chegar.
- Feche uma aba sem chamar `bye()` e confira `/clients`: o cliente continua na lista (veja abaixo).
- Adicione um broadcast: quando `target` estiver vazio, envie o `msg` para todos.
- Inclua o nickname de quem enviou na mensagem entregue, para quem recebe saber quem escreveu.

## Pegadinhas

| Problema | Por quê |
|---|---|
| `node node-client/client-ws.js` falha com `Sent before connected` | Ele chama `send()` antes da conexão abrir. Envie dentro do `ws.onopen`, como nos exemplos acima. |
| Uma aba fechada continua em `/clients` | O servidor só remove clientes que enviam `"status": "offline"`. Uma conexão que caiu não é removida. |
| Vem um campo chamado `omitempty` no JSON | A tag `json:"omitempty"` em `WebSocketConnection` dá esse nome ao campo em vez de escondê-lo. `json:"-"` esconderia. |
| Crashes aleatórios com muitos clientes | O map `clients` é compartilhado entre goroutines sem lock. Serve para aprender, não para produção. |
| `address already in use` | Outra coisa está usando a porta 8080. Pare ela ou mude a porta em `main()`. |
