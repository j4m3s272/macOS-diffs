## DMCEnrollmentLibrary

> `/System/Library/PrivateFrameworks/DMCEnrollmentLibrary.framework/Versions/A/DMCEnrollmentLibrary`

```diff

-52.0.0.0.0
-  __TEXT.__text: 0x291a0
-  __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0x18bc
+55.41.2.0.0
+  __TEXT.__text: 0x29a3c
+  __TEXT.__auth_stubs: 0x330
+  __TEXT.__objc_methlist: 0x18cc
   __TEXT.__const: 0xe8
-  __TEXT.__oslogstring: 0x3695
-  __TEXT.__cstring: 0x20a9
-  __TEXT.__gcc_except_tab: 0x8dc
+  __TEXT.__oslogstring: 0x37bd
+  __TEXT.__cstring: 0x21d3
+  __TEXT.__gcc_except_tab: 0x95c
   __TEXT.__dlopen_cstrs: 0x4c
-  __TEXT.__unwind_info: 0x828
-  __TEXT.__objc_classname: 0x1d6
-  __TEXT.__objc_methname: 0x7c34
-  __TEXT.__objc_methtype: 0x8c2
-  __TEXT.__objc_stubs: 0x5900
-  __DATA_CONST.__got: 0x428
+  __TEXT.__unwind_info: 0x840
+  __TEXT.__objc_classname: 0x1d5
+  __TEXT.__objc_methname: 0x7d71
+  __TEXT.__objc_methtype: 0x8ff
+  __TEXT.__objc_stubs: 0x59a0
+  __DATA_CONST.__got: 0x430
   __DATA_CONST.__const: 0x378
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x18d0
+  __DATA_CONST.__objc_selrefs: 0x18f8
   __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_arraydata: 0x460
-  __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0xf90
+  __DATA_CONST.__objc_arraydata: 0x470
+  __AUTH_CONST.__auth_got: 0x1a8
+  __AUTH_CONST.__const: 0xff0
   __AUTH_CONST.__cfstring: 0x1680
   __AUTH_CONST.__objc_const: 0x1a40
-  __AUTH_CONST.__objc_intobj: 0x990
+  __AUTH_CONST.__objc_intobj: 0x9c0
   __AUTH_CONST.__objc_arrayobj: 0x438
   __DATA.__objc_ivar: 0x140
   __DATA.__data: 0x1e0

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6468554A-2750-354C-9889-F5B48B70D0B5
-  Functions: 740
-  Symbols:   2015
+  UUID: 9E9616D7-8D51-3DDD-8215-1BC07F82281D
+  Functions: 749
+  Symbols:   2031
   CStrings:  0
 
Symbols:
+ -[DMCEnrollmentFlowController _askForMDMUsernameAndCredentialWithError:]
+ -[DMCEnrollmentFlowController _createEnterprisePersonaWithDevicePasscode:devicePasscodeContext:]
+ -[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:]
+ -[DMCEnrollmentFlowController _installESSOConfigurationWithProfileData:declarations:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:]
+ -[DMCEnrollmentFlowController _installESSODeclarations:chosenBundleID:personaID:enrollmentType:]
+ -[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]
+ -[DMCEnrollmentFlowController _skipMDMEnrollment]
+ -[DMCEnrollmentFlowController credentialsError]
+ -[DMCEnrollmentFlowController devicePasscodeExtractable]
+ -[DMCEnrollmentFlowController setCredentialsError:]
+ -[DMCEnrollmentFlowController setDevicePasscodeContext:]
+ -[DMCEnrollmentFlowController setDevicePasscodeExtractable:]
+ GCC_except_table122
+ GCC_except_table125
+ GCC_except_table130
+ GCC_except_table139
+ GCC_except_table144
+ GCC_except_table153
+ GCC_except_table164
+ GCC_except_table167
+ GCC_except_table17
+ GCC_except_table170
+ GCC_except_table207
+ GCC_except_table213
+ GCC_except_table217
+ GCC_except_table221
+ GCC_except_table229
+ GCC_except_table232
+ GCC_except_table235
+ GCC_except_table80
+ GCC_except_table83
+ GCC_except_table86
+ GCC_except_table90
+ GCC_except_table93
+ GCC_except_table97
+ OBJC_IVAR_$_DMCEnrollmentFlowController._credentialsError
+ OBJC_IVAR_$_DMCEnrollmentFlowController._devicePasscodeExtractable
+ __115-[DMCEnrollmentFlowController _exchangeMAIDForBearerTokenWithRMAccountIdentifier:authParams:anchorCertificateRefs:]_block_invoke.118
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.137
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.145
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.152
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.160
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.138
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.146
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.153
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.161
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_3.147
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.189
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.191
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.192
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.193
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.196
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.197
+ __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.24
+ __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.239
+ __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.244
+ __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke_2.245
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.78
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.83
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.90
+ __85-[DMCEnrollmentFlowController _fetchCloudConfigWithEnrollmentType:isReturnToService:]_block_invoke.215
+ __96-[DMCEnrollmentFlowController _processPotentialMigrationIfNeededWithEnrollmentType:cloudConfig:]_block_invoke.259
+ ___138-[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:]_block_invoke
+ ___138-[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:]_block_invoke_2
+ ___259-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke
+ ___259-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke_2
+ ___72-[DMCEnrollmentFlowController _askForMDMUsernameAndCredentialWithError:]_block_invoke
+ ___72-[DMCEnrollmentFlowController _askForMDMUsernameAndCredentialWithError:]_block_invoke_2
+ ___96-[DMCEnrollmentFlowController _installESSODeclarations:chosenBundleID:personaID:enrollmentType:]_block_invoke
+ ___96-[DMCEnrollmentFlowController _installESSODeclarations:chosenBundleID:personaID:enrollmentType:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e22_v24?0"NSData"8B16B20l
+ ___block_descriptor_48_e8_32s40r_e5_v8?0l
+ ___block_descriptor_48_e8_32s40w_e35_v32?0"NSData"8B16"NSString"20B28l
+ ___block_descriptor_58_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_64_e8_32s40bs48r56w_e8_v12?0B8l
+ ___block_descriptor_65_e8_32s40s48bs56r_e5_v8?0l
+ ___copy_helper_block_e8_32s40b48r56w
+ ___copy_helper_block_e8_32s40r
+ ___copy_helper_block_e8_32s40s48b56r
+ ___destroy_helper_block_e8_32s40r
+ ___destroy_helper_block_e8_32s40s48r56w
+ __block_literal_global.144
+ __block_literal_global.173
+ __block_literal_global.76
+ _kDMCErrorLoginPromptKey
+ _objc_msgSend$_askForMDMUsernameAndCredentialWithError:
+ _objc_msgSend$_createEnterprisePersonaWithDevicePasscode:devicePasscodeContext:
+ _objc_msgSend$_installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:
+ _objc_msgSend$_installESSOConfigurationWithProfileData:declarations:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:
+ _objc_msgSend$_installESSODeclarations:chosenBundleID:personaID:enrollmentType:
+ _objc_msgSend$_installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:
+ _objc_msgSend$_skipMDMEnrollment
+ _objc_msgSend$awaitStoredProfileInstallationWithCompletionHandler:
+ _objc_msgSend$credentialsError
+ _objc_msgSend$devicePasscodeExtractable
+ _objc_msgSend$installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:managedProfileIdentifiers:installationSource:completionHandler:
+ _objc_msgSend$requestDevicePasscodeContextNeedsExtractable:completionHandler:
+ _objc_msgSend$requestMDMUsernameAndPasswordWithErrorMessage:completionHandler:
+ _objc_msgSend$setCredentialsError:
+ _objc_msgSend$setDevicePasscodeContext:
+ _objc_msgSend$setDevicePasscodeExtractable:
- -[DMCEnrollmentFlowController _askForMDMUsernameAndCredential]
- -[DMCEnrollmentFlowController _createEnterprisePersonaWithDevicePasscode:devicePasscodeData:devicePasscodeDataType:]
- -[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:personaID:]
- -[DMCEnrollmentFlowController _installESSOConfigurationWithProfileData:declarations:devicePasscode:devicePasscodeContext:personaID:]
- -[DMCEnrollmentFlowController _installESSODeclarations:devicePasscode:chosenBundleID:personaID:enrollmentType:]
- -[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]
- -[DMCEnrollmentFlowController devicePasscodeDataType]
- -[DMCEnrollmentFlowController devicePasscodeData]
- -[DMCEnrollmentFlowController setDevicePasscodeData:]
- -[DMCEnrollmentFlowController setDevicePasscodeDataType:]
- -[DMCEnrollmentFlowController(Utilities) devicePasscodeContext]
- GCC_except_table112
- GCC_except_table115
- GCC_except_table123
- GCC_except_table132
- GCC_except_table137
- GCC_except_table146
- GCC_except_table157
- GCC_except_table160
- GCC_except_table163
- GCC_except_table200
- GCC_except_table203
- GCC_except_table206
- GCC_except_table214
- GCC_except_table215
- GCC_except_table225
- GCC_except_table228
- GCC_except_table79
- GCC_except_table82
- GCC_except_table85
- GCC_except_table89
- GCC_except_table92
- GCC_except_table96
- OBJC_IVAR_$_DMCEnrollmentFlowController._devicePasscodeData
- OBJC_IVAR_$_DMCEnrollmentFlowController._devicePasscodeDataType
- __115-[DMCEnrollmentFlowController _exchangeMAIDForBearerTokenWithRMAccountIdentifier:authParams:anchorCertificateRefs:]_block_invoke.112
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.131
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.134
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.150
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.132
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.135
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.151
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_3.136
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.178
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.180
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.181
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.182
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.185
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.186
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.226
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.231
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke_2.232
- __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.79
- __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.84
- __85-[DMCEnrollmentFlowController _fetchCloudConfigWithEnrollmentType:isReturnToService:]_block_invoke.204
- __96-[DMCEnrollmentFlowController _processPotentialMigrationIfNeededWithEnrollmentType:cloudConfig:]_block_invoke.246
- ___111-[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:personaID:]_block_invoke
- ___111-[DMCEnrollmentFlowController _installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:personaID:]_block_invoke_2
- ___111-[DMCEnrollmentFlowController _installESSODeclarations:devicePasscode:chosenBundleID:personaID:enrollmentType:]_block_invoke
- ___111-[DMCEnrollmentFlowController _installESSODeclarations:devicePasscode:chosenBundleID:personaID:enrollmentType:]_block_invoke_2
- ___232-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke
- ___232-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke_2
- ___62-[DMCEnrollmentFlowController _askForMDMUsernameAndCredential]_block_invoke
- ___62-[DMCEnrollmentFlowController _askForMDMUsernameAndCredential]_block_invoke_2
- ___block_descriptor_48_e8_32s40w_e35_v36?0"NSData"8Q16"NSString"24B32l
- ___block_descriptor_56_e8_32s40bs48w_e8_v12?0B8l
- ___block_descriptor_57_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_65_e8_32s40s48w_e5_v8?0l
- ___copy_helper_block_e8_32s40b48w
- __block_literal_global.142
- __block_literal_global.171
- __block_literal_global.74
- _objc_getProperty
- _objc_msgSend$_askForMDMUsernameAndCredential
- _objc_msgSend$_createEnterprisePersonaWithDevicePasscode:devicePasscodeData:devicePasscodeDataType:
- _objc_msgSend$_installESSOConfigurationProfile:devicePasscode:devicePasscodeContext:personaID:
- _objc_msgSend$_installESSOConfigurationWithProfileData:declarations:devicePasscode:devicePasscodeContext:personaID:
- _objc_msgSend$_installESSODeclarations:devicePasscode:chosenBundleID:personaID:enrollmentType:
- _objc_msgSend$_installEnrollmentProfile:devicePasscode:devicePasscodeContext:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:
- _objc_msgSend$devicePasscodeData
- _objc_msgSend$devicePasscodeDataType
- _objc_msgSend$installEnrollmentProfile:devicePasscode:devicePasscodeContext:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:managedProfileIdentifiers:installationSource:completionHandler:
- _objc_msgSend$setDevicePasscodeData:
- _objc_msgSend$setDevicePasscodeDataType:

```
