# API reference

Most of the 28 projects are desktop programs, games or console labs that have no network interface. Four of them
talk to other programs over a network, and this page documents those protocols: what each message does, how the
program handles it and why it was built that way. All of it is reverse-read from the code as it was handed in. It is
not a spec the code was written against, and nothing here is maintained (see the [archive note](../README.md)).

| Project | Transport | What talks to what |
|---|---|---|
| [cloud-service](#cloud-service) | TCP, plain text | WinForms client ↔ gateway ↔ five microservices |
| [PR-LAB-1](#pr-lab-1) | HTTP client + TCP server | crawler → lab test server; telnet → crawler |
| [RTP-LAB1 → 3](#rtp-lab1--3) | Server-Sent Events + TCP | tweet stream → pipeline → broker → clients |
| [safe_udp](#safe_udp-the-vodka-protocol) | UDP | two peers, one library |

> [!WARNING]
> These were coursework. None of them authenticate their peers, several build SQL from message text, and the
> "encryption" in cloud-service and safe_udp is a classroom exercise. Don't expose any of them to a network you don't
> control.

---

## cloud-service

A login-and-storage system split into C# microservices (`cloud-service/`). Every service is a `TcpListener` that
accepts a connection, reads one message, acts on it and closes. Answers are not written back on the same socket: the
service opens a **new** TCP connection to whoever should get the answer. That made each service a simple
"read → act → send on" loop, which was the point of the lab (routing and service discovery, not sockets).

### Message format

One message per connection: UTF-8 words separated by spaces, the first word is the command. Receivers split it with
the regex `\w+`, so words can only contain letters, digits and `_`: a password with punctuation is cut into several
words and the message breaks.

The client appends a hash of the message as the last word (`command arg1 arg2 <hash>`). The cache uses that hash as
the key for cached logins; nothing verifies it.

### Ports

| Service | Port | Role |
|---|---|---|
| `Gateway` | 130 | The only address the client knows. Routes by command to the service registered for it |
| `LoginService` (`user`) | 13004 | Accounts: sign-up and login, in SQLite |
| `DataService` (`data`) | 1303 | Per-user storage of saved entries, one file per entry |
| `Cache` (`cache`) | 70 | Answers repeated logins without asking `LoginService`; replicates to the DB nodes |
| `DB1` | 15002 | Replica of the cache (the cache also tries 15001 and 15003) |
| `ClientBETA` | listens on 13 | The desktop client; receives every answer on port 13 |

### Service registration: `whitelist`

```
whitelist <service> <port> <host>
```

Sent by each service to the gateway when it starts (`LoginService` → `whitelist user 13004 localhost`, `DataService`
→ `whitelist data 1303 localhost`, `Cache` → `whitelist cache 70 localhost`). `<service>` is `user`, `data`,
`cache` or `logger`. The gateway stores `(port, host)` in that service's own SQLite table.

Why: the gateway has no hard-coded addresses. Several instances of a service can register; when the gateway forwards
a request it walks the table and moves to the next row if sending to one fails, so a dead instance is skipped.

### Client → gateway commands

| Message | Gateway sends it to | What happens |
|---|---|---|
| `signup <user> <pass> <hash>` | `user` | `LoginService` adds the account unless the name exists, then answers `3` (created) or `2` (taken) |
| `login <user> <pass> <hash>` | `cache` | The cache looks up `<hash>`. Hit: it sends the stored answer back through the gateway. Miss: it rewrites the command to `loginNoCache` and sends it to the gateway again |
| `loginNoCache <user> <pass> <hash>` | `user` | `LoginService` checks the credentials and answers `1 <id> <hash>` (logged in) or `0` (wrong account) |
| `connect <id> <hash>` | `data` | `DataService` creates the user's storage row (with a random salt) and folder if they don't exist yet |
| `upload <id> <service> <user> <pass>` | `data` | `DataService` writes the three fields to a new randomly named file in the user's folder. No hash is appended to this one |
| `download <id> <hash>` | `data` | `DataService` reads every file in the user's folder and sends `downloadservice <field> <field> <field> …` (three words per saved entry) |

### Answers

Any message that reaches the gateway and is not one of the commands above is treated as an answer. The gateway
sends it to the client on port 13 **and** to the cache, which stores it under its last word (the hash), so the next
identical `login` is answered from the cache. If the answer starts with `1` (a successful login), the gateway also
forwards it to the next registered cache instance.

| Answer | Meaning (`StatusCodes.cs` in the client) |
|---|---|
| `0` | Wrong account |
| `1 <id> <hash>` | Logged in; the client then sends `connect <id>` and opens the main menu |
| `2` | Username taken |
| `3` | Account created |
| anything else | Unknown error |

### Replication: `read` and `sync`

When the cache stores an answer it broadcasts it to the DB nodes on ports 15001–15003 (`Cache` keeps the failed
sends in an error table). When the cache starts it sends `read localhost 70` to the first DB node that accepts the
connection (15001, then 15002, then 15003). A DB node that receives `read <host> <port>` replies to that port with
`sync <stored entry>` for every row it holds; the cache inserts `sync` rows into its own table without rebroadcasting
them. Why: the lab asked for a cache that survives a restart by re-reading its state from replicas.

---

## PR-LAB-1

A multithreaded crawler (`PR-LAB-1/Application.cs`) for the network programming lab's test server, which is not
part of this repo.

### Outgoing: the lab test server (HTTP, `localhost:5000`)

1. `GET /register` returns JSON with an `access_token`.
2. `GET /home` with the header `X-Access-Token: <token>` returns JSON with a `link` object; every quoted path in it
   is queued.
3. Four threads take links from a shared, locked list and fetch them with the same header. Each response has `data` (the
   records) in JSON, XML, YAML or CSV, and may have more `link`s. The format is guessed by looking for `xml`, `yaml`
   or `csv` anywhere in the response; anything else is taken as JSON.
4. Each record is converted to JSON (`Newtonsoft.Json`, `YamlDotNet`, `ChoETL` for CSV) and merged into one list.

Why threads: the lab graded the crawl time, and most of it is waiting on the server.

### Incoming: the query server (TCP, port 9999)

Once a client connects, every crawler thread is told to stop and the collected records are de-duplicated. Then the
connection is a tiny text protocol, meant for `telnet localhost 9999`:

| Type | Answer |
|---|---|
| a field name | Every value of that field across all records, one per line. Fields: `email`, `id`, `username`, `first_name`, `last_name`, `organization`, `created_account_data`, `ip_address`, `bitcoin_address`, `card_number`, `card_balance`, `card_currency`, `employee_id` |
| `D` | 128 blank lines (clears the telnet screen) and resets the typed input |

Input is collected byte by byte until it equals a field name, which is why it works with telnet's character mode
and why a typo has to be cleared with `D`.

---

## RTP-LAB1 → 3

Elixir stream processing for the real-time programming course (`RTP-LAB1`, `RTP-LAB2`, `RTP-LAB3`).

### Incoming: the tweet stream (Server-Sent Events, `localhost:4000`)

`lib/connection.ex` opens two SSE streams with `EventsourceEx`: `localhost:4000/tweets/1` and
`localhost:4000/tweets/2`, served by the course's Docker image (not in this repo). Each event's data is a JSON
tweet; the router hands events to the workers round-robin and each worker scores the tweet's text against a word
list (`sentimentlist.ex`). A worker that crashes on a malformed event is restarted by its supervisor, which is the
behaviour the lab was about. Lab 2 adds engagement scoring, batching and a MongoDB sink.

### Lab 3: producer → broker → clients (TCP, port 25565)

| Part | Folder | Role |
|---|---|---|
| Producer | `RTP-LAB3/` | `Tcpsender` connects to the broker and sends each processed tweet as JSON (`Poison.encode!`) |
| Broker | `RTP-LAB3/broker/` | `:gen_tcp` server on port 25565; one supervised task per connection |
| Client | `RTP-LAB3/client/` | Connects to the broker and prints what it receives |

Broker messages are raw text on the socket:

| Message | Effect |
|---|---|
| contains `subscribe` (and not `un`) | Add this connection to the list of subscribers |
| contains `unsubscribe` | Remove this connection |
| anything else | Decoded as a JSON tweet; its `user` and `tweet` fields are sent to every subscriber |

The producer and client have the broker's address hard-coded (`212.28.73.222`, the machine used at the demo):
change it to `localhost` to run all three on one computer. The broadcast list is unfinished in places (see the code);
it is kept as handed in.

---

## safe_udp: the Vodka Protocol

A library that makes UDP reliable (`safe_udp/Server/`). It is used by calling its classes, so its API is the C#
surface below plus the wire format it produces.

### C# surface

| Class | Method | What it does |
|---|---|---|
| `Encryptor` | `keyServer()` / `keyClient()` | Agree on a shared integer key with the other peer (see below). Returns the key |
| `ServerClientSync` | `syncWithClient()` | Server loop: receive a message, then send a line typed on the console; repeat |
| `ServerClientSync` | `syncWithServer()` | Client loop: send a typed line, then receive the answer; repeat |
| `ServerClientSync` | `sendDataRetrans(bytes)` | Send until the peer answers `1` |
| `ServerClientSync` | `receiveDataRetrans()` | Receive until a packet's checksum matches, answering `0` for bad packets and `1` for the good one |
| `ProtocolStack` | `sendData(bytes)` / `receiveData()` | One encrypted datagram out or in; no retransmission |
| `Packager` | `pack` / `unpack` / `verifyPackage` | Build and check the JSON envelope |
| `Compressor` | `CompressString` / `DecompressString` | Lossless compression of the envelope |

Every class takes `ip`, `send_port` and `receive_port`. The two peers use the same pair with the roles swapped, because
each side listens on one port and sends to the other.

### Wire format

1. **Envelope**: `{"data": "<base64 of the payload>", "checksum": "<SHA-1 of the payload, hex>"}`, serialized
   with Newtonsoft.Json.
2. **Compression**: the JSON string is compressed (`Compressor`).
3. **Encryption**: the bytes are AES-encrypted with a key and IV derived from the shared integer
   (`PasswordDeriveBytes` with a fixed salt). Before a key is agreed, `ProtocolStack` uses a built-in default key.
4. **Acknowledgement**: the receiver answers every packet with its own envelope whose payload is `1` (good) or `0`
   (checksum mismatch). The sender repeats the packet until it gets `1`.

Why: UDP drops and corrupts packets silently; the checksum catches corruption, the acknowledgement loop catches loss,
and compression keeps the JSON overhead small.

### Key agreement

Both peers pick a private number below 1000; the server also picks a public one and sends it. Each side sends
`public + its private`, and each final key is `its private + what the other sent`, so both arrive at
`public + private₁ + private₂`. It mimics the message flow of Diffie-Hellman with addition instead of modular
exponentiation, which means anyone who sees the three numbers on the wire can compute the key: it demonstrates the
handshake, it doesn't protect anything.

### FTP

`FTP.cs` splits a file into chunks and sends them with the same retransmission. It works but is very slow because of
packet loss and retransmissions; the README calls it half baked.
