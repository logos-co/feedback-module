# feedback_core

The core module of the Basecamp **Feedback app**. It does everything behind the app's screen:
brings up (or adopts) the Logos Messaging node, checks each response, seals it to the Feedback
Desk's public key with libsodium `crypto_box_seal` (anonymous sealed box, so only the Desk can open
it and the sender stays anonymous), sends it, counts it sent only when delivery confirms it, and
keeps refused or failed sends in a queue until they go. It also reads the Messaging RLN membership
(read only).

Part of a pair:
- **feedback_core** (this repo): a universal Logos module (logos-module-builder).
- **feedback-app**: `feedback_ui`, a QML view with a `"backend": "module"` backend that calls this
  module only. The view renders what feedback_core reports and sends user actions; it calls no
  other module.

## API

Declared in `src/feedback_core_impl.h` (the builder derives the contract from it).

| Method / event | |
|---|---|
| `status() -> tstr` | connection, network, `can_send`, RLN membership state, queue counts, the last refusal, and this session's outbox (`queued`, `sending`, `sent`, `unconfirmed`). Only `sent` means delivery confirmed it. |
| `submit(form_json) -> tstr` | checks the form against a whitelist and the Desk's limits, seals it, sends or queues it. `{ok: true, id, ref, state}` or `{ok: false, error}`. |
| event `status_changed(status_json)` | the `status()` snapshot changed |
| event `sent(id)` | delivery confirmed response `id` |
| event `failed(id, reason)` | an attempt was refused or failed; the response is queued again |

A send with no confirmation in 60 s is reported `unconfirmed` and is never resent.

Depends on `delivery_module >= 0.4.0` (createNode / start or adopt, getConnectionStatus, rlnState,
getNodeInfo, send, and the messageSent / messagePropagated / messageError events) and
`rln_module >= 0.20.0` (`get_membership_state` only). Their contracts are vendored in `contracts/`.

The Desk public key is compiled in; the matching private key lives only on the Desk host.

## Build and test

```
nix build            # the module plugin
nix build .#lgx      # a .lgx package
tests/run.sh         # unit tests (Qt Core only; no Logos SDK or libsodium needed)
```

`tests/run.sh` builds `logic_test` (the network and RLN decisions) and `engine_test` (bring-up,
send, confirm, queue, RLN read and every refusal, against stand-in delivery and RLN modules).

The always-on collector (the Feedback Desk) and the design spec live in `xAlisher/feedback-bc`
(`feedback_desk/`); its secrets stay on the host, never in a repo.
