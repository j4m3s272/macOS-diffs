## UnblockClient

> `/System/Library/PrivateFrameworks/UnblockClient.framework/Versions/A/UnblockClient`

```diff

-10.0.0.0.0
-  __TEXT.__text: 0x64b4
+13.0.0.0.0
+  __TEXT.__text: 0x66f4
   __TEXT.__auth_stubs: 0x350
-  __TEXT.__objc_methlist: 0x508
-  __TEXT.__const: 0x70
-  __TEXT.__gcc_except_tab: 0x140
-  __TEXT.__cstring: 0xb12
-  __TEXT.__oslogstring: 0x57c
-  __TEXT.__unwind_info: 0x170
+  __TEXT.__objc_methlist: 0x538
+  __TEXT.__const: 0x78
+  __TEXT.__gcc_except_tab: 0x150
+  __TEXT.__cstring: 0xb5f
+  __TEXT.__oslogstring: 0x586
+  __TEXT.__unwind_info: 0x178
   __TEXT.__objc_classname: 0x9c
-  __TEXT.__objc_methname: 0xedc
-  __TEXT.__objc_methtype: 0x1c5
-  __TEXT.__objc_stubs: 0xb20
+  __TEXT.__objc_methname: 0xf81
+  __TEXT.__objc_methtype: 0x1d5
+  __TEXT.__objc_stubs: 0xba0
   __DATA_CONST.__got: 0xd8
   __DATA_CONST.__const: 0xe8
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3b8
+  __DATA_CONST.__objc_selrefs: 0x3e8
   __DATA_CONST.__objc_superrefs: 0x30
   __AUTH_CONST.__auth_got: 0x1b8
-  __AUTH_CONST.__const: 0x120
-  __AUTH_CONST.__cfstring: 0xe80
-  __AUTH_CONST.__objc_const: 0xae0
+  __AUTH_CONST.__const: 0x180
+  __AUTH_CONST.__cfstring: 0xee0
+  __AUTH_CONST.__objc_const: 0xb40
   __AUTH_CONST.__objc_intobj: 0x30
-  __DATA.__objc_ivar: 0x80
+  __DATA.__objc_ivar: 0x88
   __DATA.__data: 0xc0
   __DATA_DIRTY.__objc_data: 0x1e0
   __DATA_DIRTY.__bss: 0x10

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: BF473823-3880-3E0E-946F-3F7107C7E825
-  Functions: 137
-  Symbols:   423
+  UUID: 36A639C5-8C46-3D99-95A2-553D596B5288
+  Functions: 145
+  Symbols:   440
   CStrings:  0
 
Symbols:
+ -[UBProcessInfo initWithPid:name:is3P:]
+ -[UBProcessInfo is3P]
+ -[UBProcessInfo telemetryName]
+ -[UBStuckServiceRecoveryResult serviceProcessIs3P]
+ -[UBStuckServiceRecoveryResult setServiceProcessIs3P:]
+ GCC_except_table53
+ OBJC_IVAR_$_UBProcessInfo._is3P
+ OBJC_IVAR_$_UBStuckServiceRecoveryResult._serviceProcessIs3P
+ _OUTLINED_FUNCTION_5
+ __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.301
+ __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.328
+ ___58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke_2
+ ___58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke_3
+ ___58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke_4
+ __block_literal_global.340
+ __block_literal_global.351
+ __block_literal_global.359
+ __block_literal_global.574
+ _objc_msgSend$decodeBoolForKey:
+ _objc_msgSend$encodeBool:forKey:
+ _objc_msgSend$serviceProcessIs3P
+ _objc_msgSend$telemetryName
- -[UBProcessInfo initWithPid:name:]
- GCC_except_table51
- __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.286
- __58-[UBStuckServiceRecoveryResult _recoveryHadEffectiveness:]_block_invoke.313
- __block_literal_global.547

```
