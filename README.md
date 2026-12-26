# QcaBluetooth

Qualcomm WCN7850 Bluetooth driver for XNU over GENI UART (`btqca.c` bring-up bridged to Apple `bluetoothd`).

- Supports pairing, reboot persistence, A2DP audio, BLE Continuity advertising, 2.4 GHz Wi-Fi/AWDL LE scan coexistence pacing, and an opt-in board-registered BLE stylus ADV discoverability fixup (`qbt_set_stylus_adv_config`).

Build and interface details: [documentation](https://unixnu.com/drivers/qca-bluetooth). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
