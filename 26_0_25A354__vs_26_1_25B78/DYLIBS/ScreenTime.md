## ScreenTime

> `/System/iOSSupport/System/Library/Frameworks/ScreenTime.framework/Versions/A/ScreenTime`

```diff

-604.1.0.0.0
-  __TEXT.__text: 0x5a0c
-  __TEXT.__auth_stubs: 0x390
-  __TEXT.__objc_methlist: 0x78c
+605.1.19.201.0
+  __TEXT.__text: 0x4c30
+  __TEXT.__auth_stubs: 0x360
+  __TEXT.__objc_methlist: 0x724
   __TEXT.__const: 0x80
-  __TEXT.__cstring: 0x33f
-  __TEXT.__gcc_except_tab: 0x1cc
-  __TEXT.__oslogstring: 0x5e2
-  __TEXT.__unwind_info: 0x290
-  __TEXT.__objc_classname: 0x134
-  __TEXT.__objc_methname: 0x16f7
+  __TEXT.__cstring: 0x323
+  __TEXT.__gcc_except_tab: 0x9c
+  __TEXT.__oslogstring: 0x540
+  __TEXT.__unwind_info: 0x240
+  __TEXT.__objc_classname: 0x102
+  __TEXT.__objc_methname: 0x16e6
   __TEXT.__objc_methtype: 0x5c4
-  __TEXT.__objc_stubs: 0x1060
-  __DATA_CONST.__got: 0x138
-  __DATA_CONST.__const: 0x378
-  __DATA_CONST.__objc_classlist: 0x48
-  __DATA_CONST.__objc_protolist: 0x38
+  __TEXT.__objc_stubs: 0x1040
+  __DATA_CONST.__got: 0x130
+  __DATA_CONST.__const: 0x348
+  __DATA_CONST.__objc_classlist: 0x40
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5d8
-  __DATA_CONST.__objc_protorefs: 0x20
+  __DATA_CONST.__objc_selrefs: 0x5d0
+  __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x28
   __DATA_CONST.__objc_arraydata: 0x8
-  __AUTH_CONST.__auth_got: 0x1d8
-  __AUTH_CONST.__const: 0xe0
+  __AUTH_CONST.__auth_got: 0x1c0
+  __AUTH_CONST.__const: 0xc0
   __AUTH_CONST.__cfstring: 0x220
-  __AUTH_CONST.__objc_const: 0xf58
+  __AUTH_CONST.__objc_const: 0xe98
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0xf0
+  __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0x54
-  __DATA.__data: 0x2a0
+  __DATA.__data: 0x240
   __DATA_DIRTY.__objc_data: 0x1e0
   __DATA_DIRTY.__bss: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/iOSSupport/System/Library/Frameworks/UIKit.framework/Versions/A/UIKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 32797A78-72D8-3833-9005-646C9B31668B
-  Functions: 183
-  Symbols:   612
+  UUID: 050ED28C-7D56-33A0-AE39-AB79DE0C28B8
+  Functions: 163
+  Symbols:   565
   CStrings:  0
 
Symbols:
+ __32-[STWebHistory deleteAllHistory]_block_invoke.cold.1
+ __32-[STWebHistory deleteAllHistory]_block_invoke.cold.2
+ __36-[STWebHistory deleteHistoryForURL:]_block_invoke.cold.1
+ __36-[STWebHistory deleteHistoryForURL:]_block_invoke.cold.2
+ __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke.cold.1
+ __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke.cold.2
+ __58-[STScreenTimeConfigurationObserver _requestConfiguration]_block_invoke.cold.1
+ _objc_msgSend$initWithBundleIdentifier:profileIdentifier:URL:
- +[STPublicServiceConnection newConnection]
- -[STScreenTimeConfigurationObserver _requestConfiguration].cold.1
- -[STWebHistory deleteAllHistory].cold.1
- -[STWebHistory deleteAllHistory].cold.2
- -[STWebHistory deleteHistoryDuringInterval:].cold.1
- -[STWebHistory deleteHistoryDuringInterval:].cold.2
- -[STWebHistory deleteHistoryForURL:].cold.1
- -[STWebHistory deleteHistoryForURL:].cold.2
- GCC_except_table12
- GCC_except_table18
- GCC_except_table23
- _OBJC_CLASS_$_STPublicServiceConnection
- _OBJC_METACLASS_$_STPublicServiceConnection
- _OUTLINED_FUNCTION_4
- _OUTLINED_FUNCTION_5
- _STPublicMachServiceName
- __32-[STWebHistory deleteAllHistory]_block_invoke.19
- __32-[STWebHistory deleteAllHistory]_block_invoke.19.cold.1
- __32-[STWebHistory deleteAllHistory]_block_invoke.19.cold.2
- __32-[STWebHistory deleteAllHistory]_block_invoke_2.20
- __32-[STWebHistory deleteAllHistory]_block_invoke_2.20.cold.1
- __36-[STWebHistory deleteHistoryForURL:]_block_invoke.15
- __36-[STWebHistory deleteHistoryForURL:]_block_invoke.15.cold.1
- __36-[STWebHistory deleteHistoryForURL:]_block_invoke.15.cold.2
- __36-[STWebHistory deleteHistoryForURL:]_block_invoke_2.16
- __36-[STWebHistory deleteHistoryForURL:]_block_invoke_2.16.cold.1
- __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke.17
- __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke.17.cold.1
- __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke.17.cold.2
- __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke_2.18
- __44-[STWebHistory deleteHistoryDuringInterval:]_block_invoke_2.18.cold.1
- __58-[STScreenTimeConfigurationObserver _requestConfiguration]_block_invoke.38
- __58-[STScreenTimeConfigurationObserver _requestConfiguration]_block_invoke.38.cold.1
- __58-[STScreenTimeConfigurationObserver _requestConfiguration]_block_invoke_2.39
- __58-[STScreenTimeConfigurationObserver _requestConfiguration]_block_invoke_2.39.cold.1
- __Block_object_dispose
- __OBJC_$_CLASS_METHODS_STPublicServiceConnection
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_STPublicServiceProtocol
- __OBJC_$_PROTOCOL_METHOD_TYPES_STPublicServiceProtocol
- __OBJC_CLASS_RO_$_STPublicServiceConnection
- __OBJC_LABEL_PROTOCOL_$_STPublicServiceProtocol
- __OBJC_METACLASS_RO_$_STPublicServiceConnection
- __OBJC_PROTOCOL_$_STPublicServiceProtocol
- __OBJC_PROTOCOL_REFERENCE_$_STPublicServiceProtocol
- ___Block_byref_object_copy_
- ___Block_byref_object_dispose_
- ___block_descriptor_40_e8_32r_e17_v16?0"NSError"8lr32l8
- __os_feature_enabled_impl
- _objc_msgSend$initWithBundleIdentifier:URL:
- _objc_msgSend$remoteObjectProxyWithErrorHandler:
- _objc_retain_x23

```
