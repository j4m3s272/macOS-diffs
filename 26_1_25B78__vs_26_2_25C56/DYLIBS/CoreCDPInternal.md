## CoreCDPInternal

> `/System/Library/PrivateFrameworks/CoreCDPInternal.framework/Versions/A/CoreCDPInternal`

```diff

-416.125.7.0.0
-  __TEXT.__text: 0x8f0f8
+416.250.3.0.0
+  __TEXT.__text: 0x8fd80
   __TEXT.__auth_stubs: 0xf70
-  __TEXT.__objc_methlist: 0x4fdc
+  __TEXT.__objc_methlist: 0x501c
   __TEXT.__const: 0x7c2
-  __TEXT.__oslogstring: 0x11d6a
-  __TEXT.__cstring: 0xcd03
-  __TEXT.__gcc_except_tab: 0x9ac
+  __TEXT.__oslogstring: 0x11faa
+  __TEXT.__cstring: 0xcdf3
+  __TEXT.__gcc_except_tab: 0x9d8
   __TEXT.__dlopen_cstrs: 0xbc
   __TEXT.__constg_swiftt: 0x1c4
   __TEXT.__swift5_typeref: 0x380

   __TEXT.__swift_as_entry: 0x60
   __TEXT.__swift_as_ret: 0x58
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x1b70
+  __TEXT.__unwind_info: 0x1b98
   __TEXT.__eh_frame: 0x910
   __TEXT.__objc_classname: 0xc4e
-  __TEXT.__objc_methname: 0xe418
+  __TEXT.__objc_methname: 0xe504
   __TEXT.__objc_methtype: 0x25e1
-  __TEXT.__objc_stubs: 0xb6e0
-  __DATA_CONST.__got: 0xfb8
-  __DATA_CONST.__const: 0x438
+  __TEXT.__objc_stubs: 0xb820
+  __DATA_CONST.__got: 0xfc8
+  __DATA_CONST.__const: 0x418
   __DATA_CONST.__objc_classlist: 0x280
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x178
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3488
+  __DATA_CONST.__objc_selrefs: 0x34d8
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x148
   __DATA_CONST.__objc_arraydata: 0x158
   __AUTH_CONST.__auth_got: 0x7c8
-  __AUTH_CONST.__auth_ptr: 0x1a8
-  __AUTH_CONST.__const: 0x2920
-  __AUTH_CONST.__cfstring: 0x82a0
-  __AUTH_CONST.__objc_const: 0xf2c8
-  __AUTH_CONST.__objc_intobj: 0x138
+  __AUTH_CONST.__auth_ptr: 0x1b8
+  __AUTH_CONST.__const: 0x2950
+  __AUTH_CONST.__cfstring: 0x8400
+  __AUTH_CONST.__objc_const: 0xf2e8
+  __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH.__objc_data: 0xfd0
-  __AUTH.__data: 0x50
+  __AUTH.__data: 0x58
   __DATA.__objc_ivar: 0x388
   __DATA.__data: 0x1190
-  __DATA.__bss: 0x480
+  __DATA.__bss: 0x470
   __DATA_DIRTY.__objc_data: 0xa10
   __DATA_DIRTY.__data: 0x138
   __DATA_DIRTY.__bss: 0x158

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: C690549C-7ACD-329A-B361-E08D4CA673FA
-  Functions: 2871
-  Symbols:   6536
+  UUID: 6DB2265F-C686-3F71-BD70-71C58E90B62C
+  Functions: 2884
+  Symbols:   6563
   CStrings:  0
 
Symbols:
+ +[CDPDAnalyticsTransport getDNUAllowedCfuTypes]
+ +[CDPDAnalyticsTransport getDNUAllowedCfuTypes].cold.1
+ -[CDPDAnalyticsTransport _allowedCFUStringsForEvent:]
+ -[CDPDAnalyticsTransport _isDNUEvent:]
+ -[CDPDAnalyticsTransport _sanitizeCFUStrings:allowedStrings:]
+ -[CDPDAnalyticsTransport _sanitizeCFUTypesInEvent:]
+ -[CDPDAnalyticsTransport _transportForEvent:]
+ -[CDPDAnalyticsTransport _transportForEvent:].cold.1
+ -[CDPDAnalyticsTransport _transportForEvent:].cold.2
+ -[CDPDAnalyticsTransport _transportForEvent:].cold.3
+ -[CDPDAnalyticsTransport _transportForEvent:].cold.4
+ -[CDPDAnalyticsTransport sanitizeEventForSEPBasedEscrowRepairRateLimitDaysLeftForEvent:attribute:]
+ -[CDPDAnalyticsTransport sanitizeEventForSEPBasedEscrowRepairRateLimitDaysLeftForEvent:attribute:].cold.1
+ -[CDPDClientHandler synchronizeUserVisibleKeychainSyncEligibilityForContext:completion:].cold.1
+ -[CDPDOctagonTrustProxyImpl _cdpSepBasedEscrowRepairStateFromEscrowCheckCallResult:]
+ -[CDPDStateMachine _shouldEnableSecureBackupWithCompletion:]
+ GCC_except_table117
+ GCC_except_table73
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.172
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.173
+ __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.174
+ __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.176
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2148
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2148.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2149
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2149.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214.cold.1
+ __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2214.cold.2
+ __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.120
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.116
+ __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.116.cold.1
+ __68-[CDPDOctagonTrustProxyImpl escrowCheckWithIsBackground:completion:]_block_invoke.38
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.188
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.189
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.189.cold.1
+ __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.190
+ __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.156
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.182.cold.1
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.182.cold.2
+ __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.186
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.143
+ __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.144
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2215
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2219
+ __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2219.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.157.cold.1
+ __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.161
+ ___47+[CDPDAnalyticsTransport getDNUAllowedCfuTypes]_block_invoke
+ ___60-[CDPDStateMachine _shouldEnableSecureBackupWithCompletion:]_block_invoke
+ ___61-[CDPDAnalyticsTransport _sanitizeCFUStrings:allowedStrings:]_block_invoke
+ ___block_descriptor_40_e8_32s_e21_B24?0"NSString"8Q16l
+ ___block_descriptor_64_e8_32s40s48bs56r_e45_v24?0"OTEscrowCheckCallResult"8"NSError"16l
+ __block_literal_global.1207
+ __block_literal_global.1284
+ __block_literal_global.1313
+ __block_literal_global.2116
+ __block_literal_global.2128
+ __block_literal_global.2145
+ __block_literal_global.2221
+ _kCDPAnalyticsSEPBasedEscrowRepairRateLimitDaysLeft
+ _kCDPAnalyticsSEPBasedEscrowRepairState
+ _objc_msgSend$_allowedCFUStringsForEvent:
+ _objc_msgSend$_cdpSepBasedEscrowRepairStateFromEscrowCheckCallResult:
+ _objc_msgSend$_isDNUEvent:
+ _objc_msgSend$_sanitizeCFUStrings:allowedStrings:
+ _objc_msgSend$_sanitizeCFUTypesInEvent:
+ _objc_msgSend$_shouldEnableSecureBackupWithCompletion:
+ _objc_msgSend$_transportForEvent:
+ _objc_msgSend$clientBundleId
+ _objc_msgSend$daysLeftOnRateLimit
+ _objc_msgSend$getDNUAllowedCfuTypes
+ _objc_msgSend$isManagedAccount
+ _objc_msgSend$isSingleICSC
+ _objc_msgSend$rateLimitState
+ _objc_msgSend$sanitizeEventForSEPBasedEscrowRepairRateLimitDaysLeftForEvent:attribute:
+ _objc_msgSend$setIsSingleICSC:
+ getDNUAllowedCfuTypes.dnuApprovedCFUTypes
+ getDNUAllowedCfuTypes.onceToken
- +[CDPDAnalyticsTransport getAllowedStringsForInternalTelemetry]
- +[CDPDAnalyticsTransport getAllowedStringsForInternalTelemetry].cold.1
- -[CDPDAnalyticsTransport sanitizeEventForInternalReporting:key:value:]
- -[CDPDAnalyticsTransport santizeEventForPendingCFUType:value:]
- -[CDPDAnalyticsTransport shouldSanitizeEventForInternalReporting:]
- GCC_except_table114
- GCC_except_table72
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.168
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.169
- __119-[CDPDStateMachine _attemptBackupRecoveryWithLocalSecret:type:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.170
- __156-[CDPDStateMachine _attemptBackupRecoveryByPromptingForRemoteSecretWithLocalSecret:localSecretType:useSecureBackupCachedSecret:circleJoinResult:completion:]_block_invoke.172
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2114
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2114.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2115
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2115.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2178
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2178.cold.1
- __36-[CDPDAnalyticsTransport sendEvent:]_block_invoke.2178.cold.2
- __37-[CDPDAnalyticsTransport _sendEvent:]_block_invoke.2211
- __38-[CDPDStateMachine _attemptCDPEnable:]_block_invoke.116
- __65-[CDPDStateMachine _enableSecureBackupWithJoinResult:completion:]_block_invoke.cold.1
- __68-[CDPDOctagonTrustProxyImpl escrowCheckWithIsBackground:completion:]_block_invoke.32
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.184
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.185
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.185.cold.1
- __71-[CDPDStateMachine _enableSecureBackupWithCircleJoinResult:completion:]_block_invoke.186
- __72-[CDPDStateMachine _recoverSecureBackupWithCircleJoinResult:completion:]_block_invoke.152
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.178
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.178.cold.1
- __74-[CDPDStateMachine _postRecoveryEnableSecureBackupWithContext:completion:]_block_invoke.178.cold.2
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.139
- __80-[CDPDStateMachine _continueShouldPerformRepairWithOptionForceFetch:completion:]_block_invoke.140
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2179
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2183
- __81-[CDPDAnalyticsTransport configureSessionForEvent:sendEventBlock:telemetryQueue:]_block_invoke.2183.cold.1
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.153
- __82-[CDPDStateMachine _handleInteractiveRecoveryFlowWithCircleJoinResult:completion:]_block_invoke.153.cold.1
- ___63+[CDPDAnalyticsTransport getAllowedStringsForInternalTelemetry]_block_invoke
- ___block_descriptor_72_e8_32s40s48bs56r64r_e45_v24?0"OTEscrowCheckCallResult"8"NSError"16l
- __block_literal_global.1249
- __block_literal_global.1278
- __block_literal_global.2081
- __block_literal_global.2093
- __block_literal_global.2095
- __block_literal_global.2111
- __block_literal_global.2185
- _allowedStringsForInternalTelemetry
- _objc_msgSend$getAllEventsForDataSanitization
- _objc_msgSend$getAllowedStringsForInternalTelemetry
- _objc_msgSend$sanitizeEventForInternalReporting:key:value:
- _objc_msgSend$santizeEventForPendingCFUType:value:
- _objc_msgSend$shouldSanitizeEventForInternalReporting:
- getAllowedStringsForInternalTelemetry.allowedAttributesDict
- getAllowedStringsForInternalTelemetry.onceToken

```
