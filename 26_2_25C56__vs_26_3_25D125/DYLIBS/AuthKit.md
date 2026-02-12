## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit`

```diff

-525.250.8.3.1
-  __TEXT.__text: 0x2afdd0
-  __TEXT.__auth_stubs: 0xc70
-  __TEXT.__objc_methlist: 0xe2fc
+525.326.4.0.0
+  __TEXT.__text: 0x2b444c
+  __TEXT.__auth_stubs: 0xc80
+  __TEXT.__objc_methlist: 0xe544
   __TEXT.__const: 0x406f8
-  __TEXT.__cstring: 0xf68d
-  __TEXT.__oslogstring: 0x123c0
-  __TEXT.__gcc_except_tab: 0x9fc4
+  __TEXT.__cstring: 0xf983
+  __TEXT.__oslogstring: 0x12918
+  __TEXT.__gcc_except_tab: 0xa3a4
   __TEXT.__dlopen_cstrs: 0x2aa
   __TEXT.__ustring: 0x300
-  __TEXT.__unwind_info: 0x42b8
+  __TEXT.__unwind_info: 0x4398
   __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x1d1d
-  __TEXT.__objc_methname: 0x22e5f
-  __TEXT.__objc_methtype: 0x4793
-  __TEXT.__objc_stubs: 0xf500
-  __DATA_CONST.__got: 0x940
-  __DATA_CONST.__const: 0x8810
-  __DATA_CONST.__objc_classlist: 0x660
+  __TEXT.__objc_classname: 0x1d2a
+  __TEXT.__objc_methname: 0x232fd
+  __TEXT.__objc_methtype: 0x47c0
+  __TEXT.__objc_stubs: 0xf700
+  __DATA_CONST.__got: 0x948
+  __DATA_CONST.__const: 0x8910
+  __DATA_CONST.__objc_classlist: 0x668
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x71a0
+  __DATA_CONST.__objc_selrefs: 0x72b8
   __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x410
+  __DATA_CONST.__objc_superrefs: 0x418
   __DATA_CONST.__objc_arraydata: 0x2f8
-  __AUTH_CONST.__auth_got: 0x648
+  __AUTH_CONST.__auth_got: 0x650
   __AUTH_CONST.__auth_ptr: 0x30
   __AUTH_CONST.__const: 0xc7b0
-  __AUTH_CONST.__cfstring: 0x101c0
-  __AUTH_CONST.__objc_const: 0x25fa8
-  __AUTH_CONST.__objc_intobj: 0x270
+  __AUTH_CONST.__cfstring: 0x10680
+  __AUTH_CONST.__objc_const: 0x266e8
+  __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_dictobj: 0x438
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH.__objc_data: 0x2ad0
-  __DATA.__objc_ivar: 0x1058
+  __AUTH.__objc_data: 0x2b20
+  __DATA.__objc_ivar: 0x107c
   __DATA.__data: 0x1b40
-  __DATA.__bss: 0x660
+  __DATA.__bss: 0x668
   __DATA.__common: 0xa00
   __DATA_DIRTY.__objc_data: 0x14f0
   __DATA_DIRTY.__bss: 0x2c0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2F72F64B-00D1-340D-9011-C1941BE5EECC
-  Functions: 5618
-  Symbols:   15374
+  UUID: 9F730F7B-FA56-3A5B-B5E3-43DD90FB510C
+  Functions: 5669
+  Symbols:   15519
   CStrings:  0
 
Symbols:
+ +[AKPDPContext supportsSecureCoding]
+ +[AKUserInformation(Updates) _getIsPDPOperation]
+ +[AKUserInformation(Updates) _setIsPDPOperation:]
+ -[AKAccountManager _pdpStateFromRawState:]
+ -[AKAccountManager _pdpStateValueForAccount:]
+ -[AKAccountManager hasSimpleProfileForAccount:]
+ -[AKAccountManager isPDPEligibleForAccount:]
+ -[AKAccountManager passwordVersionForAccount:]
+ -[AKAccountManager pdpStateForAccount:]
+ -[AKAccountManager pdpStateValueForAccount:]
+ -[AKAccountManager setHasSimpleProfile:forAccount:]
+ -[AKAccountManager setPDPState:forAccount:]
+ -[AKAccountManager setPasswordVersion:forAccount:]
+ -[AKAccountManager setSRPProtocol:forAccount:]
+ -[AKAccountManager srpProtocolForAccount:]
+ -[AKAppleIDAuthenticationContext _shouldSkipAccountUpdates]
+ -[AKAppleIDAuthenticationContext set_shouldSkipAccountUpdates:]
+ -[AKAppleIDAuthenticationController performPDPNativeIntermissionWithPDPContext:completion:]
+ -[AKAppleIDAuthenticationController performPdpCompleteKeyDropWithAltDSID:error:]
+ -[AKAppleIDAuthenticationController performPdpMigrationWithAltDSID:error:]
+ -[AKConfiguration pdpStateOverride]
+ -[AKConfiguration setPdpStateOverride:]
+ -[AKPDPContext .cxx_destruct]
+ -[AKPDPContext _identifier]
+ -[AKPDPContext altDSID]
+ -[AKPDPContext copyWithZone:]
+ -[AKPDPContext description]
+ -[AKPDPContext encodeWithCoder:]
+ -[AKPDPContext initWithCoder:]
+ -[AKPDPContext initWithRawPassword:altDSID:]
+ -[AKPDPContext init]
+ -[AKPDPContext rawPassword]
+ -[AKPDPContext setAltDSID:]
+ -[AKUserInformation hasSimpleProfile]
+ -[AKUserInformation isPDPOperation]
+ -[AKUserInformation passwordVersion]
+ -[AKUserInformation pdpState]
+ -[AKUserInformation setHasSimpleProfile:]
+ -[AKUserInformation setIsPDPOperation:]
+ -[AKUserInformation setPasswordVersion:]
+ -[AKUserInformation setPdpState:]
+ -[AKUserInformation setSrpProtocol:]
+ -[AKUserInformation srpProtocol]
+ GCC_except_table145
+ GCC_except_table150
+ GCC_except_table151
+ GCC_except_table165
+ GCC_except_table173
+ GCC_except_table178
+ GCC_except_table190
+ GCC_except_table195
+ GCC_except_table204
+ GCC_except_table218
+ GCC_except_table219
+ GCC_except_table231
+ GCC_except_table233
+ GCC_except_table234
+ GCC_except_table235
+ GCC_except_table236
+ GCC_except_table237
+ GCC_except_table238
+ GCC_except_table239
+ GCC_except_table242
+ GCC_except_table280
+ GCC_except_table281
+ GCC_except_table299
+ GCC_except_table302
+ GCC_except_table305
+ GCC_except_table313
+ GCC_except_table314
+ GCC_except_table316
+ GCC_except_table317
+ GCC_except_table318
+ GCC_except_table319
+ GCC_except_table320
+ GCC_except_table321
+ GCC_except_table322
+ GCC_except_table352
+ GCC_except_table355
+ GCC_except_table356
+ GCC_except_table370
+ GCC_except_table371
+ GCC_except_table372
+ GCC_except_table373
+ GCC_except_table374
+ GCC_except_table375
+ GCC_except_table376
+ GCC_except_table377
+ GCC_except_table378
+ GCC_except_table379
+ GCC_except_table380
+ GCC_except_table381
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._shouldSkipAccountUpdates
+ OBJC_IVAR_$_AKPDPContext._altDSID
+ OBJC_IVAR_$_AKPDPContext._identifier
+ OBJC_IVAR_$_AKPDPContext._rawPassword
+ OBJC_IVAR_$_AKUserInformation._hasSimpleProfile
+ OBJC_IVAR_$_AKUserInformation._isPDPOperation
+ OBJC_IVAR_$_AKUserInformation._passwordVersion
+ OBJC_IVAR_$_AKUserInformation._pdpState
+ OBJC_IVAR_$_AKUserInformation._srpProtocol
+ _AKPDPStateHeaderKey
+ _AKPDPStateKey
+ _AKPasswordVersionHeaderKey
+ _AKPasswordVersionKey
+ _AKPropertyHasSimpleProfile
+ _AKRequestBodyPDPAttemptsRemaining
+ _AKRequestBodyPDPCountOfDBRRecordsMatchedToNewestRecoveryKey
+ _AKRequestBodyPDPCountOfRecordIdentities
+ _AKRequestBodyPDPIdentityHash
+ _AKRequestBodyPDPPasswordVersionMatchesIdms
+ _AKRequestBodyPDPPrimary
+ _AKRequestBodyPDPRecovery
+ _AKRequestBodyPDPStashedRecoveryTokenMatchesEscrow
+ _AKRequestBodyPDPState
+ _AKSRPIterationCountKey
+ _AKSRPIterationHeaderKey
+ _AKSRPProtocolHeaderKey
+ _AKSRPProtocolKey
+ _AKSRPSaltHeaderKey
+ _AKSRPSaltKey
+ _AKURLBagKeyPDPComplete
+ _AKURLBagKeyPDPMigration
+ _AKURLBagKeyPDPNativeIntermission
+ _AKUserInfoHasSimpleProfilesKey
+ _OBJC_CLASS_$_AKPDPContext
+ _OBJC_METACLASS_$_AKPDPContext
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.444
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.445
+ __54-[AKConfiguration configurationValueForKey:useDomain:]_block_invoke.143
+ __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.412
+ __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.223
+ __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.416
+ __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.431
+ __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.417
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.452
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.453
+ __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.436
+ __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.427
+ __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.430
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.76
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.77
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.100
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.90
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.94
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.97
+ __74-[AKAppleIDAuthenticationController performPdpMigrationWithAltDSID:error:]_block_invoke.434
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.424
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.425
+ __80-[AKAppleIDAuthenticationController performPdpCompleteKeyDropWithAltDSID:error:]_block_invoke.435
+ __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.426
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.65
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.66
+ __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.423
+ __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.667
+ __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.428
+ __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.420
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.442
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.443
+ __91-[AKAppleIDAuthenticationController performPDPNativeIntermissionWithPDPContext:completion:]_block_invoke.408
+ __91-[AKAppleIDAuthenticationController performPDPNativeIntermissionWithPDPContext:completion:]_block_invoke.409
+ __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.106
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.60
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.63
+ __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.429
+ __AKPdpStateOverrideKey
+ __OBJC_$_CLASS_METHODS_AKPDPContext
+ __OBJC_$_CLASS_PROP_LIST_AKPDPContext
+ __OBJC_$_INSTANCE_METHODS_AKPDPContext
+ __OBJC_$_INSTANCE_VARIABLES_AKPDPContext
+ __OBJC_$_PROP_LIST_AKPDPContext
+ __OBJC_CLASS_PROTOCOLS_$_AKPDPContext
+ __OBJC_CLASS_RO_$_AKPDPContext
+ __OBJC_METACLASS_RO_$_AKPDPContext
+ ___74-[AKAppleIDAuthenticationController performPdpMigrationWithAltDSID:error:]_block_invoke
+ ___80-[AKAppleIDAuthenticationController performPdpCompleteKeyDropWithAltDSID:error:]_block_invoke
+ ___91-[AKAppleIDAuthenticationController performPDPNativeIntermissionWithPDPContext:completion:]_block_invoke
+ ___os_log_helper_16_2_3_8_64_8_0_4_0
+ __block_literal_global.102
+ __block_literal_global.116
+ __block_literal_global.218
+ __block_literal_global.262
+ __block_literal_global.300
+ __block_literal_global.411
+ __block_literal_global.448
+ __block_literal_global.708
+ __block_literal_global.710
+ __block_literal_global.712
+ __block_literal_global.714
+ __block_literal_global.716
+ __block_literal_global.719
+ __block_literal_global.721
+ __classIsPDPOperation
+ _kAKAnalyticsAdvancedDataProtectionState
+ _kAKAnalyticsEventRequestDeviceArming
+ _kAKAnalyticsEventRequestDeviceArmingStart
+ _kAKAnalyticsEventWebAccessPush
+ _kAKAnalyticsPdpEligibility
+ _kAKAnalyticsPdpHealth
+ _objc_getProperty
+ _objc_msgSend$_getIsPDPOperation
+ _objc_msgSend$_pdpStateFromRawState:
+ _objc_msgSend$_pdpStateValueForAccount:
+ _objc_msgSend$_setIsPDPOperation:
+ _objc_msgSend$initWithEventName:eventCategory:initData:altDSID:
+ _objc_msgSend$passwordVersion
+ _objc_msgSend$pdpState
+ _objc_msgSend$pdpStateForAccount:
+ _objc_msgSend$pdpStateOverride
+ _objc_msgSend$pdpStateValueForAccount:
+ _objc_msgSend$performPDPNativeIntermissionWithPDPContext:completion:
+ _objc_msgSend$performPdpCompleteKeyDropWithAltDSID:completion:
+ _objc_msgSend$performPdpMigrationWithAltDSID:completion:
+ _objc_msgSend$rawPassword
+ _objc_msgSend$setHasSimpleProfile:
+ _objc_msgSend$setIsPDPOperation:
+ _objc_msgSend$setPasswordVersion:
+ _objc_msgSend$setPdpState:
+ _objc_msgSend$setSrpProtocol:
- GCC_except_table168
- GCC_except_table188
- GCC_except_table196
- GCC_except_table205
- GCC_except_table209
- GCC_except_table212
- GCC_except_table213
- GCC_except_table214
- GCC_except_table217
- GCC_except_table220
- GCC_except_table221
- GCC_except_table228
- GCC_except_table229
- GCC_except_table255
- GCC_except_table256
- GCC_except_table257
- GCC_except_table259
- GCC_except_table260
- GCC_except_table262
- GCC_except_table263
- GCC_except_table268
- GCC_except_table290
- GCC_except_table291
- GCC_except_table309
- GCC_except_table312
- GCC_except_table325
- GCC_except_table326
- GCC_except_table327
- GCC_except_table328
- GCC_except_table329
- GCC_except_table330
- GCC_except_table331
- GCC_except_table332
- GCC_except_table333
- GCC_except_table334
- GCC_except_table362
- GCC_except_table368
- __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.431
- __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.432
- __54-[AKConfiguration configurationValueForKey:useDomain:]_block_invoke.140
- __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.401
- __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.221
- __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.405
- __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.420
- __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.406
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.439
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.440
- __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.423
- __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.416
- __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.419
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.73
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.74
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.88
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.92
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.95
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.98
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.413
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.414
- __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.415
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.63
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.64
- __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.412
- __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.664
- __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.417
- __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.409
- __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.429
- __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.430
- __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.104
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.58
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.59
- __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.418
- __block_literal_global.100
- __block_literal_global.216
- __block_literal_global.259
- __block_literal_global.297
- __block_literal_global.400
- __block_literal_global.439
- __block_literal_global.666
- __block_literal_global.668
- __block_literal_global.670
- __block_literal_global.672
- __block_literal_global.674
- __block_literal_global.677
- __block_literal_global.679
- _objc_msgSend$accountImprovementOptInValueForAccount:
- _objc_msgSend$initWithEventName:eventCategory:initData:
- _objc_msgSend$shouldEnableTelemetryOptIn

```
