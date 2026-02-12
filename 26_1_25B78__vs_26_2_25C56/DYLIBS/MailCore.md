## MailCore

> `/System/Library/PrivateFrameworks/MailCore.framework/Versions/A/MailCore`

```diff

-3864.200.81.1.6
-  __TEXT.__text: 0x893bc
-  __TEXT.__auth_stubs: 0x1200
-  __TEXT.__objc_methlist: 0x802c
+3864.300.41.1.7
+  __TEXT.__text: 0x8934c
+  __TEXT.__auth_stubs: 0x1220
+  __TEXT.__objc_methlist: 0x8044
   __TEXT.__const: 0x4a0
-  __TEXT.__cstring: 0x7d9f
-  __TEXT.__gcc_except_tab: 0x16ac
-  __TEXT.__oslogstring: 0x1b85
-  __TEXT.__unwind_info: 0x1fe8
-  __TEXT.__objc_classname: 0xdba
-  __TEXT.__objc_methname: 0x141d5
+  __TEXT.__cstring: 0x7d22
+  __TEXT.__gcc_except_tab: 0x16ec
+  __TEXT.__oslogstring: 0x1be5
+  __TEXT.__unwind_info: 0x1ff0
+  __TEXT.__objc_classname: 0xdd0
+  __TEXT.__objc_methname: 0x141ee
   __TEXT.__objc_methtype: 0x2b76
-  __TEXT.__objc_stubs: 0x10620
-  __DATA_CONST.__got: 0x10f0
-  __DATA_CONST.__const: 0x11d0
+  __TEXT.__objc_stubs: 0x10680
+  __DATA_CONST.__got: 0x10f8
+  __DATA_CONST.__const: 0x1208
   __DATA_CONST.__objc_classlist: 0x360
   __DATA_CONST.__objc_catlist: 0xb8
-  __DATA_CONST.__objc_protolist: 0x118
+  __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x53a0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x280
-  __DATA_CONST.__objc_arraydata: 0x190
-  __AUTH_CONST.__auth_got: 0x910
+  __DATA_CONST.__objc_arraydata: 0x1a0
+  __AUTH_CONST.__auth_got: 0x920
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x12c0
-  __AUTH_CONST.__cfstring: 0x9040
-  __AUTH_CONST.__objc_const: 0xc998
+  __AUTH_CONST.__const: 0x1320
+  __AUTH_CONST.__cfstring: 0x9000
+  __AUTH_CONST.__objc_const: 0xc9f0
   __AUTH_CONST.__objc_arrayobj: 0xa8
-  __AUTH_CONST.__objc_dictobj: 0x28
+  __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x180
   __AUTH.__objc_data: 0xaa0
   __DATA.__objc_ivar: 0x78c
-  __DATA.__data: 0xd50
+  __DATA.__data: 0xdb0
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x1f0
+  __DATA.__bss: 0x1e8
   __DATA_DIRTY.__objc_data: 0x1720
   __DATA_DIRTY.__bss: 0x3f0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E54377C2-096D-3406-B3D1-1496BC724DEE
-  Functions: 2818
-  Symbols:   7876
+  UUID: DCF5E7C6-807C-31CF-9511-D1DF89E26F63
+  Functions: 2819
+  Symbols:   7891
   CStrings:  0
 
Symbols:
+ -[MCProgressManager diagnosticsCategory]
+ -[MCProgressManager gatherDiagnostics]
+ MCRegisterDiagnostics.lock
+ MCRegisterDiagnostics.registered
+ MCRegisterDiagnostics.workloop
+ _EFLogRegisterStateCaptureBlock
+ _MCRegisterDiagnostics
+ _OBJC_CLASS_$_EFCancelationToken
+ __MCRegisterDiagnostics_block_invoke.5
+ __OBJC_$_PROP_LIST_MCDiagnosticsLoggable
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MCDiagnosticsLoggable
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MCDiagnosticsLoggable
+ __OBJC_$_PROTOCOL_REFS_MCDiagnosticsLoggable
+ __OBJC_LABEL_PROTOCOL_$_MCDiagnosticsLoggable
+ __OBJC_PROTOCOL_$_MCDiagnosticsLoggable
+ ___38-[MCProgressManager gatherDiagnostics]_block_invoke
+ ___38-[MCProgressManager gatherDiagnostics]_block_invoke_2
+ ___38-[MCProgressManager gatherDiagnostics]_block_invoke_3
+ ___MCRegisterDiagnostics_block_invoke
+ ___block_descriptor_32_e34_"NSDictionary"16?0"NSProgress"8l
+ ___block_descriptor_32_e39_"NSDictionary"16?0"MCProgressEntry"8l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40w_e19_"NSDictionary"8?0l
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40w
+ __block_literal_global.35
+ __block_literal_global.50
+ _dispatch_queue_attr_make_with_autorelease_frequency
+ _dispatch_queue_create_with_target$V2
+ _dispatch_workloop_create
+ _objc_msgSend$addCancelable:
+ _objc_msgSend$diagnosticsCategory
+ _objc_msgSend$gatherDiagnostics
+ _objc_msgSend$numberWithLongLong:
+ _objc_msgSend$performSyncBlock:
+ _objc_msgSend$tokenWithLabel:cancelationBlock:
+ _objc_msgSend$weakToStrongObjectsMapTable
- +[MCWorkerThread test_waitUntilAllOperationsAreFinished]
- +[MCWorkerThread test_waitUntilAllOperationsAreFinished].cold.1
- -[MCProgressManager _diagnosticsNotificationReceived:]
- MCLogDiagnostics.cold.1
- _CFBundleCopyInfoDictionaryForURL
- _CFURLCreateWithFileSystemPath
- _MCBeginSystemDiagnostics
- _MCDeleteLogsAndDiagnostics
- _MCLogDiagnostics
- _MCPerformDiagnosticsNotification
- ___getDiagnosticsDirectoryURL_block_invoke
- ___getLogsDirectoryURL_block_invoke
- __block_literal_global.23
- __block_literal_global.31
- _getLogsDirectoryURL
- _objc_msgSend$arguments
- _objc_msgSend$processName
- _objc_msgSend$seekToEndOfFile
- _objc_msgSend$synchronizeFile
- getDiagnosticsDirectoryURL.diagnosticsDirectoryURL
- getDiagnosticsDirectoryURL.predicate
- getLogsDirectoryURL.cold.1
- getLogsDirectoryURL.logsDirectoryURL
- getLogsDirectoryURL.predicate

```
