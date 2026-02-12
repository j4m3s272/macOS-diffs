## AppPredictionFoundation

> `/System/Library/PrivateFrameworks/AppPredictionFoundation.framework/Versions/A/AppPredictionFoundation`

```diff

-619.1.0.1.0
-  __TEXT.__text: 0x1da64
-  __TEXT.__auth_stubs: 0x4f0
-  __TEXT.__objc_methlist: 0x198c
-  __TEXT.__const: 0x428
-  __TEXT.__gcc_except_tab: 0x3e0
-  __TEXT.__cstring: 0x20e7
-  __TEXT.__oslogstring: 0x1b82
-  __TEXT.__unwind_info: 0x8a8
-  __TEXT.__objc_classname: 0x498
-  __TEXT.__objc_methname: 0x482b
-  __TEXT.__objc_methtype: 0x8f4
-  __TEXT.__objc_stubs: 0x3040
-  __DATA_CONST.__got: 0x298
-  __DATA_CONST.__const: 0x620
-  __DATA_CONST.__objc_classlist: 0x148
+619.10.0.0.0
+  __TEXT.__text: 0x22768
+  __TEXT.__auth_stubs: 0x530
+  __TEXT.__objc_methlist: 0x1e94
+  __TEXT.__const: 0x438
+  __TEXT.__gcc_except_tab: 0x49c
+  __TEXT.__cstring: 0x23b7
+  __TEXT.__oslogstring: 0x1fb9
+  __TEXT.__unwind_info: 0xa38
+  __TEXT.__objc_classname: 0x5ad
+  __TEXT.__objc_methname: 0x5649
+  __TEXT.__objc_methtype: 0x9b2
+  __TEXT.__objc_stubs: 0x39a0
+  __DATA_CONST.__got: 0x310
+  __DATA_CONST.__const: 0x660
+  __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1158
+  __DATA_CONST.__objc_selrefs: 0x1420
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0xb8
-  __AUTH_CONST.__auth_got: 0x288
+  __DATA_CONST.__objc_superrefs: 0xe8
+  __AUTH_CONST.__auth_got: 0x2a8
   __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0xee0
-  __AUTH_CONST.__cfstring: 0x2040
-  __AUTH_CONST.__objc_const: 0x71f8
+  __AUTH_CONST.__const: 0x1160
+  __AUTH_CONST.__cfstring: 0x2180
+  __AUTH_CONST.__objc_const: 0x8998
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x550
-  __DATA.__objc_ivar: 0x174
+  __AUTH.__objc_data: 0x870
+  __DATA.__objc_ivar: 0x1d0
   __DATA.__data: 0x360
   __DATA.__bss: 0x2d0
   __DATA_DIRTY.__objc_data: 0x780
-  __DATA_DIRTY.__bss: 0x78
+  __DATA_DIRTY.__bss: 0x88
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /System/Library/PrivateFrameworks/ProtocolBuffer.framework/Versions/A/ProtocolBuffer
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1976BB26-F793-3CA0-B881-D87C120A4B55
-  Functions: 872
-  Symbols:   2302
+  UUID: CBC3D2D1-D974-39AE-8122-CBC59C63DC31
+  Functions: 1003
+  Symbols:   2662
   CStrings:  0
 
Symbols:
+ +[ATXMicroLocationVisitScheduler sharedInstance]
+ +[ATXMicroLocationVisitScheduler sharedInstance].cold.1
+ +[ATXMicroLocationVisitStream atxMicroLocationVisitEventFromBiomeEvent:]
+ +[ATXMicroLocationVisitStream convertNumDevicesVectorFromBMArray:]
+ +[ATXMicroLocationVisitStream convertProbabilityVectorFromBMArray:]
+ +[ATXPaths _getDirectoryCreating:clientIdentifier:]
+ +[ATXPaths appPredictionDirectoryFile:forClientWithIdentifier:]
+ +[ATXPaths appPredictionDirectoryForClientWithIdentifier:]
+ -[ATXCallbackInfo .cxx_destruct]
+ -[ATXCallbackInfo callback]
+ -[ATXCallbackInfo queue]
+ -[ATXCallbackInfo setCallback:]
+ -[ATXCallbackInfo setQueue:]
+ -[ATXGlobalStateForTesting setTemporaryPathForTesting:]
+ -[ATXGlobalStateForTesting temporaryPathForTesting]
+ -[ATXMicroLocationVisitEvent .cxx_destruct]
+ -[ATXMicroLocationVisitEvent domain]
+ -[ATXMicroLocationVisitEvent hash]
+ -[ATXMicroLocationVisitEvent initWithDomain:maxProbabilityMicroLocationIdentifier:maxProbability:probabilityVector:isStable:numDevicesVector:timestamp:]
+ -[ATXMicroLocationVisitEvent init]
+ -[ATXMicroLocationVisitEvent isEqual:]
+ -[ATXMicroLocationVisitEvent isEqualToATXMicroLocationVisitEvent:]
+ -[ATXMicroLocationVisitEvent isStable]
+ -[ATXMicroLocationVisitEvent maxProbabilityMicroLocationIdentifier]
+ -[ATXMicroLocationVisitEvent maxProbability]
+ -[ATXMicroLocationVisitEvent numDevicesVector]
+ -[ATXMicroLocationVisitEvent probabilityVector]
+ -[ATXMicroLocationVisitEvent timestamp]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology .cxx_destruct]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology hash]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology initWithTechnology:numDevices:]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology init]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology isEqual:]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology isEqualToATXMicroLocationVisitNumDevicesPerTechnology:]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology numDevices]
+ -[ATXMicroLocationVisitNumDevicesPerTechnology technology]
+ -[ATXMicroLocationVisitProbabilityPerLocation .cxx_destruct]
+ -[ATXMicroLocationVisitProbabilityPerLocation hash]
+ -[ATXMicroLocationVisitProbabilityPerLocation initWithMicroLocationIdentifier:probability:]
+ -[ATXMicroLocationVisitProbabilityPerLocation init]
+ -[ATXMicroLocationVisitProbabilityPerLocation isEqual:]
+ -[ATXMicroLocationVisitProbabilityPerLocation isEqualToATXMicroLocationVisitProbabilityPerLocation:]
+ -[ATXMicroLocationVisitProbabilityPerLocation microLocationIdentifier]
+ -[ATXMicroLocationVisitProbabilityPerLocation probability]
+ -[ATXMicroLocationVisitScheduler .cxx_destruct]
+ -[ATXMicroLocationVisitScheduler _handleCompletion:]
+ -[ATXMicroLocationVisitScheduler _handleCompletion:].cold.1
+ -[ATXMicroLocationVisitScheduler _handleMicroLocationEvent:]
+ -[ATXMicroLocationVisitScheduler _onStateQueue_cancelSubscription]
+ -[ATXMicroLocationVisitScheduler _onStateQueue_setupSubscription]
+ -[ATXMicroLocationVisitScheduler biomeQueue]
+ -[ATXMicroLocationVisitScheduler callbacks]
+ -[ATXMicroLocationVisitScheduler dealloc]
+ -[ATXMicroLocationVisitScheduler hasActiveSubscribers]
+ -[ATXMicroLocationVisitScheduler init]
+ -[ATXMicroLocationVisitScheduler isSubscribed]
+ -[ATXMicroLocationVisitScheduler microLocationScheduler]
+ -[ATXMicroLocationVisitScheduler microLocationSink]
+ -[ATXMicroLocationVisitScheduler removeAllSubscribers]
+ -[ATXMicroLocationVisitScheduler setBiomeQueue:]
+ -[ATXMicroLocationVisitScheduler setCallbacks:]
+ -[ATXMicroLocationVisitScheduler setMicroLocationScheduler:]
+ -[ATXMicroLocationVisitScheduler setMicroLocationSink:]
+ -[ATXMicroLocationVisitScheduler setStateQueue:]
+ -[ATXMicroLocationVisitScheduler stateQueue]
+ -[ATXMicroLocationVisitScheduler subscribeWithCallback:]
+ -[ATXMicroLocationVisitScheduler subscribeWithCallback:onQueue:]
+ -[ATXMicroLocationVisitScheduler subscribeWithCallback:onQueue:].cold.1
+ -[ATXMicroLocationVisitScheduler unSubscribeWithToken:]
+ -[ATXMicroLocationVisitStream _publisherWithStartDate:endDate:shouldReverse:]
+ -[ATXMicroLocationVisitStream enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:]
+ -[ATXMicroLocationVisitStream mostRecentMicroLocationWithinSeconds:]
+ -[ATXMicroLocationVisitStream mostRecentMicroLocation]
+ -[ATXRelevantShortcutsEvent .cxx_destruct]
+ -[ATXRelevantShortcutsEvent bundleID]
+ -[ATXRelevantShortcutsEvent hash]
+ -[ATXRelevantShortcutsEvent initWithBundleID:relevantShortcut:]
+ -[ATXRelevantShortcutsEvent init]
+ -[ATXRelevantShortcutsEvent isEqual:]
+ -[ATXRelevantShortcutsEvent isEqualToATXRelevantShortcutsEvent:]
+ -[ATXRelevantShortcutsEvent relevantShortcut]
+ -[ATXRelevantShortcutsStream _relevantShortcutsPublisherWithStartDate:endDate:limit:]
+ -[ATXRelevantShortcutsStream atx_efficientRelevantShortcut:]
+ -[ATXRelevantShortcutsStream atx_efficientRelevantShortcut:].cold.1
+ -[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:]
+ -[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:].cold.1
+ -[ATXSleepEvent .cxx_destruct]
+ -[ATXSleepEvent description]
+ -[ATXSleepEvent duration]
+ -[ATXSleepEvent hash]
+ -[ATXSleepEvent initWithSleepStart:wakeUp:]
+ -[ATXSleepEvent init]
+ -[ATXSleepEvent isEqual:]
+ -[ATXSleepEvent isEqualToATXSleepEvent:]
+ -[ATXSleepEvent sleepStartTime]
+ -[ATXSleepEvent wakeUpTime]
+ -[ATXSleepStream backlightPublisherWithStartDate:endDate:]
+ -[ATXSleepStream enumerateSleepEventsFromStartDate:endDate:limit:block:]
+ -[ATXSleepStream hasAlreadyDetectedSleepEventOnGivenDay:sleepEvents:withCalendar:]
+ -[ATXSleepStream isFirstBacklightOnAfterWakeup:sleepStartTime:existingSleepEventsToday:withCalendar:]
+ -[ATXSleepStream isIdlePeriodLongEnough:]
+ -[ATXSleepStream isTimeInEligibleNotificationWindow:withCalendar:]
+ -[ATXSleepStream screenLockedPublisherWithStartDate:endDate:]
+ GCC_except_table26
+ GCC_except_table28
+ OBJC_IVAR_$_ATXCallbackInfo._callback
+ OBJC_IVAR_$_ATXCallbackInfo._queue
+ OBJC_IVAR_$_ATXGlobalStateForTesting._temporaryPathForTesting
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._domain
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._isStable
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._maxProbability
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._maxProbabilityMicroLocationIdentifier
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._numDevicesVector
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._probabilityVector
+ OBJC_IVAR_$_ATXMicroLocationVisitEvent._timestamp
+ OBJC_IVAR_$_ATXMicroLocationVisitNumDevicesPerTechnology._numDevices
+ OBJC_IVAR_$_ATXMicroLocationVisitNumDevicesPerTechnology._technology
+ OBJC_IVAR_$_ATXMicroLocationVisitProbabilityPerLocation._microLocationIdentifier
+ OBJC_IVAR_$_ATXMicroLocationVisitProbabilityPerLocation._probability
+ OBJC_IVAR_$_ATXMicroLocationVisitScheduler._biomeQueue
+ OBJC_IVAR_$_ATXMicroLocationVisitScheduler._callbacks
+ OBJC_IVAR_$_ATXMicroLocationVisitScheduler._microLocationScheduler
+ OBJC_IVAR_$_ATXMicroLocationVisitScheduler._microLocationSink
+ OBJC_IVAR_$_ATXMicroLocationVisitScheduler._stateQueue
+ OBJC_IVAR_$_ATXRelevantShortcutsEvent._bundleID
+ OBJC_IVAR_$_ATXRelevantShortcutsEvent._relevantShortcut
+ OBJC_IVAR_$_ATXSleepEvent._sleepStartTime
+ OBJC_IVAR_$_ATXSleepEvent._wakeUpTime
+ _ATXBGSTDeferAfterSecondsKey
+ _ATXBGSTStatusDeferKey
+ _ATXBGSTStatusDoneKey
+ _ATXBGSTStatusRanForSecondsKey
+ _OBJC_CLASS_$_ATXCallbackInfo
+ _OBJC_CLASS_$_ATXMicroLocationVisitEvent
+ _OBJC_CLASS_$_ATXMicroLocationVisitNumDevicesPerTechnology
+ _OBJC_CLASS_$_ATXMicroLocationVisitProbabilityPerLocation
+ _OBJC_CLASS_$_ATXMicroLocationVisitScheduler
+ _OBJC_CLASS_$_ATXMicroLocationVisitStream
+ _OBJC_CLASS_$_ATXRelevantShortcutsEvent
+ _OBJC_CLASS_$_ATXRelevantShortcutsStream
+ _OBJC_CLASS_$_ATXSleepEvent
+ _OBJC_CLASS_$_ATXSleepStream
+ _OBJC_CLASS_$_BMBiomeScheduler
+ _OBJC_CLASS_$_BMDeviceBacklight
+ _OBJC_CLASS_$_BMDeviceScreenLocked
+ _OBJC_CLASS_$_INRelevantShortcut
+ _OBJC_CLASS_$_NSCalendar
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_CLASS_$_NSUUID
+ _OBJC_METACLASS_$_ATXCallbackInfo
+ _OBJC_METACLASS_$_ATXMicroLocationVisitEvent
+ _OBJC_METACLASS_$_ATXMicroLocationVisitNumDevicesPerTechnology
+ _OBJC_METACLASS_$_ATXMicroLocationVisitProbabilityPerLocation
+ _OBJC_METACLASS_$_ATXMicroLocationVisitScheduler
+ _OBJC_METACLASS_$_ATXMicroLocationVisitStream
+ _OBJC_METACLASS_$_ATXRelevantShortcutsEvent
+ _OBJC_METACLASS_$_ATXRelevantShortcutsStream
+ _OBJC_METACLASS_$_ATXSleepEvent
+ _OBJC_METACLASS_$_ATXSleepStream
+ __120-[ATXMicroLocationVisitStream enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:]_block_invoke.12
+ __120-[ATXMicroLocationVisitStream enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:]_block_invoke.cold.1
+ __60-[ATXMicroLocationVisitScheduler _handleMicroLocationEvent:]_block_invoke.60
+ __65-[ATXMicroLocationVisitScheduler _onStateQueue_setupSubscription]_block_invoke.55
+ __72-[ATXSleepStream enumerateSleepEventsFromStartDate:endDate:limit:block:]_block_invoke.17
+ __72-[ATXSleepStream enumerateSleepEventsFromStartDate:endDate:limit:block:]_block_invoke_2.cold.1
+ __79-[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:]_block_invoke.5
+ __79-[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:]_block_invoke.5.cold.1
+ __79-[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:]_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_ATXMicroLocationVisitScheduler
+ __OBJC_$_CLASS_METHODS_ATXMicroLocationVisitStream
+ __OBJC_$_INSTANCE_METHODS_ATXCallbackInfo
+ __OBJC_$_INSTANCE_METHODS_ATXMicroLocationVisitEvent
+ __OBJC_$_INSTANCE_METHODS_ATXMicroLocationVisitNumDevicesPerTechnology
+ __OBJC_$_INSTANCE_METHODS_ATXMicroLocationVisitProbabilityPerLocation
+ __OBJC_$_INSTANCE_METHODS_ATXMicroLocationVisitScheduler
+ __OBJC_$_INSTANCE_METHODS_ATXMicroLocationVisitStream
+ __OBJC_$_INSTANCE_METHODS_ATXRelevantShortcutsEvent
+ __OBJC_$_INSTANCE_METHODS_ATXRelevantShortcutsStream
+ __OBJC_$_INSTANCE_METHODS_ATXSleepEvent
+ __OBJC_$_INSTANCE_METHODS_ATXSleepStream
+ __OBJC_$_INSTANCE_VARIABLES_ATXCallbackInfo
+ __OBJC_$_INSTANCE_VARIABLES_ATXMicroLocationVisitEvent
+ __OBJC_$_INSTANCE_VARIABLES_ATXMicroLocationVisitNumDevicesPerTechnology
+ __OBJC_$_INSTANCE_VARIABLES_ATXMicroLocationVisitProbabilityPerLocation
+ __OBJC_$_INSTANCE_VARIABLES_ATXMicroLocationVisitScheduler
+ __OBJC_$_INSTANCE_VARIABLES_ATXRelevantShortcutsEvent
+ __OBJC_$_INSTANCE_VARIABLES_ATXSleepEvent
+ __OBJC_$_PROP_LIST_ATXCallbackInfo
+ __OBJC_$_PROP_LIST_ATXMicroLocationVisitEvent
+ __OBJC_$_PROP_LIST_ATXMicroLocationVisitNumDevicesPerTechnology
+ __OBJC_$_PROP_LIST_ATXMicroLocationVisitProbabilityPerLocation
+ __OBJC_$_PROP_LIST_ATXMicroLocationVisitScheduler
+ __OBJC_$_PROP_LIST_ATXMicroLocationVisitStream
+ __OBJC_$_PROP_LIST_ATXRelevantShortcutsEvent
+ __OBJC_$_PROP_LIST_ATXRelevantShortcutsStream
+ __OBJC_$_PROP_LIST_ATXSleepEvent
+ __OBJC_CLASS_PROTOCOLS_$_ATXMicroLocationVisitEvent
+ __OBJC_CLASS_PROTOCOLS_$_ATXMicroLocationVisitStream
+ __OBJC_CLASS_PROTOCOLS_$_ATXRelevantShortcutsEvent
+ __OBJC_CLASS_PROTOCOLS_$_ATXRelevantShortcutsStream
+ __OBJC_CLASS_RO_$_ATXCallbackInfo
+ __OBJC_CLASS_RO_$_ATXMicroLocationVisitEvent
+ __OBJC_CLASS_RO_$_ATXMicroLocationVisitNumDevicesPerTechnology
+ __OBJC_CLASS_RO_$_ATXMicroLocationVisitProbabilityPerLocation
+ __OBJC_CLASS_RO_$_ATXMicroLocationVisitScheduler
+ __OBJC_CLASS_RO_$_ATXMicroLocationVisitStream
+ __OBJC_CLASS_RO_$_ATXRelevantShortcutsEvent
+ __OBJC_CLASS_RO_$_ATXRelevantShortcutsStream
+ __OBJC_CLASS_RO_$_ATXSleepEvent
+ __OBJC_CLASS_RO_$_ATXSleepStream
+ __OBJC_METACLASS_RO_$_ATXCallbackInfo
+ __OBJC_METACLASS_RO_$_ATXMicroLocationVisitEvent
+ __OBJC_METACLASS_RO_$_ATXMicroLocationVisitNumDevicesPerTechnology
+ __OBJC_METACLASS_RO_$_ATXMicroLocationVisitProbabilityPerLocation
+ __OBJC_METACLASS_RO_$_ATXMicroLocationVisitScheduler
+ __OBJC_METACLASS_RO_$_ATXMicroLocationVisitStream
+ __OBJC_METACLASS_RO_$_ATXRelevantShortcutsEvent
+ __OBJC_METACLASS_RO_$_ATXRelevantShortcutsStream
+ __OBJC_METACLASS_RO_$_ATXSleepEvent
+ __OBJC_METACLASS_RO_$_ATXSleepStream
+ ___120-[ATXMicroLocationVisitStream enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:]_block_invoke
+ ___46-[ATXMicroLocationVisitScheduler isSubscribed]_block_invoke
+ ___48+[ATXMicroLocationVisitScheduler sharedInstance]_block_invoke
+ ___54-[ATXMicroLocationVisitScheduler hasActiveSubscribers]_block_invoke
+ ___54-[ATXMicroLocationVisitScheduler removeAllSubscribers]_block_invoke
+ ___55-[ATXMicroLocationVisitScheduler unSubscribeWithToken:]_block_invoke
+ ___58+[ATXPaths appPredictionDirectoryForClientWithIdentifier:]_block_invoke
+ ___60-[ATXMicroLocationVisitScheduler _handleMicroLocationEvent:]_block_invoke
+ ___64-[ATXMicroLocationVisitScheduler subscribeWithCallback:onQueue:]_block_invoke
+ ___65-[ATXMicroLocationVisitScheduler _onStateQueue_setupSubscription]_block_invoke
+ ___68-[ATXMicroLocationVisitStream mostRecentMicroLocationWithinSeconds:]_block_invoke
+ ___72-[ATXSleepStream enumerateSleepEventsFromStartDate:endDate:limit:block:]_block_invoke
+ ___72-[ATXSleepStream enumerateSleepEventsFromStartDate:endDate:limit:block:]_block_invoke_2
+ ___79-[ATXRelevantShortcutsStream enumerateEventsFromStartDate:endDate:limit:block:]_block_invoke
+ ___block_descriptor_32_e39_q24?0"BMStoreEvent"8"BMStoreEvent"16l
+ ___block_descriptor_40_e8_32r_e36_B16?0"ATXMicroLocationVisitEvent"8l
+ ___block_descriptor_40_e8_32s_e5_v8?0l
+ ___block_descriptor_40_e8_32w_e22_v16?0"BMStoreEvent"8l
+ ___block_descriptor_40_e8_32w_e23_v16?0"BPSCompletion"8l
+ ___block_descriptor_48_e8_32s40bs_e22_B16?0"BMStoreEvent"8l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40s_e5_v8?0l
+ ___block_descriptor_64_e8_32bs40bs48r_e22_B16?0"BMStoreEvent"8l
+ ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48bs56r64r72r_e22_B16?0"BMStoreEvent"8l
+ ___copy_helper_block_e8_32s40b
+ ___copy_helper_block_e8_32s40s48b56r64r72r
+ ___destroy_helper_block_e8_32s40s48s56r64r72r
+ __block_literal_global.16
+ _dispatch_assert_queue$V2
+ _dispatch_async
+ _dispatch_sync
+ _objc_msgSend$Location
+ _objc_msgSend$MicroLocationVisit
+ _objc_msgSend$RelevantShortcuts
+ _objc_msgSend$UUIDString
+ _objc_msgSend$_getDirectoryCreating:clientIdentifier:
+ _objc_msgSend$_handleCompletion:
+ _objc_msgSend$_handleMicroLocationEvent:
+ _objc_msgSend$_onStateQueue_cancelSubscription
+ _objc_msgSend$_onStateQueue_setupSubscription
+ _objc_msgSend$_relevantShortcutsPublisherWithStartDate:endDate:limit:
+ _objc_msgSend$appPredictionDirectoryForClientWithIdentifier:
+ _objc_msgSend$array
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$atxMicroLocationVisitEventFromBiomeEvent:
+ _objc_msgSend$atx_DSLPublisher
+ _objc_msgSend$atx_efficientRelevantShortcut:
+ _objc_msgSend$backlightPublisherWithStartDate:endDate:
+ _objc_msgSend$callback
+ _objc_msgSend$callbacks
+ _objc_msgSend$cancel
+ _objc_msgSend$containsDate:
+ _objc_msgSend$convertNumDevicesVectorFromBMArray:
+ _objc_msgSend$convertProbabilityVectorFromBMArray:
+ _objc_msgSend$currentCalendar
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$dateBySettingHour:minute:second:ofDate:options:
+ _objc_msgSend$defaultTimeZone
+ _objc_msgSend$domain
+ _objc_msgSend$enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:
+ _objc_msgSend$hasAlreadyDetectedSleepEventOnGivenDay:sleepEvents:withCalendar:
+ _objc_msgSend$initWithBundleID:relevantShortcut:
+ _objc_msgSend$initWithDomain:maxProbabilityMicroLocationIdentifier:maxProbability:probabilityVector:isStable:numDevicesVector:timestamp:
+ _objc_msgSend$initWithIdentifier:targetQueue:
+ _objc_msgSend$initWithMicroLocationIdentifier:probability:
+ _objc_msgSend$initWithSleepStart:wakeUp:
+ _objc_msgSend$initWithTechnology:numDevices:
+ _objc_msgSend$isDate:inSameDayAsDate:
+ _objc_msgSend$isEqualToATXMicroLocationVisitEvent:
+ _objc_msgSend$isEqualToATXMicroLocationVisitNumDevicesPerTechnology:
+ _objc_msgSend$isEqualToATXMicroLocationVisitProbabilityPerLocation:
+ _objc_msgSend$isEqualToATXRelevantShortcutsEvent:
+ _objc_msgSend$isEqualToATXSleepEvent:
+ _objc_msgSend$isFirstBacklightOnAfterWakeup:sleepStartTime:existingSleepEventsToday:withCalendar:
+ _objc_msgSend$isIdlePeriodLongEnough:
+ _objc_msgSend$isStable
+ _objc_msgSend$isTimeInEligibleNotificationWindow:withCalendar:
+ _objc_msgSend$lastObject
+ _objc_msgSend$maxProbability
+ _objc_msgSend$maxProbabilityMicroLocationIdentifier
+ _objc_msgSend$microLocationIdentifier
+ _objc_msgSend$microLocationSink
+ _objc_msgSend$mostRecentMicroLocationWithinSeconds:
+ _objc_msgSend$numDevices
+ _objc_msgSend$numDevicesVector
+ _objc_msgSend$objectEnumerator
+ _objc_msgSend$orderedMergeWithOther:comparator:
+ _objc_msgSend$probability
+ _objc_msgSend$probabilityVector
+ _objc_msgSend$queue
+ _objc_msgSend$relevantShortcut
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$removeAllSubscribers
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$screenLockedPublisherWithStartDate:endDate:
+ _objc_msgSend$serializedRelevantShortcut
+ _objc_msgSend$setCallback:
+ _objc_msgSend$setMicroLocationScheduler:
+ _objc_msgSend$setMicroLocationSink:
+ _objc_msgSend$setQueue:
+ _objc_msgSend$setTimeZone:
+ _objc_msgSend$sleepStartTime
+ _objc_msgSend$stateQueue
+ _objc_msgSend$subscribeOn:
+ _objc_msgSend$subscribeWithCallback:onQueue:
+ _objc_msgSend$technology
+ _objc_msgSend$wakeUpTime
+ _objc_setProperty_nonatomic_copy
+ appPredictionDirectoryForClientWithIdentifier:.dir
+ appPredictionDirectoryForClientWithIdentifier:.onceToken
- +[ATXPaths _getDirectoryCreating:]
- ___34+[ATXPaths appPredictionDirectory]_block_invoke
- _objc_msgSend$_getDirectoryCreating:
- appPredictionDirectory.dir
- appPredictionDirectory.onceToken

```
