## CoreCDPInternal

> `/System/Library/PrivateFrameworks/CoreCDPInternal.framework/Versions/A/CoreCDPInternal`

```diff

-416.325.4.0.0
-  __TEXT.__text: 0x9b464
-  __TEXT.__auth_stubs: 0xf80
-  __TEXT.__objc_methlist: 0x545c
+416.475.12.0.0
+  __TEXT.__text: 0x9bb88
+  __TEXT.__auth_stubs: 0xf60
+  __TEXT.__objc_methlist: 0x5514
   __TEXT.__const: 0x822
-  __TEXT.__oslogstring: 0x13dfa
-  __TEXT.__cstring: 0xd503
-  __TEXT.__gcc_except_tab: 0xbe8
+  __TEXT.__oslogstring: 0x1429a
+  __TEXT.__cstring: 0xd066
+  __TEXT.__gcc_except_tab: 0xc1c
   __TEXT.__dlopen_cstrs: 0xbc
   __TEXT.__constg_swiftt: 0x1e4
   __TEXT.__swift5_typeref: 0x386

   __TEXT.__swift_as_entry: 0x60
   __TEXT.__swift_as_ret: 0x58
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x1d78
-  __TEXT.__eh_frame: 0x910
-  __TEXT.__objc_classname: 0xc7f
-  __TEXT.__objc_methname: 0xf0e6
-  __TEXT.__objc_methtype: 0x27f4
-  __TEXT.__objc_stubs: 0xc1e0
+  __TEXT.__unwind_info: 0x1f90
+  __TEXT.__eh_frame: 0x930
+  __TEXT.__objc_classname: 0xd65
+  __TEXT.__objc_methname: 0xf6ef
+  __TEXT.__objc_methtype: 0x2a60
+  __TEXT.__objc_stubs: 0xc8e0
   __DATA_CONST.__got: 0x1058
   __DATA_CONST.__const: 0x4c8
   __DATA_CONST.__objc_classlist: 0x288
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3788
+  __DATA_CONST.__objc_selrefs: 0x3818
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x150
   __DATA_CONST.__objc_arraydata: 0xd8
-  __AUTH_CONST.__auth_got: 0x7d0
-  __AUTH_CONST.__auth_ptr: 0x1b8
-  __AUTH_CONST.__const: 0x2ca0
-  __AUTH_CONST.__cfstring: 0x87e0
-  __AUTH_CONST.__objc_const: 0xfab8
+  __AUTH_CONST.__auth_got: 0x7c0
+  __AUTH_CONST.__auth_ptr: 0x1c0
+  __AUTH_CONST.__const: 0x2d10
+  __AUTH_CONST.__cfstring: 0x89c0
+  __AUTH_CONST.__objc_const: 0xfb08
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH.__objc_data: 0x1020
   __AUTH.__data: 0x58
-  __DATA.__objc_ivar: 0x3a0
-  __DATA.__data: 0x11f0
-  __DATA.__bss: 0x4f0
+  __DATA.__objc_ivar: 0x3a4
+  __DATA.__data: 0x11c0
+  __DATA.__bss: 0x4e0
   __DATA_DIRTY.__objc_data: 0xa10
-  __DATA_DIRTY.__data: 0x138
-  __DATA_DIRTY.__bss: 0x158
+  __DATA_DIRTY.__data: 0x170
+  __DATA_DIRTY.__bss: 0x168
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CloudKit.framework/Versions/A/CloudKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: F3E12A20-C753-3308-8B77-38A2143D869E
-  Functions: 3108
-  Symbols:   6983
+  UUID: 491AA8DC-FFFA-363D-BCC2-AA725C014B31
+  Functions: 3157
+  Symbols:   7186
   CStrings:  0
 
Symbols:
+ -[CDPDClientHandler generatePDPBlobWithContext:completion:]
+ -[CDPDClientHandler generatePDPBlobWithContext:completion:].cold.1
+ -[CDPDClientHandler generatePDPBlobWithContext:completion:].cold.2
+ -[CDPDClientHandler generatePDPBlobWithContext:completion:].cold.3
+ -[CDPDClientHandler generatePDPBlobWithContext:completion:].cold.4
+ -[CDPDFollowUpController _hasPendingFollowUpWithIdentifier:usingController:]
+ -[CDPDFollowUpController _hasPendingFollowUpWithIdentifier:usingController:].cold.1
+ -[CDPDPCSController generatePDPBlobWithCompletion:]
+ -[CDPDPCSController generatePDPBlobWithCompletion:].cold.1
+ -[CDPDPCSController generatePDPBlobWithCompletion:].cold.2
+ -[CDPDPCSController generatePDPBlobWithCompletion:].cold.3
+ -[CDPDPCSController healBrokenADPEnablementWithCompletion:]
+ -[CDPDPCSController healBrokenADPEnablementWithCompletion:].cold.1
+ -[CDPDPCSController healBrokenADPEnablementWithCompletion:].cold.2
+ -[CDPDPCSController healBrokenADPEnablementWithCompletion:].cold.3
+ -[CDPDPDPRecoveryController _postPDPRepairFollowUp]
+ -[CDPDPDPRecoveryController _postPDPRepairFollowUp].cold.1
+ -[CDPDPDPRecoveryController _postPDPRepairFollowUp].cold.2
+ -[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]
+ -[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:].cold.2
+ -[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:].cold.3
+ -[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:].cold.2
+ -[CDPDTTRController .cxx_destruct]
+ -[CDPDTTRController _handleFetchedTTRConfig:error:forEvent:]
+ -[CDPDTTRController _handleFetchedTTRConfig:error:forEvent:].cold.1
+ -[CDPDTTRController _processTTRConfig:forEvent:]
+ -[CDPDTTRController _readCachedTTRConfig]
+ -[CDPDTTRController cachedTTRConfig]
+ -[CDPDTTRController requestTTRIfSupportedForEvent:].cold.2
+ -[CDPDTTRController requestTTRIfSupportedForEvent:].cold.3
+ -[CDPDTTRController setCachedTTRConfig:]
+ -[CDPInternalWalrusStateController _containsPCSError:inError:]
+ -[CDPInternalWalrusStateController _createPDPPasswordRequiredErrorWithUnderlyingError:]
+ -[CDPInternalWalrusStateController _isDroppedKeysSuccessForEnablement:error:]
+ -[CDPInternalWalrusStateController _retryWalrusStateUpdate:context:account:completion:]
+ -[CDPInternalWalrusStateController _shouldPromptForPasswordWithError:context:]
+ GCC_except_table129
+ GCC_except_table45
+ GCC_except_table50
+ GCC_except_table60
+ OBJC_IVAR_$_CDPDTTRController._cachedTTRConfig
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.198
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.199
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.200
+ __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.202
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2183
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2183.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2184
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2184.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2249
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2249.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2249.cold.2
+ __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.134
+ __51-[CDPDTTRController requestTTRIfSupportedForEvent:]_block_invoke.cold.1
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.123
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.124
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.129.cold.1
+ __56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke.233
+ __58-[CDPDStateMachine _handleBeneficiaryTrustWithCompletion:]_block_invoke.89
+ __59-[CDPDPCSController healBrokenADPEnablementWithCompletion:]_block_invoke.cold.1
+ __59-[CDPDPCSController healBrokenADPEnablementWithCompletion:]_block_invoke.cold.2
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.82
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.82.cold.1
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.82.cold.2
+ __65-[CDPDClientHandler attemptToEscrowPreRecord:context:completion:]_block_invoke.100
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.72
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.72.cold.1
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.89
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.89.cold.1
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.89.cold.2
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.89.cold.3
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.89.cold.4
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.130
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.130.cold.1
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.108
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.108.cold.1
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.109
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.110
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.42
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.45
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.53
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.57
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.70
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.70.cold.1
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.77
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.77.cold.1
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.177
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.74
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.74.cold.1
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.74.cold.2
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.74.cold.3
+ __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.84
+ __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.85
+ __71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke.102
+ __71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke.102.cold.1
+ __71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke.102.cold.2
+ __71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke.102.cold.3
+ __71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke.102.cold.4
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.214
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.215
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.215.cold.1
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.216
+ __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.184
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.62
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.62.cold.1
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.62.cold.2
+ __73-[CDPDClientHandler shouldPerformRepairForContext:forceFetch:completion:]_block_invoke.97
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.208
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.208.cold.1
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.208.cold.2
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.212
+ __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.83
+ __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.86
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.162
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.163
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2250
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2254
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2254.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.185
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.185.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.189
+ __83-[CDPDClientHandler localSecretChangedTo:secretType:context:uiProvider:completion:]_block_invoke.101
+ __85-[CDPDClientHandler _startObservingConnectionStateForRepairWithStateMachine:context:]_block_invoke.91
+ __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.102
+ __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.102.cold.1
+ __85-[CDPDClientHandler handleCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.68
+ __85-[CDPDClientHandler repairCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.70
+ __85-[CDPDStateMachine _attemptBeneficiaryTrustWithInheritanceKey:retryCount:completion:]_block_invoke.104
+ __86-[CDPDClientHandler shouldPerformAuthenticatedRepairForContext:forceFetch:completion:]_block_invoke.98
+ __87-[CDPInternalWalrusStateController _retryWalrusStateUpdate:context:account:completion:]_block_invoke.cold.1
+ __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.103
+ __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.103.cold.1
+ __OBJC_$_INSTANCE_VARIABLES_CDPDTTRController
+ __OBJC_$_PROP_LIST_CDPDTTRController
+ ___41-[CDPDTTRController _readCachedTTRConfig]_block_invoke
+ ___51-[CDPDPCSController generatePDPBlobWithCompletion:]_block_invoke
+ ___59-[CDPDClientHandler generatePDPBlobWithContext:completion:]_block_invoke
+ ___59-[CDPDPCSController healBrokenADPEnablementWithCompletion:]_block_invoke
+ ___60-[CDPDTTRController _handleFetchedTTRConfig:error:forEvent:]_block_invoke
+ ___71-[CDPDPDPRecoveryController performADPEnablementHealingWithCompletion:]_block_invoke
+ ___87-[CDPInternalWalrusStateController _retryWalrusStateUpdate:context:account:completion:]_block_invoke
+ ___block_descriptor_48_e8_32bs40w_e20_v20?0B8"NSError"12l
+ ___block_descriptor_48_e8_32bs40w_e20_v24?0q8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e20_v24?0q8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48r_e31_v16?0"CDPStateHandlerResult"8l
+ ___block_descriptor_56_e8_32s40bs_e31_v16?0"CDPStateHandlerResult"8l
+ ___block_descriptor_56_e8_32s40s48bs_e20_v24?0q8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48w_e20_v24?08"NSError"16l
+ __block_literal_global.1046
+ __block_literal_global.1057
+ __block_literal_global.1161
+ __block_literal_global.1208
+ __block_literal_global.1243
+ __block_literal_global.1320
+ __block_literal_global.1349
+ __block_literal_global.2152
+ __block_literal_global.2164
+ __block_literal_global.2180
+ __block_literal_global.2256
+ __block_literal_global.534
+ __block_literal_global.59
+ __ttrCacheLock
+ _kCDPAnalyticsADPHealingEvent
+ _objc_msgSend$_containsPCSError:inError:
+ _objc_msgSend$_createPDPPasswordRequiredErrorWithUnderlyingError:
+ _objc_msgSend$_handleFetchedTTRConfig:error:forEvent:
+ _objc_msgSend$_hasPendingFollowUpWithIdentifier:usingController:
+ _objc_msgSend$_isDroppedKeysSuccessForEnablement:error:
+ _objc_msgSend$_postPDPRepairFollowUp
+ _objc_msgSend$_processTTRConfig:forEvent:
+ _objc_msgSend$_readCachedTTRConfig
+ _objc_msgSend$_retryWalrusStateUpdate:context:account:completion:
+ _objc_msgSend$_shouldPromptForPasswordWithError:context:
+ _objc_msgSend$authenticateWithContext:completion:
+ _objc_msgSend$bootSessionID
+ _objc_msgSend$build
+ _objc_msgSend$cachedTTRConfig
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$currentDeviceUnlockedForTheFirstTime
+ _objc_msgSend$currentLockState
+ _objc_msgSend$deviceDidUnlockForTheFirstTime
+ _objc_msgSend$escapeOffersPresented
+ _objc_msgSend$fetchAllEscrowRecords:error:
+ _objc_msgSend$fetchEscrowRecords:error:
+ _objc_msgSend$generatePDPBlob:completion:
+ _objc_msgSend$generatePDPBlobWithCompletion:
+ _objc_msgSend$hasBuild
+ _objc_msgSend$hasDeviceMid
+ _objc_msgSend$hasLabel
+ _objc_msgSend$hasRecordId
+ _objc_msgSend$hasSerialNumber
+ _objc_msgSend$hasValue
+ _objc_msgSend$healBrokenADPEnablementWithAccountIdentifier:parameters:completion:
+ _objc_msgSend$healBrokenADPEnablementWithCompletion:
+ _objc_msgSend$initWithDeviceStatus:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithRecordPresence:isValid:recordId:buildVersion:isForCurrentDevice:hasMachineId:recordViability:localSecretViability:tlkRecoveryViability:sosViability:pcsRecoveryViability:
+ _objc_msgSend$initWithUserDefaults:urlBag:localDevice:bootSessionID:
+ _objc_msgSend$isDBRTwoEnabled
+ _objc_msgSend$isForCurrentDevice
+ _objc_msgSend$isManateeNotificationOnFirstUnlockEnabledUsingURLBag:completion:
+ _objc_msgSend$listeners
+ _objc_msgSend$localDevice
+ _objc_msgSend$localSecretGeneration
+ _objc_msgSend$manateeRPDBlockingError
+ _objc_msgSend$passcodeGeneration
+ _objc_msgSend$pdpPCSDBRRepairIdentities:completion:
+ _objc_msgSend$reactTo:
+ _objc_msgSend$recognizeFirstUnlockWith:
+ _objc_msgSend$recordIsValid
+ _objc_msgSend$rpdBlockingError
+ _objc_msgSend$rpdProbationDuration
+ _objc_msgSend$rpdProbationIsInEffectForDuration:context:
+ _objc_msgSend$savedBootSessionID
+ _objc_msgSend$setCachedTTRConfig:
+ _objc_msgSend$setListeners:
+ _objc_msgSend$srpVerifier
+ _objc_msgSend$unsignedLongLongValue
+ _objc_msgSend$updateSavedBootSessionIDTo:
+ _objc_msgSend$urlBag
+ _objc_msgSend$userDefaults
- -[CDPDFollowUpFactory followUpItemWithContext:].cold.3
- -[CDPDPDPRecoveryController _clearAllPDPFollowUps]
- -[CDPDPDPRecoveryController _clearAllPDPFollowUps].cold.1
- -[CDPDPDPRecoveryController _interactiveRepairWithCompletion:].cold.1
- -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp]
- -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp].cold.1
- -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp].cold.2
- -[CDPDPDPRecoveryController clearCDPPDPFollowUp]
- -[CDPDPDPRecoveryController clearCDPPDPFollowUp].cold.1
- -[CDPDPDPRecoveryController clearCDPPDPFollowUp].cold.2
- -[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:].cold.2
- -[CDPDPDPRecoveryController repairPDPStateWithCompletion:].cold.3
- -[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:].cold.1
- -[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:].cold.4
- GCC_except_table130
- GCC_except_table19
- GCC_except_table38
- GCC_except_table78
- GCC_except_table88
- GCC_except_table93
- _CDP_FOLLOWUP_CDP_PDP_REPAIR
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.195
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.196
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.197
- __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.199
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2162
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2162.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2163
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2163.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228.cold.2
- __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.139
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.128
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.134
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.134.cold.1
- __56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke.230
- __58-[CDPDStateMachine _handleBeneficiaryTrustWithCompletion:]_block_invoke.94
- __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83
- __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83.cold.1
- __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83.cold.2
- __65-[CDPDClientHandler attemptToEscrowPreRecord:context:completion:]_block_invoke.96
- __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.73
- __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.73.cold.1
- __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90
- __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.1
- __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.2
- __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.3
- __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.4
- __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.135
- __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.135.cold.1
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.113
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.113.cold.1
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.115
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.119
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.43
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.46
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.51
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.59
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.67
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.75
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.75.cold.1
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.82
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.82.cold.1
- __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176
- __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176.cold.1
- __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176.cold.2
- __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.cold.2
- __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75.cold.2
- __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75.cold.3
- __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.76
- __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.76.cold.1
- __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.89
- __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.90
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.211
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.212
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.212.cold.1
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.213
- __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.181
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58.cold.1
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58.cold.2
- __73-[CDPDClientHandler shouldPerformRepairForContext:forceFetch:completion:]_block_invoke.93
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205.cold.1
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205.cold.2
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.209
- __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.79
- __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.82
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.167
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.168
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2229
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2233
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2233.cold.1
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.182
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.182.cold.1
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.186
- __82-[CDPInternalWalrusStateController _updateWalrusState:context:account:completion:]_block_invoke.cold.1
- __83-[CDPDClientHandler localSecretChangedTo:secretType:context:uiProvider:completion:]_block_invoke.98
- __85-[CDPDClientHandler _startObservingConnectionStateForRepairWithStateMachine:context:]_block_invoke.87
- __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.99
- __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.99.cold.1
- __85-[CDPDClientHandler handleCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.64
- __85-[CDPDClientHandler repairCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.66
- __85-[CDPDStateMachine _attemptBeneficiaryTrustWithInheritanceKey:retryCount:completion:]_block_invoke.109
- __86-[CDPDClientHandler shouldPerformAuthenticatedRepairForContext:forceFetch:completion:]_block_invoke.94
- __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.100
- __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.100.cold.1
- ___82-[CDPInternalWalrusStateController _updateWalrusState:context:account:completion:]_block_invoke
- ___block_descriptor_48_e8_32bs40w_e20_v24?0Q8"NSError"16l
- ___block_descriptor_56_e8_32s40bs48w_e20_v24?0Q8"NSError"16l
- ___block_descriptor_57_e8_32s40bs48r_e31_v16?0"CDPStateHandlerResult"8l
- ___block_descriptor_57_e8_32s40bs_e31_v16?0"CDPStateHandlerResult"8l
- ___block_descriptor_64_e8_32s40s48s56w_e20_v24?08"NSError"16l
- ___copy_helper_block_e8_32s40s48s56w
- __block_literal_global.1025
- __block_literal_global.1036
- __block_literal_global.1140
- __block_literal_global.1187
- __block_literal_global.1222
- __block_literal_global.1299
- __block_literal_global.1328
- __block_literal_global.2131
- __block_literal_global.2143
- __block_literal_global.2159
- __block_literal_global.2235
- __block_literal_global.48
- __block_literal_global.513
- __block_literal_global.64
- __os_feature_enabled_impl
- _objc_msgSend$contextForCDPPDPStateRepair
- _objc_msgSend$pdpPCSGuitarfishRepairIdentities:completion:
- handleCloudDataProtectionStateWithCompletion:.once
- handleCloudDataProtectionStateWithCompletion:.stateMachineSemaphore

```
