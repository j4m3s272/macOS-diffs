## UnblockService

> `/System/Library/PrivateFrameworks/UnblockService.framework/Versions/A/UnblockService`

```diff

-10.0.0.0.0
-  __TEXT.__text: 0xcfa8
-  __TEXT.__auth_stubs: 0x490
-  __TEXT.__objc_methlist: 0x3b8
-  __TEXT.__const: 0xc0
-  __TEXT.__gcc_except_tab: 0xd8
-  __TEXT.__cstring: 0x4b0
-  __TEXT.__oslogstring: 0x190b
-  __TEXT.__unwind_info: 0x1e0
+13.0.0.0.0
+  __TEXT.__text: 0xd5e4
+  __TEXT.__auth_stubs: 0x540
+  __TEXT.__objc_methlist: 0x3c8
+  __TEXT.__const: 0xd0
+  __TEXT.__gcc_except_tab: 0x1ec
+  __TEXT.__cstring: 0x4b1
+  __TEXT.__oslogstring: 0x1976
+  __TEXT.__unwind_info: 0x200
   __TEXT.__objc_classname: 0xbd
-  __TEXT.__objc_methname: 0x152d
-  __TEXT.__objc_methtype: 0x2b2
+  __TEXT.__objc_methname: 0x159b
+  __TEXT.__objc_methtype: 0x2aa
   __TEXT.__objc_stubs: 0x1720
-  __DATA_CONST.__got: 0x130
+  __DATA_CONST.__got: 0x138
   __DATA_CONST.__const: 0x40
   __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x620
+  __DATA_CONST.__objc_selrefs: 0x628
   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x258
-  __AUTH_CONST.__const: 0x210
+  __AUTH_CONST.__auth_got: 0x2b0
+  __AUTH_CONST.__const: 0x270
   __AUTH_CONST.__cfstring: 0x380
-  __AUTH_CONST.__objc_const: 0x8f8
+  __AUTH_CONST.__objc_const: 0x908
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x30
   __DATA.__objc_ivar: 0x80

   - /System/Library/PrivateFrameworks/UnblockClient.framework/Versions/A/UnblockClient
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: B4484F94-C71B-3AE1-9DF5-720C4EC878B4
-  Functions: 168
-  Symbols:   577
+  UUID: 567B7196-3133-3A97-97B5-6B2FB389CB71
+  Functions: 170
+  Symbols:   596
   CStrings:  0
 
Symbols:
+ -[UBUnblockReactiveRecovery dependencyChainForNode:processInfos:options:]
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.1
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.2
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.3
+ -[UBUnblockReactiveRecovery processThreadInfosForDeadlock:processInfos:options:]
+ -[UBUnblockReactiveRecovery taskIs3PApp:options:]
+ -[UBUnblockReactiveRecovery taskIs3PApp:options:].cold.1
+ -[UBUnblockReactiveRecovery taskIs3PApp:options:].cold.2
+ -[UBUnblockReactiveRecovery taskIs3PAppDict]
+ -[UBUnblockService(XPCHandling) handleIncomingMessage:].cold.3
+ GCC_except_table45
+ GCC_except_table73
+ GCC_except_table74
+ TakeLiveStackshot.cold.1
+ TakeLiveStackshot.cold.2
+ TakeLiveStackshot.cold.3
+ TakeLiveStackshot.cold.4
+ _TakeLiveStackshot
+ __117-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]_block_invoke.199
+ ___117-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]_block_invoke
+ ___49-[UBUnblockReactiveRecovery taskIs3PApp:options:]_block_invoke
+ ___block_descriptor_44_e8_32s_e33_v16?0"NSObject<OS_xpc_object>"8l
+ ___block_descriptor_52_e8_32s40w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s_e31_"UBProcessInfo"16?0"SATask"8l
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40w
+ __block_literal_global.202
+ __block_literal_global.283
+ __block_literal_global.286
+ __dispatch_source_type_proc
+ __xpc_error_key_description
+ _dispatch_activate
+ _dispatch_get_global_queue
+ _dispatch_source_cancel
+ _dispatch_source_create
+ _dispatch_source_set_event_handler
+ _objc_copyWeak
+ _objc_destroyWeak
+ _objc_initWeak
+ _objc_loadWeakRetained
+ _objc_msgSend$dependencyChainForNode:processInfos:options:
+ _objc_msgSend$fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:
+ _objc_msgSend$initWithPid:name:is3P:
+ _objc_msgSend$processThreadInfosForDeadlock:processInfos:options:
+ _objc_msgSend$setServiceProcessIs3P:
+ _objc_msgSend$taskIs3PApp:options:
+ _objc_msgSend$unarchivedArrayOfObjectsOfClass:fromData:error:
+ _objc_sync_enter
+ _objc_sync_exit
- -[UBUnblockReactiveRecovery dependencyChainForNode:processInfos:]
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:]
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:].cold.1
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:].cold.2
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:].cold.3
- -[UBUnblockReactiveRecovery processThreadInfosForDeadlock:processInfos:]
- -[UBUnblockReactiveRecovery taskIs3PApp:]
- -[UBUnblockReactiveRecovery taskIs3PApp:].cold.1
- -[UBUnblockReactiveRecovery taskIs3PApp:].cold.2
- -[UBUnblockReactiveRecovery taskIs3PApp:].cold.3
- -[UBUnblockReactiveRecovery(Stackshot) takeLiveStackshot].cold.1
- -[UBUnblockReactiveRecovery(Stackshot) takeLiveStackshot].cold.2
- -[UBUnblockReactiveRecovery(Stackshot) takeLiveStackshot].cold.3
- -[UBUnblockReactiveRecovery(Stackshot) takeLiveStackshot].cold.4
- GCC_except_table44
- _OBJC_CLASS_$_NSUUID
- __109-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:]_block_invoke.197
- __55-[UBUnblockService(XPCHandling) openListenerConnection]_block_invoke.cold.2
- ___109-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:]_block_invoke
- ___block_descriptor_40_e8_32s_e31_"UBProcessInfo"16?0"SATask"8l
- __block_literal_global.200
- __block_literal_global.281
- __block_literal_global.284
- _objc_msgSend$dependencyChainForNode:processInfos:
- _objc_msgSend$fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:
- _objc_msgSend$initWithPid:name:
- _objc_msgSend$processThreadInfosForDeadlock:processInfos:
- _objc_msgSend$setWithObjects:
- _objc_msgSend$taskIs3PApp:
- _objc_msgSend$unarchivedObjectOfClasses:fromData:error:

```
