## DataRelay_Private

> `/System/Library/PrivateFrameworks/DataRelay_Private.framework/Versions/A/DataRelay_Private`

```diff

-30.59.0.3.0
-  __TEXT.__text: 0x10038
+31.10.0.1.0
+  __TEXT.__text: 0xffa4
   __TEXT.__auth_stubs: 0x2c0
-  __TEXT.__objc_methlist: 0xab0
-  __TEXT.__const: 0x60
-  __TEXT.__gcc_except_tab: 0x6b4
-  __TEXT.__cstring: 0x2567
-  __TEXT.__unwind_info: 0x538
+  __TEXT.__objc_methlist: 0xac0
+  __TEXT.__const: 0x58
+  __TEXT.__gcc_except_tab: 0x670
+  __TEXT.__cstring: 0x23f6
+  __TEXT.__unwind_info: 0x580
   __TEXT.__objc_classname: 0xc0
-  __TEXT.__objc_methname: 0x1d13
-  __TEXT.__objc_methtype: 0x2bc
-  __TEXT.__objc_stubs: 0x1820
+  __TEXT.__objc_methname: 0x1d59
+  __TEXT.__objc_methtype: 0x2ca
+  __TEXT.__objc_stubs: 0x1880
   __DATA_CONST.__got: 0x120
   __DATA_CONST.__const: 0xb8
   __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7a0
+  __DATA_CONST.__objc_selrefs: 0x7b0
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0x130
   __AUTH_CONST.__auth_got: 0x170
-  __AUTH_CONST.__const: 0x890
+  __AUTH_CONST.__const: 0x8c0
   __AUTH_CONST.__cfstring: 0x920
   __AUTH_CONST.__objc_const: 0x1128
   __AUTH_CONST.__objc_intobj: 0x138

   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 999A46EA-8D0A-3B72-9AE8-5CA11EB4CECC
-  Functions: 432
-  Symbols:   939
+  UUID: 9CE52FA6-50B3-38A6-8497-393CE570C75C
+  Functions: 433
+  Symbols:   951
   CStrings:  0
 
Symbols:
+ -[DRClient addRequestedDataTypes:completion:]
+ -[DRHIDClientDM6 serviceAdded:].cold.2
+ -[DRHIDClientHRM serviceAdded:].cold.2
+ -[DRServerManager addRequestedDataTypes:types:].cold.1
+ -[DRServerManager getClientFromClientDictionary:fromAvail:]
+ GCC_except_table10
+ GCC_except_table18
+ GCC_except_table22
+ GCC_except_table3
+ GCC_except_table30
+ GCC_except_table33
+ GCC_except_table35
+ GCC_except_table39
+ GCC_except_table8
+ GCC_except_table9
+ __21-[DRClient activate:]_block_invoke_3.cold.1
+ __26-[DRServer eventsHandler:]_block_invoke.cold.2
+ __27-[DRServerManager setupAAS]_block_invoke.43
+ __27-[DRServerManager setupAAS]_block_invoke.43.cold.1
+ __31-[DRServerManager setupRapport]_block_invoke.34
+ __32-[DRServer serviceAddedHandler:]_block_invoke.cold.3
+ __34-[DRServer serviceRemovedHandler:]_block_invoke.cold.2
+ __45-[DRClient addAvailableDataTypes:completion:]_block_invoke_2.cold.1
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.12
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.1
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.2
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.3
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.4
+ __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.5
+ __59-[DRServerManager getClientFromClientDictionary:fromAvail:]_block_invoke.cold.1
+ __59-[DRServerManager getClientFromClientDictionary:fromAvail:]_block_invoke_2.cold.1
+ ___21-[DRClient activate:]_block_invoke_3
+ ___45-[DRClient addAvailableDataTypes:completion:]_block_invoke_3
+ ___45-[DRClient addRequestedDataTypes:completion:]_block_invoke
+ ___45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2
+ ___59-[DRServerManager getClientFromClientDictionary:fromAvail:]_block_invoke
+ ___59-[DRServerManager getClientFromClientDictionary:fromAvail:]_block_invoke_2
+ ___block_descriptor_48_e8_32s40w_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40bs48w_e17_v16?0"NSError"8l
+ ___block_descriptor_56_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_57_e8_32s40s48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40bs48w_e5_v8?0l
+ ___block_descriptor_76_e8_32s40s48bs56w_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40s48b56w
+ ___copy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32s40s48s56w
+ __block_literal_global.105
+ __block_literal_global.45
+ _objc_msgSend$addRequestedDataTypes:completion:
+ _objc_msgSend$compareWithDeviceIdentifier:
+ _objc_msgSend$getClientFromClientDictionary:fromAvail:
+ _objc_msgSend$setAvailableDataTypes:
- -[DRClient addRequestedDataTypes:]
- -[DRServer eventsHandler:].cold.1
- -[DRServer serviceAddedHandler:].cold.1
- -[DRServer serviceRemovedHandler:].cold.1
- GCC_except_table24
- GCC_except_table26
- GCC_except_table40
- GCC_except_table44
- __27-[DRServerManager setupAAS]_block_invoke.44
- __27-[DRServerManager setupAAS]_block_invoke.44.cold.1
- __31-[DRServerManager setupRapport]_block_invoke.35
- __34-[DRClient addRequestedDataTypes:]_block_invoke.cold.1
- __34-[DRClient addRequestedDataTypes:]_block_invoke.cold.2
- __34-[DRClient addRequestedDataTypes:]_block_invoke.cold.3
- __34-[DRClient addRequestedDataTypes:]_block_invoke.cold.4
- __45-[DRClient addAvailableDataTypes:completion:]_block_invoke.cold.1
- __47-[DRServerManager addRequestedDataTypes:types:]_block_invoke.6
- __47-[DRServerManager addRequestedDataTypes:types:]_block_invoke.8
- __47-[DRServerManager addRequestedDataTypes:types:]_block_invoke.8.cold.1
- __47-[DRServerManager addRequestedDataTypes:types:]_block_invoke.cold.1
- __83-[DRServerManager addAvailableDataTypesToClient:dataTypes:connectionID:completion:]_block_invoke.cold.1
- __83-[DRServerManager addAvailableDataTypesToClient:dataTypes:connectionID:completion:]_block_invoke_3.cold.1
- ___34-[DRClient addRequestedDataTypes:]_block_invoke
- ___34-[DRClient addRequestedDataTypes:]_block_invoke_2
- ___47-[DRServerManager addRequestedDataTypes:types:]_block_invoke_2
- ___83-[DRServerManager addAvailableDataTypesToClient:dataTypes:connectionID:completion:]_block_invoke_2
- ___83-[DRServerManager addAvailableDataTypesToClient:dataTypes:connectionID:completion:]_block_invoke_3
- ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
- ___block_descriptor_56_e8_32s40w_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
- ___block_descriptor_68_e8_32s40bs48w_e5_v8?0l
- ___block_descriptor_80_e8_32s40s48s56w64w_e17_v16?0"NSError"8l
- ___block_descriptor_84_e8_32s40s48bs56w64w_e17_v16?0"NSError"8l
- ___copy_helper_block_e8_32s40s48b56w64w
- ___copy_helper_block_e8_32s40s48r56r
- ___copy_helper_block_e8_32s40s48s56w64w
- ___destroy_helper_block_e8_32s40s48r56r
- ___destroy_helper_block_e8_32s40s48s56w64w
- __block_literal_global.100
- __block_literal_global.46
- _objc_msgSend$addRequestedDataTypes:

```
