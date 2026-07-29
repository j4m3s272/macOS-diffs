## DADaemonSupport

> `/System/Library/PrivateFrameworks/DataAccess.framework/Frameworks/DADaemonSupport.framework/Versions/A/DADaemonSupport`

```diff

-2691.2.2.0.0
-  __TEXT.__text: 0x3a6cc
-  __TEXT.__auth_stubs: 0xaa0
-  __TEXT.__objc_methlist: 0x2588
-  __TEXT.__const: 0x122
-  __TEXT.__gcc_except_tab: 0x7a8
-  __TEXT.__oslogstring: 0x5fc1
-  __TEXT.__cstring: 0x11eb
-  __TEXT.__unwind_info: 0xb08
-  __TEXT.__eh_frame: 0x50
-  __TEXT.__objc_classname: 0x6ff
-  __TEXT.__objc_methname: 0x7c25
-  __TEXT.__objc_methtype: 0x1383
-  __TEXT.__objc_stubs: 0x67e0
-  __DATA_CONST.__got: 0xb38
-  __DATA_CONST.__const: 0x130
+2691.4.6.0.0
+  __TEXT.__text: 0x3bc14
+  __TEXT.__auth_stubs: 0xa80
+  __TEXT.__objc_methlist: 0x25d8
+  __TEXT.__const: 0x142
+  __TEXT.__gcc_except_tab: 0x768
+  __TEXT.__oslogstring: 0x610e
+  __TEXT.__cstring: 0x123b
+  __TEXT.__unwind_info: 0xc88
+  __TEXT.__objc_classname: 0x704
+  __TEXT.__objc_methname: 0x7e83
+  __TEXT.__objc_methtype: 0x13a1
+  __TEXT.__objc_stubs: 0x6ac0
+  __DATA_CONST.__got: 0xb48
+  __DATA_CONST.__const: 0x150
   __DATA_CONST.__objc_classlist: 0xf8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1f08
+  __DATA_CONST.__objc_selrefs: 0x1fb0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xc8
   __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x560
-  __AUTH_CONST.__const: 0x9f0
-  __AUTH_CONST.__cfstring: 0xd60
-  __AUTH_CONST.__objc_const: 0x6560
+  __AUTH_CONST.__auth_got: 0x550
+  __AUTH_CONST.__const: 0xa60
+  __AUTH_CONST.__cfstring: 0xd80
+  __AUTH_CONST.__objc_const: 0x65b0
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x2b4
+  __DATA.__objc_ivar: 0x2bc
   __DATA.__data: 0x960
   __DATA.__bss: 0x5c
   __DATA_DIRTY.__objc_data: 0x3c0
-  __DATA_DIRTY.__bss: 0x80
+  __DATA_DIRTY.__bss: 0x7c
   __DATA_DIRTY.__common: 0x14
   - /AppleInternal/Library/Frameworks/CalDAVServerSimulator.framework/Versions/A/CalDAVServerSimulator
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /System/Library/PrivateFrameworks/AppSupport.framework/Versions/A/AppSupport
   - /System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount
   - /System/Library/PrivateFrameworks/ApplePushService.framework/Versions/A/ApplePushService
+  - /System/Library/PrivateFrameworks/BackgroundSystemTasks.framework/Versions/A/BackgroundSystemTasks
   - /System/Library/PrivateFrameworks/CalDAV.framework/Versions/A/CalDAV
   - /System/Library/PrivateFrameworks/CalendarDatabase.framework/Versions/A/CalendarDatabase
   - /System/Library/PrivateFrameworks/CalendarFoundation.framework/Versions/A/CalendarFoundation

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  UUID: CD4384C2-B13C-3D93-B07A-E4E11E48D697
-  Functions: 935
-  Symbols:   3025
+  UUID: 35426D29-8602-3958-AA3D-022FF8176C8D
+  Functions: 948
+  Symbols:   3067
   CStrings:  0
 
Symbols:
+ -[DARefreshManager _cancelPushRefresh]
+ -[DARefreshManager _nextPushRegistrationRefreshDeadline]
+ -[DARefreshManager _reschedulePushRefresh]
+ -[DARefreshManager _schedulePushRefreshWithDeadline:]
+ -[DARefreshManager handlePushRefreshTask:]
+ -[DARefreshManager wrapperPushRegistrationFinished:]
+ -[DARefreshWrapper pushRefreshInterval]
+ -[DARefreshWrapper setWrapperDelegate:]
+ -[DARefreshWrapper wrapperDelegate]
+ GCC_except_table26
+ GCC_except_table50
+ GCC_except_table51
+ GCC_except_table54
+ OBJC_IVAR_$_DARefreshManager._pushRefreshSchedulingStateLock
+ OBJC_IVAR_$_DARefreshManager._scheduledPushRefreshTime
+ OBJC_IVAR_$_DARefreshWrapper._wrapperDelegate
+ _BGSystemTaskSchedulerErrorDomain
+ _OBJC_CLASS_$_BGNonRepeatingSystemTaskRequest
+ _OBJC_CLASS_$_BGSystemTaskScheduler
+ _OUTLINED_FUNCTION_2
+ __51-[DARefreshWrapper startFetchActivityWithInterval:]_block_invoke.23
+ __56-[DARefreshManager startDailyRefreshActivityForWrapper:]_block_invoke.70
+ ___33+[DARefreshManager sharedManager]_block_invoke_2
+ ___42-[DARefreshManager handlePushRefreshTask:]_block_invoke
+ ___43-[DARefreshManager pushPreferenceDidChange]_block_invoke
+ ___52-[DARefreshManager wrapperPushRegistrationFinished:]_block_invoke
+ ___block_descriptor_32_e34_v16?0"BGNonRepeatingSystemTask"8l
+ ___block_descriptor_41_e8_32s_e5_v8?0l
+ __block_literal_global.5
+ __block_literal_global.58
+ _objc_msgSend$_cancelPushRefresh
+ _objc_msgSend$_nextPushRegistrationRefreshDeadline
+ _objc_msgSend$_reschedulePushRefresh
+ _objc_msgSend$_schedulePushRefreshWithDeadline:
+ _objc_msgSend$cancelTaskRequestWithIdentifier:error:
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
+ _objc_msgSend$handlePushRefreshTask:
+ _objc_msgSend$initWithIdentifier:
+ _objc_msgSend$isBeforeDate:
+ _objc_msgSend$isEqual:
+ _objc_msgSend$pushRefreshInterval
+ _objc_msgSend$registerForTaskWithIdentifier:usingQueue:launchHandler:
+ _objc_msgSend$scheduleAfter
+ _objc_msgSend$setPriority:
+ _objc_msgSend$setRequiresNetworkConnectivity:
+ _objc_msgSend$setScheduleAfter:
+ _objc_msgSend$setTaskCompleted
+ _objc_msgSend$setTrySchedulingBefore:
+ _objc_msgSend$setWrapperDelegate:
+ _objc_msgSend$sharedScheduler
+ _objc_msgSend$submitTaskRequest:error:
+ _objc_msgSend$trySchedulingBefore
+ _objc_msgSend$wrapperPushRegistrationFinished:
- -[DARefreshManager setTokenRegistrationTimer:]
- -[DARefreshManager tokenRegistrationTimer]
- GCC_except_table24
- GCC_except_table40
- GCC_except_table41
- GCC_except_table44
- OBJC_IVAR_$_DARefreshManager._tokenRegistrationTimer
- _OBJC_CLASS_$_NSThread
- __51-[DARefreshWrapper startFetchActivityWithInterval:]_block_invoke.21
- __56-[DARefreshManager startDailyRefreshActivityForWrapper:]_block_invoke.61
- ___63-[DARefreshWrapper tokenRegistrationRequest:finishedWithError:]_block_invoke
- ___87-[DATokenRegistrationRequest URLSession:dataTask:didReceiveResponse:completionHandler:]_block_invoke
- _arc4random
- _objc_msgSend$isMainThread
- _objc_retainAutoreleaseReturnValue

```
