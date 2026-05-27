# Newratek NRC7394 W5500 Bridge Firmware

This repository contains the NRC7394 W5500 bridge firmware build notes and
the first three generated firmware binaries.

## Firmware Binaries

The ready-to-submit files are in:

```text
w5500_bridge_fw/
```

| Node | Wi-Fi mode | Network mode | Static IP | Netmask | Gateway |
| --- | --- | --- | --- | --- | --- |
| 1 | AP | Bridge | 192.100.114.1 | 255.255.0.0 | 192.100.114.1 |
| 2 | STA | Bridge | 192.100.114.2 | 255.255.0.0 | 192.100.114.1 |
| 3 | STA | Bridge | 192.100.114.3 | 255.255.0.0 | 192.100.114.1 |

Binary files:

```text
w5500_bridge_fw/node01_ap_192.100.114.1_bridge.bin
w5500_bridge_fw/node02_sta_192.100.114.2_bridge.bin
w5500_bridge_fw/node03_sta_192.100.114.3_bridge.bin
```

The same binaries are also packaged as:

```text
w5500_bridge_fw.zip
```

## Source Changes

The firmware is based on the NRC7394 SDK W5500 bridge example:

```text
nrc7394_sdk/package/sdk/apps/sample_w5500_eth
```

Important changes:

- `wifi_user_config.h` uses `FW_NODE_ID` to select AP for node 1 and STA for nodes 2-20.
- `wifi_user_config.h` sets bridge mode, static IP, netmask `255.255.0.0`, and gateway `192.100.114.1`.
- `Makefile` passes `FW_NODE_ID` into the build as a compiler define.
- Docker build support is included in `nrc7394_sdk/Dockerfile.sdk` and `nrc7394_sdk/docker-compose.yml`.

## Build Examples

From `nrc7394_sdk`:

```bash
docker compose up -d --build sdk-build
docker compose exec sdk-build bash
cd /work/package
make select target=nrc7394.sdk.release APP_NAME=sample_w5500_eth BUILD_NAME=w5500_bridge_node01 FW_NODE_ID=1
make
```

Use `FW_NODE_ID=2`, `FW_NODE_ID=3`, and so on for other nodes.

## Note

If a board already has NVS Wi-Fi settings stored, those runtime values may
override the compiled defaults. Clear/reset NVS before validating static IP
settings if the board was previously configured.
