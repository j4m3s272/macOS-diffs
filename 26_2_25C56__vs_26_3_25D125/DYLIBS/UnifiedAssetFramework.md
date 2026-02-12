## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework`

```diff

-3510.1.1.0.0
-  __TEXT.__text: 0x85980
-  __TEXT.__auth_stubs: 0xf60
-  __TEXT.__objc_methlist: 0x3618
+3515.7.1.0.0
+  __TEXT.__text: 0x88bc8
+  __TEXT.__auth_stubs: 0xfb0
+  __TEXT.__objc_methlist: 0x3768
   __TEXT.__const: 0x1c8
   __TEXT.__dlopen_cstrs: 0x296
-  __TEXT.__cstring: 0xb5c1
+  __TEXT.__cstring: 0xb891
   __TEXT.__constg_swiftt: 0x48
   __TEXT.__swift5_typeref: 0x67
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_fieldmd: 0x1c
-  __TEXT.__oslogstring: 0xe622
+  __TEXT.__oslogstring: 0xefc4
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0x15ec
-  __TEXT.__unwind_info: 0x1448
-  __TEXT.__objc_classname: 0x472
-  __TEXT.__objc_methname: 0xa039
-  __TEXT.__objc_methtype: 0x10a5
-  __TEXT.__objc_stubs: 0x8100
+  __TEXT.__gcc_except_tab: 0x1634
+  __TEXT.__unwind_info: 0x1490
+  __TEXT.__objc_classname: 0x4a2
+  __TEXT.__objc_methname: 0xa474
+  __TEXT.__objc_methtype: 0x10c3
+  __TEXT.__objc_stubs: 0x8400
   __DATA_CONST.__got: 0x5c0
-  __DATA_CONST.__const: 0x998
-  __DATA_CONST.__objc_classlist: 0x198
+  __DATA_CONST.__const: 0x9c8
+  __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2690
+  __DATA_CONST.__objc_selrefs: 0x2760
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0xe0
-  __DATA_CONST.__objc_arraydata: 0xd0
-  __AUTH_CONST.__auth_got: 0x7c0
+  __DATA_CONST.__objc_superrefs: 0xe8
+  __DATA_CONST.__objc_arraydata: 0x130
+  __AUTH_CONST.__auth_got: 0x7e8
   __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x1d18
-  __AUTH_CONST.__cfstring: 0x4960
-  __AUTH_CONST.__objc_const: 0x4400
-  __AUTH_CONST.__objc_intobj: 0x120
-  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__const: 0x1d38
+  __AUTH_CONST.__cfstring: 0x4a80
+  __AUTH_CONST.__objc_const: 0x4658
+  __AUTH_CONST.__objc_intobj: 0x228
+  __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x340
+  __AUTH.__objc_data: 0x3e0
   __AUTH.__data: 0xc8
-  __DATA.__objc_ivar: 0x324
+  __DATA.__objc_ivar: 0x33c
   __DATA.__data: 0x288
   __DATA.__bss: 0x80
   __DATA.__common: 0x10

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: A1F99F5D-F3E4-3E60-87D7-089707B4507B
-  Functions: 1590
-  Symbols:   4103
+  UUID: D0C7DD00-66A1-354F-87E1-E6AD22C645E9
+  Functions: 1618
+  Symbols:   4187
   CStrings:  0
 
Symbols:
+ +[UAFAssetSetStatus coalesceDownloadStatus:withDownloadStatus:]
+ +[UAFAssetSetStatus precedenceOfStatus:]
+ +[UAFAutoAssetManager getAssetSelectorsFromSpecifiers:status:]
+ +[UAFAutoAssetManager getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:telemetryInfo:]
+ +[UAFAutoAssetManager stageAssetsWithNewSubscriptions:oldSubscriptions:autoAssetSets:]
+ +[UAFBiomeInstrumenter _createBiomeAssetSet:withAssets:]
+ +[UAFBiomeInstrumenter logAlterSetFromPSUSAtomicInstance:addedAssets:removedAssets:]
+ +[UAFCommonUtilities bestSupportedSiriLanguage]
+ +[UAFInstrumentationProvider _deepestUnderlyingError:]
+ +[UAFInstrumentationProvider logAlterSetFromPSUSAtomicInstance:alterSetData:]
+ +[UAFPrestageConfiguration computePredicateKeys]
+ +[UAFPrestageConfiguration predicateMatch:predicateKeys:]
+ -[UAFConfigurationManager getPrestageSubscriptions]
+ -[UAFInstrumentationAlterSetData .cxx_destruct]
+ -[UAFInstrumentationAlterSetData addedSpecifiers]
+ -[UAFInstrumentationAlterSetData removedSelectors]
+ -[UAFInstrumentationAlterSetData setAddedSpecifiers:]
+ -[UAFInstrumentationAlterSetData setRemovedSelectors:]
+ -[UAFOSEligibility .cxx_destruct]
+ -[UAFOSEligibility _eligibilityCountryPolicyStringIsChina:]
+ -[UAFOSEligibility _updateCountryPolicy:]
+ -[UAFOSEligibility _updateDeviceLanguage:]
+ -[UAFOSEligibility _updateEligibilityData]
+ -[UAFOSEligibility _updateSiriLanguage:]
+ -[UAFOSEligibility gmsLanguage]
+ -[UAFOSEligibility init]
+ -[UAFOSEligibility siriLanguage]
+ -[UAFPrestageConfiguration identifier]
+ -[UAFPrestageConfiguration osVersionConfigMatch:]
+ -[UAFPrestageConfiguration setIdentifier:]
+ -[UAFPrestageConfiguration setSubscriptions:]
+ -[UAFPrestageConfiguration subscriptions:]
+ -[UAFPrestageConfiguration subscriptions]
+ -[UAFXPCService _updateShadowSiriLocale:]
+ -[UAFXPCService _updateShadowSiriLocaleIfNeeded]
+ OBJC_IVAR_$_UAFInstrumentationAlterSetData._addedSpecifiers
+ OBJC_IVAR_$_UAFInstrumentationAlterSetData._removedSelectors
+ OBJC_IVAR_$_UAFOSEligibility._gmsLanguage
+ OBJC_IVAR_$_UAFOSEligibility._siriLanguage
+ OBJC_IVAR_$_UAFPrestageConfiguration._currentOSVersion
+ OBJC_IVAR_$_UAFPrestageConfiguration._identifier
+ OBJC_IVAR_$_UAFPrestageConfiguration._predicateKeys
+ OBJC_IVAR_$_UAFPrestageConfiguration._subscriptions
+ _OBJC_CLASS_$_UAFInstrumentationAlterSetData
+ _OBJC_CLASS_$_UAFOSEligibility
+ _OBJC_METACLASS_$_UAFInstrumentationAlterSetData
+ _OBJC_METACLASS_$_UAFOSEligibility
+ __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.361
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.362
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.477
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.478
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.488
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.489
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.344
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.348
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.351
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.352
+ __27-[UAFXPCService runUpdates]_block_invoke.377
+ __27-[UAFXPCService runUpdates]_block_invoke.379
+ __27-[UAFXPCService runUpdates]_block_invoke.381
+ __29+[UAFUserManager removeUser:]_block_invoke.293
+ __31-[UAFXPCConnection _connection]_block_invoke.292
+ __36+[UAFUserManager performUserCleanup]_block_invoke.303
+ __36+[UAFUserManager performUserCleanup]_block_invoke.305
+ __36+[UAFUserManager performUserCleanup]_block_invoke.311
+ __36+[UAFUserManager performUserCleanup]_block_invoke.315
+ __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.324
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.426
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.428
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.333
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.334
+ __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.309
+ __41-[UAFXPCService _updateShadowSiriLocale:]_block_invoke.442
+ __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.410
+ __42-[UAFXPCConnection diagnosticInformation:]_block_invoke.296
+ __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.367
+ __45-[UAFAssetUtilities _assistantLanguageUpdate]_block_invoke.347
+ __45-[UAFAutoAssetSet mapAsset:queue:completion:]_block_invoke.342
+ __46-[UAFAssetUtilities _handleNetworkPathUpdate:]_block_invoke.335
+ __47-[UAFAssetUtilities startObserversWithOptions:]_block_invoke.292
+ __48-[UAFAssetUtilities _assistantPreferencesUpdate]_block_invoke.352
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.413
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.415
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.417
+ __49-[UAFXPCConnection markAssetsExpired:completion:]_block_invoke.303
+ __50-[UAFAutoAssetSet invalidateWithQueue:completion:]_block_invoke.321
+ __51-[UAFXPCConnection operationWithConfig:completion:]_block_invoke.295
+ __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.404
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.336
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.341
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.342
+ __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.342
+ __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.425
+ __56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke.300
+ __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.289
+ __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.440
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.310
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.311
+ __62-[UAFAssetUtilities _updateDelegateForUODAvailable:uodStatus:]_block_invoke.318
+ __63-[UAFAssetUtilitiesService _triggerCompletionTimerForLanguage:]_block_invoke.317
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.310
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.312
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.313
+ __66-[UAFAssetUtilitiesService _handleDictationCompletionForLanguage:]_block_invoke.340
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.448
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.450
+ __70-[UAFXPCConnection setSystemConfigurationForKey:withValue:completion:]_block_invoke.306
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke.304
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke_2.305
+ __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.444
+ __75-[UAFXPCConnection diskSpaceNeededInBytesForLanguage:forClient:completion:]_block_invoke.328
+ __76+[UAFAssetSetSubscriptionManager migrateMBSetupUserSubscriptions:user:node:]_block_invoke.301
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.321
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.324
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.335
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.339
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.300
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.308
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.312
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.433
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.438
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.439
+ __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.470
+ __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.442
+ __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.455
+ __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.495
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.319
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.322
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.326
+ __OBJC_$_CLASS_METHODS_UAFAssetSetStatus
+ __OBJC_$_CLASS_PROP_LIST_UAFAssetSetStatus
+ __OBJC_$_INSTANCE_METHODS_UAFInstrumentationAlterSetData
+ __OBJC_$_INSTANCE_METHODS_UAFOSEligibility
+ __OBJC_$_INSTANCE_VARIABLES_UAFInstrumentationAlterSetData
+ __OBJC_$_INSTANCE_VARIABLES_UAFOSEligibility
+ __OBJC_$_PROP_LIST_UAFInstrumentationAlterSetData
+ __OBJC_$_PROP_LIST_UAFOSEligibility
+ __OBJC_CLASS_RO_$_UAFInstrumentationAlterSetData
+ __OBJC_CLASS_RO_$_UAFOSEligibility
+ __OBJC_METACLASS_RO_$_UAFInstrumentationAlterSetData
+ __OBJC_METACLASS_RO_$_UAFOSEligibility
+ ___111+[UAFAutoAssetManager getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:telemetryInfo:]_block_invoke
+ ___41-[UAFXPCService _updateShadowSiriLocale:]_block_invoke
+ ___51-[UAFConfigurationManager getPrestageSubscriptions]_block_invoke
+ ___85+[UAFAutoAssetManager configureAssetSet:specifiers:changed:downloaded:currentPolicy:]_block_invoke
+ ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.320
+ ___RegisterXPCActivity_block_invoke.301
+ __block_literal_global.289
+ __block_literal_global.304
+ __block_literal_global.310
+ __block_literal_global.315
+ __block_literal_global.316
+ __block_literal_global.318
+ __block_literal_global.320
+ __block_literal_global.323
+ __block_literal_global.326
+ __block_literal_global.331
+ __block_literal_global.333
+ __block_literal_global.340
+ __block_literal_global.368
+ __block_literal_global.370
+ __block_literal_global.373
+ __block_literal_global.401
+ __block_literal_global.405
+ __block_literal_global.422
+ __block_literal_global.425
+ __block_literal_global.436
+ __block_literal_global.439
+ __block_literal_global.455
+ _kUAFConfShadowSiriLocale
+ _kUAFIdentifier
+ _kUAFName
+ _kUAFPrestageFileVersion_1_1_0
+ _kUAFUsageAliases
+ _objc_msgSend$_createBiomeAssetSet:withAssets:
+ _objc_msgSend$_deepestUnderlyingError:
+ _objc_msgSend$_updateCountryPolicy:
+ _objc_msgSend$_updateDeviceLanguage:
+ _objc_msgSend$_updateEligibilityData
+ _objc_msgSend$_updateShadowSiriLocale:
+ _objc_msgSend$_updateShadowSiriLocaleIfNeeded
+ _objc_msgSend$_updateSiriLanguage:
+ _objc_msgSend$addedSpecifiers
+ _objc_msgSend$bestSupportedLanguageCodeForLanguageCode:
+ _objc_msgSend$bestSupportedSiriLanguage
+ _objc_msgSend$coalesceDownloadStatus:withDownloadStatus:
+ _objc_msgSend$computePredicateKeys
+ _objc_msgSend$getAssetSelectorsFromSpecifiers:status:
+ _objc_msgSend$getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:telemetryInfo:
+ _objc_msgSend$getPrestageSubscriptions
+ _objc_msgSend$gmsLanguage
+ _objc_msgSend$indexOfObject:
+ _objc_msgSend$initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:sourceOSBuild:promotedOSBuild:
+ _objc_msgSend$initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:fromFactory:
+ _objc_msgSend$initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:alteredAssetSets:eliminatedAssetSets:
+ _objc_msgSend$logAlterSetFromPSUSAtomicInstance:addedAssets:removedAssets:
+ _objc_msgSend$logAlterSetFromPSUSAtomicInstance:alterSetData:
+ _objc_msgSend$osVersionConfigMatch:
+ _objc_msgSend$precedenceOfStatus:
+ _objc_msgSend$predicateMatch:predicateKeys:
+ _objc_msgSend$removedSelectors
+ _objc_msgSend$setAddedSpecifiers:
+ _objc_msgSend$setRemovedSelectors:
+ _objc_msgSend$siriLanguage
+ _objc_msgSend$stageAssetsWithNewSubscriptions:oldSubscriptions:autoAssetSets:
+ _objc_msgSend$subscriptions
+ _objc_msgSend$subscriptions:
+ _os_eligibility_get_domain_answer
+ _xpc_array_get_count
+ _xpc_array_get_string
+ _xpc_dictionary_get_array
+ _xpc_dictionary_get_string
- +[UAFAutoAssetManager getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:]
- +[UAFAutoAssetManager stageAssetsWithNewSubscriptions:oldSubscriptions:knownAutoAssetSets:usedAutoAssetSets:autoAssetSets:]
- +[UAFPrestageConfiguration predicateMatch:]
- -[UAFConfigurationManager getPrestage:]
- -[UAFPrestageConfiguration mergeAssetSetUsages:]
- -[UAFPrestageConfiguration name]
- -[UAFPrestageConfiguration setName:]
- -[UAFPrestageConfiguration setUsages:]
- -[UAFPrestageConfiguration usages:]
- -[UAFPrestageConfiguration usages]
- GCC_except_table96
- OBJC_IVAR_$_UAFPrestageConfiguration._name
- OBJC_IVAR_$_UAFPrestageConfiguration._usages
- _NSFileType
- _NSFileTypeRegular
- __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.340
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.370
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.371
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.485
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.486
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.496
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.497
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.353
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.357
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.360
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.361
- __27-[UAFXPCService runUpdates]_block_invoke.386
- __27-[UAFXPCService runUpdates]_block_invoke.388
- __27-[UAFXPCService runUpdates]_block_invoke.390
- __29+[UAFUserManager removeUser:]_block_invoke.302
- __31-[UAFXPCConnection _connection]_block_invoke.301
- __36+[UAFUserManager performUserCleanup]_block_invoke.314
- __36+[UAFUserManager performUserCleanup]_block_invoke.320
- __36+[UAFUserManager performUserCleanup]_block_invoke.321
- __36+[UAFUserManager performUserCleanup]_block_invoke.324
- __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.333
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.434
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.436
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.342
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.343
- __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.318
- __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.418
- __42-[UAFXPCConnection diagnosticInformation:]_block_invoke.305
- __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.376
- __45-[UAFAssetUtilities _assistantLanguageUpdate]_block_invoke.356
- __45-[UAFAutoAssetSet mapAsset:queue:completion:]_block_invoke.351
- __46-[UAFAssetUtilities _handleNetworkPathUpdate:]_block_invoke.344
- __47-[UAFAssetUtilities startObserversWithOptions:]_block_invoke.301
- __48-[UAFAssetUtilities _assistantPreferencesUpdate]_block_invoke.361
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.422
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.424
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.426
- __49-[UAFXPCConnection markAssetsExpired:completion:]_block_invoke.312
- __50-[UAFAutoAssetSet invalidateWithQueue:completion:]_block_invoke.330
- __51-[UAFXPCConnection operationWithConfig:completion:]_block_invoke.304
- __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.411
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.345
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.350
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.351
- __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.351
- __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.434
- __56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke.309
- __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.298
- __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.448
- __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.319
- __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.320
- __62-[UAFAssetUtilities _updateDelegateForUODAvailable:uodStatus:]_block_invoke.327
- __63-[UAFAssetUtilitiesService _triggerCompletionTimerForLanguage:]_block_invoke.326
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.319
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.321
- __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.322
- __66-[UAFAssetUtilitiesService _handleDictationCompletionForLanguage:]_block_invoke.349
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.457
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.459
- __70-[UAFXPCConnection setSystemConfigurationForKey:withValue:completion:]_block_invoke.315
- __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke.313
- __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke_2.314
- __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.453
- __75-[UAFXPCConnection diskSpaceNeededInBytesForLanguage:forClient:completion:]_block_invoke.337
- __76+[UAFAssetSetSubscriptionManager migrateMBSetupUserSubscriptions:user:node:]_block_invoke.310
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.330
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.333
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.344
- __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.348
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.309
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.317
- __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.321
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.442
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.447
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.448
- __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.479
- __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.451
- __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.463
- __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.503
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.328
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.335
- ___123+[UAFAutoAssetManager stageAssetsWithNewSubscriptions:oldSubscriptions:knownAutoAssetSets:usedAutoAssetSets:autoAssetSets:]_block_invoke
- ___97+[UAFAutoAssetManager getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:]_block_invoke
- ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.329
- ___RegisterXPCActivity_block_invoke.310
- __block_literal_global.298
- __block_literal_global.313
- __block_literal_global.321
- __block_literal_global.328
- __block_literal_global.329
- __block_literal_global.332
- __block_literal_global.334
- __block_literal_global.339
- __block_literal_global.342
- __block_literal_global.346
- __block_literal_global.349
- __block_literal_global.377
- __block_literal_global.379
- __block_literal_global.382
- __block_literal_global.410
- __block_literal_global.414
- __block_literal_global.431
- __block_literal_global.433
- __block_literal_global.444
- __block_literal_global.447
- __block_literal_global.464
- _objc_msgSend$attributesOfItemAtPath:error:
- _objc_msgSend$getAutoAssetSet:specifiers:addEntries:configured:downloaded:currentPolicy:
- _objc_msgSend$getPrestage:
- _objc_msgSend$initWithAssetName:assetSpecifier:assetVersion:assetLocale:assetSource:isAssetPathValid:assetPath:assetDownloadSizeInBytes:assetUnarchivedSizeInBytes:
- _objc_msgSend$initWithAssetSetName:assets:assetType:assetSetId:audienceId:mobileAssetDownloadErrorCodeFrequency:fromPreSoftwareUpdateStaging:expensiveCellularDownloadRequested:
- _objc_msgSend$initWithSubscriptionName:assetSetIndices:assetSetUsages:usageAliases:
- _objc_msgSend$mergeAssetSetUsages:
- _objc_msgSend$stageAssetsWithNewSubscriptions:oldSubscriptions:knownAutoAssetSets:usedAutoAssetSets:autoAssetSets:
- _objc_msgSend$usages:

```
