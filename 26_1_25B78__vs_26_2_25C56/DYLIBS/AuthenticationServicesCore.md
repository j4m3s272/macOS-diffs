## AuthenticationServicesCore

> `/System/Library/PrivateFrameworks/AuthenticationServicesCore.framework/Versions/A/AuthenticationServicesCore`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0xb22e8
-  __TEXT.__auth_stubs: 0x2150
-  __TEXT.__objc_methlist: 0x36d8
-  __TEXT.__const: 0xb768
-  __TEXT.__cstring: 0x5212
-  __TEXT.__oslogstring: 0x31fd
-  __TEXT.__gcc_except_tab: 0x308
+623.1.14.11.9
+  __TEXT.__text: 0xb993c
+  __TEXT.__auth_stubs: 0x21c0
+  __TEXT.__objc_methlist: 0x38f0
+  __TEXT.__const: 0xbc98
+  __TEXT.__cstring: 0x5662
+  __TEXT.__oslogstring: 0x328d
+  __TEXT.__gcc_except_tab: 0x320
   __TEXT.__ustring: 0x48e
   __TEXT.__dlopen_cstrs: 0x5a
-  __TEXT.__swift5_typeref: 0x1f9b
-  __TEXT.__constg_swiftt: 0x20f4
-  __TEXT.__swift5_reflstr: 0x1411
-  __TEXT.__swift5_fieldmd: 0x1f8c
-  __TEXT.__swift5_builtin: 0x8c
-  __TEXT.__swift5_assocty: 0x3a8
-  __TEXT.__swift5_proto: 0x8c4
-  __TEXT.__swift5_types: 0x274
-  __TEXT.__swift5_capture: 0x3e4
-  __TEXT.__swift_as_entry: 0x70
-  __TEXT.__swift_as_ret: 0x60
-  __TEXT.__swift5_protos: 0x18
+  __TEXT.__swift5_typeref: 0x216f
+  __TEXT.__constg_swiftt: 0x22d0
+  __TEXT.__swift5_reflstr: 0x1511
+  __TEXT.__swift5_fieldmd: 0x20f8
+  __TEXT.__swift5_builtin: 0xa0
+  __TEXT.__swift5_assocty: 0x3f0
+  __TEXT.__swift5_proto: 0x904
+  __TEXT.__swift5_types: 0x28c
+  __TEXT.__swift5_capture: 0x4a8
+  __TEXT.__swift_as_entry: 0x80
+  __TEXT.__swift_as_ret: 0x68
+  __TEXT.__swift5_protos: 0x20
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x30c8
-  __TEXT.__eh_frame: 0x3ea0
-  __TEXT.__objc_classname: 0x7da
-  __TEXT.__objc_methname: 0xa81c
-  __TEXT.__objc_methtype: 0x259b
-  __TEXT.__objc_stubs: 0x4540
-  __DATA_CONST.__got: 0x820
-  __DATA_CONST.__const: 0x4b8
-  __DATA_CONST.__objc_classlist: 0x1e0
+  __TEXT.__unwind_info: 0x3320
+  __TEXT.__eh_frame: 0x4140
+  __TEXT.__objc_classname: 0x7dd
+  __TEXT.__objc_methname: 0xb003
+  __TEXT.__objc_methtype: 0x27e6
+  __TEXT.__objc_stubs: 0x4740
+  __DATA_CONST.__got: 0x838
+  __DATA_CONST.__const: 0x4e8
+  __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x168
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1c48
+  __DATA_CONST.__objc_selrefs: 0x1d30
   __DATA_CONST.__objc_protorefs: 0xb8
   __DATA_CONST.__objc_superrefs: 0xf8
