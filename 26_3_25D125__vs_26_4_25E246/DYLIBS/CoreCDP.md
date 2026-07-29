## CoreCDP

> `/System/Library/PrivateFrameworks/CoreCDP.framework/Versions/A/CoreCDP`

```diff

-416.325.4.0.0
-  __TEXT.__text: 0x57240
+416.475.12.0.0
+  __TEXT.__text: 0x553a4
   __TEXT.__auth_stubs: 0xe90
-  __TEXT.__objc_methlist: 0x3954
-  __TEXT.__const: 0x1334
-  __TEXT.__gcc_except_tab: 0x1248
-  __TEXT.__oslogstring: 0x8da3
-  __TEXT.__cstring: 0x5ab4
+  __TEXT.__objc_methlist: 0x39e4
+  __TEXT.__const: 0x13a4
+  __TEXT.__gcc_except_tab: 0x1300
+  __TEXT.__oslogstring: 0x9087
+  __TEXT.__cstring: 0x5f53
   __TEXT.__dlopen_cstrs: 0x68
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x1580
-  __TEXT.__objc_classname: 0x719
-  __TEXT.__objc_methname: 0x8ef5
-  __TEXT.__objc_methtype: 0x1b9a
-  __TEXT.__objc_stubs: 0x4e00
+  __TEXT.__unwind_info: 0x1680
+  __TEXT.__objc_classname: 0x71d
+  __TEXT.__objc_methname: 0x90d0
+  __TEXT.__objc_methtype: 0x1bde
+  __TEXT.__objc_stubs: 0x4e80
   __DATA_CONST.__got: 0x4e0
   __DATA_CONST.__const: 0x1e20
   __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2108
+  __DATA_CONST.__objc_selrefs: 0x2160
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x90
   __AUTH_CONST.__auth_got: 0x758
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x17f0
-  __AUTH_CONST.__cfstring: 0x3a80
-  __AUTH_CONST.__objc_const: 0x86f0
+  __AUTH_CONST.__const: 0x1940
+  __AUTH_CONST.__cfstring: 0x3ac0
+  __AUTH_CONST.__objc_const: 0x8778
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x6e0
-  __DATA.__objc_ivar: 0x2ec
-  __DATA.__data: 0x1110
-  __DATA.__bss: 0xe1
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0x2f4
+  __DATA.__data: 0x1118
+  __DATA.__bss: 0xf9
   __DATA.__common: 0x20
-  __DATA_DIRTY.__objc_data: 0x9b0
+  __DATA_DIRTY.__objc_data: 0x1040
   __DATA_DIRTY.__data: 0x8
   __DATA_DIRTY.__bss: 0x110
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 37E0E6B5-3C5D-3F97-A43D-79E6B2C43079
-  Functions: 2309
-  Symbols:   5231
+  UUID: 9E9A28D5-1573-3494-AE77-852C2123C4BC
+  Functions: 2374
+  Symbols:   5369
   CStrings:  0
 
Symbols:
+ +[CDPUtilities isDBRTwoEnabled]
+ +[CDPUtilities isDBRTwoEnabled].cold.1
+ -[CDPContext interactiveAuthForceModalPresentation]
+ -[CDPContext setInteractiveAuthForceModalPresentation:]
+ -[CDPContext setSrpVerifier:]
+ -[CDPContext srpVerifier]
+ -[CDPProtectedCloudStorageProxyImpl generatePDPBlob:completion:]
+ -[CDPProtectedCloudStorageProxyImpl generatePDPBlob:completion:].cold.1
+ -[CDPProtectedCloudStorageProxyImpl healBrokenADPEnablementWithAccountIdentifier:parameters:completion:]
+ -[CDPProtectedCloudStorageProxyImpl healBrokenADPEnablementWithAccountIdentifier:parameters:completion:].cold.1
+ -[CDPProtectedCloudStorageProxyImpl healBrokenADPEnablementWithAccountIdentifier:parameters:completion:].cold.2
+ -[CDPProtectedCloudStorageProxyImpl pdpPCSDBRRepairIdentities:completion:]
+ -[CDPStateController _performPDPBlobGenerationWithCompletionHandler:]
+ -[CDPStateController generatePDPBlobWithCompletion:]
+ -[NSError(PDP) cdp_isPDPPasswordRequiredError]
+ GCC_except_table102
+ GCC_except_table106
+ GCC_except_table120
+ GCC_except_table127
+ GCC_except_table131
+ GCC_except_table134
+ GCC_except_table138
+ GCC_except_table153
+ GCC_except_table161
+ GCC_except_table171
+ GCC_except_table173
+ GCC_except_table176
+ GCC_except_table179
+ GCC_except_table35
+ GCC_except_table47
+ GCC_except_table56
+ GCC_except_table60
+ GCC_except_table68
+ GCC_except_table72
+ GCC_except_table83
+ GCC_except_table86
+ GCC_except_table89
+ GCC_except_table94
+ GCC_except_table98
+ OBJC_IVAR_$_CDPContext._interactiveAuthForceModalPresentation
+ OBJC_IVAR_$_CDPContext._srpVerifier
+ _OUTLINED_FUNCTION_76
+ _OUTLINED_FUNCTION_77
+ _OUTLINED_FUNCTION_78
+ _OUTLINED_FUNCTION_79
+ _OUTLINED_FUNCTION_80
+ _OUTLINED_FUNCTION_81
+ _OUTLINED_FUNCTION_82
+ _OUTLINED_FUNCTION_83
+ _OUTLINED_FUNCTION_84
+ _OUTLINED_FUNCTION_85
+ _OUTLINED_FUNCTION_86
+ _OUTLINED_FUNCTION_87
+ _OUTLINED_FUNCTION_88
+ _OUTLINED_FUNCTION_89
+ _PCSDBRRepairIdentities
+ _PCSGenerateDBRBlob
+ _ProtectedCloudStorageLibrary
+ __31+[CDPUtilities isDBRTwoEnabled]_block_invoke.cold.1
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.78
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.78.cold.1
+ __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.96
+ __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.82
+ __52-[CDPStateController generatePDPBlobWithCompletion:]_block_invoke.50
+ __52-[CDPStateController generatePDPBlobWithCompletion:]_block_invoke.54
+ __52-[CDPStateController generatePDPBlobWithCompletion:]_block_invoke_2.53
+ __54-[CDPStateController isRecoveryKeyAvailableWithError:]_block_invoke.83
+ __59-[CDPStateController isRecoveryKeyAvailableWithCompletion:]_block_invoke.84
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.61
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.61.cold.1
+ __60-[CDPStateController isWalrusRecoveryKeyAvailableWithError:]_block_invoke.86
+ __65-[CDPStateController isWalrusRecoveryKeyAvailableWithCompletion:]_block_invoke.87
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.62
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.62.cold.1
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.67
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.67.cold.1
+ __66-[CDPStateController startSilentEscrowRecordRepairWithCompletion:]_block_invoke.128
+ __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.137
+ __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.137.cold.1
+ __67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke.141
+ __68-[CDPStateController performSilentEscrowRecordRepairWithCompletion:]_block_invoke.129
+ __68-[CDPStateController shouldPerformRepairWithOptionForceFetch:error:]_block_invoke.69
+ __69-[CDPStateController _performPDPBlobGenerationWithCompletionHandler:]_block_invoke.48
+ __69-[CDPStateController _performPDPBlobGenerationWithCompletionHandler:]_block_invoke.48.cold.1
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.79
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.79.cold.1
+ __70-[CDPStateController generateEscrowRecordReportUsingCache:completion:]_block_invoke.72
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.90
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.95
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.95.cold.1
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.74
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.74.cold.1
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.119
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.119.cold.1
+ __74-[CDPStateController updateLastSilentEscrowRecordRepairAttemptDate:error:]_block_invoke.131
+ __76-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:error:]_block_invoke.124
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.114
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.114.cold.1
+ __81-[CDPStateController shouldPerformAuthenticatedRepairWithOptionForceFetch:error:]_block_invoke.70
+ __81-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:completion:]_block_invoke.127
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.147
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.147.cold.1
+ __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.88
+ __OBJC_$_INSTANCE_METHODS_NSError(CoreCDP|PDP|CDP)
+ ___31+[CDPUtilities isDBRTwoEnabled]_block_invoke
+ ___46-[NSError(PDP) cdp_isPDPPasswordRequiredError]_block_invoke
+ ___52-[CDPStateController generatePDPBlobWithCompletion:]_block_invoke
+ ___52-[CDPStateController generatePDPBlobWithCompletion:]_block_invoke_2
+ ___64-[CDPProtectedCloudStorageProxyImpl generatePDPBlob:completion:]_block_invoke
+ ___69-[CDPStateController _performPDPBlobGenerationWithCompletionHandler:]_block_invoke
+ ___74-[CDPProtectedCloudStorageProxyImpl pdpPCSDBRRepairIdentities:completion:]_block_invoke
+ ___block_descriptor_48_e8_32bs40r_e30_v24?0"NSString"8"NSError"16l
+ ___block_descriptor_48_e8_32s40r_e25_v16?0?<v?"NSError">8l
+ ___block_descriptor_56_e8_32bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_56_e8_32s40bs48r_e5_v8?0l
+ ___block_descriptor_64_e8_32bs40r_e20_v24?08"NSError"16l
+ ___der_key_keybag_type
+ ___getPCSAccountHealWalrusStateSymbolLoc_block_invoke
+ __block_descriptor_tmp.170
+ __block_literal_global.133
+ __block_literal_global.172
+ __block_literal_global.173
+ __block_literal_global.52
+ __block_literal_global.76
+ __block_literal_global.98
+ _der_key_keybag_type
+ _kCDPAnalyticsADPHealingEvent
+ _kCDPAnalyticsPDPState
+ _objc_msgSend$_performPDPBlobGenerationWithCompletionHandler:
+ _objc_msgSend$base64Encoding
+ _objc_msgSend$cdp_anyDescendantErrorDownToMaxDepth:matchesPredicate:
+ _objc_msgSend$generatePDPBlobWithContext:completion:
+ akstest_new_ekwk.cold.1
+ akstest_new_key.cold.1
+ akstest_unwrap_ek.cold.1
+ akstest_unwrap_key.cold.1
+ getPCSAccountHealWalrusStateSymbolLoc.ptr
+ isDBRTwoEnabled.enabled
+ isDBRTwoEnabled.once
- +[CDPFollowUpContext contextForCDPPDPStateRepair]
- +[CDPFollowUpContext contextForCDPPDPStateRepair].cold.1
- -[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishRepairIdentities:completion:]
- GCC_except_table100
- GCC_except_table104
- GCC_except_table107
- GCC_except_table121
- GCC_except_table128
- GCC_except_table133
- GCC_except_table139
- GCC_except_table146
- GCC_except_table152
- GCC_except_table162
- GCC_except_table170
- GCC_except_table37
- GCC_except_table41
- GCC_except_table46
- GCC_except_table58
- GCC_except_table62
- GCC_except_table66
- GCC_except_table73
- GCC_except_table79
- GCC_except_table84
- GCC_except_table88
- GCC_except_table92
- GCC_except_table96
- _CDP_FOLLOWUP_CDP_PDP_REPAIR
- _PCSGuitarfishRepairIdentities
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64.cold.1
- __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.82
- __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.68
- __54-[CDPStateController isRecoveryKeyAvailableWithError:]_block_invoke.69
- __59-[CDPStateController isRecoveryKeyAvailableWithCompletion:]_block_invoke.70
- __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.47
- __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.47.cold.1
- __60-[CDPStateController isWalrusRecoveryKeyAvailableWithError:]_block_invoke.72
- __65-[CDPStateController isWalrusRecoveryKeyAvailableWithCompletion:]_block_invoke.73
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.48
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.48.cold.1
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.53
- __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.53.cold.1
- __66-[CDPStateController startSilentEscrowRecordRepairWithCompletion:]_block_invoke.114
- __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.123
- __66-[CDPStateController validatePDPIdentitiesWithContext:completion:]_block_invoke.123.cold.1
- __67-[CDPStateController createPDPLivenessDictionaryWithContext:error:]_block_invoke.127
- __68-[CDPStateController performSilentEscrowRecordRepairWithCompletion:]_block_invoke.115
- __68-[CDPStateController shouldPerformRepairWithOptionForceFetch:error:]_block_invoke.55
- __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.65
- __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.65.cold.1
- __70-[CDPStateController generateEscrowRecordReportUsingCache:completion:]_block_invoke.58
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.76
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.81
- __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.81.cold.1
- __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.60
- __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.60.cold.1
- __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.106
- __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.106.cold.1
- __74-[CDPStateController updateLastSilentEscrowRecordRepairAttemptDate:error:]_block_invoke.117
- __76-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:error:]_block_invoke.110
- __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.101
- __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.101.cold.1
- __81-[CDPStateController shouldPerformAuthenticatedRepairWithOptionForceFetch:error:]_block_invoke.56
- __81-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:completion:]_block_invoke.113
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.133
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.133.cold.1
- __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.74
- __OBJC_$_INSTANCE_METHODS_NSError(CoreCDP|CDP)
- ___81-[CDPProtectedCloudStorageProxyImpl pdpPCSGuitarfishRepairIdentities:completion:]_block_invoke
- __block_descriptor_tmp.159
- __block_literal_global.119
- __block_literal_global.161
- __block_literal_global.167
- __block_literal_global.82
- _copy_raw_secret
- _fv_init_cred_from_secret
- _kCDPAnalyticsPDPEligibility
- _objc_retainAutoreleaseReturnValue

```
