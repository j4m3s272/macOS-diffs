## libcoreroutine.dylib

> `/usr/lib/libcoreroutine.dylib`

```diff

-1071.0.1.0.0
-  __TEXT.__text: 0x621c08
-  __TEXT.__auth_stubs: 0x1b60
-  __TEXT.__objc_methlist: 0x2e720
-  __TEXT.__const: 0x44e8
+1072.0.6.0.0
+  __TEXT.__text: 0x63c65c
+  __TEXT.__auth_stubs: 0x1b50
+  __TEXT.__objc_methlist: 0x2ea58
+  __TEXT.__const: 0x4488
   __TEXT.__dlopen_cstrs: 0xb2
   __TEXT.__swift5_typeref: 0x16d
-  __TEXT.__oslogstring: 0x6cbf2
-  __TEXT.__cstring: 0x40b9d
+  __TEXT.__oslogstring: 0x6db59
+  __TEXT.__cstring: 0x40ebc
   __TEXT.__swift5_capture: 0x7c
   __TEXT.__swift_as_entry: 0x18
   __TEXT.__swift_as_ret: 0x1c
-  __TEXT.__gcc_except_tab: 0x220d4
+  __TEXT.__gcc_except_tab: 0x22294
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0xcf18
-  __TEXT.__eh_frame: 0x390
-  __TEXT.__objc_classname: 0x555f
-  __TEXT.__objc_methname: 0x8946a
-  __TEXT.__objc_methtype: 0xc393
-  __TEXT.__objc_stubs: 0x4ec00
-  __DATA_CONST.__got: 0x2c88
-  __DATA_CONST.__const: 0x3138
-  __DATA_CONST.__objc_classlist: 0x14a8
+  __TEXT.__unwind_info: 0xf1a8
+  __TEXT.__eh_frame: 0x348
+  __TEXT.__objc_classname: 0x5623
+  __TEXT.__objc_methname: 0x8a47e
+  __TEXT.__objc_methtype: 0xc552
+  __TEXT.__objc_stubs: 0x4fb40
+  __DATA_CONST.__got: 0x2cb0
+  __DATA_CONST.__const: 0x3168
+  __DATA_CONST.__objc_classlist: 0x14c0
   __DATA_CONST.__objc_catlist: 0x378
-  __DATA_CONST.__objc_protolist: 0x318
+  __DATA_CONST.__objc_protolist: 0x320
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x179d8
+  __DATA_CONST.__objc_selrefs: 0x17da0
   __DATA_CONST.__objc_protorefs: 0x128
-  __DATA_CONST.__objc_superrefs: 0x10d0
+  __DATA_CONST.__objc_superrefs: 0x10e0
   __DATA_CONST.__objc_arraydata: 0x2a58
-  __AUTH_CONST.__auth_got: 0xdc0
+  __AUTH_CONST.__auth_got: 0xdb8
   __AUTH_CONST.__auth_ptr: 0x80
-  __AUTH_CONST.__const: 0xe5f0
-  __AUTH_CONST.__cfstring: 0x254c0
-  __AUTH_CONST.__objc_const: 0x4e110
+  __AUTH_CONST.__const: 0xe680
+  __AUTH_CONST.__cfstring: 0x25620
+  __AUTH_CONST.__objc_const: 0x4e820
   __AUTH_CONST.__objc_intobj: 0x4518
   __AUTH_CONST.__objc_arrayobj: 0xdf8
   __AUTH_CONST.__objc_doubleobj: 0xb10
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x2350
-  __DATA.__objc_ivar: 0x24d8
-  __DATA.__data: 0x2928
+  __AUTH.__objc_data: 0x22b0
+  __DATA.__objc_ivar: 0x24e4
+  __DATA.__data: 0x2988
   __DATA.__bss: 0x60
-  __DATA_DIRTY.__objc_ivar: 0x104c
-  __DATA_DIRTY.__objc_data: 0xab40
+  __DATA_DIRTY.__objc_ivar: 0x1064
+  __DATA_DIRTY.__objc_data: 0xacd0
   __DATA_DIRTY.__data: 0x588
   __DATA_DIRTY.__bss: 0x178
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /System/Library/PrivateFrameworks/IMCore.framework/Versions/A/IMCore
   - /System/Library/PrivateFrameworks/IMFoundation.framework/Versions/A/IMFoundation
   - /System/Library/PrivateFrameworks/IMSharedUtilities.framework/Versions/A/IMSharedUtilities
+  - /System/Library/PrivateFrameworks/MallocStackLogging.framework/Versions/A/MallocStackLogging
   - /System/Library/PrivateFrameworks/MapsSync.framework/Versions/A/MapsSync
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
   - /System/Library/PrivateFrameworks/OSAnalytics.framework/Versions/A/OSAnalytics

   - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: D5A8BE04-ED92-3037-92DE-60F64D336574
-  Functions: 19173
-  Symbols:   42055
+  UUID: 0915A34D-2398-3F72-85A3-B0E472F8C7DC
+  Functions: 19248
+  Symbols:   42288
   CStrings:  0
 
Symbols:
+ +[RTBluePOIHelper confidenceWeightForMapItem:startDate:endDate:]
+ +[RTBluePOIHelper insideRTBusinessHours:date:timeZone:]
+ +[RTBluePOIHelper weightBasedOnRTBusinessHours:startDate:endDate:timeZone:metrics:]
+ +[RTBluePOITileManager downloadKeyForLocation:]
+ +[RTBusinessHoursArrayTransformer allowsReverseTransformation]
+ +[RTBusinessHoursArrayTransformer transformedValueClass]
+ +[RTPersistenceMigrator _metadataStateToString:]
+ -[NSManagedObjectContext(SafePerformBlock) rt_performBlock:]
+ -[NSManagedObjectContext(SafePerformBlock) rt_performBlockAndWait:]
+ -[RTAuthorizedLocationZDRLocationManager _getFirstZDRCreationTime]
+ -[RTBusinessHoursArrayTransformer reverseTransformedValue:]
+ -[RTBusinessHoursArrayTransformer transformedValue:]
+ -[RTClientListenerInternal initWithAccountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:platform:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:tripSegmentManager:workoutRouteManager:workoutScheduler:]
+ -[RTClientListenerInternal setTripSegmentManager:]
+ -[RTClientListenerInternal tripSegmentManager]
+ -[RTDaemonClient generatedTripSegmentsRegistrar:didReceiveGeneratedTripSegment:withError:]
+ -[RTDaemonClient generatedTripSegmentsRegistrar]
+ -[RTDaemonClient setGeneratedTripSegmentsRegistrar:]
+ -[RTDaemonClient startMonitoringForGeneratedTripSegmentsWithReply:]
+ -[RTDaemonClient stopMonitoringForGeneratedTripSegmentsWithReply:]
+ -[RTDaemonClientInternal fetchVisitWithIdentifier:reply:]
+ -[RTDaemonClientInternal initWithQueue:accountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:tripSegmentManager:workoutRouteManager:workoutScheduler:]
+ -[RTDaemonClientInternal setMallocStackLoggingEnabled:mode:handler:]
+ -[RTDaemonClientInternal setTripSegmentManager:]
+ -[RTDaemonClientInternal simulateGeneratedTripSegment:withCallback:]
+ -[RTDaemonClientInternal tripSegmentManager]
+ -[RTDaemonClientRegistrarGeneratedTripSegments .cxx_destruct]
+ -[RTDaemonClientRegistrarGeneratedTripSegments _onGeneratedTripSegmentNotification:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments _startMonitoringForGeneratedTripSegments]
+ -[RTDaemonClientRegistrarGeneratedTripSegments _stopMonitoringForGeneratedTripSegments]
+ -[RTDaemonClientRegistrarGeneratedTripSegments countOfPendingInvocations]
+ -[RTDaemonClientRegistrarGeneratedTripSegments delegate]
+ -[RTDaemonClientRegistrarGeneratedTripSegments dispatcher]
+ -[RTDaemonClientRegistrarGeneratedTripSegments enqueueGeneratedTripSegmentBlock:onFailureBlock:description:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments initWithTripSegmentManager:onQueue:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments invocationsPending]
+ -[RTDaemonClientRegistrarGeneratedTripSegments isMonitoring]
+ -[RTDaemonClientRegistrarGeneratedTripSegments onGeneratedTripSegmentNotification:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments queue]
+ -[RTDaemonClientRegistrarGeneratedTripSegments registered]
+ -[RTDaemonClientRegistrarGeneratedTripSegments setDelegate:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments setDispatcher:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments setIsMonitoring:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments setTripSegmentManager:]
+ -[RTDaemonClientRegistrarGeneratedTripSegments startMonitoringForGeneratedTripSegments]
+ -[RTDaemonClientRegistrarGeneratedTripSegments stopMonitoringForGeneratedTripSegments]
+ -[RTDaemonClientRegistrarGeneratedTripSegments tripSegmentManager]
+ -[RTGeneratedTripSegmentNotification .cxx_destruct]
+ -[RTGeneratedTripSegmentNotification generatedTripSegment]
+ -[RTGeneratedTripSegmentNotification initWithGeneratedTripSegment:]
+ -[RTInferredMapItemFuser boostHighUserIntentionConfidences:candidates:referenceLocation:error:]
+ -[RTInferredMapItemFuser highIntentionSource:]
+ -[RTLearnedLocationEngine _isUpdateLearnedPlaceWithBusinessHoursRequired:]
+ -[RTLearnedLocationEngine _updateLearnedPlaceWithBusinessHours:]
+ -[RTLearnedLocationManager _createLookbackDateIntervalFromOptions:error:]
+ -[RTLearnedLocationManager defaultsManager]
+ -[RTLearnedLocationManager initWithQueue:contactsManager:defaultsManager:distanceCalculator:learnedLocationStore:learnedPlaceTypeInferenceStore:mapServiceManager:]
+ -[RTMapServiceManager fetchGeoMapItemWithMUID:options:handler:]
+ -[RTPersistenceDriver _backgroundProcessingAssertionsDidRelease]
+ -[RTPersistenceMigrator _detectMetadataStateForStore:coordinator:error:]
+ -[RTPersistenceMigrator _updateStoreMetadataWithAppleIDs:coordinator:error:]
+ -[RTPersistenceStore peekMetadataWithCoordinator:error:]
+ -[RTTripSegmentManager _isOKToAddTripSegmentdata:]
+ -[RTTripSegmentManager _postNotificationForGeneratedTripSegment:]
+ -[RTTripSegmentManager postNotificationForGeneratedTripSegment:]
+ -[RTTripSegmentManager(Internal) simulateGeneratedTripSegment:withCallback:]
+ -[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:delay:maxRetries:handler:]
+ GCC_except_table100
+ GCC_except_table106
+ GCC_except_table107
+ GCC_except_table123
+ GCC_except_table166
+ GCC_except_table168
+ GCC_except_table194
+ GCC_except_table197
+ GCC_except_table218
+ GCC_except_table226
+ GCC_except_table238
+ GCC_except_table261
+ GCC_except_table263
+ GCC_except_table267
+ GCC_except_table286
+ GCC_except_table288
+ GCC_except_table295
+ GCC_except_table297
+ GCC_except_table299
+ GCC_except_table303
+ GCC_except_table308
+ GCC_except_table311
+ GCC_except_table312
+ OBJC_IVAR_$_RTDaemonClient._generatedTripSegmentsRegistrar
+ OBJC_IVAR_$_RTDaemonClientInternal._tripSegmentManager
+ OBJC_IVAR_$_RTDaemonClientRegistrarGeneratedTripSegments._isMonitoring
+ OBJC_IVAR_$_RTGeneratedTripSegmentNotification._generatedTripSegment
+ _OBJC_CLASS_$_RTBusinessHours
+ _OBJC_CLASS_$_RTBusinessHoursArrayTransformer
+ _OBJC_CLASS_$_RTDaemonClientRegistrarGeneratedTripSegments
+ _OBJC_CLASS_$_RTDailyHours
+ _OBJC_CLASS_$_RTGeneratedTripSegmentNotification
+ _OBJC_CLASS_$_RTLocalTimeInterval
+ _OBJC_METACLASS_$_RTBusinessHoursArrayTransformer
+ _OBJC_METACLASS_$_RTDaemonClientRegistrarGeneratedTripSegments
+ _OBJC_METACLASS_$_RTGeneratedTripSegmentNotification
+ _RTApplicationManagerExecutableRoutineAppRoutineToolWidgetExtension
+ _RTRestorationKeyGeneratedTripSegmentsRegistrar
+ _RTRestorationKeyPeopleDiscoveryRegistrar
+ _RTRestorationKeyPredictedContextRegistrar
+ _RTRestorationKeyRemoteStatusRegistrar
+ _RTRestorationKeyScenarioTriggerRegistrar
+ _RTRestorationKeyVehicleEventRegistrar
+ __102-[RTLearnedLocationReconcilerPerDevice collapseReconciledVisitsToLocationsOfInterest:context:handler:]_block_invoke.100
+ __122-[RTInferredMapItemFuser fusedInferredMapItemsUsingCandidates:referenceLocation:snapToBestKnownPlace:snapToBestAoi:error:]_block_invoke.135
+ __122-[RTInferredMapItemFuser fusedInferredMapItemsUsingCandidates:referenceLocation:snapToBestKnownPlace:snapToBestAoi:error:]_block_invoke.136
+ __145+[RTLearnedLocationEngine submitVisitLabelingMetricsForLabelingRetried:labelingSkipped:revGeoCalled:bluePOICalled:unlabeledVisit:visitAge:error:]_block_invoke.986
+ __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke.1003
+ __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke_2.1004
+ __25-[RTDaemonClient restore]_block_invoke.829
+ __25-[RTDaemonClient restore]_block_invoke.832
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.282
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.283
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.284
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.287
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.291
+ __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.292
+ __27-[RTLifeCycleManager _exit]_block_invoke.766
+ __27-[RTLifeCycleManager _exit]_block_invoke.772
+ __27-[RTLifeCycleManager _exit]_block_invoke.776
+ __27-[RTLifeCycleManager _exit]_block_invoke.777
+ __27-[RTLifeCycleManager _exit]_block_invoke_2.773
+ __28-[RTLifeCycleManager _start]_block_invoke.751
+ __28-[RTLifeCycleManager _start]_block_invoke.757
+ __28-[RTLifeCycleManager _start]_block_invoke.760
+ __28-[RTLifeCycleManager _start]_block_invoke.763
+ __37-[SMInitiatorService _onWorkoutPause]_block_invoke.237
+ __41-[RTAssetManager _downloadAsset:handler:]_block_invoke.419
+ __43-[RTDaemonClientInternal setXpcConnection:]_block_invoke.896
+ __47-[RTClientListener _setupConnection:forClient:]_block_invoke.299
+ __50-[RTDaemonClient removeVisitWithIdentifier:reply:]_block_invoke.875
+ __50-[RTTripSegmentManager _isOKToAddTripSegmentdata:]_block_invoke.262
+ __51-[RTLearnedLocationEngine _getDailyTrainingMetrics]_block_invoke.895
+ __51-[RTLearnedLocationEngine _teardownTrainingMetrics]_block_invoke.962
+ __52-[RTLearnedLocationEngine _createLOIForPlace:error:]_block_invoke.1010
+ __53-[RTClientListener handleRestorationForDaemonClient:]_block_invoke.302
+ __54-[RTDaemonClient connection:handleInvocation:isReply:]_block_invoke.707
+ __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.225
+ __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.231
+ __55-[RTLearnedLocationEngine _retrainVisitsWithoutPlaces:]_block_invoke.972
+ __55-[RTLearnedLocationEngine trainForReason:mode:handler:]_block_invoke.693
+ __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.831
+ __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.832
+ __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.833
+ __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.293
+ __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.294
+ __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.295
+ __59-[RTTripSegmentManager purgeTripSegmentsPredating:handler:]_block_invoke.299
+ __59-[RTTripSegmentManager purgeTripSegmentsPredating:handler:]_block_invoke_2.300
+ __62-[RTDaemonClientInternal connection:handleInvocation:isReply:]_block_invoke.671
+ __64-[RTDaemonClient fetchPredictedLocationsOfInterestOnDate:reply:]_block_invoke.744
+ __65-[RTDaemonClient fetchTransitionsBetweenStartDate:endDate:reply:]_block_invoke.798
+ __65-[RTTripSegmentManager _purgeTripSegmentsOnDateInterval:handler:]_block_invoke.306
+ __65-[RTTripSegmentManager _purgeTripSegmentsOnDateInterval:handler:]_block_invoke.307
+ __65-[SMInitiatorService _initializeSessionWithConversation:handler:]_block_invoke.247
+ __67-[RTDaemonClient fetchPredictedExitDatesFromLocation:onDate:reply:]_block_invoke.817
+ __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.637
+ __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.642
+ __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.643
+ __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.879
+ __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.880
+ __69-[RTLearnedPlaceTypeInferenceStore _logCacheStoreWithReason:handler:]_block_invoke.25
+ __69-[RTLearnedPlaceTypeInferenceStore _logCacheStoreWithReason:handler:]_block_invoke.28
+ __69-[RTTripSegmentManager _fetchTripSegmentMetadataWithOptions:handler:]_block_invoke.245
+ __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.854
+ __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.855
+ __70-[RTLearnedLocationEngine _saveIdentifiersOfKnownPlaceTypesWithError:]_block_invoke.853
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.625
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.629
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke_2.630
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.318
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.319
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.320
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.322
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.323
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.324
+ __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.325
+ __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke.941
+ __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke_2.942
+ __72-[RTDaemonClientInternal fetchFusionCandidatesForVisitIdentifier:reply:]_block_invoke.943
+ __74-[RTLearnedLocationEngine _relabelWithRelabeler:relabelerPersister:error:]_block_invoke.810
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.977
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.980
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke_2.981
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.871
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.874
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.878
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.882
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.885
+ __75-[RTLearnedLocationEngine requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.737
+ __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke.681
+ __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke_2.682
+ __76-[RTAssetManager initWithDefaultsManager:assetProcessor:xpcActivityManager:]_block_invoke.349
+ __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.810
+ __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.811
+ __76-[RTLearnedLocationEngine _appendVisitsToLocationsOfInterestModelWithError:]_block_invoke.974
+ __76-[RTLearnedLocationEngine _requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.742
+ __76-[RTLearnedLocationEngine _submitPlaceTypeClassificationFeatureInputMetrics]_block_invoke.702
+ __77+[RTLearnedLocationReconcilerPerDevice sortReconciledVisitsByMapItemQuality:]_block_invoke_4.88
+ __77-[RTLearnedLocationManager _fetchFamiliarityIndexResultsWithOptions:handler:]_block_invoke.369
+ __79-[RTDaemonClient addLocationOfInterestOfType:mapItemStorage:customLabel:reply:]_block_invoke.860
+ __80-[RTDaemonClient fetchLocationsOfInterestVisitedBetweenStartDate:endDate:reply:]_block_invoke.796
+ __82-[RTDaemonClient fetchPredictedLocationsOfInterestBetweenStartDate:endDate:reply:]_block_invoke.824
+ __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1022
+ __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1023
+ __83-[RTDaemonClient predictedContextRegistrar:didReceivePredictedContextResult:error:]_block_invoke.933
+ __83-[RTLearnedLocationEngine _recoverKnownPlaceTypesWithPlaceTypeClassifier:outError:]_block_invoke.890
+ __90-[RTDaemonClient generatedTripSegmentsRegistrar:didReceiveGeneratedTripSegment:withError:]_block_invoke.912
+ __90-[RTDaemonClient generatedTripSegmentsRegistrar:didReceiveGeneratedTripSegment:withError:]_block_invoke.915
+ __92-[RTVisitLabeler _collectWiFiScansAndLabelVisit:clientIdentifier:policy:maxRetries:handler:]_block_invoke.30
+ __93-[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:delay:maxRetries:handler:]_block_invoke.29
+ __97-[RTDaemonClient fetchNextPredictedLocationsOfInterestFromLocation:startDate:timeInterval:reply:]_block_invoke.719
+ __OBJC_$_CLASS_METHODS_RTBusinessHoursArrayTransformer
+ __OBJC_$_CLASS_METHODS_RTPersistenceMigrator
+ __OBJC_$_INSTANCE_METHODS_NSManagedObjectContext(RTExtensions|Cloud|SafePerformBlock)
+ __OBJC_$_INSTANCE_METHODS_RTBusinessHoursArrayTransformer
+ __OBJC_$_INSTANCE_METHODS_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_$_INSTANCE_METHODS_RTGeneratedTripSegmentNotification
+ __OBJC_$_INSTANCE_METHODS_RTTripSegmentManager(Internal)
+ __OBJC_$_INSTANCE_VARIABLES_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_$_INSTANCE_VARIABLES_RTGeneratedTripSegmentNotification
+ __OBJC_$_PROP_LIST_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_$_PROP_LIST_RTGeneratedTripSegmentNotification
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_RTDaemonClientRegistrarGeneratedTripSegmentProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_RTDaemonClientRegistrarGeneratedTripSegmentProtocol
+ __OBJC_$_PROTOCOL_REFS_RTDaemonClientRegistrarGeneratedTripSegmentProtocol
+ __OBJC_CLASS_PROTOCOLS_$_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_CLASS_RO_$_RTBusinessHoursArrayTransformer
+ __OBJC_CLASS_RO_$_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_CLASS_RO_$_RTGeneratedTripSegmentNotification
+ __OBJC_LABEL_PROTOCOL_$_RTDaemonClientRegistrarGeneratedTripSegmentProtocol
+ __OBJC_METACLASS_RO_$_RTBusinessHoursArrayTransformer
+ __OBJC_METACLASS_RO_$_RTDaemonClientRegistrarGeneratedTripSegments
+ __OBJC_METACLASS_RO_$_RTGeneratedTripSegmentNotification
+ __OBJC_PROTOCOL_$_RTDaemonClientRegistrarGeneratedTripSegmentProtocol
+ ___50-[RTTripSegmentManager _isOKToAddTripSegmentdata:]_block_invoke
+ ___57-[RTDaemonClientInternal fetchVisitWithIdentifier:reply:]_block_invoke
+ ___60-[NSManagedObjectContext(SafePerformBlock) rt_performBlock:]_block_invoke
+ ___63-[RTMapServiceManager fetchGeoMapItemWithMUID:options:handler:]_block_invoke
+ ___63-[RTMapServiceManager fetchGeoMapItemWithMUID:options:handler:]_block_invoke_2
+ ___64-[RTLearnedLocationEngine _updateLearnedPlaceWithBusinessHours:]_block_invoke
+ ___64-[RTTripSegmentManager postNotificationForGeneratedTripSegment:]_block_invoke
+ ___66-[RTAuthorizedLocationZDRLocationManager _getFirstZDRCreationTime]_block_invoke
+ ___67-[NSManagedObjectContext(SafePerformBlock) rt_performBlockAndWait:]_block_invoke
+ ___68-[RTDaemonClientInternal simulateGeneratedTripSegment:withCallback:]_block_invoke
+ ___68-[RTDaemonClientInternal simulateGeneratedTripSegment:withCallback:]_block_invoke_2
+ ___74-[RTLearnedLocationEngine _isUpdateLearnedPlaceWithBusinessHoursRequired:]_block_invoke
+ ___83-[RTDaemonClientRegistrarGeneratedTripSegments onGeneratedTripSegmentNotification:]_block_invoke
+ ___86-[RTDaemonClientRegistrarGeneratedTripSegments stopMonitoringForGeneratedTripSegments]_block_invoke
+ ___87-[RTDaemonClientRegistrarGeneratedTripSegments startMonitoringForGeneratedTripSegments]_block_invoke
+ ___90-[RTDaemonClient generatedTripSegmentsRegistrar:didReceiveGeneratedTripSegment:withError:]_block_invoke
+ ___93-[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:delay:maxRetries:handler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e36_v24?0"RTLearnedVisit"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e35_v24?0"RTTripSegment"8"NSError"16l
+ ___block_descriptor_49_e8_32s40s_e38_"RTInferredMapItem"16?0"RTMapItem"8l
+ ___block_descriptor_50_e8_32s40r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40r_e36_v24?0"NSMutableArray"8"NSError"16l
+ ___block_descriptor_96_e8_32s40s48s56bs64r_e5_v8?0l
+ __block_literal_global.1026
+ __block_literal_global.1498
+ __block_literal_global.217
+ __block_literal_global.434
+ __block_literal_global.636
+ __block_literal_global.718
+ __block_literal_global.746
+ __block_literal_global.754
+ __block_literal_global.759
+ __block_literal_global.762
+ __block_literal_global.765
+ __block_literal_global.779
+ __block_literal_global.819
+ __block_literal_global.826
+ __block_literal_global.831
+ __block_literal_global.834
+ __block_literal_global.86
+ __block_literal_global.90
+ __block_literal_global.97
+ _msl_turn_off_stack_logging
+ _msl_turn_on_stack_logging
+ _objc_msgSend$Discoverability
+ _objc_msgSend$Signals
+ _objc_msgSend$_backgroundProcessingAssertionsDidRelease
+ _objc_msgSend$_createLookbackDateIntervalFromOptions:error:
+ _objc_msgSend$_detectMetadataStateForStore:coordinator:error:
+ _objc_msgSend$_getFirstZDRCreationTime
+ _objc_msgSend$_isOKToAddTripSegmentdata:
+ _objc_msgSend$_isUpdateLearnedPlaceWithBusinessHoursRequired:
+ _objc_msgSend$_metadataStateToString:
+ _objc_msgSend$_onGeneratedTripSegmentNotification:
+ _objc_msgSend$_postNotificationForGeneratedTripSegment:
+ _objc_msgSend$_startMonitoringForGeneratedTripSegments
+ _objc_msgSend$_stopMonitoringForGeneratedTripSegments
+ _objc_msgSend$_updateLearnedPlaceWithBusinessHours:
+ _objc_msgSend$_updateStoreMetadataWithAppleIDs:coordinator:error:
+ _objc_msgSend$addressAdministrativeArea
+ _objc_msgSend$addressAdministrativeAreaCode
+ _objc_msgSend$addressAreasOfInterest
+ _objc_msgSend$addressCountry
+ _objc_msgSend$addressCountryCode
+ _objc_msgSend$addressCreationDate
+ _objc_msgSend$addressExpirationDate
+ _objc_msgSend$addressGeoAddressData
+ _objc_msgSend$addressISO3166CountryCode
+ _objc_msgSend$addressISO3166SubdivisionCode
+ _objc_msgSend$addressInlandWater
+ _objc_msgSend$addressIsland
+ _objc_msgSend$addressLocality
+ _objc_msgSend$addressOcean
+ _objc_msgSend$addressPostalCode
+ _objc_msgSend$addressSubAdministrativeArea
+ _objc_msgSend$addressSubLocality
+ _objc_msgSend$addressSubPremises
+ _objc_msgSend$addressSubThoroughfare
+ _objc_msgSend$addressThoroughfare
+ _objc_msgSend$boostHighUserIntentionConfidences:candidates:referenceLocation:error:
+ _objc_msgSend$businessHours
+ _objc_msgSend$confidenceWeightForMapItem:startDate:endDate:
+ _objc_msgSend$dailyHours
+ _objc_msgSend$deletedLearnedPlaceTypeInferencesPredating:handler:
+ _objc_msgSend$enqueueGeneratedTripSegmentBlock:onFailureBlock:description:
+ _objc_msgSend$fetchGeoMapItemWithMUID:options:handler:
+ _objc_msgSend$generatedTripSegment
+ _objc_msgSend$generatedTripSegmentsRegistrar
+ _objc_msgSend$generatedTripSegmentsRegistrar:didReceiveGeneratedTripSegment:withError:
+ _objc_msgSend$highIntentionSource:
+ _objc_msgSend$initWithAccountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:platform:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:tripSegmentManager:workoutRouteManager:workoutScheduler:
+ _objc_msgSend$initWithContentIdentifier:context:osBuild:userInfo:
+ _objc_msgSend$initWithDate:messageID:sessionID:invitationTokenDict:sessionType:estimatedEndTime:coarseEstimatedEndTime:destinationType:destinationMapItem:lowPowerModeWarningState:
+ _objc_msgSend$initWithGeneratedTripSegment:
+ _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:businessHours:
+ _objc_msgSend$initWithQueue:accountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:tripSegmentManager:workoutRouteManager:workoutScheduler:
+ _objc_msgSend$initWithQueue:contactsManager:defaultsManager:distanceCalculator:learnedLocationStore:learnedPlaceTypeInferenceStore:mapServiceManager:
+ _objc_msgSend$initWithTripSegmentManager:onQueue:
+ _objc_msgSend$insideRTBusinessHours:date:timeZone:
+ _objc_msgSend$isMonitoring
+ _objc_msgSend$locationContextManager
+ _objc_msgSend$mapItemBusinessHours
+ _objc_msgSend$mapItemCategory
+ _objc_msgSend$mapItemCategoryMUID
+ _objc_msgSend$mapItemCreationDate
+ _objc_msgSend$mapItemDisplayLanguage
+ _objc_msgSend$mapItemDisputed
+ _objc_msgSend$mapItemExpirationDate
+ _objc_msgSend$mapItemExtendedAttributesAddressIdentifier
+ _objc_msgSend$mapItemExtendedAttributesIdentifier
+ _objc_msgSend$mapItemExtendedAttributesIsMe
+ _objc_msgSend$mapItemExtendedAttributesWifiConfidence
+ _objc_msgSend$mapItemExtendedAttributesWifiFingerprintLabelType
+ _objc_msgSend$mapItemGeoMapItemIdentifier
+ _objc_msgSend$mapItemLatitude
+ _objc_msgSend$mapItemLongitude
+ _objc_msgSend$mapItemMUID
+ _objc_msgSend$mapItemName
+ _objc_msgSend$mapItemReferenceFrame
+ _objc_msgSend$mapItemResultProviderID
+ _objc_msgSend$mapItemUncertainty
+ _objc_msgSend$onGeneratedTripSegment:withError:
+ _objc_msgSend$outputToURLComponents
+ _objc_msgSend$peekMetadataWithCoordinator:error:
+ _objc_msgSend$postNotificationForGeneratedTripSegment:
+ _objc_msgSend$rt_performBlockAndWait:
+ _objc_msgSend$setAddressAdministrativeArea:
+ _objc_msgSend$setAddressAdministrativeAreaCode:
+ _objc_msgSend$setAddressAreasOfInterest:
+ _objc_msgSend$setAddressCountry:
+ _objc_msgSend$setAddressCountryCode:
+ _objc_msgSend$setAddressCreationDate:
+ _objc_msgSend$setAddressExpirationDate:
+ _objc_msgSend$setAddressGeoAddressData:
+ _objc_msgSend$setAddressISO3166CountryCode:
+ _objc_msgSend$setAddressISO3166SubdivisionCode:
+ _objc_msgSend$setAddressInlandWater:
+ _objc_msgSend$setAddressIsland:
+ _objc_msgSend$setAddressLocality:
+ _objc_msgSend$setAddressOcean:
+ _objc_msgSend$setAddressPostalCode:
+ _objc_msgSend$setAddressSubAdministrativeArea:
+ _objc_msgSend$setAddressSubLocality:
+ _objc_msgSend$setAddressSubPremises:
+ _objc_msgSend$setAddressSubThoroughfare:
+ _objc_msgSend$setAddressThoroughfare:
+ _objc_msgSend$setBusinessHours:
+ _objc_msgSend$setMapItemBusinessHours:
+ _objc_msgSend$setMapItemCategory:
+ _objc_msgSend$setMapItemCategoryMUID:
+ _objc_msgSend$setMapItemCreationDate:
+ _objc_msgSend$setMapItemDisplayLanguage:
+ _objc_msgSend$setMapItemDisputed:
+ _objc_msgSend$setMapItemExpirationDate:
+ _objc_msgSend$setMapItemExtendedAttributesAddressIdentifier:
+ _objc_msgSend$setMapItemExtendedAttributesIdentifier:
+ _objc_msgSend$setMapItemExtendedAttributesIsMe:
+ _objc_msgSend$setMapItemExtendedAttributesWifiConfidence:
+ _objc_msgSend$setMapItemExtendedAttributesWifiFingerprintLabelType:
+ _objc_msgSend$setMapItemGeoMapItemIdentifier:
+ _objc_msgSend$setMapItemLatitude:
+ _objc_msgSend$setMapItemLongitude:
+ _objc_msgSend$setMapItemName:
+ _objc_msgSend$setMapItemReferenceFrame:
+ _objc_msgSend$setMapItemResultProviderID:
+ _objc_msgSend$setMapItemUncertainty:
+ _objc_msgSend$simulateGeneratedTripSegment:withCallback:
+ _objc_msgSend$startMonitoringForGeneratedTripSegments
+ _objc_msgSend$startMonitoringForGeneratedTripSegmentsWithReply:
+ _objc_msgSend$startWiFiScanForLabelling:clientIdentifier:policy:delay:maxRetries:handler:
+ _objc_msgSend$stopMonitoringForGeneratedTripSegments
+ _objc_msgSend$timeIntervals
+ _objc_msgSend$weightBasedOnDurationWithStartDate:endDate:timeZone:poiCategory:
+ _objc_msgSend$weightBasedOnRTBusinessHours:startDate:endDate:timeZone:metrics:
- +[RTBluePOIHelper shouldFilterByBusinessHours:]
- -[RTBluePOITileManager downloadKeyForLocation:]
- -[RTClientListenerInternal initWithAccountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:platform:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:workoutRouteManager:workoutScheduler:]
- -[RTDaemonClientInternal initWithQueue:accountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:workoutRouteManager:workoutScheduler:]
- -[RTLearnedLocationManager initWithQueue:contactsManager:distanceCalculator:learnedLocationStore:learnedPlaceTypeInferenceStore:mapServiceManager:]
- -[RTLearnedLocationOfInterestMO .cxx_destruct]
- -[RTLearnedLocationOfInterestMO cachedMapItem]
- -[RTLearnedLocationOfInterestMO setCachedMapItem:]
- -[RTMapServiceManager fetchConfidenceWeightForMapItem:startDate:endDate:options:handler:]
- -[RTTripSegmentManager isOKToAddTripSegmentdata:]
- -[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:handler:]
- GCC_except_table101
- GCC_except_table160
- GCC_except_table171
- GCC_except_table183
- GCC_except_table189
- GCC_except_table192
- GCC_except_table228
- GCC_except_table231
- GCC_except_table239
- GCC_except_table241
- GCC_except_table256
- GCC_except_table262
- GCC_except_table281
- GCC_except_table283
- GCC_except_table287
- GCC_except_table290
- GCC_except_table298
- GCC_except_table302
- GCC_except_table305
- OBJC_IVAR_$_RTLearnedLocationOfInterestMO.cachedMapItem
- _RTApplicationManagerExecutableRoutineAssistant
- __101-[RTBluePOIMonitor _updateLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:error:]_block_invoke.91
- __102-[RTLearnedLocationReconcilerPerDevice collapseReconciledVisitsToLocationsOfInterest:context:handler:]_block_invoke.97
- __122-[RTInferredMapItemFuser fusedInferredMapItemsUsingCandidates:referenceLocation:snapToBestKnownPlace:snapToBestAoi:error:]_block_invoke.132
- __122-[RTInferredMapItemFuser fusedInferredMapItemsUsingCandidates:referenceLocation:snapToBestKnownPlace:snapToBestAoi:error:]_block_invoke.133
- __145+[RTLearnedLocationEngine submitVisitLabelingMetricsForLabelingRetried:labelingSkipped:revGeoCalled:bluePOICalled:unlabeledVisit:visitAge:error:]_block_invoke.981
- __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke.812
- __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke_2.813
- __25-[RTDaemonClient restore]_block_invoke.773
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.271
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.272
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.273
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.276
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.280
- __264-[RTTripSegmentManager _addTripSegmentDataWithIdentifier:dateInterval:tripDistance:tripDistanceUncertainty:modeOfTransportation:locations:roads:isEndOfSegment:originLocation:destinationLocation:tripSegSequenceNumber:tripSegSequenceNumberMax:tripCommuteID:handler:]_block_invoke.281
- __27-[RTLifeCycleManager _exit]_block_invoke.718
- __27-[RTLifeCycleManager _exit]_block_invoke.724
- __27-[RTLifeCycleManager _exit]_block_invoke.728
- __27-[RTLifeCycleManager _exit]_block_invoke.729
- __27-[RTLifeCycleManager _exit]_block_invoke_2.725
- __28-[RTLifeCycleManager _start]_block_invoke.703
- __28-[RTLifeCycleManager _start]_block_invoke.709
- __28-[RTLifeCycleManager _start]_block_invoke.712
- __28-[RTLifeCycleManager _start]_block_invoke.715
- __37-[SMInitiatorService _onWorkoutPause]_block_invoke.239
- __41-[RTAssetManager _downloadAsset:handler:]_block_invoke.371
- __43-[RTDaemonClientInternal setXpcConnection:]_block_invoke.712
- __47-[RTClientListener _setupConnection:forClient:]_block_invoke.295
- __49-[RTTripSegmentManager isOKToAddTripSegmentdata:]_block_invoke.252
- __50-[RTDaemonClient removeVisitWithIdentifier:reply:]_block_invoke.816
- __51-[RTLearnedLocationEngine _getDailyTrainingMetrics]_block_invoke.890
- __51-[RTLearnedLocationEngine _teardownTrainingMetrics]_block_invoke.957
- __52-[RTLearnedLocationEngine _createLOIForPlace:error:]_block_invoke.1005
- __53-[RTClientListener handleRestorationForDaemonClient:]_block_invoke.298
- __54-[RTDaemonClient connection:handleInvocation:isReply:]_block_invoke.651
- __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.228
- __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.233
- __55-[RTLearnedLocationEngine _retrainVisitsWithoutPlaces:]_block_invoke.967
- __55-[RTLearnedLocationEngine trainForReason:mode:handler:]_block_invoke.691
- __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.826
- __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.827
- __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.283
- __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.284
- __59-[RTTripSegmentManager _deleteTripSegmentWithUUID:handler:]_block_invoke.285
- __59-[RTTripSegmentManager purgeTripSegmentsPredating:handler:]_block_invoke.289
- __59-[RTTripSegmentManager purgeTripSegmentsPredating:handler:]_block_invoke_2.290
- __62-[RTDaemonClientInternal connection:handleInvocation:isReply:]_block_invoke.494
- __64-[RTDaemonClient fetchPredictedLocationsOfInterestOnDate:reply:]_block_invoke.688
- __65-[RTDaemonClient fetchTransitionsBetweenStartDate:endDate:reply:]_block_invoke.742
- __65-[RTTripSegmentManager _purgeTripSegmentsOnDateInterval:handler:]_block_invoke.296
- __65-[RTTripSegmentManager _purgeTripSegmentsOnDateInterval:handler:]_block_invoke.297
- __65-[SMInitiatorService _initializeSessionWithConversation:handler:]_block_invoke.249
- __67-[RTDaemonClient fetchPredictedExitDatesFromLocation:onDate:reply:]_block_invoke.761
- __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.635
- __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.640
- __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.641
- __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.820
- __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.821
- __69-[RTLearnedPlaceTypeInferenceStore _logCacheStoreWithReason:handler:]_block_invoke.27
- __69-[RTLearnedPlaceTypeInferenceStore _logCacheStoreWithReason:handler:]_block_invoke.30
- __69-[RTTripSegmentManager _fetchTripSegmentMetadataWithOptions:handler:]_block_invoke.235
- __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.795
- __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.796
- __70-[RTLearnedLocationEngine _saveIdentifiersOfKnownPlaceTypesWithError:]_block_invoke.847
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.623
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.627
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke_2.628
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.308
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.309
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.310
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.312
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.313
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.314
- __70-[RTTripSegmentManager _sanitizeTripSegmentDatabaseSinceDate:handler:]_block_invoke.315
- __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke.936
- __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke_2.937
- __72-[RTDaemonClientInternal fetchFusionCandidatesForVisitIdentifier:reply:]_block_invoke.752
- __74-[RTLearnedLocationEngine _relabelWithRelabeler:relabelerPersister:error:]_block_invoke.805
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.972
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.975
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke_2.976
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.865
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.868
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.872
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.876
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.879
- __75-[RTLearnedLocationEngine requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.732
- __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke.625
- __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke_2.626
- __76-[RTAssetManager initWithDefaultsManager:assetProcessor:xpcActivityManager:]_block_invoke.301
- __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.754
- __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.755
- __76-[RTLearnedLocationEngine _appendVisitsToLocationsOfInterestModelWithError:]_block_invoke.969
- __76-[RTLearnedLocationEngine _requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.737
- __76-[RTLearnedLocationEngine _submitPlaceTypeClassificationFeatureInputMetrics]_block_invoke.697
- __76-[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:handler:]_block_invoke.26
- __77-[RTLearnedLocationManager _fetchFamiliarityIndexResultsWithOptions:handler:]_block_invoke.372
- __79-[RTDaemonClient addLocationOfInterestOfType:mapItemStorage:customLabel:reply:]_block_invoke.801
- __80-[RTDaemonClient fetchLocationsOfInterestVisitedBetweenStartDate:endDate:reply:]_block_invoke.740
- __82-[RTDaemonClient fetchPredictedLocationsOfInterestBetweenStartDate:endDate:reply:]_block_invoke.768
- __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1017
- __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1018
- __83-[RTDaemonClient predictedContextRegistrar:didReceivePredictedContextResult:error:]_block_invoke.865
- __83-[RTLearnedLocationEngine _recoverKnownPlaceTypesWithPlaceTypeClassifier:outError:]_block_invoke.885
- __92-[RTVisitLabeler _collectWiFiScansAndLabelVisit:clientIdentifier:policy:maxRetries:handler:]_block_invoke.27
- __97-[RTDaemonClient fetchNextPredictedLocationsOfInterestFromLocation:startDate:timeInterval:reply:]_block_invoke.663
- __OBJC_$_INSTANCE_METHODS_NSManagedObjectContext(RTExtensions|Cloud)
- __OBJC_$_INSTANCE_METHODS_RTTripSegmentManager
- __OBJC_$_INSTANCE_VARIABLES_RTLearnedLocationOfInterestMO
- ___101-[RTBluePOIMonitor _updateLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:error:]_block_invoke_2
- ___131-[RTBluePOIMonitor _fetchLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:skipAggregation:collectMetrics:error:]_block_invoke_2
- ___131-[RTBluePOIMonitor _fetchLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:skipAggregation:collectMetrics:error:]_block_invoke_3
- ___49-[RTTripSegmentManager isOKToAddTripSegmentdata:]_block_invoke
- ___76-[RTVisitLabeler startWiFiScanForLabelling:clientIdentifier:policy:handler:]_block_invoke
- ___89-[RTMapServiceManager fetchConfidenceWeightForMapItem:startDate:endDate:options:handler:]_block_invoke
- ___89-[RTMapServiceManager fetchConfidenceWeightForMapItem:startDate:endDate:options:handler:]_block_invoke_2
- ___block_descriptor_48_e8_32s40r_e30_v24?0"NSNumber"8"NSError"16l
- ___block_descriptor_64_e8_32s40s48s56r_e38_"RTInferredMapItem"16?0"RTMapItem"8l
- ___block_descriptor_66_e8_32s40s48s56r_e5_v8?0l
- __block_literal_global.1021
- __block_literal_global.103
- __block_literal_global.1491
- __block_literal_global.245
- __block_literal_global.370
- __block_literal_global.435
- __block_literal_global.634
- __block_literal_global.65
- __block_literal_global.690
- __block_literal_global.706
- __block_literal_global.711
- __block_literal_global.714
- __block_literal_global.717
- __block_literal_global.731
- __block_literal_global.763
- __block_literal_global.770
- __block_literal_global.775
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_libcoreroutine
- _kRTVisitLabelerWiFiScanDelay
- _objc_msgSend$fetchConfidenceWeightForMapItem:startDate:endDate:options:handler:
- _objc_msgSend$initWithAccountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:platform:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:workoutRouteManager:workoutScheduler:
- _objc_msgSend$initWithQueue:accountManager:assetManager:authorizationManager:bluePOITileManager:buildingPolygonManager:deviceLocationPredictor:diagnostics:eventModelProvider:authorizedLocationManager:fingerprintManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationStore:mapServiceManager:motionActivityManager:peopleDiscoveryProvider:persistenceManager:placeInferenceQueryStore:pointOfInterestSampler:predictedContextManager:purgeManager:safetyCacheStore:scenarioTriggerManager:userCurationManager:vehicleLocationProvider:visitManager:workoutRouteManager:workoutScheduler:
- _objc_msgSend$initWithQueue:contactsManager:distanceCalculator:learnedLocationStore:learnedPlaceTypeInferenceStore:mapServiceManager:
- _objc_msgSend$isOKToAddTripSegmentdata:
- _objc_msgSend$placeMapItemIdentifiersFromLearnedLocationsOfInterestMO:
- _objc_msgSend$shouldFilterByBusinessHours:
- _objc_msgSend$startWiFiScanForLabelling:clientIdentifier:policy:handler:
- _objc_retainAutoreleaseReturnValue
- _rand

```