-  __AUTH_CONST.__auth_got: 0x10b8
-  __AUTH_CONST.__auth_ptr: 0x730
-  __AUTH_CONST.__const: 0x6418
-  __AUTH_CONST.__cfstring: 0x1de0
-  __AUTH_CONST.__objc_const: 0x73c8
+  __AUTH_CONST.__auth_got: 0x10f0
+  __AUTH_CONST.__auth_ptr: 0x7c0
+  __AUTH_CONST.__const: 0x6698
+  __AUTH_CONST.__cfstring: 0x1e60
+  __AUTH_CONST.__objc_const: 0x77b0
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH.__objc_data: 0xaf8
-  __AUTH.__data: 0x2c0
-  __DATA.__objc_ivar: 0x3d4
-  __DATA.__data: 0x2610
-  __DATA.__bss: 0x103a0
+  __AUTH.__objc_data: 0xc48
+  __AUTH.__data: 0x450
+  __DATA.__objc_ivar: 0x3e0
+  __DATA.__data: 0x2710
+  __DATA.__bss: 0x10a20
   __DATA.__common: 0x1a8
-  __DATA_DIRTY.__objc_data: 0x1a00
+  __DATA_DIRTY.__objc_data: 0x1a48
   __DATA_DIRTY.__data: 0x1028
-  __DATA_DIRTY.__bss: 0x1320
+  __DATA_DIRTY.__bss: 0x1300
   __DATA_DIRTY.__common: 0x98
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: E40CEF1E-8735-3A08-9A4B-C4CF8AAE94F7
-  Functions: 4549
-  Symbols:   4082
+  UUID: 9F8E3B67-D205-3909-AF9F-86FBD8D031D4
+  Functions: 4740
+  Symbols:   4166
   CStrings:  0
 
