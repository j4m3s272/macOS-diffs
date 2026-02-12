## HealthKit

> `/System/Library/Frameworks/HealthKit.framework/Versions/A/HealthKit`

```diff

-6200.2.14.0.0
-  __TEXT.__text: 0x36efb0
+6200.3.10.0.0
+  __TEXT.__text: 0x36fd40
   __TEXT.__auth_stubs: 0x34c0
-  __TEXT.__objc_methlist: 0x2fab4
-  __TEXT.__cstring: 0x346a3
+  __TEXT.__objc_methlist: 0x2fbbc
+  __TEXT.__cstring: 0x347e3
   __TEXT.__const: 0xe792
   __TEXT.__oslogstring: 0xb873
-  __TEXT.__gcc_except_tab: 0x3af4
+  __TEXT.__gcc_except_tab: 0x3b54
   __TEXT.__ustring: 0x78
   __TEXT.__dlopen_cstrs: 0x1a8
   __TEXT.__constg_swiftt: 0x3064

   __TEXT.__swift_as_ret: 0x174
   __TEXT.__swift5_protos: 0x50
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0xf870
+  __TEXT.__unwind_info: 0xf8e0
   __TEXT.__eh_frame: 0x4598
-  __TEXT.__objc_classname: 0x87a0
-  __TEXT.__objc_methname: 0x5db1a
-  __TEXT.__objc_methtype: 0xbe5f
-  __TEXT.__objc_stubs: 0x2ae20
+  __TEXT.__objc_classname: 0x884d
+  __TEXT.__objc_methname: 0x5dd26
+  __TEXT.__objc_methtype: 0xbe67
+  __TEXT.__objc_stubs: 0x2ae60
   __DATA_CONST.__got: 0x1a70
-  __DATA_CONST.__const: 0x8490
-  __DATA_CONST.__objc_classlist: 0x1aa0
+  __DATA_CONST.__const: 0x8498
+  __DATA_CONST.__objc_classlist: 0x1aa8
   __DATA_CONST.__objc_catlist: 0x1c0
   __DATA_CONST.__objc_protolist: 0x7c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x112e8
+  __DATA_CONST.__objc_selrefs: 0x11338
   __DATA_CONST.__objc_protorefs: 0x608
-  __DATA_CONST.__objc_superrefs: 0x1718
+  __DATA_CONST.__objc_superrefs: 0x1720
   __DATA_CONST.__objc_arraydata: 0x6968
   __AUTH_CONST.__auth_got: 0x1a78
-  __AUTH_CONST.__auth_ptr: 0x970
-  __AUTH_CONST.__const: 0x13f30
-  __AUTH_CONST.__cfstring: 0x32500
-  __AUTH_CONST.__objc_const: 0x4fd78
+  __AUTH_CONST.__auth_ptr: 0x980
+  __AUTH_CONST.__const: 0x13f90
+  __AUTH_CONST.__cfstring: 0x32560
+  __AUTH_CONST.__objc_const: 0x4fed8
   __AUTH_CONST.__objc_intobj: 0x4380
   __AUTH_CONST.__objc_dictobj: 0x488
   __AUTH_CONST.__objc_doubleobj: 0x140
   __AUTH_CONST.__objc_arrayobj: 0x750
-  __AUTH.__objc_data: 0xe9e8
+  __AUTH.__objc_data: 0xea38
   __AUTH.__data: 0x19a8
-  __DATA.__objc_ivar: 0x2e3c
+  __DATA.__objc_ivar: 0x2e4c
   __DATA.__data: 0xcdc8
   __DATA.__bss: 0x189d0
   __DATA.__common: 0x778

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: B41475EF-0694-3D29-BFB5-8B5D32B24354
-  Functions: 24104
-  Symbols:   41831
+  UUID: 788D58E1-7892-3855-A881-A83D5C96EBA5
+  Functions: 24128
+  Symbols:   41876
   CStrings:  0
 
Symbols:
+ +[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch requirementIdentifier]
+ +[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch supportsSecureCoding]
+ +[HKFeatureAvailabilityRequirements bloodOxygenCompanionAnalysisIsSupportedOnActiveWatchWithCapabilitySupportedOnLocalDevice:]
+ +[HKImportExclusionDeviceDataSource(HKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisAllowedDeviceSerialNumbers) isDeviceSerialNumberOnAllowedListForHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysis:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch capabilitySupportedOnLocalDevice]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch encodeWithCoder:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch hash]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch initWithCapabilitySupportedOnLocalDevice:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch initWithCoder:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch isEqual:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch isSatisfiedWithDataSource:error:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch registerObserver:forDataSource:]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch requiredEntitlements]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch requirementDescription]
+ -[HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch unregisterObserver:fromDataSource:]
+ -[HKImportExclusionDeviceDataSource isDeviceSerialNumberOnImportAllowList:featureIdentifier:]
+ -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithSerialNumber:]
+ -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:]
+ -[_HKFeatureFlags setSleepScoreVersion2:]
+ -[_HKFeatureFlags setSleepScoreVersion3:]
+ -[_HKFeatureFlags setVitalsCompanionBloodOxygenAnalysis:]
+ -[_HKFeatureFlags sleepScoreVersion2]
+ -[_HKFeatureFlags sleepScoreVersion3]
+ -[_HKFeatureFlags vitalsCompanionBloodOxygenAnalysis]
+ GCC_except_table130
+ OBJC_IVAR_$_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch._capabilitySupportedOnLocalDevice
+ OBJC_IVAR_$__HKFeatureFlags._sleepScoreVersion2
+ OBJC_IVAR_$__HKFeatureFlags._sleepScoreVersion3
+ OBJC_IVAR_$__HKFeatureFlags._vitalsCompanionBloodOxygenAnalysis
+ _HKFeatureAvailabilityRequirementIdentifierBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ _OBJC_CLASS_$_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ _OBJC_METACLASS_$_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.406
+ __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.408
+ __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.409
+ __101-[HKHealthStore taskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:error:]_block_invoke.397
+ __101-[HKHealthStoreImplementation _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.687
+ __103-[HKDatabaseControl deletedSampleDetailWithReferenceDate:matchingPredicatesOnly:sampleUUID:completion:]_block_invoke.322
+ __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.535
+ __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.538
+ __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke.327
+ __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke.335
+ __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke_2.328
+ __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke_2.328.cold.1
+ __114-[HKDatabaseControl classifiedDeletedSampleInfoWithReferenceDate:createdOnOrAfter:createdBefore:limit:completion:]_block_invoke.321
+ __115-[HKHealthStoreImplementation taskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:error:]_block_invoke.415
+ __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.546
+ __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.549
+ __129-[HKHealthStore fetchTaskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:endpointHandler:errorHandler:]_block_invoke.396
+ __143-[HKHealthStoreImplementation fetchTaskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:endpointHandler:errorHandler:]_block_invoke.414
+ __146-[HKDatabaseControl deletedSamplesDetailWithReferenceDate:matchingPredicatesOnly:samplesWithDifferentPruningOutcomesOnly:anchor:limit:completion:]_block_invoke.325
+ __170-[HKDatabaseControl deletedSamplesDetailWithReferenceDate:matchingPredicatesOnly:samplesWithDifferentPruningOutcomesOnly:createdOnOrAfter:createdBefore:limit:completion:]_block_invoke.328
+ __33-[HKHealthStore dropEntitlement:]_block_invoke.777
+ __34-[HKHealthStore _supportsFeature:]_block_invoke.638
+ __34-[HKHealthStore _supportsFeature:]_block_invoke.638.cold.1
+ __36-[HKHealthStore restoreEntitlement:]_block_invoke.780
+ __44-[HKHealthStore authorizationStatusForType:]_block_invoke.445
+ __47-[HKHealthStoreImplementation dropEntitlement:]_block_invoke.787
+ __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.640
+ __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.640.cold.1
+ __50-[HKHealthStore _characteristicForDataType:error:]_block_invoke.627
+ __50-[HKHealthStore deleteClientSourceWithCompletion:]_block_invoke.412
+ __50-[HKHealthStoreImplementation restoreEntitlement:]_block_invoke.790
+ __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke.590
+ __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke_2.591
+ __54-[HKHealthStore _setCharacteristic:forDataType:error:]_block_invoke.630
+ __55-[HKDatabaseControl healthDatabaseIdentifierWithError:]_block_invoke.306
+ __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.662
+ __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.662.cold.1
+ __57-[HKHealthStore _synchronousServerProxyWithErrorHandler:]_block_invoke.380
+ __58-[HKHealthStore pluginServiceEndpointForIdentifier:error:]_block_invoke.394
+ __58-[HKHealthStore setAllHealthDataAccessForSiri:completion:]_block_invoke.767
+ __58-[HKHealthStoreImplementation authorizationStatusForType:]_block_invoke.463
+ __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.718
+ __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.718.cold.1
+ __59-[HKHealthStore deleteObjectsWithUUIDs:options:completion:]_block_invoke.409
+ __59-[HKHealthStore recoverActiveWorkoutSessionWithCompletion:]_block_invoke.658
+ __63-[_HKMobileAssetDownloadManager removeMobileAssets:completion:]_block_invoke.314
+ __63-[_HKMobileAssetDownloadManager removeMobileAssets:completion:]_block_invoke.315
+ __64-[HKDatabaseControl obliterateHealthDataWithOptions:completion:]_block_invoke.313
+ __64-[HKHealthStore associateSampleUUIDs:withSampleUUID:completion:]_block_invoke.415
+ __64-[HKHealthStoreImplementation _characteristicForDataType:error:]_block_invoke.629
+ __64-[HKHealthStoreImplementation deleteClientSourceWithCompletion:]_block_invoke.430
+ __65-[HKDatabaseControl getHealthDirectorySizeInBytesWithCompletion:]_block_invoke.308
+ __66-[_HKMobileAssetDownloadManager _queue_downloadAssets:completion:]_block_invoke.345
+ __67-[HKHealthStore saveObjects:deleteObjects:associations:completion:]_block_invoke.420
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.739
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.739.cold.1
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.740
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke_2.732
+ __68-[HKHealthStoreImplementation _setCharacteristic:forDataType:error:]_block_invoke.632
+ __69-[HKHealthStore recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.426
+ __70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.769
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.599
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.603
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.600
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.604
+ __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.665
+ __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.665.cold.1
+ __71-[HKHealthStoreImplementation _synchronousServerProxyWithErrorHandler:]_block_invoke.398
+ __72-[HKHealthStore _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.581
+ __72-[HKHealthStoreImplementation pluginServiceEndpointForIdentifier:error:]_block_invoke.412
+ __72-[HKHealthStoreImplementation setAllHealthDataAccessForSiri:completion:]_block_invoke.771
+ __73-[HKDatabaseControl showWithReferenceDate:deletedSamplesOnly:completion:]_block_invoke.314
+ __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.721
+ __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.721.cold.1
+ __73-[HKHealthStoreImplementation deleteObjectsWithUUIDs:options:completion:]_block_invoke.427
+ __73-[HKHealthStoreImplementation recoverActiveWorkoutSessionWithCompletion:]_block_invoke.661
+ __74-[HKDatabaseControl showAndDeletedSampleInfoWithReferenceDate:completion:]_block_invoke.317
+ __74-[HKHealthStore _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.667
+ __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke.776
+ __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke_2.777
+ __78-[HKHealthStoreImplementation associateSampleUUIDs:withSampleUUID:completion:]_block_invoke.433
+ __79-[HKHealthStore clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.558
+ __79-[HKHealthStore requestPerObjectReadAuthorizationForType:predicate:completion:]_block_invoke.465
+ __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.545
+ __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.545.cold.1
+ __81-[HKHealthStoreImplementation saveObjects:deleteObjects:associations:completion:]_block_invoke.438
+ __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.740
+ __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.740.cold.1
+ __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.321
+ __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.321.cold.1
+ __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.322
+ __83-[HKHealthStore getRequestStatusForAuthorizationToShareTypes:readTypes:completion:]_block_invoke.453
+ __83-[HKHealthStore getRequestStatusForAuthorizationToShareTypes:readTypes:completion:]_block_invoke_2.454
+ __83-[HKHealthStoreImplementation recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.444
+ __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.475
+ __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.478
+ __84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.779
+ __84-[HKHealthStoreImplementation deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.605
+ __85-[HKHealthStore deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.404
+ __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.388
+ __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.390
+ __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.391
+ __86-[HKHealthStoreImplementation _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.592
+ __87-[HKHealthStore _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.684
+ __88-[HKHealthStoreImplementation _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.670
+ __90-[HKDatabaseControl classifiedDeletedSampleInfoWithReferenceDate:anchor:limit:completion:]_block_invoke.320
+ __93-[HKHealthStoreImplementation clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.569
+ __93-[HKHealthStoreImplementation requestPerObjectReadAuthorizationForType:predicate:completion:]_block_invoke.476
+ __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.556
+ __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.556.cold.1
+ __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.486
+ __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.489
+ __99-[HKHealthStoreImplementation deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.422
+ __OBJC_$_CLASS_METHODS_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __OBJC_$_CLASS_METHODS_HKImportExclusionDeviceDataSource(HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceTypes|HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceSerialNumbers|HKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisAllowedDeviceSerialNumbers|HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceSerialNumbersTIB)
+ __OBJC_$_INSTANCE_METHODS_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __OBJC_$_INSTANCE_VARIABLES_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __OBJC_$_PROP_LIST_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __OBJC_CLASS_RO_$_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ __OBJC_METACLASS_RO_$_HKFeatureAvailabilityRequirementBloodOxygenCompanionAnalysisIsSupportedOnActiveWatch
+ ___37-[_HKFeatureFlags sleepScoreVersion2]_block_invoke
+ ___37-[_HKFeatureFlags sleepScoreVersion3]_block_invoke
+ ___53-[_HKFeatureFlags vitalsCompanionBloodOxygenAnalysis]_block_invoke
+ __block_literal_global.172
+ __block_literal_global.178
+ __block_literal_global.315
+ __block_literal_global.339
+ __block_literal_global.354
+ __block_literal_global.448
+ __block_literal_global.482
+ __block_literal_global.493
+ __block_literal_global.524
+ __block_literal_global.535
+ __block_literal_global.547
+ __block_literal_global.558
+ __block_literal_global.644
+ __block_literal_global.645
+ __block_literal_global.646
+ __block_literal_global.647
+ __block_literal_global.648
+ __block_literal_global.649
+ __block_literal_global.651
+ __block_literal_global.661
+ __block_literal_global.664
+ __block_literal_global.702
+ __block_literal_global.705
+ __block_literal_global.708
+ __block_literal_global.715
+ __block_literal_global.718
+ __block_literal_global.720
+ __block_literal_global.723
+ __block_literal_global.745
+ __block_literal_global.747
+ __block_literal_global.749
+ __block_literal_global.751
+ __block_literal_global.753
+ __block_literal_global.755
+ __block_literal_global.757
+ __block_literal_global.771
+ __block_literal_global.781
+ _objc_msgSend$initWithCapabilitySupportedOnLocalDevice:
+ _objc_msgSend$isDeviceSerialNumberOnAllowedListForHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysis:
+ _objc_msgSend$isDeviceSerialNumberOnImportAllowList:featureIdentifier:
+ _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithSerialNumber:
+ _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:
- -[HKImportExclusionDeviceDataSource isDeviceSerialNumberOnPreImportExclusionList:featureIdentifier:]
- -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithDeviceType:prodFused:serialNumber:regionCode:]
- -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:regionCode:]
- GCC_except_table135
- __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.397
- __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.399
- __100-[HKHealthStoreImplementation fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.400
- __101-[HKHealthStore taskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:error:]_block_invoke.388
- __101-[HKHealthStoreImplementation _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.678
- __103-[HKDatabaseControl deletedSampleDetailWithReferenceDate:matchingPredicatesOnly:sampleUUID:completion:]_block_invoke.313
- __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.526
- __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.529
- __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke.318
- __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke.326
- __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke_2.319
- __110-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithLocalInformation:shouldRequery:queryParams:returnTypes:]_block_invoke_2.319.cold.1
- __114-[HKDatabaseControl classifiedDeletedSampleInfoWithReferenceDate:createdOnOrAfter:createdBefore:limit:completion:]_block_invoke.312
- __115-[HKHealthStoreImplementation taskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:error:]_block_invoke.406
- __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.537
- __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.540
- __129-[HKHealthStore fetchTaskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:endpointHandler:errorHandler:]_block_invoke.387
- __143-[HKHealthStoreImplementation fetchTaskServerEndpointForIdentifier:pluginURL:taskUUID:instanceUUID:configuration:endpointHandler:errorHandler:]_block_invoke.405
- __146-[HKDatabaseControl deletedSamplesDetailWithReferenceDate:matchingPredicatesOnly:samplesWithDifferentPruningOutcomesOnly:anchor:limit:completion:]_block_invoke.316
- __170-[HKDatabaseControl deletedSamplesDetailWithReferenceDate:matchingPredicatesOnly:samplesWithDifferentPruningOutcomesOnly:createdOnOrAfter:createdBefore:limit:completion:]_block_invoke.319
- __33-[HKHealthStore dropEntitlement:]_block_invoke.768
- __34-[HKHealthStore _supportsFeature:]_block_invoke.629
- __34-[HKHealthStore _supportsFeature:]_block_invoke.629.cold.1
- __36-[HKHealthStore restoreEntitlement:]_block_invoke.771
- __44-[HKHealthStore authorizationStatusForType:]_block_invoke.436
- __47-[HKHealthStoreImplementation dropEntitlement:]_block_invoke.778
- __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.631
- __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.631.cold.1
- __50-[HKHealthStore _characteristicForDataType:error:]_block_invoke.618
- __50-[HKHealthStore deleteClientSourceWithCompletion:]_block_invoke.403
- __50-[HKHealthStoreImplementation restoreEntitlement:]_block_invoke.781
- __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke.581
- __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke_2.582
- __54-[HKHealthStore _setCharacteristic:forDataType:error:]_block_invoke.621
- __55-[HKDatabaseControl healthDatabaseIdentifierWithError:]_block_invoke.297
- __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.653
- __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.653.cold.1
- __57-[HKHealthStore _synchronousServerProxyWithErrorHandler:]_block_invoke.371
- __58-[HKHealthStore pluginServiceEndpointForIdentifier:error:]_block_invoke.385
- __58-[HKHealthStore setAllHealthDataAccessForSiri:completion:]_block_invoke.758
- __58-[HKHealthStoreImplementation authorizationStatusForType:]_block_invoke.454
- __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.709
- __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.709.cold.1
- __59-[HKHealthStore deleteObjectsWithUUIDs:options:completion:]_block_invoke.400
- __59-[HKHealthStore recoverActiveWorkoutSessionWithCompletion:]_block_invoke.649
- __63-[_HKMobileAssetDownloadManager removeMobileAssets:completion:]_block_invoke.305
- __63-[_HKMobileAssetDownloadManager removeMobileAssets:completion:]_block_invoke.306
- __64-[HKDatabaseControl obliterateHealthDataWithOptions:completion:]_block_invoke.304
- __64-[HKHealthStore associateSampleUUIDs:withSampleUUID:completion:]_block_invoke.406
- __64-[HKHealthStoreImplementation _characteristicForDataType:error:]_block_invoke.620
- __64-[HKHealthStoreImplementation deleteClientSourceWithCompletion:]_block_invoke.421
- __65-[HKDatabaseControl getHealthDirectorySizeInBytesWithCompletion:]_block_invoke.299
- __66-[_HKMobileAssetDownloadManager _queue_downloadAssets:completion:]_block_invoke.336
- __67-[HKHealthStore saveObjects:deleteObjects:associations:completion:]_block_invoke.411
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.722
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.730
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.730.cold.1
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke_2.723
- __68-[HKHealthStoreImplementation _setCharacteristic:forDataType:error:]_block_invoke.623
- __69-[HKHealthStore recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.417
- __70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.760
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.590
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.594
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.591
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.595
- __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.656
- __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.656.cold.1
- __71-[HKHealthStoreImplementation _synchronousServerProxyWithErrorHandler:]_block_invoke.389
- __72-[HKHealthStore _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.572
- __72-[HKHealthStoreImplementation pluginServiceEndpointForIdentifier:error:]_block_invoke.403
- __72-[HKHealthStoreImplementation setAllHealthDataAccessForSiri:completion:]_block_invoke.762
- __73-[HKDatabaseControl showWithReferenceDate:deletedSamplesOnly:completion:]_block_invoke.305
- __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712
- __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712.cold.1
- __73-[HKHealthStoreImplementation deleteObjectsWithUUIDs:options:completion:]_block_invoke.418
- __73-[HKHealthStoreImplementation recoverActiveWorkoutSessionWithCompletion:]_block_invoke.652
- __74-[HKDatabaseControl showAndDeletedSampleInfoWithReferenceDate:completion:]_block_invoke.308
- __74-[HKHealthStore _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.658
- __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke.767
- __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke_2.768
- __78-[HKHealthStoreImplementation associateSampleUUIDs:withSampleUUID:completion:]_block_invoke.424
- __79-[HKHealthStore clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.549
- __79-[HKHealthStore requestPerObjectReadAuthorizationForType:predicate:completion:]_block_invoke.456
- __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.536
- __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.536.cold.1
- __81-[HKHealthStoreImplementation saveObjects:deleteObjects:associations:completion:]_block_invoke.429
- __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.731
- __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.731.cold.1
- __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.312
- __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.312.cold.1
- __82-[_HKMobileAssetDownloadManager _queue_fetchAssetsWithQuery:onlyLocal:completion:]_block_invoke.313
- __83-[HKHealthStore getRequestStatusForAuthorizationToShareTypes:readTypes:completion:]_block_invoke.444
- __83-[HKHealthStore getRequestStatusForAuthorizationToShareTypes:readTypes:completion:]_block_invoke_2.445
- __83-[HKHealthStoreImplementation recalibrateEstimatesForSampleType:atDate:completion:]_block_invoke.435
- __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.466
- __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.469
- __84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.770
- __84-[HKHealthStoreImplementation deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.596
- __85-[HKHealthStore deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.395
- __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.379
- __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.381
- __86-[HKHealthStore fetchPluginServiceEndpointForIdentifier:endpointHandler:errorHandler:]_block_invoke.382
- __86-[HKHealthStoreImplementation _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.583
- __87-[HKHealthStore _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.675
- __88-[HKHealthStoreImplementation _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.661
- __90-[HKDatabaseControl classifiedDeletedSampleInfoWithReferenceDate:anchor:limit:completion:]_block_invoke.311
- __93-[HKHealthStoreImplementation clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.560
- __93-[HKHealthStoreImplementation requestPerObjectReadAuthorizationForType:predicate:completion:]_block_invoke.467
- __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.547
- __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.547.cold.1
- __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.477
- __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.480
- __99-[HKHealthStoreImplementation deleteAllSamplesWithTypes:sourceBundleIdentifier:options:completion:]_block_invoke.413
- __OBJC_$_CLASS_METHODS_HKImportExclusionDeviceDataSource(HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceTypes|HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceSerialNumbers|HKFeatureIdentifierOxygenSaturationRecordingAllowedDeviceSerialNumbersTIB)
- __block_literal_global.306
- __block_literal_global.330
- __block_literal_global.345
- __block_literal_global.439
- __block_literal_global.473
- __block_literal_global.484
- __block_literal_global.515
- __block_literal_global.526
- __block_literal_global.538
- __block_literal_global.549
- __block_literal_global.633
- __block_literal_global.635
- __block_literal_global.636
- __block_literal_global.637
- __block_literal_global.638
- __block_literal_global.639
- __block_literal_global.640
- __block_literal_global.652
- __block_literal_global.655
- __block_literal_global.690
- __block_literal_global.693
- __block_literal_global.696
- __block_literal_global.706
- __block_literal_global.709
- __block_literal_global.711
- __block_literal_global.714
- __block_literal_global.736
- __block_literal_global.738
- __block_literal_global.740
- __block_literal_global.742
- __block_literal_global.744
- __block_literal_global.746
- __block_literal_global.748
- __block_literal_global.762
- __block_literal_global.772
- _objc_msgSend$isDeviceSerialNumberOnPreImportExclusionList:featureIdentifier:
- _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithDeviceType:prodFused:serialNumber:regionCode:
- _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:regionCode:

```
