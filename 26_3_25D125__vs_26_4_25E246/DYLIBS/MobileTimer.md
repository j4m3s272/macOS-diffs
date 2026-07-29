## MobileTimer

> `/System/Library/PrivateFrameworks/MobileTimer.framework/Versions/A/MobileTimer`

```diff

-2303.3.1.0.0
-  __TEXT.__text: 0xd7a70
-  __TEXT.__auth_stubs: 0x1610
-  __TEXT.__objc_methlist: 0x9f0c
+2303.4.20.0.0
+  __TEXT.__text: 0xd829c
+  __TEXT.__auth_stubs: 0x1600
+  __TEXT.__objc_methlist: 0x9fbc
   __TEXT.__const: 0x14a0
-  __TEXT.__oslogstring: 0xa813
-  __TEXT.__cstring: 0x7b66
-  __TEXT.__gcc_except_tab: 0xcb8
+  __TEXT.__oslogstring: 0xa823
+  __TEXT.__cstring: 0x7342
+  __TEXT.__gcc_except_tab: 0xce8
   __TEXT.__dlopen_cstrs: 0x219
   __TEXT.__ustring: 0x1a
   __TEXT.__swift5_typeref: 0x94a

   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift_as_entry: 0xd4
   __TEXT.__swift_as_ret: 0xd4
-  __TEXT.__unwind_info: 0x3620
-  __TEXT.__eh_frame: 0x2590
-  __TEXT.__objc_classname: 0x1111
-  __TEXT.__objc_methname: 0x12087
-  __TEXT.__objc_methtype: 0x2f92
-  __TEXT.__objc_stubs: 0xd480
-  __DATA_CONST.__got: 0x980
-  __DATA_CONST.__const: 0x16f8
+  __TEXT.__unwind_info: 0x3a48
+  __TEXT.__eh_frame: 0x25c8
+  __TEXT.__objc_classname: 0x1384
+  __TEXT.__objc_methname: 0x1290c
+  __TEXT.__objc_methtype: 0x30cd
+  __TEXT.__objc_stubs: 0xdca0
+  __DATA_CONST.__got: 0x960
+  __DATA_CONST.__const: 0x1728
   __DATA_CONST.__objc_classlist: 0x518
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x240
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4a78
+  __DATA_CONST.__objc_selrefs: 0x4ae8
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0x318
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0xb18
+  __AUTH_CONST.__auth_got: 0xb10
   __AUTH_CONST.__auth_ptr: 0x2a8
-  __AUTH_CONST.__const: 0x5920
-  __AUTH_CONST.__cfstring: 0x5c40
-  __AUTH_CONST.__objc_const: 0x1b7c0
+  __AUTH_CONST.__const: 0x5910
+  __AUTH_CONST.__cfstring: 0x5d20
+  __AUTH_CONST.__objc_const: 0x1b870
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH.__objc_data: 0x1c10
   __AUTH.__data: 0x190
-  __DATA.__objc_ivar: 0x6b8
+  __DATA.__objc_ivar: 0x6c4
   __DATA.__data: 0x1d00
   __DATA.__common: 0x50
   __DATA.__bss: 0x11d0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: A7496034-4698-32F5-9B54-33F60FB682A5
-  Functions: 5182
-  Symbols:   9719
+  UUID: 259CC043-861D-32DA-AA32-8D53E6ADF088
+  Functions: 5197
+  Symbols:   9853
   CStrings:  0
 
Symbols:
+ +[MTAlarm defaultCoordinationPolicy:]
+ +[MTUserNotificationCenter _canOptOutOfAlertCoordination]
+ +[MTUserNotificationCenter _categoryForWakeUpAlarm:]
+ -[MTAlarm coordinationPolicy]
+ -[MTAlarm setCoordinationPolicy:]
+ -[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:]
+ -[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]
+ -[MTAlarmManager dismissAlarm:dismissAction:]
+ -[MTAlarmManager donatesAppIntents]
+ -[MTAlarmManager initWithAppIntentDonations:]
+ -[MTAlarmManager initWithMetrics:donatesAppIntents:]
+ -[MTAlarmManager snoozeAlarm:snoozeAction:]
+ -[MTStopwatchServer registerStoreObserver:]
+ -[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:]
+ -[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]
+ -[MTTimerManager donatesAppIntents]
+ -[MTTimerManager initWithAppIntentDonations:]
+ -[MTTimerManager initWithMetrics:donatesAppIntents:]
+ -[MTTimerManager timerSyncWithIdentifier:]
+ GCC_except_table40
+ GCC_except_table67
+ GCC_except_table87
+ GCC_except_table88
+ OBJC_IVAR_$_MTAlarm._coordinationPolicy
+ OBJC_IVAR_$_MTAlarmManager._donatesAppIntents
+ OBJC_IVAR_$_MTTimerManager._donatesAppIntents
+ _MTAlarmCoordinationPolicyKey
+ _MTAlarmCoordinationPolicyString
+ _MTWakeUpAlarmNoSnoozeUncoordinatedCategory
+ _MTWakeUpAlarmUncoordinatedCategory
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ __60-[MTAlarmManager(Analytics) didShowCoversheetForIdentifier:]_block_invoke.330
+ __60-[MTAlarmManager(Analytics) didShowCoversheetForIdentifier:]_block_invoke.330.cold.1
+ __97-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke.51
+ __97-[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke.62
+ ___42-[MTTimerManager timerSyncWithIdentifier:]_block_invoke
+ ___43-[MTAlarmManager snoozeAlarm:snoozeAction:]_block_invoke
+ ___43-[MTAlarmManager snoozeAlarm:snoozeAction:]_block_invoke_2
+ ___45-[MTAlarmManager dismissAlarm:dismissAction:]_block_invoke
+ ___45-[MTAlarmManager dismissAlarm:dismissAction:]_block_invoke_2
+ ___52-[MTAlarmManager initWithMetrics:donatesAppIntents:]_block_invoke
+ ___52-[MTAlarmManager initWithMetrics:donatesAppIntents:]_block_invoke_2
+ ___52-[MTTimerManager initWithMetrics:donatesAppIntents:]_block_invoke
+ ___52-[MTTimerManager initWithMetrics:donatesAppIntents:]_block_invoke_2
+ ___97-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke
+ ___97-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke_2
+ ___97-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke_3
+ ___97-[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke
+ ___97-[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke_2
+ ___97-[MTTimerManager _initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:]_block_invoke_3
+ ___block_descriptor_40_e8_32s_e27_"NAFuture"16?0"MTAlarm"8l
+ ___block_descriptor_48_e8_32s_e27_"NAFuture"16?0"MTAlarm"8l
+ __block_literal_global.115
+ __block_literal_global.119
+ __block_literal_global.121
+ __block_literal_global.36
+ __block_literal_global.51
+ __block_literal_global.57
+ __block_literal_global.79
+ _kMTAlarmCoordinationPolicyEncodingKey
+ _keypath_get_selector_coordinationPolicy
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$URLForResource:withExtension:
+ _objc_msgSend$_canOptOutOfAlertCoordination
+ _objc_msgSend$_categoryForWakeUpAlarm:
+ _objc_msgSend$_initWithConnectionProvidingBlock:metrics:donatesAppIntents:
+ _objc_msgSend$_initWithConnectionProvidingBlock:metrics:donatesAppIntents:notificationCenter:
+ _objc_msgSend$archivedDataWithRootObject:
+ _objc_msgSend$attributes
+ _objc_msgSend$bundleID
+ _objc_msgSend$configuration
+ _objc_msgSend$containerURLForSecurityApplicationGroupIdentifier:
+ _objc_msgSend$coordinationPolicy
+ _objc_msgSend$day
+ _objc_msgSend$defaultCoordinationPolicy:
+ _objc_msgSend$deleteObject:
+ _objc_msgSend$didFinishLoadingStore
+ _objc_msgSend$dismissAlarm:dismissAction:
+ _objc_msgSend$executeRequest:error:
+ _objc_msgSend$initFileURLWithPath:
+ _objc_msgSend$initWithContainerIdentifier:
+ _objc_msgSend$initWithContentsOfURL:
+ _objc_msgSend$initWithContext:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithEntity:insertIntoManagedObjectContext:
+ _objc_msgSend$initWithEntityName:
+ _objc_msgSend$initWithFetchRequest:
+ _objc_msgSend$initWithMetrics:donatesAppIntents:
+ _objc_msgSend$initWithName:managedObjectModel:
+ _objc_msgSend$initWithType:subpredicates:
+ _objc_msgSend$initWithURL:
+ _objc_msgSend$initializeCloudKitSchemaWithOptions:error:
+ _objc_msgSend$isFavorite
+ _objc_msgSend$latest
+ _objc_msgSend$loadPersistentStoresWithCompletionHandler:
+ _objc_msgSend$month
+ _objc_msgSend$newBackgroundContext
+ _objc_msgSend$objectEnumerator
+ _objc_msgSend$save:
+ _objc_msgSend$setApsConnectionMachServiceName:
+ _objc_msgSend$setAttributes:
+ _objc_msgSend$setAutomaticallyMergesChangesFromParent:
+ _objc_msgSend$setBundleID:
+ _objc_msgSend$setCloudKitContainerOptions:
+ _objc_msgSend$setConfiguration:
+ _objc_msgSend$setCoordinationPolicy:
+ _objc_msgSend$setData:
+ _objc_msgSend$setDay:
+ _objc_msgSend$setIsFavorite:
+ _objc_msgSend$setLatest:
+ _objc_msgSend$setMediaItemIdentifier:
+ _objc_msgSend$setMtid:
+ _objc_msgSend$setPersistentStoreDescriptions:
+ _objc_msgSend$setPredicate:
+ _objc_msgSend$setResourceValue:forKey:error:
+ _objc_msgSend$setSoundType:
+ _objc_msgSend$setStatus:
+ _objc_msgSend$setTimer:
+ _objc_msgSend$setValidRecent:
+ _objc_msgSend$setVolumeLevel:
+ _objc_msgSend$signatureWithDomain:type:subType:detectedProcess:triggerThresholdValues:
+ _objc_msgSend$snapshotWithSignature:duration:event:payload:reply:
+ _objc_msgSend$snoozeAlarm:snoozeAction:
+ _objc_msgSend$status
+ _objc_msgSend$validRecent
+ _objc_msgSend$viewContext
+ _objc_msgSend$weakToStrongObjectsMapTable
+ _objc_msgSend$year
+ _swift_release_n
+ block_copy_helper.572
+ block_copy_helper.583
+ block_copy_helper.595
+ block_copy_helper.607
+ block_copy_helper.619
+ block_copy_helper.631
+ block_copy_helper.643
+ block_copy_helper.655
+ block_copy_helper.667
+ block_copy_helper.679
+ block_copy_helper.691
+ block_copy_helper.703
+ block_copy_helper.715
+ block_copy_helper.727
+ block_copy_helper.739
+ block_copy_helper.751
+ block_copy_helper.763
+ block_copy_helper.775
+ block_copy_helper.787
+ block_copy_helper.799
+ block_copy_helper.816
+ block_descriptor.574
+ block_descriptor.585
+ block_descriptor.597
+ block_descriptor.609
+ block_descriptor.621
+ block_descriptor.633
+ block_descriptor.645
+ block_descriptor.657
+ block_descriptor.669
+ block_descriptor.681
+ block_descriptor.693
+ block_descriptor.705
+ block_descriptor.717
+ block_descriptor.729
+ block_descriptor.741
+ block_descriptor.753
+ block_descriptor.765
+ block_descriptor.777
+ block_descriptor.789
+ block_descriptor.801
+ block_descriptor.818
+ block_destroy_helper.573
+ block_destroy_helper.584
+ block_destroy_helper.596
+ block_destroy_helper.608
+ block_destroy_helper.620
+ block_destroy_helper.632
+ block_destroy_helper.644
+ block_destroy_helper.656
+ block_destroy_helper.668
+ block_destroy_helper.680
+ block_destroy_helper.692
+ block_destroy_helper.704
+ block_destroy_helper.716
+ block_destroy_helper.728
+ block_destroy_helper.740
+ block_destroy_helper.752
+ block_destroy_helper.764
+ block_destroy_helper.776
+ block_destroy_helper.788
+ block_destroy_helper.800
+ block_destroy_helper.817
- -[MTAlarmManager _initWithConnectionProvidingBlock:metrics:]
- -[MTAlarmManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]
- -[MTTimerManager _initWithConnectionProvidingBlock:metrics:]
- -[MTTimerManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]
- GCC_except_table15
- GCC_except_table36
- GCC_except_table80
- __60-[MTAlarmManager(Analytics) didShowCoversheetForIdentifier:]_block_invoke.319
- __60-[MTAlarmManager(Analytics) didShowCoversheetForIdentifier:]_block_invoke.319.cold.1
- __79-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke.51
- __79-[MTTimerManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke.62
- ___34-[MTAlarmManager initWithMetrics:]_block_invoke
- ___34-[MTAlarmManager initWithMetrics:]_block_invoke_2
- ___34-[MTTimerManager initWithMetrics:]_block_invoke
- ___34-[MTTimerManager initWithMetrics:]_block_invoke_2
- ___57-[MTAlarmManager snoozeAlarmWithIdentifier:snoozeAction:]_block_invoke_2
- ___59-[MTAlarmManager dismissAlarmWithIdentifier:dismissAction:]_block_invoke_2
- ___79-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke
- ___79-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke_2
- ___79-[MTAlarmManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke_3
- ___79-[MTTimerManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke
- ___79-[MTTimerManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke_2
- ___79-[MTTimerManager _initWithConnectionProvidingBlock:metrics:notificationCenter:]_block_invoke_3
- ___block_descriptor_48_e8_32s40s_e27_"NAFuture"16?0"MTAlarm"8l
- __block_literal_global.112
- __block_literal_global.114
- __block_literal_global.116
- __block_literal_global.118
- __block_literal_global.42
- __block_literal_global.48
- __block_literal_global.73
- _objc_msgSend$dismissAlarmWithIdentifier:dismissAction:
- _objc_msgSend$snoozeAlarmWithIdentifier:snoozeAction:
- _objc_retainAutoreleaseReturnValue
- block_copy_helper.20
- block_copy_helper.570
- block_copy_helper.581
- block_copy_helper.593
- block_copy_helper.605
- block_copy_helper.617
- block_copy_helper.629
- block_copy_helper.641
- block_copy_helper.653
- block_copy_helper.665
- block_copy_helper.677
- block_copy_helper.689
- block_copy_helper.701
- block_copy_helper.713
- block_copy_helper.725
- block_copy_helper.737
- block_copy_helper.749
- block_copy_helper.761
- block_copy_helper.773
- block_copy_helper.785
- block_copy_helper.797
- block_copy_helper.814
- block_descriptor.22
- block_descriptor.572
- block_descriptor.583
- block_descriptor.595
- block_descriptor.607
- block_descriptor.619
- block_descriptor.631
- block_descriptor.643
- block_descriptor.655
- block_descriptor.667
- block_descriptor.679
- block_descriptor.691
- block_descriptor.703
- block_descriptor.715
- block_descriptor.727
- block_descriptor.739
- block_descriptor.751
- block_descriptor.763
- block_descriptor.775
- block_descriptor.787
- block_descriptor.799
- block_descriptor.816
- block_destroy_helper.21
- block_destroy_helper.571
- block_destroy_helper.582
- block_destroy_helper.594
- block_destroy_helper.606
- block_destroy_helper.618
- block_destroy_helper.630
- block_destroy_helper.642
- block_destroy_helper.654
- block_destroy_helper.666
- block_destroy_helper.678
- block_destroy_helper.690
- block_destroy_helper.702
- block_destroy_helper.714
- block_destroy_helper.726
- block_destroy_helper.738
- block_destroy_helper.750
- block_destroy_helper.762
- block_destroy_helper.774
- block_destroy_helper.786
- block_destroy_helper.798
- block_destroy_helper.815

```
