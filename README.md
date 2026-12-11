# Lab 11 Results
## Advertising
![Activity 0 Advertising](./images/advertising.png "Activity 0 Advertising")

## Attributes, Services, & Characteristics
![Activity 1 Services](./images/services.png "Activity 1 Services")
  - Services and characteristics match those configured in `gatt_counter.gatt` and their values update correctly following `gatt_counter.c`.

![Activity 1 Device Name](./images/gap_device_name.jpg "Activity 1 Device Name")
  - iOS restricts access to the GAP service such that applications can't access its characteristics, so we were unable to read the `GAP_DEVICE_NAME` characteristic from our iOS scanner application. However, we verified its value using `bluetoothctl` on Linux, as shown above.

## HCI Packet Handling
![Connection Debug Output](./images/ble_connections.png "Connection Debug Output")
  - When we connected to the Raspberry Pi, the packet handler callback printed that the number of connections had changed to 1; when we disconnected, the number of connections changed back to 0.

## Temperature Service
![Pico Output](./images/ble_temperature.png "Pico Output")
![BLE Temperature](./images/ble_temperature_reading.jpg "BLE Temperature")

- The new device information service and temperature characteristic are being advertised correctly. The BLE scanner application (nRF Connect) displays raw data with the lowest byte address first - effectively in big endian - while the raw data printout from the pico's debug terminal displays the highest byte address first - effectively little endian. This means the raw temperature data in the app should exhibit a 4-byte endian swap from the raw temperature listed in the debug output (EE_5F_C9_41 -> 41_C9_5F_EE). This is observed, so the temperature is being transmitted over BLE successfully.