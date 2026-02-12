## HealthDaemon

> `/System/Library/PrivateFrameworks/HealthDaemon.framework/Versions/A/HealthDaemon`

```diff

-6106.0.0.0.0
-  __TEXT.__text: 0x8017bc
+6200.2.14.0.0
+  __TEXT.__text: 0x803b70
   __TEXT.__auth_stubs: 0x4490
-  __TEXT.__objc_methlist: 0x43164
-  __TEXT.__const: 0x1dc94
-  __TEXT.__cstring: 0x7b2ee
-  __TEXT.__constg_swiftt: 0x1424
-  __TEXT.__swift5_typeref: 0xb41
+  __TEXT.__objc_methlist: 0x432cc
+  __TEXT.__const: 0x1de9c
+  __TEXT.__cstring: 0x7c0fd
+  __TEXT.__constg_swiftt: 0x145c
+  __TEXT.__swift5_typeref: 0xbb9
   __TEXT.__swift5_builtin: 0x50
-  __TEXT.__swift5_reflstr: 0x562
-  __TEXT.__swift5_fieldmd: 0x810
-  __TEXT.__swift5_types: 0xe8
-  __TEXT.__swift5_proto: 0xe0
+  __TEXT.__swift5_reflstr: 0x5e2
+  __TEXT.__swift5_fieldmd: 0x8a8
+  __TEXT.__swift5_types: 0xf0
+  __TEXT.__swift5_proto: 0x100
   __TEXT.__swift5_protos: 0x1c
-  __TEXT.__swift5_capture: 0x4f8
-  __TEXT.__oslogstring: 0x3ec94
+  __TEXT.__swift5_capture: 0x4d8
+  __TEXT.__oslogstring: 0x3eca7
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__swift5_assocty: 0x90
+  __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift_as_entry: 0x48
   __TEXT.__swift_as_ret: 0x60
-  __TEXT.__gcc_except_tab: 0x3807c
+  __TEXT.__gcc_except_tab: 0x37f10
   __TEXT.__ustring: 0x70
-  __TEXT.__unwind_info: 0x1c830
+  __TEXT.__unwind_info: 0x1c8b8
   __TEXT.__eh_frame: 0x2308
-  __TEXT.__objc_classname: 0xc43b
-  __TEXT.__objc_methname: 0x8c995
-  __TEXT.__objc_methtype: 0x1670c
-  __TEXT.__objc_stubs: 0x4e9a0
-  __DATA_CONST.__got: 0x5400
+  __TEXT.__objc_classname: 0xc468
+  __TEXT.__objc_methname: 0x8cd51
+  __TEXT.__objc_methtype: 0x16779
+  __TEXT.__objc_stubs: 0x4eaa0
+  __DATA_CONST.__got: 0x5420
   __DATA_CONST.__const: 0xbf78
-  __DATA_CONST.__objc_classlist: 0x2990
-  __DATA_CONST.__objc_catlist: 0x498
+  __DATA_CONST.__objc_classlist: 0x29a0
+  __DATA_CONST.__objc_catlist: 0x4a0
   __DATA_CONST.__objc_protolist: 0x990
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x19748
+  __DATA_CONST.__objc_selrefs: 0x197c0
   __DATA_CONST.__objc_protorefs: 0x1d8
-  __DATA_CONST.__objc_superrefs: 0x1d48
-  __DATA_CONST.__objc_arraydata: 0x8478
+  __DATA_CONST.__objc_superrefs: 0x1d58
+  __DATA_CONST.__objc_arraydata: 0x84a0
   __AUTH_CONST.__auth_got: 0x2260
   __AUTH_CONST.__auth_ptr: 0x398
-  __AUTH_CONST.__const: 0x22c38
-  __AUTH_CONST.__cfstring: 0x3c8e0
-  __AUTH_CONST.__objc_const: 0x7c590
-  __AUTH_CONST.__objc_arrayobj: 0x1e90
+  __AUTH_CONST.__const: 0x22e08
+  __AUTH_CONST.__cfstring: 0x3cae0
+  __AUTH_CONST.__objc_const: 0x7c7a0
+  __AUTH_CONST.__objc_arrayobj: 0x1ed8
   __AUTH_CONST.__objc_intobj: 0x3dc8
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH.__objc_data: 0xd168
-  __AUTH.__data: 0x7b8
-  __DATA.__objc_ivar: 0x42dc
-  __DATA.__data: 0x7f78
+  __AUTH.__objc_data: 0xcef0
+  __AUTH.__data: 0x738
+  __DATA.__objc_ivar: 0x42e8
+  __DATA.__data: 0x7fb8
   __DATA.__common: 0x24
-  __DATA.__bss: 0x14a8
-  __DATA_DIRTY.__objc_ivar: 0xe50
-  __DATA_DIRTY.__objc_data: 0xded8
-  __DATA_DIRTY.__data: 0x190
-  __DATA_DIRTY.__bss: 0x378
+  __DATA.__bss: 0x18a0
+  __DATA_DIRTY.__objc_ivar: 0xe54
+  __DATA_DIRTY.__objc_data: 0xe1f0
+  __DATA_DIRTY.__data: 0x200
+  __DATA_DIRTY.__bss: 0x380
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 54842C1B-C211-31A9-B55E-E4A6ED59AC70
-  Functions: 34521
-  Symbols:   70326
+  UUID: 1B1E23AB-2F39-3934-A715-105EE3A13255
+  Functions: 34588
+  Symbols:   70401
   CStrings:  0
 
Symbols:
+ +[HDAuthorizationEntity _shouldSkipAuthorizationInsertionForBloodPressureMismatch:sourceEntity:]
+ +[HDBQuantitySampleEntityBase columnDefinitionsWithCount:]
+ +[HDBQuantitySampleEntityBase insertDataObject:withProvenance:inDatabase:persistentID:error:]
+ +[HDBQuantitySampleEntityBase isConcreteEntity]
+ +[HDBinarySampleSyncEntity _predicateForSyncSession:]
+ +[HDOHSEntityBase columnDefinitionsWithCount:]
+ +[HDOHSEntityBase insertDataObject:withProvenance:inDatabase:persistentID:error:]
+ +[HDOHSEntityBase isConcreteEntity]
+ +[HDQuantitySampleSyncEntity _predicateForSyncSession:]
+ +[HDSyncAnchorEntity unitTest_predicateForReceived:]
+ +[HDSyncAnchorEntity unitTest_predicateForStoreType:]
+ +[HDSyncAnchorEntity unitTest_predicateForType:]
+ +[HDSyncAnchorEntity unitTest_predicateForValidated:]
+ +[HKUnprocessedBloodOxygenDataSample(HDExtensions) hd_dataEntityClass]
+ -[HDAnchoredObjectQueryServer _supportedTypesForBackgroundRunningCollection]
+ -[HDAnchoredObjectQueryServer _supportsBackgroundDataCollection]
+ -[HDDeviceKeyValueStoreManager registerObserver:]
+ -[HDDeviceKeyValueStoreManager unregisterObserver:]
+ -[HDMirroredWorkoutSessionServer runSetupPostClientMirroringStartHandler]
+ -[HDNanoSyncStore remoteDeviceSupportsUSLegallyCompliantOxygenSaturation]
+ -[HDQueryServer _supportedTypesForBackgroundRunningCollection]
+ -[HDQueryServer _supportsBackgroundDataCollection]
+ -[HDSleepDaySummaryBuilder applicableSleepSchedules:]
+ -[HDSleepPeriodArrayBuilder _currentPeriodInterval]
+ -[HDWorkoutLocationSmoother _queue_startSmoothingCurrentTask]
+ -[HDWorkoutLocationSmoother setUnitTest_smootherCompletionHandlerDidReturn:]
+ -[HDWorkoutLocationSmoother unitTest_smootherCompletionHandlerDidReturn]
+ -[HDWorkoutManager _performFinishAllDetachedWorkoutBuilders]
+ -[HDWorkoutManager _scheduleFinishForDetachedWorkoutBuilders]
+ -[HDWorkoutSessionServer runSetupPostClientMirroringStartHandler]
+ -[HDWorkoutSessionTaskServer remote_runSetupPostClientMirroringStartHandlerWithCompletion:]
+ -[HKUnprocessedBloodOxygenDataSample(HDCodingSupport) codableRepresentationForSync]
+ OBJC_IVAR_$_HDNanoSyncStore._remoteDeviceSupportsUSLegallyCompliantOxygenSaturation
+ OBJC_IVAR_$_HDSmoothingTask._previousSmoothingError
+ OBJC_IVAR_$_HDWorkoutLocationSmoother._queueCurrentSmoother
+ OBJC_IVAR_$_HDWorkoutLocationSmoother._unitTest_smootherCompletionHandlerDidReturn
+ _HKCategoryTypeIdentifierUnsuccessfulBloodOxygenSaturationAnalysisEvent
+ _HKWatchECGSampleAvailabilityDays
+ _OBJC_CLASS_$_HDBQuantitySampleEntityBase
+ _OBJC_CLASS_$_HDOHSEntityBase
+ _OBJC_CLASS_$_HKUnprocessedBloodOxygenDataSample
+ _OBJC_CLASS_$__TtC12HealthDaemon11HDOHSEntity
+ _OBJC_CLASS_$__TtC12HealthDaemon18HDHRCResultsEntity
+ _OBJC_CLASS_$__TtC12HealthDaemon18HDHREResultsEntity
+ _OBJC_CLASS_$__TtC12HealthDaemon23HDBQuantitySampleEntity
+ _OBJC_CLASS_$__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ _OBJC_METACLASS_$_HDBQuantitySampleEntityBase
+ _OBJC_METACLASS_$_HDOHSEntityBase
+ _OBJC_METACLASS_$__TtC12HealthDaemon11HDOHSEntity
+ _OBJC_METACLASS_$__TtC12HealthDaemon18HDHRCResultsEntity
+ _OBJC_METACLASS_$__TtC12HealthDaemon18HDHREResultsEntity
+ _OBJC_METACLASS_$__TtC12HealthDaemon23HDBQuantitySampleEntity
+ _OBJC_METACLASS_$__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.418
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.419
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.425
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.432
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.420
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.428
+ __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.436
+ __46-[HDSourceManager localDeviceSourceWithError:]_block_invoke.354
+ __50-[HDDaemon registerDaemonActivatedObserver:queue:]_block_invoke.485
+ __52-[HDWorkoutLocationSmoother _queue_smoothNextSample]_block_invoke.390
+ __56-[HDWorkoutLocationSmoother _queue_deleteRoutesForTask:]_block_invoke.412
+ __58-[HDSourceManager deleteSourceWithBundleIdentifier:error:]_block_invoke.413
+ __60-[HDMirroredWorkoutSessionServer setTargetState:date:error:]_block_invoke.353
+ __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke.402
+ __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke_2.404
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.314
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.318
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.323
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.327
+ __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.334
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.338
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.343
+ __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke_2.344
+ __67-[HDMirroredWorkoutSessionServer didDisconnectFromRemoteWithError:]_block_invoke.322
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.420
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.425
+ __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.426
+ __72-[HDMirroredWorkoutSessionServer syncTransitionToState:date:completion:]_block_invoke.329
+ __75-[HDWorkoutBasicDataSource workoutSession:didChangeToState:fromState:date:]_block_invoke.457
+ __78-[HDDefaultWorkoutSessionController _queue_assertionsPerStateForActivityType:]_block_invoke.381
+ __79-[HDSourceManager sourceEntityForClientSource:createOrUpdateIfNecessary:error:]_block_invoke.376
+ __87+[HDSyncAnchorEntity getMinimumSyncAnchorsOfType:anchorMap:updatedSince:profile:error:]_block_invoke.364
+ __87+[HDSyncAnchorEntity minimumFrozenAnchorInEpochs:store:entityIdentifier:profile:error:]_block_invoke.515
+ __89-[HDSourceManager _sourceFromEphemeralSource:provenance:createOrUpdateIfNecessary:error:]_block_invoke.365
+ __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke.446
+ __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke_2.447
+ __93-[HDSourceManager _logicalSourceIDsWithoutLocalSourceForSourcesWithPredicate:database:error:]_block_invoke.432
+ __94-[HDWorkoutBasicDataSource _workoutDataDestination:requestsSamplesOfType:from:to:transaction:]_block_invoke.445
+ __CLASS_METHODS__TtC12HealthDaemon11HDOHSEntity
+ __CLASS_METHODS__TtC12HealthDaemon18HDHRCResultsEntity
+ __CLASS_METHODS__TtC12HealthDaemon18HDHREResultsEntity
+ __CLASS_METHODS__TtC12HealthDaemon23HDBQuantitySampleEntity
+ __CLASS_METHODS__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ __DATA__TtC12HealthDaemon11HDOHSEntity
+ __DATA__TtC12HealthDaemon18HDHRCResultsEntity
+ __DATA__TtC12HealthDaemon18HDHREResultsEntity
+ __DATA__TtC12HealthDaemon23HDBQuantitySampleEntity
+ __DATA__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ __HDAddBQuantitySampleTable
+ __HDAddHKHRSampleTablesPhase2
+ __HDAddOHSTable
+ __HDRemoveSingleBloodPressureAuthorizations
+ __HDResetECGNanoSyncAnchorsOnWatch
+ __HDResetMismatchedBloodPressureAuthorizations
+ __INSTANCE_METHODS__TtC12HealthDaemon11HDOHSEntity
+ __INSTANCE_METHODS__TtC12HealthDaemon18HDHRCResultsEntity
+ __INSTANCE_METHODS__TtC12HealthDaemon18HDHREResultsEntity
+ __INSTANCE_METHODS__TtC12HealthDaemon23HDBQuantitySampleEntity
+ __INSTANCE_METHODS__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ __METACLASS_DATA__TtC12HealthDaemon11HDOHSEntity
+ __METACLASS_DATA__TtC12HealthDaemon18HDHRCResultsEntity
+ __METACLASS_DATA__TtC12HealthDaemon18HDHREResultsEntity
+ __METACLASS_DATA__TtC12HealthDaemon23HDBQuantitySampleEntity
+ __METACLASS_DATA__TtC12HealthDaemon29HDHRFAMeasureCollectionEntity
+ __OBJC_$_CATEGORY_HKUnprocessedBloodOxygenDataSample_$_HDCodingSupport
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_HKUnprocessedBloodOxygenDataSample_$_HDCodingSupport
+ __OBJC_$_CLASS_METHODS_HDBQuantitySampleEntityBase
+ __OBJC_$_CLASS_METHODS_HDOHSEntityBase
+ __OBJC_$_CLASS_METHODS_HKUnprocessedBloodOxygenDataSample(HDCodingSupport|HDExtensions)
+ __OBJC_CLASS_RO_$_HDBQuantitySampleEntityBase
+ __OBJC_CLASS_RO_$_HDOHSEntityBase
+ __OBJC_METACLASS_RO_$_HDBQuantitySampleEntityBase
+ __OBJC_METACLASS_RO_$_HDOHSEntityBase
+ ___108-[HDWorkoutBuilderEntity pruneAssociatedSamplesToDateInterval:transaction:error:zonesHandler:sampleHandler:]_block_invoke_2
+ ___53-[HDSleepDaySummaryBuilder applicableSleepSchedules:]_block_invoke
+ ___71-[HDDefaultWorkoutSessionController _takeLiveActivityAssertionIfNeeded]_block_invoke
+ ___91-[HDWorkoutSessionTaskServer remote_runSetupPostClientMirroringStartHandlerWithCompletion:]_block_invoke
+ ___block_descriptor_186_ea8_32s40s48s56bs64bs112c97_ZTSNSt3__113unordered_setI15_HKDataTypeCodeNS_4hashIS1_EENS_8equal_toIS1_EENS_9allocatorIS1_EEEE152c23_ZTS14HKIntervalMaskIdE_e9_B16?0^8l
+ ___block_descriptor_40_e8_32s_e14_v32?0q8q16d24l
+ ___block_descriptor_56_e8_32s40s_e40_v16?0"HDMirroredWorkoutSessionServer"8l
+ ___block_descriptor_64_e8_32s40s48s56w_e5_v8?0l
+ ___block_descriptor_64_ea8_32s40s48s56bs_e70_B40?0"HDDatabaseTransaction"8"HDSQLitePredicate"16"NSString"24^32l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e72_B32?0"HDStatisticsCollectionCalculator"8"HKQuantityType"16"NSUUID"24l
+ ___block_descriptor_72_ea8_32s40bs48r56r_e9_B16?0^8l
+ ___copy_helper_block_e8_32s40s48s56w
+ ___copy_helper_block_ea8_32s40s48s56b64b112c97_ZTSNSt3__113unordered_setI15_HKDataTypeCodeNS_4hashIS1_EENS_8equal_toIS1_EENS_9allocatorIS1_EEEE152c23_ZTS14HKIntervalMaskIdE
+ ___destroy_helper_block_ea8_32s40s48s56s64s112c97_ZTSNSt3__113unordered_setI15_HKDataTypeCodeNS_4hashIS1_EENS_8equal_toIS1_EENS_9allocatorIS1_EEEE152c23_ZTS14HKIntervalMaskIdE
+ __block_literal_global.337
+ __block_literal_global.482
+ __block_literal_global.491
+ __isCompanionSyncToUSLegallyCompliantOxygenSaturationDeviceForSyncSession
+ _associated conformance 12HealthDaemon11HDOHSEntityC8PropertyOSHAASQ
+ _associated conformance 12HealthDaemon11HDOHSEntityC8PropertyOs12CaseIterableAA8AllCasessAFP_Sl
+ _associated conformance 12HealthDaemon23HDBQuantitySampleEntityC8PropertyOSHAASQ
+ _associated conformance 12HealthDaemon23HDBQuantitySampleEntityC8PropertyOs12CaseIterableAA8AllCasessAFP_Sl
+ _objc_msgSend$_finishAllDetachedWorkoutBuilders
+ _objc_msgSend$_scheduleFinishForDetachedWorkoutBuilders
+ _objc_msgSend$_shouldSkipAuthorizationInsertionForBloodPressureMismatch:sourceEntity:
+ _objc_msgSend$_supportedTypesForBackgroundRunningCollection
+ _objc_msgSend$_supportsBackgroundDataCollection
+ _objc_msgSend$applicableSleepSchedules:
+ _objc_msgSend$isCondenserVersionLessThan:transaction:
+ _objc_msgSend$remoteDeviceSupportsUSLegallyCompliantOxygenSaturation
+ _objc_msgSend$runSetupPostClientMirroringStartHandler
+ _objc_msgSend$unprocessedBloodOxygenDataType
+ _symbolic Say_____G 12HealthDaemon11HDOHSEntityC8PropertyO
+ _symbolic Say_____G 12HealthDaemon23HDBQuantitySampleEntityC8PropertyO
+ _symbolic So15HDOHSEntityBaseC
+ _symbolic So27HDBQuantitySampleEntityBaseC
+ _symbolic _____ 12HealthDaemon11HDOHSEntityC
+ _symbolic _____ 12HealthDaemon11HDOHSEntityC8PropertyO
+ _symbolic _____ 12HealthDaemon18HDHRCResultsEntityC
+ _symbolic _____ 12HealthDaemon18HDHREResultsEntityC
+ _symbolic _____ 12HealthDaemon23HDBQuantitySampleEntityC
+ _symbolic _____ 12HealthDaemon23HDBQuantitySampleEntityC8PropertyO
+ _symbolic _____ 12HealthDaemon29HDHRFAMeasureCollectionEntityC
- -[HDCarouselServicesManager takeSessionAssertionForOwnerIdentifier:]
- -[HDDeviceKeyValueStoreManager addObserver:]
- -[HDDeviceKeyValueStoreManager removeObserver:]
- -[HDSleepDaySummaryBuilder applicableSleepSchedules]
- -[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]
- -[HDWorkoutLocationSmoother _queue_startSmoothingTaskAttempt:]
- OBJC_IVAR_$_HDDeviceKeyValueStoreManager._lock
- _OBJC_CLASS_$__TtC12HealthDaemon20HDHRIndicatorEEntity
- _OBJC_CLASS_$__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- _OBJC_CLASS_$__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- _OBJC_CLASS_$__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- _OBJC_CLASS_$__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- _OBJC_METACLASS_$__TtC12HealthDaemon20HDHRIndicatorEEntity
- _OBJC_METACLASS_$__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- _OBJC_METACLASS_$__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- _OBJC_METACLASS_$__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- _OBJC_METACLASS_$__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.415
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.416
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.422
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke.429
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.417
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.425
- __110+[HDSyncAnchorEntity _setSyncAnchor:updateDate:options:updatePolicy:entityIdentifier:store:transaction:error:]_block_invoke_2.433
- __50-[HDDaemon registerDaemonActivatedObserver:queue:]_block_invoke.487
- __52-[HDWorkoutLocationSmoother _queue_smoothNextSample]_block_invoke.389
- __56-[HDWorkoutLocationSmoother _queue_deleteRoutesForTask:]_block_invoke.411
- __58-[HDSourceManager deleteSourceWithBundleIdentifier:error:]_block_invoke.411
- __60-[HDMirroredWorkoutSessionServer setTargetState:date:error:]_block_invoke.354
- __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke.400
- __62-[HDSourceManager createSourcesWithCodables:provenance:error:]_block_invoke_2.402
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.312
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.316
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.321
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.325
- __65-[HDCreateWorkoutOperation performWithProfile:transaction:error:]_block_invoke.332
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.339
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke.344
- __65-[HDMirroredWorkoutSessionServer syncCurrentActivity:completion:]_block_invoke_2.345
- __67-[HDMirroredWorkoutSessionServer didDisconnectFromRemoteWithError:]_block_invoke.323
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.416
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.417
- __72-[HDDefaultWorkoutSessionController _queue_collectFinalDataThroughDate:]_block_invoke.422
- __72-[HDMirroredWorkoutSessionServer syncTransitionToState:date:completion:]_block_invoke.330
- __75-[HDWorkoutBasicDataSource workoutSession:didChangeToState:fromState:date:]_block_invoke.453
- __78-[HDDefaultWorkoutSessionController _queue_assertionsPerStateForActivityType:]_block_invoke.377
- __79-[HDSourceManager sourceEntityForClientSource:createOrUpdateIfNecessary:error:]_block_invoke.374
- __87+[HDSyncAnchorEntity getMinimumSyncAnchorsOfType:anchorMap:updatedSince:profile:error:]_block_invoke.361
- __87+[HDSyncAnchorEntity minimumFrozenAnchorInEpochs:store:entityIdentifier:profile:error:]_block_invoke.510
- __89-[HDSourceManager _sourceFromEphemeralSource:provenance:createOrUpdateIfNecessary:error:]_block_invoke.363
- __91-[HDWorkoutBuilderEntity _createTemporaryProtectedAssociatedSampleListInTransaction:error:]_block_invoke.447
- __93-[HDSourceManager _logicalSourceIDsWithoutLocalSourceForSourcesWithPredicate:database:error:]_block_invoke.430
- __94-[HDWorkoutBasicDataSource _workoutDataDestination:requestsSamplesOfType:from:to:transaction:]_block_invoke.441
- __CLASS_METHODS__TtC12HealthDaemon20HDHRIndicatorEEntity
- __CLASS_METHODS__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- __CLASS_METHODS__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- __CLASS_METHODS__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- __CLASS_METHODS__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- __DATA__TtC12HealthDaemon20HDHRIndicatorEEntity
- __DATA__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- __DATA__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- __DATA__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- __DATA__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- __HDAddBilateralQuantitySampleTable
- __HDAddOverheadSquatTable
- __INSTANCE_METHODS__TtC12HealthDaemon20HDHRIndicatorEEntity
- __INSTANCE_METHODS__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- __INSTANCE_METHODS__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- __INSTANCE_METHODS__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- __INSTANCE_METHODS__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- __METACLASS_DATA__TtC12HealthDaemon20HDHRIndicatorEEntity
- __METACLASS_DATA__TtC12HealthDaemon27HDHRIndicatorCResultsEntity
- __METACLASS_DATA__TtC12HealthDaemon27HDHRIndicatorEResultsEntity
- __METACLASS_DATA__TtC12HealthDaemon30HDHRFAAMeasureCollectionEntity
- __METACLASS_DATA__TtC12HealthDaemon30HDHRFABMeasureCollectionEntity
- ___52-[HDSleepDaySummaryBuilder applicableSleepSchedules]_block_invoke
- ___79-[HDDefaultWorkoutSessionController _setLiveActivityBackgroundAssertionTimeout]_block_invoke
- ___92-[HDWorkoutBuilderEntity _simplerSetupForEnumerationOfTypes:interval:profile:error:handler:]_block_invoke
- ___95-[HDWorkoutBuilderEntity _fasterSetupForEnumerationOfTypes:interval:transaction:error:handler:]_block_invoke
- ___block_descriptor_48_e8_32s40r_e14_v32?0q8q16d24l
- ___block_descriptor_48_e8_32s_e40_v16?0"HDMirroredWorkoutSessionServer"8l
- ___block_descriptor_56_e8_32s40s_e34_v16?0"<HDProfileReadyObserver>"8lu48l8
- ___block_descriptor_56_ea8_32s40s48bs_e9_B16?0^8l
- ___block_descriptor_64_ea8_32s40s48s56bs_e48_B32?0"HDDatabaseTransaction"8"NSString"16^24l
- ___block_descriptor_96_e8_32s40s48s56s64s72s80r88r_e72_B32?0"HDStatisticsCollectionCalculator"8"HKQuantityType"16"NSUUID"24l
- __block_literal_global.413
- __block_literal_global.481
- __block_literal_global.490
- __block_literal_global.494
- _objc_msgSend$applicableSleepSchedules
- _objc_msgSend$takeSessionAssertionForOwnerIdentifier:
- _symbolic _____ 12HealthDaemon20HDHRIndicatorEEntityC
- _symbolic _____ 12HealthDaemon27HDHRIndicatorCResultsEntityC
- _symbolic _____ 12HealthDaemon27HDHRIndicatorEResultsEntityC
- _symbolic _____ 12HealthDaemon30HDHRFAAMeasureCollectionEntityC
- _symbolic _____ 12HealthDaemon30HDHRFABMeasureCollectionEntityC

```
