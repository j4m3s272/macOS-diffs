## PushKit

> `/System/Library/Frameworks/PushKit.framework/Versions/A/PushKit`

```diff

-109.100.1.0.0
-  __TEXT.__text: 0x4c58
+109.500.11.0.0
+  __TEXT.__text: 0x51b8
   __TEXT.__auth_stubs: 0x2e0
-  __TEXT.__objc_methlist: 0x778
+  __TEXT.__objc_methlist: 0x798
   __TEXT.__const: 0x48
   __TEXT.__gcc_except_tab: 0x84
   __TEXT.__cstring: 0x41b
-  __TEXT.__unwind_info: 0x218
-  __TEXT.__objc_classname: 0x196
-  __TEXT.__objc_methname: 0x1334
-  __TEXT.__objc_methtype: 0x308
-  __TEXT.__objc_stubs: 0xa40
-  __DATA_CONST.__got: 0x90
+  __TEXT.__unwind_info: 0x260
+  __TEXT.__objc_classname: 0x1a9
+  __TEXT.__objc_methname: 0x13bd
+  __TEXT.__objc_methtype: 0x315
+  __TEXT.__objc_stubs: 0xa80
+  __DATA_CONST.__got: 0x98
   __DATA_CONST.__const: 0x70
-  __DATA_CONST.__objc_classlist: 0x28
+  __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4f0
+  __DATA_CONST.__objc_selrefs: 0x508
   __DATA_CONST.__objc_protorefs: 0x40
   __DATA_CONST.__objc_superrefs: 0x18
   __AUTH_CONST.__auth_got: 0x180
   __AUTH_CONST.__const: 0x380
   __AUTH_CONST.__cfstring: 0x2e0
-  __AUTH_CONST.__objc_const: 0xd58
-  __DATA.__objc_ivar: 0x64
+  __AUTH_CONST.__objc_const: 0xe28
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0x68
   __DATA.__data: 0x3c0
   __DATA_DIRTY.__objc_data: 0x190
   __DATA_DIRTY.__bss: 0x10

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 95B9F88D-BF79-387C-B661-75F01C8250AC
-  Functions: 172
-  Symbols:   479
+  UUID: 8C0F3691-78B5-3AD4-B387-16F531596E96
+  Functions: 179
+  Symbols:   496
   CStrings:  0
 
Symbols:
+ -[PKVoIPPushMetadata mustReport]
+ -[PKVoIPPushMetadata setMustReport:]
+ OBJC_IVAR_$_PKVoIPPushMetadata._mustReport
+ _OBJC_CLASS_$_PKVoIPPushMetadata
+ _OBJC_METACLASS_$_PKVoIPPushMetadata
+ _OUTLINED_FUNCTION_0
+ _OUTLINED_FUNCTION_1
+ __73-[PKPushRegistry voipPayloadReceived:mustPostCall:withCompletionHandler:]_block_invoke.37
+ __73-[PKPushRegistry voipPayloadReceived:mustPostCall:withCompletionHandler:]_block_invoke.47
+ __73-[PKPushRegistry voipPayloadReceived:mustPostCall:withCompletionHandler:]_block_invoke_2.38
+ __OBJC_$_INSTANCE_METHODS_PKVoIPPushMetadata
+ __OBJC_$_INSTANCE_VARIABLES_PKVoIPPushMetadata
+ __OBJC_$_PROP_LIST_PKVoIPPushMetadata
+ __OBJC_CLASS_RO_$_PKVoIPPushMetadata
+ __OBJC_METACLASS_RO_$_PKVoIPPushMetadata
+ ___73-[PKPushRegistry voipPayloadReceived:mustPostCall:withCompletionHandler:]_block_invoke_3
+ __block_literal_global.51
+ _objc_msgSend$pushRegistry:didReceiveIncomingVoIPPushWithPayload:metadata:withCompletionHandler:
+ _objc_msgSend$setMustReport:
+ _objc_retainBlock
- __73-[PKPushRegistry voipPayloadReceived:mustPostCall:withCompletionHandler:]_block_invoke.40
- __block_literal_global.44
- _objc_retainAutoreleaseReturnValue

```
