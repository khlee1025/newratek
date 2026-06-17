# Newratek NRC7394 W5500 Firmware

This repository is the consolidated home for the NRC7394 W5500 bridge firmware
deliverables that were previously split between `newratek` and `nw_newra`.

## What to Use

Use the firmware package that matches the test topology.

### 1. Three-node bridge test

Use this when one AP node and two STA nodes should share the same AP gateway.

Ready-to-send package:

```text
packages/w5500_bridge_fw_v2.zip
```

Unpacked binaries:

```text
firmware/bridge_3nodes/v2_ping_ap_5s/
```

| Node | Wi-Fi mode | Network mode | Static IP | Netmask | Gateway |
| --- | --- | --- | --- | --- | --- |
| 1 | AP | Bridge | 192.100.114.1 | 255.255.0.0 | 192.100.114.1 |
| 2 | STA | Bridge | 192.100.114.2 | 255.255.0.0 | 192.100.114.1 |
| 3 | STA | Bridge | 192.100.114.3 | 255.255.0.0 | 192.100.114.1 |

Binary files:

```text
firmware/bridge_3nodes/v2_ping_ap_5s/node01_ap_192.100.114.1_bridge.bin
firmware/bridge_3nodes/v2_ping_ap_5s/node02_sta_192.100.114.2_bridge_ping_ap_5s.bin
firmware/bridge_3nodes/v2_ping_ap_5s/node03_sta_192.100.114.3_bridge_ping_ap_5s.bin
```

The older three-node build without the STA-to-AP ping addition is preserved in:

```text
firmware/bridge_3nodes/v1/
packages/w5500_bridge_fw.zip
```

### 2. Two AP/STA pair test

Use this when two independent AP/STA pairs should run at the same time.

Ready-to-send package:

```text
packages/w5500_ap_sta_2pairs_fw.zip
```

Unpacked binaries:

```text
firmware/ap_sta_2pairs/
```

Common settings:

- SDK example: `package/sdk/apps/sample_w5500_eth`
- Network mode: bridge
- IP mode: static
- Netmask: `255.255.0.0`
- Security: open, same as the SDK default
- STA behavior: after connecting to AP, ping the AP gateway for 5 seconds

Pair 1:

```text
AP : pair1_ap_ssid_w5500_pair1_ip_192.100.114.1.bin
SSID: w5500_pair1
IP  : 192.100.114.1

STA: pair1_sta_ssid_w5500_pair1_ip_192.100.114.2_gw_192.100.114.1.bin
SSID: w5500_pair1
IP  : 192.100.114.2
GW  : 192.100.114.1
```

Pair 2:

```text
AP : pair2_ap_ssid_w5500_pair2_ip_192.100.114.3.bin
SSID: w5500_pair2
IP  : 192.100.114.3

STA: pair2_sta_ssid_w5500_pair2_ip_192.100.114.4_gw_192.100.114.3.bin
SSID: w5500_pair2
IP  : 192.100.114.4
GW  : 192.100.114.3
```

## Source Patches

The firmware is based on the NRC7394 SDK W5500 bridge example:

```text
nrc7394_sdk/package/sdk/apps/sample_w5500_eth
```

Available patches:

```text
patches/w5500_bridge_node_config.patch
patches/w5500_2pair_config_and_ping.patch
```

Use `w5500_bridge_node_config.patch` for the original three-node bridge setup.

Use `w5500_2pair_config_and_ping.patch` for the two-pair setup. This patch is
the more configurable variant and adds:

- `FW_NODE_ID`
- `FW_PAIR_ID`
- `FW_GATEWAY_ID`
- `FW_DEVICE_MODE`
- STA-to-AP ping after connection

## Build Environment

Docker build support is included in `docker/`. Copy the two Docker files into
the SDK clone root before building.

From `nrc7394_sdk` after copying `docker/Dockerfile.sdk` and
`docker/docker-compose.yml` into that directory:

```bash
docker compose up -d --build sdk-build
docker compose exec sdk-build bash
cd /work/package
make select target=nrc7394.sdk.release APP_NAME=sample_w5500_eth BUILD_NAME=w5500_bridge_ping_node01 FW_NODE_ID=1
make
```

For the three-node bridge setup, change `FW_NODE_ID` to `1`, `2`, or `3`.

For the two-pair setup, pass the pair and gateway values as needed, for example:

```bash
make select target=nrc7394.sdk.release APP_NAME=sample_w5500_eth BUILD_NAME=w5500_pair1_ap FW_NODE_ID=1 FW_PAIR_ID=1 FW_GATEWAY_ID=1 FW_DEVICE_MODE=1
make

make select target=nrc7394.sdk.release APP_NAME=sample_w5500_eth BUILD_NAME=w5500_pair1_sta FW_NODE_ID=2 FW_PAIR_ID=1 FW_GATEWAY_ID=1 FW_DEVICE_MODE=0
make
```

## Repository Layout

```text
docker/                         Docker SDK build helper files
firmware/bridge_3nodes/v1/       Earlier three-node bridge binaries
firmware/bridge_3nodes/v2_ping_ap_5s/
                                Latest three-node bridge binaries with STA ping
firmware/ap_sta_2pairs/          Two independent AP/STA pair binaries
packages/                        Ready-to-send zip packages
patches/                         SDK source patches
SHA256SUMS.txt                   Checksums for binary and zip deliverables
```

## Migration Note

`nw_newra` has been merged into this repository. New updates should be made here
so the firmware packages, patches, Docker build notes, and validation checksums
stay in one place.

## Note

If a board already has NVS Wi-Fi settings stored, those runtime values may
override the compiled defaults. Clear/reset NVS before validating static IP or
SSID settings if the board was previously configured.
