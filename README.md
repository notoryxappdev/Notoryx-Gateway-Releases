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
python3 -m pip install notoryx_gateway-0.1.0a1-py3-none-any.whl
```

Optional radio support: `pip install "notoryx_gateway-0.1.0a1-py3-none-any.whl[meshcore]"` or `[meshtastic]`.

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
| Cross protocol translation | Not done |
| Gateway service and CLI | Not done |
