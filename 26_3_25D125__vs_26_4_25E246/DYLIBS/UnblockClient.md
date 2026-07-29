## UnblockClient

> `/System/Library/PrivateFrameworks/UnblockClient.framework/Versions/A/UnblockClient`

```diff

-13.0.0.0.0
-  __TEXT.__text: 0x66f4
-  __TEXT.__auth_stubs: 0x350
-  __TEXT.__objc_methlist: 0x538
+14.0.0.0.0
+  __TEXT.__text: 0x6ba8
+  __TEXT.__auth_stubs: 0x340
+  __TEXT.__objc_methlist: 0x558
   __TEXT.__const: 0x78
-  __TEXT.__gcc_except_tab: 0x150
-  __TEXT.__cstring: 0xb5f
+  __TEXT.__gcc_except_tab: 0x10c
+  __TEXT.__cstring: 0xf1f
   __TEXT.__oslogstring: 0x586
-  __TEXT.__unwind_info: 0x178
-  __TEXT.__objc_classname: 0x9c
-  __TEXT.__objc_methname: 0xf81
+  __TEXT.__unwind_info: 0x170
+  __TEXT.__objc_classname: 0x9f
+  __TEXT.__objc_methname: 0xfc9
   __TEXT.__objc_methtype: 0x1d5
-  __TEXT.__objc_stubs: 0xba0
+  __TEXT.__objc_stubs: 0xbe0
   __DATA_CONST.__got: 0xd8
-  __DATA_CONST.__const: 0xe8
+  __DATA_CONST.__const: 0x118
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e8
+  __DATA_CONST.__objc_selrefs: 0x400
   __DATA_CONST.__objc_superrefs: 0x30
-  __AUTH_CONST.__auth_got: 0x1b8
+  __AUTH_CONST.__auth_got: 0x1b0
   __AUTH_CONST.__const: 0x180
-  __AUTH_CONST.__cfstring: 0xee0
-  __AUTH_CONST.__objc_const: 0xb40
+  __AUTH_CONST.__cfstring: 0x10e0
+  __AUTH_CONST.__objc_const: 0xb78
   __AUTH_CONST.__objc_intobj: 0x30
-  __DATA.__objc_ivar: 0x88
+  __DATA.__objc_ivar: 0x8c
   __DATA.__data: 0xc0
   __DATA_DIRTY.__objc_data: 0x1e0
   __DATA_DIRTY.__bss: 0x10

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 23A8B570-D041-3C14-A53D-801F7C170669
-  Functions: 145
-  Symbols:   440
+  UUID: 3A33AC5B-AF8F-324B-B165-BB766716E5AD
+  Functions: 151
+  Symbols:   449
   CStrings:  0
 
Symbols:
+ -[UBStuckServiceRecoveryResult suppressTelemetry]
+ -[UBUnblockClient clientName]
+ -[UBUnblockClient setClientName:]
+ -[UBUnblockClient(XPCHandling) openConnectionToUnblockService].cold.3
+ GCC_except_table54
+ OBJC_IVAR_$_UBUnblockClient._clientName
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.343
+ __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.370
+ __OBJC_$_PROP_LIST_UBUnblockClient
+ __block_literal_global.382
+ __block_literal_global.393
+ __block_literal_global.401
+ __block_literal_global.623
+ __os_log_debug_impl
+ _objc_msgSend$UTF8String
+ _objc_msgSend$setThreadID:
- GCC_except_table53
- __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.301
- __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.328
- __block_literal_global.340
- __block_literal_global.351
- __block_literal_global.359
- __block_literal_global.574
- _objc_retainAutoreleaseReturnValue
- _objc_unsafeClaimAutoreleasedReturnValue

```
