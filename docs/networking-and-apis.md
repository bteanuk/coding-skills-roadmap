# Networking, APIs & Protocols

Deep-dive for pillar 4. This is the pillar where your EE/automatics background actually
gives you a head start: you already think in terms of signals, links, and protocols —
you just haven't applied that lens to sockets and HTTP yet. The ideas here are
language-agnostic. Python (`requests`, FastAPI) and C++ (libcurl, Boost.Asio, etc.) show
up only as example vehicles, not the point.

## 1. The layered picture

You already know one protocol stack cold: UART. A baud rate, start/stop bits, a framing
convention, and two wires. It works because both ends agree on the rules at every level —
electrical, timing, framing. Networking is the same idea with more layers stacked on top:

```
Application    HTTP, MQTT, Modbus, gRPC     <- "what are we saying"
Transport      TCP, UDP                     <- "reliable stream or best-effort packets"
Network        IP                           <- "how do we find the other machine"
Link/Physical  Ethernet, Wi-Fi, RS-485, ... <- "how do bits actually move"
```

The mental trick: **each layer only trusts the one below it to move bytes, and only
promises the one above it a slightly nicer contract.** UART gives you a clean byte stream
over a wire; TCP gives you a clean byte stream over *anything* (Wi-Fi, fiber, satellite)
by hiding retransmission and reordering from you. HTTP then rides on top of TCP the way
Modbus RTU rides on top of a UART link. Once you see the pattern, "the internet" stops
being magic and becomes "UART, but layered and over packet-switched links."

You don't need to memorize the OSI 7-layer model. Four layers (above) is enough to reason
about where a problem lives: "is this a wiring issue, a routing issue, a TCP issue, or did
my application send garbage?"

## 2. TCP vs UDP

Both sit on top of IP and both use **ports** to identify which application on a machine a
packet belongs to. The programming interface for both is the **socket**: an OS-level
handle you `connect()`/`bind()`, then read/write bytes through — conceptually the same
shape as opening a serial port, just addressed by `(IP, port)` instead of `/dev/ttyUSB0`.

**TCP (Transmission Control Protocol)**
- Connection-oriented: a handshake sets up a session before data flows.
- Reliable and ordered: lost packets are retransmitted, out-of-order packets are
  resequenced. The application never sees a gap.
- Slower and heavier per-packet than UDP because of that guarantee bookkeeping.
- Used for: HTTP, MQTT, SSH, file transfer — anything where losing or reordering data
  silently would corrupt the result.

**UDP (User Datagram Protocol)**
- Connectionless: you just fire packets ("datagrams") at an address.
- No delivery guarantee, no ordering guarantee, no automatic retransmission.
- Low overhead, low latency — you get the packet now or not at all.
- Used for: DNS lookups, video/audio streaming, game state, sensor telemetry where a
  missed sample is fine but a late one is useless.

Rule of thumb: **if losing a message is worse than being late, use TCP. If being late is
worse than losing a message, use UDP.** A control command to a motor: TCP (must arrive,
order matters). A 100 Hz sensor stream where the next sample supersedes the last one: UDP
is often the better fit.

## 3. HTTP fundamentals

HTTP is a request/response protocol running over TCP (usually port 80, or 443 for
HTTPS — TCP + TLS encryption). One side sends a request, the other sends back exactly one
response. That's the whole shape.

**Methods** — the verb tells the server your intent:
- `GET` — fetch a resource, no side effects (safe to retry, cache, prefetch).
- `POST` — create something / trigger an action; not safe to blindly retry.
- `PUT` — replace a resource entirely.
- `PATCH` — partially update a resource.
- `DELETE` — remove a resource.

**Status codes** — the first digit tells you the category, worth knowing on sight:
- `2xx` success — `200 OK`, `201 Created`, `204 No Content`.
- `3xx` redirection — `301 Moved Permanently`, `304 Not Modified`.
- `4xx` client error, you did something wrong — `400 Bad Request`, `401 Unauthorized`,
  `403 Forbidden`, `404 Not Found`, `429 Too Many Requests`.
- `5xx` server error, it's on them — `500 Internal Server Error`, `503 Service Unavailable`.

**Headers** carry metadata alongside the request/response body: `Content-Type`,
`Authorization`, `Cache-Control`, etc. Think of them as the "framing bits" of HTTP.

**Body**: most modern APIs send/receive **JSON** — a text format that maps almost
directly onto Python dicts/lists or a C++ struct once parsed. Learn to read a JSON
payload the way you'd read a UART frame: what fields exist, what types, what's optional.

## 4. REST APIs

REST is a convention for organizing HTTP APIs around **resources** identified by URLs,
manipulated with the standard verbs:

| Verb   | URL              | Meaning                  |
|--------|------------------|---------------------------|
| GET    | `/devices`       | list all devices          |
| GET    | `/devices/42`    | fetch device 42            |
| POST   | `/devices`       | create a new device        |
| PUT    | `/devices/42`    | replace device 42          |
| DELETE | `/devices/42`    | delete device 42           |

That's CRUD (Create/Read/Update/Delete) mapped onto HTTP verbs and URLs — the same
operations you'd do on a database table, exposed over the network.

