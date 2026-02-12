## CoreCDP

> `/System/Library/PrivateFrameworks/CoreCDP.framework/Versions/A/CoreCDP`

```diff

-413.0.0.0.0
-  __TEXT.__text: 0x58a58
-  __TEXT.__auth_stubs: 0xea0
-  __TEXT.__objc_methlist: 0x3a8c
-  __TEXT.__const: 0x1304
-  __TEXT.__gcc_except_tab: 0x1288
-  __TEXT.__oslogstring: 0x9048
-  __TEXT.__cstring: 0x5f9d
+416.125.7.0.0
+  __TEXT.__text: 0x53798
+  __TEXT.__auth_stubs: 0xe30
+  __TEXT.__objc_methlist: 0x3714
+  __TEXT.__const: 0x1334
+  __TEXT.__gcc_except_tab: 0x1160
+  __TEXT.__oslogstring: 0x8628
+  __TEXT.__cstring: 0x559f
   __TEXT.__dlopen_cstrs: 0x68
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x15b8
-  __TEXT.__objc_classname: 0x71f
-  __TEXT.__objc_methname: 0x9213
-  __TEXT.__objc_methtype: 0x1c8e
-  __TEXT.__objc_stubs: 0x4f40
-  __DATA_CONST.__got: 0x4c8
-  __DATA_CONST.__const: 0x1e78
+  __TEXT.__unwind_info: 0x14d8
+  __TEXT.__objc_classname: 0x718
+  __TEXT.__objc_methname: 0x882b
+  __TEXT.__objc_methtype: 0x1a3d
+  __TEXT.__objc_stubs: 0x4b00
+  __DATA_CONST.__got: 0x490
+  __DATA_CONST.__const: 0x1d90
   __DATA_CONST.__objc_classlist: 0x1a8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0xa8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2170
+  __DATA_CONST.__objc_selrefs: 0x1f90
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x90
-  __AUTH_CONST.__auth_got: 0x760
+  __AUTH_CONST.__auth_got: 0x728
   __AUTH_CONST.__auth_ptr: 0x20
-  __AUTH_CONST.__const: 0x1870
-  __AUTH_CONST.__cfstring: 0x3e00
-  __AUTH_CONST.__objc_const: 0x8890
+  __AUTH_CONST.__const: 0x16b0
+  __AUTH_CONST.__cfstring: 0x35e0
+  __AUTH_CONST.__objc_const: 0x84a8
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH.__objc_data: 0x6e0
-  __DATA.__objc_ivar: 0x304
-  __DATA.__data: 0x1108
-  __DATA.__bss: 0xd9
+  __DATA.__objc_ivar: 0x2c8
+  __DATA.__data: 0x1110
+  __DATA.__bss: 0xd1
   __DATA.__common: 0x20
   __DATA_DIRTY.__objc_data: 0x9b0
   __DATA_DIRTY.__data: 0x8
-  __DATA_DIRTY.__bss: 0x128
+  __DATA_DIRTY.__bss: 0x110
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 890327C0-B191-3E3B-A86F-6F4C04CE73DF
-  Functions: 2350
-  Symbols:   5304
+  UUID: 501D2692-8CF5-3431-A144-53C981C0F161
+  Functions: 2236
+  Symbols:   5076
   CStrings:  0
 
Symbols:
+ +[CDPStringUtilities isValidKeyLength:expectedLength:withSeparator:]
+ +[CDPStringUtilities keyWithGrouping:groupLength:separator:]
+ +[CDPStringUtilities sanitizedKeyInput:]
+ GCC_except_table103
+ GCC_except_table106
+ GCC_except_table113
+ GCC_except_table120
+ GCC_except_table129
+ GCC_except_table135
+ GCC_except_table142
+ GCC_except_table145
+ GCC_except_table148
+ GCC_except_table151
+ GCC_except_table154
+ GCC_except_table160
+ GCC_except_table39
+ GCC_except_table40
+ GCC_except_table54
+ GCC_except_table69
+ GCC_except_table72
+ GCC_except_table75
+ GCC_except_table80
+ OBJC_IVAR_$_CDPContext._isProxSignIn
+ _OBJC_CLASS_$_CDPStringUtilities
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_METACLASS_$_CDPStringUtilities
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.62
+ __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.62.cold.1
+ __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.80
+ __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.66
+ __54-[CDPStateController isRecoveryKeyAvailableWithError:]_block_invoke.67
+ __59-[CDPStateController isRecoveryKeyAvailableWithCompletion:]_block_invoke.68
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.45
+ __59-[CDPStateController startCircleApplicationApprovalServer:]_block_invoke.45.cold.1
+ __60-[CDPStateController isWalrusRecoveryKeyAvailableWithError:]_block_invoke.70
+ __65-[CDPStateController isWalrusRecoveryKeyAvailableWithCompletion:]_block_invoke.71
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.46
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.46.cold.1
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.51
+ __65-[CDPStateController localSecretChangedTo:secretType:completion:]_block_invoke.51.cold.1
+ __66-[CDPStateController startSilentEscrowRecordRepairWithCompletion:]_block_invoke.112
+ __68-[CDPStateController performSilentEscrowRecordRepairWithCompletion:]_block_invoke.113
+ __68-[CDPStateController shouldPerformRepairWithOptionForceFetch:error:]_block_invoke.53
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.63
+ __69-[CDPStateController authenticateAndDeleteRecoveryKeyWithCompletion:]_block_invoke.63.cold.1
+ __70-[CDPStateController generateEscrowRecordReportUsingCache:completion:]_block_invoke.56
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.74
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.79
+ __72-[CDPStateController anyRecoveryKeysAreOctagonDistrustedWithCompletion:]_block_invoke.79.cold.1
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.58
+ __74-[CDPStateController authenticateAndGenerateNewRecoveryKeyWithCompletion:]_block_invoke.58.cold.1
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.104
+ __74-[CDPStateController deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.104.cold.1
+ __74-[CDPStateController updateLastSilentEscrowRecordRepairAttemptDate:error:]_block_invoke.115
+ __76-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:error:]_block_invoke.108
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.99
+ __80-[CDPStateController fetchEscrowRecordDevicesWithContext:usingCache:completion:]_block_invoke.99.cold.1
+ __81-[CDPStateController shouldPerformAuthenticatedRepairWithOptionForceFetch:error:]_block_invoke.54
+ __81-[CDPStateController shouldPerformSilentEscrowRecordRepairUsingCache:completion:]_block_invoke.111
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.123
+ __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.123.cold.1
+ __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.72
+ __OBJC_$_CLASS_METHODS_CDPStringUtilities
+ __OBJC_CLASS_RO_$_CDPStringUtilities
+ __OBJC_METACLASS_RO_$_CDPStringUtilities
+ ___der_key_ephdm
+ __block_literal_global.117
+ __block_literal_global.163
+ __block_literal_global.80
+ __block_literal_global.84
+ __block_literal_global.88
+ __block_literal_global.92
+ _der_key_ephdm
+ _objc_msgSend$alphanumericCharacterSet
+ _objc_msgSend$characterAtIndex:
+ _objc_msgSend$characterIsMember:
+ _objc_msgSend$stringWithCharacters:length:
+ _objc_msgSend$substringWithRange:
+ _objc_msgSend$uppercaseString
- +[CDPEDPConfigProvider sharedInstance]
- +[CDPEDPConfigProvider sharedInstance].cold.1
- +[CDPFollowUpContext contextForCDPEDPStateRepair]
- +[CDPFollowUpContext contextForCDPEDPStateRepair].cold.1
- +[CDPFollowUpContext contextForEDPStateRepair]
- +[CDPFollowUpContext contextForEDPStateRepair].cold.1
- +[CDPUtilities isGuitarfishEnabled]
- +[CDPUtilities isGuitarfishEnabled].cold.1
- -[CDPCircleProxyImpl synchronizeCircleViews].cold.1
- -[CDPCircleProxyImpl synchronizeCircleViews].cold.2
- -[CDPContext _alwaysPromptForEDPRecoveryToken]
- -[CDPContext _forceEDPReset]
- -[CDPContext _parseEDPStateFromRawState:]
- -[CDPContext _parseEDPStateFromRawState:].cold.1
- -[CDPContext _rawEDPHealthForAccount:]
- -[CDPContext _updateEDPAttributesFromAccountCacheWithAccount:]
- -[CDPContext _updateEDPAttributesFromAccountCacheWithAccount:].cold.1
- -[CDPContext _updateEDPAttributesFromAccountCacheWithAccount:].cold.2
- -[CDPContext _updateEDPAttributesFromAccountCacheWithAccount:].cold.3
- -[CDPContext _updateEDPAttributesFromAccountCache]
- -[CDPContext _updateEDPWithAuthenticationResults:]
- -[CDPContext edpHealth]
- -[CDPContext edpRecoveryToken]
- -[CDPContext edpState]
- -[CDPContext forceInteractiveCDPEDPRepair]
- -[CDPContext interactiveAuthDefaultButtonString]
- -[CDPContext passwordVersion]
- -[CDPContext setEdpHealth:]
- -[CDPContext setEdpRecoveryToken:]
- -[CDPContext setEdpState:]
- -[CDPContext setForceInteractiveCDPEDPRepair:]
- -[CDPContext setInteractiveAuthDefaultButtonString:]
- -[CDPContext setPasswordVersion:]
- -[CDPContext setSrpIteration:]
- -[CDPContext setSrpProtocol:]
- -[CDPContext setSrpSalt:]
- -[CDPContext set_alwaysPromptForEDPRecoveryToken:]
- -[CDPContext set_forceEDPReset:]
- -[CDPContext srpIteration]
- -[CDPContext srpProtocol]
- -[CDPContext srpSalt]
- -[CDPEDPConfigProvider .cxx_destruct]
- -[CDPEDPConfigProvider _extractTokenNameFromConfig:finalize:]
- -[CDPEDPConfigProvider _extractTokenNameFromConfig:finalize:].cold.1
- -[CDPEDPConfigProvider _extractTokenNameFromConfig:finalize:].cold.2
- -[CDPEDPConfigProvider fetchCompleted]
- -[CDPEDPConfigProvider fetchConfig]
- -[CDPEDPConfigProvider setFetchCompleted:]
- -[CDPEDPConfigProvider setTokenName:]
- -[CDPEDPConfigProvider setTokenNameMedium:]
- -[CDPEDPConfigProvider setTokenNameTitle:]
- -[CDPEDPConfigProvider tokenNameMedium]
- -[CDPEDPConfigProvider tokenNameTitle]
- -[CDPEDPConfigProvider tokenName]
- -[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishChangePassword:completion:]
- -[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishGetRecoveryTokenInfo:completion:]
- -[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishRepairIdentities:completion:]
- -[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishSetupIdentities:completion:]
- -[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishValidateIdentities:completion:]
- -[CDPProtectedCloudStorageProxyImpl edpPCSResetProtectedData:completion:]
- -[CDPRemoteDeviceSecretValidator repairEDPStateWithContext:completion:]
- -[CDPRemoteDeviceSecretValidator validateEDPRecoveryToken:withContext:completion:]
- -[CDPSOSCircleProxyImpl synchronizeCircleViews].cold.2
- -[CDPSOSCircleProxyImpl synchronizeCircleViews].cold.3
- -[CDPStateController createEDPLivenessDictionaryWithContext:error:]
- -[CDPStateController fetchEDPTokenWithCompletion:]
- -[CDPStateController repairEDPStateWithCompletion:]
- -[CDPStateController validateEDPIdentitiesWithContext:completion:]
- -[CDPStateUIProviderProxy cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]
- -[CDPToolFakeUIProvider cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]
- -[CDPToolFakeUIProvider recoveryToken]
- -[CDPToolFakeUIProvider setRecoveryToken:]
- -[NSError(CDP) cdp_indicatesEDPRecoveryTokenIsNeeded]
- GCC_except_table104
- GCC_except_table107
- GCC_except_table114
- GCC_except_table121
- GCC_except_table128
- GCC_except_table133
- GCC_except_table143
- GCC_except_table146
- GCC_except_table149
- GCC_except_table152
- GCC_except_table155
- GCC_except_table162
- GCC_except_table164
- GCC_except_table167
- GCC_except_table172
- GCC_except_table175
- GCC_except_table32
- GCC_except_table48
- GCC_except_table49
- GCC_except_table50
- GCC_except_table51
- GCC_except_table66
- GCC_except_table73
- GCC_except_table76
- GCC_except_table79
- OBJC_IVAR_$_CDPContext.__alwaysPromptForEDPRecoveryToken
- OBJC_IVAR_$_CDPContext.__forceEDPReset
- OBJC_IVAR_$_CDPContext._edpHealth
- OBJC_IVAR_$_CDPContext._edpRecoveryToken
- OBJC_IVAR_$_CDPContext._edpState
- OBJC_IVAR_$_CDPContext._forceInteractiveCDPEDPRepair
- OBJC_IVAR_$_CDPContext._interactiveAuthDefaultButtonString
- OBJC_IVAR_$_CDPContext._passwordVersion
- OBJC_IVAR_$_CDPContext._srpIteration
- OBJC_IVAR_$_CDPContext._srpProtocol
- OBJC_IVAR_$_CDPContext._srpSalt
- OBJC_IVAR_$_CDPEDPConfigProvider._fetchCompleted
- OBJC_IVAR_$_CDPEDPConfigProvider._tokenName
- OBJC_IVAR_$_CDPEDPConfigProvider._tokenNameMedium
- OBJC_IVAR_$_CDPEDPConfigProvider._tokenNameTitle
- OBJC_IVAR_$_CDPToolFakeUIProvider._recoveryToken
- _AKEDPStateKey
- _AKPasswordVersionKey
- _AKSRPIterationCountKey
- _AKSRPProtocolKey
- _AKSRPSaltKey
- _CDPEDPCofigKey
- _CDPEDPTokenKey
- _CDPEDPTokenMediumKey
- _CDPEDPTokenTitleKey
- _CDPReplaceEDPTokens
- _CDP_FOLLOWUP_CDP_EDP_REPAIR
- _CDP_FOLLOWUP_EDP_ONLY_REPAIR
- _OBJC_CLASS_$_AKGlobalConfig
- _OBJC_CLASS_$_CDPEDPConfigProvider
- _OBJC_METACLASS_$_CDPEDPConfigProvider
- _PCSGuitarfishChangePassword
- _PCSGuitarfishGetRecoveryTokenInfo
- _PCSGuitarfishRepairIdentities
- _PCSGuitarfishResetProtectedData
- _PCSGuitarfishSetupIdentities
- _PCSGuitarfishValidateIdentities
- _SecureBackupIsGuitarfishEnabled
- __116-[CDPToolFakeUIProvider cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]_block_invoke.cold.1
- __118-[CDPStateUIProviderProxy cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]_block_invoke.cold.1
- __118-[CDPStateUIProviderProxy cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]_block_invoke.cold.2
- __35+[CDPUtilities isGuitarfishEnabled]_block_invoke.cold.1
- __35-[CDPEDPConfigProvider fetchConfig]_block_invoke.30
- __35-[CDPEDPConfigProvider fetchConfig]_block_invoke.30.cold.1
- __35-[CDPEDPConfigProvider fetchConfig]_block_invoke.cold.1
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64
- __45-[CDPStateController generateNewRecoveryKey:]_block_invoke.64.cold.1
- __48-[CDPStateController generateRandomRecoveryKey:]_block_invoke.82
- __49-[CDPStateController deleteRecoveryKeyWithError:]_block_invoke.68
- __50-[CDPStateController fetchEDPTokenWithCompletion:]_block_invoke.124
- __50-[CDPStateController fetchEDPTokenWithCompletion:]_block_invoke.125
- __50-[CDPStateController fetchEDPTokenWithCompletion:]_block_invoke.cold.1
- __51-[CDPStateController repairEDPStateWithCompletion:]_block_invoke.43
- __51-[CDPStateController repairEDPStateWithCompletion:]_block_invoke.44
- __51-[CDPStateController repairEDPStateWithCompletion:]_block_invoke.44.cold.1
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
- __66-[CDPStateController validateEDPIdentitiesWithContext:completion:]_block_invoke.123
- __66-[CDPStateController validateEDPIdentitiesWithContext:completion:]_block_invoke.123.cold.1
- __66-[CDPStateController validateEDPIdentitiesWithContext:completion:]_block_invoke.cold.1
- __67-[CDPStateController createEDPLivenessDictionaryWithContext:error:]_block_invoke.131
- __67-[CDPStateController createEDPLivenessDictionaryWithContext:error:]_block_invoke.cold.1
- __67-[CDPStateController createEDPLivenessDictionaryWithContext:error:]_block_invoke.cold.2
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
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.137
- __82-[CDPStateController performEscrowRecordCheckWithContext:isBackground:completion:]_block_invoke.137.cold.1
- __82-[CDPStateController verifyRecoveryKeyObservingSystemsHaveMatchingStateWithError:]_block_invoke.74
- __OBJC_$_CLASS_METHODS_CDPEDPConfigProvider
- __OBJC_$_INSTANCE_METHODS_CDPEDPConfigProvider
- __OBJC_$_INSTANCE_VARIABLES_CDPEDPConfigProvider
- __OBJC_$_PROP_LIST_CDPEDPConfigProvider
- __OBJC_CLASS_RO_$_CDPEDPConfigProvider
- __OBJC_METACLASS_RO_$_CDPEDPConfigProvider
- ___116-[CDPToolFakeUIProvider cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]_block_invoke
- ___118-[CDPStateUIProviderProxy cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:]_block_invoke
- ___35+[CDPUtilities isGuitarfishEnabled]_block_invoke
- ___35-[CDPEDPConfigProvider fetchConfig]_block_invoke
- ___38+[CDPEDPConfigProvider sharedInstance]_block_invoke
- ___50-[CDPStateController fetchEDPTokenWithCompletion:]_block_invoke
- ___50-[CDPStateController fetchEDPTokenWithCompletion:]_block_invoke_2
- ___51-[CDPStateController repairEDPStateWithCompletion:]_block_invoke
- ___61-[CDPEDPConfigProvider _extractTokenNameFromConfig:finalize:]_block_invoke
- ___66-[CDPStateController validateEDPIdentitiesWithContext:completion:]_block_invoke
- ___67-[CDPStateController createEDPLivenessDictionaryWithContext:error:]_block_invoke
- ___73-[CDPProtectedCloudStorageProxyImpl edpPCSResetProtectedData:completion:]_block_invoke
- ___79-[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishChangePassword:completion:]_block_invoke
- ___80-[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishSetupIdentities:completion:]_block_invoke
- ___81-[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishRepairIdentities:completion:]_block_invoke
- ___83-[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishValidateIdentities:completion:]_block_invoke
- ___85-[CDPProtectedCloudStorageProxyImpl edpPCSGuitarfishGetRecoveryTokenInfo:completion:]_block_invoke
- ___block_descriptor_40_e8_32s_e34_v24?0"NSDictionary"8"NSError"16l
- ___block_descriptor_48_e8_32s40bs_e29_v24?0"NSArray"8"NSError"16l
- ___block_descriptor_48_e8_32s40bs_e37_v32?0Q8"NSDictionary"16"NSError"24l
- ___block_descriptor_56_e8_32bs_e23_v32?0Q8Q16"NSError"24l
- ___block_descriptor_56_e8_32bs_e35_v40?0Q8Q16"NSArray"24"NSError"32l
- ___block_descriptor_56_e8_32bs_e40_v40?0Q8Q16"NSDictionary"24"NSError"32l
- ___block_descriptor_56_e8_32bs_e48_v48?0Q8Q16"NSArray"24"NSString"32"NSError"40l
- ___block_descriptor_56_e8_32s40r48r_e34_v24?0"NSDictionary"8"NSError"16l
- __block_literal_global.119
- __block_literal_global.186
- __block_literal_global.72
- __block_literal_global.82
- __block_literal_global.86
- __block_literal_global.90
- __block_literal_global.94
- _kCDPAnalyticsEDPChangePasswordEvent
- _kCDPAnalyticsEDPEligibility
- _kCDPAnalyticsEDPHealth
- _kCDPAnalyticsEDPPasswordValidationEvent
- _kCDPAnalyticsEDPRecoveryTokenDontHaveKeyAlertEscapeOptionTappedEvent
- _kCDPAnalyticsEDPRecoveryTokenDontHaveKeyAlertPresentedEvent
- _kCDPAnalyticsEDPRecoveryTokenEntryScreenEscapeOptionTappedEvent
- _kCDPAnalyticsEDPRecoveryTokenEntryScreenLandingEvent
- _kCDPAnalyticsEDPRecoveryTokenFetchEvent
- _kCDPAnalyticsEDPRecoveryTokenInformationalScreenEscapeOptionTappedEvent
- _kCDPAnalyticsEDPRecoveryTokenInformationalScreenLandingEvent
- _kCDPAnalyticsEDPRecoveryTokenValidationEvent
- _kCDPAnalyticsEDPRepairFinishEvent
- _kCDPAnalyticsEDPRepairStartEvent
- _kCDPAnalyticsEDPResetProtectedDataEvent
- _kCDPAnalyticsEDPSendRecoveryTokenEvent
- _kCDPAnalyticsEDPSetupIdentitiesEvent
- _kCDPAnalyticsEDPSpyglassPaneEmailButtonTappedEvent
- _kCDPAnalyticsEDPSpyglassPaneLandingEvent
- _kCDPEventCountry
- _kEDPDataAccessDontHaveDataAccessKey
- _kEDPDataAccessDontHaveKey
- _kEDPDataAccessTryAgainLater
- _kPCSSetupRawPassword
- _objc_msgSend$_extractTokenNameFromConfig:finalize:
- _objc_msgSend$_parseEDPStateFromRawState:
- _objc_msgSend$_rawEDPHealthForAccount:
- _objc_msgSend$_updateEDPAttributesFromAccountCache
- _objc_msgSend$_updateEDPAttributesFromAccountCacheWithAccount:
- _objc_msgSend$_updateEDPWithAuthenticationResults:
- _objc_msgSend$cdpContext:promptForEDPRecoveryTokenWithValidator:successfulCDPRecoveryContinuationHandler:
- _objc_msgSend$cdp_indicatesEDPRecoveryTokenIsNeeded
- _objc_msgSend$componentsSeparatedByString:
- _objc_msgSend$createEDPLivenessDictionaryWithContext:completion:
- _objc_msgSend$edpHealth
- _objc_msgSend$edpRecoveryToken
- _objc_msgSend$edpState
- _objc_msgSend$edpStateForAccount:
- _objc_msgSend$fetchCompleted
- _objc_msgSend$fetchEDPTokenForContext:completion:
- _objc_msgSend$fetchGlobalConfigUsingCachePolicy:completion:
- _objc_msgSend$forceInteractiveCDPEDPRepair
- _objc_msgSend$isBeneficiaryFlow
- _objc_msgSend$isGuitarfishEnabled
- _objc_msgSend$passwordVersion
- _objc_msgSend$passwordVersionForAccount:
- _objc_msgSend$removeThisDeviceFromCircle:
- _objc_msgSend$repairEDPStateWithContext:completion:
- _objc_msgSend$repairEDPStateWithContext:uiProvider:completion:
- _objc_msgSend$replaceToken:withConfigToken:fallbackToken:
- _objc_msgSend$setAccountIsGuitarfish:
- _objc_msgSend$setFetchCompleted:
- _objc_msgSend$setTokenName:
- _objc_msgSend$setTokenNameMedium:
- _objc_msgSend$setTokenNameTitle:
- _objc_msgSend$srpIteration
- _objc_msgSend$srpProtocol
- _objc_msgSend$srpProtocolForAccount:
- _objc_msgSend$srpSalt
- _objc_msgSend$tokenName
- _objc_msgSend$tokenNameMedium
- _objc_msgSend$tokenNameTitle
- _objc_msgSend$validateEDPIdentitiesWithContext:uiProvider:completion:
- _objc_msgSend$validateEDPRecoveryToken:withContext:completion:
- isGuitarfishEnabled.enabled
- isGuitarfishEnabled.once
- sharedInstance.instance

```
