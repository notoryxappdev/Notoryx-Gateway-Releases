# NOTORYX Gateway: Releases

Downloads for **NOTORYX Gateway**, a policy-controlled bridge foundation for mesh networks (MeshCore, Meshtastic, Reticulum). Source: [notoryxappdev/Notoryx-Gateway](https://github.com/notoryxappdev/Notoryx-Gateway).

> **Experimental.** Every release here is a pre-release. Nothing has been tested on radio hardware yet. Do not rely on it for real traffic.

## What is in a release

| File | What it is |
| --- | --- |
| `notoryx_gateway-<version>-py3-none-any.whl` | Python wheel (Python 3.11 or newer) |
| `notoryx_gateway-<version>.tar.gz` | Source package |
| `SHA256SUMS` | Checksums for both files |

## Install

```bash
python3 -m pip install notoryx_gateway-0.1.0a4-py3-none-any.whl
```

Optional radio support: `pip install "notoryx_gateway-0.1.0a4-py3-none-any.whl[meshcore]"` or `[meshtastic]`.

## Run it

Since 0.1.0a2 the package includes the `notoryx-gateway` command:

```bash
notoryx-gateway check-config gateway.toml      # validate, opens no devices
notoryx-gateway run gateway.toml --health-file health.json
notoryx-gateway simulate gateway.toml --input capture.jsonl
notoryx-gateway health health.json             # since 0.1.0a3
```

An example settings file and the full guide are in the source repository (`examples/gateway.toml`, `docs/service.md`). All radio adapters are receive-only.

**MeshCore:** a MeshCore radio hands each stored message to one app and then drops it. Since 0.1.0a4 the gateway fetches them all while it is connected, so other apps on the same radio will not see those messages. Use a radio dedicated to the gateway.

## Verify a download

```bash
shasum -a 256 -c SHA256SUMS
```

## Status

| Part | State |
| --- | --- |
| Routing core, dedup, forwarding policy | Implemented, covered by tests |
| MeshCore adapter (USB, TCP, BLE) | Implemented, not hardware tested |
| Meshtastic adapter | Receive only, not hardware tested |
| Reticulum adapter | Receive only prototype, not tested on a live stack |
| Concurrent forwarding safety | Implemented, covered by tests |
| Gateway service and CLI (reconnect, health file, clean shutdown) | Implemented, not hardware tested |
| Translator contracts and checks | Implemented, covered by tests |
| Cross protocol translation | Not done |

## Licence

Apache License 2.0 since 0.1.0a3. The licence file is inside the wheel and source package.
