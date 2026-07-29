## BackgroundSystemTasks

> `/System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks`

```diff

-2109.81.1.0.0
-  __TEXT.__text: 0x153a4
-  __TEXT.__auth_stubs: 0x470
-  __TEXT.__objc_methlist: 0x1274
-  __TEXT.__const: 0x118
-  __TEXT.__cstring: 0x99d
-  __TEXT.__oslogstring: 0x1fcf
-  __TEXT.__gcc_except_tab: 0x71c
-  __TEXT.__unwind_info: 0x508
+2109.101.1.0.0
+  __TEXT.__text: 0x15988
+  __TEXT.__auth_stubs: 0x4d0
+  __TEXT.__objc_methlist: 0x12d4
+  __TEXT.__const: 0x138
+  __TEXT.__cstring: 0x9fc
+  __TEXT.__oslogstring: 0x206f
+  __TEXT.__gcc_except_tab: 0x6bc
+  __TEXT.__unwind_info: 0x5d0
   __TEXT.__objc_classname: 0x266
-  __TEXT.__objc_methname: 0x3db8
-  __TEXT.__objc_methtype: 0x52d
-  __TEXT.__objc_stubs: 0x2540
+  __TEXT.__objc_methname: 0x3f46
+  __TEXT.__objc_methtype: 0x53d
+  __TEXT.__objc_stubs: 0x2620
   __DATA_CONST.__got: 0x150
   __DATA_CONST.__const: 0x110
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xc40
+  __DATA_CONST.__objc_selrefs: 0xc90
   __DATA_CONST.__objc_superrefs: 0x70
-  __AUTH_CONST.__auth_got: 0x248
+  __AUTH_CONST.__auth_got: 0x278
   __AUTH_CONST.__const: 0x590
-  __AUTH_CONST.__cfstring: 0xca0
-  __AUTH_CONST.__objc_const: 0x2860
+  __AUTH_CONST.__cfstring: 0xd60
+  __AUTH_CONST.__objc_const: 0x28c0
   __AUTH_CONST.__objc_intobj: 0xa8
-  __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x1ec
+  __AUTH.__objc_data: 0x1b8
+  __DATA.__objc_ivar: 0x1f4
   __DATA.__data: 0x1e0
   __DATA.__bss: 0x10
-  __DATA_DIRTY.__objc_data: 0x3c0
+  __DATA_DIRTY.__objc_data: 0x438
   __DATA_DIRTY.__bss: 0x50
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/DuetActivityScheduler.framework/Versions/A/DuetActivityScheduler
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1CCE23F7-725B-3CE6-B72E-9FF1CFDC16EB
-  Functions: 549
-  Symbols:   1343
+  UUID: 0B77686F-0AC4-3785-9714-46D7BFCDB05D
+  Functions: 563
+  Symbols:   1382
   CStrings:  0
 
Symbols:
+ -[BGSystemTask queue_reportThroughputForPerformanceMetric:error:].cold.2
+ -[BGSystemTaskRequest description]
+ -[BGSystemTaskRequest requiresUserInactivityIsSetByUser]
+ -[BGSystemTaskRequest setRequiresUserInactivityIsSetByUser:]
+ -[BGSystemTaskScheduler exemptTask:]
+ -[BGSystemTaskScheduler getSubmittedSystemTaskRequests:error:]
+ -[BGSystemTaskScheduler isInternalVariant]
+ -[BGSystemTaskScheduler setIsInternalVariant:]
+ -[BGSystemTaskScheduler suspensionThresholdForTask:]
+ GCC_except_table103
+ GCC_except_table107
+ GCC_except_table111
+ GCC_except_table165
+ GCC_except_table169
+ GCC_except_table170
+ GCC_except_table70
+ GCC_except_table77
+ GCC_except_table86
+ GCC_except_table89
+ GCC_except_table93
+ OBJC_IVAR_$_BGSystemTaskRequest._requiresUserInactivityIsSetByUser
+ OBJC_IVAR_$_BGSystemTaskScheduler._isInternalVariant
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ __48-[BGSystemTaskScheduler resumeScheduling:error:]_block_invoke.98
+ __48-[BGSystemTaskScheduler resumeScheduling:error:]_block_invoke.98.cold.1
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.104
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.104.cold.1
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.109
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.109.cold.1
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.114
+ __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.115
+ __49-[BGSystemTaskScheduler submitTaskRequest:error:]_block_invoke.94
+ __49-[BGSystemTaskScheduler submitTaskRequest:error:]_block_invoke.94.cold.1
+ __49-[BGSystemTaskScheduler updateTaskRequest:error:]_block_invoke.96
+ __49-[BGSystemTaskScheduler updateTaskRequest:error:]_block_invoke.96.cold.1
+ __50-[BGSystemTaskScheduler installEventStreamHandler]_block_invoke.86
+ __54-[BGSystemTaskScheduler deregisterTaskWithIdentifier:]_block_invoke.133
+ __58-[BGSystemTaskScheduler systemTask:consumedResults:error:]_block_invoke.156
+ __63-[BGSystemTaskScheduler cancelTaskRequestWithIdentifier:error:]_block_invoke.97
+ __63-[BGSystemTaskScheduler expireTaskWithRegistration:withReason:]_block_invoke.cold.3
+ __68-[BGSystemTaskScheduler systemTask:resetResultsForIdentifier:error:]_block_invoke.157
+ ___62-[BGSystemTaskScheduler getSubmittedSystemTaskRequests:error:]_block_invoke
+ ___block_descriptor_48_e8_32r40r_e45_v24?0"NSObject<OS_xpc_object>"8"NSError"16l
+ ___block_descriptor_66_e8_32s40s48s_e5_v8?0l
+ __das_xpc_object_string_interned
+ _arc4random_uniform
+ _objc_msgSend$das_dedup
+ _objc_msgSend$descriptionInStringsFileFormat
+ _objc_msgSend$exemptTask:
+ _objc_msgSend$getSubmittedSystemTaskRequestsWithCompletionHandler:
+ _objc_msgSend$requiresUserInactivityIsSetByUser
+ _objc_msgSend$setRequiresUserInactivityIsSetByUser:
+ _objc_msgSend$suspensionExemptionsForActivity:
+ _objc_msgSend$suspensionThresholdForTask:
+ _objc_opt_new
+ _os_variant_has_internal_content
+ _qos_class_self
+ _xpc_array_get_count
+ _xpc_array_get_value
- GCC_except_table104
- GCC_except_table108
- GCC_except_table160
- GCC_except_table161
- GCC_except_table162
- GCC_except_table71
- GCC_except_table78
- GCC_except_table85
- GCC_except_table88
- GCC_except_table92
- __48-[BGSystemTaskScheduler resumeScheduling:error:]_block_invoke.97
- __48-[BGSystemTaskScheduler resumeScheduling:error:]_block_invoke.97.cold.1
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.103
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.103.cold.1
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.107
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.107.cold.1
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.110
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.117
- __49-[BGSystemTaskScheduler runTaskWithRegistration:]_block_invoke.118
- __49-[BGSystemTaskScheduler submitTaskRequest:error:]_block_invoke.93
- __49-[BGSystemTaskScheduler submitTaskRequest:error:]_block_invoke.93.cold.1
- __49-[BGSystemTaskScheduler updateTaskRequest:error:]_block_invoke.95
- __49-[BGSystemTaskScheduler updateTaskRequest:error:]_block_invoke.95.cold.1
- __50-[BGSystemTaskScheduler installEventStreamHandler]_block_invoke.85
- __54-[BGSystemTaskScheduler deregisterTaskWithIdentifier:]_block_invoke.136
- __58-[BGSystemTaskScheduler systemTask:consumedResults:error:]_block_invoke.154
- __63-[BGSystemTaskScheduler cancelTaskRequestWithIdentifier:error:]_block_invoke.96
- __68-[BGSystemTaskScheduler systemTask:resetResultsForIdentifier:error:]_block_invoke.155
- ___block_descriptor_40_e8_32s_e8_I12?0B8l
- ___block_descriptor_65_e8_32s40s48s_e5_v8?0l
- _objc_msgSend$suspensionDelayMitigationsForActivity:
- _objc_retainAutoreleaseReturnValue

```
