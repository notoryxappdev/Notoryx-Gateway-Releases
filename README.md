# NOTORYX Gateway: Releases

Downloads for **NOTORYX Gateway**, a policy-controlled bridge foundation for mesh networks (MeshCore, Meshtastic, Reticulum).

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

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX GATEWAY is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. A region, a preset or a channel name in the app, or a frequency such as 915 MHz, is not proof of compliance.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.
- **Bridging:** a bridge makes your radios repeat other people's messages on another network, by themselves. Only bridge channels you have permission to bridge, and watch your airtime.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Bridged messages lose their protection.** A message that crosses over is readable by whoever can read the channel on the other side. Tell people on both networks.
- **Experimental.** Nothing has been tested on radio hardware yet. Don't rely on it for real traffic.
- **Not for emergencies or life safety.** Delivery and range are never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->

## Licence

Apache License 2.0 since 0.1.0a3. The licence file is inside the wheel and source package.
