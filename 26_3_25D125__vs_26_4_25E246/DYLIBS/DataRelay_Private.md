## DataRelay_Private

> `/System/Library/PrivateFrameworks/DataRelay_Private.framework/Versions/A/DataRelay_Private`

```diff

-33.1.0.0.0
-  __TEXT.__text: 0xffa4
-  __TEXT.__auth_stubs: 0x2c0
-  __TEXT.__objc_methlist: 0xac0
+34.29.0.1.0
+  __TEXT.__text: 0x107a0
+  __TEXT.__auth_stubs: 0x2b0
+  __TEXT.__objc_methlist: 0xbb0
   __TEXT.__const: 0x58
-  __TEXT.__gcc_except_tab: 0x670
-  __TEXT.__cstring: 0x23f6
-  __TEXT.__unwind_info: 0x580
-  __TEXT.__objc_classname: 0xc0
-  __TEXT.__objc_methname: 0x1d59
-  __TEXT.__objc_methtype: 0x2ca
-  __TEXT.__objc_stubs: 0x1880
+  __TEXT.__gcc_except_tab: 0x65c
+  __TEXT.__cstring: 0x23f9
+  __TEXT.__unwind_info: 0x678
+  __TEXT.__objc_classname: 0xdc
+  __TEXT.__objc_methname: 0x1e05
+  __TEXT.__objc_methtype: 0x2e3
+  __TEXT.__objc_stubs: 0x18e0
   __DATA_CONST.__got: 0x120
   __DATA_CONST.__const: 0xb8
-  __DATA_CONST.__objc_classlist: 0x60
+  __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7b0
-  __DATA_CONST.__objc_superrefs: 0x60
+  __DATA_CONST.__objc_selrefs: 0x7e0
+  __DATA_CONST.__objc_superrefs: 0x68
   __DATA_CONST.__objc_arraydata: 0x130
-  __AUTH_CONST.__auth_got: 0x170
+  __AUTH_CONST.__auth_got: 0x168
   __AUTH_CONST.__const: 0x8c0
   __AUTH_CONST.__cfstring: 0x920
-  __AUTH_CONST.__objc_const: 0x1128
+  __AUTH_CONST.__objc_const: 0x12f8
   __AUTH_CONST.__objc_intobj: 0x138
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0xd8
+  __AUTH.__objc_data: 0x370
+  __DATA.__objc_ivar: 0xe4
   __DATA.__data: 0x548
   __DATA.__bss: 0x10
   __DATA_DIRTY.__objc_data: 0xf0

   - /System/Library/PrivateFrameworks/Rapport.framework/Versions/A/Rapport
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: DD321B6D-85BB-3726-A20F-EC91F7B06BFE
-  Functions: 433
-  Symbols:   951
+  UUID: AA6B08B7-2BA3-3A50-A08B-BA800DCDA436
+  Functions: 475
+  Symbols:   1017
   CStrings:  0
 
Symbols:
+ -[DRClient dataHandler:opcode:data:]
+ -[DRClient dataHandler:opcode:data:].cold.1
+ -[DRClient requestHandler:request:]
+ -[DRHIDClientHRM getHeartRateLocation:location:]
+ -[DRHIDClientHRM handleEvent:withService:].cold.2
+ -[DRSPDClient .cxx_destruct]
+ -[DRSPDClient activate]
+ -[DRSPDClient dealloc]
+ -[DRSPDClient handleEvent:]
+ -[DRSPDClient handleRequest:]
+ -[DRSPDClient init]
+ -[DRSPDClient invalidate]
+ -[DRSPDClient isActivated]
+ -[DRSPDClient requestHandler]
+ -[DRSPDClient reset]
+ -[DRSPDClient setIsActivated:]
+ -[DRSPDClient setRequestHandler:]
+ -[DRSPDServer .cxx_destruct]
+ -[DRSPDServer activate]
+ -[DRSPDServer eventHandler]
+ -[DRSPDServer handleEvent:]
+ -[DRSPDServer handleRequest:]
+ -[DRSPDServer setEventHandler:]
+ OBJC_IVAR_$_DRSPDClient._isActivated
+ OBJC_IVAR_$_DRSPDClient._requestHandler
+ OBJC_IVAR_$_DRSPDServer._eventHandler
+ _OBJC_CLASS_$_DRSPDClient
+ _OBJC_CLASS_$_DRSPDServer
+ _OBJC_METACLASS_$_DRSPDClient
+ _OBJC_METACLASS_$_DRSPDServer
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __34-[DRClient routedWxDeviceChanged:]_block_invoke.cold.2
+ __35-[DRClient requestHandler:request:]_block_invoke.cold.1
+ __OBJC_$_INSTANCE_METHODS_DRSPDClient
+ __OBJC_$_INSTANCE_METHODS_DRSPDServer
+ __OBJC_$_INSTANCE_VARIABLES_DRSPDClient
+ __OBJC_$_INSTANCE_VARIABLES_DRSPDServer
+ __OBJC_$_PROP_LIST_DRSPDClient
+ __OBJC_$_PROP_LIST_DRSPDServer
+ __OBJC_CLASS_RO_$_DRSPDClient
+ __OBJC_CLASS_RO_$_DRSPDServer
+ __OBJC_METACLASS_RO_$_DRSPDClient
+ __OBJC_METACLASS_RO_$_DRSPDServer
+ ___35-[DRClient requestHandler:request:]_block_invoke
+ ___36-[DRClient dataHandler:opcode:data:]_block_invoke
+ ___45-[DRClient addRequestedDataTypes:completion:]_block_invoke_3
+ ___block_descriptor_56_e8_32s40s_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s_e5_v8?0l
+ __block_literal_global.107
+ _objc_msgSend$dataHandler:opcode:data:
+ _objc_msgSend$eventHandler
+ _objc_msgSend$getHeartRateLocation:location:
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$requestHandler
+ _objc_msgSend$requestHandler:request:
- -[DRClient dataHandler:serviceID:opcode:data:]
- -[DRClient dataHandler:serviceID:opcode:data:].cold.1
- -[DRClient routedWxDeviceChanged:].cold.1
- -[DRClient setReportHandler:]
- __29-[DRClient setReportHandler:]_block_invoke.cold.1
- __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.12
- __45-[DRClient addRequestedDataTypes:completion:]_block_invoke_2.cold.5
- ___29-[DRClient setReportHandler:]_block_invoke
- ___46-[DRClient dataHandler:serviceID:opcode:data:]_block_invoke
- ___block_descriptor_40_e8_32w_e38_v40?0Q8Q16Q24"NSMutableDictionary"32l
- ___block_descriptor_72_e8_32s40s_e5_v8?0l
- __block_literal_global.105
- _objc_msgSend$dataHandler:serviceID:opcode:data:
- _objc_msgSend$initWithDictionary:
- _objc_msgSend$setReportHandler:
- _objc_retainAutoreleaseReturnValue

```
