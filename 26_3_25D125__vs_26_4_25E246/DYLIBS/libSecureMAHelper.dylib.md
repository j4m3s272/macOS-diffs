## libSecureMAHelper.dylib

> `/usr/lib/libSecureMAHelper.dylib`

```diff

-1837.80.27.0.1
-  __TEXT.__text: 0x21a4c
+1837.101.1.0.0
+  __TEXT.__text: 0x20b58
   __TEXT.__auth_stubs: 0xba0
-  __TEXT.__objc_methlist: 0x6c4
-  __TEXT.__const: 0x520
-  __TEXT.__cstring: 0x757a
-  __TEXT.__oslogstring: 0x2aef
-  __TEXT.__gcc_except_tab: 0xa5c
-  __TEXT.__unwind_info: 0x5c8
-  __TEXT.__objc_classname: 0xb8
-  __TEXT.__objc_methname: 0x1bf4
+  __TEXT.__objc_methlist: 0x61c
+  __TEXT.__const: 0x4e0
+  __TEXT.__cstring: 0x6c25
+  __TEXT.__oslogstring: 0x2a22
+  __TEXT.__gcc_except_tab: 0xa04
+  __TEXT.__unwind_info: 0x538
+  __TEXT.__objc_classname: 0xa0
+  __TEXT.__objc_methname: 0x1a6c
   __TEXT.__objc_methtype: 0x2be
-  __TEXT.__objc_stubs: 0x1fa0
-  __DATA_CONST.__got: 0x2a8
-  __DATA_CONST.__const: 0xd98
-  __DATA_CONST.__objc_classlist: 0x38
+  __TEXT.__objc_stubs: 0x1f00
+  __DATA_CONST.__got: 0x2c0
+  __DATA_CONST.__const: 0xb38
+  __DATA_CONST.__objc_classlist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8e0
-  __DATA_CONST.__objc_superrefs: 0x38
-  __DATA_CONST.__objc_arraydata: 0x2e8
+  __DATA_CONST.__objc_selrefs: 0x888
+  __DATA_CONST.__objc_superrefs: 0x30
+  __DATA_CONST.__objc_arraydata: 0x2e0
   __AUTH_CONST.__auth_got: 0x5e0
-  __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x710
-  __AUTH_CONST.__cfstring: 0x7fa0
-  __AUTH_CONST.__objc_const: 0x978
-  __AUTH_CONST.__objc_intobj: 0x8d0
+  __AUTH_CONST.__auth_ptr: 0x30
+  __AUTH_CONST.__const: 0x5d0
+  __AUTH_CONST.__cfstring: 0x76e0
+  __AUTH_CONST.__objc_const: 0x818
+  __AUTH_CONST.__objc_intobj: 0x948
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x230
-  __DATA.__objc_ivar: 0x50
+  __AUTH.__objc_data: 0x1e0
+  __DATA.__objc_ivar: 0x44
   __DATA.__data: 0xb8
-  __DATA.__bss: 0x248
+  __DATA.__bss: 0x208
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/MobileAssetExclaveServices.framework/Versions/A/MobileAssetExclaveServices
   - /System/Library/PrivateFrameworks/MobileKeyBag.framework/Versions/A/MobileKeyBag
   - /System/Library/PrivateFrameworks/SoftwareUpdateCoreSupport.framework/Versions/A/SoftwareUpdateCoreSupport
+  - /System/Library/PrivateFrameworks/StreamingExtractor.framework/Versions/A/StreamingExtractor
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libamsupport.dylib
   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1BD094C7-B143-384D-964F-5544F8A62F6D
-  Functions: 493
-  Symbols:   1354
+  UUID: 884C4220-9217-391E-9081-2EA37C25716B
+  Functions: 454
+  Symbols:   1199
   CStrings:  0
 
Symbols:
+ GCC_except_table114
+ _MAPreferencesCopyNSStringValue
+ _MAPreferencesCopyValue
+ _MAPreferencesGetAppBooleanValue
+ _MAPreferencesIsInternalAllowed
+ _MAPreferencesIsVerboseLoggingEnabled
+ _STExtractorErrorDomain
+ __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1275
+ __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.479
+ ___assetTypeWithWildcardDisallowedCharacterSet_block_invoke
+ __block_literal_global.1221
+ __block_literal_global.1227
+ __block_literal_global.1262
+ __block_literal_global.1267
+ __block_literal_global.1268
+ __block_literal_global.1273
+ __block_literal_global.1278
+ __block_literal_global.1283
+ __block_literal_global.1288
+ __block_literal_global.1293
+ __block_literal_global.1312
+ __block_literal_global.1405
+ __block_literal_global.1527
+ __block_literal_global.1529
+ __block_literal_global.1534
+ __block_literal_global.1545
+ __block_literal_global.1550
+ __block_literal_global.1572
+ __block_literal_global.1708
+ __block_literal_global.2263
+ __block_literal_global.2940
+ __block_literal_global.2942
+ __block_literal_global.2944
+ __block_literal_global.2946
+ __block_literal_global.2948
+ __block_literal_global.2987
+ _assetTypeWithWildcardDisallowedCharacterSet
+ _doesEnvironmentSupportBackgroundTasks
+ _getStringValue
+ _isAutoCatalogTaskDescriptor
+ _matchPreferenceFromMADefaults
+ _objc_msgSend$commonPrefixWithString:options:
+ _os_variant_is_basesystem
+ _os_variant_uses_ephemeral_storage
+ _stringForTaskDescriptorType
+ assetTypeWithWildcardDisallowedCharacterSet.cold.1
+ assetTypeWithWildcardDisallowedCharacterSet.disallowedSet
+ assetTypeWithWildcardDisallowedCharacterSet.once
- +[MAAssetTypeDescriptor _assetTypeDescriptors]
- +[MAAssetTypeDescriptor _assetTypeDescriptors].cold.1
- +[MAAssetTypeDescriptor _loadDescriptorsFromPath:intoDictionary:]
- +[MAAssetTypeDescriptor _secureAssetTypeDescriptors]
- +[MAAssetTypeDescriptor _secureAssetTypeDescriptors].cold.1
- +[MAAssetTypeDescriptor _typeDescriptorDictionaryForAssetType:typeDescriptors:]
- +[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]
- +[MAAssetTypeDescriptor descriptorForAssetType:]
- +[MAAssetTypeDescriptor typeDescriptorsToDataVault]
- +[MAAssetTypeDescriptor typeDescriptorsToRemoveV1Assets]
- -[MAAssetTypeDescriptor .cxx_destruct]
- -[MAAssetTypeDescriptor assetProperties]
- -[MAAssetTypeDescriptor assetSpecifiers]
- -[MAAssetTypeDescriptor assetType]
- -[MAAssetTypeDescriptor description]
- -[MAAssetTypeDescriptor initWithAssetType:]
- -[MAAssetTypeDescriptor isSecure]
- -[MAAssetTypeDescriptor shouldMakeDataVault]
- -[MAAssetTypeDescriptor shouldRemoveV1Assets]
- GCC_except_table111
- OBJC_IVAR_$_MAAssetTypeDescriptor._assetType
- OBJC_IVAR_$_MAAssetTypeDescriptor._isSecure
- OBJC_IVAR_$_MAAssetTypeDescriptor._typeDescriptor
- _CFPreferencesAppSynchronize
- _CFPreferencesCopyAppValue
- _MAAssetTypeDescriptorKeyAssetSpecifiers
- _MAAssetTypeDescriptorKeyAssetType
- _MAAssetTypeDescriptorKeyMakeDataVault
- _MAAssetTypeDescriptorKeyMobileAssetProperties
- _MAAssetTypeDescriptorKeyRemoveV1Assets
- _MABrainUtilityAllowDownloadedBrain
- _MABrainUtilitySupportsGracefulUngraft
- _MAPreferencesIsInternalAllowed._isAppleInternal
- _MAPreferencesIsInternalAllowed.cold.1
- _MAPreferencesIsInternalAllowed.onceToken
- _MAPreferencesIsVerboseLoggingEnabled._verboseLoggingEnabled
- _MAPreferencesIsVerboseLoggingEnabled.cold.1
- _MAPreferencesIsVerboseLoggingEnabled.onceToken
- _NSURLIsRegularFileKey
- _OBJC_METACLASS_$_MAAssetTypeDescriptor
- _OUTLINED_FUNCTION_2
- __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1182
- __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.416
- __MAPreferencesCopyNSStringValue
- __MAPreferencesCopyValue
- __MAPreferencesGetAppBooleanValue
- __MAPreferencesIsInternalAllowed
- __MAPreferencesIsVerboseLoggingEnabled
- __OBJC_$_CLASS_METHODS_MAAssetTypeDescriptor
- __OBJC_$_INSTANCE_METHODS_MAAssetTypeDescriptor
- __OBJC_$_INSTANCE_VARIABLES_MAAssetTypeDescriptor
- __OBJC_$_PROP_LIST_MAAssetTypeDescriptor
- __OBJC_CLASS_RO_$_MAAssetTypeDescriptor
- __OBJC_METACLASS_RO_$_MAAssetTypeDescriptor
- ___46+[MAAssetTypeDescriptor _assetTypeDescriptors]_block_invoke
- ___52+[MAAssetTypeDescriptor _secureAssetTypeDescriptors]_block_invoke
- ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke
- ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke_2
- ___79+[MAAssetTypeDescriptor _typeDescriptorDictionaryForAssetType:typeDescriptors:]_block_invoke
- ___MAPreferencesIsVerboseLoggingEnabled_block_invoke.cold.1
- ____MAPreferencesCopyValue_block_invoke
- ____MAPreferencesIsInternalAllowed_block_invoke
- ____MAPreferencesIsVerboseLoggingEnabled_block_invoke
- ____preferencesDomainProtectionDispatchQueue_block_invoke
- ___block_descriptor_48_e8_32s40r_e29_v32?08"NSDictionary"16^B24l
- ___block_descriptor_48_e8_32s40r_e5_v8?0l
- ___block_descriptor_48_e8_32s40s_e22_v16?0"NSDictionary"8l
- ___block_descriptor_48_e8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24l
- ___copy_helper_block_e8_32s40s
- __block_literal_global.1128
- __block_literal_global.1134
- __block_literal_global.1153
- __block_literal_global.1172
- __block_literal_global.1174
- __block_literal_global.1178
- __block_literal_global.1183
- __block_literal_global.1188
- __block_literal_global.1193
- __block_literal_global.1198
- __block_literal_global.1217
- __block_literal_global.1310
- __block_literal_global.1384
- __block_literal_global.1386
- __block_literal_global.1435
- __block_literal_global.1437
- __block_literal_global.1442
- __block_literal_global.1453
- __block_literal_global.1458
- __block_literal_global.1480
- __block_literal_global.1618
- __block_literal_global.2173
- __block_literal_global.2821
- __block_literal_global.2823
- __block_literal_global.2825
- __block_literal_global.2827
- __block_literal_global.2829
- __block_literal_global.2868
- __preferencesDomainProtectionDispatchQueue
- _assetTypeDescriptors.assetTypeDescriptors
- _assetTypeDescriptors.onceToken
- _csr_check
- _dispatch_sync
- _kMobileAssetPreferencesAnalyticsClearOnLaunch
- _kMobileAssetPreferencesAnalyticsClientNameTestToolOverride
- _kMobileAssetPreferencesAnalyticsClientNameTestToolPrepend
- _kMobileAssetPreferencesAnalyticsLevelOnLaunch
- _kMobileAssetPreferencesAnalyticsSendImmediate
- _kMobileAssetPreferencesAnalyticsSubmitOnLaunch
- _kMobileAssetPreferencesAutoAssetActivityAggressiveAssetType
- _kMobileAssetPreferencesAutoAssetActivityAggressiveIntervalSecs
- _kMobileAssetPreferencesAutoAssetActivityHeightenedAssetType
- _kMobileAssetPreferencesAutoAssetActivityHeightenedIntervalSecs
- _kMobileAssetPreferencesAutoAssetActivityIntervalSecs
- _kMobileAssetPreferencesAutoAssetActivityTickerSecs
- _kMobileAssetPreferencesAutoAssetAlwaysPromoteStagedAssets
- _kMobileAssetPreferencesAutoAssetAsIfBackground
- _kMobileAssetPreferencesAutoAssetAsIfBootedOSIsBuildVersion
- _kMobileAssetPreferencesAutoAssetAsIfBootedOSIsOSVersion
- _kMobileAssetPreferencesAutoAssetAsIfRamp
- _kMobileAssetPreferencesAutoAssetBeforeFirstDefaultTimeoutSecs
- _kMobileAssetPreferencesAutoAssetBeforeFirstPollSecs
- _kMobileAssetPreferencesAutoAssetConnectorBackoffRetryTimes
- _kMobileAssetPreferencesAutoAssetConnectorInitialWaitSecs
- _kMobileAssetPreferencesAutoAssetConnectorWaitBeforeRetrySecs
- _kMobileAssetPreferencesAutoAssetLogSetCompare
- _kMobileAssetPreferencesAutoAssetLookupCacheAssetSelectorValidSecs
- _kMobileAssetPreferencesAutoAssetLookupCacheSetConfigurationValidSecs
- _kMobileAssetPreferencesAutoAssetMaxStagerDeterminingSecs
- _kMobileAssetPreferencesAutoAssetNoPersistedOverflowLimit
- _kMobileAssetPreferencesAutoAssetObserverIgnoreNetworkStatus
- _kMobileAssetPreferencesAutoAssetPerformanceLoggingEnabled
- _kMobileAssetPreferencesAutoAssetPersistedTableLoggingEnabled
- _kMobileAssetPreferencesAutoAssetPushActivityIntervalSecs
- _kMobileAssetPreferencesAutoAssetScheduledAlwaysNonDiscretionary
- _kMobileAssetPreferencesAutoAssetScheduledAsIfNotInternal
- _kMobileAssetPreferencesAutoAssetScheduledBackupTriggersDisabled
- _kMobileAssetPreferencesAutoAssetScheduledOnlyForAssetTypes
- _kMobileAssetPreferencesAutoAssetSecureSimulateFailureAll
- _kMobileAssetPreferencesAutoAssetSecureSimulateGraftFailure
- _kMobileAssetPreferencesAutoAssetSecureSimulateRequireAll
- _kMobileAssetPreferencesAutoAssetSessionIDBase
- _kMobileAssetPreferencesAutoAssetSimulatedDownloadFailureResult
- _kMobileAssetPreferencesAutoAssetSimulatedStagingLookupFailureResult
- _kMobileAssetPreferencesAutoAssetStagerDetermineLastRequiredTimesOut
- _kMobileAssetPreferencesAutoAssetStagerDeterminePallasResponseFewer
- _kMobileAssetPreferencesAutoAssetStagerDownloadFirstNotInCatalog
- _kMobileAssetPreferencesAutoAssetStagerFilesystemMaxMegabytes
- _kMobileAssetPreferencesAutoAssetStagerInjectAvailableDups
- _kMobileAssetPreferencesAutoAssetStagerInjectAvailableOlderVersions
- _kMobileAssetPreferencesAutoAssetStagingLookupFlipRequiredOptional
- _kMobileAssetPreferencesAutoAssetStartupSimulateFirstBoot
- _kMobileAssetPreferencesAutoAssetSuspendResumeEnabled
- _kMobileAssetPreferencesAutoAssetSuspendResumeForSUSetsOverride
- _kMobileAssetPreferencesAutoAssetSuspendResumeTimeoutCancelOverride
- _kMobileAssetPreferencesAutoAssetSuspendResumeTimeoutEvictOverride
- _kMobileAssetPreferencesAutoHealthReportSetNames
- _kMobileAssetPreferencesAutoStartupHealthReport
- _kMobileAssetPreferencesDefaultNumberOfSecsGC
- _kMobileAssetPreferencesDomain
- _kMobileAssetPreferencesEnableCentralizedCacheDelete
- _kMobileAssetPreferencesEnableVerboseLogging
- _kMobileAssetPreferencesFakeAvailableSpaceInBytesForSpaceCheck
- _kMobileAssetPreferencesFakeDeviceRecoveryMode
- _kMobileAssetPreferencesForceAutoCacheDelete
- _kMobileAssetPreferencesForceBatteryAllowedDownload
- _kMobileAssetPreferencesForceBeforeFirstUnlock
- _kMobileAssetPreferencesForceInProcessDownloads
- _kMobileAssetPreferencesForceNonDiscretionaryDownload
- _kMobileAssetPreferencesGarbageCollectionAlterAssetType
- _kMobileAssetPreferencesGarbageCollectionAlterBehavior
- _kMobileAssetPreferencesGarbageCollectionCurrentTimeDeltaSecs
- _kMobileAssetPreferencesMABrainForceStartupBusy
- _kMobileAssetPreferencesPallasTimeout
- _kMobileAssetPreferencesPreciousNumberOfSecsGC
- _kMobileAssetPreferencesReclaimStatOnlyForAssetTypes
- _kMobileAssetPreferencesSplunkTimeout
- _kMobileAssetPreferencesSupportedFeaturesOverride
- _kMobileAssetPreferencesTestMABrainReplaceAllowed
- _kMobileAssetPreferencesThirdPartyStagingBucketPathComponent
- _kMobileAssetPreferencesThirdPartyStagingPathComponent
- _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
- _objc_msgSend$dictionaryWithContentsOfURL:
- _objc_msgSend$getResourceValue:forKey:error:
- _objc_msgSend$initWithAssetType:
- _objc_msgSend$isSecure
- _objc_msgSend$stringByDeletingPathExtension
- _objc_opt_self
- _objc_retainAutoreleaseReturnValue
- _objc_retainBlock
- _preferencesDomainProtectionDispatchQueue.cold.1
- _preferencesDomainProtectionDispatchQueue.preferencesDomainQueue
- _preferencesDomainProtectionDispatchQueue.preferencesDomainQueueOnce
- _secureAssetTypeDescriptors.onceToken
- _secureAssetTypeDescriptors.secureAssetTypeDescriptors
- _syncPreferences

```
