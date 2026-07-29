## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework`

```diff

-3515.7.1.0.0
-  __TEXT.__text: 0x88bc8
-  __TEXT.__auth_stubs: 0xfb0
-  __TEXT.__objc_methlist: 0x3768
-  __TEXT.__const: 0x1c8
-  __TEXT.__dlopen_cstrs: 0x296
-  __TEXT.__cstring: 0xb891
+3520.55.1.0.0
+  __TEXT.__text: 0x8c2fc
+  __TEXT.__auth_stubs: 0xfc0
+  __TEXT.__objc_methlist: 0x38e8
+  __TEXT.__const: 0x1d0
+  __TEXT.__dlopen_cstrs: 0x2f6
   __TEXT.__constg_swiftt: 0x48
   __TEXT.__swift5_typeref: 0x67
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_fieldmd: 0x1c
-  __TEXT.__oslogstring: 0xefc4
+  __TEXT.__cstring: 0xba7b
+  __TEXT.__oslogstring: 0xf391
   __TEXT.__swift5_types: 0x4
-  __TEXT.__gcc_except_tab: 0x1634
-  __TEXT.__unwind_info: 0x1490
-  __TEXT.__objc_classname: 0x4a2
-  __TEXT.__objc_methname: 0xa474
-  __TEXT.__objc_methtype: 0x10c3
-  __TEXT.__objc_stubs: 0x8400
-  __DATA_CONST.__got: 0x5c0
-  __DATA_CONST.__const: 0x9c8
-  __DATA_CONST.__objc_classlist: 0x1a8
+  __TEXT.__gcc_except_tab: 0x1718
+  __TEXT.__unwind_info: 0x1610
+  __TEXT.__objc_classname: 0x50e
+  __TEXT.__objc_methname: 0xab95
+  __TEXT.__objc_methtype: 0x113e
+  __TEXT.__objc_stubs: 0x87e0
+  __DATA_CONST.__got: 0x5d0
+  __DATA_CONST.__const: 0x9e8
+  __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2760
+  __DATA_CONST.__objc_selrefs: 0x2868
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0xe8
+  __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x130
-  __AUTH_CONST.__auth_got: 0x7e8
+  __AUTH_CONST.__auth_got: 0x7f0
   __AUTH_CONST.__auth_ptr: 0x50
-  __AUTH_CONST.__const: 0x1d38
-  __AUTH_CONST.__cfstring: 0x4a80
-  __AUTH_CONST.__objc_const: 0x4658
-  __AUTH_CONST.__objc_intobj: 0x228
+  __AUTH_CONST.__const: 0x1dc8
+  __AUTH_CONST.__cfstring: 0x4b60
+  __AUTH_CONST.__objc_const: 0x4958
+  __AUTH_CONST.__objc_intobj: 0x258
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3e0
+  __AUTH.__objc_data: 0x3b8
   __AUTH.__data: 0xc8
-  __DATA.__objc_ivar: 0x33c
-  __DATA.__data: 0x288
-  __DATA.__bss: 0x80
-  __DATA.__common: 0x10
-  __DATA_DIRTY.__objc_data: 0xc80
-  __DATA_DIRTY.__bss: 0x2d8
-  __DATA_DIRTY.__common: 0x58
+  __DATA.__objc_ivar: 0x374
+  __DATA.__data: 0x290
+  __DATA.__bss: 0x60
+  __DATA.__common: 0x8
+  __DATA_DIRTY.__objc_data: 0xcf8
+  __DATA_DIRTY.__bss: 0x318
+  __DATA_DIRTY.__common: 0x60
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: D0C7DD00-66A1-354F-87E1-E6AD22C645E9
-  Functions: 1618
-  Symbols:   4187
+  UUID: C089150D-8EEA-309B-8A92-34522FBB3848
+  Functions: 1654
+  Symbols:   4277
   CStrings:  0
 
Symbols:
+ +[UAFAssetSetManager _subscriptionDiffersFromDB:subscriber:user:expirationOnlyCount:error:]
+ +[UAFAssetSetManager isSubscriptionExpirationIgnorable:subscriber:user:]
+ +[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:]
+ +[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:completion:]
+ +[UAFAutoAssetManager removeDeprecatedAutoAssetSets]
+ +[UAFAutoAssetManager setLatestAtomicInstance:autoAssetSet:fallbackAlter:atomicInstanceMetadata:]
+ +[UAFBiomeInstrumenter _collectAssetOriginMetadata:atomicInstanceOriginMetadata:entries:]
+ +[UAFBiomeInstrumenter _createBiomeAssetSet:withAssets:sourceType:]
+ +[UAFBiomeInstrumenter _getAssetOriginType:]
+ +[UAFBiomeInstrumenter _getBiomeAssetSetStatus:atomicInstanceMetadata:entries:errorCodes:]
+ +[UAFBiomeInstrumenter _getBiomeStreamForAssetSetStatus:atomicInstanceMetadata:entries:errorCodes:assetSetDailyStatusEventType:]
+ +[UAFBiomeInstrumenter _getBiomeUAFAssetSet:atomicInstanceMetadata:entries:errorCodes:]
+ +[UAFBiomeInstrumenter logAlterFromAtomicInstance:sourceType:addedAssets:removedAssets:]
+ +[UAFBiomeInstrumenter logAssetSetDownloadEvent:atomicInstanceMetadata:entries:errorCodes:assetSetDailyStatusEventType:]
+ +[UAFCommonUtilities assistantModeDescription:]
+ +[UAFCommonUtilities assistantModeFromDescription:mode:]
+ +[UAFCommonUtilities currentAssistantMode]
+ +[UAFCommonUtilities setUAFPopulation:url:assetSet:]
+ +[UAFCommonUtilities setUAFPopulationForAssetType:forType:withURL:]
+ +[UAFCommonUtilities validatePopulation:resolvedPopulation:isNamedString:isDefault:]
+ +[UAFExpiredAssets unarchiveToken:error:]
+ +[UAFInstrumentationProvider _emitAssetDailyStatusEvent:atomicInstanceMetadata:entries:assetSetDailyStatusEventType:]
+ +[UAFInstrumentationProvider _getMADownloadErrors:newerVersionError:assetSetName:assetSetID:]
+ +[UAFInstrumentationProvider logAlterFromAtomicInstance:sourceType:alterSetData:]
+ +[UAFInstrumentationProvider logUAFAssetSetDailyStatus:atomicInstanceMetadata:entries:assetSetDailyStatusEventType:]
+ +[UAFManagedSubscriptions isOnDemandAssetSubscriptionAllowed]
+ +[UAFManagedSubscriptions manageAssistantSubscription:withMode:subscriber:subscriptionName:shouldReport:]
+ +[UAFManagedSubscriptions manageNLSystemLanguageSubscription:subscriber:subscriptionName:]
+ +[UAFSubscriptionStoreManager errorForSQLite:]
+ -[UAFAssetSet assetSetIdForSELF:assetSetOrigin:]
+ -[UAFAssetSetManager removeDeprecatedAssetSets]
+ -[UAFAssetSetSubscription isEqualWithoutExpiration:]
+ -[UAFAtomicInstanceMetadata .cxx_destruct]
+ -[UAFAtomicInstanceMetadata assetSetId]
+ -[UAFAtomicInstanceMetadata availableForUseError]
+ -[UAFAtomicInstanceMetadata initWithStatus:]
+ -[UAFAtomicInstanceMetadata latestDownloadedAtomicInstance]
+ -[UAFAtomicInstanceMetadata newerVersionError]
+ -[UAFAtomicInstanceMetadata originFactory]
+ -[UAFAtomicInstanceMetadata originPSUS]
+ -[UAFAtomicInstanceMetadata originType]
+ -[UAFConfigurationManager _directoryContainsPlist:]
+ -[UAFConfigurationManager _getDeprecatedDirectoriesForUsageAlias:baseURL:]
+ -[UAFConfigurationManager _getDeprecatedFilesForUsageAlias:baseURL:]
+ -[UAFConfigurationManager _getDeprecatedUsageAlias:usageAliasValue:]
+ -[UAFConfigurationManager _getURLForDeprecatedUsageAlias:usageAliasValue:]
+ -[UAFConfigurationManager _getURLForUsageAlias:usageAliasName:usageAliasValue:]
+ -[UAFConfigurationManager _getUsageAlias:usageAliasValue:]
+ -[UAFConfigurationManager getAllAssetSetsWithDeprecated:]
+ -[UAFConfigurationManager getAllDeprecatedAssetSets]
+ -[UAFConfigurationManager getAssetSetNoCache:deprecated:]
+ -[UAFConfigurationManager getAssetSetUsagesForUsageAlias:usageAliasValue:]
+ -[UAFConfigurationManager getUsageAlias:usageAliasValue:]
+ -[UAFInstrumentationAlterSetData setSourceType:]
+ -[UAFInstrumentationAlterSetData sourceType]
+ -[UAFXPCConnection lockLatestAtomicInstance:atomicInstance:completion:]
+ -[UAFXPCService _assistantCapabilitiesUpdate]
+ -[UAFXPCService _assistantModeChanged]
+ -[UAFXPCService _assistantUpdate]
+ -[UAFXPCService assistantMode]
+ -[UAFXPCService lockLatestAtomicInstance:atomicInstance:completion:]
+ -[UAFXPCService queue]
+ GCC_except_table104
+ GCC_except_table106
+ GCC_except_table112
+ GCC_except_table119
+ GCC_except_table143
+ GCC_except_table83
+ GCC_except_table92
+ GCC_except_table98
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._assetSetId
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._availableForUseError
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._latestDownloadedAtomicInstance
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._newerVersionError
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._originFactory
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._originPSUS
+ OBJC_IVAR_$_UAFAtomicInstanceMetadata._originType
+ OBJC_IVAR_$_UAFInstrumentationAlterSetData._sourceType
+ OBJC_IVAR_$_UAFXPCService._assistantCapabilitiesChangeToken
+ OBJC_IVAR_$_UAFXPCService._assistantLangChangeToken
+ OBJC_IVAR_$_UAFXPCService._assistantMode
+ OBJC_IVAR_$_UAFXPCService._assistantPrefChangeToken
+ OBJC_IVAR_$_UAFXPCService._gmsAvailabilityToken
+ OBJC_IVAR_$_UAFXPCService._systemLangChangeToken
+ _NSLocalizedFailureErrorKey
+ _OBJC_CLASS_$_MAAutoAssetSetAssetOriginEntry
+ _OBJC_CLASS_$_UAFAtomicInstanceMetadata
+ _OBJC_METACLASS_$_UAFAtomicInstanceMetadata
+ __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.379
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.409
+ __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.410
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.531
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.532
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.542
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.543
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.392
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.396
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.399
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.400
+ __27-[UAFXPCService runUpdates]_block_invoke.421
+ __27-[UAFXPCService runUpdates]_block_invoke.424
+ __29+[UAFUserManager removeUser:]_block_invoke.341
+ __31-[UAFXPCConnection _connection]_block_invoke.339
+ __32-[UAFXPCService _startObservers]_block_invoke.412
+ __36+[UAFUserManager performUserCleanup]_block_invoke.351
+ __36+[UAFUserManager performUserCleanup]_block_invoke.353
+ __36+[UAFUserManager performUserCleanup]_block_invoke.359
+ __36+[UAFUserManager performUserCleanup]_block_invoke.360
+ __36+[UAFUserManager performUserCleanup]_block_invoke.363
+ __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.371
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.475
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.477
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.381
+ __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.382
+ __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.356
+ __41-[UAFXPCService _updateShadowSiriLocale:]_block_invoke.486
+ __42-[UAFXPCConnection diagnosticInformation:]_block_invoke.343
+ __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.418
+ __45-[UAFAssetUtilities _assistantLanguageUpdate]_block_invoke.395
+ __45-[UAFAutoAssetSet mapAsset:queue:completion:]_block_invoke.390
+ __46-[UAFAssetUtilities _handleNetworkPathUpdate:]_block_invoke.383
+ __47-[UAFAssetUtilities startObserversWithOptions:]_block_invoke.340
+ __48-[UAFAssetUtilities _assistantPreferencesUpdate]_block_invoke.400
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.456
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.458
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.460
+ __49-[UAFXPCConnection markAssetsExpired:completion:]_block_invoke.350
+ __50-[UAFAutoAssetSet invalidateWithQueue:completion:]_block_invoke.369
+ __51-[UAFXPCConnection operationWithConfig:completion:]_block_invoke.342
+ __52+[UAFAutoAssetManager removeDeprecatedAutoAssetSets]_block_invoke.511
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.384
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.389
+ __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.390
+ __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.390
+ __57+[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:]_block_invoke.459
+ __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.337
+ __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.489
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.357
+ __61-[UAFXPCConnection subscriptions:subscriber:user:completion:]_block_invoke.358
+ __62-[UAFAssetUtilities _updateDelegateForUODAvailable:uodStatus:]_block_invoke.366
+ __63-[UAFAssetUtilitiesService _triggerCompletionTimerForLanguage:]_block_invoke.365
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.358
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.360
+ __65-[UAFAutoAssetSet loadAutoAssets:experiment:experimentActivated:]_block_invoke.361
+ __66-[UAFAssetUtilitiesService _handleDictationCompletionForLanguage:]_block_invoke.388
+ __68+[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:completion:]_block_invoke.452
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.509
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.511
+ __68-[UAFXPCService lockLatestAtomicInstance:atomicInstance:completion:]_block_invoke.469
+ __70-[UAFXPCConnection setSystemConfigurationForKey:withValue:completion:]_block_invoke.353
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke.352
+ __71+[UAFAssetSetSubscriptionManager migrateSubscriptions:user:completion:]_block_invoke_2.353
+ __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.502
+ __71-[UAFXPCConnection lockLatestAtomicInstance:atomicInstance:completion:]_block_invoke.347
+ __75-[UAFXPCConnection diskSpaceNeededInBytesForLanguage:forClient:completion:]_block_invoke.375
+ __76+[UAFAssetSetSubscriptionManager migrateMBSetupUserSubscriptions:user:node:]_block_invoke.349
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.369
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.372
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.383
+ __76-[UAFAssetUtilitiesService _downloadDictationAssetsForLanguage:useCellular:]_block_invoke.387
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.348
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.356
+ __80-[UAFAssetUtilitiesService _downloadUnderstandingAssetsForLanguage:useCellular:]_block_invoke.360
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.484
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.495
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.496
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.499
+ __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.531
+ __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.500
+ __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.504
+ __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.547
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.366
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.370
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.373
+ __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.377
+ __OBJC_$_INSTANCE_METHODS_UAFAtomicInstanceMetadata
+ __OBJC_$_INSTANCE_VARIABLES_UAFAtomicInstanceMetadata
+ __OBJC_$_PROP_LIST_UAFAtomicInstanceMetadata
+ __OBJC_CLASS_RO_$_UAFAtomicInstanceMetadata
+ __OBJC_METACLASS_RO_$_UAFAtomicInstanceMetadata
+ ___105+[UAFManagedSubscriptions manageAssistantSubscription:withMode:subscriber:subscriptionName:shouldReport:]_block_invoke
+ ___32-[UAFXPCService _startObservers]_block_invoke
+ ___32-[UAFXPCService _startObservers]_block_invoke_2
+ ___32-[UAFXPCService _startObservers]_block_invoke_3
+ ___32-[UAFXPCService _startObservers]_block_invoke_4
+ ___52+[UAFAutoAssetManager removeDeprecatedAutoAssetSets]_block_invoke
+ ___57+[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:]_block_invoke
+ ___68+[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:completion:]_block_invoke
+ ___68+[UAFAutoAssetManager lockLatestAssetSet:atomicInstance:completion:]_block_invoke_2
+ ___68-[UAFXPCService lockLatestAtomicInstance:atomicInstance:completion:]_block_invoke
+ ___71-[UAFXPCConnection lockLatestAtomicInstance:atomicInstance:completion:]_block_invoke
+ ___71-[UAFXPCConnection lockLatestAtomicInstance:atomicInstance:completion:]_block_invoke_2
+ ___72+[UAFAssetSetManager isSubscriptionExpirationIgnorable:subscriber:user:]_block_invoke
+ ___97+[UAFAutoAssetManager setLatestAtomicInstance:autoAssetSet:fallbackAlter:atomicInstanceMetadata:]_block_invoke
+ ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.367
+ ___RegisterXPCActivity_block_invoke.348
+ ___block_descriptor_32_e41_v32?0"UAFAssetSetConfiguration"8Q16^B24l
+ ___block_descriptor_40_e8_32w_e8_v12?0i8l
+ ___block_descriptor_56_e8_32s40s48r_e40_v32?0"UAFAssetSetSubscription"8Q16^B24l
+ ___block_descriptor_64_e8_32s40s48r56r_e5_v8?0l
+ ___block_descriptor_73_e8_32s40s48bs56r64r_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48s56s64s72s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48b56r64r
+ ___copy_helper_block_e8_32s40s48s56s64s72s
+ ___destroy_helper_block_e8_32s40s48s56r64r
+ ___getAFSiriAvailabilityClass_block_invoke
+ ___getNSStringFromAFSiriOrchestrationModeSymbolLoc_block_invoke
+ ___getkAFSiriCapabilitiesDidChangeNotificationSymbolLoc_block_invoke
+ ___kUAFDeprecatedPopulationStrings_block_invoke
+ ___kUAFValidPopulationStrings_block_invoke
+ __block_literal_global.352
+ __block_literal_global.357
+ __block_literal_global.358
+ __block_literal_global.363
+ __block_literal_global.365
+ __block_literal_global.366
+ __block_literal_global.367
+ __block_literal_global.372
+ __block_literal_global.374
+ __block_literal_global.375
+ __block_literal_global.385
+ __block_literal_global.388
+ __block_literal_global.416
+ __block_literal_global.418
+ __block_literal_global.421
+ __block_literal_global.429
+ __block_literal_global.433
+ __block_literal_global.473
+ __block_literal_global.474
+ __block_literal_global.485
+ __block_literal_global.488
+ __block_literal_global.510
+ __block_literal_global.514
+ __block_literal_global.516
+ __block_literal_global.534
+ __block_literal_global.537
+ _dispatch_activate
+ _dispatch_workloop_create_inactive
+ _dispatch_workloop_set_autorelease_frequency
+ _kUAFABCXPCFallback
+ _objc_msgSend$_assistantCapabilitiesUpdate
+ _objc_msgSend$_assistantModeChanged
+ _objc_msgSend$_assistantUpdate
+ _objc_msgSend$_collectAssetOriginMetadata:atomicInstanceOriginMetadata:entries:
+ _objc_msgSend$_createBiomeAssetSet:withAssets:sourceType:
+ _objc_msgSend$_directoryContainsPlist:
+ _objc_msgSend$_emitAssetDailyStatusEvent:atomicInstanceMetadata:entries:assetSetDailyStatusEventType:
+ _objc_msgSend$_getAssetOriginType:
+ _objc_msgSend$_getBiomeAssetSetStatus:atomicInstanceMetadata:entries:errorCodes:
+ _objc_msgSend$_getBiomeStreamForAssetSetStatus:atomicInstanceMetadata:entries:errorCodes:assetSetDailyStatusEventType:
+ _objc_msgSend$_getBiomeUAFAssetSet:atomicInstanceMetadata:entries:errorCodes:
+ _objc_msgSend$_getDeprecatedDirectoriesForUsageAlias:baseURL:
+ _objc_msgSend$_getDeprecatedFilesForUsageAlias:baseURL:
+ _objc_msgSend$_getDeprecatedUsageAlias:usageAliasValue:
+ _objc_msgSend$_getMADownloadErrors:newerVersionError:assetSetName:assetSetID:
+ _objc_msgSend$_getURLForDeprecatedUsageAlias:usageAliasValue:
+ _objc_msgSend$_getURLForUsageAlias:usageAliasName:usageAliasValue:
+ _objc_msgSend$_getUsageAlias:usageAliasValue:
+ _objc_msgSend$_subscriptionDiffersFromDB:subscriber:user:expirationOnlyCount:error:
+ _objc_msgSend$assetAvailableOSBuild
+ _objc_msgSend$assetDownloadedOSBuild
+ _objc_msgSend$assetOriginEntries
+ _objc_msgSend$assetOriginType
+ _objc_msgSend$assetSetIdForSELF:assetSetOrigin:
+ _objc_msgSend$assistantModeDescription:
+ _objc_msgSend$basicOriginType:
+ _objc_msgSend$currentAssistantMode
+ _objc_msgSend$desiredOrchestrationMode
+ _objc_msgSend$dictionaryWithCapacity:
+ _objc_msgSend$errorForSQLite:
+ _objc_msgSend$fromPreferences
+ _objc_msgSend$getAllAssetSetsWithDeprecated:
+ _objc_msgSend$getAllDeprecatedAssetSets
+ _objc_msgSend$getAssetSetNoCache:deprecated:
+ _objc_msgSend$getAssetSetUsagesForUsageAlias:usageAliasValue:
+ _objc_msgSend$getUsageAlias:usageAliasValue:
+ _objc_msgSend$initWithStatus:
+ _objc_msgSend$isEqualWithoutExpiration:
+ _objc_msgSend$isOnDemandAssetSubscriptionAllowed
+ _objc_msgSend$isSubscriptionExpirationIgnorable:subscriber:user:
+ _objc_msgSend$latestDownloadedAtomicInstanceFromFactoryPreinstalled
+ _objc_msgSend$lockLatestAssetSet:atomicInstance:
+ _objc_msgSend$lockLatestAssetSet:atomicInstance:completion:
+ _objc_msgSend$lockLatestAtomicInstance:atomicInstance:completion:
+ _objc_msgSend$lockedAtomicEntriesOriginReportSync:forLockedAtomicInstance:oflockedAtomicEntries:error:
+ _objc_msgSend$logAlterFromAtomicInstance:sourceType:addedAssets:removedAssets:
+ _objc_msgSend$logAlterFromAtomicInstance:sourceType:alterSetData:
+ _objc_msgSend$logAssetSetDownloadEvent:atomicInstanceMetadata:entries:errorCodes:assetSetDailyStatusEventType:
+ _objc_msgSend$logUAFAssetSetDailyStatus:atomicInstanceMetadata:entries:assetSetDailyStatusEventType:
+ _objc_msgSend$lowercaseString
+ _objc_msgSend$manageAssistantSubscription:withMode:subscriber:subscriptionName:shouldReport:
+ _objc_msgSend$manageNLSystemLanguageSubscription:subscriber:subscriptionName:
+ _objc_msgSend$originFactory
+ _objc_msgSend$originPSUS
+ _objc_msgSend$removeDeprecatedAssetSets
+ _objc_msgSend$removeDeprecatedAutoAssetSets
+ _objc_msgSend$setLatestAtomicInstance:autoAssetSet:fallbackAlter:atomicInstanceMetadata:
+ _objc_msgSend$setSourceType:
+ _objc_msgSend$setUAFPopulation:url:
+ _objc_msgSend$setUAFPopulation:url:assetSet:
+ _objc_msgSend$setUAFPopulationForAssetType:forType:withURL:
+ _objc_msgSend$sourceType
+ _objc_msgSend$timeIntervalSinceDate:
+ _objc_msgSend$unarchiveToken:error:
+ _objc_msgSend$validatePopulation:resolvedPopulation:isNamedString:isDefault:
+ getAFSiriAvailabilityClass.softClass
+ getNSStringFromAFSiriOrchestrationModeSymbolLoc.ptr
- +[UAFAssetSetManager _subscriptionDiffersFromDB:subscriber:user:error:]
- +[UAFAutoAssetManager lockLatestAssetSet:]
- +[UAFAutoAssetManager lockLatestAssetSet:completion:]
- +[UAFAutoAssetManager setLatestAtomicInstance:autoAssetSet:fallbackAlter:]
- +[UAFBiomeInstrumenter _createBiomeAssetSet:withAssets:]
- +[UAFBiomeInstrumenter _getBiomeAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:]
- +[UAFBiomeInstrumenter _getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:]
- +[UAFBiomeInstrumenter _getBiomeUAFAssetSet:assetSetId:entries:errorCodes:fromPSUS:]
- +[UAFBiomeInstrumenter logAlterSetFromPSUSAtomicInstance:addedAssets:removedAssets:]
- +[UAFBiomeInstrumenter logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:]
- +[UAFCommonUtilities _getInternalBaseConfigDir]
- +[UAFCommonUtilities _getInternalConfigFilePath]
- +[UAFCommonUtilities _getPopulationMapping:toAudience:toServer:]
- +[UAFCommonUtilities _setUAFPopulation:forAssetTypes:url:]
- +[UAFCommonUtilities deviceSupportAssistantEngine]
- +[UAFCommonUtilities gmsAllowsAssets]
- +[UAFCommonUtilities isTop13Locale:]
- +[UAFCommonUtilities isUODAttentionRequired:]
- +[UAFConfiguration sharedIpadSupported]
- +[UAFConfiguration subscriptionServiceEnabled]
- +[UAFInstrumentationProvider _emitAssetDailyStatusEvent:entries:assetSetDailyStatusEventType:]
- +[UAFInstrumentationProvider _getMADownloadErrors:assetSetName:assetSetID:]
- +[UAFInstrumentationProvider logAlterSetFromPSUSAtomicInstance:alterSetData:]
- +[UAFInstrumentationProvider logUAFAssetSetDailyStatus:entries:assetSetDailyStatusEventType:]
- +[UAFXPCService _currentAssistantMode:]
- +[UAFXPCService _isOnDemandAssetSubscriptionAllowed]
- -[UAFAssetSet assetSetIdForSELF:stagedDuringSU:]
- -[UAFConfigurationManager getUsageAlias:includeDeprecatedValues:]
- -[UAFXPCConnection lockLatestAtomicInstance:completion:]
- -[UAFXPCService lockLatestAtomicInstance:completion:]
- GCC_except_table103
- GCC_except_table105
- GCC_except_table111
- GCC_except_table116
- GCC_except_table140
- GCC_except_table81
- GCC_except_table91
- GCC_except_table95
- _OBJC_CLASS_$__PASDeviceState
- __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.361
- __102+[UAFManagedSubscriptions manageSubscription:subscriber:assetSets:usageAliases:useHold:userInitiated:]_block_invoke.362
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.477
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.478
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.488
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.489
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
- __36+[UAFUserManager performUserCleanup]_block_invoke.312
- __36+[UAFUserManager performUserCleanup]_block_invoke.315
- __37-[UAFXPCConnection checkAssetStatus:]_block_invoke.324
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.426
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.428
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.333
- __39-[UAFAssetSet getAutoAssetPreinstalled]_block_invoke.334
- __40-[UAFXPCConnection expireSubscriptions:]_block_invoke.309
- __41-[UAFXPCService _updateShadowSiriLocale:]_block_invoke.442
- __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.410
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
- __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.404
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.336
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.341
- __53-[UAFAssetSetConsistencyToken invalidate:completion:]_block_invoke.342
- __53-[UAFAssetUtilities _downloadSiriAssetsOverCellular:]_block_invoke.342
- __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.425
- __56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke.300
- __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.289
- __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.440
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
- __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.455
- __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.495
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.319
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.322
- __99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.326
- __GMSAvailabilityDidChangeCallback
- __LanguageChangedCallback
- ___27-[UAFXPCService runUpdates]_block_invoke_3
- ___37+[UAFCommonUtilities gmsAllowsAssets]_block_invoke
- ___42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke
- ___43+[UAFSubscriptionStoreManager writeManager]_block_invoke_2
- ___53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke
- ___53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke_2
- ___53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke
- ___56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke
- ___56-[UAFXPCConnection lockLatestAtomicInstance:completion:]_block_invoke_2
- ___64+[UAFManagedSubscriptions manageAssistantSubscription:withMode:]_block_invoke
- ___74+[UAFAutoAssetManager setLatestAtomicInstance:autoAssetSet:fallbackAlter:]_block_invoke
- ___99+[UAFAssetSetManager subscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke_2
- ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.320
- ___RegisterXPCActivity_block_invoke.301
- ___block_descriptor_40_e8_32s_e20_v20?0B8"NSError"12l
- ___block_descriptor_64_e8_32s40s48r_e5_v8?0l
- ___block_descriptor_65_e8_32s40s48bs56r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s_e5_v8?0l
- ___copy_helper_block_e8_32s40s48b56r
- ___getAFIsTop13LocaleSymbolLoc_block_invoke
- ___getAFSiriCapabilitiesServiceClientClass_block_invoke
- ___getAFUODAttentionRequiredSymbolLoc_block_invoke
- __block_literal_global.289
- __block_literal_global.304
- __block_literal_global.310
- __block_literal_global.315
- __block_literal_global.316
- __block_literal_global.318
- __block_literal_global.319
- __block_literal_global.320
- __block_literal_global.323
- __block_literal_global.325
- __block_literal_global.326
- __block_literal_global.327
- __block_literal_global.331
- __block_literal_global.333
- __block_literal_global.336
- __block_literal_global.340
- __block_literal_global.401
- __block_literal_global.405
- __block_literal_global.422
- __block_literal_global.425
- __block_literal_global.436
- __block_literal_global.439
- __block_literal_global.455
- __swift_FORCE_LOAD_$_swiftCoreLocation
- __swift_FORCE_LOAD_$_swiftCoreLocation_$_UnifiedAssetFramework
- _getGMAvailabilityWrapperClass
- _objc_msgSend$_createBiomeAssetSet:withAssets:
- _objc_msgSend$_currentAssistantMode:
- _objc_msgSend$_emitAssetDailyStatusEvent:entries:assetSetDailyStatusEventType:
- _objc_msgSend$_getBiomeAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:
- _objc_msgSend$_getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:
- _objc_msgSend$_getBiomeUAFAssetSet:assetSetId:entries:errorCodes:fromPSUS:
- _objc_msgSend$_getInternalBaseConfigDir
- _objc_msgSend$_getInternalConfigFilePath
- _objc_msgSend$_getMADownloadErrors:assetSetName:assetSetID:
- _objc_msgSend$_getPopulationMapping:toAudience:toServer:
- _objc_msgSend$_isOnDemandAssetSubscriptionAllowed
- _objc_msgSend$_setUAFPopulation:forAssetTypes:url:
- _objc_msgSend$_subscriptionDiffersFromDB:subscriber:user:error:
- _objc_msgSend$addDeprecatedValues:
- _objc_msgSend$assetSetIdForSELF:stagedDuringSU:
- _objc_msgSend$deviceSupportAssistantEngine
- _objc_msgSend$getShouldNotDownloadOrServeAppleIntelligenceAssetsWithCompletionHandler:
- _objc_msgSend$getUsageAlias:includeDeprecatedValues:
- _objc_msgSend$gmsAllowsAssets
- _objc_msgSend$initWithString:
- _objc_msgSend$isClassCLocked
- _objc_msgSend$lockLatestAssetSet:
- _objc_msgSend$lockLatestAssetSet:completion:
- _objc_msgSend$lockLatestAtomicInstance:completion:
- _objc_msgSend$logAlterSetFromPSUSAtomicInstance:addedAssets:removedAssets:
- _objc_msgSend$logAlterSetFromPSUSAtomicInstance:alterSetData:
- _objc_msgSend$logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:
- _objc_msgSend$logUAFAssetSetDailyStatus:entries:assetSetDailyStatusEventType:
- _objc_msgSend$new
- _objc_msgSend$runBlockWhenDeviceIsClassCUnlocked:
- _objc_msgSend$setLatestAtomicInstance:autoAssetSet:fallbackAlter:
- _objc_msgSend$shouldDownloadAssetsForSiriSystemAssistantExperienceSync
- _objc_msgSend$subjectToAppleIntelligenceWaitlist
- _objc_msgSend$subscriptionServiceEnabled
- _objc_retainAutoreleaseReturnValue
- getAFIsTop13LocaleSymbolLoc.ptr
- getAFSiriCapabilitiesServiceClientClass.softClass
- getAFUODAttentionRequiredSymbolLoc.ptr
- gmsAllowsAssets.assetsAllowed

```
