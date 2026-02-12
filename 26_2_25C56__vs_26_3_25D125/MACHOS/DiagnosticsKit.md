## DiagnosticsKit

> `/System/Library/PrivateFrameworks/DiagnosticsKit.framework/Versions/A/DiagnosticsKit`

```diff

-72.40.7.0.0
-  __TEXT.__text: 0x1f510
+72.80.4.0.0
+  __TEXT.__text: 0x1f868
   __TEXT.__auth_stubs: 0x480
-  __TEXT.__objc_methlist: 0x2a14
+  __TEXT.__objc_methlist: 0x2a64
   __TEXT.__const: 0xb8
-  __TEXT.__cstring: 0x191e
-  __TEXT.__gcc_except_tab: 0x9c8
+  __TEXT.__cstring: 0x199e
+  __TEXT.__gcc_except_tab: 0x9cc
   __TEXT.__oslogstring: 0x1738
-  __TEXT.__unwind_info: 0x878
+  __TEXT.__unwind_info: 0x880
   __TEXT.__objc_classname: 0x625
-  __TEXT.__objc_methname: 0x4e43
-  __TEXT.__objc_methtype: 0xef8
-  __TEXT.__objc_stubs: 0x39e0
+  __TEXT.__objc_methname: 0x4f66
+  __TEXT.__objc_methtype: 0xf32
+  __TEXT.__objc_stubs: 0x3aa0
   __DATA_CONST.__got: 0x248
   __DATA_CONST.__const: 0x220
   __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x108
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1228
+  __DATA_CONST.__objc_selrefs: 0x1258
   __DATA_CONST.__objc_protorefs: 0x70
   __DATA_CONST.__objc_superrefs: 0x100
   __AUTH_CONST.__auth_got: 0x250
   __AUTH_CONST.__const: 0x810
-  __AUTH_CONST.__cfstring: 0xce0
-  __AUTH_CONST.__objc_const: 0x4938
+  __AUTH_CONST.__cfstring: 0xda0
+  __AUTH_CONST.__objc_const: 0x49a8
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH.__objc_data: 0xd20
-  __DATA.__objc_ivar: 0x264
+  __DATA.__objc_ivar: 0x26c
   __DATA.__data: 0xc70
   __DATA.__bss: 0x108
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 909371B9-4098-3B73-98A9-723B4436DCA6
-  Functions: 868
-  Symbols:   2304
+  UUID: 9F1ABDB3-26D2-3AC2-BEB1-8A439E44D659
+  Functions: 874
+  Symbols:   2318
   CStrings:  0
 
Symbols:
+ +[DKAnalytics sendAnalyticsWithEvent:error:extraInfo:]
+ -[DKComponentIdentity dictionaryRepresentation]
+ -[DKExtensionAdapter beginRequest:payload:concurrentContext:completion:]
+ -[DKExtensionAdapter beginRequest:payload:concurrentContext:completion:].cold.1
+ -[DKRequestContext executingConcurrently]
+ -[DKRequestContext payload]
+ -[DKRequestContext setExecutingConcurrently:]
+ -[DKRequestContext setPayload:]
+ GCC_except_table20
+ GCC_except_table33
+ GCC_except_table51
+ OBJC_IVAR_$_DKRequestContext._executingConcurrently
+ OBJC_IVAR_$_DKRequestContext._payload
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.38
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.40
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.41
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.45
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.45.cold.1
+ __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.51
+ ___72-[DKExtensionAdapter beginRequest:payload:concurrentContext:completion:]_block_invoke
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$beginRequest:payload:concurrentContext:completion:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$dictionaryRepresentation
+ _objc_msgSend$executingConcurrently
+ _objc_msgSend$sendAnalyticsWithEvent:error:extraInfo:
+ _objc_msgSend$setExecutingConcurrently:
- -[DKExtensionAdapter beginRequest:payload:completion:]
- -[DKExtensionAdapter beginRequest:payload:completion:].cold.1
- GCC_except_table13
- GCC_except_table14
- GCC_except_table16
- GCC_except_table29
- GCC_except_table32
- GCC_except_table47
- GCC_except_table7
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.25
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.27
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.28
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.32
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.32.cold.1
- __49-[DKExtensionAdapter _attachHandlersToExtension:]_block_invoke.37
- ___54-[DKExtensionAdapter beginRequest:payload:completion:]_block_invoke
- _objc_msgSend$beginRequest:payload:completion:

```
