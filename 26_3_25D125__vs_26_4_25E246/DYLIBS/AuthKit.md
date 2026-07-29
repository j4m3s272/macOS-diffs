## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit`

```diff

-525.326.4.0.0
-  __TEXT.__text: 0x2b444c
-  __TEXT.__auth_stubs: 0xc80
-  __TEXT.__objc_methlist: 0xe544
-  __TEXT.__const: 0x406f8
-  __TEXT.__cstring: 0xf983
-  __TEXT.__oslogstring: 0x12918
-  __TEXT.__gcc_except_tab: 0xa3a4
+525.475.19.0.0
+  __TEXT.__text: 0x2c0b54
+  __TEXT.__auth_stubs: 0xcc0
+  __TEXT.__objc_methlist: 0xee24
+  __TEXT.__const: 0x40858
+  __TEXT.__cstring: 0x1018c
+  __TEXT.__oslogstring: 0x1389e
+  __TEXT.__gcc_except_tab: 0xa734
   __TEXT.__dlopen_cstrs: 0x2aa
   __TEXT.__ustring: 0x300
-  __TEXT.__unwind_info: 0x4398
-  __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x1d2a
-  __TEXT.__objc_methname: 0x232fd
-  __TEXT.__objc_methtype: 0x47c0
-  __TEXT.__objc_stubs: 0xf700
-  __DATA_CONST.__got: 0x948
-  __DATA_CONST.__const: 0x8910
-  __DATA_CONST.__objc_classlist: 0x668
+  __TEXT.__unwind_info: 0x45d0
+  __TEXT.__eh_frame: 0xf0
+  __TEXT.__objc_classname: 0x1dd5
+  __TEXT.__objc_methname: 0x24a14
+  __TEXT.__objc_methtype: 0x497d
+  __TEXT.__objc_stubs: 0x10140
+  __DATA_CONST.__got: 0x978
+  __DATA_CONST.__const: 0x8a50
+  __DATA_CONST.__objc_classlist: 0x698
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x72b8
+  __DATA_CONST.__objc_selrefs: 0x7708
   __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x418
+  __DATA_CONST.__objc_superrefs: 0x438
   __DATA_CONST.__objc_arraydata: 0x2f8
-  __AUTH_CONST.__auth_got: 0x650
+  __AUTH_CONST.__auth_got: 0x670
   __AUTH_CONST.__auth_ptr: 0x30
-  __AUTH_CONST.__const: 0xc7b0
-  __AUTH_CONST.__cfstring: 0x10680
-  __AUTH_CONST.__objc_const: 0x266e8
+  __AUTH_CONST.__const: 0xc5b0
+  __AUTH_CONST.__cfstring: 0x11220
+  __AUTH_CONST.__objc_const: 0x27ba0
   __AUTH_CONST.__objc_intobj: 0x288
   __AUTH_CONST.__objc_dictobj: 0x438
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH.__objc_data: 0x2b20
-  __DATA.__objc_ivar: 0x107c
-  __DATA.__data: 0x1b40
+  __AUTH.__objc_data: 0x2990
+  __DATA.__objc_ivar: 0x1144
+  __DATA.__data: 0x19d0
   __DATA.__bss: 0x668
-  __DATA.__common: 0xa00
-  __DATA_DIRTY.__objc_data: 0x14f0
-  __DATA_DIRTY.__bss: 0x2c0
+  __DATA.__common: 0xa20
+  __DATA_DIRTY.__objc_data: 0x1860
+  __DATA_DIRTY.__bss: 0x2c8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 9F730F7B-FA56-3A5B-B5E3-43DD90FB510C
-  Functions: 5669
-  Symbols:   15519
+  UUID: E641F6B4-F84C-3C99-A13E-A24F6DA92CC6
+  Functions: 5841
+  Symbols:   16012
   CStrings:  0
 
Symbols:
+ +[AKBAAAttestationData supportsSecureCoding]
+ +[AKCDPFactory generatePDPBlobWithContext:completion:]
+ +[AKHomeDeviceContext contextForRemovalWithAltDSID:hkdIDs:]
+ +[AKHomeDeviceContext supportsSecureCoding]
+ +[AKPDPBlobGenerationContext _decodeSaltFromBase64:error:]
+ +[AKPDPBlobGenerationContext _generateVerifierWithPassword:salt:iteration:protocol:error:]
+ +[AKPDPBlobGenerationContext supportsSecureCoding]
+ +[AKPasswordVerifierGenerator generateVerifierForPassword:salt:iteration:protocol:error:]
+ +[AKSecurityHelper secKeyCopyExternalRepresentationOfKey:error:]
+ +[AKSecurityHelper secKeyCopyPublicKeyFromRefKey:error:]
+ +[NSMutableURLRequest(AuthKit) _ak_anisetteHeadersWithAnisetteData:midKey:otpKey:routingInfoKey:]
+ -[AKAccountManager enforceLivenessNonce:]
+ -[AKAccountManager idmsTrustedDevicesVersionForAccount:]
+ -[AKAccountManager passkeyDeletionAttemptDateForAccount:]
+ -[AKAccountManager setEnforceLivenessNonce:success:]
+ -[AKAccountManager setIdMSTrustedDevicesVersion:forAccount:]
+ -[AKAccountManager setPasskeyDeletionAttemptDate:forAccount:]
+ -[AKAccountManager setPasskeyRegistrationAttemptDate:forAccount:]
+ -[AKAccountManager setTrustedDeviceId:forAccount:]
+ -[AKAccountManager trustedDeviceIdForAccount:]
+ -[AKAccountManager updatePasskeyCredentialsWithAltDSID:username:]
+ -[AKAnisetteData baaAttestationData]
+ -[AKAnisetteData setBaaAttestationData:]
+ -[AKAppleIDAuthenticationContext(ThirdPartyDeviceAuth) configureForThirdPartyDeviceAuthWithAppProvidedData:]
+ -[AKAppleIDAuthenticationController generatePDPBlobWithContext:completion:]
+ -[AKAppleIDAuthenticationController removeHomeDevicesWithContext:completion:]
+ -[AKAppleIDPasskeyAuthenticationController _setCredentialDataManager:]
+ -[AKAppleIDPasskeyAuthenticationController updatePasskeyCredentialWithUserHandle:newName:completion:]
+ -[AKAppleIDPasskeySetupContext forceEnrollmentIgnoringServerState]
+ -[AKAppleIDPasskeySetupContext setForceEnrollmentIgnoringServerState:]
+ -[AKAppleIDSession _addFailureInjectionHeadersIfNeeded:forRequestURL:]
+ -[AKAppleIDSession additionalHeadersForSigning]
+ -[AKAppleIDSession setAdditionalHeadersForSigning:]
+ -[AKAttestationRequestData provisionAnisetteIfNeeded]
+ -[AKAttestationRequestData setProvisionAnisetteIfNeeded:]
+ -[AKAuthorizationPresentationContext iconSystemName]
+ -[AKBAAAttestationData .cxx_destruct]
+ -[AKBAAAttestationData _addAnisetteHeaders:]
+ -[AKBAAAttestationData _addBAAHeaders:]
+ -[AKBAAAttestationData _convertedAttestationHeadersForProxiedDevice:]
+ -[AKBAAAttestationData _isValidBAAState]
+ -[AKBAAAttestationData additionalBAAHeaders]
+ -[AKBAAAttestationData allHeaders]
+ -[AKBAAAttestationData anisetteHeaders]
+ -[AKBAAAttestationData baaAltSignature]
+ -[AKBAAAttestationData baaAttestationHeaders]
+ -[AKBAAAttestationData baaCert]
+ -[AKBAAAttestationData baaDeviceToken]
+ -[AKBAAAttestationData baaError]
+ -[AKBAAAttestationData baaSignature]
+ -[AKBAAAttestationData baaTime]
+ -[AKBAAAttestationData baaVersion]
+ -[AKBAAAttestationData clientOrHostExcludesBAA]
+ -[AKBAAAttestationData companionAttestationHeaders]
+ -[AKBAAAttestationData copyWithZone:]
+ -[AKBAAAttestationData description]
+ -[AKBAAAttestationData encodeWithCoder:]
+ -[AKBAAAttestationData headersForSigning]
+ -[AKBAAAttestationData hostBAAAltSignature]
+ -[AKBAAAttestationData hostBAACert]
+ -[AKBAAAttestationData hostBAAError]
+ -[AKBAAAttestationData hostBAASignature]
+ -[AKBAAAttestationData initWithCoder:]
+ -[AKBAAAttestationData initWithIsVirtualMachine:isInternalBuild:]
+ -[AKBAAAttestationData init]
+ -[AKBAAAttestationData internalDebugTime]
+ -[AKBAAAttestationData internalDigestNoBody]
+ -[AKBAAAttestationData internalDigest]
+ -[AKBAAAttestationData isInternalBuild]
+ -[AKBAAAttestationData isVM]
+ -[AKBAAAttestationData machineID]
+ -[AKBAAAttestationData oneTimePassword]
+ -[AKBAAAttestationData proxiedAttestationHeaders]
+ -[AKBAAAttestationData routingInfo]
+ -[AKBAAAttestationData setAdditionalBAAHeaders:]
+ -[AKBAAAttestationData setBaaAltSignature:]
+ -[AKBAAAttestationData setBaaCert:]
+ -[AKBAAAttestationData setBaaDeviceToken:]
+ -[AKBAAAttestationData setBaaError:]
+ -[AKBAAAttestationData setBaaSignature:]
+ -[AKBAAAttestationData setBaaTime:]
+ -[AKBAAAttestationData setBaaVersion:]
+ -[AKBAAAttestationData setClientOrHostExcludesBAA:]
+ -[AKBAAAttestationData setHostBAAAltSignature:]
+ -[AKBAAAttestationData setHostBAACert:]
+ -[AKBAAAttestationData setHostBAAError:]
+ -[AKBAAAttestationData setHostBAASignature:]
+ -[AKBAAAttestationData setInternalDebugTime:]
+ -[AKBAAAttestationData setInternalDigest:]
+ -[AKBAAAttestationData setInternalDigestNoBody:]
+ -[AKBAAAttestationData setIsInternalBuild:]
+ -[AKBAAAttestationData setIsVM:]
+ -[AKBAAAttestationData setMachineID:]
+ -[AKBAAAttestationData setOneTimePassword:]
+ -[AKBAAAttestationData setRoutingInfo:]
+ -[AKBAAAttestationData setSigningError:]
+ -[AKBAAAttestationData setSigningErrorString:]
+ -[AKBAAAttestationData signingErrorString]
+ -[AKBAAAttestationData updateFromAnisetteData:]
+ -[AKConfiguration failureInjectionConfig]
+ -[AKConfiguration setFailureInjectionConfig:]
+ -[AKConfiguration(OSEligibility) isAdultAgeVerificationRequirementStateScreenTime]
+ -[AKConfiguration(OSEligibility) isAgeVerificationRequirementStateScreenTime]
+ -[AKConfiguration(OSEligibility) isChildAndTeenRestrictionRequirementStateMiniBuddy]
+ -[AKConfiguration(OSEligibility) isChildTeenAgeVerificationRequirementStateScreenTime]
+ -[AKConfiguration(OSEligibility) isUnverifiedAdultRestrictionRequirementStateMiniBuddy]
+ -[AKConfiguration(OSEligibility) setIsAdultAgeVerificationRequirementStateScreenTime:]
+ -[AKConfiguration(OSEligibility) setIsAgeVerificationRequirementStateScreenTime:]
+ -[AKConfiguration(OSEligibility) setIsChildAndTeenRestrictionRequirementStateMiniBuddy:]
+ -[AKConfiguration(OSEligibility) setIsChildTeenAgeVerificationRequirementStateScreenTime:]
+ -[AKConfiguration(OSEligibility) setIsUnverifiedAdultRestrictionRequirementStateMiniBuddy:]
+ -[AKCredentialRequestContext _iconSystemName]
+ -[AKCredentialRequestContext set_iconSystemName:]
+ -[AKDevice _chipID]
+ -[AKDevice _deviceUDID]
+ -[AKDevice _ecid]
+ -[AKDevice _generateLocalDeviceUserId]
+ -[AKDevice _generateStableIdForSDID:lduid:]
+ -[AKDevice _generatesecureDeviceIdWhenIsVM:deviceUDID:chipID:ecid:]
+ -[AKDevice localDeviceUserId]
+ -[AKDevice secureDeviceId]
+ -[AKDevice stableId]
+ -[AKDeviceListResponse idmsTrustedDevicesVersion]
+ -[AKDeviceListResponse setIdmsTrustedDevicesVersion:]
+ -[AKFailureInjectionConfig allowedDomains]
+ -[AKFailureInjectionConfig headerRepresentationForRequestURL:]
+ -[AKFailureInjectionConfig scenario]
+ -[AKFailureInjectionConfig systemFailures]
+ -[AKFailureInjectionConfig validationRequirements]
+ -[AKFeatureManager isDBRTwoEnabled]
+ -[AKFeatureManager isPasskeyValidationFixesEnabled]
+ -[AKFeatureManager isProxBAAEnabled]
+ -[AKFeatureManager isTrustedDeviceIdEnabled]
+ -[AKFeatureManager isVMProxBAAEnabled]
+ -[AKHomeDeviceContext .cxx_destruct]
+ -[AKHomeDeviceContext _identifier]
+ -[AKHomeDeviceContext altDSID]
+ -[AKHomeDeviceContext description]
+ -[AKHomeDeviceContext encodeWithCoder:]
+ -[AKHomeDeviceContext initWithAltDSID:operation:parameters:]
+ -[AKHomeDeviceContext initWithCoder:]
+ -[AKHomeDeviceContext operation]
+ -[AKHomeDeviceContext parameters]
+ -[AKHomeDeviceContext setAltDSID:]
+ -[AKHomeDeviceContext set_identifier:]
+ -[AKHomeDeviceController .cxx_destruct]
+ -[AKHomeDeviceController initWithService:]
+ -[AKHomeDeviceController init]
+ -[AKHomeDeviceController removeDevicesWithContext:completion:]
+ -[AKOSEligibilityManager _fetchRegulatoryRegionsForDomain:]
+ -[AKOSEligibilityManager _regulatoryCountryRegionsFromOSEligibility]
+ -[AKOSEligibilityManager _stringFromXPCArray:]
+ -[AKPDPBlobGenerationContext .cxx_destruct]
+ -[AKPDPBlobGenerationContext altDSID]
+ -[AKPDPBlobGenerationContext encodeWithCoder:]
+ -[AKPDPBlobGenerationContext initWithCoder:]
+ -[AKPDPBlobGenerationContext initWithPassword:clientInfo:telemetryFlowID:altDSID:error:]
+ -[AKPDPBlobGenerationContext initWithPassword:verifier:srpSalt:srpSaltData:srpIteration:srpPasswordVersion:srpProtocol:telemetryFlowID:altDSID:]
+ -[AKPDPBlobGenerationContext password]
+ -[AKPDPBlobGenerationContext srpIteration]
+ -[AKPDPBlobGenerationContext srpPasswordVersion]
+ -[AKPDPBlobGenerationContext srpProtocol]
+ -[AKPDPBlobGenerationContext srpSaltData]
+ -[AKPDPBlobGenerationContext srpSalt]
+ -[AKPDPBlobGenerationContext telemetryFlowID]
+ -[AKPDPBlobGenerationContext verifier]
+ -[AKRemoteDevice _initWithInfo:featureManager:]
+ -[AKRemoteDevice initWithInfo:featureManager:]
+ -[AKRemoteDevice secureDeviceId]
+ -[AKRemoteDevice setSecureDeviceId:]
+ -[AKRemoteDevice setTrustedDeviceId:]
+ -[AKRemoteDevice trustedDeviceId]
+ -[AKUserInformation idmsTrustedDevicesVersion]
+ -[AKUserInformation initWithResponseBody:featureManager:]
+ -[AKUserInformation setActiveHMECount:]
+ -[AKUserInformation setIdmsTrustedDevicesVersion:]
+ -[AKUserInformation setInActiveHMECount:]
+ -[AKUserInformation setTrustedDeviceId:]
+ -[AKUserInformation trustedDeviceId]
+ -[NSMutableURLRequest(AuthKit) ak_addLocalDeviceUserIdHeader]
+ -[NSMutableURLRequest(AuthKit) ak_addSDIDHeader]
+ -[NSMutableURLRequest(AuthKit) ak_addStableIdHeader]
+ GCC_except_table107
+ GCC_except_table110
+ GCC_except_table111
+ GCC_except_table112
+ GCC_except_table121
+ GCC_except_table124
+ GCC_except_table146
+ GCC_except_table147
+ GCC_except_table157
+ GCC_except_table158
+ GCC_except_table167
+ GCC_except_table172
+ GCC_except_table187
+ GCC_except_table197
+ GCC_except_table200
+ GCC_except_table203
+ GCC_except_table209
+ GCC_except_table211
+ GCC_except_table220
+ GCC_except_table221
+ GCC_except_table228
+ GCC_except_table229
+ GCC_except_table240
+ GCC_except_table241
+ GCC_except_table243
+ GCC_except_table244
+ GCC_except_table247
+ GCC_except_table249
+ GCC_except_table290
+ GCC_except_table291
+ GCC_except_table309
+ GCC_except_table312
+ GCC_except_table315
+ GCC_except_table323
+ GCC_except_table324
+ GCC_except_table325
+ GCC_except_table326
+ GCC_except_table327
+ GCC_except_table328
+ GCC_except_table329
+ GCC_except_table362
+ GCC_except_table368
+ GCC_except_table369
+ GCC_except_table382
+ GCC_except_table383
+ GCC_except_table384
+ GCC_except_table385
+ GCC_except_table386
+ GCC_except_table387
+ GCC_except_table388
+ GCC_except_table389
+ GCC_except_table390
+ GCC_except_table391
+ GCC_except_table392
+ OBJC_IVAR_$_AKAnisetteData._baaAttestationData
+ OBJC_IVAR_$_AKAppleIDPasskeyAuthenticationController._credentialDataManager
+ OBJC_IVAR_$_AKAppleIDPasskeySetupContext._forceEnrollmentIgnoringServerState
+ OBJC_IVAR_$_AKAppleIDSession._additionalHeadersForSigning
+ OBJC_IVAR_$_AKAttestationRequestData._provisionAnisetteIfNeeded
+ OBJC_IVAR_$_AKAuthorizationPresentationContext._iconSystemName
+ OBJC_IVAR_$_AKBAAAttestationData._additionalBAAHeaders
+ OBJC_IVAR_$_AKBAAAttestationData._baaAltSignature
+ OBJC_IVAR_$_AKBAAAttestationData._baaCert
+ OBJC_IVAR_$_AKBAAAttestationData._baaDeviceToken
+ OBJC_IVAR_$_AKBAAAttestationData._baaError
+ OBJC_IVAR_$_AKBAAAttestationData._baaSignature
+ OBJC_IVAR_$_AKBAAAttestationData._baaTime
+ OBJC_IVAR_$_AKBAAAttestationData._baaVersion
+ OBJC_IVAR_$_AKBAAAttestationData._clientOrHostExcludesBAA
+ OBJC_IVAR_$_AKBAAAttestationData._hostBAAAltSignature
+ OBJC_IVAR_$_AKBAAAttestationData._hostBAACert
+ OBJC_IVAR_$_AKBAAAttestationData._hostBAAError
+ OBJC_IVAR_$_AKBAAAttestationData._hostBAASignature
+ OBJC_IVAR_$_AKBAAAttestationData._internalDebugTime
+ OBJC_IVAR_$_AKBAAAttestationData._internalDigest
+ OBJC_IVAR_$_AKBAAAttestationData._internalDigestNoBody
+ OBJC_IVAR_$_AKBAAAttestationData._isInternalBuild
+ OBJC_IVAR_$_AKBAAAttestationData._isVM
+ OBJC_IVAR_$_AKBAAAttestationData._machineID
+ OBJC_IVAR_$_AKBAAAttestationData._oneTimePassword
+ OBJC_IVAR_$_AKBAAAttestationData._routingInfo
+ OBJC_IVAR_$_AKBAAAttestationData._signingErrorString
+ OBJC_IVAR_$_AKCredentialRequestContext._iconSystemName
+ OBJC_IVAR_$_AKDeviceListResponse._idmsTrustedDevicesVersion
+ OBJC_IVAR_$_AKFeatureManager._cachedIsDBRTwoEnabled
+ OBJC_IVAR_$_AKFeatureManager._cachedPasskeyValidationFixesEnabled
+ OBJC_IVAR_$_AKFeatureManager._cachedProxBAAEnabled
+ OBJC_IVAR_$_AKFeatureManager._cachedVMProxBAAEnabled
+ OBJC_IVAR_$_AKHomeDeviceContext._altDSID
+ OBJC_IVAR_$_AKHomeDeviceContext._identifier
+ OBJC_IVAR_$_AKHomeDeviceContext._operation
+ OBJC_IVAR_$_AKHomeDeviceContext._parameters
+ OBJC_IVAR_$_AKHomeDeviceController._authController
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._altDSID
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._password
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._srpIteration
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._srpPasswordVersion
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._srpProtocol
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._srpSalt
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._srpSaltData
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._telemetryFlowID
+ OBJC_IVAR_$_AKPDPBlobGenerationContext._verifier
+ OBJC_IVAR_$_AKRemoteDevice._secureDeviceId
+ OBJC_IVAR_$_AKRemoteDevice._trustedDeviceId
+ OBJC_IVAR_$_AKUserInformation._idmsTrustedDevicesVersion
+ OBJC_IVAR_$_AKUserInformation._trustedDeviceId
+ _AKAnisetteCompanionHeaderPrefix
+ _AKAnisetteHeaderPrefix
+ _AKAnisetteProxiedHeaderPrefix
+ _AKAppleIDAuthenticationAppProvidedContextConnectSignedInDependent
+ _AKAppleIDAuthenticationAppProvidedContextHomeDeviceAuth
+ _AKAppleIDAuthenticationAppProvidedContextThirdPartyDeviceAuth
+ _AKAppleIDPasskeyDeletionAttemptDate
+ _AKAuthenticationThirdPartyDeviceDataKey
+ _AKBAACompanionHeaderPrefix
+ _AKBAAHeaderPrefix
+ _AKBAAProxiedHeaderPrefix
+ _AKBAATokenExclusionProcessBagConfigKey
+ _AKClientInfoPasswordVersionKey
+ _AKEnforceLivenessNonce
+ _AKHomeDeviceOperationRemove
+ _AKHomeKitDeviceIDsKey
+ _AKIDMSCompanionHeaderPrefix
+ _AKIDMSHeaderPrefix
+ _AKIDMSProxiedHeaderPrefix
+ _AKIconSystemNameKey
+ _AKIdMSTrustedDevicesVersionKey
+ _AKOSEDomainAdultAgeVerificationRequiredScreenTime
+ _AKOSEDomainAgeVerificationRequiredScreenTime
+ _AKOSEDomainChildAndTeenRestrictionRequiredMiniBuddy
+ _AKOSEDomainChildTeenAgeVerificationRequiredScreenTime
+ _AKOSEDomainUnverifiedAdultRestrictionRequiredMiniBuddy
+ _AKPasswordIterationKey
+ _AKPasswordProtocolKey
+ _AKPasswordSaltKey
+ _AKRequestHeaderTrueValue
+ _AKRequestInternalErrorHeaderKey
+ _AKRequestInternalTimeInfoHeaderKey
+ _AKRequestMachineTypeHeaderKey
+ _AKRequestMachineTypePhysicalValue
+ _AKRequestMachineTypeVirtualValue
+ _AKRequestSigningHeaderBAACompanionTokenKey
+ _AKRequestSigningHeaderBAADeviceTokenKey
+ _AKRequestSigningHeaderBAAProxiedTokenKey
+ _AKRequestSigningHeaderLocalUserUUIDKey
+ _AKRequestSigningHeaderMIDKey
+ _AKRequestSigningHeaderOTPKey
+ _AKRequestSigningHeaderRoutingInfo
+ _AKSecureDeviceIdKey
+ _AKThirdPartyDeviceDataKey
+ _AKTrustedDeviceIdKey
+ _AKURLBagKeyConnectToFamily
+ _AKURLBagKeyHomeAction
+ _AKURLBagKeyPasskeyCleanupDisabled
+ _AKURLBagKeyProxBAADisabled
+ _AKUserAgeRangeHeaderKey
+ _AppleIDAuthSupportCreateVerifier
+ _CMSAttributeParseAppleHashAgilityV2
+ _CMSGetCertificateUsingIssuerSerialNumber
+ _CMSParseEncapsulatedContent
+ _CMSParseSignedData
+ _OBJC_CLASS_$_AKBAAAttestationData
+ _OBJC_CLASS_$_AKFailureInjectionConfig
+ _OBJC_CLASS_$_AKHomeDeviceContext
+ _OBJC_CLASS_$_AKHomeDeviceController
+ _OBJC_CLASS_$_AKPDPBlobGenerationContext
+ _OBJC_CLASS_$_AKPasswordVerifierGenerator
+ _OBJC_METACLASS_$_AKBAAAttestationData
+ _OBJC_METACLASS_$_AKFailureInjectionConfig
+ _OBJC_METACLASS_$_AKHomeDeviceContext
+ _OBJC_METACLASS_$_AKHomeDeviceController
+ _OBJC_METACLASS_$_AKPDPBlobGenerationContext
+ _OBJC_METACLASS_$_AKPasswordVerifierGenerator
+ _SecKeyCopyExternalRepresentation
+ _SecKeyCopyPublicKey
+ __101-[AKAppleIDPasskeyAuthenticationController updatePasskeyCredentialWithUserHandle:newName:completion:]_block_invoke.96
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.451
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.452
+ __52-[AKAppleIDServerResourceLoadDelegate _signRequest:]_block_invoke.173
+ __54-[AKConfiguration configurationValueForKey:useDomain:]_block_invoke.146
+ __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.419
+ __62-[AKFailureInjectionConfig headerRepresentationForRequestURL:]_block_invoke.19
+ __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.226
+ __66-[AKAppleIDServerResourceLoadDelegate _signRequestWithBAAHeaders:]_block_invoke.181
+ __70-[AKAnisetteProvisioningController resetDeviceIdentityWithCompletion:]_block_invoke.58
+ __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.423
+ __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.438
+ __72-[AKAnisetteProvisioningController postAttestationAnalytics:completion:]_block_invoke.64
+ __72-[AKAnisetteProvisioningController refreshBAADeviceTokenWithCompletion:]_block_invoke.59
+ __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.424
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.459
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.460
+ __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.443
+ __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.434
+ __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.437
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.79
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.80
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.81
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.101
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.104
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.98
+ __74-[AKAppleIDAuthenticationController performPdpMigrationWithAltDSID:error:]_block_invoke.441
+ __75-[AKAppleIDAuthenticationController generatePDPBlobWithContext:completion:]_block_invoke.413
+ __75-[AKAppleIDAuthenticationController generatePDPBlobWithContext:completion:]_block_invoke.414
+ __77-[AKAnisetteProvisioningController attestationDataForRequestData:completion:]_block_invoke.45
+ __77-[AKAppleIDAuthenticationController removeHomeDevicesWithContext:completion:]_block_invoke.465
+ __77-[AKAppleIDAuthenticationController removeHomeDevicesWithContext:completion:]_block_invoke.466
+ __78-[AKAnisetteProvisioningController _attestationDataForRequestData:completion:]_block_invoke.50
+ __80-[AKAnisetteProvisioningController _setTimeAdjustmentWithServerTime:completion:]_block_invoke.60
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.431
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.432
+ __80-[AKAppleIDAuthenticationController performPdpCompleteKeyDropWithAltDSID:error:]_block_invoke.442
+ __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.433
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.69
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.70
+ __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.430
+ __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.676
+ __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.435
+ __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.427
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.449
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.450
+ __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.110
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.64
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.65
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.67
+ __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.436
+ __AKAnisetteDataAttestationKey
+ __AKAppleIDPasskeyForceEnrollmentIgnoringServerStateKey
+ __AKFailureInjectionAllowedDomainsKey
+ __AKFailureInjectionConfigKey
+ __AKFailureInjectionScenarioKey
+ __AKFailureInjectionSystemFailuresKey
+ __AKHTTPHeaderLDUID
+ __AKHTTPHeaderSDID
+ __AKHTTPHeaderStableID
+ __OBJC_$_CLASS_METHODS_AKBAAAttestationData
+ __OBJC_$_CLASS_METHODS_AKHomeDeviceContext
+ __OBJC_$_CLASS_METHODS_AKPDPBlobGenerationContext
+ __OBJC_$_CLASS_METHODS_AKPasswordVerifierGenerator
+ __OBJC_$_CLASS_PROP_LIST_AKBAAAttestationData
+ __OBJC_$_CLASS_PROP_LIST_AKHomeDeviceContext
+ __OBJC_$_CLASS_PROP_LIST_AKPDPBlobGenerationContext
+ __OBJC_$_INSTANCE_METHODS_AKAppleIDAuthenticationContext(SecondFactorSupport|LocationNotificationSupport|Accounts|ThirdPartyDeviceAuth)
+ __OBJC_$_INSTANCE_METHODS_AKBAAAttestationData
+ __OBJC_$_INSTANCE_METHODS_AKFailureInjectionConfig
+ __OBJC_$_INSTANCE_METHODS_AKHomeDeviceContext
+ __OBJC_$_INSTANCE_METHODS_AKHomeDeviceController
+ __OBJC_$_INSTANCE_METHODS_AKPDPBlobGenerationContext
+ __OBJC_$_INSTANCE_VARIABLES_AKBAAAttestationData
+ __OBJC_$_INSTANCE_VARIABLES_AKHomeDeviceContext
+ __OBJC_$_INSTANCE_VARIABLES_AKHomeDeviceController
+ __OBJC_$_INSTANCE_VARIABLES_AKPDPBlobGenerationContext
+ __OBJC_$_PROP_LIST_AKBAAAttestationData
+ __OBJC_$_PROP_LIST_AKFailureInjectionConfig
+ __OBJC_$_PROP_LIST_AKHomeDeviceContext
+ __OBJC_$_PROP_LIST_AKPDPBlobGenerationContext
+ __OBJC_CLASS_PROTOCOLS_$_AKBAAAttestationData
+ __OBJC_CLASS_PROTOCOLS_$_AKHomeDeviceContext
+ __OBJC_CLASS_PROTOCOLS_$_AKPDPBlobGenerationContext
+ __OBJC_CLASS_RO_$_AKBAAAttestationData
+ __OBJC_CLASS_RO_$_AKFailureInjectionConfig
+ __OBJC_CLASS_RO_$_AKHomeDeviceContext
+ __OBJC_CLASS_RO_$_AKHomeDeviceController
+ __OBJC_CLASS_RO_$_AKPDPBlobGenerationContext
+ __OBJC_CLASS_RO_$_AKPasswordVerifierGenerator
+ __OBJC_METACLASS_RO_$_AKBAAAttestationData
+ __OBJC_METACLASS_RO_$_AKFailureInjectionConfig
+ __OBJC_METACLASS_RO_$_AKHomeDeviceContext
+ __OBJC_METACLASS_RO_$_AKHomeDeviceController
+ __OBJC_METACLASS_RO_$_AKPDPBlobGenerationContext
+ __OBJC_METACLASS_RO_$_AKPasswordVerifierGenerator
+ ___101-[AKAppleIDPasskeyAuthenticationController updatePasskeyCredentialWithUserHandle:newName:completion:]_block_invoke
+ ___54+[AKCDPFactory generatePDPBlobWithContext:completion:]_block_invoke
+ ___62-[AKFailureInjectionConfig headerRepresentationForRequestURL:]_block_invoke
+ ___65-[AKAccountManager updatePasskeyCredentialsWithAltDSID:username:]_block_invoke
+ ___75-[AKAppleIDAuthenticationController generatePDPBlobWithContext:completion:]_block_invoke
+ ___77-[AKAppleIDAuthenticationController removeHomeDevicesWithContext:completion:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e25_B32?0"NSString"8Q16^B24l
+ ___block_descriptor_48_e8_32s40s_e20_v20?0B8"NSError"12l
+ ___block_descriptor_56_e8_32bs_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___block_descriptor_56_e8_32s40bs48r_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___block_descriptor_56_e8_32s40r48r_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___block_descriptor_64_e8_32bs40r_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48s56bs_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48bs_e42_v24?0"AKBAAAttestationData"8"NSError"16l
+ ___get_ASCredentialDataManagerWrapperClass_block_invoke
+ ___os_log_helper_16_2_3_8_0_8_112_8_64
+ ___os_log_helper_16_2_4_8_64_8_64_8_64_8_64
+ __block_literal_global.106
+ __block_literal_global.120
+ __block_literal_global.148
+ __block_literal_global.221
+ __block_literal_global.269
+ __block_literal_global.307
+ __block_literal_global.418
+ __block_literal_global.457
+ __block_literal_global.53
+ __block_literal_global.62
+ __block_literal_global.735
+ __block_literal_global.737
+ __block_literal_global.739
+ __block_literal_global.741
+ __block_literal_global.743
+ __block_literal_global.746
+ __block_literal_global.748
+ _get_ASCredentialDataManagerWrapperClass
+ _kAKAdultAgeVerificationRequiredScreenTimeDomain
+ _kAKAgeVerificationRequiredScreenTimeDomain
+ _kAKAnalyticsPdpState
+ _kAKChildAndTeenRestrictionRequiredMiniBuddyDomain
+ _kAKChildTeenAgeVerificationRequiredScreenTimeDomain
+ _kAKPDPBlobGenerationContextAltDSIDKey
+ _kAKPDPBlobGenerationContextPasswordKey
+ _kAKPDPBlobGenerationContextSRPIterationKey
+ _kAKPDPBlobGenerationContextSRPPasswordVersionKey
+ _kAKPDPBlobGenerationContextSRPProtocolKey
+ _kAKPDPBlobGenerationContextSRPSaltBase64Key
+ _kAKPDPBlobGenerationContextSRPSaltDataKey
+ _kAKPDPBlobGenerationContextTelemetryFlowIDKey
+ _kAKPDPBlobGenerationContextVerifierKey
+ _kAKUnverifiedAdultRestrictionRequiredMiniBuddyDomain
+ _malloc
+ _objc_msgSend$_addAnisetteHeaders:
+ _objc_msgSend$_addBAAHeaders:
+ _objc_msgSend$_addFailureInjectionHeadersIfNeeded:forRequestURL:
+ _objc_msgSend$_ak_anisetteHeadersWithAnisetteData:midKey:otpKey:routingInfoKey:
+ _objc_msgSend$_chipID
+ _objc_msgSend$_convertedAttestationHeadersForProxiedDevice:
+ _objc_msgSend$_decodeSaltFromBase64:error:
+ _objc_msgSend$_deviceUDID
+ _objc_msgSend$_ecid
+ _objc_msgSend$_fetchRegulatoryRegionsForDomain:
+ _objc_msgSend$_generateLocalDeviceUserId
+ _objc_msgSend$_generateStableIdForSDID:lduid:
+ _objc_msgSend$_generateVerifierWithPassword:salt:iteration:protocol:error:
+ _objc_msgSend$_generatesecureDeviceIdWhenIsVM:deviceUDID:chipID:ecid:
+ _objc_msgSend$_iconSystemName
+ _objc_msgSend$_initWithInfo:featureManager:
+ _objc_msgSend$_isValidBAAState
+ _objc_msgSend$_regulatoryCountryRegionsFromOSEligibility
+ _objc_msgSend$_stringFromXPCArray:
+ _objc_msgSend$additionalBAAHeaders
+ _objc_msgSend$additionalHeadersForSigning
+ _objc_msgSend$ak_addLocalDeviceUserIdHeader
+ _objc_msgSend$ak_addSDIDHeader
+ _objc_msgSend$ak_addStableIdHeader
+ _objc_msgSend$ak_attestationErrorWithCode:underlyingError:
+ _objc_msgSend$ak_errorsHeaderStringWithMessage
+ _objc_msgSend$allHeaders
+ _objc_msgSend$allowedDomains
+ _objc_msgSend$baaAltSignature
+ _objc_msgSend$baaAttestationData
+ _objc_msgSend$baaCert
+ _objc_msgSend$baaDeviceToken
+ _objc_msgSend$baaError
+ _objc_msgSend$baaSignature
+ _objc_msgSend$baaTime
+ _objc_msgSend$clientOrHostExcludesBAA
+ _objc_msgSend$companionAttestationHeaders
+ _objc_msgSend$failureInjectionConfig
+ _objc_msgSend$generatePDPBlobWithCompletion:
+ _objc_msgSend$generatePDPBlobWithContext:completion:
+ _objc_msgSend$generateVerifierForPassword:salt:iteration:protocol:error:
+ _objc_msgSend$headerRepresentationForRequestURL:
+ _objc_msgSend$hostBAAAltSignature
+ _objc_msgSend$hostBAACert
+ _objc_msgSend$hostBAAError
+ _objc_msgSend$hostBAASignature
+ _objc_msgSend$indexOfObjectPassingTest:
+ _objc_msgSend$initWithAltDSID:operation:parameters:
+ _objc_msgSend$initWithInfo:featureManager:
+ _objc_msgSend$initWithIsVirtualMachine:isInternalBuild:
+ _objc_msgSend$initWithPassword:verifier:srpSalt:srpSaltData:srpIteration:srpPasswordVersion:srpProtocol:telemetryFlowID:altDSID:
+ _objc_msgSend$initWithResponseBody:featureManager:
+ _objc_msgSend$initWithService:
+ _objc_msgSend$internalDebugTime
+ _objc_msgSend$internalDigest
+ _objc_msgSend$internalDigestNoBody
+ _objc_msgSend$isPhysicalDeviceBAAValidationEnabled
+ _objc_msgSend$isTrustedDeviceIdEnabled
+ _objc_msgSend$isVM
+ _objc_msgSend$localDeviceUserId
+ _objc_msgSend$operation
+ _objc_msgSend$parameters
+ _objc_msgSend$proxiedAttestationHeaders
+ _objc_msgSend$removeHomeDevicesWithContext:completion:
+ _objc_msgSend$reportPublicKeyCredentialUpdateForRelyingPartyIdentifier:userHandle:newName:completionHandler:
+ _objc_msgSend$scenario
+ _objc_msgSend$secureDeviceId
+ _objc_msgSend$setActiveHMECount:
+ _objc_msgSend$setAdditionalHeadersForSigning:
+ _objc_msgSend$setAppProvidedData:
+ _objc_msgSend$setIdmsTrustedDevicesVersion:
+ _objc_msgSend$setInActiveHMECount:
+ _objc_msgSend$setMachineID:
+ _objc_msgSend$setOneTimePassword:
+ _objc_msgSend$setRoutingInfo:
+ _objc_msgSend$setShouldShowNotifications:
+ _objc_msgSend$setSigningErrorString:
+ _objc_msgSend$setTrustedDeviceId:
+ _objc_msgSend$setWithObject:
+ _objc_msgSend$signingErrorString
+ _objc_msgSend$stableId
+ _objc_msgSend$stateControllerWithContext:
+ _objc_msgSend$systemFailures
+ _objc_msgSend$unsignedLongValue
+ _objc_msgSend$updatePasskeyCredentialWithUserHandle:newName:completion:
+ _objc_msgSend$updatePasskeyCredentialsWithAltDSID:username:
+ _objc_setProperty_atomic_copy
+ get_ASCredentialDataManagerWrapperClass.softClass
- -[AKAccountManager passkeysDeletionAttemptDateForAccount:]
- -[AKAccountManager setPasskeyRegistrationAttemptDateForAccount:forAccount:]
- -[AKAccountManager setPasskeysDeletionAttemptDate:forAccount:]
- -[AKFeatureManager isAppleIDPasskeyFeatureEnabled]
- -[AKFeatureManager refreshServerConfiguration]
- -[AKOSEligibilityManager _stringFromXPCArray:logPrefix:]
- -[AKRemoteDevice _initWithInfo:]
- -[AKURLBag isPasskeyCleanupDisabled]
- GCC_except_table114
- GCC_except_table116
- GCC_except_table117
- GCC_except_table119
- GCC_except_table127
- GCC_except_table128
- GCC_except_table131
- GCC_except_table154
- GCC_except_table159
- GCC_except_table178
- GCC_except_table190
- GCC_except_table195
- GCC_except_table204
- GCC_except_table216
- GCC_except_table218
- GCC_except_table219
- GCC_except_table222
- GCC_except_table225
- GCC_except_table226
- GCC_except_table233
- GCC_except_table234
- GCC_except_table261
- GCC_except_table264
- GCC_except_table265
- GCC_except_table267
- GCC_except_table270
- GCC_except_table271
- GCC_except_table277
- GCC_except_table297
- GCC_except_table298
- GCC_except_table316
- GCC_except_table319
- GCC_except_table322
- GCC_except_table335
- GCC_except_table336
- GCC_except_table337
- GCC_except_table338
- GCC_except_table339
- GCC_except_table340
- GCC_except_table341
- GCC_except_table371
- GCC_except_table377
- GCC_except_table378
- GCC_except_table64
- GCC_except_table65
- OBJC_IVAR_$_AKFeatureManager._cachedIsAppleIDPasskeyFeatureEnabled
- OBJC_IVAR_$_AKFeatureManager._cachedServerControlConsentRepromptDisabled
- _AKAppleIDPasskeysDeletionAttemptDate
- _AKRequestHeaderDeviceTokenKey
- __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.444
- __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.445
- __54-[AKConfiguration configurationValueForKey:useDomain:]_block_invoke.143
- __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.412
- __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.223
- __66-[AKAppleIDServerResourceLoadDelegate _signRequestWithBAAHeaders:]_block_invoke.179
- __70-[AKAnisetteProvisioningController resetDeviceIdentityWithCompletion:]_block_invoke.56
- __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.416
- __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.431
- __72-[AKAnisetteProvisioningController postAttestationAnalytics:completion:]_block_invoke.63
- __72-[AKAnisetteProvisioningController refreshBAADeviceTokenWithCompletion:]_block_invoke.58
- __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.417
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.452
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.453
- __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.436
- __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.427
- __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.430
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.75
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.76
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.77
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.100
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.90
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.97
- __74-[AKAppleIDAuthenticationController performPdpMigrationWithAltDSID:error:]_block_invoke.434
- __77-[AKAnisetteProvisioningController attestationDataForRequestData:completion:]_block_invoke.44
- __78-[AKAnisetteProvisioningController _attestationDataForRequestData:completion:]_block_invoke.49
- __80-[AKAnisetteProvisioningController _setTimeAdjustmentWithServerTime:completion:]_block_invoke.59
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.424
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.425
- __80-[AKAppleIDAuthenticationController performPdpCompleteKeyDropWithAltDSID:error:]_block_invoke.435
- __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.426
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.65
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.66
- __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.423
- __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.667
- __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.428
- __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.420
- __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.442
- __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.443
- __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.106
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.60
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.61
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.63
- __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.429
- __AKURLBagKeyPasskeyCleanupDisabled
- __OBJC_$_INSTANCE_METHODS_AKAppleIDAuthenticationContext(Accounts|SecondFactorSupport|LocationNotificationSupport)
- ___46-[AKFeatureManager refreshServerConfiguration]_block_invoke
- ___block_descriptor_40_e8_32bs_e39_v24?0"AKAttestationData"8"NSError"16l
- ___block_descriptor_40_e8_32s_e20_v24?08"NSError"16l
- ___block_descriptor_56_e8_32bs_e39_v24?0"AKAttestationData"8"NSError"16l
- ___block_descriptor_56_e8_32s40bs48r_e39_v24?0"AKAttestationData"8"NSError"16l
- ___block_descriptor_56_e8_32s40r48r_e39_v24?0"AKAttestationData"8"NSError"16l
- ___block_descriptor_64_e8_32s40s48s56bs_e39_v24?0"AKAttestationData"8"NSError"16l
- ___block_descriptor_72_e8_32s40s48bs_e39_v24?0"AKAttestationData"8"NSError"16l
- __block_literal_global.102
- __block_literal_global.116
- __block_literal_global.145
- __block_literal_global.218
- __block_literal_global.262
- __block_literal_global.300
- __block_literal_global.411
- __block_literal_global.448
- __block_literal_global.58
- __block_literal_global.708
- __block_literal_global.710
- __block_literal_global.712
- __block_literal_global.714
- __block_literal_global.716
- __block_literal_global.719
- __block_literal_global.721
- _kAKAnalyticsEscapeOffer
- _kAKAnalyticsPdpEligibility
- _objc_msgSend$_initWithInfo:
- _objc_msgSend$_stringFromXPCArray:logPrefix:
- _objc_msgSend$configurationValueForKey:completion:
- _objc_msgSend$refreshServerConfiguration

```
