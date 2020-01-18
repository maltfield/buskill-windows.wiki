**Config.json**

The config.json is used to configure the WinBuskill

> {<br>
> 	"IdVendor": "0x8086",<br>
> 	"ProductId": "0x15b5",<br>
> 	"ConnectInterval": "2",<br>
>         "UsbNumberBase": "16",<br>
> 	"DisconnectInterval": "1",<br>
>         "TriggerAction": "lock"<br>
> }

**Explanation of settings**

**IdVendor:** Vendor ID gained from FindUSBDev.py<br>
**ProductId:** Product Id gained from FindUSBDev.py<br>
**ConnectInterval:** time in seconds that WinBusKill will check for usb device being connected.<br>
**UsbNumberBase:** tells WinBusKill whether VendorId and ProductID are hexadecimal or base10.<br>
**DisconnectInterval:** time in seconds that WinBusKill will check for usb device being disconnected.<br>
**TriggerAction:** Action that WinBuskill should take when a usb device is disconnected. Options are "lock or "shutdown".<br><br>Currently only lock is implemented.
