## WirelessCoexManager

> `/System/Library/PrivateFrameworks/WirelessCoexManager.framework/Versions/A/WirelessCoexManager`

```diff

-1770.11.0.0.0
-  __TEXT.__text: 0xad94
-  __TEXT.__auth_stubs: 0x440
+1775.13.0.0.0
+  __TEXT.__text: 0xad2c
+  __TEXT.__auth_stubs: 0x460
   __TEXT.__objc_methlist: 0x678
   __TEXT.__const: 0xb0
-  __TEXT.__gcc_except_tab: 0x1a0
+  __TEXT.__gcc_except_tab: 0x228
   __TEXT.__cstring: 0x17e9
-  __TEXT.__oslogstring: 0x42a
-  __TEXT.__unwind_info: 0x2d8
+  __TEXT.__oslogstring: 0x6e5
+  __TEXT.__unwind_info: 0x2c8
   __TEXT.__objc_classname: 0xdb
   __TEXT.__objc_methname: 0x126c
-  __TEXT.__objc_methtype: 0x26c
+  __TEXT.__objc_methtype: 0x264
   __TEXT.__objc_stubs: 0xa60
   __DATA_CONST.__got: 0xa8
   __DATA_CONST.__const: 0x318

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x420
   __DATA_CONST.__objc_superrefs: 0x38
-  __DATA_CONST.__objc_arraydata: 0xf0
-  __AUTH_CONST.__auth_got: 0x230
-  __AUTH_CONST.__const: 0x480
+  __DATA_CONST.__objc_arraydata: 0x120
+  __AUTH_CONST.__auth_got: 0x240
+  __AUTH_CONST.__const: 0x450
   __AUTH_CONST.__cfstring: 0xd00
   __AUTH_CONST.__objc_const: 0xda8
-  __AUTH_CONST.__objc_dictobj: 0x78
+  __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_intobj: 0x18
   __DATA.__objc_ivar: 0xf8
   __DATA.__data: 0x30

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 55E28326-1631-321E-A693-567DBEF8A49E
-  Functions: 220
-  Symbols:   545
+  UUID: 7046E937-A351-3B64-9191-E35B918B99B8
+  Functions: 227
+  Symbols:   555
   CStrings:  0
 
Symbols:
+ -[WRM_UCMInterface getInstantLoad].cold.1
+ -[WRM_UCMInterface getInstantLoad].cold.2
+ -[WRM_UCMInterface getInstantLoad].cold.3
+ -[WRM_UCMInterface getWirelessULFrequencyBandUpdates:].cold.1
+ -[WRM_UCMInterface getWirelessULFrequencyBandUpdates:].cold.2
+ -[WRM_UCMInterface getWirelessULFrequencyBandUpdates:].cold.3
+ -[WRM_UCMInterface startTimer:].cold.1
+ -[WRM_UCMInterface startTimer:].cold.2
+ -[WRM_UCMInterface startTimer:].cold.3
+ -[WRM_UCMInterface stopTimer].cold.1
+ -[WRM_UCMInterface stopTimer].cold.2
+ -[WRM_UCMInterface stopTimer].cold.3
+ GCC_except_table30
+ GCC_except_table32
+ _OUTLINED_FUNCTION_1
+ __58-[WRM_UCMInterface getWirelessFrequencyBandUpdatesForMIC:]_block_invoke.130
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ _dispatch_sync
+ _xpc_connection_send_message_with_reply_sync
- __29-[WRM_UCMInterface stopTimer]_block_invoke.90
- __31-[WRM_UCMInterface startTimer:]_block_invoke.93
- __34-[WRM_UCMInterface getInstantLoad]_block_invoke.87
- __58-[WRM_UCMInterface getWirelessFrequencyBandUpdatesForMIC:]_block_invoke.138
- ___54-[WRM_UCMInterface getWirelessULFrequencyBandUpdates:]_block_invoke
- ___block_descriptor_40_e8_32r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48r56r_e5_v8?0l
- ___copy_helper_block_e8_32r
- ___destroy_helper_block_e8_32r

```
