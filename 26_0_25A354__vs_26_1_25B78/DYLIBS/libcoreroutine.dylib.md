## libcoreroutine.dylib

> `/usr/lib/libcoreroutine.dylib`

```diff

-1062.3.1.0.0
-  __TEXT.__text: 0x5fb324
+1069.0.3.0.0
+  __TEXT.__text: 0x61f784
   __TEXT.__auth_stubs: 0x1b60
-  __TEXT.__objc_methlist: 0x2e180
-  __TEXT.__const: 0x41c8
+  __TEXT.__objc_methlist: 0x2e4f0
+  __TEXT.__const: 0x44c8
   __TEXT.__dlopen_cstrs: 0xb2
   __TEXT.__swift5_typeref: 0x16d
-  __TEXT.__oslogstring: 0x6b186
-  __TEXT.__cstring: 0x4009d
+  __TEXT.__oslogstring: 0x6c6e1
+  __TEXT.__cstring: 0x407ad
   __TEXT.__swift5_capture: 0x7c
   __TEXT.__swift_as_entry: 0x18
   __TEXT.__swift_as_ret: 0x1c
   __TEXT.__gcc_except_tab: 0x21ecc
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0xcda8
+  __TEXT.__unwind_info: 0xced0
   __TEXT.__eh_frame: 0x390
-  __TEXT.__objc_classname: 0x5559
-  __TEXT.__objc_methname: 0x876a6
-  __TEXT.__objc_methtype: 0xc192
-  __TEXT.__objc_stubs: 0x4e020
-  __DATA_CONST.__got: 0x2c38
-  __DATA_CONST.__const: 0x30c8
-  __DATA_CONST.__objc_classlist: 0x14a8
+  __TEXT.__objc_classname: 0x5549
+  __TEXT.__objc_methname: 0x88773
+  __TEXT.__objc_methtype: 0xc2b3
+  __TEXT.__objc_stubs: 0x4e800
+  __DATA_CONST.__got: 0x2c88
+  __DATA_CONST.__const: 0x30f0
+  __DATA_CONST.__objc_classlist: 0x14a0
   __DATA_CONST.__objc_catlist: 0x378
   __DATA_CONST.__objc_protolist: 0x318
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x175e0
+  __DATA_CONST.__objc_selrefs: 0x17858
   __DATA_CONST.__objc_protorefs: 0x128
-  __DATA_CONST.__objc_superrefs: 0x10d8
-  __DATA_CONST.__objc_arraydata: 0x28d0
+  __DATA_CONST.__objc_superrefs: 0x10d0
+  __DATA_CONST.__objc_arraydata: 0x2a58
   __AUTH_CONST.__auth_got: 0xdc0
   __AUTH_CONST.__auth_ptr: 0x60
-  __AUTH_CONST.__const: 0xe3f0
-  __AUTH_CONST.__cfstring: 0x24c80
-  __AUTH_CONST.__objc_const: 0x4dac0
-  __AUTH_CONST.__objc_intobj: 0x4260
-  __AUTH_CONST.__objc_arrayobj: 0xd68
-  __AUTH_CONST.__objc_doubleobj: 0xb00
+  __AUTH_CONST.__const: 0xe550
+  __AUTH_CONST.__cfstring: 0x25080
+  __AUTH_CONST.__objc_const: 0x4dcb8
+  __AUTH_CONST.__objc_intobj: 0x4518
+  __AUTH_CONST.__objc_arrayobj: 0xdf8
+  __AUTH_CONST.__objc_doubleobj: 0xb10
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x2350
-  __DATA.__objc_ivar: 0x247c
+  __AUTH.__objc_data: 0x2300
+  __DATA.__objc_ivar: 0x248c
   __DATA.__data: 0x2920
   __DATA.__bss: 0x60
-  __DATA_DIRTY.__objc_ivar: 0x1028
+  __DATA_DIRTY.__objc_ivar: 0x104c
   __DATA_DIRTY.__objc_data: 0xab40
   __DATA_DIRTY.__data: 0x588
   __DATA_DIRTY.__bss: 0x178

   - /System/Library/PrivateFrameworks/SafetyMonitor.framework/Versions/A/SafetyMonitor
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities
+  - /System/Library/PrivateFrameworks/Trial.framework/Versions/A/Trial
   - /System/Library/PrivateFrameworks/WirelessDiagnostics.framework/Versions/A/WirelessDiagnostics
   - /System/Library/PrivateFrameworks/login.framework/Versions/A/login
   - /usr/lib/libMobileGestalt.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A1BA33A2-D746-320D-814D-A6A3FF03AC53
-  Functions: 19026
-  Symbols:   41747
+  UUID: 5A078681-B682-366C-8963-9AE168183796
+  Functions: 19124
+  Symbols:   41938
   CStrings:  0
 
Symbols:
+ +[RTMapItemManager createMapItemFromMapItem:]
+ +[RTPredictedContextManager modelBinPath]
+ +[RTStore exceptionHandlingPolicyToString:]
+ +[RTStore handleCoreDataException:outError:]
+ +[RTTripClusterWaypoint divideArray:intoChunks:]
+ +[RTTripClusterWaypoint getWaypointDataFromWaypoints:maxWaypointsPerChunk:]
+ +[RTUserCurationMetrics collectMetricsForAppliedLabel:curatedVisit:learnedLocationStore:distanceCalculator:applicationResult:error:]
+ -[NSError(RTExtensions) hasAOIInferenceError]
+ -[NSError(RTExtensions) hasStorageFullError]
+ -[NSError(RTExtensions) isBluePOITileNotAvailableError]
+ -[RTBluePOIMonitor aoiRefreshBackoffInterval]
+ -[RTBluePOIMonitor distanceToRefreshAOI]
+ -[RTBluePOIMonitor lastAOIRefreshResult]
+ -[RTBluePOIMonitor nextAOIRefreshDate]
+ -[RTBluePOIMonitor setAoiRefreshBackoffInterval:]
+ -[RTBluePOIMonitor setDistanceToRefreshAOI:]
+ -[RTBluePOIMonitor setLastAOIRefreshResult:]
+ -[RTBluePOIMonitor setNextAOIRefreshDate:]
+ -[RTBluePOIMonitor shouldRefreshAOIAtLocation:]
+ -[RTDataSerializer purgeWithError:]
+ -[RTFeatureExtractor _fetchLocationsOfInterestWithPlaceTypes:handler:]
+ -[RTFeatureExtractor _getLOIsUUIDsFromVisits:]
+ -[RTFeatureExtractor _getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:]
+ -[RTLearnedLocationEngine _isUpdateLearnedPlaceWithGeomapItemIdentifierRequired:]
+ -[RTLearnedLocationEngine _shouldFilterError:]
+ -[RTLearnedLocationEngine _submitMetricsForApplicationOfCuratedLabel:visit:result:]
+ -[RTLearnedLocationEngine _updateLearnedPlaceWithGeomapItemIdentifier:]
+ -[RTLearnedLocationManager fetchLocationsOfInterestWithIdentifiers:handler:]
+ -[RTLearnedLocationStore _fetchLocationsOfInterestWithIdentifiers:handler:]
+ -[RTLearnedLocationStore _learnedLocationsOfInterestFromLearnedLocationsOfInterestMO:context:includeVisits:includeTransitions:]
+ -[RTLearnedLocationStore bulkFetchMapItemMOsByIdentifiers:context:error:]
+ -[RTLearnedLocationStore fetchLocationsOfInterestWithIdentifiers:handler:]
+ -[RTLearnedLocationStore placeMapItemIdentifiersFromLearnedLocationsOfInterestMO:]
+ -[RTLearnedLocationStore processExternalMapItem:handler:]
+ -[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:refreshAOI:handler:]
+ -[RTPersistenceMirroringManager _changeCountForManagedObjectContext:currentExporterToken:error:]
+ -[RTPersistenceMirroringManager _countChangesInTransactionsFromContext:store:startingToken:error:]
+ -[RTPersistenceMirroringManager _fetchHistoryTransactionBatchFromContext:store:fromToken:limit:error:]
+ -[RTPredictedContextManager _createXPCActivityCriteriaWithInterval:gracePeriod:allowBattery:requiresClassA:requiresClassB:delay:]
+ -[RTPredictedContextManager _handleTrainingDurationCapTimerWithStartTime:]
+ -[RTPredictedContextManager _invalidateTrainingDurationCapTimer]
+ -[RTPredictedContextManager _migrateLegacyTrainPolicyFromInteger:]
+ -[RTPredictedContextManager _startTrainingDurationCapTimerWithStartTime:]
+ -[RTPredictedContextManager _trainingDurationCapInterval]
+ -[RTPredictedContextManager pendingInterruptSource]
+ -[RTPredictedContextManager setPendingInterruptSource:]
+ -[RTPredictedContextManager setTrainingDurationCapTimer:]
+ -[RTPredictedContextManager trainingDurationCapTimer]
+ -[RTSynthesizedLocationStore _storeLocationsByBatches:handler:]
+ -[RTSynthesizedLocationStore _storeLocationsForBatch:batchNo:batchSize:handler:]
+ -[RTTripClusterManager _fetchLearnedRoutesWithOptionsDefault:handler:]
+ -[RTTripClusterManager deferClusterProcessing:]
+ -[RTTripClusterManager generateMissingRoutesForClusters]
+ -[RTTripClusterManager setShouldDeferClusterProcessing:]
+ -[RTTripClusterManager shouldDeferClusterProcessing]
+ -[RTTripClusterProcessor deferClusterProcessing:]
+ -[RTTripClusterProcessor deleteWaypointsForClustersWithDuplicateWaypoints:tripClusterWaypointStore:tripClusterRouteStore:tripClusterRouteTransitionsStore:minimumTraversalCountForLearnedRoutes:]
+ -[RTTripClusterProcessor fillInRouteLocationsForClustersInStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRoadTransitionsStore:minimumTraversalCountForLearnedRoutes:]
+ -[RTTripClusterProcessor setShouldDeferClusterProcessing:]
+ -[RTTripClusterProcessor shouldDeferClusterProcessing]
+ -[RTTripClusterProcessor updateClusterRouteUsingWaypointsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:]
+ -[RTTripClusterProcessorOptions cleanUpClusterWithDuplicateWaypoints]
+ -[RTTripClusterProcessorOptions enableWalkBikeClustering]
+ -[RTTripClusterProcessorOptions maxCleanUpOperationsCountPerRun]
+ -[RTTripClusterProcessorOptions maxDeletionAttemptsForClusterData]
+ -[RTTripClusterProcessorOptions maxRouteRehydrationsCountPerRun]
+ -[RTTripClusterProcessorOptions rehydrateRouteLocationsFromWaypoints]
+ -[RTTripClusterProcessorOptions setCleanUpClusterWithDuplicateWaypoints:]
+ -[RTTripClusterProcessorOptions setEnableWalkBikeClustering:]
+ -[RTTripClusterProcessorOptions setMaxCleanUpOperationsCountPerRun:]
+ -[RTTripClusterProcessorOptions setMaxDeletionAttemptsForClusterData:]
+ -[RTTripClusterProcessorOptions setMaxRouteRehydrationsCountPerRun:]
+ -[RTTripClusterProcessorOptions setRehydrateRouteLocationsFromWaypoints:]
+ -[RTTripClusterRoadTransitionsDataStore _fetchCountForClusterID:handler:]
+ -[RTTripClusterRoadTransitionsDataStore deleteTripClusterRoadTransitionsWithClusterID:maxDeleteAttempts:]
+ -[RTTripClusterRoadTransitionsDataStore getTripClusterRoadTransitionsDataCountForClusterID:]
+ -[RTTripClusterRouteStore _fetchTripClusterRouteCountWithOptions:handler:]
+ -[RTTripClusterRouteStore deleteTripClusterRouteWithClusterID:maxDeleteAttempts:]
+ -[RTTripClusterRouteStore fetchTripClusterRouteCountWithClusterID:handler:]
+ -[RTTripClusterRouteStore getTripClusterRouteCountWithClusterID:]
+ -[RTTripClusterWaypointDataStore deleteTripClusterWaypointWithClusterID:maxDeleteAttempts:]
+ -[RTTripClusterWaypointDataStore initWithPersistenceManager:defaultsManager:]
+ -[RTTripClusterWaypointDataStore maxWaypointsPerChunk]
+ -[RTTripClusterWaypointDataStore rejectDuplicateWaypoints]
+ -[RTTripClusterWaypointDataStore setMaxWaypointsPerChunk:]
+ -[RTTripClusterWaypointDataStore setRejectDuplicateWaypoints:]
+ -[RTTripSegmentProvider _isMatchingODPair:tripCluster2:distanceCalculator:]
+ -[RTVehicleLocationProvider _updateLastVehicleEventAndNotify:]
+ -[SMSuggestionsManager initWithAuthorizationManager:contactsManager:defaultsManager:deviceLocationPredictor:distanceCalculator:healthKitManager:learnedLocationStore:learnedLocationManager:locationManager:mapServiceManager:messagingService:motionActivityManager:navigationManager:platform:visitManager:visitConsolidator:sessionStore:suggestionsStore:suggestionsHelper:appDeletionManager:trialManager:]
+ -[SMSuggestionsManager trialManager]
+ -[SMSuggestionsMetricsManager sendSuggestionsConversionEventForSuggestion:selected:sessionStarted:]
+ GCC_except_table109
+ GCC_except_table116
+ GCC_except_table125
+ GCC_except_table131
+ GCC_except_table171
+ GCC_except_table189
+ GCC_except_table213
+ GCC_except_table228
+ GCC_except_table229
+ GCC_except_table241
+ GCC_except_table253
+ GCC_except_table258
+ GCC_except_table262
+ GCC_except_table276
+ GCC_except_table283
+ GCC_except_table290
+ GCC_except_table294
+ GCC_except_table298
+ GCC_except_table307
+ GCC_except_table310
+ GCC_except_table319
+ GCC_except_table351
+ GCC_except_table429
+ GCC_except_table437
+ OBJC_IVAR_$_RTTripClusterManager._shouldDeferClusterProcessing
+ OBJC_IVAR_$_RTTripClusterProcessor._shouldDeferClusterProcessing
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._cleanUpClusterWithDuplicateWaypoints
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._enableWalkBikeClustering
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._maxCleanUpOperationsCountPerRun
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._maxDeletionAttemptsForClusterData
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._maxRouteRehydrationsCountPerRun
+ OBJC_IVAR_$_RTTripClusterProcessorOptions._rehydrateRouteLocationsFromWaypoints
+ _OBJC_CLASS_$_SMTrialManager
+ _SMInitiatorEligibilityStatusKey
+ _SMReceiverEligibilityStatusKey
+ _SMSuggestionConversionAnalyticsEvent
+ _SMSuggestionConversionPresentedKey
+ _SMSuggestionConversionSelectedKey
+ _SMSuggestionConversionStartedKey
+ _SMSuggestionConversionSupppressionReasonKey
+ _SMSuggestionConversionTriggerKey
+ _SMSuggestionConversionUserTypeKey
+ _SMTrialFactorSuggestionFirstTimeUserSuppressionEndTime
+ _SMTrialFactorSuggestionFirstTimeUserSuppressionStartTime
+ __101-[RTBluePOIMonitor _updateLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:error:]_block_invoke.91
+ __101-[RTLearnedLocationStore _fetchCountOfVisitsToLocationOfInterestWithIdentifier:dateInterval:handler:]_block_invoke.326
+ __102-[RTLearnedLocationReconcilerPerDevice collapseReconciledVisitsToLocationsOfInterest:context:handler:]_block_invoke.97
+ __103-[SMSuggestionsManager _registerForPedometerNotificationsForLearnedLocationOfInterest:startDate:error:]_block_invoke.114
+ __128-[RTPlaceInferenceManager _savePlaceInferenceQueriesFromInferredMapItems:inferenceErrorCode:referenceLocation:options:outError:]_block_invoke.237
+ __131-[RTBluePOIMonitor _fetchLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:skipAggregation:collectMetrics:error:]_block_invoke.101
+ __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.62
+ __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.76
+ __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.80
+ __136-[RTTripClusterProcessor updateClusterRouteUsingWaypointsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:]_block_invoke.269
+ __136-[RTTripClusterProcessor updateClusterRouteUsingWaypointsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:]_block_invoke.271
+ __144-[RTLearnedLocationStore _fetchLocationsOfInterestVisitedBetweenStartDate:endDate:includePlaceholders:includeVisits:includeTransitions:handler:]_block_invoke.405
+ __144-[RTLearnedLocationStore _fetchLocationsOfInterestVisitedBetweenStartDate:endDate:includePlaceholders:includeVisits:includeTransitions:handler:]_block_invoke.410
+ __145+[RTLearnedLocationEngine submitVisitLabelingMetricsForLabelingRetried:labelingSkipped:revGeoCalled:bluePOICalled:unlabeledVisit:visitAge:error:]_block_invoke.981
+ __148-[RTPlaceInferenceManager sendPlaceInferenceMetrics:inferredMapItems:fusedMapItems:fallbackInferredMapItems:finalPlaceInferences:referenceLocation:]_block_invoke.258
+ __148-[RTPlaceInferenceManager sendPlaceInferenceMetrics:inferredMapItems:fusedMapItems:fallbackInferredMapItems:finalPlaceInferences:referenceLocation:]_block_invoke.269
+ __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.294
+ __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.295
+ __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.299
+ __27-[RTLifeCycleManager _exit]_block_invoke.718
+ __27-[RTLifeCycleManager _exit]_block_invoke.728
+ __27-[RTLifeCycleManager _exit]_block_invoke.729
+ __27-[RTLifeCycleManager _exit]_block_invoke_2.725
+ __279-[SMDaemonClient initWithQueue:authorizationManager:defaultsManager:distanceCalculator:platform:initiatorService:messagingService:receiverService:sessionStore:suggestionsManager:suggestionsHelper:suggestionsStore:eligibilityChecker:deviceConfigurationChecker:appDeletionManager:]_block_invoke.19
+ __279-[SMDaemonClient initWithQueue:authorizationManager:defaultsManager:distanceCalculator:platform:initiatorService:messagingService:receiverService:sessionStore:suggestionsManager:suggestionsHelper:suggestionsStore:eligibilityChecker:deviceConfigurationChecker:appDeletionManager:]_block_invoke_2.20
+ __28-[RTLifeCycleManager _start]_block_invoke.703
+ __28-[RTLifeCycleManager _start]_block_invoke.709
+ __28-[RTLifeCycleManager _start]_block_invoke.712
+ __28-[RTLifeCycleManager _start]_block_invoke.715
+ __37-[SMInitiatorService _onWorkoutPause]_block_invoke.239
+ __40-[SMInitiatorService _onDeletedMessage:]_block_invoke.209
+ __41-[RTVisitManager _simulateVisit:handler:]_block_invoke.190
+ __43-[RTPredictedContextManager _storeRequest:]_block_invoke.551
+ __44-[RTBluePOIMonitor _processWifiScanResults:]_block_invoke.39
+ __44-[RTLearnedLocationStore _clearWithHandler:]_block_invoke.610
+ __45-[SMInitiatorService _onDeletedConversation:]_block_invoke.212
+ __47-[RTLearnedLocationStore _removePlace:handler:]_block_invoke.503
+ __47-[SMClientListener _setupConnection:forClient:]_block_invoke.286
+ __48-[RTFeatureExtractor _getHomeKitHomesWithError:]_block_invoke.163
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.167
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.169
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.171
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.173
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.175
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.168
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.170
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.172
+ __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.174
+ __49-[SMInitiatorService _startInitializationProcess]_block_invoke.189
+ __49-[SMInitiatorService _startInitializationProcess]_block_invoke.198
+ __49-[SMInitiatorService _startInitializationProcess]_block_invoke_2.201
+ __51-[RTLearnedLocationEngine _getDailyTrainingMetrics]_block_invoke.890
+ __51-[RTLearnedLocationEngine _teardownTrainingMetrics]_block_invoke.957
+ __51-[RTPredictedContextManager _convertContextResult:]_block_invoke.355
+ __51-[RTPredictedContextManager _convertContextResult:]_block_invoke.359
+ __51-[SMInitiatorCacheManager _setupFetchOnZoneUpdates]_block_invoke.259
+ __51-[SMInitiatorCacheManager _uploadCache:completion:]_block_invoke.425
+ __51-[SMInitiatorCacheManager _uploadCache:completion:]_block_invoke.429
+ __52-[RTLearnedLocationEngine _createLOIForPlace:error:]_block_invoke.1005
+ __53-[RTLearnedLocationStore _fetchLastVisitWithHandler:]_block_invoke.314
+ __53-[RTPredictedContextManager _filterResult:forClient:]_block_invoke.538
+ __53-[RTPredictedContextManager _filterResult:forClient:]_block_invoke.545
+ __53-[RTVisitMonitor fetchVisitsFromDate:toDate:handler:]_block_invoke.138
+ __54-[RTLearnedLocationStore _fetchVisitsToPlace:handler:]_block_invoke.300
+ __54-[RTLearnedLocationStore _removeUnreferencedMapItems:]_block_invoke.614
+ __54-[RTLearnedLocationStore _removeUnreferencedMapItems:]_block_invoke_2.615
+ __54-[SMDaemonClient connection:handleInvocation:isReply:]_block_invoke.41
+ __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.228
+ __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.229
+ __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.233
+ __55-[RTLearnedLocationEngine _retrainVisitsWithoutPlaces:]_block_invoke.967
+ __55-[RTLearnedLocationEngine trainForReason:mode:handler:]_block_invoke.691
+ __55-[RTLearnedLocationStore __removeUnreferencedMapItems:]_block_invoke.630
+ __55-[RTLearnedLocationStore __removeUnreferencedMapItems:]_block_invoke.648
+ __55-[RTVisitManager fetchStoredVisitsWithOptions:handler:]_block_invoke_2.133
+ __55-[SMInitiatorCacheManager _schedulePeriodicCacheUpdate]_block_invoke.371
+ __55-[SMInitiatorCacheManager _schedulePeriodicCacheUpdate]_block_invoke.372
+ __55-[SMInitiatorService _fetchSOSReceiversWithCompletion:]_block_invoke.257
+ __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.826
+ __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.827
+ __57-[RTLearnedLocationStore processExternalMapItem:handler:]_block_invoke.696
+ __57-[RTVisitManager _registerXpcActivityFindPointOfInterest]_block_invoke.144
+ __57-[RTVisitManager _registerXpcActivityFindPointOfInterest]_block_invoke_2.145
+ __57-[SMInitiatorCacheManager _setupShareZoneWithCompletion:]_block_invoke.264
+ __57-[SMInitiatorCacheManager _storeInitiatorContactInStore:]_block_invoke.484
+ __57-[SMInitiatorCacheManager updateCacheUpdateBackstopTimer]_block_invoke.480
+ __57-[SMInitiatorCacheManager updateCacheUpdateBackstopTimer]_block_invoke.481
+ __57-[SMInitiatorService _setupOncePersistenceStackAvailable]_block_invoke.136
+ __57-[SMInitiatorService _setupOncePersistenceStackAvailable]_block_invoke.138
+ __58-[RTPredictedContextManager _evaluateTrainErrorForResult:]_block_invoke.179
+ __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.391
+ __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.393
+ __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.396
+ __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.324
+ __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.325
+ __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.328
+ __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.331
+ __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.198
+ __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.205
+ __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.209
+ __59-[RTLearnedLocationStore _fetchVisitIdentifiersIn:handler:]_block_invoke.334
+ __59-[RTLearnedLocationStore _logCloudStoreWithReason:handler:]_block_invoke.676
+ __59-[RTLearnedLocationStore _logLocalStoreWithReason:handler:]_block_invoke.672
+ __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.187
+ __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.197
+ __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.214
+ __59-[SMSuggestionsManager _isFirstTimeUserOfZelkovaWithError:]_block_invoke.273
+ __60-[RTPlaceInferenceManager _placeInferencesForOptions:error:]_block_invoke.231
+ __60-[RTPlaceInferenceManager _placeInferencesForOptions:error:]_block_invoke.233
+ __60-[RTStore _fetchReadableObjectsOfType:fetchRequest:handler:]_block_invoke.203
+ __60-[RTStore _fetchReadableObjectsOfType:fetchRequest:handler:]_block_invoke.209
+ __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.409
+ __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.410
+ __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.413
+ __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.414
+ __61-[RTLearnedLocationStore _removeVisitWithIdentifier:handler:]_block_invoke.592
+ __61-[RTVisitMonitor _setupGeoFencesForVisit:pipelineType:error:]_block_invoke.166
+ __61-[RTVisitMonitor _setupGeoFencesForVisit:pipelineType:error:]_block_invoke_2.167
+ __61-[SMInitiatorCacheManager _cleanUpInitiatorContactLocalStore]_block_invoke.494
+ __61-[SMInitiatorCacheManager _cleanUpInitiatorContactLocalStore]_block_invoke.498
+ __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.451
+ __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.452
+ __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.453
+ __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.454
+ __62-[RTTripClusterManager fetchLearnedRoutesWithOptions:handler:]_block_invoke.439
+ __62-[RTTripClusterManager fetchLearnedRoutesWithOptions:handler:]_block_invoke_2.440
+ __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.380
+ __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.383
+ __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.384
+ __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.388
+ __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.389
+ __63-[RTTripClusterManager _fetchLearnedRoutesWithOptions:handler:]_block_invoke.431
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.320
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.323
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.324
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.326
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.329
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.334
+ __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.339
+ __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.467
+ __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.471
+ __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.472
+ __65-[SMDaemonClient startMonitoringInitiatorSafetyCacheWithHandler:]_block_invoke.54
+ __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.303
+ __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.304
+ __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.306
+ __65-[SMInitiatorService _initializeSessionWithConversation:handler:]_block_invoke.249
+ __66-[RTFeatureExtractor _getCalendarEventsWithDateInterval:outError:]_block_invoke.141
+ __66-[RTLearnedLocationStore _fetchMapItemWithMuid:predicate:handler:]_block_invoke.483
+ __66-[RTLearnedLocationStore _removeRecordsExpiredBeforeDate:handler:]_block_invoke.606
+ __66-[RTTripClusterWaypointDataStore _fetchCountForClusterID:handler:]_block_invoke.60
+ __66-[SMSafetyCacheZone createRecordsWithParticipants:qos:completion:]_block_invoke.58
+ __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.114
+ __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.120
+ __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.126
+ __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke_2.121
+ __67-[SMInitiatorCacheManager _requestSmoothedLocationsWithCompletion:]_block_invoke.400
+ __68+[RTMapItemMO updateDatabaseWithMapItem:managedObjectContext:error:]_block_invoke.62
+ __68-[RTFeatureExtractor _getMapsViewedPlacesWithDateInterval:outError:]_block_invoke.150
+ __68-[RTFeatureExtractor _getMotionActivitiesWithDateInterval:outError:]_block_invoke.154
+ __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.635
+ __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.641
+ __68-[RTLearnedLocationStore _fetchLocationOfInterestWithPlace:handler:]_block_invoke.449
+ __68-[SMSafetyCacheZone updateSafetyCacheRecordWithData:qos:completion:]_block_invoke.72
+ __69-[RTFeatureExtractor _getLocationHistoriesWithDateInterval:outError:]_block_invoke.137
+ __69-[RTPredictedContextManager _rescheduleActivityTrainWithTrainPolicy:]_block_invoke.182
+ __69-[RTTripClusterRouteStore _fetchTripClusterRouteWithContext:handler:]_block_invoke.51
+ __69-[RTTripClusterRouteStore _fetchTripClusterRouteWithContext:handler:]_block_invoke.52
+ __69-[SMInitiatorCacheManager _cancelScheduledKeyReleaseForConversation:]_block_invoke.463
+ __70-[RTLearnedLocationEngine _saveIdentifiersOfKnownPlaceTypesWithError:]_block_invoke.847
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.623
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.627
+ __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke_2.628
+ __70-[RTLearnedLocationStore _fetchLocationOfInterestWithMapItem:handler:]_block_invoke.445
+ __70-[RTLearnedLocationStore _fetchVisitsOverlappingDateInterval:handler:]_block_invoke.311
+ __70-[SMSafetyCacheZone setupZoneAndShareWithConversation:qos:completion:]_block_invoke.38
+ __70-[SMSafetyCacheZone setupZoneAndShareWithConversation:qos:completion:]_block_invoke.42
+ __71-[RTFeatureExtractor _getLocationsOfInterestWithDateInterval:outError:]_block_invoke.135
+ __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke.936
+ __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke_2.937
+ __71-[RTLearnedLocationStore _fetchLastVisitToPlaceWithIdentifier:handler:]_block_invoke.318
+ __71-[RTSynthesizedLocationStore _fetchStoredLocationsWithContext:handler:]_block_invoke.81
+ __71-[SMSuggestionsManager _fetchSuggestedSessionConfigurationWithHandler:]_block_invoke.222
+ __72-[SMSuggestionsManager _didInteractInPastWithHandle:timeInterval:error:]_block_invoke.246
+ __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.168
+ __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.172
+ __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.183
+ __73-[RTLearnedLocationStore _fetchLocationOfInterestVisitedLastWithHandler:]_block_invoke.440
+ __73-[RTLearnedLocationStore _fetchLocationOfInterestWithIdentifier:handler:]_block_invoke.441
+ __73-[RTLearnedLocationStore _fetchLocationsOfInterestWithPlaceType:handler:]_block_invoke.383
+ __73-[RTTripClusterRoadTransitionsDataStore _fetchCountForClusterID:handler:]_block_invoke.79
+ __74-[RTLearnedLocationEngine _relabelWithRelabeler:relabelerPersister:error:]_block_invoke.805
+ __74-[RTLearnedLocationStore _fetchInferredMapItemForVisitIdentifier:handler:]_block_invoke.438
+ __74-[RTLearnedLocationStore _fetchLocationOfInterestVisitedFirstWithHandler:]_block_invoke.439
+ __74-[RTTripClusterRouteStore _fetchTripClusterRouteCountWithOptions:handler:]_block_invoke.53
+ __74-[RTTripClusterRouteStore _fetchTripClusterRouteCountWithOptions:handler:]_block_invoke.54
+ __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.343
+ __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.344
+ __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.346
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.972
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.975
+ __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke_2.976
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.865
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.868
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.872
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.876
+ __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.879
+ __75-[RTLearnedLocationEngine requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.732
+ __75-[RTLearnedLocationStore _fetchCountOfVisitsToPlaceWithIdentifier:handler:]_block_invoke.319
+ __75-[RTLearnedLocationStore _fetchLocationsOfInterestUUIDsVisitedWithHandler:]_block_invoke.411
+ __75-[RTLearnedLocationStore _fetchLocationsOfInterestWithIdentifiers:handler:]_block_invoke.282
+ __76-[RTLearnedLocationEngine _appendVisitsToLocationsOfInterestModelWithError:]_block_invoke.969
+ __76-[RTLearnedLocationEngine _requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.737
+ __76-[RTLearnedLocationEngine _submitPlaceTypeClassificationFeatureInputMetrics]_block_invoke.697
+ __76-[RTLearnedLocationStore _fetchTransitionWithDestinationIdentifier:handler:]_block_invoke.354
+ __76-[RTLearnedLocationStore _fetchTransitionsBetweenStartDate:endDate:handler:]_block_invoke.348
+ __76-[RTLearnedLocationStore _fetchVisitsWithPredicate:ascending:limit:handler:]_block_invoke.291
+ __76-[RTSynthesizedLocationStore _fetchStoredLocationsCountWithContext:handler:]_block_invoke.73
+ __77+[RTLearnedLocationReconcilerPerDevice sortReconciledVisitsByMapItemQuality:]_block_invoke_3.85
+ __77-[RTFeatureExtractor _getMapsHistoricalNavigationsWithDateInterval:outError:]_block_invoke.146
+ __77-[SMSuggestionsManager _getNPLOIsWithOnlyHighConfidence:location:date:error:]_block_invoke.306
+ __79-[RTTripClusterWaypointDataStore _fetchTripClusterWaypointWithContext:handler:]_block_invoke.72
+ __79-[RTTripClusterWaypointDataStore _fetchTripClusterWaypointWithContext:handler:]_block_invoke.79
+ __79-[RTTripClusterWaypointDataStore _fetchTripClusterWaypointWithContext:handler:]_block_invoke.80
+ __79-[SMSafetyCacheZone updateAccessDataRecordWithCacheReleaseTime:qos:completion:]_block_invoke.75
+ __81-[RTMapItemManager mapItemsFromLocalBluePOIResult:withConfidenceThreshold:error:]_block_invoke.18
+ __81-[RTMapItemManager mapItemsFromLocalBluePOIResult:withConfidenceThreshold:error:]_block_invoke.19
+ __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1017
+ __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1018
+ __83-[RTLearnedLocationEngine _recoverKnownPlaceTypesWithPlaceTypeClassifier:outError:]_block_invoke.885
+ __83-[RTLearnedLocationStore _fetchCountOfVisitsToPlaceWithIdentifier:endDate:handler:]_block_invoke.330
+ __83-[RTLearnedLocationStore _fetchLocationsOfInterestWithinDistance:location:handler:]_block_invoke.379
+ __84-[SMSuggestionsMetricsManager _getNPLOIsWithOnlyHighConfidence:location:date:error:]_block_invoke.155
+ __85-[RTTripClusterManager _findRouteFromCurrentLocation:options:queryStartTime:handler:]_block_invoke.356
+ __85-[SMSuggestionsMetricsManager _getSuggestionsCountSelectedForPastDate:endDate:error:]_block_invoke.138
+ __86-[RTLearnedLocationStore _fetchVisitsWithIncompletePlacesForCurrentDeviceWithHandler:]_block_invoke.476
+ __91-[RTLearnedLocationStore _fetchEntityAsDictionaryWithEntityName:propertiesToFetch:handler:]_block_invoke.649
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.132
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.141
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.145
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.152
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.155
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.157
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.166
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.142
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.146
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.153
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.156
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.158
+ __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.167
+ __93-[RTLearnedLocationStore _fetchLocationsOfInterestWithVisitsWithinDistance:location:handler:]_block_invoke.462
+ __93-[RTTripClusterRoadTransitionsDataStore _fetchTripClusterRoadTransitionsWithContext:handler:]_block_invoke.93
+ __94-[RTLearnedLocationStore _fetchLocationOfInterestTransitionsBetweenStartDate:endDate:handler:]_block_invoke.463
+ __97-[RTFeatureExtractor _getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:]_block_invoke.120
+ __97-[RTFeatureExtractor _getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:]_block_invoke.126
+ __97-[RTFeatureExtractor _getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:]_block_invoke.128
+ __98-[RTLearnedLocationEngine _fetchCloudCurrentDeviceVisitsBetweenStartDate:endDate:ascending:error:]_block_invoke.594
+ __98-[RTLearnedLocationEngine _fetchCloudCurrentDeviceVisitsBetweenStartDate:endDate:ascending:error:]_block_invoke.598
+ __OBJC_$_CLASS_METHODS_RTMapItemManager
+ __OBJC_$_INSTANCE_VARIABLES_RTTripClusterWaypointDataStore
+ ___124-[RTPersistenceMigrator __executeImportStepWithSourceStore:sourceCoordinator:destinationStore:destinationCoordinator:model:]_block_invoke
+ ___124-[RTPersistenceMigrator __executeImportStepWithSourceStore:sourceCoordinator:destinationStore:destinationCoordinator:model:]_block_invoke_2
+ ___126-[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:refreshAOI:handler:]_block_invoke
+ ___126-[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:refreshAOI:handler:]_block_invoke_2
+ ___127-[RTLearnedLocationStore _learnedLocationsOfInterestFromLearnedLocationsOfInterestMO:context:includeVisits:includeTransitions:]_block_invoke
+ ___132+[RTUserCurationMetrics collectMetricsForAppliedLabel:curatedVisit:learnedLocationStore:distanceCalculator:applicationResult:error:]_block_invoke
+ ___136-[RTTripClusterProcessor updateClusterRouteUsingWaypointsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:]_block_invoke
+ ___35-[RTDataSerializer purgeWithError:]_block_invoke
+ ___44-[RTPersistenceMigrator _executePrepareStep]_block_invoke
+ ___52-[RTPlaceInferenceManager _onSyncedPlaceInferences:]_block_invoke_2
+ ___57-[RTLearnedLocationStore processExternalMapItem:handler:]_block_invoke
+ ___57-[RTLearnedLocationStore processExternalMapItem:handler:]_block_invoke_2
+ ___61-[RTVehicleLocationProvider _onExternalVehicleEventReceived:]_block_invoke
+ ___61-[RTVehicleLocationProvider _onExternalVehicleEventReceived:]_block_invoke_2
+ ___65-[RTTripClusterRouteStore getTripClusterRouteCountWithClusterID:]_block_invoke
+ ___70-[RTFeatureExtractor _fetchLocationsOfInterestWithPlaceTypes:handler:]_block_invoke
+ ___70-[RTTripClusterManager _fetchLearnedRoutesWithOptionsDefault:handler:]_block_invoke
+ ___71-[RTLearnedLocationEngine _updateLearnedPlaceWithGeomapItemIdentifier:]_block_invoke
+ ___73-[RTPredictedContextManager _startTrainingDurationCapTimerWithStartTime:]_block_invoke
+ ___73-[RTTripClusterRoadTransitionsDataStore _fetchCountForClusterID:handler:]_block_invoke
+ ___74-[RTLearnedLocationStore fetchLocationsOfInterestWithIdentifiers:handler:]_block_invoke
+ ___74-[RTPredictedContextManager _handleTrainingDurationCapTimerWithStartTime:]_block_invoke
+ ___74-[RTTripClusterRouteStore _fetchTripClusterRouteCountWithOptions:handler:]_block_invoke
+ ___75-[RTLearnedLocationStore _fetchLocationsOfInterestWithIdentifiers:handler:]_block_invoke
+ ___75-[RTTripClusterRouteStore fetchTripClusterRouteCountWithClusterID:handler:]_block_invoke
+ ___76-[RTLearnedLocationManager fetchLocationsOfInterestWithIdentifiers:handler:]_block_invoke
+ ___78-[RTTripClusterWaypointDataStore getTripClusterWaypointDataCountForClusterID:]_block_invoke_2
+ ___80-[RTSynthesizedLocationStore _storeLocationsForBatch:batchNo:batchSize:handler:]_block_invoke
+ ___80-[RTSynthesizedLocationStore _storeLocationsForBatch:batchNo:batchSize:handler:]_block_invoke_2
+ ___81-[RTLearnedLocationEngine _isUpdateLearnedPlaceWithGeomapItemIdentifierRequired:]_block_invoke
+ ___92-[RTTripClusterRoadTransitionsDataStore getTripClusterRoadTransitionsDataCountForClusterID:]_block_invoke
+ ___97-[RTFeatureExtractor _getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:]_block_invoke
+ ___block_descriptor_104_e8_32s40s48s56s64bs72r80r88r_e5_v8?0l
+ ___block_descriptor_32_e57_q24?0"RTTripClusterWaypoint"8"RTTripClusterWaypoint"16l
+ ___block_descriptor_56_e8_32s40r_e24_v32?0"NSError"8Q16^B24l
+ ___block_descriptor_56_e8_32s40s48s_e33_v16?0"CLTripSegmentOutputData"8l
+ ___block_descriptor_64_e8_32bs40r48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40bs48r56r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_64_e8_32s40s48r_e31_v24?0"RTMapItem"8"NSError"16l
+ ___block_descriptor_66_e8_32s40s48s56r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40bs48r56r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_72_e8_32s40r48r56r64r_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48r56r_e31_v24?0"RTMapItem"8"NSError"16l
+ ___block_descriptor_73_e8_32s40s48bs56r64r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_80_e8_32s40s48bs_e17_v16?0"NSError"8l
+ ___block_descriptor_80_e8_32s40s48s56s64r72r_e31_v24?0"RTMapItem"8"NSError"16l
+ ___block_descriptor_80_e8_32s40s48s56s64r_e31_v24?0"RTMapItem"8"NSError"16l
+ ___block_descriptor_83_e8_32s40s48s56bs_e32_v16?0"NSManagedObjectContext"8l
+ ___block_descriptor_93_e8_32s40s48s56s64s72bs_e5_v8?0l
+ ___block_descriptor_97_e8_32s40s48s56bs64r72r80r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64b72r80r88r
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.1014
+ __block_literal_global.1021
+ __block_literal_global.103
+ __block_literal_global.1046
+ __block_literal_global.1295
+ __block_literal_global.140
+ __block_literal_global.147
+ __block_literal_global.1491
+ __block_literal_global.155
+ __block_literal_global.193
+ __block_literal_global.195
+ __block_literal_global.199
+ __block_literal_global.203
+ __block_literal_global.214
+ __block_literal_global.243
+ __block_literal_global.245
+ __block_literal_global.251
+ __block_literal_global.311
+ __block_literal_global.326
+ __block_literal_global.386
+ __block_literal_global.403
+ __block_literal_global.413
+ __block_literal_global.459
+ __block_literal_global.469
+ __block_literal_global.634
+ __block_literal_global.677
+ __block_literal_global.706
+ __block_literal_global.711
+ __block_literal_global.714
+ __block_literal_global.717
+ __block_literal_global.731
+ __block_literal_global.751
+ __block_literal_global.87
+ __handleShareAllLocationsChanged_block_invoke.1060
+ _kRTBluePOIQueryEventAppIdentifier
+ _kRTBluePOIQueryEventAppIdentifierInternal
+ _kRTBluePOIQueryEventAppIdentifierUnknown
+ _kRTPredictedContextMetricsKeyLastTrainingResultMask
+ _kRTPredictedContextMetricsKeyTrainingTimeSinceLastSuccess
+ _objc_msgSend$_changeCountForManagedObjectContext:currentExporterToken:error:
+ _objc_msgSend$_countChangesInTransactionsFromContext:store:startingToken:error:
+ _objc_msgSend$_createXPCActivityCriteriaWithInterval:gracePeriod:allowBattery:requiresClassA:requiresClassB:delay:
+ _objc_msgSend$_fetchHistoryTransactionBatchFromContext:store:fromToken:limit:error:
+ _objc_msgSend$_fetchLearnedRoutesWithOptionsDefault:handler:
+ _objc_msgSend$_fetchLocationsOfInterestWithIdentifiers:handler:
+ _objc_msgSend$_fetchTripClusterRouteCountWithOptions:handler:
+ _objc_msgSend$_getLOIsUUIDsFromVisits:
+ _objc_msgSend$_getLocationsOfInterestFromVisitedLOIsUUIDs:includeKnownPlaceType:outError:
+ _objc_msgSend$_handleTrainingDurationCapTimerWithStartTime:
+ _objc_msgSend$_invalidateTrainingDurationCapTimer
+ _objc_msgSend$_isMatchingODPair:tripCluster2:distanceCalculator:
+ _objc_msgSend$_isUpdateLearnedPlaceWithGeomapItemIdentifierRequired:
+ _objc_msgSend$_learnedLocationsOfInterestFromLearnedLocationsOfInterestMO:context:includeVisits:includeTransitions:
+ _objc_msgSend$_migrateLegacyTrainPolicyFromInteger:
+ _objc_msgSend$_shouldFilterError:
+ _objc_msgSend$_startTrainingDurationCapTimerWithStartTime:
+ _objc_msgSend$_storeLocationsByBatches:handler:
+ _objc_msgSend$_storeLocationsForBatch:batchNo:batchSize:handler:
+ _objc_msgSend$_submitMetricsForApplicationOfCuratedLabel:visit:result:
+ _objc_msgSend$_trainingDurationCapInterval
+ _objc_msgSend$_updateLastVehicleEventAndNotify:
+ _objc_msgSend$_updateLearnedPlaceWithGeomapItemIdentifier:
+ _objc_msgSend$aoiRefreshBackoffInterval
+ _objc_msgSend$bulkFetchMapItemMOsByIdentifiers:context:error:
+ _objc_msgSend$collectMetricsForAppliedLabel:curatedVisit:learnedLocationStore:distanceCalculator:applicationResult:error:
+ _objc_msgSend$constructRouteFromWaypoints:forRouteID:withOptions:outputHandler:completionHandler:
+ _objc_msgSend$deferClusterProcessing:
+ _objc_msgSend$deleteTripClusterRoadTransitionsWithClusterID:maxDeleteAttempts:
+ _objc_msgSend$deleteTripClusterRouteWithClusterID:maxDeleteAttempts:
+ _objc_msgSend$deleteTripClusterWaypointWithClusterID:maxDeleteAttempts:
+ _objc_msgSend$deleteWaypointsForClustersWithDuplicateWaypoints:tripClusterWaypointStore:tripClusterRouteStore:tripClusterRouteTransitionsStore:minimumTraversalCountForLearnedRoutes:
+ _objc_msgSend$distanceToNearestAOILowerBound
+ _objc_msgSend$distanceToRefreshAOI
+ _objc_msgSend$divideArray:intoChunks:
+ _objc_msgSend$doubleValueForFactor:
+ _objc_msgSend$enableWalkBikeClustering
+ _objc_msgSend$exceptionHandlingPolicyToString:
+ _objc_msgSend$fetchLocationsOfInterestWithIdentifiers:handler:
+ _objc_msgSend$fetchTripClusterRouteCountWithClusterID:handler:
+ _objc_msgSend$fillInRouteLocationsForClustersInStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRoadTransitionsStore:minimumTraversalCountForLearnedRoutes:
+ _objc_msgSend$firstResultOnly
+ _objc_msgSend$generateMissingRoutesForClusters
+ _objc_msgSend$geoMapItemIdentifier
+ _objc_msgSend$getTripClusterRoadTransitionsDataCountForClusterID:
+ _objc_msgSend$getTripClusterRouteCountWithClusterID:
+ _objc_msgSend$getWaypointDataFromWaypoints:maxWaypointsPerChunk:
+ _objc_msgSend$handleCoreDataException:outError:
+ _objc_msgSend$hasAOIInferenceError
+ _objc_msgSend$hasStorageFullError
+ _objc_msgSend$inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:refreshAOI:handler:
+ _objc_msgSend$initWithAscending:sortIndex:submissionDateInterval:visitDateInterval:limit:
+ _objc_msgSend$initWithAuthorizationManager:contactsManager:defaultsManager:deviceLocationPredictor:distanceCalculator:healthKitManager:learnedLocationStore:learnedLocationManager:locationManager:mapServiceManager:messagingService:motionActivityManager:navigationManager:platform:visitManager:visitConsolidator:sessionStore:suggestionsStore:suggestionsHelper:appDeletionManager:trialManager:
+ _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:geoMapItemIdentifier:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:
+ _objc_msgSend$initWithPOIConfidences:aoiConfidences:distanceToNearestAOILowerBound:referenceLocation:queryTime:
+ _objc_msgSend$isBluePOITileNotAvailableError
+ _objc_msgSend$lastAOIRefreshResult
+ _objc_msgSend$maxCleanUpOperationsCountPerRun
+ _objc_msgSend$maxDeletionAttemptsForClusterData
+ _objc_msgSend$maxRouteRehydrationsCountPerRun
+ _objc_msgSend$modelBinPath
+ _objc_msgSend$nextAOIRefreshDate
+ _objc_msgSend$pendingInterruptSource
+ _objc_msgSend$placeMapItemIdentifiersFromLearnedLocationsOfInterestMO:
+ _objc_msgSend$processExternalMapItem:handler:
+ _objc_msgSend$purgeWithError:
+ _objc_msgSend$refresh
+ _objc_msgSend$refreshAllObjects
+ _objc_msgSend$rehydrateRouteLocationsFromWaypoints
+ _objc_msgSend$sendSuggestionsConversionEventForSuggestion:selected:sessionStarted:
+ _objc_msgSend$setAoiRefreshBackoffInterval:
+ _objc_msgSend$setAttributes:ofItemAtPath:error:
+ _objc_msgSend$setDistanceToRefreshAOI:
+ _objc_msgSend$setGeoMapItemIdentifier:
+ _objc_msgSend$setLastAOIRefreshResult:
+ _objc_msgSend$setNextAOIRefreshDate:
+ _objc_msgSend$setPendingInterruptSource:
+ _objc_msgSend$setShouldDeferClusterProcessing:
+ _objc_msgSend$setTrainingDurationCapTimer:
+ _objc_msgSend$shouldDeferClusterProcessing
+ _objc_msgSend$shouldRefreshAOIAtLocation:
+ _objc_msgSend$suggestionsMetricsManager
+ _objc_msgSend$trainingDurationCapTimer
+ _objc_msgSend$trialManager
+ _objc_msgSend$updateClusterRouteUsingWaypointsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:
- +[RTTripClusterWaypoint getWaypointDataFromWaypoints:]
- +[RTUserCurationMetrics collectMetricsForAppliedUserCuration:curatedVisit:learnedLocationStore:distanceCalculator:error:]
- -[RTLearnedLocationEngine _harvestFeedbackData]
- -[RTMapItemManager createMapItemFromMapItem:]
- -[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:handler:]
- -[RTMapsSupportManager _fetchReviewedPlacesWithOptions:handler:]
- -[RTMapsSupportManager _fetchReviewedPlacesWrapperWithOptions:handler:]
- -[RTMapsSupportManager fetchReviewedPlacesWithOptions:handler:]
- -[RTPersistenceMirroringManager _changeCountForManagedObjectContext:currentExporterToken:excludeImport:error:]
- -[RTPersistenceMirroringManager _createHistoryChangeRequestWithManagedObjectContext:currentExporterToken:excludeImport:store:]
- -[RTReviewedPlace .cxx_destruct]
- -[RTReviewedPlace description]
- -[RTReviewedPlace hasUserReviewed]
- -[RTReviewedPlace initWithMuid:lastSuggestedReviewDate:hasUserReviewed:modifiedDate:]
- -[RTReviewedPlace init]
- -[RTReviewedPlace lastSuggestedReviewDate]
- -[RTReviewedPlace modifiedDate]
- -[RTReviewedPlace muid]
- -[RTTripClusterWaypointDataStore initWithPersistenceManager:]
- -[RTTripSegmentProvider _isMatchingODPair:tripCluster2:]
- -[SMSuggestionsManager initWithAuthorizationManager:contactsManager:defaultsManager:deviceLocationPredictor:distanceCalculator:healthKitManager:learnedLocationStore:learnedLocationManager:locationManager:mapServiceManager:messagingService:motionActivityManager:navigationManager:platform:visitManager:visitConsolidator:sessionStore:suggestionsStore:suggestionsHelper:appDeletionManager:]
- GCC_except_table107
- GCC_except_table111
- GCC_except_table123
- GCC_except_table130
- GCC_except_table151
- GCC_except_table163
- GCC_except_table166
- GCC_except_table169
- GCC_except_table187
- GCC_except_table190
- GCC_except_table209
- GCC_except_table211
- GCC_except_table226
- GCC_except_table227
- GCC_except_table236
- GCC_except_table237
- GCC_except_table249
- GCC_except_table254
- GCC_except_table260
- GCC_except_table266
- GCC_except_table282
- GCC_except_table289
- GCC_except_table291
- GCC_except_table295
- GCC_except_table299
- GCC_except_table304
- GCC_except_table308
- GCC_except_table311
- GCC_except_table343
- GCC_except_table421
- GCC_except_table430
- GCC_except_table99
- OBJC_IVAR_$_RTReviewedPlace._hasUserReviewed
- OBJC_IVAR_$_RTReviewedPlace._lastSuggestedReviewDate
- OBJC_IVAR_$_RTReviewedPlace._modifiedDate
- OBJC_IVAR_$_RTReviewedPlace._muid
- _OBJC_CLASS_$_MSReviewedPlaceRequest
- _OBJC_CLASS_$_RTReviewedPlace
- _OBJC_METACLASS_$_RTReviewedPlace
- __101-[RTBluePOIMonitor _updateLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:error:]_block_invoke.86
- __101-[RTLearnedLocationStore _fetchCountOfVisitsToLocationOfInterestWithIdentifier:dateInterval:handler:]_block_invoke.325
- __102-[RTLearnedLocationReconcilerPerDevice collapseReconciledVisitsToLocationsOfInterest:context:handler:]_block_invoke.94
- __103-[SMSuggestionsManager _registerForPedometerNotificationsForLearnedLocationOfInterest:startDate:error:]_block_invoke.111
- __128-[RTPlaceInferenceManager _savePlaceInferenceQueriesFromInferredMapItems:inferenceErrorCode:referenceLocation:options:outError:]_block_invoke.244
- __131-[RTBluePOIMonitor _fetchLocalMapItemsFromReferenceLocation:locations:accessPoints:signalEnv:skipAggregation:collectMetrics:error:]_block_invoke.96
- __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.53
- __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.73
- __133-[RTBluePOIMonitor localBluePOIResultForReferenceLocation:locations:accessPoints:signalEnv:tileRequestPriority:collectMetrics:error:]_block_invoke.77
- __144-[RTLearnedLocationStore _fetchLocationsOfInterestVisitedBetweenStartDate:endDate:includePlaceholders:includeVisits:includeTransitions:handler:]_block_invoke.388
- __144-[RTLearnedLocationStore _fetchLocationsOfInterestVisitedBetweenStartDate:endDate:includePlaceholders:includeVisits:includeTransitions:handler:]_block_invoke.393
- __145+[RTLearnedLocationEngine submitVisitLabelingMetricsForLabelingRetried:labelingSkipped:revGeoCalled:bluePOICalled:unlabeledVisit:visitAge:error:]_block_invoke.986
- __148-[RTPlaceInferenceManager sendPlaceInferenceMetrics:inferredMapItems:fusedMapItems:fallbackInferredMapItems:finalPlaceInferences:referenceLocation:]_block_invoke.265
- __148-[RTPlaceInferenceManager sendPlaceInferenceMetrics:inferredMapItems:fusedMapItems:fallbackInferredMapItems:finalPlaceInferences:referenceLocation:]_block_invoke.276
- __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.288
- __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.289
- __229-[RTTripClusterProcessor updateClusterRouteUsingClusterRoadTransitionsWithClusterID:tripClusterStore:tripClusterRouteStore:tripClusterWaypointStore:tripClusterRouteTransitionsStore:startLat:startLon:endLat:endLon:traversalCount:]_block_invoke.293
- __27-[RTLifeCycleManager _exit]_block_invoke.714
- __27-[RTLifeCycleManager _exit]_block_invoke.720
- __27-[RTLifeCycleManager _exit]_block_invoke.725
- __27-[RTLifeCycleManager _exit]_block_invoke_2.721
- __279-[SMDaemonClient initWithQueue:authorizationManager:defaultsManager:distanceCalculator:platform:initiatorService:messagingService:receiverService:sessionStore:suggestionsManager:suggestionsHelper:suggestionsStore:eligibilityChecker:deviceConfigurationChecker:appDeletionManager:]_block_invoke.16
- __279-[SMDaemonClient initWithQueue:authorizationManager:defaultsManager:distanceCalculator:platform:initiatorService:messagingService:receiverService:sessionStore:suggestionsManager:suggestionsHelper:suggestionsStore:eligibilityChecker:deviceConfigurationChecker:appDeletionManager:]_block_invoke_2.17
- __28-[RTLifeCycleManager _start]_block_invoke.699
- __28-[RTLifeCycleManager _start]_block_invoke.705
- __28-[RTLifeCycleManager _start]_block_invoke.708
- __28-[RTLifeCycleManager _start]_block_invoke.711
- __37-[SMInitiatorService _onWorkoutPause]_block_invoke.236
- __40-[SMInitiatorService _onDeletedMessage:]_block_invoke.206
- __41-[RTVisitManager _simulateVisit:handler:]_block_invoke.191
- __43-[RTPredictedContextManager _storeRequest:]_block_invoke.533
- __44-[RTBluePOIMonitor _processWifiScanResults:]_block_invoke.36
- __44-[RTLearnedLocationStore _clearWithHandler:]_block_invoke.594
- __45-[SMInitiatorService _onDeletedConversation:]_block_invoke.209
- __46-[RTTripClusterManager computeCloudSyncMetric]_block_invoke.243
- __46-[RTTripClusterManager computeCloudSyncMetric]_block_invoke.245
- __46-[RTTripClusterManager computeCloudSyncMetric]_block_invoke.246
- __47-[RTLearnedLocationEngine _harvestFeedbackData]_block_invoke.598
- __47-[RTLearnedLocationStore _removePlace:handler:]_block_invoke.487
- __47-[SMClientListener _setupConnection:forClient:]_block_invoke.283
- __48-[RTFeatureExtractor _getHomeKitHomesWithError:]_block_invoke.151
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.164
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.166
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.168
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.170
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke.172
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.165
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.167
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.169
- __49-[SMInitiatorService _purgePredating:completion:]_block_invoke_2.171
- __49-[SMInitiatorService _startInitializationProcess]_block_invoke.186
- __49-[SMInitiatorService _startInitializationProcess]_block_invoke.195
- __49-[SMInitiatorService _startInitializationProcess]_block_invoke_2.198
- __51-[RTLearnedLocationEngine _getDailyTrainingMetrics]_block_invoke.895
- __51-[RTLearnedLocationEngine _teardownTrainingMetrics]_block_invoke.962
- __51-[RTPredictedContextManager _convertContextResult:]_block_invoke.343
- __51-[RTPredictedContextManager _convertContextResult:]_block_invoke.347
- __51-[SMInitiatorCacheManager _setupFetchOnZoneUpdates]_block_invoke.238
- __51-[SMInitiatorCacheManager _uploadCache:completion:]_block_invoke.407
- __51-[SMInitiatorCacheManager _uploadCache:completion:]_block_invoke.411
- __52-[RTLearnedLocationEngine _createLOIForPlace:error:]_block_invoke.1010
- __52-[RTPlaceInferenceManager _onSyncedPlaceInferences:]_block_invoke.217
- __53-[RTLearnedLocationStore _fetchLastVisitWithHandler:]_block_invoke.313
- __53-[RTPredictedContextManager _filterResult:forClient:]_block_invoke.520
- __53-[RTPredictedContextManager _filterResult:forClient:]_block_invoke.527
- __53-[RTVisitMonitor fetchVisitsFromDate:toDate:handler:]_block_invoke.135
- __54-[RTLearnedLocationStore _fetchVisitsToPlace:handler:]_block_invoke.299
- __54-[RTLearnedLocationStore _removeUnreferencedMapItems:]_block_invoke.598
- __54-[RTLearnedLocationStore _removeUnreferencedMapItems:]_block_invoke_2.599
- __54-[SMDaemonClient connection:handleInvocation:isReply:]_block_invoke.38
- __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.225
- __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.226
- __54-[SMInitiatorService _onHealthKitManagerNotification:]_block_invoke.230
- __55-[RTLearnedLocationEngine _retrainVisitsWithoutPlaces:]_block_invoke.972
- __55-[RTLearnedLocationEngine trainForReason:mode:handler:]_block_invoke.696
- __55-[RTLearnedLocationStore __removeUnreferencedMapItems:]_block_invoke.617
- __55-[RTLearnedLocationStore __removeUnreferencedMapItems:]_block_invoke.635
- __55-[RTVisitManager fetchStoredVisitsWithOptions:handler:]_block_invoke_2.134
- __55-[SMInitiatorCacheManager _schedulePeriodicCacheUpdate]_block_invoke.351
- __55-[SMInitiatorCacheManager _schedulePeriodicCacheUpdate]_block_invoke.352
- __55-[SMInitiatorService _fetchSOSReceiversWithCompletion:]_block_invoke.254
- __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.831
- __57-[RTLearnedLocationEngine _purgeWithReferenceDate:error:]_block_invoke.832
- __57-[RTVisitManager _registerXpcActivityFindPointOfInterest]_block_invoke.145
- __57-[RTVisitManager _registerXpcActivityFindPointOfInterest]_block_invoke_2.146
- __57-[SMInitiatorCacheManager _setupShareZoneWithCompletion:]_block_invoke.243
- __57-[SMInitiatorCacheManager _storeInitiatorContactInStore:]_block_invoke.466
- __57-[SMInitiatorCacheManager updateCacheUpdateBackstopTimer]_block_invoke.462
- __57-[SMInitiatorCacheManager updateCacheUpdateBackstopTimer]_block_invoke.463
- __57-[SMInitiatorService _setupOncePersistenceStackAvailable]_block_invoke.133
- __57-[SMInitiatorService _setupOncePersistenceStackAvailable]_block_invoke.135
- __58-[RTPredictedContextManager _evaluateTrainErrorForResult:]_block_invoke.170
- __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.371
- __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.375
- __58-[SMInitiatorCacheManager _updateCacheDataWithCompletion:]_block_invoke.378
- __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.303
- __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.304
- __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.307
- __58-[SMInitiatorCacheManager processSessionStartInfoRequest:]_block_invoke.310
- __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.195
- __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.202
- __58-[SMSuggestionsManager _suppressSuggestion:context:error:]_block_invoke.206
- __59-[RTLearnedLocationStore _fetchVisitIdentifiersIn:handler:]_block_invoke.333
- __59-[RTLearnedLocationStore _logCloudStoreWithReason:handler:]_block_invoke.669
- __59-[RTLearnedLocationStore _logLocalStoreWithReason:handler:]_block_invoke.665
- __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.178
- __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.188
- __59-[SMInitiatorCacheManager initializeSessionWithCompletion:]_block_invoke.205
- __59-[SMSuggestionsManager _isFirstTimeUserOfZelkovaWithError:]_block_invoke.270
- __60-[RTPlaceInferenceManager _placeInferencesForOptions:error:]_block_invoke.238
- __60-[RTPlaceInferenceManager _placeInferencesForOptions:error:]_block_invoke.240
- __60-[RTStore _fetchReadableObjectsOfType:fetchRequest:handler:]_block_invoke.194
- __60-[RTStore _fetchReadableObjectsOfType:fetchRequest:handler:]_block_invoke.200
- __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.391
- __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.392
- __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.395
- __60-[SMInitiatorCacheManager _fetchDeviceStatusWithCompletion:]_block_invoke.396
- __61-[RTLearnedLocationStore _removeVisitWithIdentifier:handler:]_block_invoke.576
- __61-[RTVisitMonitor _setupGeoFencesForVisit:pipelineType:error:]_block_invoke.163
- __61-[RTVisitMonitor _setupGeoFencesForVisit:pipelineType:error:]_block_invoke_2.164
- __61-[SMInitiatorCacheManager _cleanUpInitiatorContactLocalStore]_block_invoke.476
- __61-[SMInitiatorCacheManager _cleanUpInitiatorContactLocalStore]_block_invoke.480
- __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.433
- __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.434
- __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.435
- __61-[SMInitiatorCacheManager _scheduleKeyReleaseWithCompletion:]_block_invoke.436
- __62-[RTTripClusterManager fetchLearnedRoutesWithOptions:handler:]_block_invoke.440
- __62-[RTTripClusterManager fetchLearnedRoutesWithOptions:handler:]_block_invoke_2.441
- __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.360
- __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.363
- __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.364
- __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.368
- __62-[SMInitiatorCacheManager _periodicCacheUpdateWithCompletion:]_block_invoke.369
- __63-[RTTripClusterManager _fetchLearnedRoutesWithOptions:handler:]_block_invoke.432
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.308
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.311
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.312
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.314
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.317
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.322
- __64-[RTPredictedContextManager _convertLocationOfInterest:sources:]_block_invoke.327
- __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.457
- __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.460
- __64-[RTPredictedContextMetricsManager _onDailyMetricsNotification:]_block_invoke.461
- __65-[SMDaemonClient startMonitoringInitiatorSafetyCacheWithHandler:]_block_invoke.51
- __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.282
- __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.283
- __65-[SMInitiatorCacheManager onSessionStateChanged:forActiveDevice:]_block_invoke.285
- __65-[SMInitiatorService _initializeSessionWithConversation:handler:]_block_invoke.246
- __66-[RTFeatureExtractor _getCalendarEventsWithDateInterval:outError:]_block_invoke.129
- __66-[RTLearnedLocationStore _fetchMapItemWithMuid:predicate:handler:]_block_invoke.466
- __66-[RTLearnedLocationStore _removeRecordsExpiredBeforeDate:handler:]_block_invoke.590
- __66-[RTTripClusterWaypointDataStore _fetchCountForClusterID:handler:]_block_invoke.54
- __66-[SMSafetyCacheZone createRecordsWithParticipants:qos:completion:]_block_invoke.49
- __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.105
- __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.111
- __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke.117
- __67-[RTPredictedContextManager _registerActivityTrainWithTrainPolicy:]_block_invoke_2.112
- __67-[SMInitiatorCacheManager _requestSmoothedLocationsWithCompletion:]_block_invoke.382
- __68+[RTMapItemMO updateDatabaseWithMapItem:managedObjectContext:error:]_block_invoke.56
- __68-[RTFeatureExtractor _getMapsViewedPlacesWithDateInterval:outError:]_block_invoke.138
- __68-[RTFeatureExtractor _getMotionActivitiesWithDateInterval:outError:]_block_invoke.142
- __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.645
- __68-[RTLearnedLocationEngine _processVisits:forLastLearnedVisit:error:]_block_invoke.646
- __68-[RTLearnedLocationStore _fetchLocationOfInterestWithPlace:handler:]_block_invoke.432
- __68-[SMSafetyCacheZone updateSafetyCacheRecordWithData:qos:completion:]_block_invoke.63
- __69-[RTFeatureExtractor _getLocationHistoriesWithDateInterval:outError:]_block_invoke.125
- __69-[RTPredictedContextManager _rescheduleActivityTrainWithTrainPolicy:]_block_invoke.173
- __69-[RTTripClusterRouteStore _fetchTripClusterRouteWithContext:handler:]_block_invoke.48
- __69-[RTTripClusterRouteStore _fetchTripClusterRouteWithContext:handler:]_block_invoke.49
- __69-[SMInitiatorCacheManager _cancelScheduledKeyReleaseForConversation:]_block_invoke.445
- __70-[RTLearnedLocationEngine _saveIdentifiersOfKnownPlaceTypesWithError:]_block_invoke.852
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.628
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke.632
- __70-[RTLearnedLocationEngine _updateUnlabeledVisitsWithPlaceInformation:]_block_invoke_2.633
- __70-[RTLearnedLocationStore _fetchLocationOfInterestWithMapItem:handler:]_block_invoke.428
- __70-[RTLearnedLocationStore _fetchVisitsOverlappingDateInterval:handler:]_block_invoke.310
- __70-[SMSafetyCacheZone setupZoneAndShareWithConversation:qos:completion:]_block_invoke.34
- __70-[SMSafetyCacheZone setupZoneAndShareWithConversation:qos:completion:]_block_invoke.35
- __71-[RTFeatureExtractor _getLocationsOfInterestWithDateInterval:outError:]_block_invoke.120
- __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke.941
- __71-[RTLearnedLocationEngine performPurgeOfType:referenceDate:completion:]_block_invoke_2.942
- __71-[RTLearnedLocationStore _fetchLastVisitToPlaceWithIdentifier:handler:]_block_invoke.317
- __71-[RTSynthesizedLocationStore _fetchStoredLocationsWithContext:handler:]_block_invoke.77
- __71-[SMSuggestionsManager _fetchSuggestedSessionConfigurationWithHandler:]_block_invoke.219
- __72-[SMSuggestionsManager _didInteractInPastWithHandle:timeInterval:error:]_block_invoke.243
- __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.165
- __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.169
- __72-[SMSuggestionsManager _showSuggestionsDetectionUIWithSuggestion:error:]_block_invoke.180
- __73-[RTLearnedLocationStore _fetchLocationOfInterestVisitedLastWithHandler:]_block_invoke.423
- __73-[RTLearnedLocationStore _fetchLocationOfInterestWithIdentifier:handler:]_block_invoke.424
- __73-[RTLearnedLocationStore _fetchLocationsOfInterestWithPlaceType:handler:]_block_invoke.372
- __74-[RTLearnedLocationEngine _relabelWithRelabeler:relabelerPersister:error:]_block_invoke.810
- __74-[RTLearnedLocationStore _fetchInferredMapItemForVisitIdentifier:handler:]_block_invoke.421
- __74-[RTLearnedLocationStore _fetchLocationOfInterestVisitedFirstWithHandler:]_block_invoke.422
- __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.322
- __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.323
- __74-[SMInitiatorCacheManager _sendKeyReleaseMessageForIsSecondarySOSTrigger:]_block_invoke.325
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.977
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke.980
- __75-[RTLearnedLocationEngine _appendVisits:lastVisit:lastTransition:outError:]_block_invoke_2.981
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.870
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.873
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.877
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.881
- __75-[RTLearnedLocationEngine _refreshMapItemsForLocationsOfInterestWithError:]_block_invoke.884
- __75-[RTLearnedLocationEngine requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.737
- __75-[RTLearnedLocationStore _fetchCountOfVisitsToPlaceWithIdentifier:handler:]_block_invoke.318
- __75-[RTLearnedLocationStore _fetchLocationsOfInterestUUIDsVisitedWithHandler:]_block_invoke.394
- __76-[RTLearnedLocationEngine _appendVisitsToLocationsOfInterestModelWithError:]_block_invoke.974
- __76-[RTLearnedLocationEngine _requestTrainLocationsOfInterestModelWithHandler:]_block_invoke.742
- __76-[RTLearnedLocationEngine _submitPlaceTypeClassificationFeatureInputMetrics]_block_invoke.702
- __76-[RTLearnedLocationStore _fetchTransitionWithDestinationIdentifier:handler:]_block_invoke.353
- __76-[RTLearnedLocationStore _fetchTransitionsBetweenStartDate:endDate:handler:]_block_invoke.347
- __76-[RTLearnedLocationStore _fetchVisitsWithPredicate:ascending:limit:handler:]_block_invoke.290
- __76-[RTSynthesizedLocationStore _fetchStoredLocationsCountWithContext:handler:]_block_invoke.69
- __77-[RTFeatureExtractor _getMapsHistoricalNavigationsWithDateInterval:outError:]_block_invoke.134
- __77-[SMSuggestionsManager _getNPLOIsWithOnlyHighConfidence:location:date:error:]_block_invoke.303
- __79-[RTTripClusterWaypointDataStore _fetchTripClusterWaypointWithContext:handler:]_block_invoke.66
- __79-[RTTripClusterWaypointDataStore _fetchTripClusterWaypointWithContext:handler:]_block_invoke.67
- __79-[SMSafetyCacheZone updateAccessDataRecordWithCacheReleaseTime:qos:completion:]_block_invoke.66
- __81-[RTMapItemManager mapItemsFromLocalBluePOIResult:withConfidenceThreshold:error:]_block_invoke.16
- __81-[RTMapItemManager mapItemsFromLocalBluePOIResult:withConfidenceThreshold:error:]_block_invoke.17
- __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1022
- __82-[RTLearnedLocationEngine _findVisitsAssociatedWithHistoricalVisitCuration:error:]_block_invoke.1023
- __83-[RTLearnedLocationEngine _recoverKnownPlaceTypesWithPlaceTypeClassifier:outError:]_block_invoke.890
- __83-[RTLearnedLocationStore _fetchCountOfVisitsToPlaceWithIdentifier:endDate:handler:]_block_invoke.329
- __83-[RTLearnedLocationStore _fetchLocationsOfInterestWithinDistance:location:handler:]_block_invoke.368
- __84-[SMSuggestionsMetricsManager _getNPLOIsWithOnlyHighConfidence:location:date:error:]_block_invoke.152
- __85-[RTTripClusterManager _findRouteFromCurrentLocation:options:queryStartTime:handler:]_block_invoke.357
- __85-[SMSuggestionsMetricsManager _getSuggestionsCountSelectedForPastDate:endDate:error:]_block_invoke.135
- __86-[RTLearnedLocationStore _fetchVisitsWithIncompletePlacesForCurrentDeviceWithHandler:]_block_invoke.459
- __91-[RTLearnedLocationStore _fetchEntityAsDictionaryWithEntityName:propertiesToFetch:handler:]_block_invoke.636
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.131
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.140
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.144
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.151
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.154
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.156
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke.164
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.141
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.145
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.152
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.155
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.157
- __91-[SMSuggestionsHelper _fetchMostLikelySessionDestinationsWithRefreshedLocationWithHandler:]_block_invoke_2.166
- __93-[RTLearnedLocationStore _fetchLocationsOfInterestWithVisitsWithinDistance:location:handler:]_block_invoke.445
- __93-[RTTripClusterRoadTransitionsDataStore _fetchTripClusterRoadTransitionsWithContext:handler:]_block_invoke.85
- __94-[RTLearnedLocationStore _fetchLocationOfInterestTransitionsBetweenStartDate:endDate:handler:]_block_invoke.446
- __98-[RTLearnedLocationEngine _fetchCloudCurrentDeviceVisitsBetweenStartDate:endDate:ascending:error:]_block_invoke.599
- __98-[RTLearnedLocationEngine _fetchCloudCurrentDeviceVisitsBetweenStartDate:endDate:ascending:error:]_block_invoke.603
- __OBJC_$_INSTANCE_METHODS_RTReviewedPlace
- __OBJC_$_INSTANCE_VARIABLES_RTReviewedPlace
- __OBJC_$_PROP_LIST_RTReviewedPlace
- __OBJC_CLASS_RO_$_RTReviewedPlace
- __OBJC_METACLASS_RO_$_RTReviewedPlace
- ___115-[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:handler:]_block_invoke
- ___115-[RTMapServiceManager inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:handler:]_block_invoke_2
- ___121+[RTUserCurationMetrics collectMetricsForAppliedUserCuration:curatedVisit:learnedLocationStore:distanceCalculator:error:]_block_invoke
- ___47-[RTLearnedLocationEngine _harvestFeedbackData]_block_invoke
- ___63-[RTMapsSupportManager fetchReviewedPlacesWithOptions:handler:]_block_invoke
- ___64-[RTMapsSupportManager _fetchReviewedPlacesWithOptions:handler:]_block_invoke
- ___64-[RTPredictedContextMetricsManager prepareInferenceEventMetric:]_block_invoke
- ___71-[RTMapsSupportManager _fetchReviewedPlacesWrapperWithOptions:handler:]_block_invoke
- ___71-[RTMapsSupportManager _fetchReviewedPlacesWrapperWithOptions:handler:]_block_invoke_2
- ___84-[SMSuggestionsManager _shouldShowKeyboardSuggestionsForInitiator:receiver:handler:]_block_invoke
- ___89-[SMSuggestionsManager _generatePersonalizedSuggestionForFirstTimeUserFromContext:error:]_block_invoke
- ___94-[RTLearnedLocationStore _learnedLocationsOfInterestFromLearnedLocationsOfInterestMO:context:]_block_invoke
- ___block_descriptor_40_e8_32r_e24_v32?0"NSError"8Q16^B24l
- ___block_descriptor_42_e8_32s_e68_"RTLearnedLocationOfInterest"16?0"RTLearnedLocationOfInterestMO"8l
- ___block_descriptor_48_e8_32bs40r_e20_v20?0B8"NSError"12l
- ___block_descriptor_57_e8_32s40bs48r_e20_v20?0B8"NSError"12l
- ___block_descriptor_64_e8_32s40bs48r_e20_v20?0B8"NSError"12l
- ___block_descriptor_67_e8_32s40s48bs_e32_v16?0"NSManagedObjectContext"8l
- ___block_descriptor_72_e8_32s40r48r56r_e31_v24?0"RTMapItem"8"NSError"16l
- ___block_descriptor_73_e8_32s40s48bs56r_e5_v8?0l
- ___block_descriptor_80_e8_32s40s48s56r64r_e31_v24?0"RTMapItem"8"NSError"16l
- ___block_descriptor_88_e8_32s40s48s56s64s72r_e31_v24?0"RTMapItem"8"NSError"16l
- ___block_descriptor_92_e8_32s40s48s56s64s72bs_e5_v8?0l
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.1026
- __block_literal_global.1030
- __block_literal_global.1293
- __block_literal_global.137
- __block_literal_global.141
- __block_literal_global.1492
- __block_literal_global.152
- __block_literal_global.188
- __block_literal_global.192
- __block_literal_global.208
- __block_literal_global.215
- __block_literal_global.238
- __block_literal_global.256
- __block_literal_global.302
- __block_literal_global.365
- __block_literal_global.375
- __block_literal_global.414
- __block_literal_global.452
- __block_literal_global.457
- __block_literal_global.639
- __block_literal_global.669
- __block_literal_global.702
- __block_literal_global.707
- __block_literal_global.710
- __block_literal_global.712
- __block_literal_global.727
- __block_literal_global.743
- __block_literal_global.98
- __block_literal_global.988
- __handleShareAllLocationsChanged_block_invoke.1044
- _objc_msgSend$_changeCountForManagedObjectContext:currentExporterToken:excludeImport:error:
- _objc_msgSend$_createHistoryChangeRequestWithManagedObjectContext:currentExporterToken:excludeImport:store:
- _objc_msgSend$_fetchReviewedPlacesWithOptions:handler:
- _objc_msgSend$_fetchReviewedPlacesWrapperWithOptions:handler:
- _objc_msgSend$_getLocationsOfInterestWithDateInterval:outError:
- _objc_msgSend$_isMatchingODPair:tripCluster2:
- _objc_msgSend$collectMetricsForAppliedUserCuration:curatedVisit:learnedLocationStore:distanceCalculator:error:
- _objc_msgSend$fetchReviewedPlacesWithOptions:handler:
- _objc_msgSend$fetchTripClusterRoadTransitionsWithOptions:handler:
- _objc_msgSend$getWaypointDataFromWaypoints:
- _objc_msgSend$hasUserReviewed
- _objc_msgSend$inferLocalBluePOIWithReferenceLocation:locations:accessPoints:bluePOITile:signalEnv:handler:
- _objc_msgSend$initWithAuthorizationManager:contactsManager:defaultsManager:deviceLocationPredictor:distanceCalculator:healthKitManager:learnedLocationStore:learnedLocationManager:locationManager:mapServiceManager:messagingService:motionActivityManager:navigationManager:platform:visitManager:visitConsolidator:sessionStore:suggestionsStore:suggestionsHelper:appDeletionManager:
- _objc_msgSend$initWithIdentifier:name:category:categoryMUID:address:location:source:mapItemPlaceType:muid:resultProviderID:geoMapItemHandle:creationDate:expirationDate:extendedAttributes:displayLanguage:disputed:
- _objc_msgSend$initWithInterval:gracePeriod:priority:requireNetworkConnectivity:requireInexpensiveNetworkConnectivity:networkTransferDirection:allowBattery:powerNap:requiresClassB:
- _objc_msgSend$initWithMuid:lastSuggestedReviewDate:hasUserReviewed:modifiedDate:
- _objc_msgSend$initWithPOIConfidences:aoiConfidences:referenceLocation:queryTime:
- _objc_msgSend$lastSuggestedReviewDate
- _objc_msgSend$modificationTime
- _objc_msgSend$setNumEntriesTripClusterRoadTransitionsMO:
- _objc_msgSend$setNumEntriesTripClusterRouteMO:
- _objc_msgSend$setNumTransactionsTripClusterRoadTransitionsMO:

```
