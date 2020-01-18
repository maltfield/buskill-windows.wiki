After installing pyinstaller, run the following command to create a single executable

**64 Bit**<br>
`pyinstaller -F --add-data c:\windows\system32\libusb-1.0.dll;. WinBusKill.py`

**32 bit**<br>
`pyinstaller -F --add-data c:\windows\SysWOW64\libusb-1.0.dll;. WinBusKill.py`<br>

You will now have a windows executable which can be run.

