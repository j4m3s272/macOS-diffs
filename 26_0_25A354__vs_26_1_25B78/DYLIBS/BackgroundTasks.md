## BackgroundTasks

> `/System/Library/Frameworks/BackgroundTasks.framework/Versions/A/BackgroundTasks`

```diff

-2109.0.96.0.0
-  __TEXT.__text: 0x9b24
-  __TEXT.__auth_stubs: 0x2b0
-  __TEXT.__objc_methlist: 0xbc0
+2109.40.19.0.0
+  __TEXT.__text: 0xa45c
+  __TEXT.__auth_stubs: 0x2d0
+  __TEXT.__objc_methlist: 0xcb8
   __TEXT.__const: 0xd0
-  __TEXT.__cstring: 0x5e7
-  __TEXT.__oslogstring: 0x7a7
+  __TEXT.__cstring: 0x650
+  __TEXT.__oslogstring: 0x768
   __TEXT.__gcc_except_tab: 0x58
-  __TEXT.__unwind_info: 0x2e0
-  __TEXT.__objc_classname: 0x1bd
-  __TEXT.__objc_methname: 0x1d34
-  __TEXT.__objc_methtype: 0x38f
-  __TEXT.__objc_stubs: 0x1440
+  __TEXT.__unwind_info: 0x318
+  __TEXT.__objc_classname: 0x1d4
+  __TEXT.__objc_methname: 0x1fba
+  __TEXT.__objc_methtype: 0x40c
+  __TEXT.__objc_stubs: 0x15c0
   __DATA_CONST.__got: 0x160
   __DATA_CONST.__const: 0x70
-  __DATA_CONST.__objc_classlist: 0x78
+  __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_nlclslist: 0x8
+  __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x720
-  __DATA_CONST.__objc_superrefs: 0x78
-  __AUTH_CONST.__auth_got: 0x168
+  __DATA_CONST.__objc_selrefs: 0x788
+  __DATA_CONST.__objc_superrefs: 0x80
+  __AUTH_CONST.__auth_got: 0x178
   __AUTH_CONST.__const: 0x1f0
-  __AUTH_CONST.__cfstring: 0x440
-  __AUTH_CONST.__objc_const: 0x13e8
-  __AUTH.__objc_data: 0x280
-  __DATA.__objc_ivar: 0xb4
+  __AUTH_CONST.__cfstring: 0x4a0
+  __AUTH_CONST.__objc_const: 0x15c0
+  __AUTH.__objc_data: 0x2d0
+  __DATA.__objc_ivar: 0xc8
   __DATA.__data: 0x188
   __DATA.__bss: 0x20
   __DATA_DIRTY.__objc_data: 0x230

   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2FB58019-7008-3847-8C70-56355BAC0A89
-  Functions: 250
-  Symbols:   709
+  UUID: E2584E7B-3609-3092-860D-36252313F9AB
+  Functions: 269
+  Symbols:   758
   CStrings:  0
 
Symbols:
+ +[_BGTaskExpirationRequest requestWithActivity:task:reason:]
+ -[BGContinuedProcessingTask _callExpirationHandlerWithReason:]
+ -[BGContinuedProcessingTask expirationHandlerWithReason]
+ -[BGContinuedProcessingTask expirationHandler]
+ -[BGContinuedProcessingTask setExpirationHandler:]
+ -[BGContinuedProcessingTask setExpirationHandler:].cold.1
+ -[BGContinuedProcessingTask setExpirationHandlerWithReason:]
+ -[BGContinuedProcessingTask setExpirationHandlerWithReason:].cold.1
+ -[BGTask _callExpirationHandlerWithReason:]
+ -[BGTask _callExpirationHandlerWithReason:].cold.1
+ -[BGTaskScheduler _unsafe_createExpirationRequestsForActivities:]
+ -[BGTaskScheduler _unsafe_taskForActivity:]
+ -[_BGContinuedProcessingTaskRequest initWithIdentifier:iconBundleIdentifier:onBehalfOf:linkToBundleIdentifier:]
+ -[_BGContinuedProcessingTaskRequest linkToBundleIdentifier]
+ -[_BGContinuedProcessingTaskRequest setLinkToBundleIdentifier:]
+ -[_BGTaskExpirationRequest .cxx_destruct]
+ -[_BGTaskExpirationRequest copyWithZone:]
+ -[_BGTaskExpirationRequest description]
+ -[_BGTaskExpirationRequest initWithActivity:task:reason:]
+ -[_BGTaskExpirationRequest reason]
+ -[_BGTaskExpirationRequest schedulerActivity]
+ -[_BGTaskExpirationRequest setReason:]
+ -[_BGTaskExpirationRequest task]
+ -[_DASActivity(BGTaskScheduler) bgTaskExpirationReason]
+ GCC_except_table50
+ GCC_except_table55
+ OBJC_IVAR_$_BGContinuedProcessingTask._expirationHandlerWithReason
+ OBJC_IVAR_$__BGContinuedProcessingTaskRequest._linkToBundleIdentifier
+ OBJC_IVAR_$__BGTaskExpirationRequest._reason
+ OBJC_IVAR_$__BGTaskExpirationRequest._schedulerActivity
+ OBJC_IVAR_$__BGTaskExpirationRequest._task
+ _OBJC_CLASS_$__BGTaskExpirationRequest
+ _OBJC_METACLASS_$__BGTaskExpirationRequest
+ __41-[BGTaskScheduler _runTask:registration:]_block_invoke.128
+ __OBJC_$_CATEGORY_INSTANCE_METHODS__DASActivity_$_BGTaskScheduler
+ __OBJC_$_CATEGORY__DASActivity_$_BGTaskScheduler
+ __OBJC_$_CLASS_METHODS__BGTaskExpirationRequest
+ __OBJC_$_INSTANCE_METHODS__BGTaskExpirationRequest
+ __OBJC_$_INSTANCE_VARIABLES__BGTaskExpirationRequest
+ __OBJC_$_PROP_LIST__BGTaskExpirationRequest
+ __OBJC_CLASS_PROTOCOLS_$__BGTaskExpirationRequest
+ __OBJC_CLASS_RO_$__BGTaskExpirationRequest
+ __OBJC_METACLASS_RO_$__BGTaskExpirationRequest
+ __block_literal_global.101
+ __block_literal_global.123
+ __block_literal_global.85
+ __block_literal_global.98
+ _objc_msgSend$_callExpirationHandlerWithReason:
+ _objc_msgSend$_unsafe_createExpirationRequestsForActivities:
+ _objc_msgSend$_unsafe_taskForActivity:
+ _objc_msgSend$bgTaskExpirationReason
+ _objc_msgSend$expirationHandlerWithReason
+ _objc_msgSend$initWithActivity:task:reason:
+ _objc_msgSend$initWithTitle:subtitle:iconBundleIdentifier:linkToBundleIdentifier:resources:
+ _objc_msgSend$lastDenialValue
+ _objc_msgSend$linkToBundleIdentifier
+ _objc_msgSend$requestWithActivity:task:reason:
+ _objc_msgSend$schedulerActivity
+ _objc_msgSend$setExpirationHandlerWithReason:
+ _objc_msgSend$setLinkToBundleIdentifier:
+ _objc_msgSend$setWithCapacity:
+ _objc_msgSend$task
+ _os_unfair_recursive_lock_lock_with_options
+ _os_unfair_recursive_lock_unlock
- -[BGTask _callExpirationHandler]
- -[BGTask _callExpirationHandler].cold.1
- -[BGTask _lock]
- -[BGTask _setLock:]
- -[BGTaskScheduler _callExpirationHandlersForActivities:shouldQueue:].cold.1
- GCC_except_table45
- GCC_except_table52
- __41-[BGTaskScheduler _runTask:registration:]_block_invoke.91
- __block_literal_global.47
- __block_literal_global.60
- __block_literal_global.63
- __block_literal_global.86
- _objc_msgSend$_callExpirationHandler
- _objc_msgSend$initWithTitle:subtitle:iconBundleIdentifier:resources:
- _objc_msgSend$removeObject:

```
