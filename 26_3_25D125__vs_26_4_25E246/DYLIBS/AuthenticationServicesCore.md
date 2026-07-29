## AuthenticationServicesCore

> `/System/Library/PrivateFrameworks/AuthenticationServicesCore.framework/Versions/A/AuthenticationServicesCore`

```diff

-623.2.7.11.6
-  __TEXT.__text: 0xb9b34
-  __TEXT.__auth_stubs: 0x21c0
-  __TEXT.__objc_methlist: 0x3900
-  __TEXT.__const: 0xbcc8
-  __TEXT.__cstring: 0x5662
-  __TEXT.__oslogstring: 0x328d
-  __TEXT.__gcc_except_tab: 0x320
+624.1.16.11.4
+  __TEXT.__text: 0xc1f3c
+  __TEXT.__auth_stubs: 0x21e0
+  __TEXT.__objc_methlist: 0x3960
+  __TEXT.__const: 0xbf38
+  __TEXT.__cstring: 0x3b81
+  __TEXT.__oslogstring: 0x330d
+  __TEXT.__gcc_except_tab: 0x318
   __TEXT.__ustring: 0x48e
   __TEXT.__dlopen_cstrs: 0x5a
-  __TEXT.__swift5_typeref: 0x216f
-  __TEXT.__constg_swiftt: 0x22d0
+  __TEXT.__swift5_typeref: 0x22d7
+  __TEXT.__constg_swiftt: 0x2354
   __TEXT.__swift5_reflstr: 0x1511
-  __TEXT.__swift5_fieldmd: 0x20f8
+  __TEXT.__swift5_fieldmd: 0x2118
   __TEXT.__swift5_builtin: 0xa0
   __TEXT.__swift5_assocty: 0x3f0
-  __TEXT.__swift5_proto: 0x904
+  __TEXT.__swift5_proto: 0x910
   __TEXT.__swift5_types: 0x28c
-  __TEXT.__swift5_capture: 0x4a8
-  __TEXT.__swift_as_entry: 0x80
-  __TEXT.__swift_as_ret: 0x68
-  __TEXT.__swift5_protos: 0x20
+  __TEXT.__swift5_capture: 0x51c
+  __TEXT.__swift_as_entry: 0xc0
+  __TEXT.__swift_as_ret: 0xa4
+  __TEXT.__swift5_protos: 0x28
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3328
-  __TEXT.__eh_frame: 0x4170
-  __TEXT.__objc_classname: 0x7dd
-  __TEXT.__objc_methname: 0xb057
-  __TEXT.__objc_methtype: 0x27e6
-  __TEXT.__objc_stubs: 0x4780
-  __DATA_CONST.__got: 0x838
+  __TEXT.__unwind_info: 0x33c8
+  __TEXT.__eh_frame: 0x44d8
+  __TEXT.__objc_classname: 0xff2
+  __TEXT.__objc_methname: 0xc089
+  __TEXT.__objc_methtype: 0x2ebe
+  __TEXT.__objc_stubs: 0x5340
+  __DATA_CONST.__got: 0x840
   __DATA_CONST.__const: 0x4e8
   __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x168
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d40
+  __DATA_CONST.__objc_selrefs: 0x1d80
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0xf8
-  __AUTH_CONST.__auth_got: 0x10f0
-  __AUTH_CONST.__auth_ptr: 0x7c0
-  __AUTH_CONST.__const: 0x6698
-  __AUTH_CONST.__cfstring: 0x1e60
-  __AUTH_CONST.__objc_const: 0x77b0
+  __AUTH_CONST.__auth_got: 0x1100
+  __AUTH_CONST.__auth_ptr: 0x7d0
+  __AUTH_CONST.__const: 0x68b8
+  __AUTH_CONST.__cfstring: 0x1e80
+  __AUTH_CONST.__objc_const: 0x7818
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH.__objc_data: 0xc48
   __AUTH.__data: 0x450
-  __DATA.__objc_ivar: 0x3e0
-  __DATA.__data: 0x2710
-  __DATA.__bss: 0x10a20
+  __DATA.__objc_ivar: 0x3e8
+  __DATA.__data: 0x2790
+  __DATA.__bss: 0x10ab0
   __DATA.__common: 0x1a8
-  __DATA_DIRTY.__objc_data: 0x1a48
-  __DATA_DIRTY.__data: 0x1028
+  __DATA_DIRTY.__objc_data: 0x1a50
+  __DATA_DIRTY.__data: 0x1080
   __DATA_DIRTY.__bss: 0x1300
   __DATA_DIRTY.__common: 0x98
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /System/Library/PrivateFrameworks/SharedWebCredentials.framework/Versions/A/SharedWebCredentials
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
+  - /System/Library/PrivateFrameworks/URLFormatting.framework/Versions/A/URLFormatting
   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: DE63F543-27E3-37B1-A1EB-6B1604865C5F
-  Functions: 4741
-  Symbols:   4167
+  UUID: 5A09AD69-7FEE-369B-B9B2-CE76E0042902
+  Functions: 4813
+  Symbols:   4324
   CStrings:  0
 
Symbols:
+ +[ASCWebKitSPISupport getIsDeviceConfiguredForPasskeysWithCompletionHandler:]
+ +[ASCWebKitSPISupport getIsDeviceConfiguredForPasskeysWithCompletionHandler:].cold.1
+ -[ASCAgent getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:]
+ -[ASCAgentProxy getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:]
+ -[ASCSecurityKeyPublicKeyCredentialAssertion extensions]
+ -[ASCSecurityKeyPublicKeyCredentialAssertion initWithRelyingPartyIdentifier:authenticatorData:signature:userHandle:rawClientDataJSON:credentialID:extensionOutputsCBOR:attachment:appID:extensions:]
+ -[ASCSecurityKeyPublicKeyCredentialAssertion setExtensions:]
+ -[ASCSecurityKeyPublicKeyCredentialRegistration extensions]
+ -[ASCSecurityKeyPublicKeyCredentialRegistration initWithRelyingPartyIdentifier:attestationObject:rawClientDataJSON:credentialID:transports:extensionOutputsCBOR:attachment:extensions:]
+ -[ASCSecurityKeyPublicKeyCredentialRegistration setExtensions:]
+ GCC_except_table105
+ GCC_except_table116
+ GCC_except_table167
+ GCC_except_table82
+ OBJC_IVAR_$_ASCSecurityKeyPublicKeyCredentialAssertion._extensions
+ OBJC_IVAR_$_ASCSecurityKeyPublicKeyCredentialRegistration._extensions
+ _ASAuthenticationRequestQueryCredentialProvidersEntitlement
+ _OBJC_CLASS_$_ASCredentialProvider
+ _OBJC_METACLASS_$_ASCredentialProvider
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _PROTOCOLS__TtC26AuthenticationServicesCore13ASCABLEClient.6
+ _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.2
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.124
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.128
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.180
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.180.cold.1
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.182
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.187
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.187.cold.1
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke_2.125
+ __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke_2.125.cold.1
+ __32-[ASCAgent cancelCurrentRequest]_block_invoke.244
+ __47-[ASCAgent listener:shouldAcceptNewConnection:]_block_invoke.311
+ __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.461
+ __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.464
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.491
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.496
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.496.cold.1
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.498
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.501
+ __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.389
+ __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.392
+ __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.318
+ __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.318.cold.1
+ __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.321
+ __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.321.cold.1
+ __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.325
+ __69-[ASCAgent beginAuthorizationForApplicationIdentifier:withPresenter:]_block_invoke.303
+ __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.232
+ __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.232.cold.1
+ __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.236
+ __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.236.cold.1
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.60
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.60.cold.1
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.61
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.68
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke_2.69
+ __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke_2.69.cold.1
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.102
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.102.cold.1
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.115
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.119
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.87
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.92
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.88
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.97
+ __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.97.cold.1
+ __79-[ASCAgentProxy getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:]_block_invoke_2.cold.1
+ __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.84
+ __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.85
+ __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.86
+ __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.86.cold.1
+ __87-[ASCAgent _canPerformConditionalRegistrationInICloudKeychainForUsername:relyingParty:]_block_invoke.472
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.396.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.405
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.414
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.414.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.418
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.418.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.428
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.428.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.432
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.435
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.435.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.436.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.442
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.451
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.451.cold.1
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.253
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.253.cold.1
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.263.cold.1
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.266
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.271
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.276
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.276.cold.1
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.277
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.295
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.274
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.274.cold.1
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.289
+ __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_3.275
+ __DATA_ASCredentialProvider
+ __DATA__TtCE26AuthenticationServicesCoreCSo20ASCredentialProviderP33_BF2088E1C5BB22E1CCC92BAD2ABEE2803Box
+ __IVARS_ASCredentialProvider
+ __IVARS__TtCE26AuthenticationServicesCoreCSo20ASCredentialProviderP33_BF2088E1C5BB22E1CCC92BAD2ABEE2803Box
+ __METACLASS_DATA_ASCredentialProvider
+ __METACLASS_DATA__TtCE26AuthenticationServicesCoreCSo20ASCredentialProviderP33_BF2088E1C5BB22E1CCC92BAD2ABEE2803Box
+ __OBJC_$_INSTANCE_METHODS_ASCredentialProvider(AuthenticationServicesCore)
+ ___77+[ASCWebKitSPISupport getIsDeviceConfiguredForPasskeysWithCompletionHandler:]_block_invoke
+ ___79-[ASCAgentProxy getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:]_block_invoke
+ ___79-[ASCAgentProxy getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:]_block_invoke_2
+ ___swift_project_boxed_opaque_existential_0
+ __block_literal_global.104
+ __block_literal_global.121
+ __block_literal_global.123
+ __block_literal_global.16
+ __block_literal_global.189
+ __block_literal_global.238
+ __block_literal_global.249
+ __block_literal_global.255
+ __block_literal_global.265
+ __block_literal_global.279
+ __block_literal_global.297
+ __block_literal_global.305
+ __block_literal_global.309
+ __block_literal_global.320
+ __block_literal_global.329
+ __block_literal_global.342
+ __block_literal_global.353
+ __block_literal_global.371
+ __block_literal_global.374
+ __block_literal_global.391
+ __block_literal_global.395
+ __block_literal_global.407
+ __block_literal_global.410
+ __block_literal_global.424
+ __block_literal_global.434
+ __block_literal_global.444
+ __block_literal_global.447
+ __block_literal_global.455
+ __block_literal_global.458
+ __block_literal_global.463
+ __block_literal_global.466
+ __block_literal_global.471
+ __block_literal_global.474
+ __block_literal_global.481
+ __block_literal_global.485
+ __block_literal_global.493
+ __block_literal_global.500
+ __block_literal_global.503
+ __block_literal_global.507
+ __block_literal_global.63
+ __block_literal_global.67
+ __block_literal_global.83
+ __block_literal_global.95
+ __swift_get_extra_inhabitant_index.49Tm
+ __swift_store_extra_inhabitant_index.50Tm
+ _associated conformance 26AuthenticationServicesCore20ASCredentialProviderOSHAASQ
+ _associated conformance 26AuthenticationServicesCore20ASCredentialProviderOs12IdentifiableAA2IDsADP_SH
+ _get_enum_tag_for_layout_string 26AuthenticationServicesCore20ASCredentialProviderO
+ _objc_msgSend$UUIDWithData:
+ _objc_msgSend$_lp_userVisibleHost
+ _objc_msgSend$aa_altDSID
+ _objc_msgSend$aa_primaryAppleAccount
+ _objc_msgSend$aa_primaryEmail
+ _objc_msgSend$assetWithIdentifier:
+ _objc_msgSend$cableClientWillAuthenticate:
+ _objc_msgSend$cableClientWillConnect:
+ _objc_msgSend$canUse
+ _objc_msgSend$cancelWithCloseCode:reason:
+ _objc_msgSend$cborWithData:
+ _objc_msgSend$cborWithDictionary:
+ _objc_msgSend$cborWithInteger:
+ _objc_msgSend$cborWithUTF8String:
+ _objc_msgSend$complete
+ _objc_msgSend$data
+ _objc_msgSend$dataForKey:
+ _objc_msgSend$declaration
+ _objc_msgSend$declarationIdentifier
+ _objc_msgSend$decodeFromData:
+ _objc_msgSend$defaultSessionConfiguration
+ _objc_msgSend$descriptorForRequiredKeysForStyle:
+ _objc_msgSend$dictionary
+ _objc_msgSend$displayNameForExtension:
+ _objc_msgSend$emailAddresses
+ _objc_msgSend$encodeDigitalCredentialJSONCommandForAuthenticatorWithAuthenticatorSupportedExtensions:
+ _objc_msgSend$encodeDigitalCredentialJSONCommandForAuthenticatorWithAuthenticatorSupportedExtensions:completionHandler:
+ _objc_msgSend$encodeGetAssertionCTAPCommandForAuthenticatorWithUserVerificationAvailability:authenticatorSupportedExtensions:
+ _objc_msgSend$encodeMakeCredentialCTAPCommandForAuthenticatorWithUserVerificationAvailability:authenticatorSupportedExtensions:
+ _objc_msgSend$ephemeralSessionConfiguration
+ _objc_msgSend$extensionIsEnabled:
+ _objc_msgSend$familyName
+ _objc_msgSend$familyNameForAccount:
+ _objc_msgSend$formattedStringValue
+ _objc_msgSend$forwardingEmailForAccount:
+ _objc_msgSend$getAllExtensionsWithCompletion:
+ _objc_msgSend$getEnabledCredentialProviderAppBundleIDsWithCompletionHandler:
+ _objc_msgSend$getEnabledCredentialProviderAppBundleIDsWithConnection:extensionManager:completionHandler:
+ _objc_msgSend$getEnabledExtensionsWithCompletion:
+ _objc_msgSend$getIsDeviceConfiguredForPasskeysWithCompletionHandler:
+ _objc_msgSend$getPhoneNumber:error:
+ _objc_msgSend$getSubscriptionInfoWithError:
+ _objc_msgSend$givenName
+ _objc_msgSend$givenNameForAccount:
+ _objc_msgSend$initForExternalProviderWithExtension:applicationBundleID:displayName:
+ _objc_msgSend$initForPasswordsApp
+ _objc_msgSend$initWithAdapter:inPlaceUpdates:
+ _objc_msgSend$initWithBool:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$initWithKey:altDSID:originType:originIdentifier:
+ _objc_msgSend$initWithQueue:
+ _objc_msgSend$initWithRelyingPartyIdentifier:attestationObject:rawClientDataJSON:credentialID:transports:extensionOutputsCBOR:attachment:extensions:
+ _objc_msgSend$initWithRelyingPartyIdentifier:authenticatorData:signature:userHandle:rawClientDataJSON:credentialID:extensionOutputsCBOR:attachment:appID:extensions:
+ _objc_msgSend$initWithStringValue:
+ _objc_msgSend$initWithTrust:
+ _objc_msgSend$isPasswordsAppInstalled
+ _objc_msgSend$isStringPhoneNumber:
+ _objc_msgSend$key
+ _objc_msgSend$logAuthenticationStartedEventIfNeeded
+ _objc_msgSend$middleName
+ _objc_msgSend$namePrefix
+ _objc_msgSend$nameSuffix
+ _objc_msgSend$newDeclarationKey:
+ _objc_msgSend$newDeclarationKeyWithSubscriberIdentifier:reference:
+ _objc_msgSend$number
+ _objc_msgSend$operatingSystemVersion
+ _objc_msgSend$payloadAttestationIdentityAssetReference
+ _objc_msgSend$payloadRelyingParties
+ _objc_msgSend$phoneNumbers
+ _objc_msgSend$primaryAuthKitAccount
+ _objc_msgSend$privateEmailAddress
+ _objc_msgSend$protectionSpace
+ _objc_msgSend$registerPrivateEmailWithContext:completion:
+ _objc_msgSend$requestFeatureWithId:completion:
+ _objc_msgSend$resolveKeychainAsset:assetIdentifier:accessGroup:completionHandler:
+ _objc_msgSend$respondsToSelector:
+ _objc_msgSend$safari_hasSameOriginAsURL:
+ _objc_msgSend$safari_stringByRemovingTopLevelDomainFromHost
+ _objc_msgSend$safari_stringByTrimmingWhitespace
+ _objc_msgSend$scanForPeripheralsWithServices:options:
+ _objc_msgSend$serverTrust
+ _objc_msgSend$sessionWithConfiguration:
+ _objc_msgSend$sessionWithConfiguration:delegate:delegateQueue:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$sf_applicationRecordForContainingApp
+ _objc_msgSend$sharedSession
+ _objc_msgSend$stopScan
+ _objc_msgSend$string
+ _objc_msgSend$stringForKey:
+ _objc_msgSend$stringValue
+ _objc_msgSend$subscriptions
+ _objc_msgSend$unassignAssets:scope:completionHandler:
+ _objc_msgSend$unifiedMeContactWithKeysToFetch:error:
+ _objc_msgSend$userIsEligibleForPasskeysWithICloudKeychain
+ _objc_msgSend$value
+ _objc_msgSend$waitForCompletion
+ _objc_msgSend$webSocketTaskWithRequest:
+ _swift_continuation_resume
+ _symbolic $s26AuthenticationServicesCore29ASCredentialProvidersProviderP
+ _symbolic $s26AuthenticationServicesCore40ASCredentialProvidersSynchronousProviderP
+ _symbolic Say_____GSg 26AuthenticationServicesCore20ASCredentialProviderO
+ _symbolic ScCy______p______pG So21ASCCredentialProtocolP s5ErrorP
+ _symbolic SccySaySo11NSExtensionCG_____G s5NeverO
+ _symbolic SccySb_____G s5NeverO
+ _symbolic So15NSXPCConnectionC
+ _symbolic So20ASCredentialProviderC
+ _symbolic So36SFCredentialProviderExtensionManagerC
+ _symbolic So5NSSetCSgSo7NSErrorCSgIeyByy_
+ _symbolic So8ASCAgentCXMo
+ _symbolic _____ 26AuthenticationServicesCore20ASCredentialProviderO
+ _symbolic _____ So20ASCredentialProviderC26AuthenticationServicesCoreE3Box015_BF2088E1C5BB22H16CCC92BAD2ABEE280LLC
+ _symbolic _____Sg_ABt 10Foundation20PersonNameComponentsV
+ _symbolic _____Sg_ABt 10Foundation3URLV
+ _symbolic ______p So21ASCCredentialProtocolP
+ _symbolic _____y_____G s11_SetStorageC 26AuthenticationServicesCore20ASCredentialProviderO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 26AuthenticationServicesCore20ASCredentialProviderO
+ _type_layout_string 26AuthenticationServicesCore20ASCredentialProviderO
+ block_copy_helper.18
+ block_copy_helper.5
+ block_copy_helper.8
+ block_descriptor.10
+ block_descriptor.20
+ block_descriptor.7
+ block_destroy_helper.19
+ block_destroy_helper.6
+ block_destroy_helper.9
+ getIsDeviceConfiguredForPasskeysWithCompletionHandler:.agentProxy
+ getIsDeviceConfiguredForPasskeysWithCompletionHandler:.onceToken
+ objectdestroy.12Tm
+ objectdestroy.59Tm
+ objectdestroy.5Tm
+ objectdestroy.9Tm
- -[ASCSecurityKeyPublicKeyCredentialAssertion initWithRelyingPartyIdentifier:authenticatorData:signature:userHandle:rawClientDataJSON:credentialID:extensionOutputsCBOR:attachment:appID:]
- -[ASCSecurityKeyPublicKeyCredentialRegistration initWithRelyingPartyIdentifier:attestationObject:rawClientDataJSON:credentialID:transports:extensionOutputsCBOR:attachment:]
- GCC_except_table102
- GCC_except_table104
- GCC_except_table114
- GCC_except_table165
- GCC_except_table81
- _OBJC_CLASS_$_ASCCredentialProvider
- _OBJC_METACLASS_$_ASCCredentialProvider
- _PROTOCOLS__TtC26AuthenticationServicesCore13ASCABLEClient.4
- _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.47
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.121
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.125
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.177
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.177.cold.1
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.179
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.184
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke.184.cold.1
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke_2.122
- __124-[ASCAgent _requestConditionalRegistrationOnProvider:listenerEndpoint:presentationContext:requestContext:completionHandler:]_block_invoke_2.122.cold.1
- __32-[ASCAgent cancelCurrentRequest]_block_invoke.238
- __47-[ASCAgent listener:shouldAcceptNewConnection:]_block_invoke.305
- __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.455
- __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.458
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.485
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.490
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.490.cold.1
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.492
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.495
- __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.383
- __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.386
- __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.312
- __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.312.cold.1
- __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.315
- __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.315.cold.1
- __69-[ASCAgent _configureAppleIDCredentialWithContext:completionHandler:]_block_invoke.319
- __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.229
- __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.229.cold.1
- __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.230
- __72-[ASCAgent _implicitlySelectAssertionLoginChoiceFromChoices:forContext:]_block_invoke.230.cold.1
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.57
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.57.cold.1
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.58
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.62
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke_2.66
- __72-[ASCAgent performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke_2.66.cold.1
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.112
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.116
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.84
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.89
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.99
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.99.cold.1
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.85
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.94
- __79-[ASCAgent performSilentAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.94.cold.1
- __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.75
- __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.82
- __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.83
- __81-[ASCAgent performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke_2.83.cold.1
- __87-[ASCAgent _canPerformConditionalRegistrationInICloudKeychainForUsername:relyingParty:]_block_invoke.466
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.390
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.390.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.399
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.408.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.412
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.412.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.416
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.416.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.426
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.429
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.429.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.430
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.430.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.439
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.439.cold.1
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.250
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.250.cold.1
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.257
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.260.cold.1
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.268
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.270
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.273.cold.1
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.274
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke.289
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.271
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.271.cold.1
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_2.286
- __96-[ASCAgent _prepareForAuthorizationRequestsForContext:clientConnection:withPresentationHandler:]_block_invoke_3.272
- __DATA_ASCCredentialProvider
- __DATA__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
- __IVARS_ASCCredentialProvider
- __IVARS__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
- __METACLASS_DATA_ASCCredentialProvider
- __METACLASS_DATA__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
- __OBJC_$_INSTANCE_METHODS_ASCCredentialProvider(AuthenticationServicesCore)
- __block_literal_global.101
- __block_literal_global.118
- __block_literal_global.120
- __block_literal_global.124
- __block_literal_global.186
- __block_literal_global.232
- __block_literal_global.237
- __block_literal_global.252
- __block_literal_global.259
- __block_literal_global.276
- __block_literal_global.288
- __block_literal_global.303
- __block_literal_global.314
- __block_literal_global.317
- __block_literal_global.336
- __block_literal_global.347
- __block_literal_global.365
- __block_literal_global.368
- __block_literal_global.385
- __block_literal_global.389
- __block_literal_global.392
- __block_literal_global.401
- __block_literal_global.418
- __block_literal_global.428
- __block_literal_global.432
- __block_literal_global.441
- __block_literal_global.449
- __block_literal_global.452
- __block_literal_global.454
- __block_literal_global.457
- __block_literal_global.465
- __block_literal_global.468
- __block_literal_global.473
- __block_literal_global.475
- __block_literal_global.487
- __block_literal_global.494
- __block_literal_global.497
- __block_literal_global.501
- __block_literal_global.60
- __block_literal_global.64
- __block_literal_global.74
- __block_literal_global.92
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_AuthenticationServicesCore
- __swift_get_extra_inhabitant_index.47Tm
- __swift_store_extra_inhabitant_index.48Tm
- _associated conformance 26AuthenticationServicesCore21ASCCredentialProviderOSHAASQ
- _associated conformance 26AuthenticationServicesCore21ASCCredentialProviderOs12IdentifiableAA2IDsADP_SH
- _get_enum_tag_for_layout_string 26AuthenticationServicesCore21ASCCredentialProviderO
- _memset
- _objc_msgSend$initWithRelyingPartyIdentifier:attestationObject:rawClientDataJSON:credentialID:transports:extensionOutputsCBOR:attachment:
- _objc_msgSend$initWithRelyingPartyIdentifier:authenticatorData:signature:userHandle:rawClientDataJSON:credentialID:extensionOutputsCBOR:attachment:appID:
- _objc_msgSend$isCredentialExchangeEnabled
- _swift_bridgeObjectRelease_n
- _symbolic Say_____GSg 26AuthenticationServicesCore21ASCCredentialProviderO
- _symbolic So21ASCCredentialProviderC
- _symbolic _____ 26AuthenticationServicesCore21ASCCredentialProviderO
- _symbolic _____ So21ASCCredentialProviderC26AuthenticationServicesCoreE3Box33_201E360AC0331836C3310F408B4E094FLLC
- _symbolic _____y_____G s23_ContiguousArrayStorageC 26AuthenticationServicesCore21ASCCredentialProviderO
- _type_layout_string 26AuthenticationServicesCore21ASCCredentialProviderO
- block_copy_helper.17
- block_descriptor.19
- block_destroy_helper.18
- objectdestroy.10Tm
- objectdestroy.8Tm

```
