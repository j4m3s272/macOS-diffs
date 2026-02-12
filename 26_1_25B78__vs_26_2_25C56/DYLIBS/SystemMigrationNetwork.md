## SystemMigrationNetwork

> `/System/Library/PrivateFrameworks/SystemMigrationNetwork.framework/Versions/A/SystemMigrationNetwork`

```diff

-829.40.207.0.0
-  __TEXT.__text: 0x3e6bc
-  __TEXT.__auth_stubs: 0x1020
+829.61.1.0.0
+  __TEXT.__text: 0x3e714
+  __TEXT.__auth_stubs: 0x1010
   __TEXT.__objc_methlist: 0x4520
   __TEXT.__const: 0x100
-  __TEXT.__cstring: 0x9b15
+  __TEXT.__cstring: 0x9bf0
   __TEXT.__gcc_except_tab: 0xdf0
   __TEXT.__oslogstring: 0xb
   __TEXT.__unwind_info: 0xdb8
   __TEXT.__objc_classname: 0x60f
-  __TEXT.__objc_methname: 0xabf7
+  __TEXT.__objc_methname: 0xac0b
   __TEXT.__objc_methtype: 0x1337
   __TEXT.__objc_stubs: 0x90c0
   __DATA_CONST.__got: 0x590

   __DATA_CONST.__objc_selrefs: 0x2948
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__objc_arraydata: 0xf8
-  __AUTH_CONST.__auth_got: 0x820
+  __AUTH_CONST.__auth_got: 0x818
   __AUTH_CONST.__const: 0x7c0
-  __AUTH_CONST.__cfstring: 0x8c40
+  __AUTH_CONST.__cfstring: 0x8ca0
   __AUTH_CONST.__objc_const: 0x68b8
   __AUTH_CONST.__objc_intobj: 0x2a0
   __AUTH_CONST.__objc_doubleobj: 0x10

   - /usr/lib/libParallelCompression.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7FD8CAE1-F03C-3123-B9E6-CB0D84C1270E
+  UUID: 83F01DDB-0556-341E-A8AF-4E24206DAE9C
   Functions: 1522
-  Symbols:   4068
+  Symbols:   4067
   CStrings:  0
 
Symbols:
+ -[SMNConnection remoteSocketAddress]
+ -[SMNConnection setRemoteSocketAddress:]
+ -[SMNWirelessController updateAWDLTrafficRegistrationStatus:forRemoteAddress:]
+ OBJC_IVAR_$_SMNConnection._remoteSocketAddress
+ _objc_msgSend$initWithLinkLocalIPv6Address:
+ _objc_msgSend$remoteSocketAddress
+ _objc_msgSend$setRemoteSocketAddress:
+ _objc_msgSend$updateAWDLTrafficRegistrationStatus:forRemoteAddress:
- -[SMNConnection remoteMACAddress]
- -[SMNConnection setRemoteMACAddress:]
- -[SMNWirelessController updateAWDLTrafficRegistrationStatus:forRemoteMACAddress:]
- OBJC_IVAR_$_SMNConnection._remoteMACAddress
- _ether_aton
- _objc_msgSend$initWithAddress:
- _objc_msgSend$remoteMACAddress
- _objc_msgSend$setRemoteMACAddress:
- _objc_msgSend$updateAWDLTrafficRegistrationStatus:forRemoteMACAddress:

```
