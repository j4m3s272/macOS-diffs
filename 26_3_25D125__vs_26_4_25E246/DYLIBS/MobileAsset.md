## MobileAsset

> `/System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset`

```diff

-1837.80.27.0.1
-  __TEXT.__text: 0x94530
-  __TEXT.__auth_stubs: 0x7c0
-  __TEXT.__objc_methlist: 0x6abc
+1837.101.1.0.0
+  __TEXT.__text: 0x98040
+  __TEXT.__auth_stubs: 0x7f0
+  __TEXT.__objc_methlist: 0x6ae4
   __TEXT.__const: 0x298
-  __TEXT.__cstring: 0x11ebc
-  __TEXT.__oslogstring: 0xaa2a
-  __TEXT.__gcc_except_tab: 0x13d0
-  __TEXT.__unwind_info: 0x1c30
-  __TEXT.__objc_classname: 0x8ef
-  __TEXT.__objc_methname: 0x17a4f
-  __TEXT.__objc_methtype: 0x1867
-  __TEXT.__objc_stubs: 0x8aa0
-  __DATA_CONST.__got: 0x418
-  __DATA_CONST.__const: 0xcd0
-  __DATA_CONST.__objc_classlist: 0x268
+  __TEXT.__cstring: 0x129a6
+  __TEXT.__oslogstring: 0xaff6
+  __TEXT.__gcc_except_tab: 0x1384
+  __TEXT.__unwind_info: 0x2048
+  __TEXT.__objc_classname: 0x94b
+  __TEXT.__objc_methname: 0x178da
+  __TEXT.__objc_methtype: 0x182e
+  __TEXT.__objc_stubs: 0x8ba0
+  __DATA_CONST.__got: 0x440
+  __DATA_CONST.__const: 0xfc8
+  __DATA_CONST.__objc_classlist: 0x278
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3540
+  __DATA_CONST.__objc_selrefs: 0x35a0
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x238
-  __DATA_CONST.__objc_arraydata: 0x2f8
-  __AUTH_CONST.__auth_got: 0x3f0
-  __AUTH_CONST.__const: 0x1d90
-  __AUTH_CONST.__cfstring: 0xe900
-  __AUTH_CONST.__objc_const: 0xa700
+  __DATA_CONST.__objc_superrefs: 0x240
+  __DATA_CONST.__objc_arraydata: 0x2f0
+  __AUTH_CONST.__auth_got: 0x408
+  __AUTH_CONST.__const: 0x1f00
+  __AUTH_CONST.__cfstring: 0xf340
+  __AUTH_CONST.__objc_const: 0xa7a0
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__objc_intobj: 0x288
-  __AUTH.__objc_data: 0xa50
-  __DATA.__objc_ivar: 0x8fc
+  __AUTH_CONST.__objc_intobj: 0x300
+  __AUTH.__objc_data: 0xaf0
+  __DATA.__objc_ivar: 0x8f0
   __DATA.__data: 0x358
-  __DATA.__bss: 0x138
+  __DATA.__bss: 0x190
   __DATA_DIRTY.__objc_data: 0xdc0
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__bss: 0x218

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/Network.framework/Versions/A/Network
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreConnect.framework/Versions/A/SoftwareUpdateCoreConnect
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
   - /System/Library/PrivateFrameworks/StreamingZip.framework/Versions/A/StreamingZip
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: EF91F303-8A75-3ACB-9DA9-1AD3A147B3FA
-  Functions: 2983
-  Symbols:   6046
+  UUID: BDDD31D4-3841-302F-A4B8-697F85E50F8F
+  Functions: 3037
+  Symbols:   6243
   CStrings:  0
 
Symbols:
+ +[MAAsset getClientIdentifierForSelf]
+ +[MAAssetTypeDescriptor _assetTypeDescriptors]
+ +[MAAssetTypeDescriptor _assetTypeDescriptors].cold.1
+ +[MAAssetTypeDescriptor _loadDescriptorsFromPath:intoDictionary:]
+ +[MAAssetTypeDescriptor _secureAssetTypeDescriptors]
+ +[MAAssetTypeDescriptor _secureAssetTypeDescriptors].cold.1
+ +[MAAssetTypeDescriptor _typeDescriptorDictionaryForAssetType:typeDescriptors:]
+ +[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]
+ +[MAAssetTypeDescriptor descriptorForAssetType:]
+ +[MAAssetTypeDescriptor typeDescriptorsToDataVault]
+ +[MAAssetTypeDescriptor typeDescriptorsToRemoveV1Assets]
+ +[MAAutoAsset waitForStartupActivated]
+ +[MAAutoAsset(RelinquishShared) _relinquishEstimateEvictableBytesIsSynchronous:completion:]
+ +[MAAutoAsset(RelinquishShared) _relinquishResumeIsSynchronous:completion:]
+ +[MAAutoAsset(RelinquishShared) _relinquishStatusIsSynchronous:completion:]
+ +[MAAutoAsset(RelinquishShared) _relinquishSuspendIsSynchronous:neededBytes:completion:]
+ +[MAAutoAsset(RelinquishShared) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]
+ +[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo supportsSecureCoding]
+ +[MARelinquish _statusIsSynchronous:clientDomainName:assetSetIdentifier:completion:]
+ +[MARelinquish estimateEvictableBytesSyncWithReturnEvictableBytesPtr:returnEstimateEvictableBytesErrorPtr:]
+ +[MARelinquish estimateEvictableBytesWithCompletion:]
+ +[MARelinquish resumeSyncWithReturnResumeErrorPtr:]
+ +[MARelinquish resumeWithCompletion:]
+ +[MARelinquish statusSyncWithClientDomainName:assetSetIdentifier:returnStatusErrorPtr:]
+ +[MARelinquish statusSyncWithReturnStatusErrorPtr:]
+ +[MARelinquish statusWithClientDomainName:assetSetIdentifier:completion:]
+ +[MARelinquish statusWithCompletion:]
+ +[MARelinquish suspendSyncWithNeededBytes:returnSuspendErrorPtr:]
+ +[MARelinquish suspendWithNeededBytes:completion:]
+ -[MAAssetTypeDescriptor .cxx_destruct]
+ -[MAAssetTypeDescriptor assetProperties]
+ -[MAAssetTypeDescriptor assetSpecifiers]
+ -[MAAssetTypeDescriptor assetType]
+ -[MAAssetTypeDescriptor description]
+ -[MAAssetTypeDescriptor initWithAssetType:]
+ -[MAAssetTypeDescriptor isSecure]
+ -[MAAssetTypeDescriptor shouldMakeDataVault]
+ -[MAAssetTypeDescriptor shouldRemoveV1Assets]
+ -[MAAutoAsset _stageDownloadStatusProgress:stageProgressError:progressBlock:]
+ -[MAAutoAsset _waitForStartupActivatedFailure:withResponseError:description:completion:]
+ -[MAAutoAsset _waitForStartupActivatedSuccess:]
+ -[MAAutoAsset _waitForStartupActivatedThen:]
+ -[MAAutoAsset _waitForStartupActivated]
+ -[MAAutoAssetSetOverview initWithDomainName:forAssetSetIdentifier:withConfiguredAssetEntries:withLatestDownloadedAtomicInstance:withDownloadedAtomicInstances:withDiscoveredAtomicInstance:withActiveClientCount:withMaximumClientCount:withTotalClientCount:]
+ -[MAAutoAssetSummary initWithAssetSelector:withAssetRepresentation:withAssetWasPatched:withAssetIsStaged:withJobStatus:withScheduledIntervalSecs:withScheduledRemainingSecs:withPushDelaySecs:withActiveClientCount:withMaximumClientCount:withTotalClientCount:]
+ -[MAAutoAssetSummary initWithAssetSelector:withAssetRepresentation:withAssetWasPatched:withAssetIsStaged:withJobStatus:withScheduledIntervalSecs:withScheduledRemainingSecs:withPushDelaySecs:withActiveClientCount:withMaximumClientCount:withTotalClientCount:withIsSecureMobileAsset:withPersonalizationStatus:withPrePersonalizationStatus:withGraftStatus:withGraftPoint:withStageGroupType:withTargetOS:]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo .cxx_destruct]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo assetSetIdentifier]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo clientDomainName]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo description]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo encodeWithCoder:]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo initWithClientDomainName:assetSetIdentifier:]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo initWithCoder:]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo init]
+ -[MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo summary]
+ GCC_except_table13
+ GCC_except_table186
+ GCC_except_table192
+ GCC_except_table199
+ GCC_except_table205
+ GCC_except_table219
+ GCC_except_table224
+ GCC_except_table230
+ GCC_except_table241
+ GCC_except_table246
+ GCC_except_table252
+ GCC_except_table257
+ GCC_except_table26
+ GCC_except_table266
+ GCC_except_table271
+ GCC_except_table286
+ GCC_except_table294
+ GCC_except_table30
+ GCC_except_table309
+ GCC_except_table315
+ GCC_except_table320
+ GCC_except_table331
+ GCC_except_table336
+ GCC_except_table34
+ GCC_except_table35
+ MAPreferencesIsCentralizedCacheDeleteEnabled._centralizedCacheDeleteEnabled
+ MAPreferencesIsCentralizedCacheDeleteEnabled.cold.1
+ MAPreferencesIsCentralizedCacheDeleteEnabled.onceToken
+ MAPreferencesIsForceKeyManager5XXErrorEnabled._forceKeyManager5XXErrorEnabled
+ MAPreferencesIsForceKeyManager5XXErrorEnabled.cold.1
+ MAPreferencesIsForceKeyManager5XXErrorEnabled.onceToken
+ MAPreferencesIsInternalAllowed._isAppleInternal
+ MAPreferencesIsInternalAllowed.cold.1
+ MAPreferencesIsInternalAllowed.onceToken
+ MAPreferencesIsVerboseLoggingEnabled._verboseLoggingEnabled
+ MAPreferencesIsVerboseLoggingEnabled.cold.1
+ MAPreferencesIsVerboseLoggingEnabled.onceToken
+ MAPreferencesShouldSecureNetworkMonitorInhibitConnected._secureNetworkMonitorInhibitConnected
+ MAPreferencesShouldSecureNetworkMonitorInhibitConnected.cold.1
+ MAPreferencesShouldSecureNetworkMonitorInhibitConnected.onceToken
+ OBJC_IVAR_$_MAAssetTypeDescriptor._assetType
+ OBJC_IVAR_$_MAAssetTypeDescriptor._isSecure
+ OBJC_IVAR_$_MAAssetTypeDescriptor._typeDescriptor
+ OBJC_IVAR_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo._assetSetIdentifier
+ OBJC_IVAR_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo._clientDomainName
+ _CFPreferencesAppSynchronize
+ _CFPreferencesCopyMultiple
+ _CFPreferencesSetAppValue
+ _MAPreferencesCopyNSArrayOfNumbersValue
+ _MAPreferencesCopyNSArrayOfStringsValue
+ _MAPreferencesCopyNSDataValue
+ _MAPreferencesCopyNSDictionaryValue
+ _MAPreferencesCopyNSStringValue
+ _MAPreferencesCopyValue
+ _MAPreferencesCopyValue.cold.1
+ _MAPreferencesGetAll
+ _MAPreferencesGetAppBooleanValue
+ _MAPreferencesGetAppIntegerValue
+ _MAPreferencesIsCentralizedCacheDeleteEnabled
+ _MAPreferencesIsForceKeyManager5XXErrorEnabled
+ _MAPreferencesIsInternalAllowed
+ _MAPreferencesIsVerboseLoggingEnabled
+ _MAPreferencesSetDataValue
+ _MAPreferencesSetStringValue
+ _MAPreferencesSetValues
+ _MAPreferencesShouldSecureNetworkMonitorInhibitConnected
+ _MAPreferencesSync
+ _MARelinquishStatusString
+ _NSURLIsRegularFileKey
+ _OBJC_CLASS_$_MAAssetTypeDescriptor
+ _OBJC_CLASS_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ _OBJC_CLASS_$_MARelinquish
+ _OBJC_CLASS_$_NSNumberFormatter
+ _OBJC_METACLASS_$_MAAssetTypeDescriptor
+ _OBJC_METACLASS_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ _OBJC_METACLASS_$_MARelinquish
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1048
+ __108+[MAAutoAsset(RelinquishShared) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.468
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.511
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.533
+ __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.592
+ __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.703
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.549
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.550
+ __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.827
+ __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.580
+ __26-[MAAsset cancelDownload:]_block_invoke.1278
+ __26-[MAAsset purgeWithError:]_block_invoke.1273
+ __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1064
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1236
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1237
+ __44-[MAAutoAsset _waitForStartupActivatedThen:]_block_invoke.1078
+ __50-[MAPushNotificationController _serviceConnection]_block_invoke.1221
+ __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1262
+ __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.901
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.1018
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.1022
+ __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.480
+ __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.742
+ __77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke.1214
+ __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.531
+ __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.889
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.608
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.609
+ __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.735
+ __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.492
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1227
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1228
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1230
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1233
+ __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.604
+ __Block_byref_object_copy_.1401
+ __Block_byref_object_copy_.804
+ __Block_byref_object_copy_.925
+ __Block_byref_object_dispose_.1402
+ __Block_byref_object_dispose_.805
+ __Block_byref_object_dispose_.926
+ __MAPreferencesCopyArrayOfNumbers
+ __MAPreferencesCopyArrayOfStrings
+ __MAPreferencesIsCentralizedCacheDeleteEnabled_block_invoke.cold.1
+ __MAPreferencesIsForceKeyManager5XXErrorEnabled_block_invoke.cold.1
+ __MAPreferencesIsVerboseLoggingEnabled_block_invoke.cold.1
+ __MAPreferencesSetKeyForValue
+ __MAPreferencesShouldSecureNetworkMonitorInhibitConnected_block_invoke.cold.1
+ __OBJC_$_CLASS_METHODS_MAAssetTypeDescriptor
+ __OBJC_$_CLASS_METHODS_MAAutoAsset(RelinquishShared|SoftwareUpdateSuspendResume)
+ __OBJC_$_CLASS_METHODS_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_$_CLASS_METHODS_MARelinquish
+ __OBJC_$_INSTANCE_METHODS_MAAssetTypeDescriptor
+ __OBJC_$_INSTANCE_METHODS_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_$_INSTANCE_VARIABLES_MAAssetTypeDescriptor
+ __OBJC_$_INSTANCE_VARIABLES_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_$_PROP_LIST_MAAssetTypeDescriptor
+ __OBJC_$_PROP_LIST_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_CLASS_RO_$_MAAssetTypeDescriptor
+ __OBJC_CLASS_RO_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_CLASS_RO_$_MARelinquish
+ __OBJC_METACLASS_RO_$_MAAssetTypeDescriptor
+ __OBJC_METACLASS_RO_$_MAAutoAssetSuspendResumeForSoftwareUpdateStatusRequestInfo
+ __OBJC_METACLASS_RO_$_MARelinquish
+ ___107+[MARelinquish estimateEvictableBytesSyncWithReturnEvictableBytesPtr:returnEstimateEvictableBytesErrorPtr:]_block_invoke
+ ___108+[MAAutoAsset(RelinquishShared) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke
+ ___37+[MARelinquish resumeWithCompletion:]_block_invoke
+ ___37+[MARelinquish resumeWithCompletion:]_block_invoke_2
+ ___37+[MARelinquish statusWithCompletion:]_block_invoke
+ ___37+[MARelinquish statusWithCompletion:]_block_invoke_2
+ ___39-[MAAutoAsset _waitForStartupActivated]_block_invoke
+ ___44-[MAAutoAsset _waitForStartupActivatedThen:]_block_invoke
+ ___44-[MAAutoAsset _waitForStartupActivatedThen:]_block_invoke_2
+ ___46+[MAAssetTypeDescriptor _assetTypeDescriptors]_block_invoke
+ ___50+[MARelinquish suspendWithNeededBytes:completion:]_block_invoke
+ ___50+[MARelinquish suspendWithNeededBytes:completion:]_block_invoke_2
+ ___51+[MARelinquish resumeSyncWithReturnResumeErrorPtr:]_block_invoke
+ ___51+[MARelinquish statusSyncWithReturnStatusErrorPtr:]_block_invoke
+ ___52+[MAAssetTypeDescriptor _secureAssetTypeDescriptors]_block_invoke
+ ___53+[MARelinquish estimateEvictableBytesWithCompletion:]_block_invoke
+ ___53+[MARelinquish estimateEvictableBytesWithCompletion:]_block_invoke_2
+ ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke
+ ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke_2
+ ___65+[MARelinquish suspendSyncWithNeededBytes:returnSuspendErrorPtr:]_block_invoke
+ ___73+[MARelinquish statusWithClientDomainName:assetSetIdentifier:completion:]_block_invoke
+ ___73+[MARelinquish statusWithClientDomainName:assetSetIdentifier:completion:]_block_invoke_2
+ ___75+[MAAutoAsset(RelinquishShared) _relinquishResumeIsSynchronous:completion:]_block_invoke
+ ___75+[MAAutoAsset(RelinquishShared) _relinquishStatusIsSynchronous:completion:]_block_invoke
+ ___79+[MAAssetTypeDescriptor _typeDescriptorDictionaryForAssetType:typeDescriptors:]_block_invoke
+ ___84+[MARelinquish _statusIsSynchronous:clientDomainName:assetSetIdentifier:completion:]_block_invoke
+ ___87+[MARelinquish statusSyncWithClientDomainName:assetSetIdentifier:returnStatusErrorPtr:]_block_invoke
+ ___88+[MAAutoAsset(RelinquishShared) _relinquishSuspendIsSynchronous:neededBytes:completion:]_block_invoke
+ ___91+[MAAutoAsset(RelinquishShared) _relinquishEstimateEvictableBytesIsSynchronous:completion:]_block_invoke
+ ___MAPreferencesCopyValue_block_invoke.1522
+ ___MAPreferencesIsCentralizedCacheDeleteEnabled_block_invoke
+ ___MAPreferencesIsForceKeyManager5XXErrorEnabled_block_invoke
+ ___MAPreferencesIsInternalAllowed_block_invoke
+ ___MAPreferencesIsVerboseLoggingEnabled_block_invoke
+ ___MAPreferencesSetDataValue_block_invoke
+ ___MAPreferencesSetStringValue_block_invoke
+ ___MAPreferencesSetValues_block_invoke
+ ___MAPreferencesSetValues_block_invoke_2
+ ___MAPreferencesShouldSecureNetworkMonitorInhibitConnected_block_invoke
+ ___MAPreferencesSync_block_invoke
+ ___MAensureExtension_block_invoke.1408
+ ___MAsendDownloadAsset_block_invoke.1307
+ ___MAsendPMVCancelDownload_block_invoke.1327
+ ___MAsendPMVCancelDownload_block_invoke.1333
+ ___MAsendPMVDownload_block_invoke.1313
+ ____useDaemonPreferencesLogic_block_invoke
+ ___assetTypeWithWildcardDisallowedCharacterSet_block_invoke
+ ___block_descriptor_32_e25_v32?0"NSString"816^B24l
+ ___block_descriptor_40_e8_32bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_40_e8_32bs_e23_v28?0B8Q12"NSError"20l
+ ___block_descriptor_48_e8_32s40bs_e17_v16?0"NSError"8l
+ ___block_descriptor_48_e8_32s40r_e29_v32?08"NSDictionary"16^B24l
+ ___block_descriptor_48_e8_32s40s_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_48_e8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___block_descriptor_49_e8_32s40r_e5_v8?0l
+ ___block_descriptor_72_e8_32s40s48s56s64r_e5_v8?0l
+ ___block_descriptor_80_e8_32s40s48s56s64s72r_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64r
+ ___copy_helper_block_e8_32s40s48s56s64s72r
+ ___destroy_helper_block_e8_32s40s48s56s64s72r
+ __block_literal_global.1095
+ __block_literal_global.1097
+ __block_literal_global.1099
+ __block_literal_global.1102
+ __block_literal_global.1216
+ __block_literal_global.1220
+ __block_literal_global.1224
+ __block_literal_global.1226
+ __block_literal_global.1227
+ __block_literal_global.1246
+ __block_literal_global.1262
+ __block_literal_global.1268
+ __block_literal_global.1273
+ __block_literal_global.1283
+ __block_literal_global.1288
+ __block_literal_global.1310
+ __block_literal_global.1508
+ __block_literal_global.1527
+ __block_literal_global.1528
+ __block_literal_global.1530
+ __block_literal_global.1532
+ __block_literal_global.1534
+ __block_literal_global.1536
+ __block_literal_global.1538
+ __block_literal_global.1541
+ __block_literal_global.2942
+ __block_literal_global.2944
+ __block_literal_global.2946
+ __block_literal_global.2948
+ __block_literal_global.518
+ __block_literal_global.549
+ __block_literal_global.555
+ __block_literal_global.557
+ __block_literal_global.633
+ __block_literal_global.793
+ __block_literal_global.795
+ __block_literal_global.801
+ __block_literal_global.803
+ __block_literal_global.945
+ __block_literal_global.950
+ __block_literal_global.952
+ __block_literal_global.954
+ _assetTypeDescriptors.assetTypeDescriptors
+ _assetTypeDescriptors.onceToken
+ _assetTypeWithWildcardDisallowedCharacterSet
+ _isValidTypeForPreferences
+ _kCFPreferencesAnyHost
+ _kCFPreferencesCurrentUser
+ _kMobileAssetPreferencesAnalyticsClearOnLaunch
+ _kMobileAssetPreferencesAnalyticsClientNameTestToolOverride
+ _kMobileAssetPreferencesAnalyticsClientNameTestToolPrepend
+ _kMobileAssetPreferencesAnalyticsLevelOnLaunch
+ _kMobileAssetPreferencesAnalyticsSendImmediate
+ _kMobileAssetPreferencesAnalyticsSubmitOnLaunch
+ _kMobileAssetPreferencesAutoAssetActivityAggressiveAssetType
+ _kMobileAssetPreferencesAutoAssetActivityAggressiveIntervalSecs
+ _kMobileAssetPreferencesAutoAssetActivityHeightenedAssetType
+ _kMobileAssetPreferencesAutoAssetActivityHeightenedIntervalSecs
+ _kMobileAssetPreferencesAutoAssetActivityIntervalSecs
+ _kMobileAssetPreferencesAutoAssetActivityTickerSecs
+ _kMobileAssetPreferencesAutoAssetAlwaysPromoteStagedAssets
+ _kMobileAssetPreferencesAutoAssetAsIfBackground
+ _kMobileAssetPreferencesAutoAssetAsIfBootedOSIsBuildVersion
+ _kMobileAssetPreferencesAutoAssetAsIfBootedOSIsOSVersion
+ _kMobileAssetPreferencesAutoAssetAsIfRamp
+ _kMobileAssetPreferencesAutoAssetBeforeFirstDefaultTimeoutSecs
+ _kMobileAssetPreferencesAutoAssetBeforeFirstPollSecs
+ _kMobileAssetPreferencesAutoAssetConnectorBackoffRetryTimes
+ _kMobileAssetPreferencesAutoAssetConnectorInitialWaitSecs
+ _kMobileAssetPreferencesAutoAssetConnectorWaitBeforeRetrySecs
+ _kMobileAssetPreferencesAutoAssetLogSetCompare
+ _kMobileAssetPreferencesAutoAssetLookupCacheAssetSelectorValidSecs
+ _kMobileAssetPreferencesAutoAssetLookupCacheSetConfigurationValidSecs
+ _kMobileAssetPreferencesAutoAssetMaxStagerDeterminingSecs
+ _kMobileAssetPreferencesAutoAssetNoPersistedOverflowLimit
+ _kMobileAssetPreferencesAutoAssetObserverIgnoreNetworkStatus
+ _kMobileAssetPreferencesAutoAssetPerformanceLoggingEnabled
+ _kMobileAssetPreferencesAutoAssetPersistedTableLoggingEnabled
+ _kMobileAssetPreferencesAutoAssetPushActivityIntervalSecs
+ _kMobileAssetPreferencesAutoAssetScheduledAlwaysNonDiscretionary
+ _kMobileAssetPreferencesAutoAssetScheduledAsIfNotInternal
+ _kMobileAssetPreferencesAutoAssetScheduledBackupTriggersDisabled
+ _kMobileAssetPreferencesAutoAssetScheduledOnlyForAssetTypes
+ _kMobileAssetPreferencesAutoAssetSecureMonitorBackoffRetryTimes
+ _kMobileAssetPreferencesAutoAssetSecureMonitorJitterMaxSecs
+ _kMobileAssetPreferencesAutoAssetSecureMonitorJitterMinSecs
+ _kMobileAssetPreferencesAutoAssetSecureMonitorOverrideRateLimiting
+ _kMobileAssetPreferencesAutoAssetSecureSimulateFailureAll
+ _kMobileAssetPreferencesAutoAssetSecureSimulateGraftFailure
+ _kMobileAssetPreferencesAutoAssetSecureSimulateRequireAll
+ _kMobileAssetPreferencesAutoAssetSessionIDBase
+ _kMobileAssetPreferencesAutoAssetSimulatedDownloadFailureResult
+ _kMobileAssetPreferencesAutoAssetSimulatedStagingLookupFailureResult
+ _kMobileAssetPreferencesAutoAssetStagerDetermineLastRequiredTimesOut
+ _kMobileAssetPreferencesAutoAssetStagerDeterminePallasResponseFewer
+ _kMobileAssetPreferencesAutoAssetStagerDownloadFirstNotInCatalog
+ _kMobileAssetPreferencesAutoAssetStagerFilesystemMaxMegabytes
+ _kMobileAssetPreferencesAutoAssetStagerInjectAvailableDups
+ _kMobileAssetPreferencesAutoAssetStagerInjectAvailableOlderVersions
+ _kMobileAssetPreferencesAutoAssetStagingLookupFlipRequiredOptional
+ _kMobileAssetPreferencesAutoAssetStartupSimulateFirstBoot
+ _kMobileAssetPreferencesAutoAssetSuspendResumeEnabled
+ _kMobileAssetPreferencesAutoAssetSuspendResumeForSUSetsOverride
+ _kMobileAssetPreferencesAutoAssetSuspendResumeTimeoutCancelOverride
+ _kMobileAssetPreferencesAutoAssetSuspendResumeTimeoutEvictOverride
+ _kMobileAssetPreferencesAutoHealthReportSetNames
+ _kMobileAssetPreferencesAutoStartupHealthReport
+ _kMobileAssetPreferencesDefaultNumberOfSecsGC
+ _kMobileAssetPreferencesDomain
+ _kMobileAssetPreferencesDownloadManagerSyncDelaySecs
+ _kMobileAssetPreferencesEnableCentralizedCacheDelete
+ _kMobileAssetPreferencesEnableVerboseLogging
+ _kMobileAssetPreferencesFailPersonalizationConfig
+ _kMobileAssetPreferencesFakeAvailableSpaceInBytesForSpaceCheck
+ _kMobileAssetPreferencesFakeDeviceOSBuildVersion
+ _kMobileAssetPreferencesFakeDeviceRecoveryMode
+ _kMobileAssetPreferencesForceAutoCacheDelete
+ _kMobileAssetPreferencesForceBatteryAllowedDownload
+ _kMobileAssetPreferencesForceBeforeFirstUnlock
+ _kMobileAssetPreferencesForceInProcessDownloads
+ _kMobileAssetPreferencesForceNonDiscretionaryDownload
+ _kMobileAssetPreferencesGarbageCollectionAlterAssetType
+ _kMobileAssetPreferencesGarbageCollectionAlterBehavior
+ _kMobileAssetPreferencesGarbageCollectionCurrentTimeDeltaSecs
+ _kMobileAssetPreferencesInPalletSeaShipMode
+ _kMobileAssetPreferencesInternalVariantAsCustomer
+ _kMobileAssetPreferencesMABrainForceStartupBusy
+ _kMobileAssetPreferencesMADownloadServiceDownloadTimeout
+ _kMobileAssetPreferencesPallasTimeout
+ _kMobileAssetPreferencesPreciousNumberOfSecsGC
+ _kMobileAssetPreferencesReclaimStatOnlyForAssetTypes
+ _kMobileAssetPreferencesSecureNetworkMonitorInhibitConnected
+ _kMobileAssetPreferencesSplunkTimeout
+ _kMobileAssetPreferencesSupportedFeaturesOverride
+ _kMobileAssetPreferencesTestMABrainReplaceAllowed
+ _kMobileAssetPreferencesThirdPartyStagingBucketPathComponent
+ _kMobileAssetPreferencesThirdPartyStagingPathComponent
+ _loadManagedPrefs
+ _newPrefsCopyValueForKey
+ _objc_msgSend$_relinquishEstimateEvictableBytesIsSynchronous:completion:
+ _objc_msgSend$_relinquishResumeIsSynchronous:completion:
+ _objc_msgSend$_relinquishStatusIsSynchronous:completion:
+ _objc_msgSend$_relinquishSuspendIsSynchronous:neededBytes:completion:
+ _objc_msgSend$_stageDownloadStatusProgress:stageProgressError:progressBlock:
+ _objc_msgSend$_statusIsSynchronous:clientDomainName:assetSetIdentifier:completion:
+ _objc_msgSend$_waitForStartupActivated
+ _objc_msgSend$_waitForStartupActivatedFailure:withResponseError:description:completion:
+ _objc_msgSend$_waitForStartupActivatedSuccess:
+ _objc_msgSend$_waitForStartupActivatedThen:
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$bundleIdentifier
+ _objc_msgSend$componentsSeparatedByString:
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$dictionaryWithContentsOfURL:
+ _objc_msgSend$getClientIdentifierForSelf
+ _objc_msgSend$getResourceValue:forKey:error:
+ _objc_msgSend$initWithAssetType:
+ _objc_msgSend$initWithClientDomainName:assetSetIdentifier:
+ _objc_msgSend$initWithContentsOfFile:
+ _objc_msgSend$isSecure
+ _objc_msgSend$mainBundle
+ _objc_msgSend$numberFromString:
+ _objc_msgSend$setNumberStyle:
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$stringByDeletingPathExtension
+ _objc_msgSend$stringValue
+ _objc_opt_self
+ _secureAssetTypeDescriptors.onceToken
+ _secureAssetTypeDescriptors.secureAssetTypeDescriptors
+ _syncPreferences
+ _useDaemonPreferencesLogic.onceToken
+ _useDaemonPreferencesLogic.usingDaemonPreferences
+ assetTypeWithWildcardDisallowedCharacterSet.cold.1
+ assetTypeWithWildcardDisallowedCharacterSet.disallowedSet
+ assetTypeWithWildcardDisallowedCharacterSet.once
- +[MAAutoAsset(SoftwareUpdateSuspendResume) _estimateEvictableBytesForSoftwareUpdateIsSynchronous:completion:]
- +[MAAutoAsset(SoftwareUpdateSuspendResume) _resumeFromSoftwareUpdateIsSynchronous:completion:]
- +[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]
- +[MAAutoAsset(SoftwareUpdateSuspendResume) _suspendForSoftwareUpdateIsSynchronous:neededBytes:completion:]
- +[MAAutoAsset(SoftwareUpdateSuspendResume) _suspendResumeStatusForSoftwareUpdateIsSynchronous:completion:]
- +[MAAutoAssetMonitor defaultDispatchQueue]
- +[MAAutoAssetMonitor defaultDispatchQueue].cold.1
- +[MAAutoAssetMonitor supportsSecureCoding]
- -[MAAutoAsset _failedStageDetermineAllAvailable:withResponseError:description:isSynchronous:completion:]
- -[MAAutoAsset _failedStageDownloadAll:withResponseError:description:isSynchronous:completion:]
- -[MAAutoAsset _stageDetermineAllAvailable:forTargetBuildVersion:isSynchronous:completion:]
- -[MAAutoAsset _stageDetermineAllAvailableForUpdate:isSynchronous:completion:]
- -[MAAutoAsset _stageDetermineAllAvailableForUpdateSync:totalExpectedBytes:error:]
- -[MAAutoAsset _stageDetermineAllAvailableSync:forTargetBuildVersion:totalExpectedBytes:error:]
- -[MAAutoAsset _stageDownloadAll:reportingProgress:isSynchronous:completion:]
- -[MAAutoAsset _stageDownloadAllStatusProgress:stageProgressError:progressBlock:]
- -[MAAutoAsset _successStageDetermineAllAvailable:isSynchronous:completion:]
- -[MAAutoAsset _successStageDownloadAll:isSynchronous:completion:]
- -[MAAutoAssetInfoStaging allAvailableForStagingAttributes]
- -[MAAutoAssetInfoStaging initWithAvailableForStaging:withTotalExpectedBytes:]
- -[MAAutoAssetInfoStaging initWithByGroupAvailableForStaging:withByGroupTotalExpectedBytes:]
- -[MAAutoAssetInfoStaging initWithUpdateAttributes:]
- -[MAAutoAssetInfoStaging initWithUpdateAttributes:withByGroupAvailableForStaging:withAvailableForStaging:withByGroupTotalExpectedBytes:withTotalExpectedBytes:]
- -[MAAutoAssetInfoStaging totalExpectedBytes]
- -[MAAutoAssetMonitor .cxx_destruct]
- -[MAAutoAssetMonitor assetSelector]
- -[MAAutoAssetMonitor autoAssetClientName]
- -[MAAutoAssetMonitor cancelRegistration:]
- -[MAAutoAssetMonitor cancelRegistrationSync]
- -[MAAutoAssetMonitor description]
- -[MAAutoAssetMonitor encodeWithCoder:]
- -[MAAutoAssetMonitor initForClientName:forAssetSelector:error:notifyingStatusChanges:]
- -[MAAutoAssetMonitor initForClientName:forAssetSelector:notifyingFromQueue:error:notifyingStatusChanges:]
- -[MAAutoAssetMonitor initWithCoder:]
- -[MAAutoAssetMonitor notificationDispatchQueue]
- -[MAAutoAssetMonitor registerForNotifications:]
- -[MAAutoAssetMonitor registerForNotifications:completion:]
- -[MAAutoAssetMonitor registerForNotificationsSync:]
- -[MAAutoAssetMonitor registerForNotificationsSync]
- -[MAAutoAssetMonitor setStatusChangeNotificationBlock:]
- -[MAAutoAssetMonitor statusChangeNotificationBlock]
- -[MAAutoAssetMonitor summary]
- -[MAAutoAssetSetOverview activeMonitorCount]
- -[MAAutoAssetSetOverview initWithDomainName:forAssetSetIdentifier:withConfiguredAssetEntries:withLatestDownloadedAtomicInstance:withDownloadedAtomicInstances:withDiscoveredAtomicInstance:withActiveClientCount:withActiveMonitorCount:withMaximumClientCount:withTotalClientCount:]
- -[MAAutoAssetSetOverview setActiveMonitorCount:]
- -[MAAutoAssetSummary activeMonitorCount]
- -[MAAutoAssetSummary initWithAssetSelector:withAssetRepresentation:withAssetWasPatched:withAssetIsStaged:withJobStatus:withScheduledIntervalSecs:withScheduledRemainingSecs:withPushDelaySecs:withActiveClientCount:withActiveMonitorCount:withMaximumClientCount:withTotalClientCount:]
- -[MAAutoAssetSummary initWithAssetSelector:withAssetRepresentation:withAssetWasPatched:withAssetIsStaged:withJobStatus:withScheduledIntervalSecs:withScheduledRemainingSecs:withPushDelaySecs:withActiveClientCount:withActiveMonitorCount:withMaximumClientCount:withTotalClientCount:withIsSecureMobileAsset:withPersonalizationStatus:withPrePersonalizationStatus:withGraftStatus:withGraftPoint:withStageGroupType:withTargetOS:]
- -[MAAutoAssetSummary setActiveMonitorCount:]
- GCC_except_table188
- GCC_except_table194
- GCC_except_table201
- GCC_except_table207
- GCC_except_table221
- GCC_except_table226
- GCC_except_table232
- GCC_except_table237
- GCC_except_table243
- GCC_except_table248
- GCC_except_table254
- GCC_except_table259
- GCC_except_table268
- GCC_except_table273
- GCC_except_table279
- GCC_except_table284
- GCC_except_table290
- GCC_except_table295
- GCC_except_table312
- GCC_except_table321
- GCC_except_table339
- GCC_except_table345
- GCC_except_table350
- GCC_except_table356
- GCC_except_table361
- GCC_except_table42
- OBJC_IVAR_$_MAAutoAssetInfoStaging._allAvailableForStagingAttributes
- OBJC_IVAR_$_MAAutoAssetInfoStaging._totalExpectedBytes
- OBJC_IVAR_$_MAAutoAssetMonitor._assetSelector
- OBJC_IVAR_$_MAAutoAssetMonitor._autoAssetClientName
- OBJC_IVAR_$_MAAutoAssetMonitor._notificationDispatchQueue
- OBJC_IVAR_$_MAAutoAssetMonitor._statusChangeNotificationBlock
- OBJC_IVAR_$_MAAutoAssetSetOverview._activeMonitorCount
- OBJC_IVAR_$_MAAutoAssetSummary._activeMonitorCount
- _CFStringCreateWithFormat
- _MAPreferencesIsInternalAllowed._isAppleInternal
- _MAPreferencesIsInternalAllowed.onceToken
- _MAPreferencesIsVerboseLoggingEnabled._verboseLoggingEnabled
- _MAPreferencesIsVerboseLoggingEnabled.cold.1
- _MAPreferencesIsVerboseLoggingEnabled.onceToken
- _OBJC_CLASS_$_MAAutoAssetMonitor
- _OBJC_METACLASS_$_MAAutoAssetMonitor
- __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1012
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.445
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.467
- __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.526
- __119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.436
- __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.637
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.483
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.484
- __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.761
- __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.514
- __26-[MAAsset cancelDownload:]_block_invoke.1181
- __26-[MAAsset purgeWithError:]_block_invoke.1176
- __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1040
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1142
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1143
- __50-[MAPushNotificationController _serviceConnection]_block_invoke.1128
- __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1165
- __61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke.1031
- __62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke.1003
- __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.853
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.970
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.974
- __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.414
- __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.676
- __77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke.1121
- __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.465
- __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.841
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.542
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.543
- __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.669
- __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.426
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1134
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1135
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1137
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1139
- __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.538
- __Block_byref_object_copy_.1310
- __Block_byref_object_copy_.753
- __Block_byref_object_copy_.859
- __Block_byref_object_dispose_.1311
- __Block_byref_object_dispose_.754
- __Block_byref_object_dispose_.860
- __MABrainStartupTransaction.startupTransaction
- __MAPreferencesGetAppBooleanValue
- __MAPreferencesIsVerboseLoggingEnabled
- __OBJC_$_CLASS_METHODS_MAAutoAsset(SoftwareUpdateSuspendResume)
- __OBJC_$_CLASS_METHODS_MAAutoAssetMonitor
- __OBJC_$_CLASS_PROP_LIST_MAAutoAssetMonitor
- __OBJC_$_INSTANCE_METHODS_MAAutoAssetMonitor
- __OBJC_$_INSTANCE_VARIABLES_MAAutoAssetMonitor
- __OBJC_$_PROP_LIST_MAAutoAssetMonitor
- __OBJC_CLASS_PROTOCOLS_$_MAAutoAssetMonitor
- __OBJC_CLASS_RO_$_MAAutoAssetMonitor
- __OBJC_METACLASS_RO_$_MAAutoAssetMonitor
- ___106+[MAAutoAsset(SoftwareUpdateSuspendResume) _suspendForSoftwareUpdateIsSynchronous:neededBytes:completion:]_block_invoke
- ___106+[MAAutoAsset(SoftwareUpdateSuspendResume) _suspendResumeStatusForSoftwareUpdateIsSynchronous:completion:]_block_invoke
- ___109+[MAAutoAsset(SoftwareUpdateSuspendResume) _estimateEvictableBytesForSoftwareUpdateIsSynchronous:completion:]_block_invoke
- ___119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke
- ___41-[MAAutoAssetMonitor cancelRegistration:]_block_invoke
- ___42+[MAAutoAssetMonitor defaultDispatchQueue]_block_invoke
- ___47-[MAAutoAssetMonitor registerForNotifications:]_block_invoke
- ___58-[MAAutoAssetMonitor registerForNotifications:completion:]_block_invoke
- ___61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke_2
- ___61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke_3
- ___61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke_4
- ___62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke_2
- ___75+[MAAutoAsset stageDetermineAllAvailable:forTargetBuildVersion:completion:]_block_invoke_2
- ___75+[MAAutoAsset stageDetermineAllAvailable:forTargetBuildVersion:completion:]_block_invoke_3
- ___76-[MAAutoAsset _stageDownloadAll:reportingProgress:isSynchronous:completion:]_block_invoke
- ___76-[MAAutoAsset _stageDownloadAll:reportingProgress:isSynchronous:completion:]_block_invoke_2
- ___76-[MAAutoAsset _stageDownloadAll:reportingProgress:isSynchronous:completion:]_block_invoke_3
- ___77-[MAAutoAsset _stageDetermineAllAvailableForUpdate:isSynchronous:completion:]_block_invoke
- ___77-[MAAutoAsset _stageDetermineAllAvailableForUpdate:isSynchronous:completion:]_block_invoke_2
- ___77-[MAAutoAsset _stageDetermineAllAvailableForUpdate:isSynchronous:completion:]_block_invoke_3
- ___81-[MAAutoAsset _stageDetermineAllAvailableForUpdateSync:totalExpectedBytes:error:]_block_invoke
- ___85+[MAAutoAsset stageDownloadAllSync:assetsSuccessfullyStaged:error:reportingProgress:]_block_invoke
- ___85+[MAAutoAsset stageDownloadAllSync:assetsSuccessfullyStaged:error:reportingProgress:]_block_invoke_2
- ___85+[MAAutoAsset stageDownloadAllSync:assetsSuccessfullyStaged:error:reportingProgress:]_block_invoke_3
- ___90-[MAAutoAsset _stageDetermineAllAvailable:forTargetBuildVersion:isSynchronous:completion:]_block_invoke
- ___90-[MAAutoAsset _stageDetermineAllAvailable:forTargetBuildVersion:isSynchronous:completion:]_block_invoke_2
- ___90-[MAAutoAsset _stageDetermineAllAvailable:forTargetBuildVersion:isSynchronous:completion:]_block_invoke_3
- ___94+[MAAutoAsset(SoftwareUpdateSuspendResume) _resumeFromSoftwareUpdateIsSynchronous:completion:]_block_invoke
- ___94-[MAAutoAsset _stageDetermineAllAvailableSync:forTargetBuildVersion:totalExpectedBytes:error:]_block_invoke
- ___MABrainStartupTransaction
- ___MAPreferencesIsVerboseLoggingEnabled_block_invoke.cold.1
- ___MAensureExtension_block_invoke.1317
- ___MAsendDownloadAsset_block_invoke.1214
- ___MAsendPMVCancelDownload_block_invoke.1234
- ___MAsendPMVCancelDownload_block_invoke.1240
- ___MAsendPMVDownload_block_invoke.1220
- ____MAPreferencesIsInternalAllowed_block_invoke
- ____MAPreferencesIsVerboseLoggingEnabled_block_invoke
- ___block_descriptor_40_e8_32bs_e23_v32?0Q8q16"NSError"24l
- ___block_descriptor_40_e8_32bs_e37_v32?0"NSDictionary"8Q16"NSError"24l
- ___block_descriptor_56_e8_32r40r48r_e23_v32?0Q8q16"NSError"24l
- ___block_descriptor_56_e8_32r40r48r_e37_v32?0"NSDictionary"8Q16"NSError"24l
- ___block_descriptor_64_e8_32s40bs_e5_v8?0l
- ___block_descriptor_65_e8_32s40bs48bs_e17_v16?0"NSError"8l
- ___copy_helper_block_e8_32s40b48b
- __block_literal_global.1066
- __block_literal_global.1068
- __block_literal_global.1070
- __block_literal_global.1073
- __block_literal_global.1123
- __block_literal_global.1127
- __block_literal_global.1131
- __block_literal_global.1133
- __block_literal_global.1134
- __block_literal_global.1172
- __block_literal_global.1178
- __block_literal_global.1188
- __block_literal_global.1193
- __block_literal_global.1217
- __block_literal_global.1384
- __block_literal_global.1386
- __block_literal_global.1417
- __block_literal_global.1435
- __block_literal_global.2823
- __block_literal_global.2825
- __block_literal_global.2827
- __block_literal_global.2829
- __block_literal_global.452
- __block_literal_global.483
- __block_literal_global.489
- __block_literal_global.491
- __block_literal_global.567
- __block_literal_global.727
- __block_literal_global.729
- __block_literal_global.735
- __block_literal_global.737
- __block_literal_global.879
- __block_literal_global.884
- __block_literal_global.886
- __block_literal_global.888
- _objc_msgSend$_estimateEvictableBytesForSoftwareUpdateIsSynchronous:completion:
- _objc_msgSend$_failedStageDetermineAllAvailable:withResponseError:description:isSynchronous:completion:
- _objc_msgSend$_failedStageDownloadAll:withResponseError:description:isSynchronous:completion:
- _objc_msgSend$_resumeFromSoftwareUpdateIsSynchronous:completion:
- _objc_msgSend$_stageDetermineAllAvailable:forTargetBuildVersion:isSynchronous:completion:
- _objc_msgSend$_stageDetermineAllAvailableForUpdate:isSynchronous:completion:
- _objc_msgSend$_stageDetermineAllAvailableForUpdateSync:totalExpectedBytes:error:
- _objc_msgSend$_stageDetermineAllAvailableSync:forTargetBuildVersion:totalExpectedBytes:error:
- _objc_msgSend$_stageDownloadAll:reportingProgress:isSynchronous:completion:
- _objc_msgSend$_stageDownloadAllStatusProgress:stageProgressError:progressBlock:
- _objc_msgSend$_successStageDetermineAllAvailable:isSynchronous:completion:
- _objc_msgSend$_successStageDownloadAll:isSynchronous:completion:
- _objc_msgSend$_suspendForSoftwareUpdateIsSynchronous:neededBytes:completion:
- _objc_msgSend$_suspendResumeStatusForSoftwareUpdateIsSynchronous:completion:
- _objc_msgSend$activeMonitorCount
- _objc_msgSend$allAvailableForStagingAttributes
- _objc_msgSend$initForClientName:forAssetSelector:notifyingFromQueue:error:notifyingStatusChanges:
- _objc_msgSend$initWithAvailableForStaging:withTotalExpectedBytes:
- _objc_msgSend$initWithUpdateAttributes:withByGroupAvailableForStaging:withAvailableForStaging:withByGroupTotalExpectedBytes:withTotalExpectedBytes:
- _objc_retainAutoreleaseReturnValue
- _os_transaction_create

```
