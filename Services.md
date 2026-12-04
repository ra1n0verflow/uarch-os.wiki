This page is dedicated to a list of Internal **Checkm8 Kernel** Services and **UARCH OS** services loaded along with **Springboard**

# NetworkManager.service
The Main WIFI card service for the ESP32.
you can interact with this service using the `wifi` command on shell
`usage: wifi scan|list|status|add <ssid> <password>|remove <ssid>|test`

_Note: This service will be unloaded on KFB mode_

### Passing Checks as of M8Kernel 0.1 0xA and UARCH 0.1

- [x] Service Starts
- [x] Service Passes Self Test
- [x] Service can be used


# bluetoothctl.service
The main Bluetooth service for ESP32
can be interacted with the `bluetooth` command on shell
`usage: bluetooth scan|status`

_Note: This service will be unloaded on KFB mode._

### Passing Checks as of M8Kernel 0.1 0xA and UARCH 0.1

- [x] Service Starts
- [ ] Service Passes Self Test
- [ ] Service can be used

_Service shows unavaliable on status and fails self test on springboard_

