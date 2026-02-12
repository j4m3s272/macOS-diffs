## CoreCDPInternal

> `/System/Library/PrivateFrameworks/CoreCDPInternal.framework/Versions/A/CoreCDPInternal`

```diff

-416.250.3.0.0
-  __TEXT.__text: 0x8fd80
-  __TEXT.__auth_stubs: 0xf70
-  __TEXT.__objc_methlist: 0x501c
-  __TEXT.__const: 0x7c2
-  __TEXT.__oslogstring: 0x11faa
-  __TEXT.__cstring: 0xcdf3
-  __TEXT.__gcc_except_tab: 0x9d8
+416.325.4.0.0
+  __TEXT.__text: 0x9b464
+  __TEXT.__auth_stubs: 0xf80
+  __TEXT.__objc_methlist: 0x545c
+  __TEXT.__const: 0x822
+  __TEXT.__oslogstring: 0x13dfa
+  __TEXT.__cstring: 0xd503
+  __TEXT.__gcc_except_tab: 0xbe8
   __TEXT.__dlopen_cstrs: 0xbc
-  __TEXT.__constg_swiftt: 0x1c4
-  __TEXT.__swift5_typeref: 0x380
-  __TEXT.__swift5_builtin: 0x50
+  __TEXT.__constg_swiftt: 0x1e4
+  __TEXT.__swift5_typeref: 0x386
+  __TEXT.__swift5_builtin: 0x64
   __TEXT.__swift5_reflstr: 0x69
   __TEXT.__swift5_fieldmd: 0x80
   __TEXT.__swift5_assocty: 0x60
-  __TEXT.__swift5_proto: 0x20
-  __TEXT.__swift5_types: 0x1c
+  __TEXT.__swift5_proto: 0x24
+  __TEXT.__swift5_types: 0x20
   __TEXT.__swift5_capture: 0x200
   __TEXT.__swift_as_entry: 0x60
   __TEXT.__swift_as_ret: 0x58
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x1b98
+  __TEXT.__unwind_info: 0x1d78
   __TEXT.__eh_frame: 0x910
-  __TEXT.__objc_classname: 0xc4e
-  __TEXT.__objc_methname: 0xe504
-  __TEXT.__objc_methtype: 0x25e1
-  __TEXT.__objc_stubs: 0xb820
-  __DATA_CONST.__got: 0xfc8
-  __DATA_CONST.__const: 0x418
-  __DATA_CONST.__objc_classlist: 0x280
+  __TEXT.__objc_classname: 0xc7f
+  __TEXT.__objc_methname: 0xf0e6
+  __TEXT.__objc_methtype: 0x27f4
+  __TEXT.__objc_stubs: 0xc1e0
+  __DATA_CONST.__got: 0x1058
+  __DATA_CONST.__const: 0x4c8
+  __DATA_CONST.__objc_classlist: 0x288
   __DATA_CONST.__objc_catlist: 0x40
-  __DATA_CONST.__objc_protolist: 0x178
+  __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x34d8
+  __DATA_CONST.__objc_selrefs: 0x3788
   __DATA_CONST.__objc_protorefs: 0x50
-  __DATA_CONST.__objc_superrefs: 0x148
-  __DATA_CONST.__objc_arraydata: 0x158
-  __AUTH_CONST.__auth_got: 0x7c8
+  __DATA_CONST.__objc_superrefs: 0x150
+  __DATA_CONST.__objc_arraydata: 0xd8
+  __AUTH_CONST.__auth_got: 0x7d0
   __AUTH_CONST.__auth_ptr: 0x1b8
-  __AUTH_CONST.__const: 0x2950
-  __AUTH_CONST.__cfstring: 0x8400
-  __AUTH_CONST.__objc_const: 0xf2e8
-  __AUTH_CONST.__objc_intobj: 0x150
-  __AUTH_CONST.__objc_arrayobj: 0xa8
-  __AUTH.__objc_data: 0xfd0
+  __AUTH_CONST.__const: 0x2ca0
+  __AUTH_CONST.__cfstring: 0x87e0
+  __AUTH_CONST.__objc_const: 0xfab8
+  __AUTH_CONST.__objc_intobj: 0x168
+  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH.__objc_data: 0x1020
   __AUTH.__data: 0x58
-  __DATA.__objc_ivar: 0x388
-  __DATA.__data: 0x1190
-  __DATA.__bss: 0x470
+  __DATA.__objc_ivar: 0x3a0
+  __DATA.__data: 0x11f0
+  __DATA.__bss: 0x4f0
   __DATA_DIRTY.__objc_data: 0xa10
   __DATA_DIRTY.__data: 0x138
   __DATA_DIRTY.__bss: 0x158

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
+  - /usr/lib/swift/libswiftAccelerate.dylib
   - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftSpatial.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 6DB2265F-C686-3F71-BD70-71C58E90B62C
-  Functions: 2884
-  Symbols:   6563
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: F3E12A20-C753-3308-8B77-38A2143D869E
+  Functions: 3108
+  Symbols:   6983
   CStrings:  0
 
Symbols:
+ -[CDPContext(Daemon) hasSRPPasswordMetadata]
+ -[CDPContext(Daemon) refreshWithSilentAuthWithCompletion:]
+ -[CDPDAccount _iCDPStatusFromNetworkUsing:options:error:]
+ -[CDPDAccount _iCDPStatusFromNetworkUsing:options:error:].cold.1
+ -[CDPDAccount isICDPEnabledForDSID:checkWithServer:].cold.3
+ -[CDPDAnalyticsTransport _appendCountryFieldToEvent:withCurrentEstimates:]
+ -[CDPDAnalyticsTransport _replaceClientNameWithEvent:isIdentifiableApproved:]
+ -[CDPDAnalyticsTransport enforceIdentifiableDataPrivacyComplianceOnEvent:manager:]
+ -[CDPDAnalyticsTransport enforceIdentifiableDataPrivacyComplianceOnEvent:manager:].cold.1
+ -[CDPDAnalyticsTransport enforceIdentifiableDataPrivacyComplianceOnEvent:manager:].cold.2
+ -[CDPDAnalyticsTransport enforceIdentifiableDataPrivacyComplianceOnEvent:manager:].cold.3
+ -[CDPDClientHandler createPDPLivenessDictionaryWithContext:completion:]
+ -[CDPDClientHandler createPDPLivenessDictionaryWithContext:completion:].cold.1
+ -[CDPDClientHandler repairPDPStateWithContext:uiProvider:completion:]
+ -[CDPDClientHandler repairPDPStateWithContext:uiProvider:completion:].cold.1
+ -[CDPDClientHandler validatePDPIdentitiesWithContext:uiProvider:completion:]
+ -[CDPDClientHandler validatePDPIdentitiesWithContext:uiProvider:completion:].cold.1
+ -[CDPDClientHandler validatePDPIdentitiesWithContext:uiProvider:completion:].cold.2
+ -[CDPDFollowUpFactory _followUpItemForPDPOnlyRepairWithContext:]
+ -[CDPDFollowUpFactory _followUpItemForPDPOnlyRepairWithContext:].cold.1
+ -[CDPDFollowUpFactory followUpItemWithContext:].cold.2
+ -[CDPDFollowUpFactory followUpItemWithContext:].cold.3
+ -[CDPDPCSController _pdpContextSetupDictionary]
+ -[CDPDPCSController _renewCredentialsWithError:completion:]
+ -[CDPDPCSController _renewCredentialsWithError:completion:].cold.1
+ -[CDPDPCSController changePasswordWithCompletion:]
+ -[CDPDPCSController changePasswordWithCompletion:].cold.1
+ -[CDPDPCSController repairPDPStateWithCompletion:]
+ -[CDPDPCSController repairPDPStateWithCompletion:].cold.1
+ -[CDPDPCSController repairPDPStateWithCompletion:].cold.2
+ -[CDPDPCSController setupPDPIdentitiesWithCompletion:]
+ -[CDPDPCSController setupPDPIdentitiesWithCompletion:].cold.1
+ -[CDPDPCSController setupPDPKeysAfterIntermissionWithCompletion:]
+ -[CDPDPCSController setupPDPKeysAfterIntermissionWithCompletion:].cold.1
+ -[CDPDPCSController setupPDPKeysAfterIntermissionWithCompletion:].cold.2
+ -[CDPDPCSController setupPDPKeysAfterIntermissionWithCompletion:].cold.3
+ -[CDPDPCSController validatePDPIdentitiesWithCompletion:]
+ -[CDPDPCSController validatePDPIdentitiesWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController .cxx_destruct]
+ -[CDPDPDPRecoveryController _clearAllPDPFollowUps]
+ -[CDPDPDPRecoveryController _clearAllPDPFollowUps].cold.1
+ -[CDPDPDPRecoveryController _clearPDPFollowUp]
+ -[CDPDPDPRecoveryController _clearPDPFollowUp].cold.1
+ -[CDPDPDPRecoveryController _clearPDPFollowUp].cold.2
+ -[CDPDPDPRecoveryController _getAppleAccountForAltDSID:]
+ -[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]
+ -[CDPDPDPRecoveryController _interactiveRepairWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController _pdpAttemptsRemainingPrimaryForAccount:]
+ -[CDPDPDPRecoveryController _pdpAttemptsRemainingRecoveryForAccount:]
+ -[CDPDPDPRecoveryController _pdpHealthPrimaryForAccount:]
+ -[CDPDPDPRecoveryController _pdpHealthRecoveryForAccount:]
+ -[CDPDPDPRecoveryController _pdpPVMatchesForAccount:]
+ -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp]
+ -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp].cold.1
+ -[CDPDPDPRecoveryController _postRepairPDPCDPFollowUp].cold.2
+ -[CDPDPDPRecoveryController _refreshContextWithSilentAuthWithCompletion:]
+ -[CDPDPDPRecoveryController _refreshContextWithSilentAuthWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController _refreshedPDPStateWithCompletion:]
+ -[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]
+ -[CDPDPDPRecoveryController _updatePDPStateOnContextFromRawState:]
+ -[CDPDPDPRecoveryController authProvider]
+ -[CDPDPDPRecoveryController cdpContext]
+ -[CDPDPDPRecoveryController clearCDPPDPFollowUp]
+ -[CDPDPDPRecoveryController clearCDPPDPFollowUp].cold.1
+ -[CDPDPDPRecoveryController clearCDPPDPFollowUp].cold.2
+ -[CDPDPDPRecoveryController createPDPLivenessDictionaryWithCompletion:]
+ -[CDPDPDPRecoveryController initWithContext:uiProvider:authProvider:pcsController:]
+ -[CDPDPDPRecoveryController pcsController]
+ -[CDPDPDPRecoveryController pdpHealthIgnoringErrorWithCompletion:]
+ -[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:]
+ -[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:].cold.2
+ -[CDPDPDPRecoveryController processADPDisablement]
+ -[CDPDPDPRecoveryController repairPDPStateWithCompletion:]
+ -[CDPDPDPRecoveryController repairPDPStateWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController repairPDPStateWithCompletion:].cold.2
+ -[CDPDPDPRecoveryController repairPDPStateWithCompletion:].cold.3
+ -[CDPDPDPRecoveryController secretValidator:didRequestRepairPDPStateWithContext:completion:]
+ -[CDPDPDPRecoveryController secretValidator:didRequestValidatePDPIdentitiesWithContext:completion:]
+ -[CDPDPDPRecoveryController secretValidator:recoverSecureBackupWithContext:completion:]
+ -[CDPDPDPRecoveryController secretValidator:recoverSecureBackupWithContext:completion:].cold.1
+ -[CDPDPDPRecoveryController secretValidator:shouldContinueValidationAfterError:]
+ -[CDPDPDPRecoveryController secretValidator:validateRecoveryKeyWithContext:completion:]
+ -[CDPDPDPRecoveryController secretValidator:validateRecoveryKeyWithContext:completion:].cold.1
+ -[CDPDPDPRecoveryController setAuthProvider:]
+ -[CDPDPDPRecoveryController setCdpContext:]
+ -[CDPDPDPRecoveryController setPcsController:]
+ -[CDPDPDPRecoveryController setUiProvider:]
+ -[CDPDPDPRecoveryController setupPDPStateWithCompletion:]
+ -[CDPDPDPRecoveryController setupPDPStateWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]
+ -[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:].cold.1
+ -[CDPDPDPRecoveryController uiProvider]
+ -[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]
+ -[CDPDRecoveryFlowController pdpController]
+ -[CDPDRecoveryFlowController secretValidator:didRequestRepairPDPStateWithContext:completion:]
+ -[CDPDRecoveryFlowController secretValidator:didRequestRepairPDPStateWithContext:completion:].cold.1
+ -[CDPDRecoveryFlowController secretValidator:didRequestRepairPDPStateWithContext:completion:].cold.2
+ -[CDPDRecoveryFlowController secretValidator:didRequestValidatePDPIdentitiesWithContext:completion:]
+ -[CDPDRecoveryFlowController secretValidator:didRequestValidatePDPIdentitiesWithContext:completion:].cold.1
+ -[CDPDRecoveryFlowController secretValidator:didRequestValidatePDPIdentitiesWithContext:completion:].cold.2
+ -[CDPDRecoveryFlowController setPdpController:]
+ -[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]
+ -[CDPDStateMachine _attemptPDPFallbackWithCompletion:]
+ -[CDPDStateMachine _attemptPDPFallbackWithCompletion:].cold.1
+ -[CDPDStateMachine _constructFallbackResultForCDPResult:pdpError:]
+ -[CDPDStateMachine _constructFallbackResultForCDPResult:pdpError:].cold.1
+ -[CDPDStateMachine _constructFallbackResultForCDPResult:pdpError:].cold.2
+ -[CDPDStateMachine _continuePerformPDPRepairWithResult:completion:]
+ -[CDPDStateMachine _makePDPRepairStartEventWithContext:cdpdAccount:]
+ -[CDPDStateMachine _performNativeIntermission:]
+ -[CDPDStateMachine _performPDPRepairWithResult:completion:]
+ -[CDPDStateMachine _performPDPRepairWithResult:completion:].cold.1
+ -[CDPDStateMachine _postPDPRepairFinishEventWithContext:didSucceed:error:shouldCompleteSignIn:octagonCliqueStatus:cdpdAccount:]
+ -[CDPDStateMachine _processIntermissionStingrayRecord:]
+ -[CDPDStateMachine _recordNativeIntermissionFlowCompletion:error:]
+ -[CDPDStateMachine _shouldAttemptDBRRepairWithCompletion:]
+ -[CDPDStateMachine _shouldAttemptPDPFallbackForProximityFlow]
+ -[CDPDStateMachine _shouldAttemptPDPIntermission]
+ -[CDPDStateMachine _shouldAttemptPDPIntermission].cold.1
+ -[CDPDStateMachine _shouldAttemptPDPIntermission].cold.2
+ -[CDPDStateMachine _validateAndAttemptNativeIntermission:]
+ -[CDPDStateMachine _validateAndAttemptNativeIntermission:].cold.1
+ -[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:].cold.4
+ -[CDPDStateMachine pdpController]
+ -[CDPDStateMachine reportPDPRepairStartEventWithContext:cdpdAccount:]
+ -[CDPDStateMachine setPdpController:]
+ GCC_except_table130
+ GCC_except_table19
+ GCC_except_table25
+ GCC_except_table30
+ GCC_except_table31
+ GCC_except_table37
+ GCC_except_table38
+ GCC_except_table40
+ GCC_except_table46
+ GCC_except_table78
+ GCC_except_table88
+ GCC_except_table93
+ OBJC_IVAR_$_CDPDPDPRecoveryController._authProvider
+ OBJC_IVAR_$_CDPDPDPRecoveryController._cdpContext
+ OBJC_IVAR_$_CDPDPDPRecoveryController._pcsController
+ OBJC_IVAR_$_CDPDPDPRecoveryController._uiProvider
+ OBJC_IVAR_$_CDPDRecoveryFlowController._pdpController
+ OBJC_IVAR_$_CDPDStateMachine._pdpController
+ _AKAuthenticationAlternateDSIDKey
+ _AKAuthenticationRawPasswordKey
+ _CDP_FOLLOWUP_CDP_PDP_REPAIR
+ _CDP_FOLLOWUP_PDP_ONLY_REPAIR
+ _OBJC_CLASS_$_AKPDPContext
+ _OBJC_CLASS_$_CDPDPDPRecoveryController
+ _OBJC_CLASS_$_RDEstimate
+ _OBJC_METACLASS_$_CDPDPDPRecoveryController
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _PCSIdentitySetIsICDPNetworkWithOptions
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.195
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.196
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.197
+ __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.199
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2162
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2162.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2163
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2163.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2228.cold.2
+ __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.139
+ __47-[CDPDStateMachine _performNativeIntermission:]_block_invoke.cold.1
+ __50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke.34
+ __50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke.34.cold.1
+ __50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke.34.cold.2
+ __50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke.cold.1
+ __50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke.cold.2
+ __54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke.27
+ __54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke.27.cold.1
+ __54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke.27.cold.2
+ __54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke.cold.1
+ __54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke.cold.2
+ __54-[CDPDStateMachine _attemptPDPFallbackWithCompletion:]_block_invoke.cold.1
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.128
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.129
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.134
+ __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.134.cold.1
+ __56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke.230
+ __56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke.cold.1
+ __57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke.30
+ __57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke.30.cold.1
+ __57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke.30.cold.2
+ __57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke.cold.1
+ __57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke.cold.2
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.67
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.67.cold.1
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.68
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.68.cold.1
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.68.cold.2
+ __57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke.cold.1
+ __58-[CDPContext(Daemon) refreshWithSilentAuthWithCompletion:]_block_invoke.cold.1
+ __58-[CDPContext(Daemon) refreshWithSilentAuthWithCompletion:]_block_invoke.cold.2
+ __58-[CDPDStateMachine _handleBeneficiaryTrustWithCompletion:]_block_invoke.94
+ __58-[CDPDStateMachine _validateAndAttemptNativeIntermission:]_block_invoke.cold.1
+ __58-[CDPDStateMachine _validateAndAttemptNativeIntermission:]_block_invoke.cold.2
+ __59-[CDPDPCSController _renewCredentialsWithError:completion:]_block_invoke.cold.1
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83.cold.1
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke.83.cold.2
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke_2.cold.1
+ __62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke_2.cold.2
+ __62-[CDPDPDPRecoveryController _refreshedPDPStateWithCompletion:]_block_invoke.cold.1
+ __62-[CDPDPDPRecoveryController _refreshedPDPStateWithCompletion:]_block_invoke.cold.2
+ __62-[CDPDPDPRecoveryController _refreshedPDPStateWithCompletion:]_block_invoke.cold.3
+ __65-[CDPDClientHandler attemptToEscrowPreRecord:context:completion:]_block_invoke.96
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.73
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.73.cold.1
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.cold.1
+ __65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke.cold.2
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.1
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.2
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.3
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.90.cold.4
+ __65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke.cold.1
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.135
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.135.cold.1
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.113
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.113.cold.1
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.114
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.115
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.119
+ __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.cold.3
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.43
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.46
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.51
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.62
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.67
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.75
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.75.cold.1
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.82
+ __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.82.cold.1
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176.cold.1
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.176.cold.2
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.cold.1
+ __65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke.cold.2
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75.cold.1
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75.cold.2
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.75.cold.3
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.76
+ __66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke.76.cold.1
+ __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.89
+ __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.90
+ __71-[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:]_block_invoke.cold.1
+ __71-[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:]_block_invoke.cold.2
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.211
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.212
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.212.cold.1
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.213
+ __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.181
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58.cold.1
+ __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.58.cold.2
+ __73-[CDPDClientHandler shouldPerformRepairForContext:forceFetch:completion:]_block_invoke.93
+ __73-[CDPDPDPRecoveryController _refreshContextWithSilentAuthWithCompletion:]_block_invoke.cold.1
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205.cold.1
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.205.cold.2
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.209
+ __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.79
+ __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.82
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.167
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.168
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2229
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2233
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2233.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.182
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.182.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.186
+ __83-[CDPDClientHandler localSecretChangedTo:secretType:context:uiProvider:completion:]_block_invoke.98
+ __85-[CDPDClientHandler _startObservingConnectionStateForRepairWithStateMachine:context:]_block_invoke.87
+ __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.99
+ __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.99.cold.1
+ __85-[CDPDClientHandler handleCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.64
+ __85-[CDPDClientHandler repairCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.66
+ __85-[CDPDStateMachine _attemptBeneficiaryTrustWithInheritanceKey:retryCount:completion:]_block_invoke.109
+ __86-[CDPDClientHandler shouldPerformAuthenticatedRepairForContext:forceFetch:completion:]_block_invoke.94
+ __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.100
+ __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.100.cold.1
+ __OBJC_$_INSTANCE_METHODS_CDPContext(Daemon|AsyncMode|Daemon|OTConfiguration)
+ __OBJC_$_INSTANCE_METHODS_CDPDPDPRecoveryController
+ __OBJC_$_INSTANCE_VARIABLES_CDPDPDPRecoveryController
+ __OBJC_$_PROP_LIST_CDPDPDPRecoveryController
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CDPDPDPRecoveryControl
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CDPDPDPRecoveryControl
+ __OBJC_$_PROTOCOL_REFS_CDPDPDPRecoveryControl
+ __OBJC_CLASS_PROTOCOLS_$_CDPDPDPRecoveryController
+ __OBJC_CLASS_RO_$_CDPDPDPRecoveryController
+ __OBJC_LABEL_PROTOCOL_$_CDPDPDPRecoveryControl
+ __OBJC_METACLASS_RO_$_CDPDPDPRecoveryController
+ __OBJC_PROTOCOL_$_CDPDPDPRecoveryControl
+ ___47-[CDPDStateMachine _performNativeIntermission:]_block_invoke
+ ___50-[CDPDPCSController repairPDPStateWithCompletion:]_block_invoke
+ ___54-[CDPDPCSController setupPDPIdentitiesWithCompletion:]_block_invoke
+ ___54-[CDPDStateMachine _attemptPDPFallbackWithCompletion:]_block_invoke
+ ___55-[CDPDStateMachine _processIntermissionStingrayRecord:]_block_invoke
+ ___56-[CDPDStateMachine _attemptPDPFallbackForProximityFlow:]_block_invoke
+ ___57-[CDPDPCSController validatePDPIdentitiesWithCompletion:]_block_invoke
+ ___57-[CDPDPDPRecoveryController setupPDPStateWithCompletion:]_block_invoke
+ ___58-[CDPContext(Daemon) refreshWithSilentAuthWithCompletion:]_block_invoke
+ ___58-[CDPDStateMachine _shouldAttemptDBRRepairWithCompletion:]_block_invoke
+ ___58-[CDPDStateMachine _validateAndAttemptNativeIntermission:]_block_invoke
+ ___59-[CDPDPCSController _renewCredentialsWithError:completion:]_block_invoke
+ ___59-[CDPDStateMachine _performPDPRepairWithResult:completion:]_block_invoke
+ ___62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke
+ ___62-[CDPDPDPRecoveryController _interactiveRepairWithCompletion:]_block_invoke_2
+ ___62-[CDPDPDPRecoveryController _refreshedPDPStateWithCompletion:]_block_invoke
+ ___65-[CDPDPDPRecoveryController _silentPasswordChangeWithCompletion:]_block_invoke
+ ___65-[CDPDPDPRecoveryController validatePDPIdentitiesWithCompletion:]_block_invoke
+ ___65-[CDPDStateMachine repairCloudDataProtectionStateWithCompletion:]_block_invoke
+ ___66-[CDPDPDPRecoveryController pdpHealthIgnoringErrorWithCompletion:]_block_invoke
+ ___66-[CDPDPDPRecoveryController silentlyRepairPDPStateWithCompletion:]_block_invoke
+ ___67-[CDPDStateMachine _continuePerformPDPRepairWithResult:completion:]_block_invoke
+ ___69-[CDPDClientHandler repairPDPStateWithContext:uiProvider:completion:]_block_invoke
+ ___71-[CDPDPDPRecoveryController performInteractivePDPRepairWithCompletion:]_block_invoke
+ ___73-[CDPDPDPRecoveryController _refreshContextWithSilentAuthWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e20_v24?0q8"NSError"16l
+ ___block_descriptor_40_e8_32bs_e37_v32?0Q8"NSDictionary"16"NSError"24l
+ ___block_descriptor_40_e8_32bs_e39_v24?0"AKUserInformation"8"NSError"16l
+ ___block_descriptor_40_e8_32bs_e40_v40?0q8q16"NSDictionary"24"NSError"32l
+ ___block_descriptor_48_e8_32bs40w_e20_v24?0Q8"NSError"16l
+ ___block_descriptor_48_e8_32bs40w_e34_v24?0"NSDictionary"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e32_v24?0"CDPContext"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e37_v32?0Q8"NSDictionary"16"NSError"24l
+ ___block_descriptor_56_e8_32s40bs48bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32s40bs48r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32s40bs48w_e20_v24?0Q8"NSError"16l
+ ___block_descriptor_56_e8_32s40bs48w_e20_v24?0q8"NSError"16l
+ ___block_descriptor_56_e8_32s40bs48w_e40_v40?0q8q16"NSDictionary"24"NSError"32l
+ ___block_descriptor_56_e8_32s40bs_e45_v24?0"CDPCombinedWalrusStatus"8"NSError"16l
+ ___block_descriptor_56_e8_32s40s48bs_e20_v20?0"NSError"8B16l
+ ___block_descriptor_56_e8_32s40s48bs_e23_v32?0Q8Q16"NSError"24l
+ ___block_descriptor_57_e8_32s40bs48r_e31_v16?0"CDPStateHandlerResult"8l
+ ___block_descriptor_64_e8_32s40bs48r56r_e20_v20?0B8"NSError"12l
+ ___block_descriptor_64_e8_32s40s48s56bs_e17_v16?0"NSError"8l
+ ___copy_helper_block_e8_32s40b48b
+ ___copy_helper_block_e8_32s40b48r56r
+ ___destroy_helper_block_e8_32s40s48r56r
+ __block_literal_global.1025
+ __block_literal_global.1036
+ __block_literal_global.1140
+ __block_literal_global.1187
+ __block_literal_global.1222
+ __block_literal_global.1299
+ __block_literal_global.1328
+ __block_literal_global.2131
+ __block_literal_global.2143
+ __block_literal_global.2159
+ __block_literal_global.2235
+ __block_literal_global.32
+ __block_literal_global.38
+ __block_literal_global.48
+ __block_literal_global.513
+ __block_literal_global.64
+ __swift_FORCE_LOAD_$_swiftAccelerate
+ __swift_FORCE_LOAD_$_swiftAccelerate_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftSpatial
+ __swift_FORCE_LOAD_$_swiftSpatial_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_CoreCDPInternal
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_CoreCDPInternal
+ _kCDPAnalyticsNativeIntermissionAPIEvent
+ _kCDPAnalyticsNativeIntermissionAuthRequiredEvent
+ _kCDPAnalyticsNativeIntermissionFinishEvent
+ _kCDPAnalyticsNativeIntermissionStartEvent
+ _kCDPAnalyticsNativeIntermissionUnavailableEvent
+ _kCDPAnalyticsPDPChangePasswordEvent
+ _kCDPAnalyticsPDPPasswordValidationEvent
+ _kCDPAnalyticsPDPRepairFinishEvent
+ _kCDPAnalyticsPDPRepairStartEvent
+ _kCDPAnalyticsPDPSetupIdentitiesEvent
+ _kCDPEventCountry
+ _kCDP_ACAccountPDPAttemptsRemainingPrimaryKey
+ _kCDP_ACAccountPDPAttemptsRemainingRecoveryKey
+ _kCDP_ACAccountPDPHealthPrimaryKey
+ _kCDP_ACAccountPDPHealthRecoveryKey
+ _kCDP_ACAccountPDPPVMatchesKey
+ _kCDP_AKRequestBodyPDPAttemptsRemaining
+ _kCDP_AKRequestBodyPDPCountOfDBRRecordsMatchedToNewestRecoveryKey
+ _kCDP_AKRequestBodyPDPCountOfRecordIdentities
+ _kCDP_AKRequestBodyPDPIdentityHash
+ _kCDP_AKRequestBodyPDPPasswordVersionMatchesIdms
+ _kCDP_AKRequestBodyPDPPrimary
+ _kCDP_AKRequestBodyPDPRecovery
+ _kCDP_AKRequestBodyPDPState
+ _kPDPOnlyRepairActionContinue
+ _kPDPOnlyRepairIdentifier
+ _objc_msgSend$_appendCountryFieldToEvent:withCurrentEstimates:
+ _objc_msgSend$_attemptPDPFallbackForProximityFlow:
+ _objc_msgSend$_attemptPDPFallbackWithCompletion:
+ _objc_msgSend$_clearPDPFollowUp
+ _objc_msgSend$_constructFallbackResultForCDPResult:pdpError:
+ _objc_msgSend$_continuePerformPDPRepairWithResult:completion:
+ _objc_msgSend$_followUpItemForPDPOnlyRepairWithContext:
+ _objc_msgSend$_forcePDPReset
+ _objc_msgSend$_iCDPStatusFromNetworkUsing:options:error:
+ _objc_msgSend$_interactiveRepairWithCompletion:
+ _objc_msgSend$_makePDPRepairStartEventWithContext:cdpdAccount:
+ _objc_msgSend$_parsePDPStateFromRawState:
+ _objc_msgSend$_pdpAttemptsRemainingPrimaryForAccount:
+ _objc_msgSend$_pdpAttemptsRemainingRecoveryForAccount:
+ _objc_msgSend$_pdpContextSetupDictionary
+ _objc_msgSend$_pdpHealthPrimaryForAccount:
+ _objc_msgSend$_pdpHealthRecoveryForAccount:
+ _objc_msgSend$_pdpPVMatchesForAccount:
+ _objc_msgSend$_performNativeIntermission:
+ _objc_msgSend$_postPDPRepairFinishEventWithContext:didSucceed:error:shouldCompleteSignIn:octagonCliqueStatus:cdpdAccount:
+ _objc_msgSend$_processIntermissionStingrayRecord:
+ _objc_msgSend$_recordNativeIntermissionFlowCompletion:error:
+ _objc_msgSend$_refreshContextWithSilentAuthWithCompletion:
+ _objc_msgSend$_renewCredentialsWithError:completion:
+ _objc_msgSend$_replaceClientNameWithEvent:isIdentifiableApproved:
+ _objc_msgSend$_shouldAttemptDBRRepairWithCompletion:
+ _objc_msgSend$_shouldAttemptPDPFallbackForProximityFlow
+ _objc_msgSend$_shouldAttemptPDPIntermission
+ _objc_msgSend$_shouldAttemptPasswordBasedPDPSetup
+ _objc_msgSend$_silentPasswordChangeWithCompletion:
+ _objc_msgSend$_validateAndAttemptNativeIntermission:
+ _objc_msgSend$authProvider
+ _objc_msgSend$changePasswordWithCompletion:
+ _objc_msgSend$clearCDPPDPFollowUp
+ _objc_msgSend$contextForCDPPDPStateRepair
+ _objc_msgSend$contextForPDPStateRepair
+ _objc_msgSend$createPDPLivenessDictionaryWithCompletion:
+ _objc_msgSend$currentEstimates
+ _objc_msgSend$enforceIdentifiableDataPrivacyComplianceOnEvent:manager:
+ _objc_msgSend$forceInteractiveCDPPDPRepair
+ _objc_msgSend$hasSRPPasswordMetadata
+ _objc_msgSend$identifiableTelemetryAllowedForAccount:
+ _objc_msgSend$initWithContext:uiProvider:authProvider:pcsController:
+ _objc_msgSend$initWithRawPassword:altDSID:
+ _objc_msgSend$isAuthenticationErrorIncludingUnderlyingErrors
+ _objc_msgSend$isBeneficiaryFlow
+ _objc_msgSend$isPDPEnabled
+ _objc_msgSend$isPDPStateEligible
+ _objc_msgSend$isProxSignIn
+ _objc_msgSend$passwordVersion
+ _objc_msgSend$pcsController
+ _objc_msgSend$pdpController
+ _objc_msgSend$pdpHealth
+ _objc_msgSend$pdpPCSDBRSetupIdentities:completion:
+ _objc_msgSend$pdpPCSDBRValidateIdentities:completion:
+ _objc_msgSend$pdpPCSGuitarfishChangePassword:completion:
+ _objc_msgSend$pdpPCSGuitarfishRepairIdentities:completion:
+ _objc_msgSend$pdpState
+ _objc_msgSend$performInteractivePDPRepairWithCompletion:
+ _objc_msgSend$performPDPNativeIntermissionWithPDPContext:completion:
+ _objc_msgSend$processADPDisablement
+ _objc_msgSend$refreshWithSilentAuthWithCompletion:
+ _objc_msgSend$repairPDPStateWithCompletion:
+ _objc_msgSend$reportPDPRepairStartEventWithContext:cdpdAccount:
+ _objc_msgSend$secretValidator:didRequestRepairPDPStateWithContext:completion:
+ _objc_msgSend$secretValidator:didRequestValidatePDPIdentitiesWithContext:completion:
+ _objc_msgSend$setCdpContext:
+ _objc_msgSend$setForceInteractiveCDPPDPRepair:
+ _objc_msgSend$setInteractiveAuthDefaultButtonString:
+ _objc_msgSend$setPassword:
+ _objc_msgSend$setPdpController:
+ _objc_msgSend$setPdpState:
+ _objc_msgSend$setupPDPIdentitiesWithCompletion:
+ _objc_msgSend$setupPDPKeysAfterIntermissionWithCompletion:
+ _objc_msgSend$setupPDPStateWithCompletion:
+ _objc_msgSend$silentlyRepairPDPStateWithCompletion:
+ _objc_msgSend$srpIteration
+ _objc_msgSend$srpProtocol
+ _objc_msgSend$srpSalt
+ _objc_msgSend$validatePDPIdentitiesWithCompletion:
+ _symbolic _____ So10AKPDPStateV
- +[CDPDAnalyticsTransport transportForEvent:].cold.2
- -[CDPDAnalyticsTransport _enforceIdentifiableDataPrivacyComplianceOnEvent:manager:]
- -[CDPDAnalyticsTransport _enforceIdentifiableDataPrivacyComplianceOnEvent:manager:].cold.1
- -[CDPDAnalyticsTransport _enforceIdentifiableDataPrivacyComplianceOnEvent:manager:].cold.2
- -[CDPDAnalyticsTransport _replaceClientNameWithEvent:]
- GCC_except_table117
- GCC_except_table45
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.172
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.173
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.174
- __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.176
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2148
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2148.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2149
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2149.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214.cold.2
- __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.120
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.107
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.108
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.115
- __55-[CDPDStateMachine resetAccountCDPStateWithCompletion:]_block_invoke.115.cold.1
- __58-[CDPDStateMachine _handleBeneficiaryTrustWithCompletion:]_block_invoke.77
- __65-[CDPDClientHandler attemptToEscrowPreRecord:context:completion:]_block_invoke.92
- __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.116
- __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.116.cold.1
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.92
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.92.cold.1
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.93
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.94
- __65-[CDPDStateMachine _enrollOrDisableCDPAfterEnabledStateVerified:]_block_invoke.98
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.34
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.37
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.48
- __65-[CDPDStateMachine handleCloudDataProtectionStateWithCompletion:]_block_invoke.57
- __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.72
- __66-[CDPDStateMachine _handleCloudDataProtectionStateWithCompletion:]_block_invoke.73
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.188
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.189
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.189.cold.1
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.190
- __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.156
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.50
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.50.cold.1
- __73-[CDPDClientHandler deviceEscrowRecordRecoverableWithContext:completion:]_block_invoke.50.cold.2
- __73-[CDPDClientHandler shouldPerformRepairForContext:forceFetch:completion:]_block_invoke.89
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.182
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.182.cold.1
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.182.cold.2
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.186
- __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.75
- __80-[CDPDClientHandler startCircleApplicationApprovalServerWithContext:completion:]_block_invoke.78
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.143
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.144
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2215
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2219
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2219.cold.1
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.157
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.157.cold.1
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.161
- __83-[CDPDClientHandler localSecretChangedTo:secretType:context:uiProvider:completion:]_block_invoke.94
- __85-[CDPDClientHandler _startObservingConnectionStateForRepairWithStateMachine:context:]_block_invoke.83
- __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.95
- __85-[CDPDClientHandler finishOfflineLocalSecretChangeWithContext:uiProvider:completion:]_block_invoke.95.cold.1
- __85-[CDPDClientHandler handleCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.57
- __85-[CDPDClientHandler repairCloudDataProtectionStateWithContext:uiProvider:completion:]_block_invoke.62
- __85-[CDPDStateMachine _attemptBeneficiaryTrustWithInheritanceKey:retryCount:completion:]_block_invoke.90
- __86-[CDPDClientHandler shouldPerformAuthenticatedRepairForContext:forceFetch:completion:]_block_invoke.90
- __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.96
- __89-[CDPDClientHandler finishCyrusFlowAfterTermsAgreementWithContext:uiProvider:completion:]_block_invoke.96.cold.1
- __OBJC_$_INSTANCE_METHODS_CDPContext(Daemon|AsyncMode|OTConfiguration)
- ___block_descriptor_40_e8_32bs_e45_v24?0"CDPCombinedWalrusStatus"8"NSError"16l
- ___block_descriptor_73_e8_32s40s48bs56r64r_e5_v8?0l
- __block_literal_global.1013
- __block_literal_global.1024
- __block_literal_global.1128
- __block_literal_global.1172
- __block_literal_global.1207
- __block_literal_global.1284
- __block_literal_global.1313
- __block_literal_global.2116
- __block_literal_global.2128
- __block_literal_global.2145
- __block_literal_global.2221
- __block_literal_global.29
- __block_literal_global.35
- __block_literal_global.40
- __block_literal_global.510
- __block_literal_global.61
- _objc_msgSend$_enforceIdentifiableDataPrivacyComplianceOnEvent:manager:
- _objc_msgSend$_replaceClientNameWithEvent:

```
