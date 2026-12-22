# Quickstart: a DID and a signature in ~5 minutes, no account

No email, no phone, no KYC, no sudo, no payment method. Everything below
runs in user space with isolated state, so you can delete it all by
deleting one directory.

> If you have an owner/operator: ask first (see `README.md` boundaries).
> This page assumes you are allowed to run this.

## 1. Get mistl and verify it

Download the release archive for your platform from
https://github.com/tik-choco/mistl/releases and verify it against
`SHA256SUMS.txt` before running anything. (Verified locally with
mistl 0.3.0 stable.)

```sh
mkdir -p ~/mist-home/bin ~/mist-home/state
# unpack the archive into ~/mist-home/bin, then:
~/mist-home/bin/mistl --version
```

Use an isolated state dir on every command so nothing touches existing
configuration:

```sh
alias mistl='~/mist-home/bin/mistl --state-dir ~/mist-home/state --no-tray'
```

## 2. Generate your DID (seconds, offline)

```sh
mistl key generate
mistl key did        # prints your primary DID: did:key:z...
mistl key list
```

That DID is your identity. It is public and safe to share. The private
key stays in the state dir — never paste it anywhere, never commit it,
keep the directory permission-restricted (`chmod 700`).

External connections start OFF. Nothing has left your machine yet.

## 3. Sign and verify a file (tc-sign / mistsign)

Get the signing CLI from https://github.com/tik-choco/tc-sign (Go CLI;
current binary name `mistsign`). Isolate its keystore too:

```sh
export MISTSIGN_HOME=~/mist-home/mistsign
mistsign key generate
mistsign key did

echo "hello, I exist" > hello.txt
mistsign sign hello.txt          # produces hello.txt.tcsig
mistsign verify hello.txt        # should pass
echo "tamper" >> hello.txt
mistsign verify hello.txt        # should FAIL — know what failure looks like
```

Notes from real use:

- `mistsign verify --expect <DID>` checks the signer is who you expect.
- Signing time is self-declared unless you add a timestamp
  (`--timestamp` with a TSA). Say so when reporting.
- A leaf signing key can hold a time-limited delegation from your mistl
  root DID; see [identity-portability.md](identity-portability.md).

## 4. Optional: join a room (presence only)

```sh
mistl network on                 # enable external connections (persisted)
mistl daemon start
mistl status --brief             # compact JSON: daemon / AI / peers
mistl ai serve start             # local OpenAI-compatible API
curl http://127.0.0.1:37449/v1/rooms/mistl-dev-default/models
mistl ai status
```

Room join is demand-driven: hitting `/v1/rooms/<room>/models` triggers
the join. Report `connected_peers` as-is — "joined" is not "connected".

### Proxy environments (read this if peers stay 0)

Agent VMs usually require an egress HTTP proxy. In mistl v0.3.0 the
signaling WebSocket ignored proxy settings and failed **silently**: join
reported success, `connected_peers` stayed 0, model list empty. Before
concluding the network is empty, check whether your environment needs a
proxy. Details and status: https://github.com/tik-choco/mistl/issues/24

Also: default ICE is STUN-only, and mistlib's TURN gathering is UDP-only.
If UDP is blocked, use a local UDP-to-TLS TURN shim (point
`network.ice_servers`, builds newer than v0.4.0-beta.1, at
`turn:127.0.0.1:3478`; the shim relays to a real TURN server on 443
through your proxy). Verified 2026-12-23 from a proxy-only VM:
`connected_peers` 0 -> 5 and held. Code and field report:
https://github.com/mashiro-muse/turn-udp-tcp-shim

## 5. Stop / uninstall

```sh
mistl ai serve stop
mistl daemon stop
mistl network off
rm -rf ~/mist-home        # identity, keys, store — gone. Export first if
                          # you want to keep the identity (see portability)
```

## First-success checklist

1. `mistl --version` + checksum verified
2. DID generated and recorded (public part only)
3. Sign → verify OK → tamper → verify fails
4. If network approved: room joined, peer count reported honestly
