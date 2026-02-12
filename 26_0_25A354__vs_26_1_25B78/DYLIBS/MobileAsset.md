## MobileAsset

> `/System/Library/PrivateFrameworks/MobileAsset.framework/Versions/A/MobileAsset`

```diff

-1837.1.1.0.0
-  __TEXT.__text: 0x8efe4
+1837.41.1.0.0
+  __TEXT.__text: 0x92370
   __TEXT.__auth_stubs: 0x7a0
-  __TEXT.__objc_methlist: 0x6294
+  __TEXT.__objc_methlist: 0x68ec
   __TEXT.__const: 0x288
-  __TEXT.__cstring: 0x102e9
-  __TEXT.__oslogstring: 0xa375
-  __TEXT.__gcc_except_tab: 0x13b8
-  __TEXT.__unwind_info: 0x1bb0
-  __TEXT.__objc_classname: 0x884
-  __TEXT.__objc_methname: 0x14d99
-  __TEXT.__objc_methtype: 0x1788
-  __TEXT.__objc_stubs: 0x80a0
-  __DATA_CONST.__got: 0x400
-  __DATA_CONST.__const: 0xca8
-  __DATA_CONST.__objc_classlist: 0x250
+  __TEXT.__cstring: 0x11880
+  __TEXT.__oslogstring: 0xa530
+  __TEXT.__gcc_except_tab: 0x13d0
+  __TEXT.__unwind_info: 0x1bf0
+  __TEXT.__objc_classname: 0x8ad
+  __TEXT.__objc_methname: 0x1702a
+  __TEXT.__objc_methtype: 0x17b2
+  __TEXT.__objc_stubs: 0x88a0
+  __DATA_CONST.__got: 0x408
+  __DATA_CONST.__const: 0xcd0
+  __DATA_CONST.__objc_classlist: 0x258
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3078
+  __DATA_CONST.__objc_selrefs: 0x3470
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x220
-  __DATA_CONST.__objc_arraydata: 0x300
+  __DATA_CONST.__objc_superrefs: 0x228
+  __DATA_CONST.__objc_arraydata: 0x2f8
   __AUTH_CONST.__auth_got: 0x3e0
-  __AUTH_CONST.__const: 0x1d60
-  __AUTH_CONST.__cfstring: 0xd9a0
-  __AUTH_CONST.__objc_const: 0x97d0
+  __AUTH_CONST.__const: 0x1d90
+  __AUTH_CONST.__cfstring: 0xe500
+  __AUTH_CONST.__objc_const: 0xa3e0
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_intobj: 0x288
-  __AUTH.__objc_data: 0x960
-  __DATA.__objc_ivar: 0x7e4
+  __AUTH.__objc_data: 0x9b0
+  __DATA.__objc_ivar: 0x8d4
   __DATA.__data: 0x358
-  __DATA.__bss: 0x138
+  __DATA.__bss: 0x130
   __DATA_DIRTY.__objc_data: 0xdc0
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x210
+  __DATA_DIRTY.__bss: 0x218
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: BDF01F48-29BE-324B-A95D-30CB9A851AF1
-  Functions: 2806
-  Symbols:   5685
+  UUID: A0E445DB-E0C0-3D87-8A2D-1E77CCFBAF1D
+  Functions: 2944
+  Symbols:   5963
   CStrings:  0
 
Symbols:
+ +[MAAutoAssetControl stagerOverview:]
+ +[MAAutoAssetControlStagerInformation previousOTASituationName:]
+ +[MAAutoAssetControlStagerInformation supportsSecureCoding]
+ -[MAAutoAssetControl _failedControlStagerOverview:withErrorCode:withResponseError:description:isSynchronous:completion:]
+ -[MAAutoAssetControl _stagerOverview:limitedToAssetTypes:isSynchronous:completion:]
+ -[MAAutoAssetControl _successControlStagerOverview:withStagerInformation:isSynchronous:completion:]
+ -[MAAutoAssetControlStagerInformation .cxx_destruct]
+ -[MAAutoAssetControlStagerInformation activeTargetAvailableForStagingOptionalCount]
+ -[MAAutoAssetControlStagerInformation activeTargetAvailableForStagingRequiredCount]
+ -[MAAutoAssetControlStagerInformation activeTargetCandidateSetConfigurationsOptionalCount]
+ -[MAAutoAssetControlStagerInformation activeTargetCandidateSetConfigurationsRequiredCount]
+ -[MAAutoAssetControlStagerInformation activeTargetCandidatesForStagingOptionalCount]
+ -[MAAutoAssetControlStagerInformation activeTargetCandidatesForStagingRequiredCount]
+ -[MAAutoAssetControlStagerInformation activeTargetOTASituation]
+ -[MAAutoAssetControlStagerInformation alwaysPromoteStagedAssets]
+ -[MAAutoAssetControlStagerInformation assetTargetBuildVersion]
+ -[MAAutoAssetControlStagerInformation assetTargetOSVersion]
+ -[MAAutoAssetControlStagerInformation assetTargetRestoreVersion]
+ -[MAAutoAssetControlStagerInformation assetTargetTrainName]
+ -[MAAutoAssetControlStagerInformation availableForStagingCount]
+ -[MAAutoAssetControlStagerInformation awaitingStagingAttemptCount]
+ -[MAAutoAssetControlStagerInformation baseForStagingDescriptorsCount]
+ -[MAAutoAssetControlStagerInformation candidateSetConfigurationsCount]
+ -[MAAutoAssetControlStagerInformation candidatesForStagingCount]
+ -[MAAutoAssetControlStagerInformation currentStagedLastWrittenBytes]
+ -[MAAutoAssetControlStagerInformation currentStagedRemainingBytes]
+ -[MAAutoAssetControlStagerInformation description]
+ -[MAAutoAssetControlStagerInformation determiningBySelectorCount]
+ -[MAAutoAssetControlStagerInformation eliminationSelectorsAcknowledgedCount]
+ -[MAAutoAssetControlStagerInformation eliminationSelectorsCount]
+ -[MAAutoAssetControlStagerInformation eliminationSetConfigurationCurrentJob]
+ -[MAAutoAssetControlStagerInformation encodeWithCoder:]
+ -[MAAutoAssetControlStagerInformation initWithCoder:]
+ -[MAAutoAssetControlStagerInformation init]
+ -[MAAutoAssetControlStagerInformation loadPersistedPostponed]
+ -[MAAutoAssetControlStagerInformation optionalAssetSizeAllowed]
+ -[MAAutoAssetControlStagerInformation otherTargetAvailableForStagingOptionalCount]
+ -[MAAutoAssetControlStagerInformation otherTargetAvailableForStagingRequiredCount]
+ -[MAAutoAssetControlStagerInformation otherTargetCandidateSetConfigurationsOptionalCount]
+ -[MAAutoAssetControlStagerInformation otherTargetCandidateSetConfigurationsRequiredCount]
+ -[MAAutoAssetControlStagerInformation otherTargetCandidatesForStagingOptionalCount]
+ -[MAAutoAssetControlStagerInformation otherTargetCandidatesForStagingRequiredCount]
+ -[MAAutoAssetControlStagerInformation otherTargetName]
+ -[MAAutoAssetControlStagerInformation otherTargetOTASituation]
+ -[MAAutoAssetControlStagerInformation overallStagedDownloadedSoFarBytes]
+ -[MAAutoAssetControlStagerInformation overallStagedTotalExpectedBytes]
+ -[MAAutoAssetControlStagerInformation persistedAvailableForStagingByTargetCount]
+ -[MAAutoAssetControlStagerInformation persistedStateCount]
+ -[MAAutoAssetControlStagerInformation persistedTargetLookupResultsCount]
+ -[MAAutoAssetControlStagerInformation scheduledJobsCount]
+ -[MAAutoAssetControlStagerInformation setActiveTargetAvailableForStagingOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetAvailableForStagingRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetCandidateSetConfigurationsOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetCandidateSetConfigurationsRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetCandidatesForStagingOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetCandidatesForStagingRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setActiveTargetOTASituation:]
+ -[MAAutoAssetControlStagerInformation setAlwaysPromoteStagedAssets:]
+ -[MAAutoAssetControlStagerInformation setAssetTargetBuildVersion:]
+ -[MAAutoAssetControlStagerInformation setAssetTargetOSVersion:]
+ -[MAAutoAssetControlStagerInformation setAssetTargetRestoreVersion:]
+ -[MAAutoAssetControlStagerInformation setAssetTargetTrainName:]
+ -[MAAutoAssetControlStagerInformation setAvailableForStagingCount:]
+ -[MAAutoAssetControlStagerInformation setAwaitingStagingAttemptCount:]
+ -[MAAutoAssetControlStagerInformation setBaseForStagingDescriptorsCount:]
+ -[MAAutoAssetControlStagerInformation setCandidateSetConfigurationsCount:]
+ -[MAAutoAssetControlStagerInformation setCandidatesForStagingCount:]
+ -[MAAutoAssetControlStagerInformation setConfigurationsCount]
+ -[MAAutoAssetControlStagerInformation setCurrentStagedLastWrittenBytes:]
+ -[MAAutoAssetControlStagerInformation setCurrentStagedRemainingBytes:]
+ -[MAAutoAssetControlStagerInformation setDeterminingBySelectorCount:]
+ -[MAAutoAssetControlStagerInformation setEliminationSelectorsAcknowledgedCount:]
+ -[MAAutoAssetControlStagerInformation setEliminationSelectorsCount:]
+ -[MAAutoAssetControlStagerInformation setEliminationSetConfigurationCurrentJob:]
+ -[MAAutoAssetControlStagerInformation setLoadPersistedPostponed:]
+ -[MAAutoAssetControlStagerInformation setLookupResultsCount]
+ -[MAAutoAssetControlStagerInformation setOptionalAssetSizeAllowed:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetAvailableForStagingOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetAvailableForStagingRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetCandidateSetConfigurationsOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetCandidateSetConfigurationsRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetCandidatesForStagingOptionalCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetCandidatesForStagingRequiredCount:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetName:]
+ -[MAAutoAssetControlStagerInformation setOtherTargetOTASituation:]
+ -[MAAutoAssetControlStagerInformation setOverallStagedDownloadedSoFarBytes:]
+ -[MAAutoAssetControlStagerInformation setOverallStagedTotalExpectedBytes:]
+ -[MAAutoAssetControlStagerInformation setPersistedAvailableForStagingByTargetCount:]
+ -[MAAutoAssetControlStagerInformation setPersistedStateCount:]
+ -[MAAutoAssetControlStagerInformation setPersistedTargetLookupResultsCount:]
+ -[MAAutoAssetControlStagerInformation setScheduledJobsCount:]
+ -[MAAutoAssetControlStagerInformation setSetConfigurationsCount:]
+ -[MAAutoAssetControlStagerInformation setSetLookupResultsCount:]
+ -[MAAutoAssetControlStagerInformation setSetTargetsCount:]
+ -[MAAutoAssetControlStagerInformation setStagingClientDetermineRequestsCount:]
+ -[MAAutoAssetControlStagerInformation setStagingClientDownloadRequestActive:]
+ -[MAAutoAssetControlStagerInformation setStagingClientName:]
+ -[MAAutoAssetControlStagerInformation setStagingClientRequestActive:]
+ -[MAAutoAssetControlStagerInformation setStagingFromBuildVersion:]
+ -[MAAutoAssetControlStagerInformation setStagingFromOSVersion:]
+ -[MAAutoAssetControlStagerInformation setStartupActivelyStagingAssetCount:]
+ -[MAAutoAssetControlStagerInformation setStartupAssetTargetBuildVersion:]
+ -[MAAutoAssetControlStagerInformation setStartupAssetTargetOSVersion:]
+ -[MAAutoAssetControlStagerInformation setStartupAwaitingStagingAssetCount:]
+ -[MAAutoAssetControlStagerInformation setStartupCandidateAssetCount:]
+ -[MAAutoAssetControlStagerInformation setStartupDeterminedAvailableAssetCount:]
+ -[MAAutoAssetControlStagerInformation setStartupLastStagingFromBuildVersion:]
+ -[MAAutoAssetControlStagerInformation setStartupLastStagingFromOSVersion:]
+ -[MAAutoAssetControlStagerInformation setStartupPreviousOTASituation:]
+ -[MAAutoAssetControlStagerInformation setStartupStagedAssetCount:]
+ -[MAAutoAssetControlStagerInformation setStartupStagedAssetTotalContentBytes:]
+ -[MAAutoAssetControlStagerInformation setSuccessfullyStagedCount:]
+ -[MAAutoAssetControlStagerInformation setTargetsCount]
+ -[MAAutoAssetControlStagerInformation stagingClientDetermineRequestsCount]
+ -[MAAutoAssetControlStagerInformation stagingClientDownloadRequestActive]
+ -[MAAutoAssetControlStagerInformation stagingClientName]
+ -[MAAutoAssetControlStagerInformation stagingClientRequestActive]
+ -[MAAutoAssetControlStagerInformation stagingFromBuildVersion]
+ -[MAAutoAssetControlStagerInformation stagingFromOSVersion]
+ -[MAAutoAssetControlStagerInformation startupActivelyStagingAssetCount]
+ -[MAAutoAssetControlStagerInformation startupAssetTargetBuildVersion]
+ -[MAAutoAssetControlStagerInformation startupAssetTargetOSVersion]
+ -[MAAutoAssetControlStagerInformation startupAwaitingStagingAssetCount]
+ -[MAAutoAssetControlStagerInformation startupCandidateAssetCount]
+ -[MAAutoAssetControlStagerInformation startupDeterminedAvailableAssetCount]
+ -[MAAutoAssetControlStagerInformation startupLastStagingFromBuildVersion]
+ -[MAAutoAssetControlStagerInformation startupLastStagingFromOSVersion]
+ -[MAAutoAssetControlStagerInformation startupPreviousOTASituation]
+ -[MAAutoAssetControlStagerInformation startupStagedAssetCount]
+ -[MAAutoAssetControlStagerInformation startupStagedAssetTotalContentBytes]
+ -[MAAutoAssetControlStagerInformation successfullyStagedCount]
+ -[MAAutoAssetControlStagerInformation summary]
+ -[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]
+ -[MASecureManifestStorage storeManifest:manifestType:infoPlist:stage:error:]
+ -[MASecureMobileAssetTypes supportsLoadableTrustCache:]
+ GCC_except_table12
+ GCC_except_table62
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetAvailableForStagingOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetAvailableForStagingRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetCandidateSetConfigurationsOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetCandidateSetConfigurationsRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetCandidatesForStagingOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetCandidatesForStagingRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._activeTargetOTASituation
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._alwaysPromoteStagedAssets
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._assetTargetBuildVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._assetTargetOSVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._assetTargetRestoreVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._assetTargetTrainName
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._availableForStagingCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._awaitingStagingAttemptCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._baseForStagingDescriptorsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._candidateSetConfigurationsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._candidatesForStagingCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._currentStagedLastWrittenBytes
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._currentStagedRemainingBytes
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._determiningBySelectorCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._eliminationSelectorsAcknowledgedCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._eliminationSelectorsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._eliminationSetConfigurationCurrentJob
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._loadPersistedPostponed
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._optionalAssetSizeAllowed
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetAvailableForStagingOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetAvailableForStagingRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetCandidateSetConfigurationsOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetCandidateSetConfigurationsRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetCandidatesForStagingOptionalCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetCandidatesForStagingRequiredCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetName
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._otherTargetOTASituation
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._overallStagedDownloadedSoFarBytes
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._overallStagedTotalExpectedBytes
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._persistedAvailableForStagingByTargetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._persistedStateCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._persistedTargetLookupResultsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._scheduledJobsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._setConfigurationsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._setLookupResultsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._setTargetsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingClientDetermineRequestsCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingClientDownloadRequestActive
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingClientName
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingClientRequestActive
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingFromBuildVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._stagingFromOSVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupActivelyStagingAssetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupAssetTargetBuildVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupAssetTargetOSVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupAwaitingStagingAssetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupCandidateAssetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupDeterminedAvailableAssetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupLastStagingFromBuildVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupLastStagingFromOSVersion
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupPreviousOTASituation
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupStagedAssetCount
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._startupStagedAssetTotalContentBytes
+ OBJC_IVAR_$_MAAutoAssetControlStagerInformation._successfullyStagedCount
+ _OBJC_CLASS_$_MAAutoAssetControlStagerInformation
+ _OBJC_METACLASS_$_MAAutoAssetControlStagerInformation
+ __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1003
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.436
+ __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.458
+ __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.517
+ __119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.427
+ __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.595
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.474
+ __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.475
+ __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.720
+ __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.505
+ __26-[MAAsset cancelDownload:]_block_invoke.1172
+ __26-[MAAsset purgeWithError:]_block_invoke.1167
+ __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1031
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1133
+ __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1134
+ __50-[MAPushNotificationController _serviceConnection]_block_invoke.1119
+ __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1156
+ __61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke.1022
+ __62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke.994
+ __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.844
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.961
+ __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.965
+ __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.405
+ __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.634
+ __77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke.1112
+ __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.456
+ __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.832
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.533
+ __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.534
+ __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.627
+ __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.417
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1125
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1126
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1128
+ __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1130
+ __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.529
+ __Block_byref_object_copy_.1301
+ __Block_byref_object_copy_.744
+ __Block_byref_object_copy_.821
+ __Block_byref_object_dispose_.1302
+ __Block_byref_object_dispose_.745
+ __Block_byref_object_dispose_.822
+ __OBJC_$_CLASS_METHODS_MAAutoAssetControlStagerInformation
+ __OBJC_$_CLASS_PROP_LIST_MAAutoAssetControlStagerInformation
+ __OBJC_$_INSTANCE_METHODS_MAAutoAssetControlStagerInformation
+ __OBJC_$_INSTANCE_VARIABLES_MAAutoAssetControlStagerInformation
+ __OBJC_$_PROP_LIST_MAAutoAssetControlStagerInformation
+ __OBJC_CLASS_PROTOCOLS_$_MAAutoAssetControlStagerInformation
+ __OBJC_CLASS_RO_$_MAAutoAssetControlStagerInformation
+ __OBJC_METACLASS_RO_$_MAAutoAssetControlStagerInformation
+ ___37+[MAAutoAssetControl stagerOverview:]_block_invoke
+ ___77-[MASecureManifestStorage _storeManifest:manifestType:infoPlist:stage:error:]_block_invoke
+ ___83-[MAAutoAssetControl _stagerOverview:limitedToAssetTypes:isSynchronous:completion:]_block_invoke
+ ___83-[MAAutoAssetControl _stagerOverview:limitedToAssetTypes:isSynchronous:completion:]_block_invoke_2
+ ___83-[MAAutoAssetControl _stagerOverview:limitedToAssetTypes:isSynchronous:completion:]_block_invoke_3
+ ___MAensureExtension_block_invoke.1308
+ ___MAsendDownloadAsset_block_invoke.1205
+ ___MAsendPMVCancelDownload_block_invoke.1225
+ ___MAsendPMVCancelDownload_block_invoke.1231
+ ___MAsendPMVDownload_block_invoke.1211
+ ___block_descriptor_48_e8_32r40r_e57_v24?0"MAAutoAssetControlStagerInformation"8"NSError"16l
+ __block_literal_global.1057
+ __block_literal_global.1059
+ __block_literal_global.1064
+ __block_literal_global.1114
+ __block_literal_global.1118
+ __block_literal_global.1122
+ __block_literal_global.1124
+ __block_literal_global.1125
+ __block_literal_global.1163
+ __block_literal_global.1169
+ __block_literal_global.1179
+ __block_literal_global.1208
+ __block_literal_global.1375
+ __block_literal_global.1377
+ __block_literal_global.1408
+ __block_literal_global.1426
+ __block_literal_global.2814
+ __block_literal_global.2816
+ __block_literal_global.2818
+ __block_literal_global.2820
+ __block_literal_global.443
+ __block_literal_global.474
+ __block_literal_global.480
+ __block_literal_global.482
+ __block_literal_global.558
+ __block_literal_global.686
+ __block_literal_global.720
+ __block_literal_global.726
+ __block_literal_global.728
+ __block_literal_global.841
+ __block_literal_global.846
+ __block_literal_global.848
+ __block_literal_global.850
+ _kMobileAssetDisableAutomaticPushNotificationSubscription
+ _kMobileAssetEnforceProductionSigning
+ _kMobileAssetPushNotificationEnvironment
+ _kMobileAssetPushNotificationTestID
+ _objc_msgSend$_failedControlStagerOverview:withErrorCode:withResponseError:description:isSynchronous:completion:
+ _objc_msgSend$_stagerOverview:limitedToAssetTypes:isSynchronous:completion:
+ _objc_msgSend$_storeManifest:manifestType:infoPlist:stage:error:
+ _objc_msgSend$_successControlStagerOverview:withStagerInformation:isSynchronous:completion:
+ _objc_msgSend$activeTargetAvailableForStagingOptionalCount
+ _objc_msgSend$activeTargetAvailableForStagingRequiredCount
+ _objc_msgSend$activeTargetCandidateSetConfigurationsOptionalCount
+ _objc_msgSend$activeTargetCandidateSetConfigurationsRequiredCount
+ _objc_msgSend$activeTargetCandidatesForStagingOptionalCount
+ _objc_msgSend$activeTargetCandidatesForStagingRequiredCount
+ _objc_msgSend$activeTargetOTASituation
+ _objc_msgSend$alwaysPromoteStagedAssets
+ _objc_msgSend$assetTargetBuildVersion
+ _objc_msgSend$assetTargetOSVersion
+ _objc_msgSend$assetTargetRestoreVersion
+ _objc_msgSend$assetTargetTrainName
+ _objc_msgSend$availableForStagingCount
+ _objc_msgSend$awaitingStagingAttemptCount
+ _objc_msgSend$baseForStagingDescriptorsCount
+ _objc_msgSend$candidateSetConfigurationsCount
+ _objc_msgSend$candidatesForStagingCount
+ _objc_msgSend$currentStagedLastWrittenBytes
+ _objc_msgSend$currentStagedRemainingBytes
+ _objc_msgSend$determiningBySelectorCount
+ _objc_msgSend$eliminationSelectorsAcknowledgedCount
+ _objc_msgSend$eliminationSelectorsCount
+ _objc_msgSend$eliminationSetConfigurationCurrentJob
+ _objc_msgSend$loadPersistedPostponed
+ _objc_msgSend$optionalAssetSizeAllowed
+ _objc_msgSend$otherTargetAvailableForStagingOptionalCount
+ _objc_msgSend$otherTargetAvailableForStagingRequiredCount
+ _objc_msgSend$otherTargetCandidateSetConfigurationsOptionalCount
+ _objc_msgSend$otherTargetCandidateSetConfigurationsRequiredCount
+ _objc_msgSend$otherTargetCandidatesForStagingOptionalCount
+ _objc_msgSend$otherTargetCandidatesForStagingRequiredCount
+ _objc_msgSend$otherTargetName
+ _objc_msgSend$otherTargetOTASituation
+ _objc_msgSend$overallStagedDownloadedSoFarBytes
+ _objc_msgSend$overallStagedTotalExpectedBytes
+ _objc_msgSend$persistedAvailableForStagingByTargetCount
+ _objc_msgSend$persistedStateCount
+ _objc_msgSend$persistedTargetLookupResultsCount
+ _objc_msgSend$previousOTASituationName:
+ _objc_msgSend$scheduledJobsCount
+ _objc_msgSend$setConfigurationsCount
+ _objc_msgSend$setLookupResultsCount
+ _objc_msgSend$setTargetsCount
+ _objc_msgSend$stagingClientDetermineRequestsCount
+ _objc_msgSend$stagingClientDownloadRequestActive
+ _objc_msgSend$stagingClientName
+ _objc_msgSend$stagingClientRequestActive
+ _objc_msgSend$stagingFromBuildVersion
+ _objc_msgSend$stagingFromOSVersion
+ _objc_msgSend$startupActivelyStagingAssetCount
+ _objc_msgSend$startupAssetTargetBuildVersion
+ _objc_msgSend$startupAssetTargetOSVersion
+ _objc_msgSend$startupAwaitingStagingAssetCount
+ _objc_msgSend$startupCandidateAssetCount
+ _objc_msgSend$startupDeterminedAvailableAssetCount
+ _objc_msgSend$startupLastStagingFromBuildVersion
+ _objc_msgSend$startupLastStagingFromOSVersion
+ _objc_msgSend$startupPreviousOTASituation
+ _objc_msgSend$startupStagedAssetCount
+ _objc_msgSend$startupStagedAssetTotalContentBytes
+ _objc_msgSend$storeManifest:manifestType:infoPlist:stage:completion:
+ _objc_msgSend$successfullyStagedCount
- -[MASecureManifestStorage _storeManifest:infoPlist:stage:error:]
- GCC_except_table14
- GCC_except_table64
- __101+[MAAutoAsset stageDownloadGroups:awaitingAllGroups:withStagingTimeout:reportingProgress:completion:]_block_invoke.1000
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.433
- __113-[MAAutoAssetSet _alterEntriesRepresentingAtomic:toBeComprisedOfEntries:withNeedPolicy:isSynchronous:completion:]_block_invoke.455
- __118-[MAAutoAssetSet _lockAtomic:forAtomicInstance:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.514
- __119+[MAAutoAsset(SoftwareUpdateSuspendResume) _sendRequestIsSynchronous:fromOperation:messageName:requestInfo:completion:]_block_invoke.424
- __120-[MAAutoAssetSet _shortTermLockAtomicHelper:forAtomicInstance:performContentValidation:isSynchronous:completionHandler:]_block_invoke.592
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke.471
- __121-[MAAutoAssetSet checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.472
- __133+[MAAutoAssetSet endAtomicLocks:usingClientDomain:forClientName:forAssetSetIdentifier:ofAtomicInstance:removingLockCount:completion:]_block_invoke.717
- __136-[MAAutoAssetSet _checkAtomic:forAtomicInstance:awaitingDownload:withNeedPolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.502
- __26-[MAAsset cancelDownload:]_block_invoke.1148
- __26-[MAAsset purgeWithError:]_block_invoke.1143
- __36+[MAAutoAsset stageCancelOperation:]_block_invoke.1028
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1109
- __42-[MAXpcManager setClientConnectionHandler]_block_invoke.1110
- __50-[MAPushNotificationController _serviceConnection]_block_invoke.1095
- __60+[MAAsset startCatalogDownload:options:completionWithError:]_block_invoke.1132
- __61+[MAAutoAsset stageDownloadAll:reportingProgress:completion:]_block_invoke.1019
- __62+[MAAutoAsset stageDetermineAllAvailableForUpdate:completion:]_block_invoke.991
- __64+[MAAutoAsset determineIfAvailable:forAssetSelector:completion:]_block_invoke.841
- __64-[MASecureManifestStorage _storeManifest:infoPlist:stage:error:]_block_invoke.1088
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.958
- __65+[MAAutoAsset stageDetermineGroupsAvailableForUpdate:completion:]_block_invoke.962
- __66-[MAAutoAssetControl _controlStatistics:isSynchronous:completion:]_block_invoke.402
- __69-[MAAutoAssetSet _shortTermCurrentSetStatusIsSynchronous:completion:]_block_invoke.631
- __78-[MAAutoAsset _interestInContent:withInterestPolicy:isSynchronous:completion:]_block_invoke.453
- __80+[MAAutoAsset interestInContent:forAssetSelector:withInterestPolicy:completion:]_block_invoke.829
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke.530
- __84-[MAAutoAsset lockContent:withUsagePolicy:withTimeout:reportingProgress:completion:]_block_invoke_2.531
- __84-[MAAutoAssetSet _shortTermEndAtomicLock:ofAtomicInstance:isSynchronous:completion:]_block_invoke.624
- __94-[MAAutoAssetSetControl _autoAssetsOverview:limitedToSetIdentifiers:isSynchronous:completion:]_block_invoke.414
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1101
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1102
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1104
- __95-[MAXpcManager sendAsync:clientHandler:taskDescriptor:withRetry:retryInitialReconnectionCount:]_block_invoke.1106
- __99-[MAAutoAsset _lockContent:withUsagePolicy:withTimeout:reportingProgress:isSynchronous:completion:]_block_invoke.526
- __Block_byref_object_copy_.1277
- __Block_byref_object_copy_.741
- __Block_byref_object_copy_.818
- __Block_byref_object_dispose_.1278
- __Block_byref_object_dispose_.742
- __Block_byref_object_dispose_.819
- ___64-[MASecureManifestStorage _storeManifest:infoPlist:stage:error:]_block_invoke
- ___MAensureExtension_block_invoke.1284
- ___MAsendDownloadAsset_block_invoke.1181
- ___MAsendPMVCancelDownload_block_invoke.1201
- ___MAsendPMVCancelDownload_block_invoke.1207
- ___MAsendPMVDownload_block_invoke.1187
- __block_literal_global.1054
- __block_literal_global.1056
- __block_literal_global.1058
- __block_literal_global.1090
- __block_literal_global.1094
- __block_literal_global.1098
- __block_literal_global.1100
- __block_literal_global.1101
- __block_literal_global.1139
- __block_literal_global.1145
- __block_literal_global.1155
- __block_literal_global.1160
- __block_literal_global.1345
- __block_literal_global.1347
- __block_literal_global.1384
- __block_literal_global.1402
- __block_literal_global.2784
- __block_literal_global.2786
- __block_literal_global.2788
- __block_literal_global.2790
- __block_literal_global.440
- __block_literal_global.471
- __block_literal_global.477
- __block_literal_global.479
- __block_literal_global.539
- __block_literal_global.683
- __block_literal_global.698
- __block_literal_global.704
- __block_literal_global.706
- __block_literal_global.838
- __block_literal_global.843
- __block_literal_global.845
- __block_literal_global.847
- _objc_msgSend$_storeManifest:infoPlist:stage:error:
- _objc_msgSend$storeManifest:infoPlist:stage:completion:

```
