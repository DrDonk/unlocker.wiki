WORK IN PROGRESS


![Screenshot 2022-05-13 at 15 40 41](https://user-images.githubusercontent.com/869796/168336832-0713db16-dc4f-4259-b275-dc497045ff30.png)

![Screenshot 2022-05-13 at 15 40 48](https://user-images.githubusercontent.com/869796/168336926-e62efc4b-376a-435d-93e5-81643ebe2f24.png)

![Screenshot 2022-05-13 at 15 04 58](https://user-images.githubusercontent.com/869796/168336973-00eb04bc-3567-477e-b193-30ea604baa37.png)

<details>
  <summary>Sample unlock.exe output (click to expand)</summary>

```
Unlocker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  C:\Program Files (x86)\VMware\VMware Workstation\
VMware version:  19376536

Stopping VMware services and tasks...
Stopping service  VMUSBArbService
Stopping service  VMAuthdService
Stopping task  vmware-tray.exe

Installing unlock patches
Patching...
File: C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll
Patching C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll
C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll -> C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmwarebase.dll
File: C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll
Flag patched @ offset: 0x004d44f8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4538  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4578  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d45b8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d45f8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4638  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4678  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d46b8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d46f8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4738  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4778  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d47b8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d47f8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4838  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d4878  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d48b8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x004d48f8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00584f58  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00584f98  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00584fd8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585018  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585058  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585098  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x005850d8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585118  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585158  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585198  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x005851d8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585218  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585258  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585298  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x005852d8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585318  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00585358  Flag: 0x3e -> 0x3f
Patched 34 flags

File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe
Patching C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe
C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe -> C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx.exe
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x00c46b70
Keys Address : 0x140c48990
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x00c46b90
Getting +LKS:
0x00c46bd8 +LKS 01  flag 0x90 0x1401f1080 07
Patching OSK0:
0x00c4af10 OSK0 32  ch8* 0x80 0x1401f1100 0000000000000000000000000000000000000000000000000000000000000000
0x00c4af10 OSK0 32  ch8* 0x80 0x1401f1080 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00c4af58 OSK1 32  ch8* 0x80 0x1401f1100 0000000000000000000000000000000000000000000000000000000000000000
0x00c4af58 OSK1 32  ch8* 0x80 0x1401f1080 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x00c4afa0
Keys Address : 0x140c4cdc0
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x00c4afc0
Getting +LKS:
0x00c4b098 +LKS 01  flag 0x90 0x1401f1080 01
Patching KPPW:
0x00c52940 KPPW 16  ch8* 0x50 0x1401f1080 00000000000000000000000000000000
0x00c52940 KPPW 16  ch8* 0x50 0x1401f1080 5370656369616c6973526576656c696f
Patching KPST:
0x00c52988 KPST 01  ui8  0x80 0x1401f1080 00
0x00c52988 KPST 01  ui8  0x80 0x1401f1080 01
Patching OSK0:
0x00c529d0 OSK0 32  ch8* 0x90 0x1401f1100 0000000000000000000000000000000000000000000000000000000000000000
0x00c529d0 OSK0 32  ch8* 0x90 0x1401f1080 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00c52a18 OSK1 32  ch8* 0x90 0x1401f1100 0000000000000000000000000000000000000000000000000000000000000000
0x00c52a18 OSK1 32  ch8* 0x90 0x1401f1080 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe
Patching C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe
C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe -> C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx-debug.exe
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x00ee18b0
Keys Address : 0x140ee2ad0
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x00ee18d0
Getting +LKS:
0x00ee1918 +LKS 01  flag 0x90 0x140263b00 07
Patching OSK0:
0x00ee5c50 OSK0 32  ch8* 0x80 0x140263cd0 0000000000000000000000000000000000000000000000000000000000000000
0x00ee5c50 OSK0 32  ch8* 0x80 0x140263b00 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00ee5c98 OSK1 32  ch8* 0x80 0x140263cd0 0000000000000000000000000000000000000000000000000000000000000000
0x00ee5c98 OSK1 32  ch8* 0x80 0x140263b00 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x00ee5ce0
Keys Address : 0x140ee6f00
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x00ee5d00
Getting +LKS:
0x00ee5dd8 +LKS 01  flag 0x90 0x140263b00 01
Patching KPPW:
0x00eed680 KPPW 16  ch8* 0x50 0x140263b00 00000000000000000000000000000000
0x00eed680 KPPW 16  ch8* 0x50 0x140263b00 5370656369616c6973526576656c696f
Patching KPST:
0x00eed6c8 KPST 01  ui8  0x80 0x140263b00 00
0x00eed6c8 KPST 01  ui8  0x80 0x140263b00 01
Patching OSK0:
0x00eed710 OSK0 32  ch8* 0x90 0x140263cd0 0000000000000000000000000000000000000000000000000000000000000000
0x00eed710 OSK0 32  ch8* 0x90 0x140263b00 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00eed758 OSK1 32  ch8* 0x90 0x140263cd0 0000000000000000000000000000000000000000000000000000000000000000
0x00eed758 OSK1 32  ch8* 0x90 0x140263b00 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe
Patching C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe
C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe -> C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx-stats.exe
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x00c9e290
Keys Address : 0x140ca08b0
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x00c9e2b0
Getting +LKS:
0x00c9e2f8 +LKS 01  flag 0x90 0x140200430 07
Patching OSK0:
0x00ca2630 OSK0 32  ch8* 0x80 0x1402004b0 0000000000000000000000000000000000000000000000000000000000000000
0x00ca2630 OSK0 32  ch8* 0x80 0x140200430 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00ca2678 OSK1 32  ch8* 0x80 0x1402004b0 0000000000000000000000000000000000000000000000000000000000000000
0x00ca2678 OSK1 32  ch8* 0x80 0x140200430 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x00ca26c0
Keys Address : 0x140ca4ce0
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x00ca26e0
Getting +LKS:
0x00ca27b8 +LKS 01  flag 0x90 0x140200430 01
Patching KPPW:
0x00caa060 KPPW 16  ch8* 0x50 0x140200430 00000000000000000000000000000000
0x00caa060 KPPW 16  ch8* 0x50 0x140200430 5370656369616c6973526576656c696f
Patching KPST:
0x00caa0a8 KPST 01  ui8  0x80 0x140200430 00
0x00caa0a8 KPST 01  ui8  0x80 0x140200430 01
Patching OSK0:
0x00caa0f0 OSK0 32  ch8* 0x90 0x1402004b0 0000000000000000000000000000000000000000000000000000000000000000
0x00caa0f0 OSK0 32  ch8* 0x90 0x140200430 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x00caa138 OSK1 32  ch8* 0x90 0x1402004b0 0000000000000000000000000000000000000000000000000000000000000000
0x00caa138 OSK1 32  ch8* 0x90 0x140200430 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

Patching Complete!

Copying VMware Tools...
C:\Users\developer\Projects\unlocker420\iso\darwinPre15.iso -> C:\Program Files (x86)\VMware\VMware Workstation\darwinPre15.iso
C:\Users\developer\Projects\unlocker420\iso\darwin.iso -> C:\Program Files (x86)\VMware\VMware Workstation\darwin.iso

Starting VMware services and tasks...
Starting service  VMAuthdService
Starting service  VMUSBArbService
Starting task  C:\Program Files (x86)\VMware\VMware Workstation\vmware-tray.exe


Press Enter key to continue...
```

</details>

<details>
  <summary>Sample relock.exe output (click to expand)</summary>

```
Relocker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  C:\Program Files (x86)\VMware\VMware Workstation\
VMware version:  19376536

Stopping VMware services and tasks...
Stopping service  VMUSBArbService
Stopping service  VMAuthdService
Stopping task  vmware-tray.exe
Uninstalling unlock patches

Restoring files...
C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmwarebase.dll -> C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll
C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx.exe -> C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe
C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx-debug.exe -> C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe
C:\Users\developer\Projects\unlocker420\backup\16.2.3.19376536\vmware-vmx-stats.exe -> C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe

Removing VMware Tools...
C:\Program Files (x86)\VMware\VMware Workstation\darwinPre15.iso
C:\Program Files (x86)\VMware\VMware Workstation\darwin.iso

Starting VMware services and tasks...
Starting service  VMAuthdService
Starting service  VMUSBArbService
Starting task  C:\Program Files (x86)\VMware\VMware Workstation\vmware-tray.exe


Press Enter key to continue...
```

</details>

<details>
  <summary>Sample check.exe output (click to expand)</summary>

```
Checker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  C:\Program Files (x86)\VMware\VMware Workstation\
VMware version:  19376536
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx.exe
Patch Status: Patched (1)
SHA256: fdfdfe5672d011cd20113f51316ad9546880b7597f76de86f973a415bb6f6592
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-debug.exe
Patch Status: Patched (1)
SHA256: 61b4d15b5030ab2b36034672b1468e763789a809b0cc07a5c636fd2e921e5a19
File: C:\Program Files (x86)\VMware\VMware Workstation\x64\vmware-vmx-stats.exe
Patch Status: Patched (1)
SHA256: 725bdfb8802dae97214ccd641cdaa5cff44c4ac00d5338b62e5724f56423380c
File: C:\Program Files (x86)\VMware\VMware Workstation\vmwarebase.dll
Patch Status: Patched (1)
SHA256: 13b1b553abb4ac5698a74d468d0848bcb78c13e854eea9eb2ce650d609472272


Press Enter key to continue...
```

</details>