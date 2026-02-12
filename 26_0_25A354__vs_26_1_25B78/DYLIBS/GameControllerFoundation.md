## GameControllerFoundation

> `/System/Library/PrivateFrameworks/GameControllerFoundation.framework/Versions/A/GameControllerFoundation`

```diff

-13.0.39.0.0
-  __TEXT.__text: 0x78828
+13.1.8.0.0
+  __TEXT.__text: 0x78998
   __TEXT.__auth_stubs: 0x12b0
-  __TEXT.__objc_methlist: 0x696c
+  __TEXT.__objc_methlist: 0x6994
   __TEXT.__const: 0x128
   __TEXT.__gcc_except_tab: 0x3328
-  __TEXT.__cstring: 0x703d
+  __TEXT.__cstring: 0x7075
   __TEXT.__oslogstring: 0x326f
   __TEXT.__ustring: 0x58
-  __TEXT.__unwind_info: 0x2150
+  __TEXT.__unwind_info: 0x2148
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_classname: 0x1767
-  __TEXT.__objc_methname: 0x9006
-  __TEXT.__objc_methtype: 0x29ba
-  __TEXT.__objc_stubs: 0x5280
-  __DATA_CONST.__got: 0x4c8
+  __TEXT.__objc_methname: 0x902d
+  __TEXT.__objc_methtype: 0x29d4
+  __TEXT.__objc_stubs: 0x52e0
+  __DATA_CONST.__got: 0x4d0
   __DATA_CONST.__const: 0xb20
   __DATA_CONST.__objc_classlist: 0x468
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x160
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1de0
+  __DATA_CONST.__objc_selrefs: 0x1df0
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0x430
   __DATA_CONST.__objc_arraydata: 0x140
   __AUTH_CONST.__auth_got: 0x970
-  __AUTH_CONST.__const: 0x1930
-  __AUTH_CONST.__cfstring: 0x6da0
-  __AUTH_CONST.__objc_const: 0x14678
+  __AUTH_CONST.__const: 0x1950
+  __AUTH_CONST.__cfstring: 0x6dc0
+  __AUTH_CONST.__objc_const: 0x14690
   __AUTH_CONST.__objc_intobj: 0x240
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH.__objc_data: 0x2620
   __AUTH.__data: 0x10b0
-  __DATA.__objc_ivar: 0x870
+  __DATA.__objc_ivar: 0x86c
   __DATA.__data: 0x1080
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x130
+  __DATA.__bss: 0x128
   __DATA_DIRTY.__objc_data: 0x5f0
-  __DATA_DIRTY.__bss: 0x90
+  __DATA_DIRTY.__bss: 0xa8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F1BF271C-09BD-3C78-A3C8-0B1BE42A586A
-  Functions: 2939
-  Symbols:   7181
+  UUID: A78CA53C-22D4-32EE-B0E8-45FC54D94295
+  Functions: 2944
+  Symbols:   7192
   CStrings:  0
 
Symbols:
+ -[GCIONotificationPort addCancellationHandler:onQueue:]
+ -[GCIONotificationPort addCancellationHandler:onQueue:].cold.1
+ -[GCIONotificationPort addCancellationHandler:onQueue:].cold.2
+ -[GCIONotificationPort setQueue:]
+ -[GCIONotificationPort setQueue:].cold.1
+ __55-[GCIONotificationPort addCancellationHandler:onQueue:]_block_invoke.17
+ __OBJC_$_PROP_LIST_GCIONotificationPort
+ ___55-[GCIONotificationPort addCancellationHandler:onQueue:]_block_invoke
+ ____gc_log_signpost_block_invoke
+ __block_literal_global.12
+ __block_literal_global.14
+ __block_literal_global.18
+ __block_literal_global.20
+ __gc_log_signpost
+ _gc_log_signpost.Log
+ _gc_log_signpost.cold.1
+ _gc_log_signpost.onceToken
+ _objc_msgSend$addCancellationHandler:onQueue:
+ _objc_msgSend$port
+ _objc_msgSend$queue
+ _objc_msgSend$setQueue:
+ _objc_msgSend$wakePort
- -[GCIONotificationPort initWithMainPort:queue:cancellationHandler:]
- -[GCIONotificationPort setQueue:cancellationHandler:]
- -[GCIONotificationPort setQueue:cancellationHandler:].cold.1
- OBJC_IVAR_$_GCIONotificationPort._cancellationSource
- __53-[GCIONotificationPort setQueue:cancellationHandler:]_block_invoke.14
- ___53-[GCIONotificationPort setQueue:cancellationHandler:]_block_invoke
- __block_literal_global.15
- __block_literal_global.17
- __block_literal_global.5
- __block_literal_global.9
- _objc_msgSend$initWithMainPort:queue:cancellationHandler:
- _objc_msgSend$setQueue:cancellationHandler:

```
