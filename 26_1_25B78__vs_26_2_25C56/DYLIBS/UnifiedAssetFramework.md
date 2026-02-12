## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework`

```diff

-3505.15.1.0.0
-  __TEXT.__text: 0x858e0
+3510.1.1.0.0
+  __TEXT.__text: 0x85980
   __TEXT.__auth_stubs: 0xf60
   __TEXT.__objc_methlist: 0x3618
   __TEXT.__const: 0x1c8

   __TEXT.__swift5_typeref: 0x67
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_fieldmd: 0x1c
-  __TEXT.__oslogstring: 0xe5bd
+  __TEXT.__oslogstring: 0xe622
   __TEXT.__swift5_types: 0x4
   __TEXT.__gcc_except_tab: 0x15ec
   __TEXT.__unwind_info: 0x1448

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 447A6F8F-1AF5-3B33-AA90-8314954823D8
+  UUID: A1F99F5D-F3E4-3E60-87D7-089707B4507B
   Functions: 1590
   Symbols:   4103
   CStrings:  0
Symbols:
+ __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.340
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.370
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.371
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.485
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.486
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.496
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.497
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.353
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.357
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.360
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.361
+ __27-[UAFXPCService runUpdates]_block_invoke.386
+ __27-[UAFXPCService runUpdates]_block_invoke.388
+ __27-[UAFXPCService runUpdates]_block_invoke.390
+ __29+[UAFUserManager removeUser:]_block_invoke.302
+ __31-[UAFXPCConnection _connection]_block_invoke.301
+ __36+[UAFUserManager performUserCleanup]_block_invoke.314
+ __36+[UAFUserManager performUserCleanup]_block_invoke.320
+ __36+[UAFUserManager performUserCleanup]_block_invoke.321
+ __36+[UAFUserManager performUserCleanup]_block_invoke.324
+ __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.333
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.434
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.436
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.342
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.343
+ __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.318
+ __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.418
+ __42-[UAFXPCConnection diagnosticInformation:]_block_invoke.305
+ __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.376
+ __45-[UAFAssetUtilities _assistantLanguageUpdate]_block_invoke.356
+ __45-[UAFAutoAssetSet mapAsset:queue:completion:]_block_invoke.351
+ __46-[UAFAssetUtilities _handleNetworkPathUpdate:]_block_invoke.344
+ __47-[UAFAssetUtilities startObserversWithOptions:]_block_invoke.301
+ __48-[UAFAssetUtilities _assistantPreferencesUpdate]_block_invoke.361
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.422
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.424
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.426
+ __49-[UAFXPCConnection markAssetsExpired:completion:]_block_invoke.312
+ __50-[UAFAutoAssetSet invalidateWithQueue:completion:]_block_invoke.330
+ __51-[UAFXPCConnection operationWithConfig:completion:]_block_invoke.304
+ __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.411
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.345
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.350
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.351
+ __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.351
+ __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.434
+ __56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke.309
+ __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.298
+ __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.448
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.319
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.320
+ __62-[UAFAssetUtilities _updateDelegateForUODAvailable:uodStatus:]_block_invoke.327
+ __63-[UAFAssetUtilitiesService _triggerCompletionTimerForLanguage:]_block_invoke.326
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.319
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.321
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.322
+ __66-[UAFAssetUtilitiesService _handleDictationCompletionForLanguage:]_block_invoke.349
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.457
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.459
+ __70-[UAFXPCConnection setSystemConfigurationForKey:withValue:completion:]_block_invoke.315
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke.313
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke_2.314
+ __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.453
+ __75-[UAFXPCConnection diskSpaceNeededInBytesForLanguage:forClient:completion:]_block_invoke.337
+ __76+[UAFAssetSetSubscriptionManager migrateMBSetupUserSubscriptions:user:node:]_block_invoke.310
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.330
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.333
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.344
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.348
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.309
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.317
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.321
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.442
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.447
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.448
+ __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.479
+ __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.451
+ __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.463
+ __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.503
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.328
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.335
+ ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.329
+ ___RegisterXPCActivity_block_invoke.310
+ __block_literal_global.298
+ __block_literal_global.313
+ __block_literal_global.321
+ __block_literal_global.329
+ __block_literal_global.332
+ __block_literal_global.334
+ __block_literal_global.336
+ __block_literal_global.339
+ __block_literal_global.342
+ __block_literal_global.346
+ __block_literal_global.349
+ __block_literal_global.377
+ __block_literal_global.379
+ __block_literal_global.382
+ __block_literal_global.410
+ __block_literal_global.414
+ __block_literal_global.431
+ __block_literal_global.433
+ __block_literal_global.444
+ __block_literal_global.447
+ __block_literal_global.464
- __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.361
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.362
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.476
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.477
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.487
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.488
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.344
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.348
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.351
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.352
- __27-[UAFXPCService runUpdates]_block_invoke.377
- __27-[UAFXPCService runUpdates]_block_invoke.379
- __27-[UAFXPCService runUpdates]_block_invoke.381
- __29+[UAFUserManager removeUser:]_block_invoke.293
- __31-[UAFXPCConnection _connection]_block_invoke.292
- __36+[UAFUserManager performUserCleanup]_block_invoke.303
- __36+[UAFUserManager performUserCleanup]_block_invoke.305
- __36+[UAFUserManager performUserCleanup]_block_invoke.311
- __36+[UAFUserManager performUserCleanup]_block_invoke.315
- __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.324
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.425
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.427
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.333
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.334
- __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.309
- __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.409
- __42-[UAFXPCConnection diagnosticInformation:]_block_invoke.296
- __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.367
- __45-[UAFAssetUtilities _assistantLanguageUpdate]_block_invoke.347
- __45-[UAFAutoAssetSet mapAsset:queue:completion:]_block_invoke.342
- __46-[UAFAssetUtilities _handleNetworkPathUpdate:]_block_invoke.335
- __47-[UAFAssetUtilities startObserversWithOptions:]_block_invoke.292
- __48-[UAFAssetUtilities _assistantPreferencesUpdate]_block_invoke.352
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.413
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.415
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.417
- __49-[UAFXPCConnection markAssetsExpired:completion:]_block_invoke.303
- __50-[UAFAutoAssetSet invalidateWithQueue:completion:]_block_invoke.321
- __51-[UAFXPCConnection operationWithConfig:completion:]_block_invoke.295
- __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.402
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.336
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.341
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.342
- __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.342
- __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.425
- __56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke.300
- __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.289
- __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.439
- __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.310
- __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.311
- __62-[UAFAssetUtilities _updateDelegateForUODAvailable:uodStatus:]_block_invoke.318
- __63-[UAFAssetUtilitiesService _triggerCompletionTimerForLanguage:]_block_invoke.317
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.310
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.312
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.313
- __66-[UAFAssetUtilitiesService _handleDictationCompletionForLanguage:]_block_invoke.340
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.448
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.450
- __70-[UAFXPCConnection setSystemConfigurationForKey:withValue:completion:]_block_invoke.306
- __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke.304
- __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke_2.305
- __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.444
- __75-[UAFXPCConnection diskSpaceNeededInBytesForLanguage:forClient:completion:]_block_invoke.328
- __76+[UAFAssetSetSubscriptionManager migrateMBSetupUserSubscriptions:user:node:]_block_invoke.301
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.321
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.324
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.335
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.339
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.300
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.308
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.312
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.433
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.438
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.439
- __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.470
- __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.442
- __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.454
- __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.494
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.319
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.322
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.326
- ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.320
- ___RegisterXPCActivity_block_invoke.301
- __block_literal_global.289
- __block_literal_global.304
- __block_literal_global.310
- __block_literal_global.312
- __block_literal_global.316
- __block_literal_global.318
- __block_literal_global.320
- __block_literal_global.323
- __block_literal_global.330
- __block_literal_global.333
- __block_literal_global.340
- __block_literal_global.368
- __block_literal_global.370
- __block_literal_global.373
- __block_literal_global.401
- __block_literal_global.405
- __block_literal_global.422
- __block_literal_global.424
- __block_literal_global.435
- __block_literal_global.438
- __block_literal_global.455

```
