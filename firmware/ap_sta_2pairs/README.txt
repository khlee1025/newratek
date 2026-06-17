W5500 AP/STA 2-pair firmware set

Common settings:
- Example: nrc7394_sdk/package/sdk/apps/sample_w5500_eth
- Network mode: bridge
- IP mode: static
- Netmask: 255.255.0.0
- Security: open, same as the SDK default
- STA firmware keeps the previous behavior: after AP connection, it pings the AP gateway for 5 seconds.

Pair 1:
- AP firmware: pair1_ap_ssid_w5500_pair1_ip_192.100.114.1.bin
- AP SSID: w5500_pair1
- AP IP/gateway: 192.100.114.1
- STA firmware: pair1_sta_ssid_w5500_pair1_ip_192.100.114.2_gw_192.100.114.1.bin
- STA IP: 192.100.114.2
- STA gateway/ping target: 192.100.114.1

Pair 2:
- AP firmware: pair2_ap_ssid_w5500_pair2_ip_192.100.114.3.bin
- AP SSID: w5500_pair2
- AP IP/gateway: 192.100.114.3
- STA firmware: pair2_sta_ssid_w5500_pair2_ip_192.100.114.4_gw_192.100.114.3.bin
- STA IP: 192.100.114.4
- STA gateway/ping target: 192.100.114.3

Note:
- If the board already has Wi-Fi settings stored in NVS, those runtime settings may override these compiled defaults. Clear/reset NVS before validating SSID/IP if the board was configured before.
