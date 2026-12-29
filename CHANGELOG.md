# Changelog

Every release of apogee-broadcast, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

Needs grav 1.24.0 or later.

- `SocketsBroadcaster.tls`: the certificates to trust when the server is `https://` with one
  of your own (apogee-sockets can serve TLS itself now).
- **Fixed: an `onError` that threw ended the sending thread**: no later event was sent, and
  `flush()` waited for its whole timeout.
- `FakeBroadcaster` can be asked while other threads broadcast.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4, apogee-sockets 0.2.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-routing 0.3.1, grav-logger 0.2.2, apogee-container 0.2.1, apogee-events 0.2.1, apogee-http 0.3.1, apogee-sockets 0.2.3.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-package, apogee-sockets.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-package, apogee-sockets.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `BroadcastPackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.

### Dependencies

- Uses apogee-package 0.1.0, apogee-routing 0.3.0, apogee-http 0.3.0, apogee-sockets 0.2.0 (from their GitHub tags).

## 0.1.1 (2026-11-21)

### Performance

- `SocketsBroadcaster` sends from a background thread by default: dispatching
  an event waits about 4 µs instead of the HTTP request's 100 µs (in order;
  failures go to `onError`). `flush()` and `Broadcast.flush()` wait until
  everything queued is sent; `new SocketsBroadcaster(..., background: false)`
  sends before returning, as before.
- Requests from several threads no longer queue behind one HTTP client: a small
  pool of keep-alive clients serves them.

## 0.1.0 (2026-11-20)

The first release. Needs grav 1.10.0 or newer.

- `BroadcastEvent` and `Broadcast.listenTo(events)`: dispatched events also go
  to browsers; `toOthers(req)` leaves out the sender's connection.
- Channel rules with parameters, and `Broadcast.auth`, the endpoint that signs
  private and presence subscriptions.
- `SocketsBroadcaster` (the Pusher HTTP API: apogee-sockets and compatible
  servers), `LogBroadcaster`, `NullBroadcaster`, and `Broadcast.fake()`.
