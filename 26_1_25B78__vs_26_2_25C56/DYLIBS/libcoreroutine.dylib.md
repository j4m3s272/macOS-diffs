## libcoreroutine.dylib

> `/usr/lib/libcoreroutine.dylib`

```diff

-1069.0.3.0.0
-  __TEXT.__text: 0x61f784
+1070.0.3.0.0
+  __TEXT.__text: 0x621bfc
   __TEXT.__auth_stubs: 0x1b60
-  __TEXT.__objc_methlist: 0x2e4f0
-  __TEXT.__const: 0x44c8
+  __TEXT.__objc_methlist: 0x2e720
+  __TEXT.__const: 0x44e8
   __TEXT.__dlopen_cstrs: 0xb2
   __TEXT.__swift5_typeref: 0x16d
-  __TEXT.__oslogstring: 0x6c6e1
-  __TEXT.__cstring: 0x407ad
+  __TEXT.__oslogstring: 0x6cbf2
+  __TEXT.__cstring: 0x40b9d
   __TEXT.__swift5_capture: 0x7c
   __TEXT.__swift_as_entry: 0x18
   __TEXT.__swift_as_ret: 0x1c
-  __TEXT.__gcc_except_tab: 0x21ecc
+  __TEXT.__gcc_except_tab: 0x220d4
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0xced0
+  __TEXT.__unwind_info: 0xcf18
   __TEXT.__eh_frame: 0x390
-  __TEXT.__objc_classname: 0x5549
-  __TEXT.__objc_methname: 0x88773
-  __TEXT.__objc_methtype: 0xc2b3
-  __TEXT.__objc_stubs: 0x4e800
+  __TEXT.__objc_classname: 0x555f
+  __TEXT.__objc_methname: 0x8946a
+  __TEXT.__objc_methtype: 0xc393
+  __TEXT.__objc_stubs: 0x4ec00
   __DATA_CONST.__got: 0x2c88
-  __DATA_CONST.__const: 0x30f0
-  __DATA_CONST.__objc_classlist: 0x14a0
+  __DATA_CONST.__const: 0x3138
+  __DATA_CONST.__objc_classlist: 0x14a8
   __DATA_CONST.__objc_catlist: 0x378
   __DATA_CONST.__objc_protolist: 0x318
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x17858
+  __DATA_CONST.__objc_selrefs: 0x179d8
   __DATA_CONST.__objc_protorefs: 0x128
   __DATA_CONST.__objc_superrefs: 0x10d0
   __DATA_CONST.__objc_arraydata: 0x2a58
   __AUTH_CONST.__auth_got: 0xdc0
-  __AUTH_CONST.__auth_ptr: 0x60
-  __AUTH_CONST.__const: 0xe550
-  __AUTH_CONST.__cfstring: 0x25080
-  __AUTH_CONST.__objc_const: 0x4dcb8
+  __AUTH_CONST.__auth_ptr: 0x80
+  __AUTH_CONST.__const: 0xe5f0
+  __AUTH_CONST.__cfstring: 0x254c0
+  __AUTH_CONST.__objc_const: 0x4e110
   __AUTH_CONST.__objc_intobj: 0x4518
   __AUTH_CONST.__objc_arrayobj: 0xdf8
   __AUTH_CONST.__objc_doubleobj: 0xb10
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x2300
-  __DATA.__objc_ivar: 0x248c
-  __DATA.__data: 0x2920
+  __AUTH.__objc_data: 0x2350
+  __DATA.__objc_ivar: 0x24d8
+  __DATA.__data: 0x2928
   __DATA.__bss: 0x60
   __DATA_DIRTY.__objc_ivar: 0x104c
   __DATA_DIRTY.__objc_data: 0xab40

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 5A078681-B682-366C-8963-9AE168183796
-  Functions: 19124
-  Symbols:   41938
+  UUID: 9DCCED23-6505-30CF-BADE-AA161DC45B39
+  Functions: 19173
+  Symbols:   42055
   CStrings:  0
 
Symbols:
+ +[RTPOIHarvestUtilities harvestCuration:mapItem:visitLocations:poiHarvester:error:]
+ -[CLPPoiHarvest(RTExtensions) initWithMapItem:accessPoints:locations:motionActivities:triggerType:]
+ -[CLPPoiTriggerEvent(RTExtensions) initWithMapItem:triggerType:date:]
+ -[RTAuthorizedLocationZDRLocationManager _disableNewSetupLocationGeneration]
+ -[RTAuthorizedLocationZDRLocationManager onFirstUnlock:]
+ -[RTPOIHarvester _augmentedLocationsForAccessPoints:metrics:error:]
+ -[RTPOIHarvester _fingerprintAccessPointsForSettledState:withinInterval:metrics:error:]
+ -[RTPOIHarvester _fingerprintAccessPointsWithinInterval:harvestType:metrics:error:]
+ -[RTPOIHarvester _harvestPOI:mapItemSource:accessPointArrays:referenceLocations:harvestType:metrics:error:]
+ -[RTPOIHarvester _motionActivitiesWithinInterval:error:]
+ -[RTPOIHarvester _poiHarvestForAccessPoints:mapItem:referenceLocations:harvestType:metrics:]
+ -[RTPOIHarvester harvestPOI:mapItemSource:visitLocations:visitEntryDate:visitExitDate:harvestType:error:]
+ -[RTPOIHarvesterMetrics fingerprintErrorCount]
+ -[RTPOIHarvesterMetrics harvestCreationCount]
+ -[RTPOIHarvesterMetrics harvestSubmissionCount]
+ -[RTPOIHarvesterMetrics harvestSubmissionErrorCount]
+ -[RTPOIHarvesterMetrics harvestType]
+ -[RTPOIHarvesterMetrics mapItemCopyErrorCount]
+ -[RTPOIHarvesterMetrics referenceLocationsCount]
+ -[RTPOIHarvesterMetrics setFingerprintErrorCount:]
+ -[RTPOIHarvesterMetrics setHarvestCreationCount:]
+ -[RTPOIHarvesterMetrics setHarvestSubmissionCount:]
+ -[RTPOIHarvesterMetrics setHarvestSubmissionErrorCount:]
+ -[RTPOIHarvesterMetrics setHarvestType:]
+ -[RTPOIHarvesterMetrics setMapItemCopyErrorCount:]
+ -[RTPOIHarvesterMetrics setReferenceLocationsCount:]
+ -[RTPOIHarvesterMetrics setSettledFingerprintCountWithTimeWindowFallback:]
+ -[RTPOIHarvesterMetrics setSettledFingerprintCountWithoutTimeWindowFallback:]
+ -[RTPOIHarvesterMetrics setTotalAccessPointCount:]
+ -[RTPOIHarvesterMetrics setTotalAccessPointErrorCount:]
+ -[RTPOIHarvesterMetrics setTotalEstimatedFingerprintLocationsCount:]
+ -[RTPOIHarvesterMetrics setTotalEstimatedFingerprintLocationsErrorCount:]
+ -[RTPOIHarvesterMetrics setTotalFetchedFingerprintLocationsCount:]
+ -[RTPOIHarvesterMetrics setTotalFetchedFingerprintLocationsErrorCount:]
+ -[RTPOIHarvesterMetrics setTotalMotionActivitiesCount:]
+ -[RTPOIHarvesterMetrics setTotalMotionActivitiesErrorCount:]
+ -[RTPOIHarvesterMetrics setUnsettledFingerprintCountWithTimeWindowFallback:]
+ -[RTPOIHarvesterMetrics setUnsettledFingerprintCountWithoutTimeWindowFallback:]
+ -[RTPOIHarvesterMetrics settledFingerprintCountWithTimeWindowFallback]
+ -[RTPOIHarvesterMetrics settledFingerprintCountWithoutTimeWindowFallback]
+ -[RTPOIHarvesterMetrics submit]
+ -[RTPOIHarvesterMetrics totalAccessPointCount]
+ -[RTPOIHarvesterMetrics totalAccessPointErrorCount]
+ -[RTPOIHarvesterMetrics totalEstimatedFingerprintLocationsCount]
+ -[RTPOIHarvesterMetrics totalEstimatedFingerprintLocationsErrorCount]
+ -[RTPOIHarvesterMetrics totalFetchedFingerprintLocationsCount]
+ -[RTPOIHarvesterMetrics totalFetchedFingerprintLocationsErrorCount]
+ -[RTPOIHarvesterMetrics totalMotionActivitiesCount]
+ -[RTPOIHarvesterMetrics totalMotionActivitiesErrorCount]
+ -[RTPOIHarvesterMetrics unsettledFingerprintCountWithTimeWindowFallback]
+ -[RTPOIHarvesterMetrics unsettledFingerprintCountWithoutTimeWindowFallback]
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._fingerprintErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._harvestCreationCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._harvestSubmissionCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._harvestSubmissionErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._harvestType
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._mapItemCopyErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._referenceLocationsCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._settledFingerprintCountWithTimeWindowFallback
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._settledFingerprintCountWithoutTimeWindowFallback
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalAccessPointCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalAccessPointErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalEstimatedFingerprintLocationsCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalEstimatedFingerprintLocationsErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalFetchedFingerprintLocationsCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalFetchedFingerprintLocationsErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalMotionActivitiesCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._totalMotionActivitiesErrorCount
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._unsettledFingerprintCountWithTimeWindowFallback
+ OBJC_IVAR_$_RTPOIHarvesterMetrics._unsettledFingerprintCountWithoutTimeWindowFallback
+ _OBJC_CLASS_$_RTPOIHarvesterMetrics
+ _OBJC_METACLASS_$_RTPOIHarvesterMetrics
+ _RTAnalyticsEventBluePOIHarvest
+ __121+[RTPOIHarvestUtilities fingerprintsBetweenStartDate:endDate:isTimeWindowFallback:settledState:fingerprintManager:error:]_block_invoke.6
+ __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke.821
+ __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke_2.822
+ __25-[RTDaemonClient restore]_block_invoke.782
+ __27-[RTLifeCycleManager _exit]_block_invoke.727
+ __27-[RTLifeCycleManager _exit]_block_invoke.733
+ __27-[RTLifeCycleManager _exit]_block_invoke.737
+ __27-[RTLifeCycleManager _exit]_block_invoke.738
+ __27-[RTLifeCycleManager _exit]_block_invoke_2.734
+ __28-[RTLifeCycleManager _start]_block_invoke.718
+ __28-[RTLifeCycleManager _start]_block_invoke.721
+ __28-[RTLifeCycleManager _start]_block_invoke.724
+ __31-[RTPOIHarvesterMetrics submit]_block_invoke.176
+ __39-[RTBluePOITileManager _validateTiles:]_block_invoke.196
+ __41-[RTAssetManager _downloadAsset:handler:]_block_invoke.380
+ __42-[RTBluePOITileManager _validateMetadata:]_block_invoke.215
+ __43-[RTDaemonClientInternal setXpcConnection:]_block_invoke.721
+ __50-[RTDaemonClient removeVisitWithIdentifier:reply:]_block_invoke.825
+ __54-[RTDaemonClient connection:handleInvocation:isReply:]_block_invoke.660
+ __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke.225
+ __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke.228
+ __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke_2.227
+ __61-[RTBluePOITileManager _fetchPOICategoryDenyListWithHandler:]_block_invoke.221
+ __62-[RTDaemonClientInternal connection:handleInvocation:isReply:]_block_invoke.503
+ __64-[RTDaemonClient fetchPredictedLocationsOfInterestOnDate:reply:]_block_invoke.697
+ __65-[RTDaemonClient fetchTransitionsBetweenStartDate:endDate:reply:]_block_invoke.751
+ __67-[RTDaemonClient fetchPredictedExitDatesFromLocation:onDate:reply:]_block_invoke.770
+ __69-[RTBluePOITileManager _performPurgeOfType:referenceDate:completion:]_block_invoke.183
+ __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.829
+ __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.830
+ __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.804
+ __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.805
+ __72-[RTDaemonClientInternal fetchFusionCandidatesForVisitIdentifier:reply:]_block_invoke.761
+ __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke.634
+ __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke_2.635
+ __76-[RTAssetManager initWithDefaultsManager:assetProcessor:xpcActivityManager:]_block_invoke.310
+ __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.763
+ __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.764
+ __79-[RTDaemonClient addLocationOfInterestOfType:mapItemStorage:customLabel:reply:]_block_invoke.810
+ __80-[RTDaemonClient fetchLocationsOfInterestVisitedBetweenStartDate:endDate:reply:]_block_invoke.749
+ __82-[RTDaemonClient fetchPredictedLocationsOfInterestBetweenStartDate:endDate:reply:]_block_invoke.777
+ __83-[RTDaemonClient predictedContextRegistrar:didReceivePredictedContextResult:error:]_block_invoke.874
+ __97-[RTDaemonClient fetchNextPredictedLocationsOfInterestFromLocation:startDate:timeInterval:reply:]_block_invoke.672
+ __OBJC_$_INSTANCE_METHODS_RTPOIHarvesterMetrics
+ __OBJC_$_INSTANCE_VARIABLES_RTPOIHarvesterMetrics
+ __OBJC_$_PROP_LIST_RTPOIHarvesterMetrics
+ __OBJC_CLASS_RO_$_RTPOIHarvesterMetrics
+ __OBJC_METACLASS_RO_$_RTPOIHarvesterMetrics
+ ___31-[RTPOIHarvesterMetrics submit]_block_invoke
+ ___56-[RTPOIHarvester _motionActivitiesWithinInterval:error:]_block_invoke
+ ___67-[RTPOIHarvester _augmentedLocationsForAccessPoints:metrics:error:]_block_invoke
+ ___90+[RTPOIHarvestUtilities locationsForAccessPoints:harvestParameters:locationManager:error:]_block_invoke
+ ___92-[RTPOIHarvester _poiHarvestForAccessPoints:mapItem:referenceLocations:harvestType:metrics:]_block_invoke
+ ___block_descriptor_32_e35_q24?0"RTLocation"8"RTLocation"16l
+ ___block_descriptor_32_e49_q24?0"RTWiFiAccessPoint"8"RTWiFiAccessPoint"16l
+ ___block_descriptor_56_e8_32s40w_e19_"NSDictionary"8?0l
+ ___block_descriptor_88_e8_32s40s48s56s64r72r_e5_v8?0l
+ __block_literal_global.1298
+ __block_literal_global.287
+ __block_literal_global.379
+ __block_literal_global.42
+ __block_literal_global.460
+ __block_literal_global.58
+ __block_literal_global.699
+ __block_literal_global.715
+ __block_literal_global.720
+ __block_literal_global.723
+ __block_literal_global.726
+ __block_literal_global.740
+ __block_literal_global.772
+ __block_literal_global.779
+ __block_literal_global.784
+ _objc_msgSend$_augmentedLocationsForAccessPoints:metrics:error:
+ _objc_msgSend$_disableNewSetupLocationGeneration
+ _objc_msgSend$_motionActivitiesWithinInterval:error:
+ _objc_msgSend$featureToHashedApMappingDataURL
+ _objc_msgSend$fingerprintErrorCount
+ _objc_msgSend$harvestCreationCount
+ _objc_msgSend$harvestCuration:mapItem:visitLocations:poiHarvester:error:
+ _objc_msgSend$harvestPOI:mapItemSource:visitLocations:visitEntryDate:visitExitDate:harvestType:error:
+ _objc_msgSend$harvestSubmissionCount
+ _objc_msgSend$harvestSubmissionErrorCount
+ _objc_msgSend$harvestType
+ _objc_msgSend$harvestTypeToPoiTriggerType:
+ _objc_msgSend$hashedApToModelMappingDataURL
+ _objc_msgSend$initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashedApToModelMappingDataURL:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:
+ _objc_msgSend$initWithIdentifier:featureToHashedApMapping:featureToHashedApMappingDataURL:url:
+ _objc_msgSend$initWithMapItem:accessPoints:locations:motionActivities:triggerType:
+ _objc_msgSend$initWithMapItem:triggerType:date:
+ _objc_msgSend$mapItemCopyErrorCount
+ _objc_msgSend$onFirstUnlock:
+ _objc_msgSend$referenceLocationsCount
+ _objc_msgSend$setFeatureToHashedApMappingDataURL:
+ _objc_msgSend$setHashedApToModelMappingDataURL:
+ _objc_msgSend$setTotalEstimatedFingerprintLocationsCount:
+ _objc_msgSend$setTotalEstimatedFingerprintLocationsErrorCount:
+ _objc_msgSend$setTotalFetchedFingerprintLocationsCount:
+ _objc_msgSend$setTotalFetchedFingerprintLocationsErrorCount:
+ _objc_msgSend$setTotalMotionActivitiesCount:
+ _objc_msgSend$setTotalMotionActivitiesErrorCount:
+ _objc_msgSend$settledFingerprintCountWithTimeWindowFallback
+ _objc_msgSend$settledFingerprintCountWithoutTimeWindowFallback
+ _objc_msgSend$totalAccessPointCount
+ _objc_msgSend$totalAccessPointErrorCount
+ _objc_msgSend$totalEstimatedFingerprintLocationsCount
+ _objc_msgSend$totalEstimatedFingerprintLocationsErrorCount
+ _objc_msgSend$totalFetchedFingerprintLocationsCount
+ _objc_msgSend$totalFetchedFingerprintLocationsErrorCount
+ _objc_msgSend$totalMotionActivitiesCount
+ _objc_msgSend$totalMotionActivitiesErrorCount
+ _objc_msgSend$unsettledFingerprintCountWithTimeWindowFallback
+ _objc_msgSend$unsettledFingerprintCountWithoutTimeWindowFallback
- +[RTPOIHarvestUtilities harvestCuration:mapItem:referenceLocations:poiHarvester:error:]
- -[CLPPoiHarvest(RTExtensions) initWithMapItem:accessPoints:locations:motionActivities:]
- -[CLPPoiTriggerEvent(RTExtensions) initWithMapItem:date:]
- -[RTAuthorizedLocationZDRLocationManager onFirstUnlock]
- -[RTPOIHarvester _motionActivitiesFrom:to:error:]
- -[RTPOIHarvester _poiHarvestForFingerprint:mapItem:referenceLocations:endDate:error:]
- -[RTPOIHarvester harvestPOI:mapItemSource:referenceLocations:startDate:endDate:harvestType:error:]
- __121+[RTPOIHarvestUtilities fingerprintsBetweenStartDate:endDate:isTimeWindowFallback:settledState:fingerprintManager:error:]_block_invoke.5
- __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke.812
- __219-[RTDaemonClientInternal forceProcessWorkoutsClearClusters:clearExistingDistanceMatrix:buildDistanceMatrix:syncClustersToHealhtKit:syncClustersToWatch:filteringDistanceThreshold:topNWorkouts:isSchedulerTriggered:reply:]_block_invoke_2.813
- __25-[RTDaemonClient restore]_block_invoke.773
- __27-[RTLifeCycleManager _exit]_block_invoke.718
- __27-[RTLifeCycleManager _exit]_block_invoke.724
- __27-[RTLifeCycleManager _exit]_block_invoke.728
- __27-[RTLifeCycleManager _exit]_block_invoke.729
- __27-[RTLifeCycleManager _exit]_block_invoke_2.725
- __28-[RTLifeCycleManager _start]_block_invoke.703
- __28-[RTLifeCycleManager _start]_block_invoke.709
- __28-[RTLifeCycleManager _start]_block_invoke.715
- __39-[RTBluePOITileManager _validateTiles:]_block_invoke.190
- __41-[RTAssetManager _downloadAsset:handler:]_block_invoke.371
- __42-[RTBluePOITileManager _validateMetadata:]_block_invoke.209
- __43-[RTDaemonClientInternal setXpcConnection:]_block_invoke.712
- __50-[RTDaemonClient removeVisitWithIdentifier:reply:]_block_invoke.816
- __54-[RTDaemonClient connection:handleInvocation:isReply:]_block_invoke.651
- __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke.219
- __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke.222
- __57-[RTBluePOITileManager _fetchBluePOIMetadataWithHandler:]_block_invoke_2.221
- __61-[RTBluePOITileManager _fetchPOICategoryDenyListWithHandler:]_block_invoke.215
- __62-[RTDaemonClientInternal connection:handleInvocation:isReply:]_block_invoke.494
- __64-[RTDaemonClient fetchPredictedLocationsOfInterestOnDate:reply:]_block_invoke.688
- __65-[RTDaemonClient fetchTransitionsBetweenStartDate:endDate:reply:]_block_invoke.742
- __67-[RTDaemonClient fetchPredictedExitDatesFromLocation:onDate:reply:]_block_invoke.761
- __69-[RTBluePOITileManager _performPurgeOfType:referenceDate:completion:]_block_invoke.174
- __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.820
- __69-[RTDaemonClient remoteStatusRegistrar:didReceiveRemoteStatus:error:]_block_invoke.821
- __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.795
- __70-[RTDaemonClient vehicleEventRegistrar:didReceiveVehicleEvents:error:]_block_invoke.796
- __72-[RTDaemonClientInternal fetchFusionCandidatesForVisitIdentifier:reply:]_block_invoke.752
- __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke.625
- __759-[RTDaemonClient initWithQueue:restorationData:accountManager:assetManager:authorizationManager:backgroundInertialOdometryManager:contactsManager:defaultsManager:deviceLocationPredictor:diagnostics:elevationManager:eventAgentManager:eventModelProvider:authorizedLocationManager:fingerprintManager:healthKitManager:hintManager:intermittentGNSSManager:learnedLocationManager:learnedLocationStore:locationManager:locationContextManager:locationStore:mapServiceManager:metricManager:motionActivityManager:peopleDiscoveryProvider:placeInferenceManager:predictedContextManager:purgeManager:scenarioTriggerManager:timerManager:tripSegmentManager:userCurationManager:vehicleLocationProvider:vehicleStore:visitManager:wifiManager:tripClusterManager:visitConsolidator:]_block_invoke_2.626
- __76-[RTAssetManager initWithDefaultsManager:assetProcessor:xpcActivityManager:]_block_invoke.301
- __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.754
- __76-[RTDaemonClient scenarioTriggerRegistrar:didReceiveScenarioTriggers:error:]_block_invoke.755
- __79-[RTDaemonClient addLocationOfInterestOfType:mapItemStorage:customLabel:reply:]_block_invoke.801
- __80-[RTDaemonClient fetchLocationsOfInterestVisitedBetweenStartDate:endDate:reply:]_block_invoke.740
- __82-[RTDaemonClient fetchPredictedLocationsOfInterestBetweenStartDate:endDate:reply:]_block_invoke.768
- __83-[RTDaemonClient predictedContextRegistrar:didReceivePredictedContextResult:error:]_block_invoke.865
- __97-[RTDaemonClient fetchNextPredictedLocationsOfInterestFromLocation:startDate:timeInterval:reply:]_block_invoke.663
- ___49-[RTPOIHarvester _motionActivitiesFrom:to:error:]_block_invoke
- __block_literal_global.1295
- __block_literal_global.370
- __block_literal_global.454
- __block_literal_global.48
- __block_literal_global.690
- __block_literal_global.706
- __block_literal_global.714
- __block_literal_global.717
- __block_literal_global.731
- __block_literal_global.763
- __block_literal_global.770
- __block_literal_global.775
- _objc_msgSend$_motionActivitiesFrom:to:error:
- _objc_msgSend$harvestCuration:mapItem:referenceLocations:poiHarvester:error:
- _objc_msgSend$harvestPOI:mapItemSource:referenceLocations:startDate:endDate:harvestType:error:
- _objc_msgSend$initWithIdentifier:apToModelMapping:date:downloadKey:geoCacheInfo:geoTileKey:hashedApToModelMapping:hashSalt:modelCalibrationParameters:models:modelURLs:pointsOfInterest:singlePOIMuid:size:
- _objc_msgSend$initWithIdentifier:featureToHashedApMapping:url:
- _objc_msgSend$initWithMapItem:accessPoints:locations:motionActivities:
- _objc_msgSend$initWithMapItem:date:
- _objc_msgSend$onFirstUnlock

```
