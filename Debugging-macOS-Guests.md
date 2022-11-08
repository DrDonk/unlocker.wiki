Sometimes it is neccessary to get debugging info from both VMware and the macOS guest to diagnose problems. Please follow these steps to add logging and debug information to a macOS guest. Please note this is best run with a single virtual drive holding macOS to make it easier to find the relevant boot files.

1. Shutdown the guest in VMware
2. Close VMware Fusion, Workstation or Player. ESXi can skip this step
3. Open the guest's VMX file in a text editor and add the following lines, making sure there are no duopliate lines:
```
answer.msg.serial.file.open = "Replace"
serial0.fileName = "serial.txt"
serial0.fileType = "file"
serial0.present = "TRUE"
vmx.buildType = "debug"
```
4. Power on to the firmware using the menus:
VM > Power > Power On to Firmware.

5. Select the EFI Shell option