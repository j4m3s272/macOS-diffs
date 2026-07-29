## UnblockService

> `/System/Library/PrivateFrameworks/UnblockService.framework/Versions/A/UnblockService`

```diff

-13.0.0.0.0
-  __TEXT.__text: 0xd5e4
-  __TEXT.__auth_stubs: 0x540
-  __TEXT.__objc_methlist: 0x3c8
+14.0.0.0.0
+  __TEXT.__text: 0xf2ac
+  __TEXT.__auth_stubs: 0x4c0
+  __TEXT.__objc_methlist: 0x404
   __TEXT.__const: 0xd0
-  __TEXT.__gcc_except_tab: 0x1ec
-  __TEXT.__cstring: 0x4b1
-  __TEXT.__oslogstring: 0x1976
-  __TEXT.__unwind_info: 0x200
-  __TEXT.__objc_classname: 0xbd
-  __TEXT.__objc_methname: 0x159b
-  __TEXT.__objc_methtype: 0x2aa
-  __TEXT.__objc_stubs: 0x1720
-  __DATA_CONST.__got: 0x138
+  __TEXT.__gcc_except_tab: 0x190
+  __TEXT.__cstring: 0x4b2
+  __TEXT.__oslogstring: 0x1e7d
+  __TEXT.__unwind_info: 0x210
+  __TEXT.__objc_classname: 0xc7
+  __TEXT.__objc_methname: 0x16b3
+  __TEXT.__objc_methtype: 0x30a
+  __TEXT.__objc_stubs: 0x17e0
+  __DATA_CONST.__got: 0x130
   __DATA_CONST.__const: 0x40
   __DATA_CONST.__objc_classlist: 0x30
+  __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x628
+  __DATA_CONST.__objc_selrefs: 0x660
   __DATA_CONST.__objc_superrefs: 0x30
-  __DATA_CONST.__objc_arraydata: 0x48
-  __AUTH_CONST.__auth_got: 0x2b0
-  __AUTH_CONST.__const: 0x270
+  __DATA_CONST.__objc_arraydata: 0x60
+  __AUTH_CONST.__auth_got: 0x270
+  __AUTH_CONST.__const: 0x240
   __AUTH_CONST.__cfstring: 0x380
-  __AUTH_CONST.__objc_const: 0x908
+  __AUTH_CONST.__objc_const: 0x940
   __AUTH_CONST.__objc_intobj: 0x48
-  __AUTH_CONST.__objc_arrayobj: 0x30
+  __AUTH_CONST.__objc_arrayobj: 0x48
   __DATA.__objc_ivar: 0x80
+  __DATA.__data: 0x60
   __DATA.__common: 0x4
   __DATA.__bss: 0x8
   __DATA_DIRTY.__objc_data: 0x1e0

   - /System/Library/PrivateFrameworks/UnblockClient.framework/Versions/A/UnblockClient
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CA0460A6-94C0-3D40-9FAA-2EDBF83AE7F5
-  Functions: 170
-  Symbols:   596
+  UUID: 971EDB58-5D3D-3CFC-98BF-61A3885C79BB
+  Functions: 187
+  Symbols:   617
   CStrings:  0
 
Symbols:
+ -[UBDeadlockInfo copyWithZone:]
+ -[UBThreadExhaustionInfo copyWithZone:]
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:]
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:].cold.1
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:].cold.2
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:].cold.3
+ -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:].cold.4
+ -[UBUnblockReactiveRecovery reasonToAvoidKillingTask:options:]
+ -[UBUnblockReactiveRecovery reasonToAvoidKillingTask:options:].cold.1
+ -[UBUnblockReactiveRecovery reasonToAvoidKillingTask:options:].cold.2
+ -[UBUnblockReactiveRecovery selectTaskInThreadDependencyChainWithServiceContext:]
+ -[UBUnblockReactiveRecovery selectTaskInThreadDependencyChainWithServiceContext:].cold.1
+ -[UBUnblockReactiveRecovery selectTaskInThreadDependencyChainWithServiceContext:].cold.2
+ -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:ignoreMinTimeBlocked:]
+ -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:ignoreMinTimeBlocked:].cold.1
+ -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:ignoreMinTimeBlocked:].cold.2
+ -[UBUnblockReactiveRecovery(Deadlock) selectNodeInDeadlocksBlockingTask:preferredMinimumDuration:serviceContext:processLevelDependencies:]
+ -[UBUnblockReactiveRecovery(Deadlock) selectNodeInDeadlocksBlockingTask:preferredMinimumDuration:serviceContext:processLevelDependencies:].cold.1
+ -[UBUnblockReactiveRecovery(ThreadExhaustion) selectThreadExhaustionBlockingTask:serviceContext:processLevelDependencies:]
+ -[UBUnblockReactiveRecovery(ThreadExhaustion) selectThreadExhaustionBlockingTask:serviceContext:processLevelDependencies:].cold.1
+ -[UBUnblockReactiveRecovery(ThreadExhaustion) selectThreadExhaustionInAllThreadExhaustionsWithServiceContext:]
+ -[UBUnblockService(XPCHandling) handleIncomingMessage:].cold.4
+ -[UBUnblockService(XPCHandling) handleReactiveRecoveryRequest:].cold.5
+ -[UBUnblockService(XPCHandling) openListenerConnection].cold.4
+ GCC_except_table48
+ GCC_except_table76
+ _FindLastDependency
+ _IsSecondTaskHigherJetsamPriority
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _UBRecoveryStatusCopyDescription
+ __106-[UBUnblockReactiveRecovery(ThreadExhaustion) threadExhaustionsAboveLimit:threadIDToThreadExhaustionDict:]_block_invoke.156
+ __164-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:]_block_invoke.209
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_CLASS_PROTOCOLS_$_UBDeadlockInfo
+ __OBJC_CLASS_PROTOCOLS_$_UBThreadExhaustionInfo
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_PROTOCOL_$_NSCopying
+ ___164-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:]_block_invoke
+ __block_literal_global.212
+ __block_literal_global.295
+ __block_literal_global.298
+ _objc_msgSend$allKeys
+ _objc_msgSend$fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:suspendedTaskSelected:threadExhaustions:processLevelDependencies:options:
+ _objc_msgSend$lt:
+ _objc_msgSend$reasonToAvoidKillingTask:options:
+ _objc_msgSend$selectNodeInDeadlocksBlockingTask:preferredMinimumDuration:serviceContext:processLevelDependencies:
+ _objc_msgSend$selectTaskInThreadDependencyChainWithServiceContext:
+ _objc_msgSend$selectTaskInvolvedInAnyIssueWithServiceContext:ignoreMinTimeBlocked:
+ _objc_msgSend$selectThreadExhaustionBlockingTask:serviceContext:processLevelDependencies:
+ _objc_msgSend$selectThreadExhaustionInAllThreadExhaustionsWithServiceContext:
+ _objc_msgSend$startTimestamp
+ _objc_msgSend$suppressTelemetry
+ _proc_pidinfo
- -[UBUnblockReactiveRecovery avoidKillingTask:options:].cold.1
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.1
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.2
- -[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:].cold.3
- -[UBUnblockReactiveRecovery selectTaskInDefinitiveIssuesWithServiceContext:]
- -[UBUnblockReactiveRecovery selectTaskInDefinitiveIssuesWithServiceContext:].cold.1
- -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:]
- -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:].cold.1
- -[UBUnblockReactiveRecovery selectTaskInvolvedInAnyIssueWithServiceContext:].cold.2
- -[UBUnblockReactiveRecovery taskIs3PApp:options:].cold.2
- -[UBUnblockReactiveRecovery(Deadlock) selectNodeInDeadlocksBlockingTask:preferredMinimumDuration:serviceContext:]
- -[UBUnblockReactiveRecovery(ThreadExhaustion) selectThreadExhaustionBlockingTask:serviceContext:]
- GCC_except_table45
- GCC_except_table73
- GCC_except_table74
- __106-[UBUnblockReactiveRecovery(ThreadExhaustion) threadExhaustionsAboveLimit:threadIDToThreadExhaustionDict:]_block_invoke.150
- __117-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]_block_invoke.199
- ___117-[UBUnblockReactiveRecovery fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:]_block_invoke
- ___49-[UBUnblockReactiveRecovery taskIs3PApp:options:]_block_invoke
- ___block_descriptor_52_e8_32s40w_e5_v8?0l
- ___copy_helper_block_e8_32s40w
- ___destroy_helper_block_e8_32s40w
- __block_literal_global.202
- __block_literal_global.283
- __block_literal_global.286
- __dispatch_source_type_proc
- _dispatch_activate
- _dispatch_get_global_queue
- _dispatch_source_cancel
- _dispatch_source_create
- _dispatch_source_set_event_handler
- _objc_copyWeak
- _objc_destroyWeak
- _objc_initWeak
- _objc_loadWeakRetained
- _objc_msgSend$fillInRecoveryInfo:deadlockNodeSelected:exhaustedTaskSelected:threadExhaustions:options:
- _objc_msgSend$selectNodeInDeadlocksBlockingTask:preferredMinimumDuration:serviceContext:
- _objc_msgSend$selectTaskInDefinitiveIssuesWithServiceContext:
- _objc_msgSend$selectTaskInvolvedInAnyIssueWithServiceContext:
- _objc_msgSend$selectThreadExhaustionBlockingTask:serviceContext:
- _objc_retainAutoreleaseReturnValue

```
