## DMCEnrollmentLibrary

> `/System/Library/PrivateFrameworks/DMCEnrollmentLibrary.framework/Versions/A/DMCEnrollmentLibrary`

```diff

-55.80.4.0.0
-  __TEXT.__text: 0x29d78
-  __TEXT.__auth_stubs: 0x340
-  __TEXT.__objc_methlist: 0x18dc
-  __TEXT.__const: 0xe8
-  __TEXT.__oslogstring: 0x37ea
-  __TEXT.__cstring: 0x21d3
+59.101.2.0.0
+  __TEXT.__text: 0x2bfdc
+  __TEXT.__auth_stubs: 0x320
+  __TEXT.__objc_methlist: 0x19f4
+  __TEXT.__const: 0xf0
+  __TEXT.__oslogstring: 0x3b5b
+  __TEXT.__cstring: 0x22fb
   __TEXT.__gcc_except_tab: 0x95c
   __TEXT.__dlopen_cstrs: 0x4c
-  __TEXT.__unwind_info: 0x848
-  __TEXT.__objc_classname: 0x1d5
-  __TEXT.__objc_methname: 0x7d94
-  __TEXT.__objc_methtype: 0x8ff
-  __TEXT.__objc_stubs: 0x59c0
-  __DATA_CONST.__got: 0x430
-  __DATA_CONST.__const: 0x378
+  __TEXT.__unwind_info: 0xa00
+  __TEXT.__objc_classname: 0x1d6
+  __TEXT.__objc_methname: 0x81c7
+  __TEXT.__objc_methtype: 0x931
+  __TEXT.__objc_stubs: 0x5d20
+  __DATA_CONST.__got: 0x450
+  __DATA_CONST.__const: 0x388
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1900
+  __DATA_CONST.__objc_selrefs: 0x19e8
   __DATA_CONST.__objc_superrefs: 0x28
-  __DATA_CONST.__objc_arraydata: 0x470
-  __AUTH_CONST.__auth_got: 0x1b0
-  __AUTH_CONST.__const: 0x1020
-  __AUTH_CONST.__cfstring: 0x1680
-  __AUTH_CONST.__objc_const: 0x1a40
-  __AUTH_CONST.__objc_intobj: 0x9c0
-  __AUTH_CONST.__objc_arrayobj: 0x450
-  __DATA.__objc_ivar: 0x140
+  __DATA_CONST.__objc_arraydata: 0x4f8
+  __AUTH_CONST.__auth_got: 0x1a0
+  __AUTH_CONST.__const: 0xfb0
+  __AUTH_CONST.__cfstring: 0x1700
+  __AUTH_CONST.__objc_const: 0x1b90
+  __AUTH_CONST.__objc_intobj: 0xab0
+  __AUTH_CONST.__objc_arrayobj: 0x498
+  __DATA.__objc_ivar: 0x15c
   __DATA.__data: 0x1e0
-  __DATA.__bss: 0x1d0
+  __DATA.__bss: 0x1e0
   __DATA_DIRTY.__objc_data: 0x2d0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 0621EB2A-F2F5-3A13-9697-D0896F4B8F20
-  Functions: 753
-  Symbols:   2038
+  UUID: 334CF229-4613-322F-8E62-39703CF820F0
+  Functions: 783
+  Symbols:   2103
   CStrings:  0
 
Symbols:
+ +[DMCReturnToServiceHelper preseveReturnToServiceDataWithMDMProfileData:wifiProfileData:additionalDetails:shouldRetryEnrollment:error:]
+ -[DMCEnrollmentFlowController _ensureNetworkConnection]
+ -[DMCEnrollmentFlowController _installWiFiProfile:]
+ -[DMCEnrollmentFlowController _prepareForReturnToService]
+ -[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateError:]
+ -[DMCEnrollmentFlowController _restartFlow]
+ -[DMCEnrollmentFlowController _workerQueue_cleanupCachedValuesWillRestart:]
+ -[DMCEnrollmentFlowController dynamicRestartInterval]
+ -[DMCEnrollmentFlowController enrollmentFlowMonitorStarted]
+ -[DMCEnrollmentFlowController enrollmentFlowUUID]
+ -[DMCEnrollmentFlowController minimumRestartInterval]
+ -[DMCEnrollmentFlowController restartEnrollmentFlowImmediately]
+ -[DMCEnrollmentFlowController restartInterval]
+ -[DMCEnrollmentFlowController restartScheduled]
+ -[DMCEnrollmentFlowController setDynamicRestartInterval:]
+ -[DMCEnrollmentFlowController setEnrollmentFlowMonitorStarted:]
+ -[DMCEnrollmentFlowController setEnrollmentFlowUUID:]
+ -[DMCEnrollmentFlowController setMinimumRestartInterval:]
+ -[DMCEnrollmentFlowController setRestartInterval:]
+ -[DMCEnrollmentFlowController setRestartScheduled:]
+ -[DMCEnrollmentFlowController setSoftwareUpdateError:]
+ -[DMCEnrollmentFlowController softwareUpdateError]
+ -[DMCEnrollmentFlowController(Sequence) _oneTimeSteps]
+ -[DMCEnrollmentFlowController(Sequence) _oneTimeSteps].cold.1
+ -[DMCEnrollmentFlowController(Utilities) _bottomLevelErrorFromError:]
+ -[DMCEnrollmentFlowController(Utilities) _removeAllNotification]
+ -[DMCEnrollmentFlowControllerBase _workerQueue_cleanupCachedValuesWillRestart:]
+ -[DMCEnrollmentFlowControllerBase executedSteps]
+ -[DMCEnrollmentFlowControllerBase setExecutedSteps:]
+ -[DMCReturnToServiceHelper shouldRetryEnrollment]
+ GCC_except_table101
+ GCC_except_table126
+ GCC_except_table132
+ GCC_except_table137
+ GCC_except_table146
+ GCC_except_table151
+ GCC_except_table160
+ GCC_except_table171
+ GCC_except_table174
+ GCC_except_table177
+ GCC_except_table214
+ GCC_except_table217
+ GCC_except_table231
+ GCC_except_table234
+ GCC_except_table237
+ GCC_except_table240
+ GCC_except_table270
+ GCC_except_table35
+ GCC_except_table47
+ GCC_except_table54
+ GCC_except_table59
+ GCC_except_table66
+ GCC_except_table74
+ GCC_except_table75
+ GCC_except_table84
+ GCC_except_table87
+ GCC_except_table94
+ OBJC_IVAR_$_DMCEnrollmentFlowController._dynamicRestartInterval
+ OBJC_IVAR_$_DMCEnrollmentFlowController._enrollmentFlowMonitorStarted
+ OBJC_IVAR_$_DMCEnrollmentFlowController._enrollmentFlowUUID
+ OBJC_IVAR_$_DMCEnrollmentFlowController._minimumRestartInterval
+ OBJC_IVAR_$_DMCEnrollmentFlowController._restartInterval
+ OBJC_IVAR_$_DMCEnrollmentFlowController._restartScheduled
+ OBJC_IVAR_$_DMCEnrollmentFlowController._softwareUpdateError
+ OBJC_IVAR_$_DMCEnrollmentFlowControllerBase._executedSteps
+ _DMCMCInstallationErrorDomain
+ _NSURLErrorDomain
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSUUID
+ __115-[DMCEnrollmentFlowController _exchangeMAIDForBearerTokenWithRMAccountIdentifier:authParams:anchorCertificateRefs:]_block_invoke.128
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.150
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.153
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.168
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.151
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.154
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.169
+ __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_3.155
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.198
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.200
+ __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.201
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.202
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.205
+ __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.206
+ __259-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke.183
+ __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.14
+ __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.19
+ __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.25
+ __63-[DMCMigrationFlowController _removeExistingCloudConfigProfile]_block_invoke.48
+ __63-[DMCMigrationFlowController _removeExistingCloudConfigProfile]_block_invoke_2.49
+ __65-[DMCEnrollmentFlowController _flowTerminatedWithError:canceled:]_block_invoke.37
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.100
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.88
+ __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.93
+ __79-[DMCMigrationFlowController _sendStartMigrationRequestWithPendingCloudConfig:]_block_invoke.29
+ __85-[DMCEnrollmentFlowController _fetchCloudConfigWithEnrollmentType:isReturnToService:]_block_invoke.222
+ __96-[DMCEnrollmentFlowController _processPotentialMigrationIfNeededWithEnrollmentType:cloudConfig:]_block_invoke.261
+ ___51-[DMCEnrollmentFlowController _installWiFiProfile:]_block_invoke
+ ___51-[DMCEnrollmentFlowController _installWiFiProfile:]_block_invoke_2
+ ___54-[DMCEnrollmentFlowController(Sequence) _oneTimeSteps]_block_invoke
+ ___55-[DMCEnrollmentFlowController _ensureNetworkConnection]_block_invoke
+ ___55-[DMCEnrollmentFlowController _ensureNetworkConnection]_block_invoke_2
+ ___57-[DMCEnrollmentFlowController _prepareForReturnToService]_block_invoke
+ ___57-[DMCEnrollmentFlowController _prepareForReturnToService]_block_invoke_2
+ ___63-[DMCEnrollmentFlowController restartEnrollmentFlowImmediately]_block_invoke
+ ___79-[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateError:]_block_invoke
+ ___79-[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateError:]_block_invoke_2
+ ___block_descriptor_56_e8_32s40bs48w_e34_v24?0"NSDictionary"8"NSError"16l
+ ___copy_helper_block_e8_32s40b48w
+ __block_literal_global.163
+ __block_literal_global.192
+ __block_literal_global.205
+ __block_literal_global.210
+ __block_literal_global.95
+ _objc_msgSend$_bottomLevelErrorFromError:
+ _objc_msgSend$_ensureNetworkConnection
+ _objc_msgSend$_installWiFiProfile:
+ _objc_msgSend$_oneTimeSteps
+ _objc_msgSend$_prepareForReturnToService
+ _objc_msgSend$_promptForSoftwareUpdateWithSoftwareUpdateError:
+ _objc_msgSend$_removeAllNotification
+ _objc_msgSend$_restartFlow
+ _objc_msgSend$_workerQueue_cleanupCachedValuesWillRestart:
+ _objc_msgSend$dictionary
+ _objc_msgSend$dynamicRestartInterval
+ _objc_msgSend$enrollmentFlowMonitorStarted
+ _objc_msgSend$enrollmentFlowUUID
+ _objc_msgSend$executedSteps
+ _objc_msgSend$installWiFiProfileIfNeeded:completionHandler:
+ _objc_msgSend$isEqual:
+ _objc_msgSend$minimumRestartInterval
+ _objc_msgSend$prepareForReturnToServiceWithCompletionHandler:
+ _objc_msgSend$preseveReturnToServiceDataWithMDMProfileData:wifiProfileData:additionalDetails:shouldRetryEnrollment:error:
+ _objc_msgSend$removeObserver:
+ _objc_msgSend$restartInterval
+ _objc_msgSend$restartScheduled
+ _objc_msgSend$setEnrollmentFlowMonitorStarted:
+ _objc_msgSend$setEnrollmentFlowUUID:
+ _objc_msgSend$setRestartInterval:
+ _objc_msgSend$setRestartScheduled:
+ _objc_msgSend$setShouldRetryEnrollment:
+ _objc_msgSend$setSoftwareUpdateError:
+ _objc_msgSend$shouldRetryEnrollment
+ _objc_msgSend$softwareUpdateError
+ _objc_msgSend$trackEndTime
+ _objc_msgSend$underlyingErrors
+ _oneTimeSteps.onceToken
+ _oneTimeSteps.steps
- +[DMCReturnToServiceHelper preseveReturnToServiceDataWithMDMProfileData:wifiProfileData:additionalDetails:error:]
- -[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]
- -[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateInfo:]
- -[DMCEnrollmentFlowController _workerQueue_cleanupCachedValues]
- -[DMCEnrollmentFlowController setSoftwareUpdateInfo:]
- -[DMCEnrollmentFlowController softwareUpdateInfo]
- GCC_except_table118
- GCC_except_table128
- GCC_except_table133
- GCC_except_table142
- GCC_except_table147
- GCC_except_table156
- GCC_except_table167
- GCC_except_table17
- GCC_except_table170
- GCC_except_table173
- GCC_except_table210
- GCC_except_table213
- GCC_except_table216
- GCC_except_table225
- GCC_except_table232
- GCC_except_table235
- GCC_except_table238
- GCC_except_table33
- GCC_except_table50
- GCC_except_table55
- GCC_except_table62
- GCC_except_table67
- GCC_except_table70
- GCC_except_table80
- GCC_except_table83
- GCC_except_table86
- GCC_except_table93
- OBJC_IVAR_$_DMCEnrollmentFlowController._softwareUpdateInfo
- __115-[DMCEnrollmentFlowController _exchangeMAIDForBearerTokenWithRMAccountIdentifier:authParams:anchorCertificateRefs:]_block_invoke.118
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.137
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.142
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke.152
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.138
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.143
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_2.153
- __125-[DMCEnrollmentFlowController _askForUserConsentWithProfileData:managedAppleID:cloudConfig:isReturnToService:enrollmentType:]_block_invoke_3.147
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.190
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.192
- __127-[DMCEnrollmentFlowController _correlateMAIDWithAltDSID:withRMAccount:isProfileLocked:organizationName:friendlyName:personaID:]_block_invoke.193
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.194
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.197
- __137-[DMCEnrollmentFlowController _updateAccountsWithRMIdentifier:managedAppleID:profileIdentifier:organizationName:enrollmentURL:personaID:]_block_invoke.198
- __259-[DMCEnrollmentFlowController _installEnrollmentProfile:devicePasscode:devicePasscodeContext:passcodeContextExtractable:personaID:rmAccountIdentifier:isESSO:essoAppITunesStoreID:essoConfigurationProfile:wifiProfileIdentifier:enrollmentType:isReturnToService:]_block_invoke.175
- __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.13
- __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.18
- __56-[DMCUnenrollmentFlowController _askForPasscodeIfNeeded]_block_invoke.24
- __63-[DMCMigrationFlowController _removeExistingCloudConfigProfile]_block_invoke.45
- __63-[DMCMigrationFlowController _removeExistingCloudConfigProfile]_block_invoke_2.46
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.240
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke.245
- __68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke_2.246
- __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.78
- __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.83
- __73-[DMCEnrollmentFlowController _askForPasscodeIfNeededWithEnrollmentType:]_block_invoke.90
- __79-[DMCMigrationFlowController _sendStartMigrationRequestWithPendingCloudConfig:]_block_invoke.26
- __85-[DMCEnrollmentFlowController _fetchCloudConfigWithEnrollmentType:isReturnToService:]_block_invoke.216
- __96-[DMCEnrollmentFlowController _processPotentialMigrationIfNeededWithEnrollmentType:cloudConfig:]_block_invoke.260
- ___68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke
- ___68-[DMCEnrollmentFlowController _ensureWiFiConnectionWithWiFiProfile:]_block_invoke_2
- ___78-[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateInfo:]_block_invoke
- ___78-[DMCEnrollmentFlowController _promptForSoftwareUpdateWithSoftwareUpdateInfo:]_block_invoke_2
- ___block_descriptor_48_e8_32bs40w_e33_v28?0"NSString"8B16"NSError"20l
- ___block_descriptor_48_e8_32s40w_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48bs_e34_v24?0"NSDictionary"8"NSError"16l
- ___block_descriptor_65_e8_32s40s48s56bs_e5_v8?0l
- ___copy_helper_block_e8_32b40w
- __block_literal_global.144
- __block_literal_global.173
- __block_literal_global.201
- __block_literal_global.76
- _objc_msgSend$_ensureWiFiConnectionWithWiFiProfile:
- _objc_msgSend$_promptForSoftwareUpdateWithSoftwareUpdateInfo:
- _objc_msgSend$preseveReturnToServiceDataWithMDMProfileData:wifiProfileData:additionalDetails:error:
- _objc_msgSend$setSoftwareUpdateInfo:
- _objc_msgSend$softwareUpdateInfo
- _objc_retainAutoreleaseReturnValue
- _objc_unsafeClaimAutoreleasedReturnValue

```
