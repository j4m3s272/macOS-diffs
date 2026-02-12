## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework`

```diff

-3500.101.1.0.0
-  __TEXT.__text: 0x7a7e8
-  __TEXT.__auth_stubs: 0xa40
-  __TEXT.__objc_methlist: 0x3430
-  __TEXT.__const: 0x118
+3505.15.1.0.0
+  __TEXT.__text: 0x858e0
+  __TEXT.__auth_stubs: 0xf60
+  __TEXT.__objc_methlist: 0x3618
+  __TEXT.__const: 0x1c8
   __TEXT.__dlopen_cstrs: 0x296
-  __TEXT.__gcc_except_tab: 0x150c
-  __TEXT.__cstring: 0xab74
-  __TEXT.__oslogstring: 0xd586
-  __TEXT.__unwind_info: 0x12d0
-  __TEXT.__objc_classname: 0x45d
-  __TEXT.__objc_methname: 0x9afd
-  __TEXT.__objc_methtype: 0x1065
-  __TEXT.__objc_stubs: 0x7c20
-  __DATA_CONST.__got: 0x510
-  __DATA_CONST.__const: 0x8f8
-  __DATA_CONST.__objc_classlist: 0x180
+  __TEXT.__cstring: 0xb5c1
+  __TEXT.__constg_swiftt: 0x48
+  __TEXT.__swift5_typeref: 0x67
+  __TEXT.__swift5_reflstr: 0x9
+  __TEXT.__swift5_fieldmd: 0x1c
+  __TEXT.__oslogstring: 0xe5bd
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__gcc_except_tab: 0x15ec
+  __TEXT.__unwind_info: 0x1448
+  __TEXT.__objc_classname: 0x472
+  __TEXT.__objc_methname: 0xa039
+  __TEXT.__objc_methtype: 0x10a5
+  __TEXT.__objc_stubs: 0x8100
+  __DATA_CONST.__got: 0x5c0
+  __DATA_CONST.__const: 0x998
+  __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2550
+  __DATA_CONST.__objc_selrefs: 0x2690
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xe0
   __DATA_CONST.__objc_arraydata: 0xd0
-  __AUTH_CONST.__auth_got: 0x530
-  __AUTH_CONST.__const: 0x1b40
-  __AUTH_CONST.__cfstring: 0x4480
-  __AUTH_CONST.__objc_const: 0x4270
-  __AUTH_CONST.__objc_intobj: 0xa8
+  __AUTH_CONST.__auth_got: 0x7c0
+  __AUTH_CONST.__auth_ptr: 0x50
+  __AUTH_CONST.__const: 0x1d18
+  __AUTH_CONST.__cfstring: 0x4960
+  __AUTH_CONST.__objc_const: 0x4400
+  __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x280
+  __AUTH.__objc_data: 0x340
+  __AUTH.__data: 0xc8
   __DATA.__objc_ivar: 0x324
-  __DATA.__data: 0x238
-  __DATA.__bss: 0x50
+  __DATA.__data: 0x288
+  __DATA.__bss: 0x80
+  __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0xc80
-  __DATA_DIRTY.__bss: 0x2b8
+  __DATA_DIRTY.__bss: 0x2d8
   __DATA_DIRTY.__common: 0x58
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
+  - /System/Library/PrivateFrameworks/AppleIntelligenceReporting.framework/Versions/A/AppleIntelligenceReporting
   - /System/Library/PrivateFrameworks/BiomeLibrary.framework/Versions/A/BiomeLibrary
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset
+  - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /System/Library/PrivateFrameworks/ProactiveSupport.framework/Versions/A/ProactiveSupport
   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /System/Library/PrivateFrameworks/SiriAnalytics.framework/Versions/A/SiriAnalytics

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  UUID: 9C790555-3AA7-3166-B7B6-8A15FA4FB311
-  Functions: 1495
-  Symbols:   3887
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreLocation.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  UUID: 447A6F8F-1AF5-3B33-AA90-8314954823D8
+  Functions: 1590
+  Symbols:   4103
   CStrings:  0
 
Symbols:
+ +[UAFAutoAssetManager assetSetComplete:]
+ +[UAFAutoAssetManager assetSetEmpty:]
+ +[UAFAutoAssetManager cacheAssetSetCompleteness:autoAssetSetStatus:]
+ +[UAFAutoAssetManager cacheAssetSetCompleteness:complete:]
+ +[UAFAutoAssetManager completedAtomicInstance:]
+ +[UAFAutoAssetManager completedAtomicInstances]
+ +[UAFAutoAssetManager getDownloadStatusForAssetSet:configurationManager:]
+ +[UAFAutoAssetManager getDownloadStatusFromMAAutoAssetSetStatus:config:]
+ +[UAFAutoAssetManager stageAssetSet:targets:platformAssetVersion:]
+ +[UAFBiomeInstrumenter _getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:]
+ +[UAFBiomeInstrumenter logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:]
+ +[UAFCommonUtilities acquireClassAAssertion]
+ +[UAFCommonUtilities deviceIsAudioAccessory]
+ +[UAFCommonUtilities releaseClassAAssertion:]
+ +[UAFInstrumentationProvider _assetSetsComplete:assetSetCompleteness:]
+ +[UAFInstrumentationProvider _emitAssetDailyStatusEvent:entries:assetSetDailyStatusEventType:]
+ +[UAFInstrumentationProvider _emitSubscriptionComplete:subscriber:user:assetSets:]
+ +[UAFInstrumentationProvider _emitSubscriptionCompleteForAssetSet:]
+ +[UAFInstrumentationProvider _getAssetSpecifiersForSubscription:assetSetUsages:]
+ +[UAFInstrumentationProvider logSiriSubscription:subscriber:subscription:userId:locale:mode:unsubscribed:]
+ +[UAFInstrumentationProvider logSubscriptionCompleteForSubscriptions:subscriber:user:]
+ +[UAFInstrumentationProvider logUAFAssetSetDailyStatus:entries:assetSetDailyStatusEventType:]
+ +[UAFPlatform platformAssetVersion:]
+ +[UAFStagingLogManager createBuildVersionFile]
+ +[UAFStagingLogManager createLogEntryWithInfo:]
+ +[UAFStagingLogManager deleteItemAtURL:error:]
+ +[UAFStagingLogManager deleteLoggedTargetsForEliminatedAssetSet:]
+ +[UAFStagingLogManager findOrCreateDir:]
+ +[UAFStagingLogManager getBuildVersionFromStagingLogsDir]
+ +[UAFStagingLogManager getLastBuildStagingLogsDir]
+ +[UAFStagingLogManager getLatestStagingLogsDir]
+ +[UAFStagingLogManager getLogFileForTarget:andAssetSetName:]
+ +[UAFStagingLogManager getRootStagingLogsDir]
+ +[UAFStagingLogManager getSerialQueue]
+ +[UAFStagingLogManager logTargetSync:withAssetSetName:withPlatformAssetVersion:]
+ +[UAFStagingLogManager logTargets:withAssetSetName:withPlatformAssetVersion:]
+ +[UAFStagingLogManager moveItemAtURL:toURL:]
+ +[UAFStagingLogManager rollStagingLogsUponNewBuildVersion]
+ +[UAFStagingLogManager serializeJSONObjectToData:]
+ +[UAFStagingLogManager writeToFile:content:]
+ +[UAFUser uidForUser:error:]
+ +[UAFXPCActivity registerOnBootUAFActivityWithLockAssertion:]
+ GCC_except_table116
+ GCC_except_table140
+ GCC_except_table19
+ GCC_except_table61
+ GCC_except_table78
+ GCC_except_table95
+ GCC_except_table96
+ _MGGetSInt32Answer
+ _MKBDeviceLockAssertion
+ _NSCocoaErrorDomain
+ _OBJC_CLASS_$_UAFAppleIntelligenceReporting
+ _OBJC_CLASS_$_UAFStagingLogManager
+ _OBJC_CLASS_$__TtCs12_SwiftObject
+ _OBJC_EHTYPE_$_NSException
+ _OBJC_METACLASS_$_UAFAppleIntelligenceReporting
+ _OBJC_METACLASS_$_UAFStagingLogManager
+ _OBJC_METACLASS_$__TtCs12_SwiftObject
+ _UAFLogContextStagingLogManager
+ __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.331
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.476
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.477
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.487
+ __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.488
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.344
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.348
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.351
+ __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.352
+ __27-[UAFXPCService runUpdates]_block_invoke.379
+ __27-[UAFXPCService runUpdates]_block_invoke.381
+ __29+[UAFUserManager removeUser:]_block_invoke.293
+ __36+[UAFUserManager performUserCleanup]_block_invoke.303
+ __36+[UAFUserManager performUserCleanup]_block_invoke.305
+ __36+[UAFUserManager performUserCleanup]_block_invoke.312
+ __36+[UAFUserManager performUserCleanup]_block_invoke.315
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.425
+ __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.427
+ __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.409
+ __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.367
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.413
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.415
+ __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.417
+ __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.402
+ __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.425
+ __57+[UAFUserManager updateLastSeenForUser:queue:completion:]_block_invoke.289
+ __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.439
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.448
+ __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.450
+ __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.444
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.438
+ __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.439
+ __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.470
+ __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.442
+ __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.454
+ __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.494
+ __CLASS_METHODS_UAFAppleIntelligenceReporting
+ __DATA_UAFAppleIntelligenceReporting
+ __DATA__TtC21UnifiedAssetFramework19UAFAIREventReporter
+ __INSTANCE_METHODS_UAFAppleIntelligenceReporting
+ __IVARS__TtC21UnifiedAssetFramework19UAFAIREventReporter
+ __METACLASS_DATA_UAFAppleIntelligenceReporting
+ __METACLASS_DATA__TtC21UnifiedAssetFramework19UAFAIREventReporter
+ __OBJC_$_CLASS_METHODS_UAFStagingLogManager
+ __OBJC_CLASS_RO_$_UAFStagingLogManager
+ __OBJC_METACLASS_RO_$_UAFStagingLogManager
+ ___100-[UAFAssetSetManager updateAssetsForSubscriber:subscriptionName:policies:queue:progress:completion:]_block_invoke
+ ___108-[UAFAssetSetManager updateAssetsForSubscriber:subscriptionName:policies:queue:detailedProgress:completion:]_block_invoke
+ ___37-[UAFAssetSetManager removeObserver:]_block_invoke
+ ___38+[UAFStagingLogManager getSerialQueue]_block_invoke
+ ___47+[UAFAutoAssetManager completedAtomicInstances]_block_invoke
+ ___49-[UAFAssetSetManager subscriptionsForSubscriber:]_block_invoke
+ ___50-[UAFAssetSetManager subscribedUsagesForAssetSet:]_block_invoke
+ ___51-[UAFAssetSetManager downloadStatusForSubscribers:]_block_invoke
+ ___51-[UAFAssetSetManager markAssetsExpired:completion:]_block_invoke_2
+ ___53+[UAFManagedSubscriptions managePlatformSubscription]_block_invoke_2
+ ___55-[UAFAssetSetManager knownUsagesForAssetSet:usageType:]_block_invoke
+ ___58+[UAFStagingLogManager rollStagingLogsUponNewBuildVersion]_block_invoke
+ ___58-[UAFAssetSetManager diskSpaceNeededForSubscribers:error:]_block_invoke
+ ___61-[UAFAssetSetManager observeAssetSet:policies:queue:handler:]_block_invoke
+ ___63-[UAFAssetSetManager retrieveAssetSet:usages:consistencyToken:]_block_invoke
+ ___63-[UAFAssetSetManager retrieveAssetSet:usages:queue:completion:]_block_invoke
+ ___63-[UAFAssetSetManager subscribe:subscriptions:queue:completion:]_block_invoke
+ ___64+[UAFManagedSubscriptions manageAssistantSubscription:withMode:]_block_invoke
+ ___65+[UAFStagingLogManager deleteLoggedTargetsForEliminatedAssetSet:]_block_invoke
+ ___69-[UAFAssetSetManager retrieveAssetSet:usages:disableExperimentation:]_block_invoke
+ ___69-[UAFAssetSetManager unsubscribe:subscriptionNames:queue:completion:]_block_invoke
+ ___77+[UAFStagingLogManager logTargets:withAssetSetName:withPlatformAssetVersion:]_block_invoke
+ ___84-[UAFAssetSetManager downloadStatusForSubscriber:subscriptionName:queue:completion:]_block_invoke
+ ___92-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:detailedProgress:completion:]_block_invoke
+ ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.320
+ ___RegisterXPCActivity_block_invoke.301
+ ___block_descriptor_57_e8_32s40s48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56r_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s48s56s_e42_v24?0"MAAutoAssetSetStatus"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48s56s_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64bs72bs_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64bs72r_e5_v8?0l
+ ___block_descriptor_88_e8_32s40s48s56s64s72bs80bs_e5_v8?0l
+ ___chkstk_darwin
+ ___copy_helper_block_e8_32s40s48s56s64s72b80b
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_project_value_buffer
+ ___swift_reflection_version
+ __block_literal_global.304
+ __block_literal_global.319
+ __block_literal_global.340
+ __block_literal_global.368
+ __block_literal_global.373
+ __block_literal_global.401
+ __block_literal_global.405
+ __block_literal_global.422
+ __block_literal_global.424
+ __block_literal_global.435
+ __block_literal_global.438
+ __block_literal_global.455
+ __os_activity_create
+ __os_activity_current
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swiftImmortalRefCount
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftCoreLocation
+ __swift_FORCE_LOAD_$_swiftCoreLocation_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_UnifiedAssetFramework
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_UnifiedAssetFramework
+ __swift_stdlib_bridgeErrorToNSError
+ __swift_stdlib_malloc_size
+ _kUAFAIRUseCaseIdentifier
+ _kUAFBuildVersion
+ _kUAFJSONExtension
+ _kUAFLastBuildVersionFilename
+ _kUAFLastStagingLogsFromLastBuild
+ _kUAFLatestStagingLogs
+ _kUAFRootStagingLogsDir
+ _malloc_size
+ _memcpy
+ _memmove
+ _objc_allocWithZone
+ _objc_begin_catch
+ _objc_end_catch
+ _objc_msgSend$URLByDeletingLastPathComponent
+ _objc_msgSend$_assetSetsComplete:assetSetCompleteness:
+ _objc_msgSend$_emitAssetDailyStatusEvent:entries:assetSetDailyStatusEventType:
+ _objc_msgSend$_emitSubscriptionComplete:subscriber:user:assetSets:
+ _objc_msgSend$_emitSubscriptionCompleteForAssetSet:
+ _objc_msgSend$_getAssetSpecifiersForSubscription:assetSetUsages:
+ _objc_msgSend$_getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:
+ _objc_msgSend$acquireClassAAssertion
+ _objc_msgSend$assetSetComplete:
+ _objc_msgSend$assetSetEmpty:
+ _objc_msgSend$cacheAssetSetCompleteness:autoAssetSetStatus:
+ _objc_msgSend$cacheAssetSetCompleteness:complete:
+ _objc_msgSend$completedAtomicInstance:
+ _objc_msgSend$completedAtomicInstances
+ _objc_msgSend$createBuildVersionFile
+ _objc_msgSend$createLogEntryWithInfo:
+ _objc_msgSend$deleteItemAtURL:error:
+ _objc_msgSend$deleteLoggedTargetsForEliminatedAssetSet:
+ _objc_msgSend$findOrCreateDir:
+ _objc_msgSend$getBuildVersionFromStagingLogsDir
+ _objc_msgSend$getDownloadStatusForAssetSet:configurationManager:
+ _objc_msgSend$getDownloadStatusFromMAAutoAssetSetStatus:config:
+ _objc_msgSend$getLastBuildStagingLogsDir
+ _objc_msgSend$getLatestStagingLogsDir
+ _objc_msgSend$getLogFileForTarget:andAssetSetName:
+ _objc_msgSend$getRootStagingLogsDir
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetDailyStatusEventType:
+ _objc_msgSend$logSiriSubscription:subscriber:subscription:userId:locale:mode:unsubscribed:
+ _objc_msgSend$logSubscriptionCompleteForSubscriptions:subscriber:user:
+ _objc_msgSend$logTargetSync:withAssetSetName:withPlatformAssetVersion:
+ _objc_msgSend$logTargets:withAssetSetName:withPlatformAssetVersion:
+ _objc_msgSend$logUAFAssetSetDailyStatus:entries:assetSetDailyStatusEventType:
+ _objc_msgSend$moveItemAtURL:toURL:
+ _objc_msgSend$moveItemAtURL:toURL:error:
+ _objc_msgSend$platformAssetVersion:
+ _objc_msgSend$reason
+ _objc_msgSend$recordEvent:::
+ _objc_msgSend$registerOnBootUAFActivityWithLockAssertion:
+ _objc_msgSend$releaseClassAAssertion:
+ _objc_msgSend$rollStagingLogsUponNewBuildVersion
+ _objc_msgSend$serializeJSONObjectToData:
+ _objc_msgSend$stageAssetSet:targets:platformAssetVersion:
+ _objc_msgSend$uidForUser:error:
+ _objc_msgSend$writeToFile:content:
+ _objc_opt_self
+ _os_activity_apply
+ _swift_allocError
+ _swift_allocObject
+ _swift_arrayDestroy
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_deallocClassInstance
+ _swift_deletedMethodError
+ _swift_dynamicCast
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getObjectType
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_release
+ _swift_retain
+ _swift_slowAlloc
+ _swift_slowDealloc
+ _swift_unknownObjectRetain
+ _symbolic SaySSG
+ _symbolic So8NSObjectCSg
+ _symbolic _____ 21UnifiedAssetFramework19UAFAIREventReporterC
+ _symbolic _____Sg 10Foundation4UUIDV
+ _symbolic _____Sg 26AppleIntelligenceReporting0aB18AssetDeliveryEventV20UAFSubscriptionStateV14DownloadStatusO
+ _symbolic _____Sg 26AppleIntelligenceReporting0aB18AssetDeliveryEventV20UAFSubscriptionStateV18SubscriptionStatusO
+ _symbolic _____Sg 26AppleIntelligenceReporting0aB7UseCaseV
+ _symbolic _____Sg 26AppleIntelligenceReporting13EventReporterC
+ _symbolic ______p s5ErrorP
+ _symbolic _____yS2SG s18_DictionaryStorageC
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
- +[UAFAutoAssetManager getDownloadStatusFromMAAutoAssetSetStatus:]
- +[UAFAutoAssetManager stageAssetSet:targets:]
- +[UAFBiomeInstrumenter _getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetArrived:]
- +[UAFBiomeInstrumenter logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetArrived:]
- +[UAFInstrumentationProvider _emitAssetDailyStatusEvent:autoAssetSet:entries:assetSetArrived:]
- +[UAFInstrumentationProvider logUAFAssetSetDailyStatus:entries:assetSetArrived:]
- GCC_except_table120
- GCC_except_table36
- GCC_except_table59
- GCC_except_table70
- GCC_except_table72
- GCC_except_table86
- GCC_except_table89
- GCC_except_table98
- __101+[UAFAssetSetManager unsubscribe:subscriptions:user:storeManager:configurationManager:userInitiated:]_block_invoke.330
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.472
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.473
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.483
- __129+[UAFAutoAssetManager updateAutoAssetsFromAssetSetUsages:configurationManager:expensiveNetworking:progress:requestId:completion:]_block_invoke.484
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.343
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.347
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke.350
- __152-[UAFAssetSetManager updateAssetsForSubscribers:policies:queue:progress:detailedProgress:internalProgress:completion:storeManager:configurationManager:]_block_invoke_2.351
- __27-[UAFXPCService runUpdates]_block_invoke.378
- __27-[UAFXPCService runUpdates]_block_invoke.380
- __29+[UAFUserManager removeUser:]_block_invoke.288
- __36+[UAFUserManager performUserCleanup]_block_invoke.299
- __36+[UAFUserManager performUserCleanup]_block_invoke.301
- __36+[UAFUserManager performUserCleanup]_block_invoke.307
- __36+[UAFUserManager performUserCleanup]_block_invoke.308
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.418
- __39+[UAFAutoAssetManager observeAssetSet:]_block_invoke.420
- __42+[UAFAutoAssetManager lockLatestAssetSet:]_block_invoke.401
- __43+[UAFAssetSetManager getSystemUsageAssets:]_block_invoke.366
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.412
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.414
- __48-[UAFXPCService operationWithConfig:completion:]_block_invoke.416
- __53+[UAFAutoAssetManager lockLatestAssetSet:completion:]_block_invoke.398
- __53-[UAFXPCService lockLatestAtomicInstance:completion:]_block_invoke.424
- __60+[UAFAutoAssetManager observeAssetSetExperimentalNamespace:]_block_invoke.432
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.440
- __68-[UAFAssetSetManager downloadStatusForSubscribers:queue:completion:]_block_invoke.441
- __71-[UAFAssetSetManager subscriptions:subscriber:user:storeManager:error:]_block_invoke.439
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.428
- __82-[UAFAssetSetManager subscribe:subscriptions:user:userInitiated:queue:completion:]_block_invoke.434
- __88-[UAFAssetSetManager disableCacheDelete:forAssetNamed:assetSet:usages:queue:completion:]_block_invoke.461
- __88-[UAFAssetSetManager unsubscribe:subscriptionNames:user:userInitiated:queue:completion:]_block_invoke.437
- __90+[UAFAutoAssetManager manageAssetSet:specifiers:lockIfUnchanged:userInitiated:experiment:]_block_invoke.450
- __97+[UAFAutoAssetManager getDownloadStatusFromAssetSetUsages:configurationManager:queue:completion:]_block_invoke.490
- __RegisterOnBootUAFActivity
- ___RegisterPeriodicUAFSubscriptionActivity_block_invoke.315
- ___RegisterXPCActivity_block_invoke.304
- ___block_descriptor_56_e8_32s40s48s_e42_v24?0"MAAutoAssetSetStatus"8"NSError"16l
- __block_literal_global.313
- __block_literal_global.322
- __block_literal_global.367
- __block_literal_global.385
- __block_literal_global.389
- __block_literal_global.416
- __block_literal_global.421
- __block_literal_global.428
- __block_literal_global.431
- __block_literal_global.446
- _objc_msgSend$_emitAssetDailyStatusEvent:autoAssetSet:entries:assetSetArrived:
- _objc_msgSend$_getBiomeStreamForAssetSetStatus:assetSetId:entries:errorCodes:fromPSUS:assetSetArrived:
- _objc_msgSend$getDownloadStatusFromMAAutoAssetSetStatus:
- _objc_msgSend$logAssetSetDownloadEvent:assetSetId:entries:errorCodes:fromPSUS:assetSetArrived:
- _objc_msgSend$logUAFAssetSetDailyStatus:entries:assetSetArrived:
- _objc_msgSend$stageAssetSet:targets:

```
