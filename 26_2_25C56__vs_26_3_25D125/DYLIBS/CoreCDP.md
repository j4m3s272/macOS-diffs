## CoreCDP

> `/System/Library/PrivateFrameworks/CoreCDP.framework/Versions/A/CoreCDP`

```diff

-416.250.3.0.0
-  __TEXT.__text: 0x53938
-  __TEXT.__auth_stubs: 0xe30
-  __TEXT.__objc_methlist: 0x372c
+416.325.4.0.0
+  __TEXT.__text: 0x57240
+  __TEXT.__auth_stubs: 0xe90
+  __TEXT.__objc_methlist: 0x3954
   __TEXT.__const: 0x1334
-  __TEXT.__gcc_except_tab: 0x1160
-  __TEXT.__oslogstring: 0x8628
-  __TEXT.__cstring: 0x55ff
+  __TEXT.__gcc_except_tab: 0x1248
+  __TEXT.__oslogstring: 0x8da3
+  __TEXT.__cstring: 0x5ab4
   __TEXT.__dlopen_cstrs: 0x68
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x14e0
-  __TEXT.__objc_classname: 0x718
-  __TEXT.__objc_methname: 0x886b
-  __TEXT.__objc_methtype: 0x1a3d
-  __TEXT.__objc_stubs: 0x4b00
-  __DATA_CONST.__got: 0x490
-  __DATA_CONST.__const: 0x1da0
+  __TEXT.__unwind_info: 0x1580
+  __TEXT.__objc_classname: 0x719
+  __TEXT.__objc_methname: 0x8ef5
+  __TEXT.__objc_methtype: 0x1b9a
+  __TEXT.__objc_stubs: 0x4e00
+  __DATA_CONST.__got: 0x4e0
+  __DATA_CONST.__const: 0x1e20
   __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1fa0
+  __DATA_CONST.__objc_selrefs: 0x2108
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x90
-  __AUTH_CONST.__auth_got: 0x728
+  __AUTH_CONST.__auth_got: 0x758
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x16b0
-  __AUTH_CONST.__cfstring: 0x3640
-  __AUTH_CONST.__objc_const: 0x84d8
+  __AUTH_CONST.__const: 0x17f0
+  __AUTH_CONST.__cfstring: 0x3a80
+  __AUTH_CONST.__objc_const: 0x86f0
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x6e0
-  __DATA.__objc_ivar: 0x2cc
+  __DATA.__objc_ivar: 0x2ec
   __DATA.__data: 0x1110
-  __DATA.__bss: 0xd1
+  __DATA.__bss: 0xe1
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x9b0
   __DATA_DIRTY.__data: 0x8

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: E0856046-8C6B-3244-85B1-70C1ABCB5F7E
-  Functions: 2241
-  Symbols:   5084
+  UUID: 37E0E6B5-3C5D-3F97-A43D-79E6B2C43079
+  Functions: 2309
+  Symbols:   5231
   CStrings:  0
 
Symbols:
+ +[CDPFollowUpContext contextForCDPPDPStateRepair]
+ +[CDPFollowUpContext contextForCDPPDPStateRepair].cold.1
+ +[CDPFollowUpContext contextForPDPStateRepair]
+ +[CDPFollowUpContext contextForPDPStateRepair].cold.1
+ +[CDPUtilities isPDPEnabled]
+ +[CDPUtilities isPDPEnabled].cold.1
+ -[CDPContext _forcePDPReset]
+ -[CDPContext _parsePDPStateFromRawState:]
+ -[CDPContext _parsePDPStateFromRawState:].cold.1
+ -[CDPContext _rawPDPHealthForAccount:]
+ -[CDPContext _shouldAttemptPasswordBasedPDPSetup]
+ -[CDPContext _updatePDPAttributesFromAccountCacheWithAccount:]
+ -[CDPContext _updatePDPAttributesFromAccountCacheWithAccount:].cold.1
+ -[CDPContext _updatePDPAttributesFromAccountCacheWithAccount:].cold.2
+ -[CDPContext _updatePDPAttributesFromAccountCacheWithAccount:].cold.3
+ -[CDPContext _updatePDPAttributesFromAccountCache]
+ -[CDPContext _updatePDPWithAuthenticationResults:]
+ -[CDPContext forceInteractiveCDPPDPRepair]
+ -[CDPContext interactiveAuthDefaultButtonString]
+ -[CDPContext isPDPStateEligible]
+ -[CDPContext isPDPStateEligible].cold.1
+ -[CDPContext passwordVersion]
+ -[CDPContext pdpHealth]
+ -[CDPContext pdpState]
+ -[CDPContext setForceInteractiveCDPPDPRepair:]
+ -[CDPContext setInteractiveAuthDefaultButtonString:]
+ -[CDPContext setPasswordVersion:]
+ -[CDPContext setPdpHealth:]
+ -[CDPContext setPdpState:]
+ -[CDPContext setSrpIteration:]
+ -[CDPContext setSrpProtocol:]
+ -[CDPContext setSrpSalt:]
+ -[CDPContext set_forcePDPReset:]
+ -[CDPContext srpIteration]
+ -[CDPContext srpProtocol]
+ -[CDPContext srpSalt]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSDBRSetupIdentities:completion:]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSDBRValidateIdentities:completion:]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishChangePassword:completion:]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishRepairIdentities:completion:]
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSResetProtectedData:completion:]
+ -[CDPRemoteDeviceSecretValidator repairPDPStateWithContext:completion:]
+ -[CDPStateController createPDPLivenessDictionaryWithContext:error:]
+ -[CDPStateController repairPDPStateWithCompletion:]
+ -[CDPStateController validatePDPIdentitiesWithContext:completion:]
+ GCC_except_table104
+ GCC_except_table107
+ GCC_except_table114
+ GCC_except_table121
+ GCC_except_table128
+ GCC_except_table133
+ GCC_except_table143
+ GCC_except_table146
+ GCC_except_table149
+ GCC_except_table152
+ GCC_except_table155
+ GCC_except_table162
+ GCC_except_table164
+ GCC_except_table167
+ GCC_except_table170
+ GCC_except_table32
+ GCC_except_table49
+ GCC_except_table50
+ GCC_except_table51
+ GCC_except_table52
+ GCC_except_table66
+ GCC_except_table73
+ GCC_except_table76
+ GCC_except_table79
+ OBJC_IVAR_$_CDPContext.__forcePDPReset
+ OBJC_IVAR_$_CDPContext._forceInteractiveCDPPDPRepair
+ OBJC_IVAR_$_CDPContext._interactiveAuthDefaultButtonString
+ OBJC_IVAR_$_CDPContext._passwordVersion
+ OBJC_IVAR_$_CDPContext._pdpHealth
+ OBJC_IVAR_$_CDPContext._pdpState
+ OBJC_IVAR_$_CDPContext._srpIteration
+ OBJC_IVAR_$_CDPContext._srpProtocol
+ OBJC_IVAR_$_CDPContext._srpSalt
+ _AKPDPStateKey
+ _AKPasswordVersionKey
+ _AKSRPIterationCountKey
+ _AKSRPProtocolKey
+ _AKSRPSaltKey
+ _CDP_FOLLOWUP_CDP_PDP_REPAIR
+ _CDP_FOLLOWUP_PDP_ONLY_REPAIR
+ _PCSDBRSetupIdentities
+ _PCSDBRValidateIdentities
+ _PCSGuitarfishChangePassword
+ _PCSGuitarfishRepairIdentities
+ _PCSGuitarfishResetProtectedData
+ _SecureBackupIsDBREnabled
+ __28+[CDPUtilities isPDPEnabled]_block_invoke.cold.1
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64.cold.1
+ __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.82
+ __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.68
+ __51-[CDPStateController repairPDPStateWithCompletion:]_block_invoke.43
+ __51-[CDPStateController repairPDPStateWithCompletion:]_block_invoke.44
+ __51-[CDPStateController repairPDPStateWithCompletion:]_block_invoke.44.cold.1
+ __54-[CDPStateController isRecoveryKeyAvailableWithError:]_block_invoke.69
+ __59-[CDPStateController isRecoveryKeyAvailableWithCompletion:]_block_invoke.70
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.47
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.47.cold.1
+ __60-[CDPStateController isWalrusRecoveryKeyAvailableWithError:]_block_invoke.72
+ __65-[CDPStateController isWalrusRecoveryKeyAvailableWithCompletion:]_block_invoke.73
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.48
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.48.cold.1
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.53
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.53.cold.1
+ __66-[CDPStateController startSilentEscrowRecordRepairWithCompletion:]_block_invoke.114
+ __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.123
+ __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.123.cold.1
+ __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.cold.1
+ __67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke.127
+ __67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke.cold.1
+ __67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke.cold.2
+ __68-[CDPStateController performSilentEscrowRecordRepairWithCompletion:]_block_invoke.115
+ __68-[CDPStateController shouldPerformRepairWithOptionForceFetch:error:]_block_invoke.55
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.65
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.65.cold.1
+ __70-[CDPStateController generateEscrowRecordReportUsingCache:completion:]_block_invoke.58
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.76
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.81
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.81.cold.1
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.60
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.60.cold.1
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.106
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.106.cold.1
+ __74-[CDPStateController updateLastSilentEscrowRecordRepairAttemptDate:error:]_block_invoke.117
+ __76-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:error:]_block_invoke.110
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.101
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.101.cold.1
+ __81-[CDPStateController shouldPerformAuthenticatedRepairWithOptionForceFetch:error:]_block_invoke.56
+ __81-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:completion:]_block_invoke.113
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.133
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.133.cold.1
+ __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.74
+ ___28+[CDPUtilities isPDPEnabled]_block_invoke
+ ___51-[CDPStateController repairPDPStateWithCompletion:]_block_invoke
+ ___66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke
+ ___67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke
+ ___73-[CDPProtectedCloudStorageProxyImpl pdpPCSDBRSetupIdentities:completion:]_block_invoke
+ ___73-[CDPProtectedCloudStorageProxyImpl pdpPCSResetProtectedData:completion:]_block_invoke
+ ___76-[CDPProtectedCloudStorageProxyImpl pdpPCSDBRValidateIdentities:completion:]_block_invoke
+ ___79-[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishChangePassword:completion:]_block_invoke
+ ___81-[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishRepairIdentities:completion:]_block_invoke
+ ___block_descriptor_48_e8_32s40bs_e37_v32?0Q8"NSDictionary"16"NSError"24l
+ ___block_descriptor_56_e8_32bs_e23_v32?0Q8Q16"NSError"24l
+ ___block_descriptor_56_e8_32bs_e23_v32?0q8q16"NSError"24l
+ ___block_descriptor_56_e8_32bs_e40_v40?0Q8Q16"NSDictionary"24"NSError"32l
+ ___block_descriptor_56_e8_32bs_e40_v40?0q8q16"NSDictionary"24"NSError"32l
+ ___block_descriptor_56_e8_32s40r48r_e34_v24?0"NSDictionary"8"NSError"16l
+ __block_literal_global.119
+ __block_literal_global.167
+ __block_literal_global.72
+ __block_literal_global.82
+ __block_literal_global.86
+ __block_literal_global.90
+ __block_literal_global.94
+ _kCDPAnalyticsNativeIntermissionAPIEvent
+ _kCDPAnalyticsNativeIntermissionAuthRequiredEvent
+ _kCDPAnalyticsNativeIntermissionFinishEvent
+ _kCDPAnalyticsNativeIntermissionStartEvent
+ _kCDPAnalyticsNativeIntermissionUnavailableEvent
+ _kCDPAnalyticsPDPChangePasswordEvent
+ _kCDPAnalyticsPDPEligibility
+ _kCDPAnalyticsPDPHealth
+ _kCDPAnalyticsPDPPasswordValidationEvent
+ _kCDPAnalyticsPDPRepairFinishEvent
+ _kCDPAnalyticsPDPRepairStartEvent
+ _kCDPAnalyticsPDPSetupIdentitiesEvent
+ _kCDPEventCountry
+ _kPCSAuthenticateAppleID
+ _kPCSSetupPasswordGeneration
+ _kPCSSetupRawPassword
+ _kPCSSetupVerifierIterationCount
+ _kPCSSetupVerifierProtocol
+ _kPCSSetupVerifierSalt
+ _objc_msgSend$_parsePDPStateFromRawState:
+ _objc_msgSend$_rawPDPHealthForAccount:
+ _objc_msgSend$_recoveryMethodAvailable
+ _objc_msgSend$_updatePDPAttributesFromAccountCache
+ _objc_msgSend$_updatePDPAttributesFromAccountCacheWithAccount:
+ _objc_msgSend$_updatePDPWithAuthenticationResults:
+ _objc_msgSend$createPDPLivenessDictionaryWithContext:completion:
+ _objc_msgSend$forceInteractiveCDPPDPRepair
+ _objc_msgSend$initWithEventName:eventCategory:initData:altDSID:
+ _objc_msgSend$isPDPEnabled
+ _objc_msgSend$isPDPStateEligible
+ _objc_msgSend$passwordVersion
+ _objc_msgSend$passwordVersionForAccount:
+ _objc_msgSend$pdpHealth
+ _objc_msgSend$pdpState
+ _objc_msgSend$pdpStateValueForAccount:
+ _objc_msgSend$repairPDPStateWithContext:completion:
+ _objc_msgSend$repairPDPStateWithContext:uiProvider:completion:
+ _objc_msgSend$setAccountIsDBR:
+ _objc_msgSend$srpIteration
+ _objc_msgSend$srpProtocol
+ _objc_msgSend$srpProtocolForAccount:
+ _objc_msgSend$srpSalt
+ _objc_msgSend$validatePDPIdentitiesWithContext:uiProvider:completion:
+ isPDPEnabled.enabled
+ isPDPEnabled.once
- GCC_except_table103
- GCC_except_table106
- GCC_except_table113
- GCC_except_table120
- GCC_except_table129
- GCC_except_table135
- GCC_except_table142
- GCC_except_table145
- GCC_except_table148
- GCC_except_table151
- GCC_except_table154
- GCC_except_table160
- GCC_except_table39
- GCC_except_table40
- GCC_except_table54
- GCC_except_table69
- GCC_except_table72
- GCC_except_table75
- GCC_except_table80
- OBJC_IVAR_$_CDPContext._isProxSignIn
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.62
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.62.cold.1
- __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.80
- __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.66
- __54-[CDPStateController isRecoveryKeyAvailableWithError:]_block_invoke.67
- __59-[CDPStateController isRecoveryKeyAvailableWithCompletion:]_block_invoke.68
- __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.45
- __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.45.cold.1
- __60-[CDPStateController isWalrusRecoveryKeyAvailableWithError:]_block_invoke.70
- __65-[CDPStateController isWalrusRecoveryKeyAvailableWithCompletion:]_block_invoke.71
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.46
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.46.cold.1
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.51
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.51.cold.1
- __66-[CDPStateController startSilentEscrowRecordRepairWithCompletion:]_block_invoke.112
- __68-[CDPStateController performSilentEscrowRecordRepairWithCompletion:]_block_invoke.113
- __68-[CDPStateController shouldPerformRepairWithOptionForceFetch:error:]_block_invoke.53
- __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.63
- __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.63.cold.1
- __70-[CDPStateController generateEscrowRecordReportUsingCache:completion:]_block_invoke.56
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.74
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.79
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.79.cold.1
- __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.58
- __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.58.cold.1
- __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.104
- __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.104.cold.1
- __74-[CDPStateController updateLastSilentEscrowRecordRepairAttemptDate:error:]_block_invoke.115
- __76-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:error:]_block_invoke.108
- __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.99
- __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.99.cold.1
- __81-[CDPStateController shouldPerformAuthenticatedRepairWithOptionForceFetch:error:]_block_invoke.54
- __81-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:completion:]_block_invoke.111
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.123
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.123.cold.1
- __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.72
- __block_literal_global.117
- __block_literal_global.163
- __block_literal_global.80
- __block_literal_global.84
- __block_literal_global.88
- __block_literal_global.92

```
