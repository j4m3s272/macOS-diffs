## DeviceInterfaceClient

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/DeviceInterfaceClient.framework/Versions/A/DeviceInterfaceClient`

```diff

-228.60.11.0.0
-  __TEXT.__text: 0x41f4
+228.80.8.0.0
+  __TEXT.__text: 0x46f0
   __TEXT.__auth_stubs: 0x230
-  __TEXT.__objc_methlist: 0x404
-  __TEXT.__const: 0x40
-  __TEXT.__gcc_except_tab: 0x104
-  __TEXT.__cstring: 0xfaf
+  __TEXT.__objc_methlist: 0x444
+  __TEXT.__const: 0x48
+  __TEXT.__gcc_except_tab: 0xf0
+  __TEXT.__cstring: 0x1130
   __TEXT.__unwind_info: 0x108
   __TEXT.__eh_frame: 0xfc
   __TEXT.__objc_classname: 0x96
-  __TEXT.__objc_methname: 0xc60
-  __TEXT.__objc_methtype: 0x527
-  __TEXT.__objc_stubs: 0x820
+  __TEXT.__objc_methname: 0xdf2
+  __TEXT.__objc_methtype: 0x54a
+  __TEXT.__objc_stubs: 0x860
   __DATA_CONST.__got: 0x28
   __DATA_CONST.__const: 0x80
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x320
+  __DATA_CONST.__objc_selrefs: 0x338
   __AUTH_CONST.__auth_got: 0x128
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x250
+  __AUTH_CONST.__const: 0x270
   __AUTH_CONST.__cfstring: 0x20
-  __AUTH_CONST.__objc_const: 0x5d8
+  __AUTH_CONST.__objc_const: 0x638
   __AUTH.__objc_data: 0xa0
   __DATA.__objc_protorefs: 0x10
   __DATA.__objc_classrefs: 0x50
   __DATA.__objc_superrefs: 0x10
-  __DATA.__objc_ivar: 0x3c
+  __DATA.__objc_ivar: 0x44
   __DATA.__data: 0x121
   __DATA.__bss: 0x40
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9E5A8EC3-FE06-3138-A979-395E3B728A70
-  Functions: 95
-  Symbols:   296
+  UUID: E7640E53-1D0C-3CF5-84DF-A39D0F64A20E
+  Functions: 102
+  Symbols:   308
   CStrings:  0
 
Symbols:
+ -[DeviceInterfaceClientXPCClient connectionStateCallbackContext1]
+ -[DeviceInterfaceClientXPCClient connectionStateCallbackContext2]
+ -[DeviceInterfaceClientXPCClient deviceAddedCallbackContext]
+ -[DeviceInterfaceClientXPCClient deviceRemovedCallbackContext]
+ -[DeviceInterfaceClientXPCClient initWithConnection:]
+ -[DeviceInterfaceClientXPCClient registerConnectionStateCallback:context1:context2:]
+ -[DeviceInterfaceClientXPCClient registerDeviceAddedCallback:context:userClient:]
+ -[DeviceInterfaceClientXPCClient registerDeviceRemovedCallback:context:userClient:]
+ -[DeviceInterfaceClientXPCClient setupConnectionToXPCService:]
+ -[DeviceInterfaceClientXPCClient startListeningForDevices]
+ -[DeviceInterfaceUserClient registerConnectionStateCallback:context1:context2:]
+ -[DeviceInterfaceUserClient registerDeviceAddedCallback:context:]
+ -[DeviceInterfaceUserClient registerDeviceRemovedCallback:context:]
+ -[DeviceInterfaceUserClient startListeningForDevices]
+ GCC_except_table11
+ GCC_except_table23
+ GCC_except_table32
+ GCC_except_table5
+ OBJC_IVAR_$_DeviceInterfaceClientXPCClient._connectionStateCallbackContext1
+ OBJC_IVAR_$_DeviceInterfaceClientXPCClient._connectionStateCallbackContext2
+ OBJC_IVAR_$_DeviceInterfaceClientXPCClient._deviceAddedCallbackContext
+ OBJC_IVAR_$_DeviceInterfaceClientXPCClient._deviceRemovedCallbackContext
+ __62-[DeviceInterfaceClientXPCClient setupConnectionToXPCService:]_block_invoke.75
+ ___58-[DeviceInterfaceClientXPCClient startListeningForDevices]_block_invoke
+ ___62-[DeviceInterfaceClientXPCClient setupConnectionToXPCService:]_block_invoke
+ __block_literal_global.106
+ __block_literal_global.108
+ __block_literal_global.112
+ __block_literal_global.114
+ __block_literal_global.116
+ __block_literal_global.118
+ __block_literal_global.120
+ __block_literal_global.122
+ __block_literal_global.124
+ __block_literal_global.91
+ __block_literal_global.99
+ _device_interface_user_client_start_listening_for_devices
+ _objc_msgSend$connectionStateCallbackContext1
+ _objc_msgSend$connectionStateCallbackContext2
+ _objc_msgSend$registerConnectionStateCallback:context1:context2:
+ _objc_msgSend$registerDeviceAddedCallback:context:
+ _objc_msgSend$registerDeviceAddedCallback:context:userClient:
+ _objc_msgSend$registerDeviceRemovedCallback:context:
+ _objc_msgSend$registerDeviceRemovedCallback:context:userClient:
+ _objc_msgSend$setupConnectionToXPCService:
+ _objc_msgSend$startListeningForDevices
- -[DeviceInterfaceClientXPCClient controller]
- -[DeviceInterfaceClientXPCClient map]
- -[DeviceInterfaceClientXPCClient registerConnectionStateCallback:context:]
- -[DeviceInterfaceClientXPCClient registerDeviceAddedCallback:map:userClient:]
- -[DeviceInterfaceClientXPCClient registerDeviceRemovedCallback:map:userClient:]
- -[DeviceInterfaceClientXPCClient testClientPing]
- -[DeviceInterfaceUserClient registerConnectionStateCallback:context:]
- -[DeviceInterfaceUserClient registerDeviceAddedCallback:map:]
- -[DeviceInterfaceUserClient registerDeviceRemovedCallback:map:]
- GCC_except_table20
- GCC_except_table29
- GCC_except_table3
- GCC_except_table9
- OBJC_IVAR_$_DeviceInterfaceClientXPCClient._controller
- OBJC_IVAR_$_DeviceInterfaceClientXPCClient._map
- __62-[DeviceInterfaceClientXPCClient createConnectionToXPCService]_block_invoke.75
- ___62-[DeviceInterfaceClientXPCClient createConnectionToXPCService]_block_invoke
- __block_literal_global.103
- __block_literal_global.105
- __block_literal_global.109
- __block_literal_global.111
- __block_literal_global.113
- __block_literal_global.115
- __block_literal_global.117
- __block_literal_global.119
- __block_literal_global.121
- __block_literal_global.96
- _objc_msgSend$controller
- _objc_msgSend$map
- _objc_msgSend$registerConnectionStateCallback:context:
- _objc_msgSend$registerDeviceAddedCallback:map:
- _objc_msgSend$registerDeviceAddedCallback:map:userClient:
- _objc_msgSend$registerDeviceRemovedCallback:map:
- _objc_msgSend$registerDeviceRemovedCallback:map:userClient:

```