Symbols:
+ -[ASAgentAutoFillListener credentialProviderInformationForAutoFillOfUsername:password:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:]
+ -[ASAgentAutoFillListener credentialProviderInformationForGenerationOfStrongPassword:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:]
+ -[ASAgentAutoFillListener didFillCredentialForUsername:password:serviceIdentifierType:serviceIdentifier:providerApplicationBundleIdentifier:providerExtensionBundleIdentifier:hostApplicationBundleIdentifier:listenerEndpoint:]
+ -[ASAgentAutoFillListener didGenerateStrongPassword:passwordKind:serviceIdentifierType:serviceIdentifier:providerApplicationBundleIdentifier:providerExtensionBundleIdentifier:hostApplicationBundleIdentifier:]
+ -[ASAgentAutoFillListener getPasskeysForRunningAssertionWithApplicationIdentifier:webPageURL:withCompletionHandler:]
+ -[ASAuthorizationRemoteViewController continueExportWithNegotiatedFormatVersion:]
+ -[ASAuthorizationRemoteViewController continueExportWithNegotiatedFormatVersion:].cold.1
+ -[ASAuthorizationRemoteViewController setVersionCallbackHandler:]
+ -[ASAuthorizationRemoteViewController versionCallbackHandler]
+ -[ASCAgent getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]
+ -[ASCAgent isAutoFillOperation]
+ -[ASCAgent urlMatchesRequestOrigin:]
+ -[ASCAgent urlMatchesRequestOrigin:].cold.1
+ -[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:]
+ -[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:].cold.1
+ -[ASCAgentProxy _synchronousRemoteObjectProxyWithErrorHandler:]
+ -[ASCAgentProxy getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]
+ -[ASCPasswordCredential externalProviderExtensionBundleIdentifier]
+ -[ASCPasswordCredential initWithUser:password:serviceIdentifierType:serviceIdentifier:site:creationDate:externalProviderBundleIdentifier:externalProviderExtensionBundleIdentifier:]
+ -[ASCPasswordCredential serviceIdentifierType]
+ -[ASCPasswordCredential serviceIdentifier]
+ -[ASFeatureManager passwordManagerResourcesProjectImportCommitURL]
+ -[ASFeatureManager passwordManagerResourcesProjectImportCommit]
+ -[ASFeatureManager passwordManagerResourcesProjectURL]
+ -[ASPublicKeyCredentialOperationTestDelegate isAutoFillOperation]
+ -[ASPublicKeyCredentialOperationTestDelegate urlMatchesRequestOrigin:]
+ GCC_except_table102
+ GCC_except_table61
+ OBJC_IVAR_$_ASAuthorizationRemoteViewController._versionCallbackHandler
+ OBJC_IVAR_$_ASCPasswordCredential._externalProviderExtensionBundleIdentifier
+ OBJC_IVAR_$_ASCPasswordCredential._serviceIdentifier
+ OBJC_IVAR_$_ASCPasswordCredential._serviceIdentifierType
+ _OBJC_CLASS_$_ASCCredentialProvider
+ _OBJC_CLASS_$__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ _OBJC_METACLASS_$_ASCCredentialProvider
+ _OBJC_METACLASS_$__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ _PROTOCOLS__TtC26AuthenticationServicesCore38ASCPasskeyAccountRegistrationUserState.27
+ _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.47
+ _WBSOSLogAuthenticationServicesAgent
+ _WBSOSLogAuthorization
+ __37-[ASCAgentProxy cancelCurrentRequest]_block_invoke.40
+ __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.455
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.485
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.490
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.490.cold.1
+ __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.492
+ __62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.30
+ __62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.33
+ __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.383
+ __72-[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:]_block_invoke.5
+ __72-[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:]_block_invoke.5.cold.1
+ __72-[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:]_block_invoke.cold.1
+ __74-[ASCAgentProxy openCABLEURL:fromSourceApplication:withCompletionHandler:]_block_invoke.21
+ __77-[ASCAgentProxy performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.9
+ __78-[ASCAgent getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke.cold.1
+ __78-[ASCAgentProxy browserPasskeysForRelyingParty:testOptions:completionHandler:]_block_invoke.27
+ __83-[ASCAgentProxy getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke.37
+ __83-[ASCAgentProxy getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke_2.cold.1
+ __86-[ASCAgentProxy performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.22
+ __86-[ASCAgentProxy performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.26
+ __87-[ASCAgent _canPerformConditionalRegistrationInICloudKeychainForUsername:relyingParty:]_block_invoke.466
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.390
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.390.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.396
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.408
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.408.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.412
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.412.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.416
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.416.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.422
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.422.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.426
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.429.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.430
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.430.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.436
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.439.cold.1
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.445
+ __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.445.cold.1
+ __DATA_ASCCredentialProvider
+ __DATA__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ __DATA__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
+ __INSTANCE_METHODS__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ __IVARS_ASCCredentialProvider
+ __IVARS__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ __IVARS__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
+ __METACLASS_DATA_ASCCredentialProvider
+ __METACLASS_DATA__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ __METACLASS_DATA__TtCE26AuthenticationServicesCoreCSo21ASCCredentialProviderP33_201E360AC0331836C3310F408B4E094F3Box
+ __OBJC_$_INSTANCE_METHODS_ASCCredentialProvider(AuthenticationServicesCore)
+ __PROPERTIES__TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent
+ ___176-[ASAgentAutoFillListener credentialProviderInformationForGenerationOfStrongPassword:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:]_block_invoke
+ ___177-[ASAgentAutoFillListener credentialProviderInformationForAutoFillOfUsername:password:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:]_block_invoke
+ ___72-[ASCAgentProxy _remoteObjectProxyForSynchronousCalls:withErrorHandler:]_block_invoke
+ ___78-[ASCAgent getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke
+ ___83-[ASCAgentProxy getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke
+ ___83-[ASCAgentProxy getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e66_v16?0"_TtC26AuthenticationServicesCore22ASCPasswordSignInEvent"8l
+ ___block_descriptor_40_e8_32bs_e70_v16?0"_TtC26AuthenticationServicesCore26ASCPasswordGenerationEvent"8l
+ ___block_descriptor_40_e8_32r_e8_v12?0B8l
+ ___swift_mutable_project_boxed_opaque_existential_1
+ __block_literal_global.29
+ __block_literal_global.347
+ __block_literal_global.365
+ __block_literal_global.385
+ __block_literal_global.389
+ __block_literal_global.39
+ __block_literal_global.398
+ __block_literal_global.418
+ __block_literal_global.428
+ __block_literal_global.432
+ __block_literal_global.438
+ __block_literal_global.449
+ __block_literal_global.454
+ __block_literal_global.465
+ __block_literal_global.473
+ __block_literal_global.475
+ __block_literal_global.479
+ __block_literal_global.487
+ __block_literal_global.494
+ __block_literal_global.501
+ _associated conformance 26AuthenticationServicesCore19ASCPrivacySensitiveVyxGSHAASHRzlSQ
+ _associated conformance 26AuthenticationServicesCore21ASCCredentialProviderOSHAASQ
+ _associated conformance 26AuthenticationServicesCore21ASCCredentialProviderOs12IdentifiableAA2IDsADP_SH
+ _get_enum_tag_for_layout_string 26AuthenticationServicesCore21ASCCredentialProviderO
+ _objc_msgSend$_remoteObjectProxyForSynchronousCalls:withErrorHandler:
+ _objc_msgSend$absoluteString
+ _objc_msgSend$autoFillPasskeysForOperationUUID:webPageURL:
+ _objc_msgSend$didFillCredentialForUsername:password:serviceIdentifierType:serviceIdentifier:providerApplicationBundleIdentifier:providerExtensionBundleIdentifier:hostApplicationBundleIdentifier:listenerEndpoint:
+ _objc_msgSend$didGenerateStrongPassword:passwordKind:serviceIdentifierType:serviceIdentifier:providerApplicationBundleIdentifier:providerExtensionBundleIdentifier:hostApplicationBundleIdentifier:
+ _objc_msgSend$didUseCredentialForUsername:password:serviceIdentifierType:serviceIdentifier:providerApplicationBundleIdentifier:providerExtensionBundleIdentifier:hostApplicationBundleIdentifier:listenerEndpoint:
+ _objc_msgSend$didUsePasswordForUserName:appID:
+ _objc_msgSend$externalProviderExtensionBundleIdentifier
+ _objc_msgSend$generationEventForStrongPassword:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:
+ _objc_msgSend$getIsDeviceConfiguredForPasskeysWithTestOptions:completionHandler:
+ _objc_msgSend$importCommit
+ _objc_msgSend$initWithString:
+ _objc_msgSend$initWithUser:password:serviceIdentifierType:serviceIdentifier:site:creationDate:externalProviderBundleIdentifier:externalProviderExtensionBundleIdentifier:
+ _objc_msgSend$passwordKind
+ _objc_msgSend$passwordManagerResourcesProjectImportCommit
+ _objc_msgSend$passwordManagerResourcesProjectURL
+ _objc_msgSend$providerApplicationBundleIdentifier
+ _objc_msgSend$providerExtensionBundleIdentifier
+ _objc_msgSend$safari_isAppleAccountPasskeyRPID
+ _objc_msgSend$serviceIdentifierType
+ _objc_msgSend$setVersionCallbackHandler:
+ _objc_msgSend$signInEventForAutoFillOfUsername:password:serviceIdentifierType:serviceIdentifier:hostApplicationBundleIdentifier:completionHandler:
+ _objc_msgSend$synchronousRemoteObjectProxyWithErrorHandler:
+ _swift_getDynamicType
+ _swift_makeBoxUnique
+ _symbolic $s26AuthenticationServicesCore13ExpiringEvent33_AB7DB26FF9E60E2BE86A540BB3FCF93ALLP
+ _symbolic $s26AuthenticationServicesCore43ASCPrivacySensitiveDebugDescriptionProviderP
+ _symbolic $ss12IdentifiableP
+ _symbolic $ss21_ObjectiveCBridgeableP
+ _symbolic SDySSSay_____GG 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC010GenerationG0V
+ _symbolic Say_____GSg 26AuthenticationServicesCore21ASCCredentialProviderO
+ _symbolic So11NSExtensionC8provider_SS21containingAppBundleIDSS11displayNamet
+ _symbolic So21ASCCredentialProviderC
+ _symbolic _____ 26AuthenticationServicesCore19ASCPrivacySensitiveV
+ _symbolic _____ 26AuthenticationServicesCore21ASCCredentialProviderO
+ _symbolic _____ 26AuthenticationServicesCore26ASCPasswordGenerationEventC
+ _symbolic _____ 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC010GenerationG0V
+ _symbolic _____ So21ASCCredentialProviderC26AuthenticationServicesCoreE3Box33_201E360AC0331836C3310F408B4E094FLLC
+ _symbolic _____ So34WBSCredentialServiceIdentifierTypeV
+ _symbolic _____Sg 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC010GenerationG0V
+ _symbolic _____Sg 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC0efG0V
+ _symbolic _____SgIeyBy_ 26AuthenticationServicesCore26ASCPasswordGenerationEventC
+ _symbolic ______p 26AuthenticationServicesCore43ASCPrivacySensitiveDebugDescriptionProviderP
+ _symbolic ______pSg 26AuthenticationServicesCore43ASCPrivacySensitiveDebugDescriptionProviderP
+ _symbolic _____ySSG 26AuthenticationServicesCore19ASCPrivacySensitiveV
+ _symbolic _____ySSSay_____GG s18_DictionaryStorageC 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC010GenerationI0V
+ _symbolic _____ySSSgG 26AuthenticationServicesCore19ASCPrivacySensitiveV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 26AuthenticationServicesCore21ASCCredentialProviderO
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 26AuthenticationServicesCore30ASPasswordSignInEventCollectorC010GenerationJ0V
+ _type_layout_string 26AuthenticationServicesCore21ASCCredentialProviderO
+ block_copy_helper.3
+ block_descriptor.5
+ block_destroy_helper.4
+ keypath_get.14Tm
+ keypath_get.6Tm
+ objectdestroy.4Tm
+ objectdestroy.53Tm
- -[ASAgentAutoFillListener didFillCredentialForUsername:forURL:fromProviderWithBundleIdentifier:inBrowserWithBundleIdentifier:listenerEndpoint:].cold.1
- -[ASAgentAutoFillListener getPasskeysForRunningAssertionWithApplicationIdentifier:withCompletionHandler:]
- -[ASAuthorizationRemoteViewController importerSelectionHandler]
- -[ASAuthorizationRemoteViewController setImporterSelectionHandler:]
- -[ASAuthorizationRemoteViewController userSelectedImportingDestinationWithBundleIdentfier:]
- -[ASAuthorizationRemoteViewController userSelectedImportingDestinationWithBundleIdentfier:].cold.1
- -[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]
- -[ASCAgentProxy _remoteObjectProxyWithErrorHandler:].cold.1
- -[ASCPasswordCredential initWithUser:password:site:creationDate:externalProviderBundleIdentifier:]
- GCC_except_table92
- OBJC_IVAR_$_ASAuthorizationRemoteViewController._importerSelectionHandler
- WBS_LOG_CHANNEL_PREFIXAuthenticationServicesAgent.cold.1
- WBS_LOG_CHANNEL_PREFIXAuthenticationServicesAgent.log
- WBS_LOG_CHANNEL_PREFIXAuthenticationServicesAgent.onceToken
- WBS_LOG_CHANNEL_PREFIXAuthorization.cold.1
- WBS_LOG_CHANNEL_PREFIXAuthorization.log
- WBS_LOG_CHANNEL_PREFIXAuthorization.onceToken
- _PROTOCOLS__TtC26AuthenticationServicesCore38ASCPasskeyAccountRegistrationUserState.26
- _PROTOCOLS__TtC26AuthenticationServicesCore49ASCPublicKeyCredentialRegistrationExtensionInputs.48
- _WBS_LOG_CHANNEL_PREFIXAuthenticationServicesAgent
- _WBS_LOG_CHANNEL_PREFIXAuthorization
- __37-[ASCAgentProxy cancelCurrentRequest]_block_invoke.34
- __52-[ASCAgent _credentialRequestedForCABLELoginChoice:]_block_invoke.461
- __52-[ASCAgentProxy _remoteObjectProxyWithErrorHandler:]_block_invoke.cold.1
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.488
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.493
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.493.cold.1
- __56-[ASCAgent _authorizationCompletedWithCredential:error:]_block_invoke.498
- __57-[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.cold.1
- __62-[ASCAgentProxy isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke.29
- __64-[ASCAgent _approvalStateForApplicationIdentifier:relyingParty:]_block_invoke.389
- __74-[ASCAgentProxy openCABLEURL:fromSourceApplication:withCompletionHandler:]_block_invoke.20
- __77-[ASCAgentProxy performAuthorizationRequestsForContext:withClearanceHandler:]_block_invoke.8
- __78-[ASCAgentProxy browserPasskeysForRelyingParty:testOptions:completionHandler:]_block_invoke.26
- __86-[ASCAgentProxy performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.21
- __86-[ASCAgentProxy performAutoFillAuthorizationRequestsForContext:withCompletionHandler:]_block_invoke.25
- __87-[ASCAgent _canPerformConditionalRegistrationInICloudKeychainForUsername:relyingParty:]_block_invoke.469
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.393
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.393.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.405
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.411
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.411.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.415
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.415.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.419
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.419.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.425
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.425.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.432
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.432.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.433
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.433.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.442
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.442.cold.1
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.448
- __87-[ASCAgent _isClientWithApplicationIdentifier:properlyEntitledForRequestContext:error:]_block_invoke.448.cold.1
- ___52-[ASCAgentProxy _remoteObjectProxyWithErrorHandler:]_block_invoke
- ___57-[ASCAgent isDeviceConfiguredForPasskeysWithTestOptions:]_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXAuthenticationServicesAgent_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXAuthorization_block_invoke
- __block_literal_global.28
- __block_literal_global.33
- __block_literal_global.350
- __block_literal_global.371
- __block_literal_global.388
- __block_literal_global.395
- __block_literal_global.4
- __block_literal_global.407
- __block_literal_global.421
- __block_literal_global.431
- __block_literal_global.435
- __block_literal_global.444
- __block_literal_global.455
- __block_literal_global.463
- __block_literal_global.471
- __block_literal_global.476
- __block_literal_global.478
- __block_literal_global.482
- __block_literal_global.490
- __block_literal_global.500
- __block_literal_global.504
- _objc_msgSend$autoFillPasskeysForOperationUUID:
- _objc_msgSend$didUseCredentialForUsername:forHost:fromProviderWithBundleIdentifier:inAppWithBundleIdentifier:listenerEndpoint:
- _objc_msgSend$didUseCredentialForUsername:forURL:fromProviderWithBundleIdentifier:inBrowserWithBundleIdentifier:listenerEndpoint:
- _objc_msgSend$initWithUser:password:site:creationDate:externalProviderBundleIdentifier:
- _objc_msgSend$isDeviceConfiguredForPasskeysWithTestOptions:
- _objc_msgSend$providerBundleIdentifier
- _objc_msgSend$setImporterSelectionHandler:
- _os_log_create
- _symbolic SaySSSgGSg
- _symbolic So11NSExtensionCSg
- _symbolic _____ySSSgG s23_ContiguousArrayStorageC
- block_copy_helper.4
- block_descriptor.6
- block_destroy_helper.5
- keypath_get.13Tm
- keypath_get.7Tm

```
