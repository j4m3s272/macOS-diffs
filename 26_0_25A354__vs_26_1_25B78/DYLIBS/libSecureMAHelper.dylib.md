## libSecureMAHelper.dylib

> `/usr/lib/libSecureMAHelper.dylib`

```diff

-1837.1.1.0.0
-  __TEXT.__text: 0x12654
-  __TEXT.__auth_stubs: 0x8c0
-  __TEXT.__objc_methlist: 0x6d4
-  __TEXT.__const: 0xf0
-  __TEXT.__cstring: 0x26e0
-  __TEXT.__oslogstring: 0x1c62
-  __TEXT.__gcc_except_tab: 0x814
-  __TEXT.__unwind_info: 0x330
-  __TEXT.__objc_classname: 0xea
-  __TEXT.__objc_methname: 0x1381
-  __TEXT.__objc_methtype: 0x461
-  __TEXT.__objc_stubs: 0x1500
-  __DATA_CONST.__got: 0x1d8
-  __DATA_CONST.__const: 0x2c0
-  __DATA_CONST.__objc_classlist: 0x20
+1837.41.1.0.0
+  __TEXT.__text: 0x24514
+  __TEXT.__auth_stubs: 0xbb0
+  __TEXT.__objc_methlist: 0x8cc
+  __TEXT.__const: 0x520
+  __TEXT.__cstring: 0x788a
+  __TEXT.__oslogstring: 0x2f98
+  __TEXT.__gcc_except_tab: 0xc44
+  __TEXT.__unwind_info: 0x600
+  __TEXT.__objc_classname: 0x13e
+  __TEXT.__objc_methname: 0x201d
+  __TEXT.__objc_methtype: 0x571
+  __TEXT.__objc_stubs: 0x2200
+  __DATA_CONST.__got: 0x2b0
+  __DATA_CONST.__const: 0xd98
+  __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x678
+  __DATA_CONST.__objc_selrefs: 0xa00
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__objc_arraydata: 0x18
-  __AUTH_CONST.__auth_got: 0x470
+  __DATA_CONST.__objc_superrefs: 0x38
+  __DATA_CONST.__objc_arraydata: 0x2e8
+  __AUTH_CONST.__auth_got: 0x5e8
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x2d0
-  __AUTH_CONST.__cfstring: 0x2d40
-  __AUTH_CONST.__objc_const: 0x750
-  __AUTH_CONST.__objc_intobj: 0x4f8
-  __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x30
-  __DATA.__data: 0x180
-  __DATA.__bss: 0xc0
+  __AUTH_CONST.__const: 0x750
+  __AUTH_CONST.__cfstring: 0x81c0
+  __AUTH_CONST.__objc_const: 0xb00
+  __AUTH_CONST.__objc_intobj: 0x8d0
+  __AUTH_CONST.__objc_arrayobj: 0xd8
+  __AUTH_CONST.__objc_dictobj: 0x28
+  __AUTH.__objc_data: 0x230
+  __DATA.__objc_ivar: 0x50
+  __DATA.__data: 0x238
+  __DATA.__bss: 0x268
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libauthinstall.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 8AE3CE66-3A0B-3876-9168-EF5EA1B34099
-  Functions: 198
-  Symbols:   793
+  UUID: 83043396-2904-3A07-BED1-C5F35732130B
+  Functions: 504
+  Symbols:   1419
   CStrings:  0
 
Symbols:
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
+ +[SecureMobileAssetBundle clearBootTaskPlist:]
+ +[SecureMobileAssetBundle getBootTaskPlistLock]
+ +[SecureMobileAssetBundle getBootTaskPlistLock].cold.1
+ +[SecureMobileAssetBundle isErrorDueToDeviceBeingLocked:]
+ +[SecureMobileAssetBundle readBootTaskPlist:]
+ +[SecureMobileAssetManifestVerifier sharedInstance]
+ +[SecureMobileAssetManifestVerifier sharedInstance].cold.1
+ -[MAAssetTypeDescriptor .cxx_destruct]
+ -[MAAssetTypeDescriptor assetProperties]
+ -[MAAssetTypeDescriptor assetSpecifiers]
+ -[MAAssetTypeDescriptor assetType]
+ -[MAAssetTypeDescriptor description]
+ -[MAAssetTypeDescriptor initWithAssetType:]
+ -[MAAssetTypeDescriptor isSecure]
+ -[MAAssetTypeDescriptor shouldMakeDataVault]
+ -[MAAssetTypeDescriptor shouldRemoveV1Assets]
+ -[MASecureMobileAssetTypes supportsLoadableTrustCache:]
+ -[SMABundleAccessOptions .cxx_destruct]
+ -[SMABundleAccessOptions flags]
+ -[SMABundleAccessOptions init]
+ -[SMABundleAccessOptions pathsToPurgeOnGraftFailureInEarlyBootTask]
+ -[SMABundleAccessOptions setFlags:]
+ -[SMABundleAccessOptions setPathsToPurgeOnGraftFailureInEarlyBootTask:]
+ -[SecureMAHelper clearBootTaskPlist]
+ -[SecureMAHelper copyBootTaskPlist:]
+ -[SecureMobileAssetBundle _beginAccessWithOptions_nowait:accessMechanismPtr:errorPtr:]
+ -[SecureMobileAssetBundle _manifestDataFromStoredTicket:manifestType:]
+ -[SecureMobileAssetBundle _queryNonceForHandle:domain:digest:error:]
+ -[SecureMobileAssetBundle _storeManifest:manifestType:stage:error:]
+ -[SecureMobileAssetBundle beginAccessWithOptions:accessMechanismPtr:errorPtr:]
+ -[SecureMobileAssetBundle bundleAccessPermitted:]
+ -[SecureMobileAssetBundle endAccessWithOptions:accessMechanismPtr:errorPtr:]
+ -[SecureMobileAssetBundle endAccessWithOptions_nowait:accessMechanismPtr:errorPtr:]
+ -[SecureMobileAssetBundle graftOrMount:graftingError:]
+ -[SecureMobileAssetBundle graftOrMount:graftingError:].cold.1
+ -[SecureMobileAssetBundle loadTrustCache:]
+ -[SecureMobileAssetBundle manifestType]
+ -[SecureMobileAssetBundle manifestVerifier]
+ -[SecureMobileAssetBundle recordAssetGraftStateForEarlyBootTask:options:]
+ -[SecureMobileAssetBundle recordAssetGraftStateForEarlyBootTask:options:].cold.1
+ -[SecureMobileAssetBundle secureMountAuthType]
+ -[SecureMobileAssetBundle setManifestVerifier:]
+ -[SecureMobileAssetBundle typeDescriptor]
+ -[SecureMobileAssetBundle ungraftOrUnmount:ungraftingError:]
+ -[SecureMobileAssetManifestVerifier .cxx_destruct]
+ -[SecureMobileAssetManifestVerifier _logBase64Data:description:]
+ -[SecureMobileAssetManifestVerifier _manifestDigest:]
+ -[SecureMobileAssetManifestVerifier _verifyPlist:manifest:manifestType:result:]
+ -[SecureMobileAssetManifestVerifier cachedManifestVerificationResults]
+ -[SecureMobileAssetManifestVerifier init]
+ -[SecureMobileAssetManifestVerifier setCachedManifestVerificationResults:]
+ -[SecureMobileAssetManifestVerifier verifyManifest:manifestType:]
+ -[SecureMobileAssetManifestVerifier verifyPlist:manifest:manifestType:result:error:]
+ BootSessionUUID.cold.1
+ BootSessionUUID.onceSessionBootUUID
+ BootSessionUUID.stringValue
+ GCC_except_table101
+ GCC_except_table102
+ GCC_except_table103
+ GCC_except_table111
+ GCC_except_table124
+ GCC_except_table19
+ GCC_except_table3
+ GCC_except_table39
+ GCC_except_table4
+ GCC_except_table53
+ GCC_except_table59
+ GCC_except_table63
+ GCC_except_table64
+ GCC_except_table65
+ GCC_except_table68
+ GCC_except_table70
+ GCC_except_table83
+ GCC_except_table86
+ OBJC_IVAR_$_MAAssetTypeDescriptor._assetType
+ OBJC_IVAR_$_MAAssetTypeDescriptor._isSecure
+ OBJC_IVAR_$_MAAssetTypeDescriptor._typeDescriptor
+ OBJC_IVAR_$_SMABundleAccessOptions._flags
+ OBJC_IVAR_$_SMABundleAccessOptions._pathsToPurgeOnGraftFailureInEarlyBootTask
+ OBJC_IVAR_$_SecureMobileAssetBundle._manifestVerifier
+ OBJC_IVAR_$_SecureMobileAssetBundle._typeDescriptor
+ OBJC_IVAR_$_SecureMobileAssetManifestVerifier._cachedManifestVerificationResults
+ _BootSessionUUID
+ _CC_SHA1
+ _CC_SHA1_Final
+ _CC_SHA1_Init
+ _CC_SHA1_Update
+ _CC_SHA256
+ _CC_SHA256_Final
+ _CC_SHA256_Init
+ _CC_SHA256_Update
+ _CC_SHA384
+ _CFArrayGetCount
+ _CFArrayGetCountOfValue
+ _CFArrayGetTypeID
+ _CFArrayGetValueAtIndex
+ _CFDateGetAbsoluteTime
+ _CFDateGetTypeID
+ _CFDictionaryGetCount
+ _CFDictionaryGetKeysAndValues
+ _CFDictionaryGetTypeID
+ _CFDictionaryGetValue
+ _CFNumberGetValue
+ _CFStringGetCString
+ _CFStringGetLength
+ _CFStringGetMaximumSizeForEncoding
+ _MAAssetTypeDescriptorKeyAssetSpecifiers
+ _MAAssetTypeDescriptorKeyAssetType
+ _MAAssetTypeDescriptorKeyMakeDataVault
+ _MAAssetTypeDescriptorKeyMobileAssetProperties
+ _MAAssetTypeDescriptorKeyRemoveV1Assets
+ _MAError
+ _MAErrorForCancelDownloadResultWithUnderlying
+ _MAErrorForDownloadResultWithUnderlying
+ _MAErrorWithUnderlying
+ _MAErrorWithUnderlyingAndString
+ _MAErrorWithUnderlyingUserInfoAndString
+ _MAMeasurementHashAlgorithmSHA1
+ _MAPreferencesIsVerboseLoggingEnabled._verboseLoggingEnabled
+ _MAPreferencesIsVerboseLoggingEnabled.cold.1
+ _MAPreferencesIsVerboseLoggingEnabled.onceToken
+ _MKBDeviceLockAssertion
+ _NSFilePathErrorKey
+ _NSKeyedArchiveRootObjectKey
+ _NSLocalizedDescriptionKey
+ _NSURLErrorDomain
+ _NSURLIsRegularFileKey
+ _OBJC_CLASS_$_MAAssetTypeDescriptor
+ _OBJC_CLASS_$_NSCalendar
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSConstantDictionary
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSDateComponents
+ _OBJC_CLASS_$_NSDateFormatter
+ _OBJC_CLASS_$_NSKeyedUnarchiver
+ _OBJC_CLASS_$_NSLocale
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_NSMutableString
+ _OBJC_CLASS_$_NSPredicate
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_CLASS_$_SMABundleAccessOptions
+ _OBJC_CLASS_$_SUCoreDevice
+ _OBJC_CLASS_$_SecureMobileAssetManifestVerifier
+ _OBJC_METACLASS_$_MAAssetTypeDescriptor
+ _OBJC_METACLASS_$_SMABundleAccessOptions
+ _OBJC_METACLASS_$_SecureMobileAssetManifestVerifier
+ __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1264
+ __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.407
+ __MABufferToHexString
+ __MAPreferencesIsVerboseLoggingEnabled
+ __MobileAssetHashAssetData
+ __MobileAssetHashAssetDataNoLegacy
+ __MobileAssetHashAssetDataOptCompatibility
+ __OBJC_$_CLASS_METHODS_MAAssetTypeDescriptor
+ __OBJC_$_CLASS_METHODS_SecureMobileAssetManifestVerifier
+ __OBJC_$_INSTANCE_METHODS_MAAssetTypeDescriptor
+ __OBJC_$_INSTANCE_METHODS_SMABundleAccessOptions
+ __OBJC_$_INSTANCE_METHODS_SecureMobileAssetManifestVerifier
+ __OBJC_$_INSTANCE_VARIABLES_MAAssetTypeDescriptor
+ __OBJC_$_INSTANCE_VARIABLES_SMABundleAccessOptions
+ __OBJC_$_INSTANCE_VARIABLES_SecureMobileAssetManifestVerifier
+ __OBJC_$_PROP_LIST_MAAssetTypeDescriptor
+ __OBJC_$_PROP_LIST_SMABundleAccessOptions
+ __OBJC_$_PROP_LIST_SecureMobileAssetManifestVerifier
+ __OBJC_CLASS_RO_$_MAAssetTypeDescriptor
+ __OBJC_CLASS_RO_$_SMABundleAccessOptions
+ __OBJC_CLASS_RO_$_SecureMobileAssetManifestVerifier
+ __OBJC_METACLASS_RO_$_MAAssetTypeDescriptor
+ __OBJC_METACLASS_RO_$_SMABundleAccessOptions
+ __OBJC_METACLASS_RO_$_SecureMobileAssetManifestVerifier
+ ___46+[MAAssetTypeDescriptor _assetTypeDescriptors]_block_invoke
+ ___47+[SecureMobileAssetBundle getBootTaskPlistLock]_block_invoke
+ ___51+[SecureMobileAssetManifestVerifier sharedInstance]_block_invoke
+ ___52+[MAAssetTypeDescriptor _secureAssetTypeDescriptors]_block_invoke
+ ___54-[SecureMAHelper graftSecureAssetsFromLastBootSession]_block_invoke
+ ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke
+ ___60+[MAAssetTypeDescriptor _typeDescriptorsMatchingBooleanKey:]_block_invoke_2
+ ___79+[MAAssetTypeDescriptor _typeDescriptorDictionaryForAssetType:typeDescriptors:]_block_invoke
+ ___BootSessionUUID_block_invoke
+ ___MAPreferencesIsVerboseLoggingEnabled_block_invoke.cold.1
+ ___NSArray0__struct
+ ____MAPreferencesIsVerboseLoggingEnabled_block_invoke
+ ___assetIdDisallowedCharacterSet_block_invoke
+ ___assetTypeDisallowedCharacterSet_block_invoke
+ ___attributesInAssetIdWithUnderscore_block_invoke
+ ___attributesInDownloadContent_block_invoke
+ ___attributesInDownloadPolicy_block_invoke
+ ___attributesInDownloadUrl_block_invoke
+ ___attributesInPallasDynamicAssetId_block_invoke
+ ___block_descriptor_160_e8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r_e25_B24?08"NSDictionary"16l
+ ___block_descriptor_48_e8_32s40r_e29_v32?08"NSDictionary"16^B24l
+ ___block_descriptor_48_e8_32s40r_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___block_descriptor_48_e8_32s40s_e22_v16?0"NSDictionary"8l
+ ___block_descriptor_48_e8_32s40s_e39_v32?0"NSString"8"NSDictionary"16^B24l
+ ___copy_helper_block_e8_32s40s
+ ___copy_helper_block_e8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r96r104r112r120r128r136r144r152r
+ ___filterPMV_block_invoke
+ ___getPreallocatedSpaceAllowedTypes_block_invoke
+ ___getSoftwareUpdateBrainTypes_block_invoke
+ ___getSoftwareUpdateTypes_block_invoke
+ ___getSupportedAnalyticsEventFields_block_invoke
+ ___isSSONeededForURL_block_invoke
+ ___plistDecodeClasses_block_invoke
+ ___plistMutableDecodeClasses_block_invoke
+ ___purposeDisallowedCharacterSet_block_invoke
+ ___purposeIgnoredCharacterSet_block_invoke
+ ___suAssetTypes_block_invoke
+ ___supportedAssetFormatsArray_block_invoke
+ ___supportedAssetFormats_block_invoke
+ ___tokenFileDisallowedCharacterSet_block_invoke
+ ___urlSupportsAuthenticatedPallas_block_invoke
+ ___usingCentralizedCachedelete_block_invoke
+ __block_literal_global.1119
+ __block_literal_global.1125
+ __block_literal_global.1144
+ __block_literal_global.1163
+ __block_literal_global.1169
+ __block_literal_global.1174
+ __block_literal_global.1179
+ __block_literal_global.1184
+ __block_literal_global.1189
+ __block_literal_global.1208
+ __block_literal_global.1249
+ __block_literal_global.1259
+ __block_literal_global.1301
+ __block_literal_global.1375
+ __block_literal_global.1377
+ __block_literal_global.1426
+ __block_literal_global.1428
+ __block_literal_global.1433
+ __block_literal_global.1444
+ __block_literal_global.1449
+ __block_literal_global.1471
+ __block_literal_global.1727
+ __block_literal_global.2304
+ __block_literal_global.2812
+ __block_literal_global.2814
+ __block_literal_global.2816
+ __block_literal_global.2818
+ __block_literal_global.2820
+ __block_literal_global.2859
+ __block_literal_global.419
+ __hashCFArray
+ __hashCFDictionary
+ __hashCFNumber
+ __hashCFString
+ __hashCFType
+ __image4_trust_evaluation_preflight
+ __manifest_trust_callback
+ __query_nonce_callback
+ _abort
+ _allocStringForBytes
+ _amfi_load_trust_cache
+ _applyCatalogTransforms
+ _assembleTaskDescriptorWithPurpose
+ _assembleTaskDescriptorWithPurposeAndAutoAssetJobID
+ _assetIdDisallowedCharacterSet
+ _assetPathDirectory
+ _assetTypeDescriptors.assetTypeDescriptors
+ _assetTypeDescriptors.onceToken
+ _assetTypeDisallowedCharacterSet
+ _assetTypeFromAssetDirectory
+ _assetTypeFromNormalized
+ _attributesInAssetIdWithUnderscore
+ _attributesInDownloadContent
+ _attributesInDownloadPolicy
+ _attributesInDownloadUrl
+ _attributesInPallasDynamicAssetId
+ _cacheDeleteLevelForPolicyValue
+ _calculateTimeout
+ _categoryAssessDiffAndMask
+ _categoryClean
+ _categoryCompoundName
+ _categoryIntersection
+ _categoryInverse
+ _categoryRemoveLatter
+ _categorySimpleName
+ _categoryUnion
+ _categoryUnion3
+ _categoryXor
+ _convertGarbageCollectionOperationToString
+ _dateAfterTimeTravel
+ _deepMergeDictionaries
+ _determineUnarchiveSizeFromAttributes
+ _determineUnarchiveSizeFromMessage
+ _deviceOSBuildVersion
+ _disassembleTaskDescriptor
+ _downloadResultForFailureGivenPreliminaryAndFurtherInformation
+ _downloadResultForNetworkFailure
+ _downloadTypeForTaskDescriptor
+ _enableDirStatsForDirectory
+ _ensureAndIncrementNumberAtKey
+ _errorStringForMACancelDownloadResult
+ _errorStringForMADownloadResult
+ _errorStringForMAPurgeResult
+ _errorStringForMAQueryResult
+ _errorStringForPurgeResult
+ _fcntl
+ _filterPMV
+ _fsync
+ _getAssetDirectoryName
+ _getAssetIdFromDict
+ _getAssetTypeFromTaskDescriptor
+ _getAutoAssetJobIDFromTaskDescriptor
+ _getAutoLocalUrlFromTypeAndIdGivenDefaultRepoWithPurpose
+ _getAutoLocalUrlFromTypeGivenDefaultRepoWithPurpose
+ _getHashFromAssetIdAttributes
+ _getHashFromAttributesInSet
+ _getHashFromNonAssetIdAttributes
+ _getIsKnoxSupportedFromPallasURL
+ _getLocalUrlFromTypeAndIdGivenDefaultRepo
+ _getLocalUrlFromTypeAndIdGivenDefaultRepoWithPurpose
+ _getObjectFromMessage
+ _getObjectFromMessageLogIfDesired
+ _getObjectFromMessageWithFailureReason
+ _getPathToAsset
+ _getPathToAssetWithPurpose
+ _getPathToPmvFile
+ _getPlistArray
+ _getPlistData
+ _getPlistDictionary
+ _getPlistEntryOfClass
+ _getPlistNumber
+ _getPlistNumberAsBool
+ _getPlistString
+ _getPreallocatedSpaceAllowedTypes
+ _getPreferenceLong
+ _getPurposeFromTaskDescriptor
+ _getRepositoryPath
+ _getSoftwareUpdateBrainTypes
+ _getSoftwareUpdateTypes
+ _getSupportedAnalyticsEventFields
+ _hashCFString.cold.1
+ _hashCFString.cold.2
+ _hashCFString.cold.3
+ _hashCFType.cold.1
+ _image4_environment_copy_nonce_digest
+ _image4_environment_set_callbacks
+ _image4_environment_set_nonce_domain
+ _image4_trust_destroy
+ _image4_trust_evaluate
+ _image4_trust_new
+ _image4_trust_set_payload
+ _isAssetTaskDescriptor
+ _isAttributePartOfAssetIdHash
+ _isBuildAlignedType
+ _isCancelDownloadResultFailure
+ _isCatalogTaskDescriptor
+ _isCategoryAllKnown
+ _isCategoryAnyIn
+ _isCategoryClean
+ _isCategoryIn
+ _isCategoryNone
+ _isCategorySame
+ _isCategorySameExcepting
+ _isDirStatsEnabledForDirectory
+ _isDisallowedFromContentCaching
+ _isDownloadResultFailure
+ _isDownloadResultGeneric
+ _isDownloadResultSSO
+ _isDownloadResultSuggestingCheckClient
+ _isDownloadResultSuggestingCheckClockAndCerts
+ _isDownloadResultSuggestingCheckConfiguration
+ _isDownloadResultSuggestingCheckFilesystemState
+ _isDownloadResultSuggestingCheckNetwork
+ _isDownloadResultSuggestingCheckServer
+ _isDownloadResultSuggestingCheckSpaceNeeded
+ _isDownloadResultSuggestingCheckTimeoutConditions
+ _isDownloadResultSuggestingRequeryIsHelpful
+ _isDownloadResultSuggestingRetryWithBackoff
+ _isDownloadResultSuggestingTimeoutWithDetail
+ _isDownloadResultSuggestingTryAgainLater
+ _isDownloadResultSuggestingUsable
+ _isPallasNoBuildVersionMatchFound
+ _isPallasNoPMVMatchFound
+ _isPlistArray
+ _isPlistDictionary
+ _isPmvTaskDescriptor
+ _isPreallocateSpaceAllowedType
+ _isQueryResultFailure
+ _isReboot
+ _isSSONeededForURL
+ _isSoftwareUpdateBrainType
+ _isSoftwareUpdateType
+ _isSupportedMAAnalyticsEventFieldName
+ _isSystemAppType
+ _isTypeDescriptorOfType
+ _isUserInteractionAllowedType
+ _isValidPlistObject
+ _isWellFormedAssetId
+ _isWellFormedAssetType
+ _isWellFormedNormalizedAssetType
+ _isWellFormedPurpose
+ _isWellFormedSystemBuildId
+ _isWellFormedTokenFileName
+ _kMADiffCategoryName_All
+ _kMADiffCategoryName_AnyAttribute
+ _kMADiffCategoryName_AssetId
+ _kMADiffCategoryName_AssetIdAttributes
+ _kMADiffCategoryName_AssetType
+ _kMADiffCategoryName_DownloadContent
+ _kMADiffCategoryName_DownloadPolicy
+ _kMADiffCategoryName_DownloadUrl
+ _kMADiffCategoryName_NonAssetId
+ _kMADiffCategoryName_None
+ _kMADiffCategoryName_PallasDynamicAssetId
+ _kMADiffCategoryName_Some
+ _kMADiffCategoryName_Unknown
+ _kMADiffCategory_BaseCount
+ _kMADiffCategory_Bases
+ _kMobileAssetPreferencesAutoAssetSecureSimulateGraftFailure
+ _kMobileAssetPreferencesFakeDeviceOSBuildVersion
+ _malloc_type_malloc
+ _mapMABrainErrorIndications
+ _mapV2ErrorIndications
+ _markAssetPurgeable
+ _markItemPurgeableWithFlagsAndStartTime
+ _markItemPurgeableWithUrgencyAndGarbageCollectionPolicy
+ _markLockedAssetPurgeable
+ _markPreciousAssetPurgeable
+ _markPreciousLockedAssetPurgeable
+ _memcpy
+ _mergeDictionaries
+ _normalizePurpose
+ _normalizePurposeFromUtf8
+ _normalizedAssetType
+ _objc_msgSend$URLByAppendingPathComponent:
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$_beginAccessWithOptions_nowait:accessMechanismPtr:errorPtr:
+ _objc_msgSend$_logBase64Data:description:
+ _objc_msgSend$_manifestDataFromStoredTicket:manifestType:
+ _objc_msgSend$_manifestDigest:
+ _objc_msgSend$_queryNonceForHandle:domain:digest:error:
+ _objc_msgSend$_storeManifest:manifestType:stage:error:
+ _objc_msgSend$_verifyPlist:manifest:manifestType:result:
+ _objc_msgSend$addObjectsFromArray:
+ _objc_msgSend$allKeys
+ _objc_msgSend$allObjects
+ _objc_msgSend$appendFormat:
+ _objc_msgSend$appendString:
+ _objc_msgSend$base64EncodedStringWithOptions:
+ _objc_msgSend$beginAccessWithOptions:accessMechanismPtr:errorPtr:
+ _objc_msgSend$buildVersion
+ _objc_msgSend$bundleAccessPermitted:
+ _objc_msgSend$cachedManifestVerificationResults
+ _objc_msgSend$characterSetWithCharactersInString:
+ _objc_msgSend$clearBootTaskPlist
+ _objc_msgSend$clearBootTaskPlist:
+ _objc_msgSend$code
+ _objc_msgSend$compare:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$containsString:
+ _objc_msgSend$contentsOfDirectoryAtURL:includingPropertiesForKeys:options:error:
+ _objc_msgSend$copy
+ _objc_msgSend$copyBootTaskPlist:
+ _objc_msgSend$currentCalendar
+ _objc_msgSend$currentTotalWritten
+ _objc_msgSend$dataWithContentsOfURL:options:error:
+ _objc_msgSend$dateByAddingComponents:toDate:options:
+ _objc_msgSend$dateFromString:
+ _objc_msgSend$decodeObjectOfClasses:forKey:
+ _objc_msgSend$descriptorForAssetType:
+ _objc_msgSend$dictionaryWithCapacity:
+ _objc_msgSend$dictionaryWithContentsOfURL:
+ _objc_msgSend$domain
+ _objc_msgSend$endAccessWithOptions:accessMechanismPtr:errorPtr:
+ _objc_msgSend$endAccessWithOptions_nowait:accessMechanismPtr:errorPtr:
+ _objc_msgSend$enumerateKeysAndObjectsUsingBlock:
+ _objc_msgSend$filterUsingPredicate:
+ _objc_msgSend$finishDecoding
+ _objc_msgSend$flags
+ _objc_msgSend$getBootTaskPlistLock
+ _objc_msgSend$getResourceValue:forKey:error:
+ _objc_msgSend$graftOrMount:graftingError:
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$host
+ _objc_msgSend$initForReadingFromData:error:
+ _objc_msgSend$initWithArray:
+ _objc_msgSend$initWithAssetType:
+ _objc_msgSend$initWithBase64EncodedString:options:
+ _objc_msgSend$initWithBytesNoCopy:length:encoding:freeWhenDone:
+ _objc_msgSend$initWithCapacity:
+ _objc_msgSend$initWithFormat:
+ _objc_msgSend$initWithFormat:arguments:
+ _objc_msgSend$initWithLocaleIdentifier:
+ _objc_msgSend$initWithLong:
+ _objc_msgSend$initWithString:
+ _objc_msgSend$insertObject:atIndex:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$isSecure
+ _objc_msgSend$keyEnumerator
+ _objc_msgSend$loadTrustCache:
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$longLongValue
+ _objc_msgSend$longValue
+ _objc_msgSend$lowercaseString
+ _objc_msgSend$manifestType
+ _objc_msgSend$manifestVerifier
+ _objc_msgSend$mutableCopy
+ _objc_msgSend$numNoLongerStalled
+ _objc_msgSend$numStalled
+ _objc_msgSend$pathComponents
+ _objc_msgSend$pathExtension
+ _objc_msgSend$pathWithComponents:
+ _objc_msgSend$pathsToPurgeOnGraftFailureInEarlyBootTask
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$rangeOfCharacterFromSet:
+ _objc_msgSend$rangeOfString:
+ _objc_msgSend$readBootTaskPlist:
+ _objc_msgSend$recordAssetGraftStateForEarlyBootTask:options:
+ _objc_msgSend$replaceOccurrencesOfString:withString:options:range:
+ _objc_msgSend$scheme
+ _objc_msgSend$secureMountAuthType
+ _objc_msgSend$set
+ _objc_msgSend$setByAddingObjectsFromSet:
+ _objc_msgSend$setDateFormat:
+ _objc_msgSend$setDay:
+ _objc_msgSend$setFlags:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$setPathsToPurgeOnGraftFailureInEarlyBootTask:
+ _objc_msgSend$setTimeZone:
+ _objc_msgSend$setValue:forKey:
+ _objc_msgSend$sharedDevice
+ _objc_msgSend$storeManifest:manifestType:infoPlist:stage:error:
+ _objc_msgSend$string
+ _objc_msgSend$stringByDeletingPathExtension
+ _objc_msgSend$stringByTrimmingCharactersInSet:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$stringIsEqual:to:
+ _objc_msgSend$stringWithCapacity:
+ _objc_msgSend$stringWithContentsOfFile:encoding:error:
+ _objc_msgSend$stringWithString:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$supportsLoadableTrustCache:
+ _objc_msgSend$timeZoneWithAbbreviation:
+ _objc_msgSend$trustCachePath
+ _objc_msgSend$ungraftOrUnmount:ungraftingError:
+ _objc_msgSend$userInfo
+ _objc_msgSend$verifyManifest:manifestType:
+ _objc_msgSend$verifyPlist:manifest:manifestType:result:error:
+ _objc_msgSend$whitespaceAndNewlineCharacterSet
+ _objc_msgSend$writeToFile:atomically:
+ _objc_msgSend$writeToFile:atomically:encoding:error:
+ _objc_opt_self
+ _objc_retainBlock
+ _plistDecodeClasses
+ _plistMutableDecodeClasses
+ _purposeDirectoryName
+ _purposeDisallowedCharacterSet
+ _purposeIgnoredCharacterSet
+ _removefile
+ _rename
+ _runningInDeviceRecoveryEnvironment
+ _safeAtomicWriteToPath
+ _secureAssetTypeDescriptors.onceToken
+ _secureAssetTypeDescriptors.secureAssetTypeDescriptors
+ _sendClientResponse
+ _sendReply
+ _simplifySetIdentifier
+ _snprintf
+ _stringForAnalyticsReportingLevel
+ _stringForCacheDeleteUrgency
+ _stringForMAAssetState
+ _stringForMACancelDownloadResult
+ _stringForMADownloadResult
+ _stringForMAOperationResult
+ _stringForMAPurgeResult
+ _stringForMAQueryResult
+ _stringForMAQueryReturnTypes
+ _stringForMAXpcCommand
+ _stringForMAXpcError
+ _stringForSecureMABundleCommand
+ _stringForSecureOperation
+ _stringWithoutNewlines
+ _strtoll
+ _suAssetTypes
+ _supportedAssetFormats
+ _supportedAssetFormatsArray
+ _sysctlbyname
+ _tokenFileDisallowedCharacterSet
+ _urlSupportsAuthenticatedPallas
+ _usingCentralizedCachedelete
+ _write
+ _xpcRequestFieldsOptional
+ _xpcRequestFieldsRequired
+ _xpc_connection_send_message
+ _xpc_dictionary_create_reply
+ _xpc_dictionary_get_data
+ _xpc_dictionary_get_double
+ _xpc_dictionary_get_string
+ _xpc_dictionary_set_int64
+ assetIdDisallowedCharacterSet.cold.1
+ assetIdDisallowedCharacterSet.disallowedSet
+ assetIdDisallowedCharacterSet.once
+ assetTypeDisallowedCharacterSet.cold.1
+ assetTypeDisallowedCharacterSet.disallowedSet
+ assetTypeDisallowedCharacterSet.once
+ attributesInAssetIdWithUnderscore._underscoreAssetIdAttributes
+ attributesInAssetIdWithUnderscore.cold.1
+ attributesInAssetIdWithUnderscore.once
+ attributesInDownloadContent._downloadContentAttributes
+ attributesInDownloadContent.cold.1
+ attributesInDownloadContent.once
+ attributesInDownloadPolicy._downloadPolicyAttributes
+ attributesInDownloadPolicy.cold.1
+ attributesInDownloadPolicy.once
+ attributesInDownloadUrl._downloadUrlAttributes
+ attributesInDownloadUrl.cold.1
+ attributesInDownloadUrl.once
+ attributesInPallasDynamicAssetId._pallasDynamicAssetIdAttributes
+ attributesInPallasDynamicAssetId.cold.1
+ attributesInPallasDynamicAssetId.once
+ getBootTaskPlistLock.lock
+ getBootTaskPlistLock.onceToken
+ getPreallocatedSpaceAllowedTypes.allowedAssetTypes
+ getPreallocatedSpaceAllowedTypes.allowedTypesOnce
+ getPreallocatedSpaceAllowedTypes.cold.1
+ getSoftwareUpdateBrainTypes.cold.1
+ getSoftwareUpdateBrainTypes.softwareUpdateBrainAssetTypes
+ getSoftwareUpdateBrainTypes.softwareUpdateBrainTypesOnce
+ getSoftwareUpdateTypes.cold.1
+ getSoftwareUpdateTypes.softwareUpdateAssetTypes
+ getSoftwareUpdateTypes.softwareUpdateTypesOnce
+ getSupportedAnalyticsEventFields.cold.1
+ getSupportedAnalyticsEventFields.supportedAnalyticsEventsFields
+ getSupportedAnalyticsEventFields.supportedAnalyticsEventsFieldsOnce
+ isSSONeededForURL.cold.1
+ isSSONeededForURL.domainsNeedingSSO
+ isSSONeededForURL.domainsNeedingSSODispatchOnce
+ plistDecodeClasses._plistDecodeClasses
+ plistDecodeClasses.cold.1
+ plistDecodeClasses.once
+ plistMutableDecodeClasses._plistDecodeClasses
+ plistMutableDecodeClasses.cold.1
+ plistMutableDecodeClasses.once
+ purposeDisallowedCharacterSet.cold.1
+ purposeDisallowedCharacterSet.disallowedSet
+ purposeDisallowedCharacterSet.once
+ purposeIgnoredCharacterSet.cold.1
+ purposeIgnoredCharacterSet.ignoredSet
+ purposeIgnoredCharacterSet.once
+ suAssetTypes.cold.1
+ suAssetTypes.once
+ suAssetTypes.suAssetTypes
+ supportedAssetFormats.cold.1
+ supportedAssetFormats.compressionTypes
+ supportedAssetFormats.onceToken
+ supportedAssetFormatsArray.__orderedCompressionTypes
+ supportedAssetFormatsArray.cold.1
+ supportedAssetFormatsArray.orderedOnceToken
+ tokenFileDisallowedCharacterSet.cold.1
+ tokenFileDisallowedCharacterSet.disallowedSet
+ tokenFileDisallowedCharacterSet.once
+ urlSupportsAuthenticatedPallas.cold.1
+ urlSupportsAuthenticatedPallas.domainsSupportingAuthenticatedPallas
+ urlSupportsAuthenticatedPallas.domainsSupportingAuthenticatedPallasDispatchOnce
+ usingCentralizedCachedelete.cold.1
+ usingCentralizedCachedelete.onceToken
- +[SecureMobileAssetBundle clearGraftList:]
- +[SecureMobileAssetBundle copyGraftList:]
- +[SecureMobileAssetBundle getGraftListLock]
- +[SecureMobileAssetBundle getGraftListLock].cold.1
- -[SecureMAHelper clearGraftList]
- -[SecureMAHelper copyGraftList:]
- -[SecureMobileAssetBundle _manifestDataFromFullyFormedTicket:]
- -[SecureMobileAssetBundle _storeManifest:stage:error:]
- -[SecureMobileAssetBundle beginAccess:error:]
- -[SecureMobileAssetBundle beginAccess_nowait:error:]
- -[SecureMobileAssetBundle endAccess:error:]
- -[SecureMobileAssetBundle endAccess_nowait:error:]
- -[SecureMobileAssetBundle graftOrMount:]
- -[SecureMobileAssetBundle graftOrMount:].cold.1
- -[SecureMobileAssetBundle recordAssetGraftStateForEarlyBootTask:]
- -[SecureMobileAssetBundle ungraftOrUnmount:]
- GCC_except_table109
- GCC_except_table32
- GCC_except_table40
- GCC_except_table50
- GCC_except_table51
- GCC_except_table54
- GCC_except_table55
- GCC_except_table56
- GCC_except_table7
- GCC_except_table73
- GCC_except_table76
- GCC_except_table89
- GCC_except_table90
- GCC_except_table91
- __66-[SecureMobileAssetBundle personalize:completionQueue:completion:]_block_invoke.1217
- __MABrainUtilityScheduleDeviceUnlockAction_block_invoke.404
- ___43+[SecureMobileAssetBundle getGraftListLock]_block_invoke
- __block_literal_global.1204
- __block_literal_global.1212
- __block_literal_global.1345
- __block_literal_global.1609
- __block_literal_global.2069
- __block_literal_global.416
- _objc_msgSend$_manifestDataFromFullyFormedTicket:
- _objc_msgSend$_storeManifest:stage:error:
- _objc_msgSend$beginAccess:error:
- _objc_msgSend$beginAccess_nowait:error:
- _objc_msgSend$clearGraftList
- _objc_msgSend$clearGraftList:
- _objc_msgSend$copyGraftList:
- _objc_msgSend$endAccess:error:
- _objc_msgSend$endAccess_nowait:error:
- _objc_msgSend$getGraftListLock
- _objc_msgSend$graftOrMount:
- _objc_msgSend$initWithContentsOfURL:error:
- _objc_msgSend$recordAssetGraftStateForEarlyBootTask:
- _objc_msgSend$ungraftOrUnmount:
- _objc_msgSend$writeToURL:error:
- getGraftListLock.lock
- getGraftListLock.onceToken

```