**Where parameters go, and why it matters:**
- **Path params** identify *which* resource: `/devices/42`.
- **Query params** filter/modify a request: `/devices?status=online&limit=20`.
- **Body** carries data for creates/updates, as JSON: `POST /devices {"name": "sensor-1"}`.

**Pagination**: APIs returning large lists usually cap results and give you a way to get
the next page — `?page=2`, `?cursor=abc123`, or a `Link` header. Always assume a list
endpoint is paginated until proven otherwise.

**Auth basics**:
- **API key** — a static secret sent as a header or query param, identifies your app.
- **Bearer token** — sent as `Authorization: Bearer <token>`, usually short-lived,
  obtained via a login/OAuth step. Treat both like passwords: never hardcode, never commit.

**Versioning** in one sentence: APIs change over time, so they're often versioned in the
URL (`/v1/devices`) or a header, so breaking changes don't silently break every client.

**Learning path for REST, in order:**
1. **Consume with `curl`** — no code, just see raw requests/responses on the wire.
2. **Consume in code** — same requests via `requests` (Python) or an HTTP client library
   in C++, parsing the JSON response into your language's data structures.
3. **Build a tiny API** — 2-3 endpoints with a framework like FastAPI (Python) is the
   easiest on-ramp; add tests that hit the endpoints, not just unit-test the logic.

## 5. Beyond request/response

Plain HTTP is request-then-response: the client always initiates. Three things exist for
when that shape doesn't fit:

**WebSockets** — upgrade an HTTP connection into a persistent, bidirectional pipe. Either
side can push a message at any time without the other asking first. Use this when you need
**server push**: a live dashboard showing sensor readings updating in real time, a chat
app, a control panel that reflects device state changes immediately.

**MQTT** — a lightweight **publish/subscribe** protocol built for exactly your world:
constrained devices and unreliable links. Key concepts:
- A central **broker** (e.g., Mosquitto) that all clients connect to.
- Clients **publish** messages to a **topic** (e.g., `factory/line1/temp`) and
  **subscribe** to topics they care about — publishers and subscribers never talk directly.
- **QoS levels** (0/1/2) trade delivery guarantees for overhead: 0 = fire-and-forget
  (like UDP), 1 = at-least-once, 2 = exactly-once.

This is the natural fit for sensor networks: dozens of nodes publish readings, one or more
dashboards/logging services subscribe, and nobody needs to know who else is listening.

**gRPC**, one paragraph: a framework for calling functions on a remote machine as if they
were local, using a strict schema (Protocol Buffers) instead of loose JSON, over HTTP/2.
Faster and more structured than REST, more common in service-to-service backend
communication than in public APIs — worth knowing exists, not worth chasing yet.

## 6. Industrial & serial protocols

This is where the pillar directly meets your automation background.

**Modbus** — the lingua franca of industrial control:
- **Modbus RTU** — runs over serial (RS-485/RS-232), binary framing, master/slave
  polling. This is UART-with-rules, exactly the layer you already understand.
- **Modbus TCP** — the same register/function-code model, just wrapped in TCP/IP packets
  instead of a serial frame. Conceptually: take the Modbus RTU payload, skip the serial
  framing, ship it over a socket instead.

**CAN bus** — a multi-master, message-based bus common in vehicles and industrial
equipment; different framing and arbitration model than Modbus, but the same underlying
idea of a shared physical link with a protocol layered on top.

**The gateway pattern**: a device that speaks Modbus RTU or CAN on one side and Modbus
TCP, MQTT, or a REST API on the other. It's the same layering concept from section 1,
made physical — a small program (often on a Raspberry Pi or similar) that reads serial
frames, decodes them, and republishes the data as JSON over HTTP or as MQTT messages so
normal IP-network tools (dashboards, databases, cloud services) can consume it without
ever touching a serial port. Building one of these is arguably the single most natural
"software meets EE background" project available to you.

## 7. Learning sequence

Work through these roughly in order — each builds on the last:

- [ ] **Use `curl` on a public API.** No code. Pick something with no auth (e.g. a
      public weather or REST-testing API), issue `GET`, `POST`, look at status codes and
      JSON bodies directly.
- [ ] **Consume that API in code.** Same requests via `requests` (Python) or an HTTP
      client in C++; parse the JSON, handle a non-2xx response, handle a network error.
- [ ] **Build a tiny API with tests.** 2-3 endpoints (FastAPI is the easiest on-ramp),
      covering GET/POST/DELETE on one resource. Write tests that hit the endpoints.
- [ ] **Add a WebSocket or MQTT component.** Push live data instead of polling — a
      dashboard that updates itself, or a publisher/subscriber pair over MQTT.
- [ ] **Build a serial-to-network bridge.** Read Modbus RTU (or plain serial) data and
      republish it over MQTT or a REST endpoint — the gateway pattern from section 6,
      for real hardware or a simulated serial device.

See [projects-intermediate.md](projects-intermediate.md) for scoped versions of the
consume/build API steps, and [projects-advanced.md](projects-advanced.md) for the
WebSocket/MQTT and serial-bridge capstones.
