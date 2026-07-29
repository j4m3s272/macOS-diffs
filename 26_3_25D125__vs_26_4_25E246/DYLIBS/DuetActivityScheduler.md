## DuetActivityScheduler

> `/System/Library/PrivateFrameworks/DuetActivityScheduler.framework/Versions/A/DuetActivityScheduler`

```diff

-2109.81.1.0.0
-  __TEXT.__text: 0x35950
-  __TEXT.__auth_stubs: 0x520
-  __TEXT.__objc_methlist: 0x3dd8
+2109.101.1.0.0
+  __TEXT.__text: 0x3a274
+  __TEXT.__auth_stubs: 0x590
+  __TEXT.__objc_methlist: 0x40e8
   __TEXT.__const: 0x148
-  __TEXT.__cstring: 0x22f5
-  __TEXT.__oslogstring: 0x2829
-  __TEXT.__gcc_except_tab: 0x1318
-  __TEXT.__unwind_info: 0xeb0
-  __TEXT.__objc_classname: 0x70e
-  __TEXT.__objc_methname: 0x9396
-  __TEXT.__objc_methtype: 0x1a50
-  __TEXT.__objc_stubs: 0x5200
-  __DATA_CONST.__got: 0x290
-  __DATA_CONST.__const: 0x420
-  __DATA_CONST.__objc_classlist: 0x128
-  __DATA_CONST.__objc_catlist: 0x28
+  __TEXT.__cstring: 0x24e5
+  __TEXT.__oslogstring: 0x2a58
+  __TEXT.__gcc_except_tab: 0x139c
+  __TEXT.__unwind_info: 0x11e8
+  __TEXT.__objc_classname: 0x731
+  __TEXT.__objc_methname: 0x9a0f
+  __TEXT.__objc_methtype: 0x1b90
+  __TEXT.__objc_stubs: 0x5740
+  __DATA_CONST.__got: 0x2c0
+  __DATA_CONST.__const: 0x428
+  __DATA_CONST.__objc_classlist: 0x130
+  __DATA_CONST.__objc_catlist: 0x48
   __DATA_CONST.__objc_protolist: 0x110
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2218
+  __DATA_CONST.__objc_selrefs: 0x23b0
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xf0
-  __DATA_CONST.__objc_arraydata: 0x40
-  __AUTH_CONST.__auth_got: 0x2a0
-  __AUTH_CONST.__const: 0xcc0
-  __AUTH_CONST.__cfstring: 0x3320
-  __AUTH_CONST.__objc_const: 0x6f18
-  __AUTH_CONST.__objc_intobj: 0x120
+  __DATA_CONST.__objc_superrefs: 0xf8
+  __DATA_CONST.__objc_arraydata: 0x78
+  __AUTH_CONST.__auth_got: 0x2d8
+  __AUTH_CONST.__const: 0xdf0
+  __AUTH_CONST.__cfstring: 0x36a0
+  __AUTH_CONST.__objc_const: 0x7288
+  __AUTH_CONST.__objc_intobj: 0x150
+  __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH.__objc_data: 0x640
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x3d4
+  __DATA.__objc_ivar: 0x3f0
   __DATA.__data: 0xdf0
-  __DATA.__bss: 0x68
+  __DATA.__bss: 0x98
   __DATA.__common: 0x10
-  __DATA_DIRTY.__objc_data: 0x550
-  __DATA_DIRTY.__bss: 0x98
+  __DATA_DIRTY.__objc_data: 0x5a0
+  __DATA_DIRTY.__bss: 0xc8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreDuet.framework/Versions/A/CoreDuet
   - /System/Library/PrivateFrameworks/CoreDuetContext.framework/Versions/A/CoreDuetContext
+  - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CE88C3E5-73EF-30DA-A0A9-7333EBE72881
-  Functions: 1412
-  Symbols:   3428
+  UUID: 86BDA6A2-DA5F-3E65-8FC7-2D40ACE3FD99
+  Functions: 1504
+  Symbols:   3643
   CStrings:  0
 
Symbols:
+ +[NSString(_DASInterning) das_interningStatistics]
+ +[NSString(_DASInterning) das_purgeInterned]
+ +[_DASActivity convertUUIDToUint64:]
+ +[_DASFileProtection completeUnlessOpen].cold.1
+ +[_DASFileProtection completeUntilFirstUserAuthentication].cold.1
+ +[_DASFileProtection completeWhenUserInactive]
+ +[_DASFileProtection complete].cold.1
+ +[_DASStringInterning sharedInstance]
+ -[NSArray(_DASInterning) das_dedup]
+ -[NSDictionary(_DASInterning) das_dedup]
+ -[NSMutableArray(_DASInterning) das_dedup]
+ -[NSMutableDictionary(_DASInterning) das_dedup]
+ -[NSMutableSet(_DASInterning) das_dedup]
+ -[NSSet(_DASInterning) das_dedup]
+ -[NSString(_DASInterning) das_dedup]
+ -[_DASActivity hashString:]
+ -[_DASActivity immediateRuntimeState]
+ -[_DASActivity onBatteryRuntimeState]
+ -[_DASActivity postInstall]
+ -[_DASActivity reportingName]
+ -[_DASActivity reportingName].cold.1
+ -[_DASActivity reportingServiceName]
+ -[_DASActivity setImmediateRuntimeState:]
+ -[_DASActivity setOnBatteryRuntimeState:]
+ -[_DASActivity setPostInstall:]
+ -[_DASActivity shouldImposeDeviceInactivity]
+ -[_DASContinuedProcessingWrapper executionContext]
+ -[_DASContinuedProcessingWrapper hostAppAuditToken]
+ -[_DASContinuedProcessingWrapper iconUTI]
+ -[_DASContinuedProcessingWrapper initWithTitle:subtitle:iconUTI:linkToBundleIdentifier:resources:]
+ -[_DASContinuedProcessingWrapper initWithTitle:subtitle:iconUTI:linkToBundleIdentifier:resources:submissionStrategy:executionContext:hostAppAuditToken:]
+ -[_DASContinuedProcessingWrapper initWithTitle:subtitle:resources:submissionStrategy:executionContext:hostAppAuditToken:]
+ -[_DASContinuedProcessingWrapper rectifyExecutionContextWithClientProcessHandle:hostAppProcHandle:]
+ -[_DASContinuedProcessingWrapper setExecutionContext:]
+ -[_DASContinuedProcessingWrapper setHostAppAuditToken:]
+ -[_DASContinuedProcessingWrapper setIconUTI:]
+ -[_DASPlistParser isValidSuspensionExemptions:]
+ -[_DASPlistParser suspensionExemptionsForActivity:]
+ -[_DASPlistParser suspensionExemptionsForActivity:].cold.1
+ -[_DASPlistParser suspensionExemptionsForActivity:].cold.2
+ -[_DASPlistParser suspensionThreshold].cold.1
+ -[_DASScheduler activityForActivityName:]
+ -[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]
+ -[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]
+ -[_DASScheduler getRebootEvents:bgsqlData:]
+ -[_DASScheduler getSubmittedSystemTaskRequestsWithCompletionHandler:]
+ -[_DASScheduler getSystemConditionsTimeline:timeFilter:bgsqlData:]
+ -[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]
+ -[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]
+ -[_DASScheduler inspect:criteria:]
+ -[_DASStringInterning .cxx_destruct]
+ -[_DASStringInterning init]
+ -[_DASStringInterning internString:]
+ -[_DASStringInterning internedStrings]
+ -[_DASStringInterning interns]
+ -[_DASStringInterning lookups]
+ -[_DASStringInterning purge]
+ -[_DASStringInterning setInternedStrings:]
+ -[_DASStringInterning setInterns:]
+ -[_DASStringInterning setLookups:]
+ -[_DASStringInterning statistics]
+ GCC_except_table134
+ GCC_except_table139
+ GCC_except_table237
+ GCC_except_table242
+ GCC_except_table245
+ GCC_except_table248
+ GCC_except_table251
+ GCC_except_table259
+ GCC_except_table264
+ GCC_except_table267
+ GCC_except_table272
+ GCC_except_table275
+ GCC_except_table278
+ GCC_except_table281
+ GCC_except_table284
+ GCC_except_table287
+ GCC_except_table290
+ GCC_except_table293
+ GCC_except_table296
+ GCC_except_table299
+ GCC_except_table302
+ GCC_except_table305
+ GCC_except_table308
+ GCC_except_table311
+ GCC_except_table314
+ GCC_except_table317
+ GCC_except_table320
+ GCC_except_table323
+ GCC_except_table326
+ GCC_except_table329
+ GCC_except_table332
+ GCC_except_table335
+ GCC_except_table370
+ GCC_except_table371
+ OBJC_IVAR_$__DASActivity._immediateRuntimeState
+ OBJC_IVAR_$__DASActivity._onBatteryRuntimeState
+ OBJC_IVAR_$__DASActivity._postInstall
+ OBJC_IVAR_$__DASActivity._requiresDeviceInactivityIsSetByUser
+ OBJC_IVAR_$__DASContinuedProcessingWrapper._executionContext
+ OBJC_IVAR_$__DASContinuedProcessingWrapper._hostAppAuditToken
+ OBJC_IVAR_$__DASContinuedProcessingWrapper._iconUTI
+ OBJC_IVAR_$__DASStringInterning._internedStrings
+ OBJC_IVAR_$__DASStringInterning._interns
+ OBJC_IVAR_$__DASStringInterning._lookups
+ _NSFileProtectionNone
+ _OBJC_CLASS_$_NSMapTable
+ _OBJC_CLASS_$_NSRegularExpression
+ _OBJC_CLASS_$_RBSProcessHandle
+ _OBJC_CLASS_$__DASStringInterning
+ _OBJC_METACLASS_$__DASStringInterning
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ __128-[_DASScheduler reportThroughputMetricsForIdentifier:taskName:itemCount:totalDuration:qos:workloadCategory:expectedValue:error:]_block_invoke.460
+ __128-[_DASScheduler reportThroughputMetricsForIdentifier:taskName:itemCount:totalDuration:qos:workloadCategory:expectedValue:error:]_block_invoke.460.cold.1
+ __132-[_DASScheduler reportProgressMetricsForIdentifier:taskName:itemsCompleted:totalItemCount:qos:workloadCategory:expectedValue:error:]_block_invoke.461
+ __132-[_DASScheduler reportProgressMetricsForIdentifier:taskName:itemsCompleted:totalItemCount:qos:workloadCategory:expectedValue:error:]_block_invoke.461.cold.1
+ __25-[_DASScheduler policies]_block_invoke.394
+ __27-[_DASScheduler allBudgets]_block_invoke.389
+ __27-[_DASScheduler statistics]_block_invoke.381
+ __31-[_DASScheduler runActivities:]_block_invoke.416
+ __33-[_DASScheduler deferActivities:]_block_invoke.363
+ __33-[_DASScheduler getRuntimeLimit:]_block_invoke.465
+ __33-[_DASScheduler getRuntimeLimit:]_block_invoke.465.cold.1
+ __34-[_DASScheduler evaluatePolicies:]_block_invoke.395
+ __34-[_DASScheduler inspect:criteria:]_block_invoke.386
+ __34-[_DASScheduler inspect:criteria:]_block_invoke.cold.1
+ __35-[_DASBMHistogramBuilder histogram]_block_invoke.76
+ __35-[_DASScheduler currentPredictions]_block_invoke.374
+ __35-[_DASScheduler submitTaskRequest:]_block_invoke.421
+ __35-[_DASScheduler updateOngoingTask:]_block_invoke.435
+ __35-[_DASScheduler updateOngoingTask:]_block_invoke.435.cold.1
+ __36-[_DASScheduler submittedActivities]_block_invoke.367
+ __37-[_DASScheduler pauseWithParameters:]_block_invoke.411
+ __38-[_DASScheduler cancelAllTaskRequests]_block_invoke.427
+ __38-[_DASScheduler cancelAllTaskRequests]_block_invoke.427.cold.1
+ __40-[_DASScheduler getConditionsPenalties:]_block_invoke.472
+ __40-[_DASScheduler getConditionsPenalties:]_block_invoke.472.cold.1
+ __40-[_DASScheduler getContentionPenalties:]_block_invoke.473
+ __40-[_DASScheduler getContentionPenalties:]_block_invoke.473.cold.1
+ __41-[_DASScheduler activityForActivityName:]_block_invoke.492
+ __41-[_DASScheduler activityForActivityName:]_block_invoke.cold.1
+ __41-[_DASScheduler addPauseExceptParameter:]_block_invoke.412
+ __41-[_DASScheduler delayedRunningActivities]_block_invoke.371
+ __42-[_DASScheduler balanceForBudgetWithName:]_block_invoke.390
+ __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.482
+ __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.482.cold.1
+ __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.482.cold.2
+ __42-[_DASScheduler initWithListenerEndpoint:]_block_invoke.330
+ __42-[_DASScheduler initWithListenerEndpoint:]_block_invoke.331
+ __42-[_DASScheduler runProceedableActivities:]_block_invoke.401
+ __43-[_DASScheduler activityContainsOverrides:]_block_invoke.403
+ __43-[_DASScheduler getRebootEvents:bgsqlData:]_block_invoke.483
+ __43-[_DASScheduler getRebootEvents:bgsqlData:]_block_invoke.483.cold.1
+ __43-[_DASScheduler getRebootEvents:bgsqlData:]_block_invoke.483.cold.2
+ __43-[_DASScheduler getRebootEvents:bgsqlData:]_block_invoke.cold.1
+ __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.481
+ __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.481.cold.1
+ __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.481.cold.2
+ __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.488
+ __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.488.cold.1
+ __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.488.cold.2
+ __46-[_DASScheduler submitActivity:inGroup:error:]_block_invoke.357
+ __46-[_DASScheduler submitActivity:inGroup:error:]_block_invoke.357.cold.1
+ __46-[_DASScheduler submitRateLimitConfiguration:]_block_invoke.410
+ __46-[_DASScheduler submitRateLimitConfiguration:]_block_invoke.410.cold.1
+ __47-[_DASScheduler getLimiterResponseForActivity:]_block_invoke.464
+ __47-[_DASScheduler getLimiterResponseForActivity:]_block_invoke.464.cold.1
+ __47-[_DASScheduler queryStatusOfResultIdentifier:]_block_invoke.387
+ __47-[_DASScheduler runActivitiesWithDelayedStart:]_block_invoke.413
+ __47-[_DASScheduler updateProgress:forOngoingTask:]_block_invoke.436
+ __47-[_DASScheduler updateProgress:forOngoingTask:]_block_invoke.436.cold.1
+ __48-[_DASScheduler blockingPoliciesWithParameters:]_block_invoke.402
+ __49-[_DASScheduler cancelTaskRequestWithIdentifier:]_block_invoke.426
+ __49-[_DASScheduler cancelTaskRequestWithIdentifier:]_block_invoke.426.cold.1
+ __49-[_DASScheduler completeTaskRequest:withSuccess:]_block_invoke.434
+ __49-[_DASScheduler completeTaskRequest:withSuccess:]_block_invoke.434.cold.1
+ __49-[_DASScheduler evaluateAllActivitiesWithHandle:]_block_invoke.398
+ __49-[_DASScheduler evaluateAllActivitiesWithHandle:]_block_invoke.398.cold.1
+ __50-[_DASScheduler completeSystemTaskWithIdentifier:]_block_invoke.444
+ __50-[_DASScheduler completeSystemTaskWithIdentifier:]_block_invoke.444.cold.1
+ __50-[_DASScheduler enableTaskRegistryMode:processes:]_block_invoke.409
+ __50-[_DASScheduler resetFastPassActivities:resetAll:]_block_invoke.382
+ __51-[_DASScheduler enterTestModeWithParameters:reset:]_block_invoke.404
+ __51-[_DASScheduler enterTestModeWithParameters:reset:]_block_invoke.404.cold.1
+ __51-[_DASScheduler queryDependenciesOfTaskIdentifier:]_block_invoke.388
+ __54-[_DASScheduler reportCustomCheckpoint:forTask:error:]_block_invoke.459
+ __54-[_DASScheduler reportCustomCheckpoint:forTask:error:]_block_invoke.459.cold.1
+ __55-[_DASScheduler continuedProcessingDeviceCapabilities:]_block_invoke.437
+ __55-[_DASScheduler getDeviceConditionTimelines:bgsqlData:]_block_invoke.477
+ __55-[_DASScheduler getDeviceConditionTimelines:bgsqlData:]_block_invoke.477.cold.1
+ __55-[_DASScheduler reportSystemWorkload:ofCategory:error:]_block_invoke.458
+ __55-[_DASScheduler reportSystemWorkload:ofCategory:error:]_block_invoke.458.cold.1
+ __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.489
+ __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.489.cold.1
+ __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.489.cold.2
+ __57-[_DASScheduler currentAllocations:timeFilter:bgsqlData:]_block_invoke.378
+ __57-[_DASScheduler currentAllocations:timeFilter:bgsqlData:]_block_invoke.378.cold.1
+ __57-[_DASScheduler getElapsedRuntimes:timeFilter:bgsqlData:]_block_invoke.468
+ __57-[_DASScheduler getElapsedRuntimes:timeFilter:bgsqlData:]_block_invoke.468.cold.1
+ __57-[_DASScheduler getSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.479
+ __57-[_DASScheduler getSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.479.cold.1
+ __58-[_DASScheduler getFeatureTimelines:timeFilter:bgsqlData:]_block_invoke.474
+ __58-[_DASScheduler getFeatureTimelines:timeFilter:bgsqlData:]_block_invoke.474.cold.1
+ __59-[_DASScheduler deleteLimitForActivity:forLimiterWithName:]_block_invoke.462
+ __59-[_DASScheduler deleteLimitForActivity:forLimiterWithName:]_block_invoke.462.cold.1
+ __59-[_DASScheduler getActivityTimelines:timeFilter:bgsqlData:]_block_invoke.475
+ __59-[_DASScheduler getActivityTimelines:timeFilter:bgsqlData:]_block_invoke.475.cold.1
+ __59-[_DASScheduler getEstimatedRuntimes:timeFilter:bgsqlData:]_block_invoke.471
+ __59-[_DASScheduler getEstimatedRuntimes:timeFilter:bgsqlData:]_block_invoke.471.cold.1
+ __60-[_DASScheduler updateLimit:forActivity:forLimiterWithName:]_block_invoke.463
+ __60-[_DASScheduler updateLimit:forActivity:forLimiterWithName:]_block_invoke.463.cold.1
+ __61-[_DASScheduler getPendingTaskRequestsWithCompletionHandler:]_block_invoke.423
+ __62-[_DASScheduler getEligibilityTimelines:timeFilter:bgsqlData:]_block_invoke.476
+ __62-[_DASScheduler getEligibilityTimelines:timeFilter:bgsqlData:]_block_invoke.476.cold.1
+ __62-[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.484
+ __62-[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.484.cold.1
+ __62-[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.484.cold.2
+ __62-[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.cold.1
+ __64-[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]_block_invoke.485
+ __64-[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]_block_invoke.485.cold.1
+ __64-[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]_block_invoke.485.cold.2
+ __64-[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]_block_invoke.cold.1
+ __65-[_DASScheduler acknowledgeSystemTaskLaunchWithIdentifier:error:]_block_invoke.441
+ __65-[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.486
+ __65-[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.486.cold.1
+ __65-[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.486.cold.2
+ __65-[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]_block_invoke.cold.1
+ __65-[_DASScheduler reportFeatureCheckpoint:forFeature:atDate:error:]_block_invoke.455
+ __65-[_DASScheduler reportFeatureCheckpoint:forFeature:atDate:error:]_block_invoke.455.cold.1
+ __66-[_DASScheduler getSystemConditionsTimeline:timeFilter:bgsqlData:]_block_invoke.478
+ __66-[_DASScheduler getSystemConditionsTimeline:timeFilter:bgsqlData:]_block_invoke.478.cold.1
+ __66-[_DASScheduler getSystemConditionsTimeline:timeFilter:bgsqlData:]_block_invoke.cold.1
+ __67-[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]_block_invoke.487
+ __67-[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]_block_invoke.487.cold.1
+ __67-[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]_block_invoke.487.cold.2
+ __67-[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]_block_invoke.cold.1
+ __69-[_DASScheduler getSubmittedSystemTaskRequestsWithCompletionHandler:]_block_invoke.cold.1
+ __74-[_DASScheduler acknowledgeSystemTaskSuspensionWithIdentifier:retryAfter:]_block_invoke.442
+ __74-[_DASScheduler acknowledgeSystemTaskSuspensionWithIdentifier:retryAfter:]_block_invoke.442.cold.1
+ __75-[_DASScheduler getOvernightIntensiveSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.480
+ __75-[_DASScheduler getOvernightIntensiveSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.480.cold.1
+ __82-[_DASScheduler resetResultsForIdentifier:byTaskWithIdentifier:completionHandler:]_block_invoke.445
+ __82-[_DASScheduler resetResultsForIdentifier:byTaskWithIdentifier:completionHandler:]_block_invoke.445.cold.1
+ __OBJC_$_CATEGORY_CLASS_METHODS_NSString_$__DASInterning
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSDictionary_$__DASInterning
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSMutableArray_$__DASInterning
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSMutableDictionary_$__DASInterning
+ __OBJC_$_CATEGORY_INSTANCE_METHODS_NSString_$__DASInterning
+ __OBJC_$_CATEGORY_NSArray_$__DASInterning
+ __OBJC_$_CATEGORY_NSDictionary_$__DASInterning
+ __OBJC_$_CATEGORY_NSMutableArray_$__DASInterning
+ __OBJC_$_CATEGORY_NSMutableDictionary_$__DASInterning
+ __OBJC_$_CATEGORY_NSMutableSet_$__DASInterning
+ __OBJC_$_CATEGORY_NSSet_$__DASInterning
+ __OBJC_$_CATEGORY_NSString_$__DASInterning
+ __OBJC_$_CLASS_METHODS_NSArray(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_$_CLASS_METHODS_NSSet(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_$_CLASS_METHODS__DASStringInterning
+ __OBJC_$_INSTANCE_METHODS_NSArray(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_$_INSTANCE_METHODS_NSMutableSet(_DASInterning|_DASAdditions)
+ __OBJC_$_INSTANCE_METHODS_NSSet(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_$_INSTANCE_METHODS__DASStringInterning
+ __OBJC_$_INSTANCE_VARIABLES__DASStringInterning
+ __OBJC_$_PROP_LIST__DASStringInterning
+ __OBJC_CLASS_PROTOCOLS_$_NSArray(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_CLASS_PROTOCOLS_$_NSSet(_DASInterning|_DASEnumerable|_DASAdditions)
+ __OBJC_CLASS_RO_$__DASStringInterning
+ __OBJC_METACLASS_RO_$__DASStringInterning
+ ___29-[_DASActivity reportingName]_block_invoke
+ ___30+[_DASFileProtection complete]_block_invoke
+ ___34-[_DASScheduler inspect:criteria:]_block_invoke
+ ___37+[_DASStringInterning sharedInstance]_block_invoke
+ ___40+[_DASFileProtection completeUnlessOpen]_block_invoke
+ ___40-[NSDictionary(_DASInterning) das_dedup]_block_invoke
+ ___41-[_DASScheduler activityForActivityName:]_block_invoke
+ ___42-[NSMutableArray(_DASInterning) das_dedup]_block_invoke
+ ___43-[_DASScheduler getRebootEvents:bgsqlData:]_block_invoke
+ ___58+[_DASFileProtection completeUntilFirstUserAuthentication]_block_invoke
+ ___62-[_DASScheduler getTaskDependencyGraphs:timeFilter:bgsqlData:]_block_invoke
+ ___64-[_DASScheduler getTaskLatencyProjections:timeFilter:bgsqlData:]_block_invoke
+ ___65-[_DASScheduler getFeatureDependencyGraphs:timeFilter:bgsqlData:]_block_invoke
+ ___66-[_DASScheduler getSystemConditionsTimeline:timeFilter:bgsqlData:]_block_invoke
+ ___67-[_DASScheduler getFeatureLatencyProjections:timeFilter:bgsqlData:]_block_invoke
+ ___69-[_DASScheduler getSubmittedSystemTaskRequestsWithCompletionHandler:]_block_invoke
+ ____das_xpc_array_string_interned_block_invoke
+ ____das_xpc_dictionary_string_interned_block_invoke
+ ____das_xpc_object_string_interned_block_invoke
+ ___block_descriptor_40_e8_32r_e22_v16?0"_DASActivity"8l
+ ___block_descriptor_40_e8_32s_e15_v32?08Q16^B24l
+ ___block_descriptor_40_e8_32s_e36_B24?0Q8"NSObject<OS_xpc_object>"16l
+ __block_literal_global.16
+ __block_literal_global.18
+ __block_literal_global.20
+ __block_literal_global.418
+ __block_literal_global.431
+ __block_literal_global.438
+ __block_literal_global.71
+ __das_internStringsInMutableObject
+ __das_internStringsInObject
+ __das_xpc_object_string_interned
+ __xpc_type_array
+ __xpc_type_string
+ _das_xpc_object_string_interned.cold.1
+ _das_xpc_object_string_interned.onceToken
+ _das_xpc_object_string_interned.stringCache
+ _kDASOnBatteryRuntimeLimitationName
+ _kReportingNamePrefixes
+ _objc_msgSend$activityForActivityName:handler:
+ _objc_msgSend$allowsCompanionExpensiveNetworking
+ _objc_msgSend$beforeApplicationLaunch
+ _objc_msgSend$beforeDaysFirstActivity
+ _objc_msgSend$bundle
+ _objc_msgSend$characterAtIndex:
+ _objc_msgSend$completeUnlessOpen
+ _objc_msgSend$darkWakeEligible
+ _objc_msgSend$das_dedup
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$dictionaryRepresentation
+ _objc_msgSend$enumerateObjectsUsingBlock:
+ _objc_msgSend$getBytes:length:
+ _objc_msgSend$getFeatureDependencyGraphs:timeFilter:bgsqlData:handler:
+ _objc_msgSend$getFeatureLatencyProjections:timeFilter:bgsqlData:handler:
+ _objc_msgSend$getRebootEvents:bgsqlData:handler:
+ _objc_msgSend$getSubmittedSystemTaskRequestsWithCompletionHandler:
+ _objc_msgSend$getSystemConditionsTimeline:timeFilter:bgsqlData:handler:
+ _objc_msgSend$getTaskDependencyGraphs:timeFilter:bgsqlData:handler:
+ _objc_msgSend$getTaskLatencyProjections:timeFilter:bgsqlData:handler:
+ _objc_msgSend$getUUIDBytes:
+ _objc_msgSend$handleForAuditToken:error:
+ _objc_msgSend$hashString:
+ _objc_msgSend$immediateRuntimeState
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithTitle:subtitle:iconUTI:linkToBundleIdentifier:resources:submissionStrategy:executionContext:hostAppAuditToken:
+ _objc_msgSend$inspect:criteria:withHandler:
+ _objc_msgSend$internString:
+ _objc_msgSend$isDaemon
+ _objc_msgSend$isValidSuspensionExemptions:
+ _objc_msgSend$mapTableWithKeyOptions:valueOptions:
+ _objc_msgSend$motionState
+ _objc_msgSend$onBatteryRuntimeState
+ _objc_msgSend$postInstall
+ _objc_msgSend$purge
+ _objc_msgSend$regularExpressionWithPattern:options:error:
+ _objc_msgSend$reportingName
+ _objc_msgSend$reportingServiceName
+ _objc_msgSend$requiresBuddyComplete
+ _objc_msgSend$runOnAppForeground
+ _objc_msgSend$serviceName
+ _objc_msgSend$setImmediateRuntimeState:
+ _objc_msgSend$setOnBatteryRuntimeState:
+ _objc_msgSend$shouldImposeDeviceInactivity
+ _objc_msgSend$statistics
+ _objc_msgSend$stringByReplacingMatchesInString:options:range:withTemplate:
+ _objc_msgSend$userIdentifier
+ _objc_msgSend$userRequestedBackupTask
+ _xpc_array_append_value
+ _xpc_array_apply
+ _xpc_array_create_empty
+ _xpc_dictionary_create_empty
+ _xpc_dictionary_set_value
+ _xpc_get_type
+ _xpc_string_cache_create
+ _xpc_string_create_cached
+ complete.fileCompletionComplete
+ complete.onceToken
+ completeUnlessOpen.fileCompletionCompleteUnlessOpen
+ completeUnlessOpen.onceToken
+ completeUntilFirstUserAuthentication.fileCompletionCompleteUntilFirstUserAuthentication
+ completeUntilFirstUserAuthentication.onceToken
+ none.fileCompletionNone
+ reportingName.onceToken
- -[_DASActivity taskInstanceID]
- -[_DASContinuedProcessingWrapper iconBundleIdentifier]
- -[_DASContinuedProcessingWrapper initWithTitle:subtitle:iconBundleIdentifier:linkToBundleIdentifier:resources:]
- -[_DASContinuedProcessingWrapper initWithTitle:subtitle:iconBundleIdentifier:linkToBundleIdentifier:resources:submissionStrategy:isForegroundAppProxy:]
- -[_DASContinuedProcessingWrapper initWithTitle:subtitle:resources:submissionStrategy:]
- -[_DASContinuedProcessingWrapper setIconBundleIdentifier:]
- -[_DASContinuedProcessingWrapper setIsForegroundAppProxy:]
- -[_DASPlistParser suspensionDelayMitigationsForActivity:]
- -[_DASPlistParser suspensionDelayMitigationsForActivity:].cold.1
- -[_DASPlistParser suspensionDelayMitigationsForActivity:].cold.2
- -[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]
- -[_DASScheduler inspect:]
- GCC_except_table115
- GCC_except_table131
- GCC_except_table235
- GCC_except_table240
- GCC_except_table243
- GCC_except_table246
- GCC_except_table249
- GCC_except_table257
- GCC_except_table262
- GCC_except_table265
- GCC_except_table270
- GCC_except_table273
- GCC_except_table276
- GCC_except_table279
- GCC_except_table282
- GCC_except_table285
- GCC_except_table288
- GCC_except_table291
- GCC_except_table294
- GCC_except_table297
- GCC_except_table300
- GCC_except_table303
- GCC_except_table306
- GCC_except_table309
- GCC_except_table312
- GCC_except_table315
- GCC_except_table350
- GCC_except_table351
- OBJC_IVAR_$__DASActivity._requestsImmediateRuntime
- OBJC_IVAR_$__DASContinuedProcessingWrapper._iconBundleIdentifier
- OBJC_IVAR_$__DASContinuedProcessingWrapper._isForegroundAppProxy
- __128-[_DASScheduler reportThroughputMetricsForIdentifier:taskName:itemCount:totalDuration:qos:workloadCategory:expectedValue:error:]_block_invoke.448
- __128-[_DASScheduler reportThroughputMetricsForIdentifier:taskName:itemCount:totalDuration:qos:workloadCategory:expectedValue:error:]_block_invoke.448.cold.1
- __132-[_DASScheduler reportProgressMetricsForIdentifier:taskName:itemsCompleted:totalItemCount:qos:workloadCategory:expectedValue:error:]_block_invoke.449
- __132-[_DASScheduler reportProgressMetricsForIdentifier:taskName:itemsCompleted:totalItemCount:qos:workloadCategory:expectedValue:error:]_block_invoke.449.cold.1
- __25-[_DASScheduler inspect:]_block_invoke.374
- __25-[_DASScheduler inspect:]_block_invoke.cold.1
- __25-[_DASScheduler policies]_block_invoke.382
- __27-[_DASScheduler allBudgets]_block_invoke.377
- __27-[_DASScheduler statistics]_block_invoke.369
- __31-[_DASScheduler runActivities:]_block_invoke.404
- __33-[_DASScheduler deferActivities:]_block_invoke.351
- __33-[_DASScheduler getRuntimeLimit:]_block_invoke.453
- __33-[_DASScheduler getRuntimeLimit:]_block_invoke.453.cold.1
- __34-[_DASScheduler evaluatePolicies:]_block_invoke.383
- __35-[_DASBMHistogramBuilder histogram]_block_invoke.77
- __35-[_DASScheduler currentPredictions]_block_invoke.362
- __35-[_DASScheduler submitTaskRequest:]_block_invoke.409
- __35-[_DASScheduler updateOngoingTask:]_block_invoke.423
- __35-[_DASScheduler updateOngoingTask:]_block_invoke.423.cold.1
- __36-[_DASScheduler submittedActivities]_block_invoke.355
- __37-[_DASScheduler pauseWithParameters:]_block_invoke.399
- __38-[_DASScheduler cancelAllTaskRequests]_block_invoke.415
- __38-[_DASScheduler cancelAllTaskRequests]_block_invoke.415.cold.1
- __40-[_DASScheduler getConditionsPenalties:]_block_invoke.460
- __40-[_DASScheduler getConditionsPenalties:]_block_invoke.460.cold.1
- __40-[_DASScheduler getContentionPenalties:]_block_invoke.461
- __40-[_DASScheduler getContentionPenalties:]_block_invoke.461.cold.1
- __41-[_DASScheduler addPauseExceptParameter:]_block_invoke.400
- __41-[_DASScheduler delayedRunningActivities]_block_invoke.359
- __42-[_DASScheduler balanceForBudgetWithName:]_block_invoke.378
- __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.469
- __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.469.cold.1
- __42-[_DASScheduler getBuddyEvents:bgsqlData:]_block_invoke.469.cold.2
- __42-[_DASScheduler initWithListenerEndpoint:]_block_invoke.318
- __42-[_DASScheduler initWithListenerEndpoint:]_block_invoke.319
- __42-[_DASScheduler runProceedableActivities:]_block_invoke.389
- __43-[_DASScheduler activityContainsOverrides:]_block_invoke.391
- __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.468
- __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.468.cold.1
- __46-[_DASScheduler getInstallTimeline:bgsqlData:]_block_invoke.468.cold.2
- __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.471
- __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.471.cold.1
- __46-[_DASScheduler getSortedCandidateActivities:]_block_invoke.471.cold.2
- __46-[_DASScheduler submitActivity:inGroup:error:]_block_invoke.345
- __46-[_DASScheduler submitActivity:inGroup:error:]_block_invoke.345.cold.1
- __46-[_DASScheduler submitRateLimitConfiguration:]_block_invoke.398
- __46-[_DASScheduler submitRateLimitConfiguration:]_block_invoke.398.cold.1
- __47-[_DASScheduler getLimiterResponseForActivity:]_block_invoke.452
- __47-[_DASScheduler getLimiterResponseForActivity:]_block_invoke.452.cold.1
- __47-[_DASScheduler queryStatusOfResultIdentifier:]_block_invoke.375
- __47-[_DASScheduler runActivitiesWithDelayedStart:]_block_invoke.401
- __47-[_DASScheduler updateProgress:forOngoingTask:]_block_invoke.424
- __47-[_DASScheduler updateProgress:forOngoingTask:]_block_invoke.424.cold.1
- __48-[_DASScheduler blockingPoliciesWithParameters:]_block_invoke.390
- __49-[_DASScheduler cancelTaskRequestWithIdentifier:]_block_invoke.414
- __49-[_DASScheduler cancelTaskRequestWithIdentifier:]_block_invoke.414.cold.1
- __49-[_DASScheduler completeTaskRequest:withSuccess:]_block_invoke.422
- __49-[_DASScheduler completeTaskRequest:withSuccess:]_block_invoke.422.cold.1
- __49-[_DASScheduler evaluateAllActivitiesWithHandle:]_block_invoke.386
- __49-[_DASScheduler evaluateAllActivitiesWithHandle:]_block_invoke.386.cold.1
- __50-[_DASScheduler completeSystemTaskWithIdentifier:]_block_invoke.432
- __50-[_DASScheduler completeSystemTaskWithIdentifier:]_block_invoke.432.cold.1
- __50-[_DASScheduler enableTaskRegistryMode:processes:]_block_invoke.397
- __50-[_DASScheduler resetFastPassActivities:resetAll:]_block_invoke.370
- __51-[_DASScheduler enterTestModeWithParameters:reset:]_block_invoke.392
- __51-[_DASScheduler enterTestModeWithParameters:reset:]_block_invoke.392.cold.1
- __51-[_DASScheduler queryDependenciesOfTaskIdentifier:]_block_invoke.376
- __54-[_DASScheduler reportCustomCheckpoint:forTask:error:]_block_invoke.447
- __54-[_DASScheduler reportCustomCheckpoint:forTask:error:]_block_invoke.447.cold.1
- __55-[_DASScheduler continuedProcessingDeviceCapabilities:]_block_invoke.425
- __55-[_DASScheduler getDeviceConditionTimelines:bgsqlData:]_block_invoke.465
- __55-[_DASScheduler getDeviceConditionTimelines:bgsqlData:]_block_invoke.465.cold.1
- __55-[_DASScheduler reportSystemWorkload:ofCategory:error:]_block_invoke.446
- __55-[_DASScheduler reportSystemWorkload:ofCategory:error:]_block_invoke.446.cold.1
- __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.472
- __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.472.cold.1
- __56-[_DASScheduler triggerScoreEvaluationAndRunActivities:]_block_invoke.472.cold.2
- __57-[_DASScheduler currentAllocations:timeFilter:bgsqlData:]_block_invoke.366
- __57-[_DASScheduler currentAllocations:timeFilter:bgsqlData:]_block_invoke.366.cold.1
- __57-[_DASScheduler getElapsedRuntimes:timeFilter:bgsqlData:]_block_invoke.456
- __57-[_DASScheduler getElapsedRuntimes:timeFilter:bgsqlData:]_block_invoke.456.cold.1
- __57-[_DASScheduler getSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.466
- __57-[_DASScheduler getSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.466.cold.1
- __58-[_DASScheduler getFeatureTimelines:timeFilter:bgsqlData:]_block_invoke.462
- __58-[_DASScheduler getFeatureTimelines:timeFilter:bgsqlData:]_block_invoke.462.cold.1
- __59-[_DASScheduler deleteLimitForActivity:forLimiterWithName:]_block_invoke.450
- __59-[_DASScheduler deleteLimitForActivity:forLimiterWithName:]_block_invoke.450.cold.1
- __59-[_DASScheduler getActivityTimelines:timeFilter:bgsqlData:]_block_invoke.463
- __59-[_DASScheduler getActivityTimelines:timeFilter:bgsqlData:]_block_invoke.463.cold.1
- __59-[_DASScheduler getEstimatedRuntimes:timeFilter:bgsqlData:]_block_invoke.459
- __59-[_DASScheduler getEstimatedRuntimes:timeFilter:bgsqlData:]_block_invoke.459.cold.1
- __60-[_DASScheduler updateLimit:forActivity:forLimiterWithName:]_block_invoke.451
- __60-[_DASScheduler updateLimit:forActivity:forLimiterWithName:]_block_invoke.451.cold.1
- __61-[_DASScheduler getPendingTaskRequestsWithCompletionHandler:]_block_invoke.411
- __62-[_DASScheduler getEligibilityTimelines:timeFilter:bgsqlData:]_block_invoke.464
- __62-[_DASScheduler getEligibilityTimelines:timeFilter:bgsqlData:]_block_invoke.464.cold.1
- __65-[_DASScheduler acknowledgeSystemTaskLaunchWithIdentifier:error:]_block_invoke.429
- __65-[_DASScheduler reportFeatureCheckpoint:forFeature:atDate:error:]_block_invoke.443
- __65-[_DASScheduler reportFeatureCheckpoint:forFeature:atDate:error:]_block_invoke.443.cold.1
- __66-[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]_block_invoke.470
- __66-[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]_block_invoke.470.cold.1
- __66-[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]_block_invoke.470.cold.2
- __66-[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]_block_invoke.cold.1
- __74-[_DASScheduler acknowledgeSystemTaskSuspensionWithIdentifier:retryAfter:]_block_invoke.430
- __74-[_DASScheduler acknowledgeSystemTaskSuspensionWithIdentifier:retryAfter:]_block_invoke.430.cold.1
- __75-[_DASScheduler getOvernightIntensiveSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.467
- __75-[_DASScheduler getOvernightIntensiveSchedulerEfficiencyMetrics:bgsqlData:]_block_invoke.467.cold.1
- __82-[_DASScheduler resetResultsForIdentifier:byTaskWithIdentifier:completionHandler:]_block_invoke.433
- __82-[_DASScheduler resetResultsForIdentifier:byTaskWithIdentifier:completionHandler:]_block_invoke.433.cold.1
- __OBJC_$_CATEGORY_INSTANCE_METHODS_NSMutableSet_$__DASAdditions
- __OBJC_$_CATEGORY_NSArray_$__DASEnumerable
- __OBJC_$_CATEGORY_NSMutableSet_$__DASAdditions
- __OBJC_$_CATEGORY_NSSet_$__DASEnumerable
- __OBJC_$_CLASS_METHODS_NSArray(_DASEnumerable|_DASAdditions)
- __OBJC_$_CLASS_METHODS_NSSet(_DASEnumerable|_DASAdditions)
- __OBJC_$_INSTANCE_METHODS_NSArray(_DASEnumerable|_DASAdditions)
- __OBJC_$_INSTANCE_METHODS_NSSet(_DASEnumerable|_DASAdditions)
- __OBJC_$_PROP_LIST_NSArray_$__DASEnumerable
- __OBJC_$_PROP_LIST_NSSet_$__DASEnumerable
- __OBJC_CATEGORY_PROTOCOLS_$_NSArray_$__DASEnumerable
- __OBJC_CATEGORY_PROTOCOLS_$_NSSet_$__DASEnumerable
- ___25-[_DASScheduler inspect:]_block_invoke
- ___66-[_DASScheduler getEstimatedMADCompletionTimes:endDate:bgsqlData:]_block_invoke
- __block_literal_global.406
- __block_literal_global.422
- __block_literal_global.72
- _objc_msgSend$dk_dedup
- _objc_msgSend$getEstimatedMADCompletionTimes:endDate:bgsqlData:handler:
- _objc_msgSend$initWithTitle:subtitle:iconBundleIdentifier:linkToBundleIdentifier:resources:submissionStrategy:isForegroundAppProxy:
- _objc_msgSend$inspect:withHandler:
- _objc_msgSend$setRequestsImmediateRuntime:
- _objc_msgSend$string
- _objc_retainAutoreleaseReturnValue
- none.fileProtectionNone

```
