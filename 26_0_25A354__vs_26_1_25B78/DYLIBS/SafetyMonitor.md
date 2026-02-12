## SafetyMonitor

> `/System/Library/PrivateFrameworks/SafetyMonitor.framework/Versions/A/SafetyMonitor`

```diff

-1062.3.1.0.0
-  __TEXT.__text: 0x79c6c
+1069.0.3.0.0
+  __TEXT.__text: 0x7ae30
   __TEXT.__auth_stubs: 0xeb0
-  __TEXT.__objc_methlist: 0x4cec
-  __TEXT.__const: 0xfc8
+  __TEXT.__objc_methlist: 0x4d84
+  __TEXT.__const: 0x10b8
   __TEXT.__dlopen_cstrs: 0x60
-  __TEXT.__cstring: 0xbf1c
+  __TEXT.__cstring: 0xc0a1
   __TEXT.__constg_swiftt: 0x33c
   __TEXT.__swift5_typeref: 0x37a
   __TEXT.__swift5_builtin: 0x14

   __TEXT.__swift5_assocty: 0x60
   __TEXT.__swift5_proto: 0x90
   __TEXT.__swift5_types: 0x3c
-  __TEXT.__oslogstring: 0x4076
+  __TEXT.__oslogstring: 0x40b4
   __TEXT.__swift5_fieldmd: 0x384
   __TEXT.__swift5_capture: 0x120
   __TEXT.__swift_as_entry: 0x3c

   __TEXT.__swift5_protos: 0x4
   __TEXT.__ustring: 0xd34
   __TEXT.__gcc_except_tab: 0xf74
-  __TEXT.__unwind_info: 0x1738
+  __TEXT.__unwind_info: 0x1758
   __TEXT.__eh_frame: 0x834
-  __TEXT.__objc_classname: 0x9e4
-  __TEXT.__objc_methname: 0xc5d7
-  __TEXT.__objc_methtype: 0x2166
-  __TEXT.__objc_stubs: 0x5740
-  __DATA_CONST.__got: 0x498
-  __DATA_CONST.__const: 0x940
-  __DATA_CONST.__objc_classlist: 0x260
+  __TEXT.__objc_classname: 0x9f3
+  __TEXT.__objc_methname: 0xc7d2
+  __TEXT.__objc_methtype: 0x21ef
+  __TEXT.__objc_stubs: 0x5820
+  __DATA_CONST.__got: 0x4a0
+  __DATA_CONST.__const: 0x9a0
+  __DATA_CONST.__objc_classlist: 0x268
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x120
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2280
+  __DATA_CONST.__objc_selrefs: 0x22e0
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x1a8
+  __DATA_CONST.__objc_superrefs: 0x1b0
   __AUTH_CONST.__auth_got: 0x768
   __AUTH_CONST.__auth_ptr: 0x208
   __AUTH_CONST.__const: 0x16c8
-  __AUTH_CONST.__cfstring: 0x4f00
-  __AUTH_CONST.__objc_const: 0x81e8
+  __AUTH_CONST.__cfstring: 0x50c0
+  __AUTH_CONST.__objc_const: 0x8320
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH.__objc_data: 0x1178
+  __AUTH.__objc_data: 0x11c8
   __AUTH.__data: 0x2d8
-  __DATA.__objc_ivar: 0x38c
+  __DATA.__objc_ivar: 0x398
   __DATA.__data: 0x1278
   __DATA.__bss: 0x1180
   __DATA.__common: 0x88
   __DATA_DIRTY.__objc_ivar: 0x1d4
   __DATA_DIRTY.__objc_data: 0x910
-  __DATA_DIRTY.__data: 0x88
+  __DATA_DIRTY.__data: 0x80
   __DATA_DIRTY.__bss: 0xb0
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /System/Library/PrivateFrameworks/IMFoundation.framework/Versions/A/IMFoundation
   - /System/Library/PrivateFrameworks/InternalSwiftProtobuf.framework/Versions/A/InternalSwiftProtobuf
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
+  - /System/Library/PrivateFrameworks/Trial.framework/Versions/A/Trial
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D55ABFE8-9803-39AA-BE38-5DEB0F509A50
-  Functions: 2141
-  Symbols:   4018
+  UUID: 9BB1610A-ED16-32CF-B324-BF51C346A0FC
+  Functions: 2152
+  Symbols:   4059
   CStrings:  0
 
Symbols:
+ -[SMLikelyReceiverOptions firstResultOnly]
+ -[SMLikelyReceiverOptions initWithRequireEligibility:requireContact:requireNonBlockedContact:requireOnlyFavoritedHandles:requireOnlyPastSessionRecipients:firstResultOnly:]
+ -[SMTrialManager .cxx_destruct]
+ -[SMTrialManager doubleValueForFactor:]
+ -[SMTrialManager init]
+ -[SMTrialManager levelForFactor:]
+ -[SMTrialManager namespaceName]
+ -[SMTrialManager refresh]
+ -[SMTrialManager setNamespaceName:]
+ -[SMTrialManager setTrialClient:]
+ -[SMTrialManager trialClient]
+ OBJC_IVAR_$_SMLikelyReceiverOptions._firstResultOnly
+ OBJC_IVAR_$_SMTrialManager._namespaceName
+ OBJC_IVAR_$_SMTrialManager._trialClient
+ _OBJC_CLASS_$_SMTrialManager
+ _OBJC_CLASS_$_TRIClient
+ _OBJC_METACLASS_$_SMTrialManager
+ _SMInitiatorEligibilityStatusKey
+ _SMReceiverEligibilityStatusKey
+ _SMStagingPerformanceAnalyticsEvent
+ _SMSuggestionConversionAnalyticsEvent
+ _SMSuggestionConversionPresentedKey
+ _SMSuggestionConversionSelectedKey
+ _SMSuggestionConversionStartedKey
+ _SMSuggestionConversionSupppressionReasonKey
+ _SMSuggestionConversionTriggerKey
+ _SMSuggestionConversionUserTypeKey
+ _SMTrialFactorSuggestionFirstTimeUserSuppressionEndTime
+ _SMTrialFactorSuggestionFirstTimeUserSuppressionStartTime
+ __43-[SMSafetyMonitorManager _createConnection]_block_invoke.331
+ __43-[SMSafetyMonitorManager _createConnection]_block_invoke.333
+ __43-[SMSafetyMonitorManager _createConnection]_block_invoke_2.332
+ __45-[SMSafetyMonitorManager iMessageDeletedFor:]_block_invoke.440
+ __54-[SMSafetyMonitorManager kickedFromIMessageGroupWith:]_block_invoke.445
+ __55-[SMSafetyMonitorManager iMessageGroupPhotoChangedFor:]_block_invoke.444
+ __56-[SMSafetyMonitorManager detailsViewOpenedForSessionID:]_block_invoke.471
+ __57-[SMSafetyMonitorManager iMessageConversationDeletedFor:]_block_invoke.441
+ __58-[SMSafetyMonitorManager fetchSOSReceiversWithCompletion:]_block_invoke.388
+ __60-[SMSafetyMonitorManager iMessageGroupMembershipChangedFor:]_block_invoke.442
+ __60-[SMSafetyMonitorManager iMessageScheduledSendTriggeredFor:]_block_invoke.436
+ __61-[SMSafetyMonitorManager cancelInitializationWithCompletion:]_block_invoke.362
+ __61-[SMSafetyMonitorManager handoffSessionForSessionID:handler:]_block_invoke.370
+ __61-[SMSafetyMonitorManager iMessageGroupDisplayNameChangedFor:]_block_invoke.443
+ __61-[SMSafetyMonitorManager iMessageReceived:fromHandle:fromMe:]_block_invoke.439
+ __62-[SMSafetyMonitorManager sendSafetyCacheForSessionID:handler:]_block_invoke.374
+ __64-[SMSafetyMonitorManager stopMonitoringSessionStateWithHandler:]_block_invoke.399
+ __65-[SMSafetyMonitorManager fetchCurrentSessionStateWithCompletion:]_block_invoke.400
+ __65-[SMSafetyMonitorManager modifySessionWithConfiguration:handler:]_block_invoke.373
+ __65-[SMSafetyMonitorManager startMonitoringSessionStateWithHandler:]_block_invoke.395
+ __67-[SMSafetyMonitorManager cancelInitializationForSessionID:handler:]_block_invoke.365
+ __67-[SMSafetyMonitorManager endSessionForSessionID:reason:completion:]_block_invoke.366
+ __67-[SMSafetyMonitorManager fetchCurrentLocalSessionStateWithHandler:]_block_invoke.403
+ __67-[SMSafetyMonitorManager startCheckInRemindersTipMetricsCollection]_block_invoke.496
+ __67-[SMSafetyMonitorManager startSessionWithConfiguration:completion:]_block_invoke.375
+ __68-[SMSafetyMonitorManager fetchCurrentWorkoutSnapshotWithCompletion:]_block_invoke.384
+ __68-[SMSafetyMonitorManager fetchMostLikelyReceiverHandlesWithHandler:]_block_invoke.417
+ __68-[SMSafetyMonitorManager iMessageSendFor:guid:successful:withError:]_block_invoke.430
+ __69-[SMSafetyMonitorManager respondedToCheckInRemindersTipWithResponse:]_block_invoke.492
+ __69-[SMSafetyMonitorManager stopMonitoringLocalSessionStateWithHandler:]_block_invoke.410
+ __70-[SMSafetyMonitorManager fetchAllReceiverSessionStatusWithCompletion:]_block_invoke.452
+ __70-[SMSafetyMonitorManager startMonitoringLocalSessionStateWithHandler:]_block_invoke.407
+ __71-[SMSafetyMonitorManager initializeSessionWithConversation:completion:]_block_invoke.357
+ __72-[SMSafetyMonitorManager fetchMostLikelySessionDestinationsWithHandler:]_block_invoke.422
+ __72-[SMSafetyMonitorManager startMonitoringReceiverSafetyCacheWithHandler:]_block_invoke.466
+ __73-[SMSafetyMonitorManager startMonitoringInitiatorSafetyCacheWithHandler:]_block_invoke.448
+ __74-[SMSafetyMonitorManager checkEligibilityOfDestination:completionHandler:]_block_invoke.478
+ __74-[SMSafetyMonitorManager fetchReceiverSafetyCacheForSessionID:completion:]_block_invoke.462
+ __74-[SMSafetyMonitorManager promptTimerEndedVerificationWithContext:handler:]_block_invoke.378
+ __74-[SMSafetyMonitorManager startMonitoringReceiverSessionStatusWithHandler:]_block_invoke.454
+ __74-[SMSafetyMonitorManager stopMonitoringReceiverSafetyCacheWithCompletion:]_block_invoke.470
+ __75-[SMSafetyMonitorManager calculateDistanceToDestination:completionHandler:]_block_invoke.479
+ __75-[SMSafetyMonitorManager fetchInitiatorSafetyCacheForSessionID:completion:]_block_invoke.392
+ __76-[SMSafetyMonitorManager fetchMostLikelyReceiverHandlesWithOptions:handler:]_block_invoke.421
+ __76-[SMSafetyMonitorManager fetchReceiverSessionStatusForSessionID:completion:]_block_invoke.453
+ __76-[SMSafetyMonitorManager stopMonitoringReceiverSessionStatusWithCompletion:]_block_invoke.458
+ __76-[SMSafetyMonitorManager userRequestedCacheDownloadForSessionID:completion:]_block_invoke.461
+ __78-[SMSafetyMonitorManager iMessageScheduledSendCancelFor:successful:withError:]_block_invoke.434
+ __78-[SMSafetyMonitorManager respondToTriggerPromptForSessionID:response:handler:]_block_invoke.376
+ __82-[SMSafetyMonitorManager promptDestinationAnomalyVerificationWithContext:handler:]_block_invoke.377
+ __83-[SMSafetyMonitorManager estimateEtaToDestination:transportType:completionHandler:]_block_invoke.480
+ __86-[SMSafetyMonitorManager iMessageScheduledSendScheduledFor:guid:successful:withError:]_block_invoke.433
+ __OBJC_$_INSTANCE_METHODS_SMTrialManager
+ __OBJC_$_INSTANCE_VARIABLES_SMTrialManager
+ __OBJC_$_PROP_LIST_SMTrialManager
+ __OBJC_CLASS_RO_$_SMTrialManager
+ __OBJC_METACLASS_RO_$_SMTrialManager
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.382
+ __block_literal_global.491
+ __block_literal_global.495
+ __block_literal_global.498
+ __block_literal_global.585
+ _objc_msgSend$client
+ _objc_msgSend$firstResultOnly
+ _objc_msgSend$initWithRequireEligibility:requireContact:requireNonBlockedContact:requireOnlyFavoritedHandles:requireOnlyPastSessionRecipients:firstResultOnly:
+ _objc_msgSend$levelForFactor:
+ _objc_msgSend$levelForFactor:withNamespaceName:
+ _objc_msgSend$namespaceName
+ _objc_msgSend$refresh
+ _objc_msgSend$trialClient
- __43-[SMSafetyMonitorManager _createConnection]_block_invoke.330
- __43-[SMSafetyMonitorManager _createConnection]_block_invoke.332
- __43-[SMSafetyMonitorManager _createConnection]_block_invoke_2.331
- __45-[SMSafetyMonitorManager iMessageDeletedFor:]_block_invoke.439
- __54-[SMSafetyMonitorManager kickedFromIMessageGroupWith:]_block_invoke.444
- __55-[SMSafetyMonitorManager iMessageGroupPhotoChangedFor:]_block_invoke.443
- __56-[SMSafetyMonitorManager detailsViewOpenedForSessionID:]_block_invoke.470
- __57-[SMSafetyMonitorManager iMessageConversationDeletedFor:]_block_invoke.440
- __58-[SMSafetyMonitorManager fetchSOSReceiversWithCompletion:]_block_invoke.387
- __60-[SMSafetyMonitorManager iMessageGroupMembershipChangedFor:]_block_invoke.441
- __60-[SMSafetyMonitorManager iMessageScheduledSendTriggeredFor:]_block_invoke.435
- __61-[SMSafetyMonitorManager cancelInitializationWithCompletion:]_block_invoke.361
- __61-[SMSafetyMonitorManager handoffSessionForSessionID:handler:]_block_invoke.369
- __61-[SMSafetyMonitorManager iMessageGroupDisplayNameChangedFor:]_block_invoke.442
- __61-[SMSafetyMonitorManager iMessageReceived:fromHandle:fromMe:]_block_invoke.438
- __62-[SMSafetyMonitorManager sendSafetyCacheForSessionID:handler:]_block_invoke.373
- __64-[SMSafetyMonitorManager stopMonitoringSessionStateWithHandler:]_block_invoke.398
- __65-[SMSafetyMonitorManager fetchCurrentSessionStateWithCompletion:]_block_invoke.399
- __65-[SMSafetyMonitorManager modifySessionWithConfiguration:handler:]_block_invoke.372
- __65-[SMSafetyMonitorManager startMonitoringSessionStateWithHandler:]_block_invoke.394
- __67-[SMSafetyMonitorManager cancelInitializationForSessionID:handler:]_block_invoke.364
- __67-[SMSafetyMonitorManager endSessionForSessionID:reason:completion:]_block_invoke.365
- __67-[SMSafetyMonitorManager fetchCurrentLocalSessionStateWithHandler:]_block_invoke.402
- __67-[SMSafetyMonitorManager startCheckInRemindersTipMetricsCollection]_block_invoke.495
- __67-[SMSafetyMonitorManager startSessionWithConfiguration:completion:]_block_invoke.374
- __68-[SMSafetyMonitorManager fetchCurrentWorkoutSnapshotWithCompletion:]_block_invoke.383
- __68-[SMSafetyMonitorManager fetchMostLikelyReceiverHandlesWithHandler:]_block_invoke.416
- __68-[SMSafetyMonitorManager iMessageSendFor:guid:successful:withError:]_block_invoke.429
- __69-[SMSafetyMonitorManager respondedToCheckInRemindersTipWithResponse:]_block_invoke.491
- __69-[SMSafetyMonitorManager stopMonitoringLocalSessionStateWithHandler:]_block_invoke.409
- __70-[SMSafetyMonitorManager fetchAllReceiverSessionStatusWithCompletion:]_block_invoke.451
- __70-[SMSafetyMonitorManager startMonitoringLocalSessionStateWithHandler:]_block_invoke.406
- __71-[SMSafetyMonitorManager initializeSessionWithConversation:completion:]_block_invoke.356
- __72-[SMSafetyMonitorManager fetchMostLikelySessionDestinationsWithHandler:]_block_invoke.421
- __72-[SMSafetyMonitorManager startMonitoringReceiverSafetyCacheWithHandler:]_block_invoke.465
- __73-[SMSafetyMonitorManager startMonitoringInitiatorSafetyCacheWithHandler:]_block_invoke.447
- __74-[SMSafetyMonitorManager checkEligibilityOfDestination:completionHandler:]_block_invoke.477
- __74-[SMSafetyMonitorManager fetchReceiverSafetyCacheForSessionID:completion:]_block_invoke.461
- __74-[SMSafetyMonitorManager promptTimerEndedVerificationWithContext:handler:]_block_invoke.377
- __74-[SMSafetyMonitorManager startMonitoringReceiverSessionStatusWithHandler:]_block_invoke.453
- __74-[SMSafetyMonitorManager stopMonitoringReceiverSafetyCacheWithCompletion:]_block_invoke.469
- __75-[SMSafetyMonitorManager calculateDistanceToDestination:completionHandler:]_block_invoke.478
- __75-[SMSafetyMonitorManager fetchInitiatorSafetyCacheForSessionID:completion:]_block_invoke.391
- __76-[SMSafetyMonitorManager fetchMostLikelyReceiverHandlesWithOptions:handler:]_block_invoke.420
- __76-[SMSafetyMonitorManager fetchReceiverSessionStatusForSessionID:completion:]_block_invoke.452
- __76-[SMSafetyMonitorManager stopMonitoringReceiverSessionStatusWithCompletion:]_block_invoke.457
- __76-[SMSafetyMonitorManager userRequestedCacheDownloadForSessionID:completion:]_block_invoke.460
- __78-[SMSafetyMonitorManager iMessageScheduledSendCancelFor:successful:withError:]_block_invoke.433
- __78-[SMSafetyMonitorManager respondToTriggerPromptForSessionID:response:handler:]_block_invoke.375
- __82-[SMSafetyMonitorManager promptDestinationAnomalyVerificationWithContext:handler:]_block_invoke.376
- __83-[SMSafetyMonitorManager estimateEtaToDestination:transportType:completionHandler:]_block_invoke.479
- __86-[SMSafetyMonitorManager iMessageScheduledSendScheduledFor:guid:successful:withError:]_block_invoke.432
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.381
- __block_literal_global.490
- __block_literal_global.494
- __block_literal_global.497
- __block_literal_global.584
- _objc_msgSend$initWithRequireEligibility:requireContact:requireNonBlockedContact:requireOnlyFavoritedHandles:requireOnlyPastSessionRecipients:

```
