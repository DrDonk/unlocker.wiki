WORK IN PROGRESS

![Screenshot 2022-05-13 at 17 15 34](https://user-images.githubusercontent.com/869796/168337168-c1d52de6-109e-4e47-b52f-efcc508ec832.png)

Sample unlock output:
<details>
  <summary>Click to expand!</summary>

```
Unlocker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  /usr/lib/vmware
VMware version:  16.2.3.19376536

Installing unlock patches
Patching...
File: /usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so
Patching /usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so
/usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so -> /home/developer/Projects/unlocker420/backup/16.2.3/libvmwarebase.so
File: /usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so
Flag patched @ offset: 0x0082c8a0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082c8e8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082c930  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082c978  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082c9c0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082ca08  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082ca50  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082ca98  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cae0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cb28  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cb70  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cbb8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cc00  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cc48  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cc90  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082ccd8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x0082cd20  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872bc0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872c08  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872c50  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872c98  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872ce0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872d28  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872d70  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872db8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872e00  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872e48  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872e90  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872ed8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872f20  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872f68  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872fb0  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00872ff8  Flag: 0x3e -> 0x3f
Flag patched @ offset: 0x00873040  Flag: 0x3e -> 0x3f
Patched 34 flags

File: /usr/lib/vmware/bin/vmware-vmx
Patching /usr/lib/vmware/bin/vmware-vmx
/usr/lib/vmware/bin/vmware-vmx -> /home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx
File: /usr/lib/vmware/bin/vmware-vmx
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x011513c0
Keys Address : 0x013513e0
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x011513e0
Getting +LKS:
0x01151428 +LKS 01  flag 0x90 0x00227b20 07
Patching OSK0:
0x01155760 OSK0 32  ch8* 0x80 0x00227b90 0000000000000000000000000000000000000000000000000000000000000000
0x01155760 OSK0 32  ch8* 0x80 0x00227b20 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x011557a8 OSK1 32  ch8* 0x80 0x00227b90 0000000000000000000000000000000000000000000000000000000000000000
0x011557a8 OSK1 32  ch8* 0x80 0x00227b20 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x011557f0
Keys Address : 0x01355820
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x01155820
Getting +LKS:
0x011558f8 +LKS 01  flag 0x90 0x00227b20 01
Patching KPPW:
0x0115d1a0 KPPW 16  ch8* 0x50 0x00227b20 00000000000000000000000000000000
0x0115d1a0 KPPW 16  ch8* 0x50 0x00227b20 5370656369616c6973526576656c696f
Patching KPST:
0x0115d1e8 KPST 01  ui8  0x80 0x00227b20 00
0x0115d1e8 KPST 01  ui8  0x80 0x00227b20 01
Patching OSK0:
0x0115d230 OSK0 32  ch8* 0x90 0x00227b90 0000000000000000000000000000000000000000000000000000000000000000
0x0115d230 OSK0 32  ch8* 0x90 0x00227b20 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x0115d278 OSK1 32  ch8* 0x90 0x00227b90 0000000000000000000000000000000000000000000000000000000000000000
0x0115d278 OSK1 32  ch8* 0x90 0x00227b20 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

Modifying ELF RELA records from 0x00227b90 -> 0x00227b20
Relocation modified at: 0x000f4b70
Relocation modified at: 0x000f4b88
Relocation modified at: 0x000f7468
Relocation modified at: 0x000f7480

File: /usr/lib/vmware/bin/vmware-vmx-debug
Patching /usr/lib/vmware/bin/vmware-vmx-debug
/usr/lib/vmware/bin/vmware-vmx-debug -> /home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx-debug
File: /usr/lib/vmware/bin/vmware-vmx-debug
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x01550300
Keys Address : 0x01750320
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x01550320
Getting +LKS:
0x01550368 +LKS 01  flag 0x90 0x002853f0 07
Patching OSK0:
0x015546a0 OSK0 32  ch8* 0x80 0x002855a0 0000000000000000000000000000000000000000000000000000000000000000
0x015546a0 OSK0 32  ch8* 0x80 0x002853f0 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x015546e8 OSK1 32  ch8* 0x80 0x002855a0 0000000000000000000000000000000000000000000000000000000000000000
0x015546e8 OSK1 32  ch8* 0x80 0x002853f0 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x01554730
Keys Address : 0x01754760
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x01554760
Getting +LKS:
0x01554838 +LKS 01  flag 0x90 0x002853f0 01
Patching KPPW:
0x0155c0e0 KPPW 16  ch8* 0x50 0x002853f0 00000000000000000000000000000000
0x0155c0e0 KPPW 16  ch8* 0x50 0x002853f0 5370656369616c6973526576656c696f
Patching KPST:
0x0155c128 KPST 01  ui8  0x80 0x002853f0 00
0x0155c128 KPST 01  ui8  0x80 0x002853f0 01
Patching OSK0:
0x0155c170 OSK0 32  ch8* 0x90 0x002855a0 0000000000000000000000000000000000000000000000000000000000000000
0x0155c170 OSK0 32  ch8* 0x90 0x002853f0 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x0155c1b8 OSK1 32  ch8* 0x90 0x002855a0 0000000000000000000000000000000000000000000000000000000000000000
0x0155c1b8 OSK1 32  ch8* 0x90 0x002853f0 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

Modifying ELF RELA records from 0x002855a0 -> 0x002853f0
Relocation modified at: 0x000f71e8
Relocation modified at: 0x000f7200
Relocation modified at: 0x000f9ae0
Relocation modified at: 0x000f9af8

File: /usr/lib/vmware/bin/vmware-vmx-stats
Patching /usr/lib/vmware/bin/vmware-vmx-stats
/usr/lib/vmware/bin/vmware-vmx-stats -> /home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx-stats
File: /usr/lib/vmware/bin/vmware-vmx-stats
appleSMCTableV0 (smc.version = '0')
File Offset  : 0x01208ae0
Keys Address : 0x01408b00
Private Key #: 0x00f0/0240
Public Key  #: 0x00f2/0242

Table Offset : 0x01208b00
Getting +LKS:
0x01208b48 +LKS 01  flag 0x90 0x002591d0 07
Patching OSK0:
0x0120ce80 OSK0 32  ch8* 0x80 0x00259240 0000000000000000000000000000000000000000000000000000000000000000
0x0120ce80 OSK0 32  ch8* 0x80 0x002591d0 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x0120cec8 OSK1 32  ch8* 0x80 0x00259240 0000000000000000000000000000000000000000000000000000000000000000
0x0120cec8 OSK1 32  ch8* 0x80 0x002591d0 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

appleSMCTableV1 (smc.version = '1')
File Offset  : 0x0120cf10
Keys Address : 0x0140cf40
Private Key #: 0x01b0/0432
Public Key  #: 0x01b4/0436

Table Offset : 0x0120cf40
Getting +LKS:
0x0120d018 +LKS 01  flag 0x90 0x002591d0 01
Patching KPPW:
0x012148c0 KPPW 16  ch8* 0x50 0x002591d0 00000000000000000000000000000000
0x012148c0 KPPW 16  ch8* 0x50 0x002591d0 5370656369616c6973526576656c696f
Patching KPST:
0x01214908 KPST 01  ui8  0x80 0x002591d0 00
0x01214908 KPST 01  ui8  0x80 0x002591d0 01
Patching OSK0:
0x01214950 OSK0 32  ch8* 0x90 0x00259240 0000000000000000000000000000000000000000000000000000000000000000
0x01214950 OSK0 32  ch8* 0x90 0x002591d0 6f757268617264776f726b62797468657365776f72647367756172646564706c
Patching OSK1:
0x01214998 OSK1 32  ch8* 0x90 0x00259240 0000000000000000000000000000000000000000000000000000000000000000
0x01214998 OSK1 32  ch8* 0x90 0x002591d0 65617365646f6e74737465616c2863294170706c65436f6d7075746572496e63

Modifying ELF RELA records from 0x00259240 -> 0x002591d0
Relocation modified at: 0x000f99e8
Relocation modified at: 0x000f9a00
Relocation modified at: 0x000fc2e0
Relocation modified at: 0x000fc2f8

Patching Complete!

Copying VMware Tools...
/home/developer/Projects/unlocker420/iso/darwinPre15.iso -> /usr/lib/vmware/isoimages/darwinPre15.iso
/home/developer/Projects/unlocker420/iso/darwin.iso -> /usr/lib/vmware/isoimages/darwin.iso


Press Enter key to continue...
```

</details>


Sample relock output:
<details>
  <summary>Click to expand!</summary>

```
Relocker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  /usr/lib/vmware
VMware version:  16.2.3.19376536
Uninstalling unlock patches

Restoring files...
/home/developer/Projects/unlocker420/backup/16.2.3/libvmwarebase.so -> /usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so
/home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx -> /usr/lib/vmware/bin/vmware-vmx
/home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx-debug -> /usr/lib/vmware/bin/vmware-vmx-debug
/home/developer/Projects/unlocker420/backup/16.2.3/vmware-vmx-stats -> /usr/lib/vmware/bin/vmware-vmx-stats

Removing VMware Tools...
/usr/lib/vmware/isoimages/darwinPre15.iso/usr/lib/vmware/isoimages/darwin.iso


Press Enter key to continue...
```

</details>

Sample check output:
<details>
  <summary>Click to expand!</summary>

```
Checker 4.2.0 for VMware Workstation/Player
============================================
© 2014-2022 David Parsons

VMware is installed at:  /usr/lib/vmware
VMware version:  16.2.3.19376536
File: /usr/lib/vmware/bin/vmware-vmx
Patch Status: Patched (1)
SHA256: 91950ff6aefaf525b66af23c877de9754f63891ba617785974dc942b14baa6fb
File: /usr/lib/vmware/bin/vmware-vmx-debug
Patch Status: Patched (1)
SHA256: ef1b58741eb8f83999a20c8f730c339d0bdd356a76e7b1fd7661f4a8c88a5d1a
File: /usr/lib/vmware/bin/vmware-vmx-stats
Patch Status: Patched (1)
SHA256: 0485bf01ff3dfbe28cfe66f8726ca09ece807a1b5fe921d3a6fddc7a13c35b0d
File: /usr/lib/vmware/lib/libvmwarebase.so/libvmwarebase.so
Patch Status: Patched (1)
SHA256: 50bf657f5c75033691037b37415893199f9964bbbdeda4ad05fc559b92d75f43


Press Enter key to continue...
```

</details>