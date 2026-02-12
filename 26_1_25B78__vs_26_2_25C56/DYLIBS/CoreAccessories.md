## CoreAccessories

> `/System/Library/PrivateFrameworks/CoreAccessories.framework/Versions/A/CoreAccessories`

```diff

-1139.40.6.0.0
-  __TEXT.__text: 0x2d2e8
-  __TEXT.__auth_stubs: 0x4f0
-  __TEXT.__objc_methlist: 0x186c
+1139.60.9.0.0
+  __TEXT.__text: 0x2cd2c
+  __TEXT.__auth_stubs: 0x500
+  __TEXT.__objc_methlist: 0x18b4
   __TEXT.__const: 0x158
-  __TEXT.__cstring: 0x3af5
-  __TEXT.__oslogstring: 0x3fd3
-  __TEXT.__gcc_except_tab: 0xeac
+  __TEXT.__cstring: 0x3b14
+  __TEXT.__oslogstring: 0x3e73
+  __TEXT.__gcc_except_tab: 0xe3c
   __TEXT.__ustring: 0xa
-  __TEXT.__unwind_info: 0x920
+  __TEXT.__unwind_info: 0x950
   __TEXT.__objc_classname: 0x25a
-  __TEXT.__objc_methname: 0x46e2
-  __TEXT.__objc_methtype: 0x1599
-  __TEXT.__objc_stubs: 0x2da0
+  __TEXT.__objc_methname: 0x47f0
+  __TEXT.__objc_methtype: 0x1570
+  __TEXT.__objc_stubs: 0x2e80
   __DATA_CONST.__got: 0x140
   __DATA_CONST.__const: 0x1638
   __DATA_CONST.__objc_classlist: 0x50
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xeb8
+  __DATA_CONST.__objc_selrefs: 0xef8
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_arraydata: 0xd8
-  __AUTH_CONST.__auth_got: 0x288
-  __AUTH_CONST.__const: 0x1400
+  __AUTH_CONST.__auth_got: 0x290
+  __AUTH_CONST.__const: 0x13a0
   __AUTH_CONST.__cfstring: 0x38c0
-  __AUTH_CONST.__objc_const: 0x22e0
+  __AUTH_CONST.__objc_const: 0x2310
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x28
-  __DATA.__objc_ivar: 0xd8
+  __DATA.__objc_ivar: 0xdc
   __DATA.__data: 0x758
   __DATA.__bss: 0xd0
   __DATA_DIRTY.__objc_data: 0x320

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 788A1F93-1726-34F2-B7CC-3BA9DA4B2F9B
-  Functions: 778
-  Symbols:   2898
+  UUID: 03E00355-009F-377E-8885-E0F1CFC28641
+  Functions: 784
+  Symbols:   2891
   CStrings:  0
 
Symbols:
+ -[ACCExternalAccessoryProvider _handleConnectionInterruption]
+ -[ACCExternalAccessoryProvider _handleConnectionInvalidation]
+ -[ACCExternalAccessoryProvider _safeRemoteObject]
+ -[ACCExternalAccessoryProvider _safeSynchronousRemoteObject]
+ -[ACCExternalAccessoryProvider connectionQueue]
+ -[ACCExternalAccessoryProvider isClientRegistered]
+ -[ACCExternalAccessoryProvider setConnectionQueue:]
+ -[ACCExternalAccessoryProvider setIsClientRegistered:]
+ GCC_except_table108
+ GCC_except_table44
+ GCC_except_table57
+ GCC_except_table64
+ OBJC_IVAR_$_ACCExternalAccessoryProvider._connectionQueue
+ OBJC_IVAR_$_ACCExternalAccessoryProvider._isClientRegistered
+ __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.210
+ __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.214
+ __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.217
+ __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.217.cold.1
+ __49-[ACCExternalAccessoryProvider _safeRemoteObject]_block_invoke_2.cold.1
+ __49-[ACCExternalAccessoryProvider _safeRemoteObject]_block_invoke_2.cold.2
+ __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.238
+ __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.238.cold.1
+ __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.cold.3
+ __60-[ACCExternalAccessoryProvider _safeSynchronousRemoteObject]_block_invoke_2.cold.1
+ __60-[ACCExternalAccessoryProvider _safeSynchronousRemoteObject]_block_invoke_2.cold.2
+ __61-[ACCExternalAccessoryProvider _handleConnectionInterruption]_block_invoke.cold.1
+ __61-[ACCExternalAccessoryProvider _handleConnectionInvalidation]_block_invoke.cold.1
+ ___49-[ACCExternalAccessoryProvider _safeRemoteObject]_block_invoke
+ ___49-[ACCExternalAccessoryProvider _safeRemoteObject]_block_invoke_2
+ ___60-[ACCExternalAccessoryProvider _safeSynchronousRemoteObject]_block_invoke
+ ___60-[ACCExternalAccessoryProvider _safeSynchronousRemoteObject]_block_invoke_2
+ ___61-[ACCExternalAccessoryProvider _handleConnectionInterruption]_block_invoke
+ ___61-[ACCExternalAccessoryProvider _handleConnectionInvalidation]_block_invoke
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ __block_literal_global.227
+ _dispatch_queue_attr_make_with_autorelease_frequency
+ _objc_msgSend$_handleConnectionInterruption
+ _objc_msgSend$_handleConnectionInvalidation
+ _objc_msgSend$_safeRemoteObject
+ _objc_msgSend$_safeSynchronousRemoteObject
+ _objc_msgSend$connectionQueue
+ _objc_msgSend$isClientRegistered
+ _objc_msgSend$setIsClientRegistered:
- -[ACCExternalAccessoryProvider connectToServer:].cold.1
- -[ACCExternalAccessoryProvider connectToServer:].cold.2
- -[ACCExternalAccessoryProvider connectToServer:].cold.3
- -[ACCExternalAccessoryProvider connectToServer:].cold.4
- -[ACCExternalAccessoryProvider remoteObject]
- -[ACCExternalAccessoryProvider sendGPRMCDataStatus:ValueV:ValueX:forAccessoryUUID:].cold.2
- -[ACCExternalAccessoryProvider sendNMEAFilterList:forAccessoryUUID:].cold.2
- -[ACCExternalAccessoryProvider setRemoteObject:]
- -[ACCExternalAccessoryProvider startLocationInformationForAccessoryUUID:].cold.2
- -[ACCExternalAccessoryProvider stopLocationInformationForAccessoryUUID:].cold.2
- GCC_except_table100
- GCC_except_table43
- OBJC_IVAR_$_ACCExternalAccessoryProvider._remoteObject
- __107-[ACCExternalAccessoryProvider createExternalAccessorySessionForProtocol:accessoryUUID:withEASessionReply:]_block_invoke.242
- __107-[ACCExternalAccessoryProvider createExternalAccessorySessionForProtocol:accessoryUUID:withEASessionReply:]_block_invoke.242.cold.1
- __107-[ACCExternalAccessoryProvider createExternalAccessorySessionForProtocol:accessoryUUID:withEASessionReply:]_block_invoke.cold.2
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.212
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.212.cold.1
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.213
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.213.cold.1
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.213.cold.2
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.218
- __48-[ACCExternalAccessoryProvider connectToServer:]_block_invoke.218.cold.1
- __51-[ACCExternalAccessoryProvider currentVehicleInfo:]_block_invoke.262
- __51-[ACCExternalAccessoryProvider currentVehicleInfo:]_block_invoke.262.cold.1
- __51-[ACCExternalAccessoryProvider currentVehicleInfo:]_block_invoke.cold.2
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.233
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.233.cold.1
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.233.cold.2
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.233.cold.3
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.234
- __57-[ACCExternalAccessoryProvider ExternalAccessoryArrived:]_block_invoke.234.cold.1
- __60-[ACCExternalAccessoryProvider openSocketForAccessoryToApp:]_block_invoke.cold.1
- __60-[ACCExternalAccessoryProvider openSocketForAccessoryToApp:]_block_invoke.cold.2
- __60-[ACCExternalAccessoryProvider openSocketForAppToAccessory:]_block_invoke.cold.1
- __60-[ACCExternalAccessoryProvider openSocketForAppToAccessory:]_block_invoke.cold.2
- __62-[ACCExternalAccessoryProvider closeExternalAccessorySession:]_block_invoke.cold.1
- __62-[ACCExternalAccessoryProvider closeExternalAccessorySession:]_block_invoke.cold.2
- __99-[ACCExternalAccessoryProvider sendOutgoingExternalAccessoryData:forEASessionIdentifier:withReply:]_block_invoke.253
- __99-[ACCExternalAccessoryProvider sendOutgoingExternalAccessoryData:forEASessionIdentifier:withReply:]_block_invoke.253.cold.1
- __99-[ACCExternalAccessoryProvider sendOutgoingExternalAccessoryData:forEASessionIdentifier:withReply:]_block_invoke.cold.2
- ___60-[ACCExternalAccessoryProvider openSocketForAccessoryToApp:]_block_invoke
- ___60-[ACCExternalAccessoryProvider openSocketForAppToAccessory:]_block_invoke
- ___62-[ACCExternalAccessoryProvider closeExternalAccessorySession:]_block_invoke
- __block_literal_global.232
- __block_literal_global.241
- __block_literal_global.246
- __block_literal_global.248
- __block_literal_global.250
- __block_literal_global.252
- __block_literal_global.261

```
