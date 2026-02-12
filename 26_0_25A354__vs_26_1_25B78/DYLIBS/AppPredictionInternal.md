## AppPredictionInternal

> `/System/Library/PrivateFrameworks/AppPredictionInternal.framework/Versions/A/AppPredictionInternal`

```diff

-619.1.0.1.0
-  __TEXT.__text: 0x53b9a8
-  __TEXT.__auth_stubs: 0x4820
-  __TEXT.__objc_methlist: 0x38944
-  __TEXT.__const: 0x5778
-  __TEXT.__cstring: 0x5b734
-  __TEXT.__oslogstring: 0x3a469
-  __TEXT.__gcc_except_tab: 0x1138c
+619.10.0.0.0
+  __TEXT.__text: 0x53993c
+  __TEXT.__auth_stubs: 0x4830
+  __TEXT.__objc_methlist: 0x386f4
+  __TEXT.__const: 0x60e0
+  __TEXT.__cstring: 0x5b004
+  __TEXT.__oslogstring: 0x3a2b9
+  __TEXT.__gcc_except_tab: 0x1147c
   __TEXT.__dlopen_cstrs: 0x10a
   __TEXT.__ustring: 0x90
   __TEXT.__swift5_typeref: 0x1d21

   __TEXT.__swift5_assocty: 0x228
   __TEXT.__swift5_protos: 0x24
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__unwind_info: 0xf9e0
-  __TEXT.__eh_frame: 0x669c
-  __TEXT.__objc_classname: 0x8940
-  __TEXT.__objc_methname: 0xade1a
-  __TEXT.__objc_methtype: 0x17cc2
-  __TEXT.__objc_stubs: 0x4c8a0
-  __DATA_CONST.__got: 0x3c10
-  __DATA_CONST.__const: 0x4578
-  __DATA_CONST.__objc_classlist: 0x1f60
-  __DATA_CONST.__objc_catlist: 0x118
+  __TEXT.__unwind_info: 0xf960
+  __TEXT.__eh_frame: 0x66e4
+  __TEXT.__objc_classname: 0x88b3
+  __TEXT.__objc_methname: 0xada27
+  __TEXT.__objc_methtype: 0x17c49
+  __TEXT.__objc_stubs: 0x4c700
+  __DATA_CONST.__got: 0x3bb0
+  __DATA_CONST.__const: 0x4598
+  __DATA_CONST.__objc_classlist: 0x1f38
+  __DATA_CONST.__objc_catlist: 0x110
   __DATA_CONST.__objc_protolist: 0x4b0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1bc98
+  __DATA_CONST.__objc_selrefs: 0x1bc08
   __DATA_CONST.__objc_protorefs: 0xb0
-  __DATA_CONST.__objc_superrefs: 0x14b0
-  __DATA_CONST.__objc_arraydata: 0x13e0
-  __AUTH_CONST.__auth_got: 0x2428
+  __DATA_CONST.__objc_superrefs: 0x1490
+  __DATA_CONST.__objc_arraydata: 0x13b8
+  __AUTH_CONST.__auth_got: 0x2430
   __AUTH_CONST.__auth_ptr: 0x770
-  __AUTH_CONST.__const: 0x134c8
-  __AUTH_CONST.__cfstring: 0x3aac0
-  __AUTH_CONST.__objc_const: 0x82938
-  __AUTH_CONST.__objc_intobj: 0x3450
-  __AUTH_CONST.__objc_arrayobj: 0x1140
+  __AUTH_CONST.__const: 0x13558
+  __AUTH_CONST.__cfstring: 0x3a760
+  __AUTH_CONST.__objc_const: 0x82560
+  __AUTH_CONST.__objc_intobj: 0x33c0
+  __AUTH_CONST.__objc_arrayobj: 0x1128
   __AUTH_CONST.__objc_dictobj: 0x1b8
   __AUTH_CONST.__objc_floatobj: 0x30
-  __AUTH_CONST.__objc_doubleobj: 0x70
+  __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH.__objc_data: 0x4ea8
   __AUTH.__data: 0x1e40
-  __DATA.__objc_ivar: 0x4a2c
-  __DATA.__data: 0x3dc0
+  __DATA.__objc_ivar: 0x4a08
+  __DATA.__data: 0x4138
   __DATA.__bss: 0x3f90
   __DATA.__common: 0xb8
-  __DATA_DIRTY.__objc_data: 0xf700
-  __DATA_DIRTY.__data: 0x12c0
-  __DATA_DIRTY.__bss: 0x18a0
+  __DATA_DIRTY.__objc_data: 0xf570
+  __DATA_DIRTY.__data: 0xed8
+  __DATA_DIRTY.__bss: 0x1880
   __DATA_DIRTY.__common: 0x140
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 8A2DB456-8985-380A-A499-B91A9B08ABB4
-  Functions: 26738
-  Symbols:   53078
+  UUID: 6EB1AB14-8A50-3CFE-8104-13C17B320DCB
+  Functions: 26660
+  Symbols:   52942
   CStrings:  0
 
Symbols:
+ +[ATXMicrolocationVisitAnchor fetchAnchorOccurrencesBetweenStartDate:endDate:]
+ +[ATXMicrolocationVisitAnchor filterBlock]
+ +[ATXMicrolocationVisitDuetEvent mapVisitProbabilitiesByUUID:]
+ -[ATXAnchorModelInferenceEngine unregisterAnchorEventListenerForAnchor:].cold.3
+ -[ATXAnchorModelInferenceEngine unregisterAnchorEventListenerForAnchor:].cold.4
+ -[ATXAppFeaturizer evaluateFeaturesForApps:clipBundleIdsToRank:consumerSubType:intent:scoreLogger:context:featureCache:].cold.2
+ -[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:]
+ -[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:].cold.1
+ -[ATXAppLaunchMicroLocation _receivedNotificationOfNewMicroLocation:]
+ -[ATXAppLaunchMicroLocation _subscribeToMicroLocationEvents]
+ -[ATXAppLaunchMicroLocation dealloc]
+ -[ATXAppLaunchMicroLocation initWithMicroLocationStream:appInFocusStream:combinedIntentStream:directory:forTesting:]
+ -[ATXCandidateRelevanceModelServerCoordinator unregisterAnchorEventListenerForAnchor:].cold.3
+ -[ATXCandidateRelevanceModelServerCoordinator unregisterAnchorEventListenerForAnchor:].cold.4
+ -[ATXMicrolocationVisitDuetEvent initWithATXEvent:]
+ -[ATXMicrolocationVisitDuetEvent initWithATXEvent:].cold.1
+ -[ATXMicrolocationVisitDuetEvent initWithATXEvent:].cold.2
+ -[ATXModeEntityScorerServer rankedAppsForMode:options:reply:]
+ -[ATXModeEntityScorerServer rankedContactsForMode:options:reply:]
+ -[ATXModeEntityScorerServer rankedContactsForMode:options:reply:].cold.1
+ -[ATXModeEntityScorerServer rankedNotificationsForMode:options:reply:]
+ -[ATXModeEntityScorerServer rankedNotificationsForMode:options:reply:].cold.1
+ -[ATXModeMetricsLogUploader uploadNotificationLogsToCoreAnalyticsWithTask:contactStore:]
+ -[ATXModeMetricsLogUploader uploadNotificationLogsToCoreAnalyticsWithTask:contactStore:].cold.1
+ -[ATXNotificationAndSuggestionDatabase _makeNotificationTelemetryQueryResultFromDatabaseResult:queryTimeInterval:]
+ -[ATXNotificationManagementSettingsMetric .cxx_destruct]
+ -[ATXNotificationManagementSettingsMetric areHighlightsEnabled]
+ -[ATXNotificationManagementSettingsMetric areSummariesEnabled]
+ -[ATXNotificationManagementSettingsMetric setAreHighlightsEnabled:]
+ -[ATXNotificationManagementSettingsMetric setAreSummariesEnabled:]
+ -[ATXNotificationSettingsLogger _writeMetricsToTemporaryLocation:]
+ -[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withTask:]
+ -[ATXNotificationTelemetryLogger logNotificationMetricsWithBreakthroughFeaturesFromStartTimestamp:toEndTimestamp:withTelemetryQueryResult:withTask:]
+ -[ATXNotificationTelemetryLogger logNotificationMetricsWithTask:]
+ -[ATXNotificationTelemetryQueryResult queryTimeInterval]
+ -[ATXNotificationTelemetryQueryResult setQueryTimeInterval:]
+ -[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]
+ -[_ATXGlobals actionPredictionFirstStageBeamWidthMacOS]
+ -[_ATXInspectionClient triggerBackgroundJobWithIdentifier:configuration:completion:]
+ -[_ATXInspectionServer triggerBackgroundJobWithIdentifier:configuration:completion:]
+ OBJC_IVAR_$_ATXAnchorModelInferenceEngine._microLocationSchedulerToken
+ OBJC_IVAR_$_ATXAppLaunchMicroLocation._microLocationSchedulerToken
+ OBJC_IVAR_$_ATXAppLaunchMicroLocation._microLocationStream
+ OBJC_IVAR_$_ATXCandidateRelevanceModelServerCoordinator._microLocationSchedulerToken
+ OBJC_IVAR_$_ATXNotificationManagementSettingsMetric._areHighlightsEnabled
+ OBJC_IVAR_$_ATXNotificationManagementSettingsMetric._areSummariesEnabled
+ OBJC_IVAR_$_ATXNotificationTelemetryQueryResult._queryTimeInterval
+ OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._relevantShortcutsStreamScheduler
+ OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._relevantShortcutsStreamSink
+ OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._relevantShortcutsTombstoneScheduler
+ OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._relevantShortcutsTombstoneSink
+ OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._targetQueueForBiome
+ _OBJC_CLASS_$_ATXMicroLocationVisitEvent
+ _OBJC_CLASS_$_ATXMicroLocationVisitScheduler
+ _OBJC_CLASS_$_ATXMicroLocationVisitStream
+ _OBJC_CLASS_$_ATXRelevantShortcutsStream
+ _OBJC_CLASS_$_ATXSleepStream
+ __121-[ATXCandidateRelevanceModelDatasetGenerator initWithConfig:inferredModeStream:computedModeStream:pointOfInterestStream:]_block_invoke_3.141
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.40
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.40.cold.1
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.42
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.42.cold.1
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.49
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.49.cold.1
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.52
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.52.cold.1
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.56
+ __201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.cold.1
+ __34-[ATXAppLaunchMicroLocation train]_block_invoke.65
+ __34-[ATXAppLaunchMicroLocation train]_block_invoke.69
+ __34-[ATXAppLaunchMicroLocation train]_block_invoke.69.cold.1
+ __34-[ATXAppLaunchMicroLocation train]_block_invoke.78
+ __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.81
+ __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.81.cold.1
+ __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.88
+ __46-[ATXAppIntentMonitor _listenToActivityStream]_block_invoke.72
+ __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.101
+ __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.97
+ __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.97.cold.1
+ __63-[ATXSleepSuggestionServer listener:shouldAcceptNewConnection:]_block_invoke.55
+ __63-[ATXSleepSuggestionServer listener:shouldAcceptNewConnection:]_block_invoke.55.cold.1
+ __64-[ATXModeEntityScorerServer listener:shouldAcceptNewConnection:]_block_invoke.89
+ __64-[ATXModeEntityScorerServer listener:shouldAcceptNewConnection:]_block_invoke.89.cold.1
+ __66-[ATXAppLaunchMicroLocation tryLoadCorrelationMatricesImmediately]_block_invoke.84
+ __71-[ATXRSWidgetSuggestionProducer _pushSuggestionsToBlendingIfNecessary:]_block_invoke.88
+ __71-[ATXRSWidgetSuggestionProducer _pushSuggestionsToBlendingIfNecessary:]_block_invoke.88.cold.1
+ __74-[ATXCandidateRelevanceModelDatasetGenerator receiveDataPoint:completion:]_block_invoke.147
+ __79-[ATXCandidateRelevanceModelDatasetGenerator receiveDatasetSession:completion:]_block_invoke.150
+ __79-[ATXRSWidgetSuggestionProducer _candidatesFromRelevantShortcutsFromStartDate:]_block_invoke.78
+ __93-[ATXCandidateRelevanceModelDatasetGenerator receiveCandidateDataPoint:completion:candidate:]_block_invoke.155
+ __99-[ATXAppIntentMonitor processIntentDonationsDuringAppSessionForBundleId:startDate:endDate:globals:]_block_invoke.125
+ __OBJC_$_CLASS_METHODS_ATXMicrolocationVisitDuetEvent
+ __OBJC_$_INSTANCE_METHODS__DKEvent(ATXLocationVisitDuetEvent|ATXMode)
+ ___201-[ATXRSWidgetSuggestionProducer initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke
+ ___233-[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:]_block_invoke
+ ___39-[ATXSleepSuggestionServer queryEvents]_block_invoke
+ ___42+[ATXMicrolocationVisitAnchor filterBlock]_block_invoke
+ ___47-[ATXAppLaunchMicroLocation _getHistoricalData]_block_invoke
+ ___60-[ATXAppLaunchMicroLocation _subscribeToMicroLocationEvents]_block_invoke
+ ___61-[ATXModeEntityScorerServer rankedAppsForMode:options:reply:]_block_invoke
+ ___69-[ATXAppLaunchMicroLocation _receivedNotificationOfNewMicroLocation:]_block_invoke
+ ___70-[ATXAnchorModelInferenceEngine registerAnchorEventListenerForAnchor:]_block_invoke
+ ___78+[ATXMicrolocationVisitAnchor fetchAnchorOccurrencesBetweenStartDate:endDate:]_block_invoke
+ ___84-[ATXMicrolocationVisitDuetEvent initWithCurrentContextStoreValuesWithTwoHourLimit:]_block_invoke
+ ___84-[ATXMicrolocationVisitDuetEvent initWithCurrentContextStoreValuesWithTwoHourLimit:]_block_invoke_2
+ ___84-[_ATXInspectionClient triggerBackgroundJobWithIdentifier:configuration:completion:]_block_invoke
+ ___89-[ATXCandidateRelevanceModelServerCoordinator registerAnchorEventNotificationsForAnchor:]_block_invoke
+ ___95-[ATXMicrolocationVisitDuetDataProvider fetchEventsBetweenStartDate:andEndDate:withPredicates:]_block_invoke
+ ___95-[ATXMicrolocationVisitDuetDataProvider fetchEventsBetweenStartDate:andEndDate:withPredicates:]_block_invoke_2
+ ___99-[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withTask:]_block_invoke
+ ___99-[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withTask:]_block_invoke_2
+ ___block_descriptor_32_e36_B16?0"ATXMicroLocationVisitEvent"8l
+ ___block_descriptor_40_e8_32r_e36_B16?0"ATXMicroLocationVisitEvent"8l
+ ___block_descriptor_40_e8_32s_e27_v24?0"ATXSleepEvent"8^B16l
+ ___block_descriptor_40_e8_32s_e36_B16?0"ATXMicroLocationVisitEvent"8l
+ ___block_descriptor_40_e8_32w_e36_v16?0"ATXMicroLocationVisitEvent"8l
+ ___block_descriptor_48_e8_32s40s_e35_B16?0"ATXRelevantShortcutsEvent"8l
+ ___block_descriptor_56_e8_32s40s_e49_{_PASDBIterAction_=B}16?0"_PASSqliteStatement"8l
+ ___block_descriptor_80_e8_32s40s_e5_v8?0l
+ ___registerForNotificationMetricsBGSTJob_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.144
+ __block_literal_global.172
+ __block_literal_global.412
+ __block_literal_global.516
+ __block_literal_global.520
+ __block_literal_global.531
+ __block_literal_global.533
+ __block_literal_global.544
+ __block_literal_global.547
+ __block_literal_global.561
+ __block_literal_global.564
+ __block_literal_global.571
+ __block_literal_global.580
+ __block_literal_global.584
+ __block_literal_global.590
+ __block_literal_global.596
+ __block_literal_global.599
+ __block_literal_global.603
+ __block_literal_global.606
+ __block_literal_global.609
+ __block_literal_global.612
+ __block_literal_global.626
+ __block_literal_global.629
+ __block_literal_global.633
+ __block_literal_global.643
+ __block_literal_global.646
+ __block_literal_global.650
+ __block_literal_global.655
+ __registerForControlsUpdateCTSJob_block_invoke.656
+ __registerForNotificationAndSuggestionDatastorePruning_block_invoke.615
+ _microLocationEventFromATXMicroLocationVisitEvent
+ _objc_msgSend$RelevantShortcuts
+ _objc_msgSend$_makeNotificationTelemetryQueryResultFromDatabaseResult:queryTimeInterval:
+ _objc_msgSend$_receivedNotificationOfNewMicroLocation:
+ _objc_msgSend$_subscribeToMicroLocationEvents
+ _objc_msgSend$_writeMetricsToTemporaryLocation:
+ _objc_msgSend$actionPredictionFirstStageBeamWidthMacOS
+ _objc_msgSend$areHighlightsEnabled
+ _objc_msgSend$areSummariesEnabled
+ _objc_msgSend$enumerateEventsFromStartDate:endDate:limit:block:
+ _objc_msgSend$enumerateMicroLocationVisitEventsFromStartDate:endDate:filterBlock:limit:ascending:block:
+ _objc_msgSend$enumerateSleepEventsFromStartDate:endDate:limit:block:
+ _objc_msgSend$handleAnchorEventForMicrolocationVisitAnchor
+ _objc_msgSend$handleMicrolocationVisitNotification
+ _objc_msgSend$initForTestingWithIdentifier:configuration:
+ _objc_msgSend$initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:
+ _objc_msgSend$initWithDescriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:
+ _objc_msgSend$initWithMicroLocationStream:appInFocusStream:combinedIntentStream:directory:forTesting:
+ _objc_msgSend$logNotificationMetricsFromStartTimestamp:toEndTimestamp:withTask:
+ _objc_msgSend$logNotificationMetricsWithBreakthroughFeaturesFromStartTimestamp:toEndTimestamp:withTelemetryQueryResult:withTask:
+ _objc_msgSend$logNotificationMetricsWithTask:
+ _objc_msgSend$logNotificationSettingsMetrics
+ _objc_msgSend$mapVisitProbabilitiesByUUID:
+ _objc_msgSend$maxProbability
+ _objc_msgSend$maxProbabilityMicroLocationIdentifier
+ _objc_msgSend$microLocationIdentifier
+ _objc_msgSend$mostRecentMicroLocationWithinSeconds:
+ _objc_msgSend$probability
+ _objc_msgSend$queryTimeInterval
+ _objc_msgSend$relevantShortcut
+ _objc_msgSend$resultStatusForJob
+ _objc_msgSend$setAreHighlightsEnabled:
+ _objc_msgSend$setAreSummariesEnabled:
+ _objc_msgSend$setQueryTimeInterval:
+ _objc_msgSend$sleepStartTime
+ _objc_msgSend$subscribeWithCallback:
+ _objc_msgSend$subscribeWithCallback:onQueue:
+ _objc_msgSend$temporaryPathForTesting
+ _objc_msgSend$tombstoneDSLPublisherWithUseCase:
+ _objc_msgSend$triggerBackgroundJobWithIdentifier:configuration:completion:
+ _objc_msgSend$unSubscribeWithToken:
+ _objc_msgSend$uploadNotificationLogsToCoreAnalyticsWithTask:contactStore:
+ _objc_msgSend$wakeUpTime
+ replacementContainerBundleIdForDonationBundleId:._pasOnceToken40
- +[ATXAppClipUsageDuetDataProvider supportedCoreDuetStream]
- +[ATXAppIntentDuetDataProvider supportedCoreDuetStream]
- +[ATXAppLaunchDuetDataProvider supportedCoreDuetStream]
- +[ATXAudioDuetDataProvider supportedCoreDuetStream]
- +[ATXBluetoothDuetDataProvider supportedCoreDuetStream]
- +[ATXCarPlayDuetDataProvider supportedCoreDuetStream]
- +[ATXChargerPluggedInDuetDataProvider supportedCoreDuetStream]
- +[ATXDuetDataProvider atxHelperStreamTypeToATXEventStream:]
- +[ATXDuetDataProvider atxHelperStreamTypeToATXEventStream:].cold.1
- +[ATXDuetDataProvider supportedCoreDuetStream]
- +[ATXDuetKnowledgeStoreManager sharedInstance]
- +[ATXLocationVisitDuetDataProvider supportedCoreDuetStream]
- +[ATXMicrolocationVisitDuetDataProvider supportedCoreDuetStream]
- +[ATXNowPlayingDuetDataProvider supportedCoreDuetStream]
- +[ATXPOICategoryVisitDuetDataProvider supportedCoreDuetStream]
- +[ATXScreenLockStateDuetDataProvider supportedCoreDuetStream]
- +[ATXTripDuetDataProvider supportedCoreDuetStream]
- +[_ATXDuetHelper sharedInstance]
- +[_ATXDuetHelper sharedInstance].cold.1
- -[ATXActionDonationToPETLogger .cxx_destruct]
- -[ATXActionDonationToPETLogger abGroup]
- -[ATXActionDonationToPETLogger actionTypeIsActivity:]
- -[ATXActionDonationToPETLogger initWithDataStore:intentStream:activityStream:currentDate:tracker:]
- -[ATXActionDonationToPETLogger init]
- -[ATXActionDonationToPETLogger logActionDonationMetricsToPET]
- -[ATXActionDonationToPETLogger logDonationCountWithAlogEventCount:forIntents:]
- -[ATXActionDonationToPETLogger logDonationRatioWithDuetEventCount:alogEventCount:forIntents:]
- -[ATXActionDonationToPETLogger setabGroup:]
- -[ATXAppClipUsageDuetEvent initWithDKEvent:]
- -[ATXAppIntentDuetEvent initWithDKEvent:]
- -[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:duetHelper:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:]
- -[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:duetHelper:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:].cold.1
- -[ATXAppLaunchDuetEvent initWithDKEvent:]
- -[ATXAppLaunchDuetEvent initWithDKEvent:].cold.1
- -[ATXAppLaunchMicroLocation _receivedNotificationOfNewMicroLocation]
- -[ATXAppLaunchMicroLocation _subscribeToDKInsertionEvents]
- -[ATXAppLaunchMicroLocation initWithDuetHelper:appInFocusStream:combinedIntentStream:directory:forTesting:]
- -[ATXAudioDuetEvent initWithDKEvent:]
- -[ATXBluetoothDuetEvent initWithDKEvent:]
- -[ATXBluetoothDuetEvent initWithDKEvent:].cold.1
- -[ATXCarPlayDuetEvent initWithDKEvent:]
- -[ATXChargerPluggedInDuetEvent initWithDKEvent:]
- -[ATXChargerPluggedInDuetEvent initWithDKEvent:].cold.1
- -[ATXDuetCallbackGuardedData .cxx_destruct]
- -[ATXDuetDataProvider assertValidDuetStream]
- -[ATXDuetDataProvider assertValidDuetStream].cold.1
- -[ATXDuetDataProvider assertValidDuetStream].cold.2
- -[ATXDuetDataProvider assertValidDuetStream].cold.3
- -[ATXDuetDataProvider assertValidDuetStream].cold.4
- -[ATXDuetDataProvider assertValidDuetStream].cold.5
- -[ATXDuetDataProvider assertValidDuetStream].cold.6
- -[ATXDuetDataProvider assertValidDuetStream].cold.7
- -[ATXDuetDataProvider assertValidDuetStream].cold.8
- -[ATXDuetDataProvider assertValidDuetStream].cold.9
- -[ATXDuetDataProvider fetchEventIdentifierCountsBetweenStartDate:andEndDate:withPredicates:]
- -[ATXDuetDataProvider fetchEventIdentifierCountsBetweenStartDate:andEndDate:withPredicates:dateBuckets:]
- -[ATXDuetDataProvider filteredEventsWithPredicate:]
- -[ATXDuetDataProvider getUniqueValuesForPropertyKey:]
- -[ATXDuetDataProvider tagEventsWithLocationsFromLocationVisitsArray:]
- -[ATXDuetEvent initWithDKEvent:]
- -[ATXDuetEvent initWithDKEvent:].cold.1
- -[ATXDuetGuardedRootOfAppData .cxx_destruct]
- -[ATXDuetKnowledgeStoreManager .cxx_destruct]
- -[ATXDuetKnowledgeStoreManager _clear]
- -[ATXDuetKnowledgeStoreManager _handleMemoryPressure]
- -[ATXDuetKnowledgeStoreManager dealloc]
- -[ATXDuetKnowledgeStoreManager init]
- -[ATXDuetKnowledgeStoreManager runBlock:]
- -[ATXDuetKnowledgeStoreManager saveEventsAsynchronously:responseQueue:completion:]
- -[ATXMicrolocationVisitDuetDataProvider adjustDatesForMicrolocationEvents:]
- -[ATXMicrolocationVisitDuetEvent initWithCurrentContextStoreValuesWithTwoHourLimit:].cold.1
- -[ATXMicrolocationVisitDuetEvent initWithDKEvent:]
- -[ATXMicrolocationVisitDuetEvent initWithDKEvent:].cold.1
- -[ATXMicrolocationVisitDuetEvent initWithDKEvent:].cold.2
- -[ATXMicrolocationVisitDuetEvent initWithDKEvent:].cold.3
- -[ATXMicrolocationVisitDuetEvent initWithDKEvent:].cold.4
- -[ATXNotificationSettingsLogger logNotificationSettingsMetricsWithXPCActivity:]
- -[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withXPCActivity:]
- -[ATXNotificationTelemetryLogger logNotificationMetricsWithBreakthroughFeaturesFromStartTimestamp:toEndTimestamp:withTelemetryQueryResult:withXPCActivity:]
- -[ATXNotificationTelemetryLogger logNotificationMetricsWithXPCActivity:]
- -[ATXNowPlayingDuetEvent initWithDKEvent:]
- -[ATXNowPlayingDuetEvent initWithDKEvent:].cold.1
- -[ATXProactiveSuggestionFeedbackMetricsLogger(iOS) bookmarkURLPathForConsumerSubType:]
- -[ATXProactiveSuggestionFeedbackMetricsLogger(iOS) logMetricsForiOSUIFeedbackQueries]
- -[ATXRSWidgetSuggestionProducer initWithDuetHelper:descriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]
- -[ATXScreenLockStateDuetEvent initWithDKEvent:]
- -[ATXScreenLockStateDuetEvent initWithDKEvent:].cold.1
- -[ATXSleepSuggestionServer queryEvents].cold.1
- -[_ATXDuetHelper .cxx_destruct]
- -[_ATXDuetHelper _countDuetStream:startDate:endDate:otherPredicates:limit:]
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:creationDateStart:creationDateEnd:otherPredicates:limit:ascending:block:]
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:creationDateStart:creationDateEnd:otherPredicates:limit:batchSize:ascending:block:]
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:creationDateStart:creationDateEnd:otherPredicates:limit:batchSize:ascending:block:].cold.1
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:ascending:block:]
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:batchSize:ascending:block:]
- -[_ATXDuetHelper _enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:batchSize:ascending:block:].cold.1
- -[_ATXDuetHelper _queryDuetStream:startDate:endDate:otherPredicates:limit:]
- -[_ATXDuetHelper _queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:]
- -[_ATXDuetHelper _queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:].cold.1
- -[_ATXDuetHelper _queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:].cold.2
- -[_ATXDuetHelper _queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:]
- -[_ATXDuetHelper _queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:].cold.1
- -[_ATXDuetHelper _queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:].cold.2
- -[_ATXDuetHelper enumerateRelevantShortcutsAndBundleIdsBetweenStartDate:endDate:limit:block:]
- -[_ATXDuetHelper getMicroLocationsFromLastMonth]
- -[_ATXDuetHelper getMostRecentMicroLocation]
- -[_ATXDuetHelper getScreenTransitionsBetweenStartDate:endDate:]
- -[_ATXDuetHelper init]
- -[_DKEvent(ATX) atx_efficientRelevantShortcut]
- -[_DKEvent(ATX) atx_efficientRelevantShortcut].cold.1
- -[_DKEvent(ATX) atx_efficientRelevantShortcut].cold.2
- OBJC_IVAR_$_ATXActionDonationToPETLogger._abGroup
- OBJC_IVAR_$_ATXActionDonationToPETLogger._activityStream
- OBJC_IVAR_$_ATXActionDonationToPETLogger._currentDate
- OBJC_IVAR_$_ATXActionDonationToPETLogger._dataStore
- OBJC_IVAR_$_ATXActionDonationToPETLogger._intentStream
- OBJC_IVAR_$_ATXActionDonationToPETLogger._tracker
- OBJC_IVAR_$_ATXAppIntentMonitor._duetHelper
- OBJC_IVAR_$_ATXAppLaunchMicroLocation._duetHelper
- OBJC_IVAR_$_ATXDuetCallbackGuardedData._deletionHandlers
- OBJC_IVAR_$_ATXDuetCallbackGuardedData.nextRegistrationToken
- OBJC_IVAR_$_ATXDuetGuardedRootOfAppData._rootOfAppData
- OBJC_IVAR_$_ATXDuetGuardedRootOfAppData._rootOfAppDataUpdateTime
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._expirationSource
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._lastUsedDate
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._pressureSource
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._previousPressure
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._queue
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._savingStore
- OBJC_IVAR_$_ATXDuetKnowledgeStoreManager._store
- OBJC_IVAR_$_ATXRSWidgetSuggestionProducer._duetHelper
- OBJC_IVAR_$__ATXDuetHelper._rootOfAppDataLock
- _OBJC_CLASS_$_ATXActionDonationToPETLogger
- _OBJC_CLASS_$_ATXDuetCallbackGuardedData
- _OBJC_CLASS_$_ATXDuetGuardedRootOfAppData
- _OBJC_CLASS_$_ATXDuetKnowledgeStoreManager
- _OBJC_CLASS_$_ATXProactiveSuggestionFeedbackMetricsLogger
- _OBJC_CLASS_$_INRelevantShortcut
- _OBJC_CLASS_$__ATXDuetHelper
- _OBJC_CLASS_$__DKEventQuery
- _OBJC_CLASS_$__DKMicroLocationMetadataKey
- _OBJC_CLASS_$__DKRelevantShortcutMetadataKey
- _OBJC_CLASS_$__DKSystemEventStreams
- _OBJC_METACLASS_$_ATXActionDonationToPETLogger
- _OBJC_METACLASS_$_ATXDuetCallbackGuardedData
- _OBJC_METACLASS_$_ATXDuetGuardedRootOfAppData
- _OBJC_METACLASS_$_ATXDuetKnowledgeStoreManager
- _OBJC_METACLASS_$__ATXDuetHelper
- __101-[_ATXDuetHelper _queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:]_block_invoke.cold.1
- __117-[_ATXDuetHelper _queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:]_block_invoke.cold.1
- __121-[ATXCandidateRelevanceModelDatasetGenerator initWithConfig:inferredModeStream:computedModeStream:pointOfInterestStream:]_block_invoke.145
- __212-[ATXRSWidgetSuggestionProducer initWithDuetHelper:descriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.41
- __212-[ATXRSWidgetSuggestionProducer initWithDuetHelper:descriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke.cold.1
- __34-[ATXAppLaunchMicroLocation train]_block_invoke.67
- __34-[ATXAppLaunchMicroLocation train]_block_invoke.71
- __34-[ATXAppLaunchMicroLocation train]_block_invoke.71.cold.1
- __34-[ATXAppLaunchMicroLocation train]_block_invoke.80
- __41-[ATXDuetKnowledgeStoreManager runBlock:]_block_invoke.7
- __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.82
- __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.82.cold.1
- __44-[ATXAppIntentMonitor _listenToIntentStream]_block_invoke.89
- __46-[ATXAppIntentMonitor _listenToActivityStream]_block_invoke.73
- __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.102
- __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.98
- __48-[ATXAppIntentMonitor _listenToLinkActionStream]_block_invoke.98.cold.1
- __63-[ATXSleepSuggestionServer listener:shouldAcceptNewConnection:]_block_invoke.61
- __63-[ATXSleepSuggestionServer listener:shouldAcceptNewConnection:]_block_invoke.61.cold.1
- __64-[ATXModeEntityScorerServer listener:shouldAcceptNewConnection:]_block_invoke.83
- __64-[ATXModeEntityScorerServer listener:shouldAcceptNewConnection:]_block_invoke.83.cold.1
- __66-[ATXAppLaunchMicroLocation tryLoadCorrelationMatricesImmediately]_block_invoke.86
- __71-[ATXRSWidgetSuggestionProducer _pushSuggestionsToBlendingIfNecessary:]_block_invoke.70
- __71-[ATXRSWidgetSuggestionProducer _pushSuggestionsToBlendingIfNecessary:]_block_invoke.70.cold.1
- __74-[ATXCandidateRelevanceModelDatasetGenerator receiveDataPoint:completion:]_block_invoke.151
- __79-[ATXCandidateRelevanceModelDatasetGenerator receiveDatasetSession:completion:]_block_invoke.154
- __79-[ATXRSWidgetSuggestionProducer _candidatesFromRelevantShortcutsFromStartDate:]_block_invoke.62
- __93-[ATXCandidateRelevanceModelDatasetGenerator receiveCandidateDataPoint:completion:candidate:]_block_invoke.159
- __99-[ATXAppIntentMonitor processIntentDonationsDuringAppSessionForBundleId:startDate:endDate:globals:]_block_invoke.126
- __DKKnowledgeStorageDidInsertEventsNotification
- __DKKnowledgeStorageDidInsertLocalEventsNotification
- __DKKnowledgeStorageDidTombstoneEventsNotification
- __OBJC_$_CATEGORY_ATXProactiveSuggestionFeedbackMetricsLogger_$_iOS
- __OBJC_$_CATEGORY_INSTANCE_METHODS_ATXProactiveSuggestionFeedbackMetricsLogger_$_iOS
- __OBJC_$_CLASS_METHODS_ATXDuetKnowledgeStoreManager
- __OBJC_$_CLASS_METHODS__ATXDuetHelper
- __OBJC_$_INSTANCE_METHODS_ATXActionDonationToPETLogger
- __OBJC_$_INSTANCE_METHODS_ATXDuetCallbackGuardedData
- __OBJC_$_INSTANCE_METHODS_ATXDuetGuardedRootOfAppData
- __OBJC_$_INSTANCE_METHODS_ATXDuetKnowledgeStoreManager
- __OBJC_$_INSTANCE_METHODS__ATXDuetHelper
- __OBJC_$_INSTANCE_METHODS__DKEvent(ATXLocationVisitDuetEvent|ATX|ATXMode)
- __OBJC_$_INSTANCE_VARIABLES_ATXActionDonationToPETLogger
- __OBJC_$_INSTANCE_VARIABLES_ATXDuetCallbackGuardedData
- __OBJC_$_INSTANCE_VARIABLES_ATXDuetGuardedRootOfAppData
- __OBJC_$_INSTANCE_VARIABLES_ATXDuetKnowledgeStoreManager
- __OBJC_$_INSTANCE_VARIABLES__ATXDuetHelper
- __OBJC_CLASS_RO_$_ATXActionDonationToPETLogger
- __OBJC_CLASS_RO_$_ATXDuetCallbackGuardedData
- __OBJC_CLASS_RO_$_ATXDuetGuardedRootOfAppData
- __OBJC_CLASS_RO_$_ATXDuetKnowledgeStoreManager
- __OBJC_CLASS_RO_$__ATXDuetHelper
- __OBJC_METACLASS_RO_$_ATXActionDonationToPETLogger
- __OBJC_METACLASS_RO_$_ATXDuetCallbackGuardedData
- __OBJC_METACLASS_RO_$_ATXDuetGuardedRootOfAppData
- __OBJC_METACLASS_RO_$_ATXDuetKnowledgeStoreManager
- __OBJC_METACLASS_RO_$__ATXDuetHelper
- ___101-[_ATXDuetHelper _queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:]_block_invoke
- ___104-[ATXDuetDataProvider fetchEventIdentifierCountsBetweenStartDate:andEndDate:withPredicates:dateBuckets:]_block_invoke
- ___106-[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withXPCActivity:]_block_invoke
- ___106-[ATXNotificationTelemetryLogger logNotificationMetricsFromStartTimestamp:toEndTimestamp:withXPCActivity:]_block_invoke_2
- ___117-[_ATXDuetHelper _queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:]_block_invoke
- ___212-[ATXRSWidgetSuggestionProducer initWithDuetHelper:descriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:]_block_invoke
- ___244-[ATXAppIntentMonitor initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:duetHelper:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:]_block_invoke
- ___32+[_ATXDuetHelper sharedInstance]_block_invoke
- ___41-[ATXDuetKnowledgeStoreManager runBlock:]_block_invoke
- ___41-[ATXDuetKnowledgeStoreManager runBlock:]_block_invoke_2
- ___46+[ATXDuetKnowledgeStoreManager sharedInstance]_block_invoke
- ___48-[_ATXDuetHelper getMicroLocationsFromLastMonth]_block_invoke
- ___53-[ATXDuetKnowledgeStoreManager _handleMemoryPressure]_block_invoke
- ___61-[ATXActionDonationToPETLogger logActionDonationMetricsToPET]_block_invoke
- ___63-[_ATXDuetHelper getScreenTransitionsBetweenStartDate:endDate:]_block_invoke
- ___68-[ATXAppLaunchMicroLocation _receivedNotificationOfNewMicroLocation]_block_invoke
- ___75-[ATXMicrolocationVisitDuetDataProvider adjustDatesForMicrolocationEvents:]_block_invoke
- ___75-[_ATXDuetHelper _countDuetStream:startDate:endDate:otherPredicates:limit:]_block_invoke
- ___75-[_ATXDuetHelper _queryDuetStream:startDate:endDate:otherPredicates:limit:]_block_invoke
- ___82-[ATXDuetKnowledgeStoreManager saveEventsAsynchronously:responseQueue:completion:]_block_invoke
- ___92-[ATXDuetDataProvider fetchEventIdentifierCountsBetweenStartDate:andEndDate:withPredicates:]_block_invoke
- ___93-[ATXDuetDataProvider fetchEventsBetweenStartDate:andEndDate:withPredicates:limit:ascending:]_block_invoke
- ___block_descriptor_40_e8_32r_e17_v16?0"NSArray"8l
- ___block_descriptor_48_e8_32s40r_e47_v32?0"ATXMicrolocationVisitDuetEvent"8Q16^B24l
- ___block_descriptor_48_e8_32s40s_e41_v24?0"INRelevantShortcut"8"NSString"16l
- ___block_descriptor_56_e8_32s40r48r_e32_B32?0q8"NSString"16"NSDate"24l
- ___block_descriptor_72_e8_32s40s_e5_v8?0l
- ___block_descriptor_73_e8_32s40s48r_e32_v16?0"<_DKKnowledgeQuerying>"8l
- ___registerForFeedbackMetricsLoggingCTSJob_block_invoke
- ___registerForPeriodicLogUploadCTSJob_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.148
- __block_literal_global.164
- __block_literal_global.517
- __block_literal_global.522
- __block_literal_global.537
- __block_literal_global.545
- __block_literal_global.553
- __block_literal_global.562
- __block_literal_global.570
- __block_literal_global.573
- __block_literal_global.582
- __block_literal_global.585
- __block_literal_global.588
- __block_literal_global.591
- __block_literal_global.595
- __block_literal_global.60
- __block_literal_global.601
- __block_literal_global.607
- __block_literal_global.610
- __block_literal_global.614
- __block_literal_global.628
- __block_literal_global.631
- __block_literal_global.634
- __block_literal_global.644
- __block_literal_global.648
- __block_literal_global.651
- __block_literal_global.654
- __block_literal_global.657
- __block_literal_global.663
- __block_literal_global.82
- __block_literal_global.85
- __dispatch_source_type_memorypressure
- __registerForControlsUpdateCTSJob_block_invoke.664
- __registerForNotificationAndSuggestionDatastorePruning_block_invoke.626
- _dispatch_source_get_data
- _enumerateBatchesInDuetStream:creationDateStart:creationDateEnd:otherPredicates:limit:batchSize:ascending:block:.duetLock
- _enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:batchSize:ascending:block:.duetLock
- _kATXDuetHelperBatchSize
- _kATXDuetHelperTrainingJobBatchSize
- _microLocationEventFromDK
- _objc_msgSend$_clear
- _objc_msgSend$_enumerateBatchesInDuetStream:creationDateStart:creationDateEnd:otherPredicates:limit:batchSize:ascending:block:
- _objc_msgSend$_enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:ascending:block:
- _objc_msgSend$_enumerateBatchesInDuetStream:startDate:endDate:otherPredicates:limit:batchSize:ascending:block:
- _objc_msgSend$_handleMemoryPressure
- _objc_msgSend$_queryDuetStream:startDate:endDate:otherPredicates:limit:
- _objc_msgSend$_queryDuetStreamUnbatched:creationDateStart:creationDateEnd:ascending:otherPredicates:limit:offset:
- _objc_msgSend$_queryDuetStreamUnbatched:startDate:endDate:ascending:otherPredicates:limit:offset:
- _objc_msgSend$_subscribeToDKInsertionEvents
- _objc_msgSend$actionPredictionFirstStageBeamWidth
- _objc_msgSend$actionTypeIsActivity:
- _objc_msgSend$appInFocusStream
- _objc_msgSend$appRelevantShortcutsStream
- _objc_msgSend$assertValidDuetStream
- _objc_msgSend$atxHelperStreamTypeToATXEventStream:
- _objc_msgSend$atx_efficientRelevantShortcut
- _objc_msgSend$bookmarkURLPathForConsumerSubType:
- _objc_msgSend$displayIsBacklit
- _objc_msgSend$duetStream
- _objc_msgSend$enumerateActionTypesOlderThan:block:
- _objc_msgSend$enumerateRelevantShortcutsAndBundleIdsBetweenStartDate:endDate:limit:block:
- _objc_msgSend$eventQueryWithPredicate:eventStreams:offset:limit:sortDescriptors:
- _objc_msgSend$eventStreams
- _objc_msgSend$executeQuery:error:
- _objc_msgSend$flushCountedPredictionUpdatesToLogger
- _objc_msgSend$getMicroLocationsFromLastMonth
- _objc_msgSend$getMostRecentMicroLocation
- _objc_msgSend$initWithATXStream:
- _objc_msgSend$initWithAppLaunchHistogramManager:appInfoManager:appActionLaunchSequenceManager:duetHelper:intentStream:activityStream:menuItemStream:toolKitActionStream:dataStore:predictionContextBuilder:userDefaults:safariIntentFilter:
- _objc_msgSend$initWithDKEvent:
- _objc_msgSend$initWithDataStore:intentStream:activityStream:currentDate:tracker:
- _objc_msgSend$initWithDuetHelper:appInFocusStream:combinedIntentStream:directory:forTesting:
- _objc_msgSend$initWithDuetHelper:descriptorCache:relevanceMonitor:filter:abuseGuard:featurizer:featureWeights:ranker:confidenceMapper:suggestionReceiver:metadataProvider:widgetRelevanceService:
- _objc_msgSend$initWithDuetStream:
- _objc_msgSend$initWithHyperParameters:
- _objc_msgSend$logActionDonationMetricsToPET
- _objc_msgSend$logCountedAppLaunchesToEventTracker
- _objc_msgSend$logDonationCountWithAlogEventCount:forIntents:
- _objc_msgSend$logDonationRatioWithDuetEventCount:alogEventCount:forIntents:
- _objc_msgSend$logMetricsForiOSUIFeedbackQueries
- _objc_msgSend$logMetricsWithUIFeedbackQuery:
- _objc_msgSend$logNotificationMetricsFromStartTimestamp:toEndTimestamp:withXPCActivity:
- _objc_msgSend$logNotificationMetricsWithBreakthroughFeaturesFromStartTimestamp:toEndTimestamp:withTelemetryQueryResult:withXPCActivity:
- _objc_msgSend$logNotificationMetricsWithXPCActivity:
- _objc_msgSend$logNotificationSettingsMetricsWithXPCActivity:
- _objc_msgSend$microLocationVisitStream
- _objc_msgSend$numberOfActivityEventsBetweenStartDate:endDate:
- _objc_msgSend$numberOfIntentEventsBetweenStartDate:endDate:
- _objc_msgSend$predicateForEventsWithIntegerValue:
- _objc_msgSend$runBlock:
- _objc_msgSend$saveObjects:responseQueue:withCompletion:
- _objc_msgSend$serializedRelevantShortcut
- _objc_msgSend$setExecuteConcurrently:
- _objc_msgSend$supportedCoreDuetStream
- _objc_msgSend$userIsFirstBacklightOnAfterWakeup
- replacementContainerBundleIdForDonationBundleId:._pasOnceToken34
- sharedInstance._pasOnceToken9

```
