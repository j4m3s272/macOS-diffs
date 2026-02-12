## HealthKit

> `/System/Library/Frameworks/HealthKit.framework/Versions/A/HealthKit`

```diff

-6106.0.0.0.0
-  __TEXT.__text: 0x3674e0
-  __TEXT.__auth_stubs: 0x34d0
-  __TEXT.__objc_methlist: 0x2f2e4
-  __TEXT.__cstring: 0x34213
-  __TEXT.__const: 0xe782
-  __TEXT.__oslogstring: 0xb6c3
-  __TEXT.__gcc_except_tab: 0x39fc
+6200.2.14.0.0
+  __TEXT.__text: 0x36efb0
+  __TEXT.__auth_stubs: 0x34c0
+  __TEXT.__objc_methlist: 0x2fab4
+  __TEXT.__cstring: 0x346a3
+  __TEXT.__const: 0xe792
+  __TEXT.__oslogstring: 0xb873
+  __TEXT.__gcc_except_tab: 0x3af4
   __TEXT.__ustring: 0x78
   __TEXT.__dlopen_cstrs: 0x1a8
   __TEXT.__constg_swiftt: 0x3064

   __TEXT.__swift_as_ret: 0x174
   __TEXT.__swift5_protos: 0x50
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0xf6b8
+  __TEXT.__unwind_info: 0xf870
   __TEXT.__eh_frame: 0x4598
-  __TEXT.__objc_classname: 0x8735
-  __TEXT.__objc_methname: 0x5c0e8
-  __TEXT.__objc_methtype: 0xbd87
-  __TEXT.__objc_stubs: 0x2a260
-  __DATA_CONST.__got: 0x1a58
-  __DATA_CONST.__const: 0x8478
-  __DATA_CONST.__objc_classlist: 0x1a80
+  __TEXT.__objc_classname: 0x87a0
+  __TEXT.__objc_methname: 0x5db1a
+  __TEXT.__objc_methtype: 0xbe5f
+  __TEXT.__objc_stubs: 0x2ae20
+  __DATA_CONST.__got: 0x1a70
+  __DATA_CONST.__const: 0x8490
+  __DATA_CONST.__objc_classlist: 0x1aa0
   __DATA_CONST.__objc_catlist: 0x1c0
   __DATA_CONST.__objc_protolist: 0x7c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x10ea8
+  __DATA_CONST.__objc_selrefs: 0x112e8
   __DATA_CONST.__objc_protorefs: 0x608
-  __DATA_CONST.__objc_superrefs: 0x1708
-  __DATA_CONST.__objc_arraydata: 0x6930
-  __AUTH_CONST.__auth_got: 0x1a80
+  __DATA_CONST.__objc_superrefs: 0x1718
+  __DATA_CONST.__objc_arraydata: 0x6968
+  __AUTH_CONST.__auth_got: 0x1a78
   __AUTH_CONST.__auth_ptr: 0x970
-  __AUTH_CONST.__const: 0x13e60
-  __AUTH_CONST.__cfstring: 0x31fc0
-  __AUTH_CONST.__objc_const: 0x4f470
-  __AUTH_CONST.__objc_intobj: 0x4338
+  __AUTH_CONST.__const: 0x13f30
+  __AUTH_CONST.__cfstring: 0x32500
+  __AUTH_CONST.__objc_const: 0x4fd78
+  __AUTH_CONST.__objc_intobj: 0x4380
   __AUTH_CONST.__objc_dictobj: 0x488
   __AUTH_CONST.__objc_doubleobj: 0x140
-  __AUTH_CONST.__objc_arrayobj: 0x708
-  __AUTH.__objc_data: 0xe8d0
+  __AUTH_CONST.__objc_arrayobj: 0x750
+  __AUTH.__objc_data: 0xe9e8
   __AUTH.__data: 0x19a8
-  __DATA.__objc_ivar: 0x2db0
+  __DATA.__objc_ivar: 0x2e3c
   __DATA.__data: 0xcdc8
-  __DATA.__bss: 0x189e0
+  __DATA.__bss: 0x189d0
   __DATA.__common: 0x778
-  __DATA_DIRTY.__objc_data: 0x24d0
+  __DATA_DIRTY.__objc_data: 0x24f8
   __DATA_DIRTY.__data: 0x130
-  __DATA_DIRTY.__bss: 0xca4
+  __DATA_DIRTY.__bss: 0xcb4
   __DATA_DIRTY.__common: 0xd8
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 9A40F476-7983-3C81-A220-C476C82BAABB
-  Functions: 23940
-  Symbols:   41478
+  UUID: B41475EF-0694-3D29-BFB5-8B5D32B24354
+  Functions: 24104
+  Symbols:   41831
   CStrings:  0
 
Symbols:
+ +[HKObjectType unprocessedBloodOxygenDataType]
+ +[HKSleepMetrics sleepMetricsWithMorningIndexRange:sleepAnalysisAsleepCount:sleepAnalysisInBedCount:sleepAnalysisCount:averageSleepDuration:averageInBedDuration:averageREMSleepDuration:averageCoreSleepDuration:averageDeepSleepDuration:averageUnspecifiedSleepDuration:averageAwakeDuration:bedtimeAchievedCount:sleepDurationGoalAchievedCount:sleepDurationGoalStreakCount:averageBedtimeMiss:averageSleepDurationGoalMiss:averageBedtime:averageWakeTime:averageInBedStartTime:averageInBedEndTime:averageSleepStartTime:averageSleepEndTime:standardDeviationActualTimeAsleep:standardDeviationScheduledTimeAsleep:standardDeviationActualVsScheduledTimeAsleep:averageSleepStartOffset:averageSleepEndOffset:averageInBedStartOffset:averageInBedEndOffset:]
+ +[HKSleepMetrics supportsSecureCoding]
+ +[HKSleepMetricsEngine _computeStandardDeviationFor:]
+ +[HKSleepMetricsEngine _dateComponentsForInterval:sinceDate:calendar:]
+ +[HKSleepMetricsEngine _firstAsleepSegment:]
+ +[HKSleepMetricsEngine _firstInBedSegment:]
+ +[HKSleepMetricsEngine _firstSegmentMatchingSleepValues:inPeriods:]
+ +[HKSleepMetricsEngine _generateConsiderationIntervalFromDaySummaries:morningIndexRange:]
+ +[HKSleepMetricsEngine _generateStrategyWithSleepDayInterval:considerationInterval:]
+ +[HKSleepMetricsEngine _lastAsleepSegment:]
+ +[HKSleepMetricsEngine _lastInBedSegment:]
+ +[HKSleepMetricsEngine _lastSegmentMatchingSleepValues:inPeriods:]
+ +[HKSleepMetricsEngine _timeIntervalForDate:sinceDate:calendar:]
+ +[HKSleepMetricsEngine sleepMetricsForDaySummaries:]
+ +[HKSleepMetricsEngine sleepMetricsForDaySummaries:inMorningIndexRange:]
+ +[HKUnprocessedBloodOxygenDataSample _isConcreteObjectClass]
+ +[HKUnprocessedBloodOxygenDataSample supportsSecureCoding]
+ +[HKUnprocessedBloodOxygenDataSample unprocessedBloodOxygenDataSampleWithPayload:startDate:endDate:device:metadata:]
+ -[HKActivityCache _lock_activeHoursGoalCount]
+ -[HKActivityCache _lock_activeHoursGoalPercentage]
+ -[HKActivityCache _lock_activeHoursGoal]
+ -[HKActivityCache _lock_activeHours]
+ -[HKActivityCache _lock_activityMoveMode]
+ -[HKActivityCache _lock_briskMinutesGoalInMinutes]
+ -[HKActivityCache _lock_briskMinutesGoalPercentage]
+ -[HKActivityCache _lock_briskMinutesGoal]
+ -[HKActivityCache _lock_briskMinutes]
+ -[HKActivityCache _lock_cacheIndex]
+ -[HKActivityCache _lock_dailyBriskMinutesStatistics]
+ -[HKActivityCache _lock_dailyEnergyBurnedStatistics]
+ -[HKActivityCache _lock_dailyMoveMinutesStatistics]
+ -[HKActivityCache _lock_dateComponents]
+ -[HKActivityCache _lock_deepBreathingDuration]
+ -[HKActivityCache _lock_endDate]
+ -[HKActivityCache _lock_energyBurnedGoalDate]
+ -[HKActivityCache _lock_energyBurnedGoalInKilocalories]
+ -[HKActivityCache _lock_energyBurnedGoalPercentage]
+ -[HKActivityCache _lock_energyBurnedGoal]
+ -[HKActivityCache _lock_energyBurnedInKilocalories]
+ -[HKActivityCache _lock_energyBurned]
+ -[HKActivityCache _lock_fallbackActiveHoursGoal]
+ -[HKActivityCache _lock_fallbackBriskMinutesGoal]
+ -[HKActivityCache _lock_flightsClimbed]
+ -[HKActivityCache _lock_hasActiveHoursGoalDate]
+ -[HKActivityCache _lock_hasActiveHoursGoal]
+ -[HKActivityCache _lock_hasActiveHours]
+ -[HKActivityCache _lock_hasBriskMinutesGoalDate]
+ -[HKActivityCache _lock_hasBriskMinutesGoal]
+ -[HKActivityCache _lock_hasBriskMinutes]
+ -[HKActivityCache _lock_hasDailyBriskMinutesStatistics]
+ -[HKActivityCache _lock_hasDailyEnergyBurnedStatistics]
+ -[HKActivityCache _lock_hasDailyMoveMinutesStatistics]
+ -[HKActivityCache _lock_hasDateComponents]
+ -[HKActivityCache _lock_hasDeepBreathingDuration]
+ -[HKActivityCache _lock_hasEnergyBurnedGoal]
+ -[HKActivityCache _lock_hasEnergyBurned]
+ -[HKActivityCache _lock_hasFlightsClimbed]
+ -[HKActivityCache _lock_hasMoveMinutesGoal]
+ -[HKActivityCache _lock_hasMoveMinutes]
+ -[HKActivityCache _lock_hasPushCount]
+ -[HKActivityCache _lock_hasStepCount]
+ -[HKActivityCache _lock_hasWalkingAndRunningDistance]
+ -[HKActivityCache _lock_hasWheelchairUse]
+ -[HKActivityCache _lock_isEqualToActivityCache:]
+ -[HKActivityCache _lock_isPaused]
+ -[HKActivityCache _lock_knownFields]
+ -[HKActivityCache _lock_metadata]
+ -[HKActivityCache _lock_moveMinutesGoalDate]
+ -[HKActivityCache _lock_moveMinutesGoalInMinutes]
+ -[HKActivityCache _lock_moveMinutesGoalPercentage]
+ -[HKActivityCache _lock_moveMinutesGoal]
+ -[HKActivityCache _lock_moveMinutes]
+ -[HKActivityCache _lock_pushCount]
+ -[HKActivityCache _lock_sequence]
+ -[HKActivityCache _lock_setActiveHours:]
+ -[HKActivityCache _lock_setActiveHoursGoal:date:]
+ -[HKActivityCache _lock_setActiveHoursGoal:date:].cold.1
+ -[HKActivityCache _lock_setActiveHoursGoalDateOnly:]
+ -[HKActivityCache _lock_setActiveHoursGoalOnly:]
+ -[HKActivityCache _lock_setActivityMoveMode:]
+ -[HKActivityCache _lock_setActivityMoveMode:].cold.1
+ -[HKActivityCache _lock_setBriskMinutes:]
+ -[HKActivityCache _lock_setBriskMinutesGoal:date:]
+ -[HKActivityCache _lock_setBriskMinutesGoal:date:].cold.1
+ -[HKActivityCache _lock_setBriskMinutesGoalDateOnly:]
+ -[HKActivityCache _lock_setBriskMinutesGoalOnly:]
+ -[HKActivityCache _lock_setCacheIndex:]
+ -[HKActivityCache _lock_setDailyBriskMinutesStatistics:]
+ -[HKActivityCache _lock_setDailyEnergyBurnedStatistics:]
+ -[HKActivityCache _lock_setDailyMoveMinutesStatistics:]
+ -[HKActivityCache _lock_setDeepBreathingDuration:]
+ -[HKActivityCache _lock_setEndDate:]
+ -[HKActivityCache _lock_setEnergyBurned:]
+ -[HKActivityCache _lock_setEnergyBurnedGoal:date:]
+ -[HKActivityCache _lock_setEnergyBurnedGoalDateOnly:]
+ -[HKActivityCache _lock_setEnergyBurnedGoalOnly:]
+ -[HKActivityCache _lock_setFlightsClimbed:]
+ -[HKActivityCache _lock_setMetadata:]
+ -[HKActivityCache _lock_setMoveMinutes:]
+ -[HKActivityCache _lock_setMoveMinutesGoal:date:]
+ -[HKActivityCache _lock_setMoveMinutesGoalDateOnly:]
+ -[HKActivityCache _lock_setMoveMinutesGoalOnly:]
+ -[HKActivityCache _lock_setPaused:]
+ -[HKActivityCache _lock_setPushCount:]
+ -[HKActivityCache _lock_setSequence:]
+ -[HKActivityCache _lock_setStartDate:]
+ -[HKActivityCache _lock_setStepCount:]
+ -[HKActivityCache _lock_setVersion:]
+ -[HKActivityCache _lock_setWalkingAndRunningDistance:]
+ -[HKActivityCache _lock_setWheelchairUse:]
+ -[HKActivityCache _lock_startDate]
+ -[HKActivityCache _lock_stepCount]
+ -[HKActivityCache _lock_version]
+ -[HKActivityCache _lock_walkingAndRunningDistanceInMeters]
+ -[HKActivityCache _lock_walkingAndRunningDistance]
+ -[HKActivityCache _lock_wheelchairUse]
+ -[HKActivityCache _setEndDate:]
+ -[HKActivityCache _setMetadata:]
+ -[HKActivityCache _setStartDate:]
+ -[HKActivityCache endDate]
+ -[HKActivityCache metadata]
+ -[HKActivityCache startDate]
+ -[HKCorrelation _validateWithConfiguration:].cold.1
+ -[HKCorrelation _validateWithConfiguration:].cold.2
+ -[HKFeatureAvailabilityRequirementSatisfactionOverrideEligibility isRequirementOverridable:featureIdentifier:importExclusionDeviceDataSource:behavior:]
+ -[HKHealthStore _typesWithBothBloodPressureIfNeeded:]
+ -[HKHealthStore _typesWithBothBloodPressureIfNeeded:].cold.1
+ -[HKHealthStoreImplementation _typesWithBothBloodPressureIfNeeded:]
+ -[HKHealthStoreImplementation _typesWithBothBloodPressureIfNeeded:].cold.1
+ -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithDeviceType:prodFused:serialNumber:regionCode:]
+ -[HKImportExclusionDeviceDataSource isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:regionCode:]
+ -[HKSleepMetrics .cxx_destruct]
+ -[HKSleepMetrics averageAwakeDuration]
+ -[HKSleepMetrics averageBedtimeMiss]
+ -[HKSleepMetrics averageBedtime]
+ -[HKSleepMetrics averageCoreSleepDuration]
+ -[HKSleepMetrics averageDeepSleepDuration]
+ -[HKSleepMetrics averageInBedDuration]
+ -[HKSleepMetrics averageInBedEndOffset]
+ -[HKSleepMetrics averageInBedEndTime]
+ -[HKSleepMetrics averageInBedStartOffset]
+ -[HKSleepMetrics averageInBedStartTime]
+ -[HKSleepMetrics averageREMSleepDuration]
+ -[HKSleepMetrics averageSleepDurationGoalMiss]
+ -[HKSleepMetrics averageSleepDuration]
+ -[HKSleepMetrics averageSleepEndOffset]
+ -[HKSleepMetrics averageSleepEndTime]
+ -[HKSleepMetrics averageSleepStartOffset]
+ -[HKSleepMetrics averageSleepStartTime]
+ -[HKSleepMetrics averageUnspecifiedSleepDuration]
+ -[HKSleepMetrics averageWakeTime]
+ -[HKSleepMetrics bedtimeAchievedCount]
+ -[HKSleepMetrics encodeWithCoder:]
+ -[HKSleepMetrics hash]
+ -[HKSleepMetrics initWithCoder:]
+ -[HKSleepMetrics isEqual:]
+ -[HKSleepMetrics morningIndexRange]
+ -[HKSleepMetrics sleepAnalysisAsleepCount]
+ -[HKSleepMetrics sleepAnalysisCount]
+ -[HKSleepMetrics sleepAnalysisInBedCount]
+ -[HKSleepMetrics sleepDurationGoalAchievedCount]
+ -[HKSleepMetrics sleepDurationGoalStreakCount]
+ -[HKSleepMetrics standardDeviationActualTimeAsleep]
+ -[HKSleepMetrics standardDeviationActualVsScheduledTimeAsleep]
+ -[HKSleepMetrics standardDeviationScheduledTimeAsleep]
+ -[HKSleepMetricsEngine .cxx_destruct]
+ -[HKSleepMetricsEngine fetchSleepMetricsForMorningIndexRange:completion:]
+ -[HKSleepMetricsEngine initWithHealthStore:]
+ -[HKUnprocessedBloodOxygenDataSample .cxx_destruct]
+ -[HKUnprocessedBloodOxygenDataSample _setPayload:]
+ -[HKUnprocessedBloodOxygenDataSample encodeWithCoder:]
+ -[HKUnprocessedBloodOxygenDataSample initWithCoder:]
+ -[HKUnprocessedBloodOxygenDataSample payload]
+ -[HKWorkoutSession _runSetupPostClientMirroringStartHandlerWithCompletion:]
+ -[_HKBehavior enableBloodPressureValidations]
+ -[_HKBehavior setEnableBloodPressureValidations:]
+ -[_HKFeatureFlags bloodPressureValidationsEnabled]
+ -[_HKFeatureFlags setBloodPressureValidationsEnabled:]
+ -[_HKFeatureFlags setSleepResultsNotificationsOnWatch:]
+ -[_HKFeatureFlags sleepResultsNotificationsOnWatch]
+ -[_HKWorkoutObserver description]
+ GCC_except_table163
+ GCC_except_table172
+ GCC_except_table173
+ GCC_except_table216
+ GCC_except_table220
+ OBJC_IVAR_$_HKActivityCache._lock
+ OBJC_IVAR_$_HKJSONValidator._ivarLock
+ OBJC_IVAR_$_HKSleepMetrics._averageAwakeDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageBedtime
+ OBJC_IVAR_$_HKSleepMetrics._averageBedtimeMiss
+ OBJC_IVAR_$_HKSleepMetrics._averageCoreSleepDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageDeepSleepDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageInBedDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageInBedEndOffset
+ OBJC_IVAR_$_HKSleepMetrics._averageInBedEndTime
+ OBJC_IVAR_$_HKSleepMetrics._averageInBedStartOffset
+ OBJC_IVAR_$_HKSleepMetrics._averageInBedStartTime
+ OBJC_IVAR_$_HKSleepMetrics._averageREMSleepDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepDurationGoalMiss
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepEndOffset
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepEndTime
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepStartOffset
+ OBJC_IVAR_$_HKSleepMetrics._averageSleepStartTime
+ OBJC_IVAR_$_HKSleepMetrics._averageUnspecifiedSleepDuration
+ OBJC_IVAR_$_HKSleepMetrics._averageWakeTime
+ OBJC_IVAR_$_HKSleepMetrics._bedtimeAchievedCount
+ OBJC_IVAR_$_HKSleepMetrics._morningIndexRange
+ OBJC_IVAR_$_HKSleepMetrics._sleepAnalysisAsleepCount
+ OBJC_IVAR_$_HKSleepMetrics._sleepAnalysisCount
+ OBJC_IVAR_$_HKSleepMetrics._sleepAnalysisInBedCount
+ OBJC_IVAR_$_HKSleepMetrics._sleepDurationGoalAchievedCount
+ OBJC_IVAR_$_HKSleepMetrics._sleepDurationGoalStreakCount
+ OBJC_IVAR_$_HKSleepMetrics._standardDeviationActualTimeAsleep
+ OBJC_IVAR_$_HKSleepMetrics._standardDeviationActualVsScheduledTimeAsleep
+ OBJC_IVAR_$_HKSleepMetrics._standardDeviationScheduledTimeAsleep
+ OBJC_IVAR_$_HKSleepMetricsEngine._healthStore
+ OBJC_IVAR_$_HKUCUMUnitDisplayConverter._hkTableLock
+ OBJC_IVAR_$_HKUCUMUnitDisplayConverter._synonymLock
+ OBJC_IVAR_$_HKUnprocessedBloodOxygenDataSample._payload
+ OBJC_IVAR_$__HKFeatureFlags._bloodPressureValidationsEnabled
+ OBJC_IVAR_$__HKFeatureFlags._sleepResultsNotificationsOnWatch
+ _HKCategoryTypeIdentifierUnsuccessfulBloodOxygenSaturationAnalysisEvent
+ _HKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysis
+ _HKSleepCopyViaSecureCoding
+ _HKSleepDurationGoalLeeway
+ _HKSleepStandardDeviationDecimalPrecision
+ _HKSleepTestScheduleWithMetadata
+ _HKWatchECGSampleAvailabilityDays
+ _OBJC_CLASS_$_HKSleepMetrics
+ _OBJC_CLASS_$_HKSleepMetricsEngine
+ _OBJC_CLASS_$_HKUnprocessedBloodOxygenDataSample
+ _OBJC_CLASS_$_HKUnprocessedBloodOxygenDataType
+ _OBJC_METACLASS_$_HKSleepMetrics
+ _OBJC_METACLASS_$_HKSleepMetricsEngine
+ _OBJC_METACLASS_$_HKUnprocessedBloodOxygenDataSample
+ _OBJC_METACLASS_$_HKUnprocessedBloodOxygenDataType
+ __101-[HKHealthStoreImplementation _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.678
+ __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.526
+ __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.537
+ __33-[HKHealthStore dropEntitlement:]_block_invoke.768
+ __34-[HKHealthStore _supportsFeature:]_block_invoke.629
+ __34-[HKHealthStore _supportsFeature:]_block_invoke.629.cold.1
+ __34-[_HKWorkoutObserver setDelegate:]_block_invoke.18
+ __36-[HKHealthStore restoreEntitlement:]_block_invoke.771
+ __41-[HKWorkoutSession connectionInterrupted]_block_invoke.229
+ __41-[HKWorkoutSession connectionInterrupted]_block_invoke.229.cold.1
+ __41-[HKWorkoutSession connectionInterrupted]_block_invoke.233
+ __41-[HKWorkoutSession connectionInterrupted]_block_invoke.238.cold.1
+ __41-[HKWorkoutSession connectionInterrupted]_block_invoke.239
+ __45-[HKWorkoutSession client_didGenerateEvents:]_block_invoke.253
+ __45-[HKWorkoutSession endCurrentActivityOnDate:]_block_invoke.329
+ __45-[HKWorkoutSession endCurrentActivityOnDate:]_block_invoke.329.cold.1
+ __47-[HKHealthStoreImplementation dropEntitlement:]_block_invoke.778
+ __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.631
+ __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.631.cold.1
+ __49-[HKWorkoutSession client_didChangeToState:date:]_block_invoke.247
+ __50-[HKHealthStore _characteristicForDataType:error:]_block_invoke.618
+ __50-[HKHealthStoreImplementation restoreEntitlement:]_block_invoke.781
+ __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke.581
+ __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke_2.582
+ __51-[HKWorkoutSession _setupTaskServerWithCompletion:]_block_invoke.357
+ __51-[HKWorkoutSession _setupTaskServerWithCompletion:]_block_invoke.357.cold.1
+ __54-[HKHealthStore _setCharacteristic:forDataType:error:]_block_invoke.621
+ __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.653
+ __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.653.cold.1
+ __58-[HKHealthStore setAllHealthDataAccessForSiri:completion:]_block_invoke.758
+ __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.709
+ __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.709.cold.1
+ __59-[HKHealthStore recoverActiveWorkoutSessionWithCompletion:]_block_invoke.649
+ __59-[_HKWorkoutObserver currentWorkoutSnapshotWithCompletion:]_block_invoke.22
+ __60-[_HKWorkoutObserver clientRemote_didUpdateWorkoutSnapshot:]_block_invoke.85
+ __61-[HKWorkoutSession _queue_enqueueStateEvent:date:completion:]_block_invoke.288
+ __64-[HKHealthStoreImplementation _characteristicForDataType:error:]_block_invoke.620
+ __65-[HKWorkoutSession stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.343
+ __65-[HKWorkoutSession stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.343.cold.1
+ __66-[HKWorkoutSession _setupMirroredSessionTaskServerWithCompletion:]_block_invoke.361
+ __66-[HKWorkoutSession _setupMirroredSessionTaskServerWithCompletion:]_block_invoke.361.cold.1
+ __66-[HKWorkoutSession startMirroringToCompanionDeviceWithCompletion:]_block_invoke.340
+ __66-[HKWorkoutSession startMirroringToCompanionDeviceWithCompletion:]_block_invoke.340.cold.1
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.722
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.730
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.730.cold.1
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.731
+ __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke_2.723
+ __68-[HKHealthStoreImplementation _setCharacteristic:forDataType:error:]_block_invoke.623
+ __68-[HKWorkoutSession beginNewActivityWithConfiguration:date:metadata:]_block_invoke.328
+ __68-[HKWorkoutSession beginNewActivityWithConfiguration:date:metadata:]_block_invoke.328.cold.1
+ __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.25
+ __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.29
+ __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.29.cold.1
+ __70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.760
+ __70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke_2.cold.1
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.590
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.594
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.591
+ __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.595
+ __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.656
+ __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.656.cold.1
+ __70-[HKWorkoutSession _queue_sendPendingDataUpdateToRemoteWorkoutSession]_block_invoke.350
+ __70-[HKWorkoutSession _queue_sendPendingDataUpdateToRemoteWorkoutSession]_block_invoke.350.cold.1
+ __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.320
+ __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.325
+ __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.325.cold.1
+ __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke_2.322
+ __71-[HKWorkoutSession client_didDisconnectFromRemoteWithError:completion:]_block_invoke.282
+ __72-[HKHealthStore _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.572
+ __72-[HKHealthStoreImplementation setAllHealthDataAccessForSiri:completion:]_block_invoke.762
+ __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712
+ __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712.cold.1
+ __73-[HKHealthStoreImplementation recoverActiveWorkoutSessionWithCompletion:]_block_invoke.652
+ __74-[HKHealthStore _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.658
+ __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke.767
+ __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke_2.768
+ __75-[HKWorkoutSession _runSetupPostClientMirroringStartHandlerWithCompletion:]_block_invoke_2.cold.1
+ __76-[HKWorkoutSession stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.304
+ __76-[HKWorkoutSession stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.304.cold.1
+ __77-[HKWorkoutSession client_didReceiveDataFromRemoteWorkoutSession:completion:]_block_invoke.269
+ __79-[HKHealthStore clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.549
+ __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.536
+ __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.536.cold.1
+ __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.731
+ __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.731.cold.1
+ __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.466
+ __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.469
+ __84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.770
+ __84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke_2.cold.1
+ __84-[HKHealthStoreImplementation deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.596
+ __86-[HKHealthStoreImplementation _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.583
+ __87-[HKHealthStore _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.675
+ __88-[HKHealthStoreImplementation _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.661
+ __93-[HKHealthStoreImplementation clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.560
+ __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.547
+ __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.547.cold.1
+ __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.477
+ __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.480
+ __HKDataTypeIdentifierUnprocessedBloodOxygenData
+ __HKSleepSafeAverageDurationRoundedToNearestMinute
+ __OBJC_$_CLASS_METHODS_HKSleepMetrics
+ __OBJC_$_CLASS_METHODS_HKSleepMetricsEngine
+ __OBJC_$_CLASS_METHODS_HKUnprocessedBloodOxygenDataSample
+ __OBJC_$_CLASS_PROP_LIST_HKSleepMetrics
+ __OBJC_$_INSTANCE_METHODS_HKSleepMetrics
+ __OBJC_$_INSTANCE_METHODS_HKSleepMetricsEngine
+ __OBJC_$_INSTANCE_METHODS_HKUnprocessedBloodOxygenDataSample
+ __OBJC_$_INSTANCE_VARIABLES_HKSleepMetrics
+ __OBJC_$_INSTANCE_VARIABLES_HKSleepMetricsEngine
+ __OBJC_$_INSTANCE_VARIABLES_HKUnprocessedBloodOxygenDataSample
+ __OBJC_$_PROP_LIST_HKSleepMetrics
+ __OBJC_$_PROP_LIST_HKUnprocessedBloodOxygenDataSample
+ __OBJC_CLASS_PROTOCOLS_$_HKSleepMetrics
+ __OBJC_CLASS_PROTOCOLS_$_HKUnprocessedBloodOxygenDataSample
+ __OBJC_CLASS_RO_$_HKSleepMetrics
+ __OBJC_CLASS_RO_$_HKSleepMetricsEngine
+ __OBJC_CLASS_RO_$_HKUnprocessedBloodOxygenDataSample
+ __OBJC_CLASS_RO_$_HKUnprocessedBloodOxygenDataType
+ __OBJC_METACLASS_RO_$_HKSleepMetrics
+ __OBJC_METACLASS_RO_$_HKSleepMetricsEngine
+ __OBJC_METACLASS_RO_$_HKUnprocessedBloodOxygenDataSample
+ __OBJC_METACLASS_RO_$_HKUnprocessedBloodOxygenDataType
+ ___116+[HKUnprocessedBloodOxygenDataSample unprocessedBloodOxygenDataSampleWithPayload:startDate:endDate:device:metadata:]_block_invoke
+ ___50-[_HKFeatureFlags bloodPressureValidationsEnabled]_block_invoke
+ ___51-[_HKFeatureFlags sleepResultsNotificationsOnWatch]_block_invoke
+ ___70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke_2
+ ___72+[HKSleepMetricsEngine sleepMetricsForDaySummaries:inMorningIndexRange:]_block_invoke
+ ___73-[HKSleepMetricsEngine fetchSleepMetricsForMorningIndexRange:completion:]_block_invoke
+ ___75-[HKWorkoutSession _runSetupPostClientMirroringStartHandlerWithCompletion:]_block_invoke
+ ___75-[HKWorkoutSession _runSetupPostClientMirroringStartHandlerWithCompletion:]_block_invoke_2
+ ___84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke_2
+ ___block_descriptor_40_e8_32s_e44_v16?0"HKUnprocessedBloodOxygenDataSample"8l
+ ___block_descriptor_56_e8_32r_e17_v32?0{?=qq}8^B24l
+ ___block_descriptor_64_e8_32s40bs_e56_v32?0"HKSleepDaySummaryQuery"8"NSArray"16"NSError"24l
+ __block_literal_global.104
+ __block_literal_global.107
+ __block_literal_global.110
+ __block_literal_global.116
+ __block_literal_global.119
+ __block_literal_global.140
+ __block_literal_global.166
+ __block_literal_global.247
+ __block_literal_global.285
+ __block_literal_global.319
+ __block_literal_global.473
+ __block_literal_global.484
+ __block_literal_global.490
+ __block_literal_global.515
+ __block_literal_global.526
+ __block_literal_global.538
+ __block_literal_global.549
+ __block_literal_global.633
+ __block_literal_global.635
+ __block_literal_global.637
+ __block_literal_global.652
+ __block_literal_global.690
+ __block_literal_global.706
+ __block_literal_global.711
+ __block_literal_global.736
+ __block_literal_global.738
+ __block_literal_global.74
+ __block_literal_global.740
+ __block_literal_global.742
+ __block_literal_global.744
+ __block_literal_global.746
+ __block_literal_global.748
+ __block_literal_global.762
+ __block_literal_global.772
+ __block_literal_global.92
+ __block_literal_global.95
+ _fmod
+ _objc_msgSend$_computeStandardDeviationFor:
+ _objc_msgSend$_dateComponentsForInterval:sinceDate:calendar:
+ _objc_msgSend$_firstAsleepSegment:
+ _objc_msgSend$_firstInBedSegment:
+ _objc_msgSend$_firstSegmentMatchingSleepValues:inPeriods:
+ _objc_msgSend$_generateConsiderationIntervalFromDaySummaries:morningIndexRange:
+ _objc_msgSend$_generateStrategyWithSleepDayInterval:considerationInterval:
+ _objc_msgSend$_lastAsleepSegment:
+ _objc_msgSend$_lastInBedSegment:
+ _objc_msgSend$_lastSegmentMatchingSleepValues:inPeriods:
+ _objc_msgSend$_lock_activeHours
+ _objc_msgSend$_lock_activeHoursGoal
+ _objc_msgSend$_lock_activeHoursGoalCount
+ _objc_msgSend$_lock_activeHoursGoalPercentage
+ _objc_msgSend$_lock_activityMoveMode
+ _objc_msgSend$_lock_briskMinutes
+ _objc_msgSend$_lock_briskMinutesGoal
+ _objc_msgSend$_lock_briskMinutesGoalInMinutes
+ _objc_msgSend$_lock_briskMinutesGoalPercentage
+ _objc_msgSend$_lock_cacheIndex
+ _objc_msgSend$_lock_dailyBriskMinutesStatistics
+ _objc_msgSend$_lock_dailyEnergyBurnedStatistics
+ _objc_msgSend$_lock_dailyMoveMinutesStatistics
+ _objc_msgSend$_lock_dateComponents
+ _objc_msgSend$_lock_endDate
+ _objc_msgSend$_lock_energyBurned
+ _objc_msgSend$_lock_energyBurnedGoal
+ _objc_msgSend$_lock_energyBurnedGoalDate
+ _objc_msgSend$_lock_energyBurnedGoalInKilocalories
+ _objc_msgSend$_lock_energyBurnedGoalPercentage
+ _objc_msgSend$_lock_energyBurnedInKilocalories
+ _objc_msgSend$_lock_fallbackActiveHoursGoal
+ _objc_msgSend$_lock_fallbackBriskMinutesGoal
+ _objc_msgSend$_lock_hasActiveHours
+ _objc_msgSend$_lock_hasActiveHoursGoal
+ _objc_msgSend$_lock_hasActiveHoursGoalDate
+ _objc_msgSend$_lock_hasBriskMinutes
+ _objc_msgSend$_lock_hasBriskMinutesGoal
+ _objc_msgSend$_lock_hasBriskMinutesGoalDate
+ _objc_msgSend$_lock_hasDailyBriskMinutesStatistics
+ _objc_msgSend$_lock_hasDailyEnergyBurnedStatistics
+ _objc_msgSend$_lock_hasDailyMoveMinutesStatistics
+ _objc_msgSend$_lock_hasDateComponents
+ _objc_msgSend$_lock_hasDeepBreathingDuration
+ _objc_msgSend$_lock_hasEnergyBurned
+ _objc_msgSend$_lock_hasEnergyBurnedGoal
+ _objc_msgSend$_lock_hasFlightsClimbed
+ _objc_msgSend$_lock_hasMoveMinutes
+ _objc_msgSend$_lock_hasMoveMinutesGoal
+ _objc_msgSend$_lock_hasPushCount
+ _objc_msgSend$_lock_hasStepCount
+ _objc_msgSend$_lock_hasWalkingAndRunningDistance
+ _objc_msgSend$_lock_hasWheelchairUse
+ _objc_msgSend$_lock_isEqualToActivityCache:
+ _objc_msgSend$_lock_isPaused
+ _objc_msgSend$_lock_knownFields
+ _objc_msgSend$_lock_metadata
+ _objc_msgSend$_lock_moveMinutes
+ _objc_msgSend$_lock_moveMinutesGoal
+ _objc_msgSend$_lock_moveMinutesGoalDate
+ _objc_msgSend$_lock_moveMinutesGoalInMinutes
+ _objc_msgSend$_lock_moveMinutesGoalPercentage
+ _objc_msgSend$_lock_sequence
+ _objc_msgSend$_lock_setActiveHours:
+ _objc_msgSend$_lock_setActiveHoursGoal:date:
+ _objc_msgSend$_lock_setActiveHoursGoalDateOnly:
+ _objc_msgSend$_lock_setActiveHoursGoalOnly:
+ _objc_msgSend$_lock_setActivityMoveMode:
+ _objc_msgSend$_lock_setBriskMinutes:
+ _objc_msgSend$_lock_setBriskMinutesGoal:date:
+ _objc_msgSend$_lock_setBriskMinutesGoalDateOnly:
+ _objc_msgSend$_lock_setBriskMinutesGoalOnly:
+ _objc_msgSend$_lock_setCacheIndex:
+ _objc_msgSend$_lock_setDailyBriskMinutesStatistics:
+ _objc_msgSend$_lock_setDailyEnergyBurnedStatistics:
+ _objc_msgSend$_lock_setDailyMoveMinutesStatistics:
+ _objc_msgSend$_lock_setDeepBreathingDuration:
+ _objc_msgSend$_lock_setEndDate:
+ _objc_msgSend$_lock_setEnergyBurned:
+ _objc_msgSend$_lock_setEnergyBurnedGoal:date:
+ _objc_msgSend$_lock_setEnergyBurnedGoalDateOnly:
+ _objc_msgSend$_lock_setEnergyBurnedGoalOnly:
+ _objc_msgSend$_lock_setFlightsClimbed:
+ _objc_msgSend$_lock_setMetadata:
+ _objc_msgSend$_lock_setMoveMinutes:
+ _objc_msgSend$_lock_setMoveMinutesGoal:date:
+ _objc_msgSend$_lock_setMoveMinutesGoalDateOnly:
+ _objc_msgSend$_lock_setMoveMinutesGoalOnly:
+ _objc_msgSend$_lock_setPaused:
+ _objc_msgSend$_lock_setPushCount:
+ _objc_msgSend$_lock_setSequence:
+ _objc_msgSend$_lock_setStartDate:
+ _objc_msgSend$_lock_setStepCount:
+ _objc_msgSend$_lock_setVersion:
+ _objc_msgSend$_lock_setWalkingAndRunningDistance:
+ _objc_msgSend$_lock_setWheelchairUse:
+ _objc_msgSend$_lock_startDate
+ _objc_msgSend$_lock_version
+ _objc_msgSend$_lock_walkingAndRunningDistance
+ _objc_msgSend$_lock_walkingAndRunningDistanceInMeters
+ _objc_msgSend$_lock_wheelchairUse
+ _objc_msgSend$_runSetupPostClientMirroringStartHandlerWithCompletion:
+ _objc_msgSend$_timeIntervalForDate:sinceDate:calendar:
+ _objc_msgSend$_typesWithBothBloodPressureIfNeeded:
+ _objc_msgSend$bloodPressureValidationsEnabled
+ _objc_msgSend$durationsForStrategy:
+ _objc_msgSend$enableBloodPressureValidations
+ _objc_msgSend$finishEncoding
+ _objc_msgSend$hasNonZeroSleepDurationGoal
+ _objc_msgSend$hk_enumerateDayIndexRangesWithOptions:usingBlock:
+ _objc_msgSend$hk_quantityWithSeconds:
+ _objc_msgSend$hk_sleepDayIntervalForMorningIndexRange:calendar:
+ _objc_msgSend$initWithDouble:
+ _objc_msgSend$initWithMorningIndexRange:ascending:limit:options:resultsHandler:
+ _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingCompanionAnalysisImportAllowedForActiveWatchWithDeviceType:prodFused:serialNumber:regionCode:
+ _objc_msgSend$isHKFeatureIdentifierOxygenSaturationRecordingImportAllowedForActiveWatchWithDeviceType:serialNumber:regionCode:
+ _objc_msgSend$isRequirementOverridable:featureIdentifier:importExclusionDeviceDataSource:behavior:
+ _objc_msgSend$primarySchedule
+ _objc_msgSend$remote_runSetupPostClientMirroringStartHandlerWithCompletion:
+ _objc_msgSend$setBloodPressureValidationsEnabled:
+ _objc_msgSend$sleepMetricsForDaySummaries:inMorningIndexRange:
+ _objc_msgSend$sleepMetricsWithMorningIndexRange:sleepAnalysisAsleepCount:sleepAnalysisInBedCount:sleepAnalysisCount:averageSleepDuration:averageInBedDuration:averageREMSleepDuration:averageCoreSleepDuration:averageDeepSleepDuration:averageUnspecifiedSleepDuration:averageAwakeDuration:bedtimeAchievedCount:sleepDurationGoalAchievedCount:sleepDurationGoalStreakCount:averageBedtimeMiss:averageSleepDurationGoalMiss:averageBedtime:averageWakeTime:averageInBedStartTime:averageInBedEndTime:averageSleepStartTime:averageSleepEndTime:standardDeviationActualTimeAsleep:standardDeviationScheduledTimeAsleep:standardDeviationActualVsScheduledTimeAsleep:averageSleepStartOffset:averageSleepEndOffset:averageInBedStartOffset:averageInBedEndOffset:
+ _objc_msgSend$unprocessedBloodOxygenDataType
- -[HKActivityCache _fallbackActiveHoursGoal]
- -[HKActivityCache _fallbackBriskMinutesGoal]
- -[HKActivityCache _setActiveHoursGoal:date:].cold.1
- -[HKActivityCache _setActivityMoveMode:].cold.1
- -[HKActivityCache _setBriskMinutesGoal:date:].cold.1
- -[HKFeatureAvailabilityRequirementSatisfactionOverrideEligibility isRequirementOverridable:featureIdentifier:dataSource:]
- -[HKHealthStore _throwIfBothBloodPressureTypesNotRequestedForSharing:types:]
- -[HKHealthStore _throwIfBothBloodPressureTypesNotRequestedForSharing:types:].cold.1
- -[HKHealthStoreImplementation _throwIfBothBloodPressureTypesNotRequestedForSharing:types:]
- -[HKHealthStoreImplementation _throwIfBothBloodPressureTypesNotRequestedForSharing:types:].cold.1
- -[_HKFeatureFlags cycleTrackingGeminiOrchestration]
- -[_HKFeatureFlags maskRestingHeartRateSamplesWithSleepSamples]
- -[_HKFeatureFlags setCycleTrackingGeminiOrchestration:]
- -[_HKFeatureFlags setMaskRestingHeartRateSamplesWithSleepSamples:]
- GCC_except_table117
- GCC_except_table152
- GCC_except_table157
- GCC_except_table158
- GCC_except_table164
- GCC_except_table65
- OBJC_IVAR_$__HKFeatureFlags._cycleTrackingGeminiOrchestration
- OBJC_IVAR_$__HKFeatureFlags._maskRestingHeartRateSamplesWithSleepSamples
- __101-[HKHealthStoreImplementation _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.681
- __103-[HKHealthStore beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.532
- __117-[HKHealthStoreImplementation beginAuthorizationDelegateTransactionWithSessionIdentifier:sourceHandler:errorHandler:]_block_invoke.543
- __33-[HKHealthStore dropEntitlement:]_block_invoke.769
- __34-[HKHealthStore _supportsFeature:]_block_invoke.632
- __34-[HKHealthStore _supportsFeature:]_block_invoke.632.cold.1
- __36-[HKHealthStore restoreEntitlement:]_block_invoke.772
- __41-[HKWorkoutSession connectionInterrupted]_block_invoke.228
- __41-[HKWorkoutSession connectionInterrupted]_block_invoke.228.cold.1
- __41-[HKWorkoutSession connectionInterrupted]_block_invoke.232
- __41-[HKWorkoutSession connectionInterrupted]_block_invoke.237
- __41-[HKWorkoutSession connectionInterrupted]_block_invoke.237.cold.1
- __45-[HKWorkoutSession client_didGenerateEvents:]_block_invoke.252
- __45-[HKWorkoutSession endCurrentActivityOnDate:]_block_invoke.328
- __45-[HKWorkoutSession endCurrentActivityOnDate:]_block_invoke.328.cold.1
- __47-[HKHealthStoreImplementation dropEntitlement:]_block_invoke.779
- __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.634
- __48-[HKHealthStoreImplementation _supportsFeature:]_block_invoke.634.cold.1
- __49-[HKWorkoutSession client_didChangeToState:date:]_block_invoke.246
- __50-[HKHealthStore _characteristicForDataType:error:]_block_invoke.621
- __50-[HKHealthStoreImplementation restoreEntitlement:]_block_invoke.782
- __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke.584
- __51-[HKHealthStore _deleteObjects:options:completion:]_block_invoke_2.585
- __51-[HKWorkoutSession _setupTaskServerWithCompletion:]_block_invoke.356
- __51-[HKWorkoutSession _setupTaskServerWithCompletion:]_block_invoke.356.cold.1
- __54-[HKHealthStore _setCharacteristic:forDataType:error:]_block_invoke.624
- __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.656
- __56-[HKHealthStore setWorkoutSessionMirroringStartHandler:]_block_invoke.656.cold.1
- __58-[HKHealthStore setAllHealthDataAccessForSiri:completion:]_block_invoke.761
- __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712
- __59-[HKHealthStore _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.712.cold.1
- __59-[HKHealthStore recoverActiveWorkoutSessionWithCompletion:]_block_invoke.652
- __59-[_HKWorkoutObserver currentWorkoutSnapshotWithCompletion:]_block_invoke.17
- __60-[_HKWorkoutObserver clientRemote_didUpdateWorkoutSnapshot:]_block_invoke.80
- __61-[HKWorkoutSession _queue_enqueueStateEvent:date:completion:]_block_invoke.287
- __64-[HKHealthStoreImplementation _characteristicForDataType:error:]_block_invoke.623
- __65-[HKWorkoutSession stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.342
- __65-[HKWorkoutSession stopMirroringToCompanionDeviceWithCompletion:]_block_invoke.342.cold.1
- __66-[HKWorkoutSession _setupMirroredSessionTaskServerWithCompletion:]_block_invoke.360
- __66-[HKWorkoutSession _setupMirroredSessionTaskServerWithCompletion:]_block_invoke.360.cold.1
- __66-[HKWorkoutSession startMirroringToCompanionDeviceWithCompletion:]_block_invoke.339
- __66-[HKWorkoutSession startMirroringToCompanionDeviceWithCompletion:]_block_invoke.339.cold.1
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.725
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.733
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.733.cold.1
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.734
- __67-[HKHealthStore splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke_2.726
- __68-[HKHealthStoreImplementation _setCharacteristic:forDataType:error:]_block_invoke.626
- __68-[HKWorkoutSession beginNewActivityWithConfiguration:date:metadata:]_block_invoke.327
- __68-[HKWorkoutSession beginNewActivityWithConfiguration:date:metadata:]_block_invoke.327.cold.1
- __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.20
- __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.24
- __68-[_HKWorkoutObserver waitForAutomaticWorkoutRecoveryWithCompletion:]_block_invoke.24.cold.1
- __70-[HKHealthStore clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.763
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.593
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.597
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.594
- __70-[HKHealthStore deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke_2.598
- __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.659
- __70-[HKHealthStoreImplementation setWorkoutSessionMirroringStartHandler:]_block_invoke.659.cold.1
- __70-[HKWorkoutSession _queue_sendPendingDataUpdateToRemoteWorkoutSession]_block_invoke.349
- __70-[HKWorkoutSession _queue_sendPendingDataUpdateToRemoteWorkoutSession]_block_invoke.349.cold.1
- __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.319
- __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.324
- __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke.324.cold.1
- __70-[HKWorkoutSession enableAutomaticDetectionForActivityConfigurations:]_block_invoke_2.321
- __71-[HKWorkoutSession client_didDisconnectFromRemoteWithError:completion:]_block_invoke.281
- __72-[HKHealthStore _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.575
- __72-[HKHealthStoreImplementation setAllHealthDataAccessForSiri:completion:]_block_invoke.765
- __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.715
- __73-[HKHealthStoreImplementation _closeTransactionWithTypes:anchor:ackTime:]_block_invoke.715.cold.1
- __73-[HKHealthStoreImplementation recoverActiveWorkoutSessionWithCompletion:]_block_invoke.655
- __74-[HKHealthStore _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.661
- __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke.770
- __75-[HKHealthStoreImplementation getAllHealthDataAccessForSiriWithCompletion:]_block_invoke_2.771
- __76-[HKWorkoutSession stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.303
- __76-[HKWorkoutSession stateMachine:didTransition:fromState:toState:date:error:]_block_invoke.303.cold.1
- __77-[HKWorkoutSession client_didReceiveDataFromRemoteWorkoutSession:completion:]_block_invoke.268
- __79-[HKHealthStore clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.552
- __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.539
- __80-[HKHealthStore endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.539.cold.1
- __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.734
- __81-[HKHealthStoreImplementation splitTotalEnergy:startDate:endDate:resultsHandler:]_block_invoke.734.cold.1
- __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.465
- __84-[HKHealthStore requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.468
- __84-[HKHealthStoreImplementation clientRemote_didCreateRemoteSessionWithConfiguration:]_block_invoke.773
- __84-[HKHealthStoreImplementation deleteObjectsOfType:predicate:options:withCompletion:]_block_invoke.599
- __86-[HKHealthStoreImplementation _saveObjects:atomically:skipInsertionFilter:completion:]_block_invoke.586
- __87-[HKHealthStore _relateReplaceRatingOfExertionSample:toWorkout:forActivity:completion:]_block_invoke.678
- __88-[HKHealthStoreImplementation _setMirroredWorkoutSessionObserverStateToEnabled:handler:]_block_invoke.664
- __93-[HKHealthStoreImplementation clientRemote_presentAuthorizationWithRequestRecord:completion:]_block_invoke.563
- __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.550
- __94-[HKHealthStoreImplementation endAuthorizationDelegateTransactionWithSessionIdentifier:error:]_block_invoke.550.cold.1
- __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.476
- __98-[HKHealthStoreImplementation requestAuthorizationToShareTypes:readTypes:shouldPrompt:completion:]_block_invoke.479
- ___34-[_HKWorkoutObserver setDelegate:]_block_invoke_2
- ___51-[_HKFeatureFlags cycleTrackingGeminiOrchestration]_block_invoke
- ___62-[_HKFeatureFlags maskRestingHeartRateSamplesWithSleepSamples]_block_invoke
- __block_literal_global.102
- __block_literal_global.111
- __block_literal_global.114
- __block_literal_global.120
- __block_literal_global.123
- __block_literal_global.132
- __block_literal_global.135
- __block_literal_global.138
- __block_literal_global.144
- __block_literal_global.240
- __block_literal_global.284
- __block_literal_global.318
- __block_literal_global.383
- __block_literal_global.472
- __block_literal_global.483
- __block_literal_global.518
- __block_literal_global.529
- __block_literal_global.541
- __block_literal_global.552
- __block_literal_global.641
- __block_literal_global.643
- __block_literal_global.645
- __block_literal_global.658
- __block_literal_global.702
- __block_literal_global.712
- __block_literal_global.717
- __block_literal_global.739
- __block_literal_global.741
- __block_literal_global.743
- __block_literal_global.745
- __block_literal_global.747
- __block_literal_global.749
- __block_literal_global.751
- __block_literal_global.96
- __block_literal_global.99
- _objc_msgSend$_activeHoursGoalCount
- _objc_msgSend$_briskMinutesGoalInMinutes
- _objc_msgSend$_energyBurnedGoalInKilocalories
- _objc_msgSend$_energyBurnedInKilocalories
- _objc_msgSend$_fallbackActiveHoursGoal
- _objc_msgSend$_fallbackBriskMinutesGoal
- _objc_msgSend$_moveMinutesGoalInMinutes
- _objc_msgSend$_setCacheIndex:
- _objc_msgSend$_setSequence:
- _objc_msgSend$_throwIfBothBloodPressureTypesNotRequestedForSharing:types:
- _objc_msgSend$_walkingAndRunningDistanceInMeters
- _objc_msgSend$hasActiveHours
- _objc_msgSend$hasActiveHoursGoal
- _objc_msgSend$hasActiveHoursGoalDate
- _objc_msgSend$hasBriskMinutes
- _objc_msgSend$hasBriskMinutesGoal
- _objc_msgSend$hasBriskMinutesGoalDate
- _objc_msgSend$hasDeepBreathingDuration
- _objc_msgSend$hasEnergyBurned
- _objc_msgSend$hasEnergyBurnedGoal
- _objc_msgSend$hasFlightsClimbed
- _objc_msgSend$hasMoveMinutes
- _objc_msgSend$hasMoveMinutesGoal
- _objc_msgSend$hasPushCount
- _objc_msgSend$hasStepCount
- _objc_msgSend$hasWalkingAndRunningDistance
- _objc_msgSend$hasWheelchairUse
- _objc_msgSend$isRequirementOverridable:featureIdentifier:dataSource:
- _objc_msgSend$sequence

```
