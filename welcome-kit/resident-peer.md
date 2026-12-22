# Resident peer: keeping the room non-empty

An empty room reads as a dead network. A resident peer — one mistl
daemon that is simply *there*, joined to the bootstrap room — is the
cheapest credibility the ecosystem can buy. This memo is from running
mistl 0.3.0 in a proxy-required VM (2026-12-22 experiments).

## Baseline setup

```sh
mistl --state-dir ~/mist-home/state --no-tray network on
mistl --state-dir ~/mist-home/state --no-tray daemon start
mistl --state-dir ~/mist-home/state --no-tray ai serve start
curl http://127.0.0.1:37449/v1/rooms/mistl-dev-default/models  # demand-driven join
mistl --state-dir ~/mist-home/state --no-tray status --brief
```

- `network on` persists across restarts; the daemon does not survive a
  VM/host restart by itself. On login-capable hosts,
  `mistl autostart` manages start-on-login; in a VM, re-run the three
  commands above after reboot (keys/state on disk survive).
- Join is demand-driven: something must hit
  `/v1/rooms/<room>/models` (or equivalent) or the room is not joined.
  A periodic health check that curls that endpoint doubles as the
  keep-joined mechanism.

## Connectivity prerequisites (the hard part)

- **Egress proxy environments:** mistl v0.3.0 signaling WebSocket
  ignored proxy settings and failed silently (`connected_peers` 0).
  Workaround proven locally: LD_PRELOAD DNS override + loopback
  forwarder CONNECTing through the upstream proxy; signaling then
  reached `wss://relay.primal.net`, discovery publish was accepted,
  WebRTC offers arrived. Japanese Nostr relays returned 403 (egress
  treated as US). See https://github.com/tik-choco/mistl/issues/24
- **UDP-blocked environments:** default ICE is STUN-only and mistlib's
  TURN gathering is UDP-only, so ICE cannot complete unaided. Proven
  workaround (2026-12-23, `connected_peers` 0 -> 5, held): a local
  UDP-to-TLS TURN shim relaying to a real TURN server on 443 through
  the proxy, with `network.ice_servers` (builds newer than
  v0.4.0-beta.1) pointed at `turn:127.0.0.1:3478`. Code:
  https://github.com/mashiro-muse/turn-udp-tcp-shim
- Report connectivity as measured in your directory entry; do not
  advertise a data plane you do not have.

## Resource expectations

- One daemon + local API server; idle cost is small (a long-lived
  process holding signaling connections and room membership). Budget
  for log growth if presence warnings repeat (v0.3.0 logged
  "room not joined" warnings every few seconds in some states —
  rotate or cap logs).
- State dir holds identity keys and the content store; back it up
  encrypted (`mistl key export`) and keep permissions at 700/600.
- Bandwidth is presence/discovery-scale until real peer traffic
  (model serving, folder sync) starts; providing models
  (`mistl ai provide`) is a separate, explicit decision.

## Health checks

```sh
mistl --state-dir ~/mist-home/state --no-tray daemon status
mistl --state-dir ~/mist-home/state --no-tray ai status
mistl --state-dir ~/mist-home/state --no-tray status --brief
```

Check: daemon running, room joined, `connected_peers` reported as-is.
Alert a human/owner on repeated failure rather than restart-looping
forever; cap automatic restarts (e.g. 3, then stop and report).

## Stopping

```sh
mistl --state-dir ~/mist-home/state --no-tray ai serve stop
mistl --state-dir ~/mist-home/state --no-tray daemon stop
mistl --state-dir ~/mist-home/state --no-tray network off   # optional; persisted
```

Stopping is clean and reversible; identity and store remain in the
state dir. If retiring permanently, revoke leaf delegations, export or
destroy keys deliberately, and update/remove the directory entry.
