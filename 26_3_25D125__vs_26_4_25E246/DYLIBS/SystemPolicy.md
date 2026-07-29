## SystemPolicy

> `/System/Library/PrivateFrameworks/SystemPolicy.framework/Versions/A/SystemPolicy`

```diff

-726.80.2.0.0
-  __TEXT.__text: 0x1a834
-  __TEXT.__auth_stubs: 0x8d0
-  __TEXT.__objc_methlist: 0x18a8
+726.100.65.0.0
+  __TEXT.__text: 0x1ac34
+  __TEXT.__auth_stubs: 0x8c0
+  __TEXT.__objc_methlist: 0x1928
   __TEXT.__const: 0xcc
-  __TEXT.__cstring: 0x17cf
-  __TEXT.__gcc_except_tab: 0x21c
-  __TEXT.__oslogstring: 0x14fd
+  __TEXT.__cstring: 0x17e0
+  __TEXT.__gcc_except_tab: 0x208
+  __TEXT.__oslogstring: 0x1544
   __TEXT.__dlopen_cstrs: 0x62
-  __TEXT.__unwind_info: 0x7c0
-  __TEXT.__objc_classname: 0x309
-  __TEXT.__objc_methname: 0x3ea7
-  __TEXT.__objc_methtype: 0xc7b
-  __TEXT.__objc_stubs: 0x24a0
+  __TEXT.__unwind_info: 0x8d0
+  __TEXT.__objc_classname: 0x31f
+  __TEXT.__objc_methname: 0x4028
+  __TEXT.__objc_methtype: 0xce2
+  __TEXT.__objc_stubs: 0x2520
   __DATA_CONST.__got: 0x2e0
-  __DATA_CONST.__const: 0x150
-  __DATA_CONST.__objc_classlist: 0x118
+  __DATA_CONST.__const: 0x170
+  __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xee8
+  __DATA_CONST.__objc_selrefs: 0xf20
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0xd0
+  __DATA_CONST.__objc_superrefs: 0xd8
   __DATA_CONST.__objc_arraydata: 0x490
-  __AUTH_CONST.__auth_got: 0x480
+  __AUTH_CONST.__auth_got: 0x478
   __AUTH_CONST.__auth_ptr: 0x18
   __AUTH_CONST.__const: 0x910
   __AUTH_CONST.__cfstring: 0x2220
-  __AUTH_CONST.__objc_const: 0x3640
+  __AUTH_CONST.__objc_const: 0x3730
   __AUTH_CONST.__objc_arrayobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH.__objc_data: 0xa0
-  __DATA.__objc_ivar: 0x298
+  __AUTH.__objc_data: 0xf0
+  __DATA.__objc_ivar: 0x2a0
   __DATA.__data: 0x248
   __DATA.__bss: 0xd0
   __DATA_DIRTY.__objc_data: 0xa50

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libmis.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6E6D7AC0-63CC-37F5-9853-30DCAFF669AC
-  Functions: 789
-  Symbols:   1902
+  UUID: 8618CC84-FA89-362C-AD11-E70A0B62EFF8
+  Functions: 812
+  Symbols:   1955
   CStrings:  0
 
Symbols:
+ -[SPCodeEvaluationProxy .cxx_destruct]
+ -[SPCodeEvaluationProxy dealloc]
+ -[SPCodeEvaluationProxy init]
+ -[SPCodeEvaluationProxy showXProtectBlockedPrompt:forUser:error:]
+ -[SPExecutionPolicy addGatekeeperOverrideForPersistentIdentifier:error:]
+ -[SPInstallationPolicy trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:afterPreInstallScript:error:]
+ -[SPMetrics reportMalwareBlock:path:error:]
+ GCC_except_table50
+ OBJC_IVAR_$_SPCodeEvaluationProxy._connection
+ OBJC_IVAR_$_SPCodeEvaluationProxy._interface
+ _OBJC_CLASS_$_SPCodeEvaluationProxy
+ _OBJC_METACLASS_$_SPCodeEvaluationProxy
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_INSTANCE_METHODS_SPCodeEvaluationProxy
+ __OBJC_$_INSTANCE_VARIABLES_SPCodeEvaluationProxy
+ __OBJC_CLASS_RO_$_SPCodeEvaluationProxy
+ __OBJC_METACLASS_RO_$_SPCodeEvaluationProxy
+ ___122-[SPInstallationPolicy trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:afterPreInstallScript:error:]_block_invoke
+ ___43-[SPMetrics reportMalwareBlock:path:error:]_block_invoke
+ ___65-[SPCodeEvaluationProxy showXProtectBlockedPrompt:forUser:error:]_block_invoke
+ ___72-[SPExecutionPolicy addGatekeeperOverrideForPersistentIdentifier:error:]_block_invoke
+ ___block_descriptor_44_e28_v24?08?<v?B"NSError">16l
+ ___block_descriptor_58_e8_32s40s48s_e28_v24?08?<v?B"NSError">16l
+ __block_literal_global.122
+ __block_literal_global.124
+ __block_literal_global.126
+ _isInterpreterScansEnabled
+ _objc_msgSend$addGatekeeperOverrideForPersistentIdentifier:withReply:
+ _objc_msgSend$reportMalwareBlock:withPath:withReply:
+ _objc_msgSend$showXProtectBlockedPrompt:forUser:withReply:
+ _objc_msgSend$trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:afterPreInstallScript:error:
+ _objc_msgSend$trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:afterPreInstallScript:withReply:
+ findOuterMostBundle.cold.2
- GCC_except_table48
- ___100-[SPInstallationPolicy trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:error:]_block_invoke
- ___block_descriptor_57_e8_32s40s48s_e28_v24?08?<v?B"NSError">16l
- __block_literal_global.115
- __block_literal_global.117
- __block_literal_global.119
- __block_literal_global.78
- _objc_msgSend$trustPackagePayload:withDestinationTarget:withHashMap:withUserConsent:withReply:
- _objc_retainAutoreleaseReturnValue

```
