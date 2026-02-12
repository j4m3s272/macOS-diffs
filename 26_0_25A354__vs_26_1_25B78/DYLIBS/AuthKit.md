## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit`

```diff

-521.3.3.0.0
-  __TEXT.__text: 0x29f0a0
-  __TEXT.__auth_stubs: 0xbe0
-  __TEXT.__objc_methlist: 0xd744
+525.127.1.0.0
+  __TEXT.__text: 0x2a3020
+  __TEXT.__auth_stubs: 0xc10
+  __TEXT.__objc_methlist: 0xd8d4
   __TEXT.__const: 0x406c8
-  __TEXT.__cstring: 0xec1b
-  __TEXT.__oslogstring: 0x110bb
-  __TEXT.__gcc_except_tab: 0x9a90
+  __TEXT.__cstring: 0xef51
+  __TEXT.__oslogstring: 0x112b9
+  __TEXT.__gcc_except_tab: 0x9a28
   __TEXT.__dlopen_cstrs: 0x2aa
-  __TEXT.__ustring: 0x1b8
+  __TEXT.__ustring: 0x300
   __TEXT.__unwind_info: 0x40c0
   __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x1bb6
-  __TEXT.__objc_methname: 0x21424
-  __TEXT.__objc_methtype: 0x458e
-  __TEXT.__objc_stubs: 0xe560
+  __TEXT.__objc_classname: 0x1bd4
+  __TEXT.__objc_methname: 0x21859
+  __TEXT.__objc_methtype: 0x4628
+  __TEXT.__objc_stubs: 0xed00
   __DATA_CONST.__got: 0x8e8
-  __DATA_CONST.__const: 0x8620
-  __DATA_CONST.__objc_classlist: 0x600
+  __DATA_CONST.__const: 0x85d0
+  __DATA_CONST.__objc_classlist: 0x608
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6c80
+  __DATA_CONST.__objc_selrefs: 0x6d80
   __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x3d8
-  __DATA_CONST.__objc_arraydata: 0x2d8
-  __AUTH_CONST.__auth_got: 0x600
+  __DATA_CONST.__objc_superrefs: 0x3e0
+  __DATA_CONST.__objc_arraydata: 0x2f8
+  __AUTH_CONST.__auth_got: 0x618
   __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0xc490
-  __AUTH_CONST.__cfstring: 0xf660
-  __AUTH_CONST.__objc_const: 0x24ab0
-  __AUTH_CONST.__objc_intobj: 0x258
-  __AUTH_CONST.__objc_dictobj: 0x410
+  __AUTH_CONST.__const: 0xc5e0
+  __AUTH_CONST.__cfstring: 0xf940
+  __AUTH_CONST.__objc_const: 0x24b30
+  __AUTH_CONST.__objc_intobj: 0x270
+  __AUTH_CONST.__objc_dictobj: 0x438
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH.__objc_data: 0x24e0
+  __AUTH.__objc_data: 0x2760
   __DATA.__objc_ivar: 0xfb0
   __DATA.__data: 0x1b40
-  __DATA.__bss: 0x5b0
+  __DATA.__bss: 0x650
   __DATA.__common: 0xa00
-  __DATA_DIRTY.__objc_data: 0x1720
+  __DATA_DIRTY.__objc_data: 0x14f0
   __DATA_DIRTY.__bss: 0x2b0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 60A5A833-53EF-3817-921E-5D7FED2D6123
-  Functions: 5356
-  Symbols:   14720
+  UUID: CDA2345D-A2B0-31B7-AB8F-AD76E55DB06B
+  Functions: 5398
+  Symbols:   14848
   CStrings:  0
 
Symbols:
+ +[AKSecurityHelper secItemAddWithQuery:result:]
+ +[AKSecurityHelper secItemCopyMatchingWithQuery:result:]
+ +[AKSecurityHelper secItemDeleteWithQuery:]
+ +[AKUserInformation(Updates) _advancedSecurityFields]
+ +[AKUserInformation(Updates) _ageFields]
+ +[AKUserInformation(Updates) _coreIdentityFields]
+ +[AKUserInformation(Updates) _emailFields]
+ +[AKUserInformation(Updates) _featureFlagFields]
+ +[AKUserInformation(Updates) _guitarfishFields]
+ +[AKUserInformation(Updates) _managedFields]
+ +[AKUserInformation(Updates) _securityFields]
+ +[AKUserInformation(Updates) isFieldUpdateableForAccountWithAltDSID:fieldName:]
+ +[AKUserInformation(Updates) userInformationForUpdates]
+ +[NSDate(AuthKit) ak_dateFromRFC2822String:]
+ -[AKAccountManager isEligibleForSafetyScreenForAccount:]
+ -[AKAccountManager lastSettingsRedirectDateForAccount:]
+ -[AKAccountManager setIsEligibleForSafetyScreen:forAccount:]
+ -[AKAccountManager setLastSettingsRedirectDate:forAccount:]
+ -[AKAccountRecoveryStepChangePassword _findConfirmRowIDForNewPasswordRowID:editableTextRows:]
+ -[AKAccountRecoveryStepChangePassword _getPasswordFieldMappingFromResponse:editableTextRows:]
+ -[AKAccountRecoveryStepChangePassword _isAuthenticationFailureForData:]
+ -[AKAccountRecoveryStepChangePassword _isConfirmationField:]
+ -[AKAccountRecoveryStepChangePassword _isIncorrectCurrentPasswordErrorForData:]
+ -[AKAccountRecoveryStepChangePassword _tryClientInfoMappingFromResponse:editableTextRows:]
+ -[AKAccountRecoveryStepChangePassword _tryPositionalMappingFromEditableTextRows:]
+ -[AKAccountRecoveryStepSMSVerificationCode _isSMSVerificationErrorForData:]
+ -[AKAccountRecoveryStepSMSVerificationCode _isValidSMSCodeFormat:]
+ -[AKAccountRecoveryStepSMSVerificationCode _verifySMSCodeWithData:model:response:completion:]
+ -[AKAppleIDAuthenticationCommandLineContext currentPassword]
+ -[AKAppleIDAuthenticationCommandLineContext setCurrentPassword:]
+ -[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]
+ -[AKAppleIDAuthenticationController updateUserInformationWithContext:userInformation:completion:]
+ -[AKDevice bootSessionUUID]
+ -[AKFeatureManager isAgeAssuranceEnabled]
+ -[AKSafetyScreenManager .cxx_destruct]
+ -[AKSafetyScreenManager _hasSeenSafetyScreenForAccount:]
+ -[AKSafetyScreenManager _safetyScreenEligibilityForAccount:]
+ -[AKSafetyScreenManager _setSafetyScreenSeen:forAccount:]
+ -[AKSafetyScreenManager accountManager]
+ -[AKSafetyScreenManager initWithAccountManager:]
+ -[AKSafetyScreenManager init]
+ -[AKSafetyScreenManager markSafetyScreenSeenForAccount:]
+ -[AKSafetyScreenManager setAccountManager:]
+ -[AKSafetyScreenManager shouldShowSafetyScreenForAccount:]
+ -[AKUserInformation adpBlockMode]
+ -[AKUserInformation isEligibleForSafetyScreen]
+ -[AKUserInformation setAdpBlockMode:]
+ -[AKUserInformation setIsEligibleForSafetyScreen:]
+ -[AKUserInformation(Updates) _getAdvancedSecurityFields]
+ -[AKUserInformation(Updates) _getAgeAndDemographicsFields]
+ -[AKUserInformation(Updates) _getCoreIdentityFields]
+ -[AKUserInformation(Updates) _getEmailFields]
+ -[AKUserInformation(Updates) _getFeatureFlagFields]
+ -[AKUserInformation(Updates) _getGuitarfishFields]
+ -[AKUserInformation(Updates) _getManagedAccountFields]
+ -[AKUserInformation(Updates) _getSecurityFields]
+ -[AKUserInformation(Updates) hasUpdateableFieldsForAccountWithAltDSID:]
+ -[AKUserInformation(Updates) updateableFieldNamesForAccountWithAltDSID:]
+ -[AKUserInformation(Updates) validateForUpdatesWithContext:error:]
+ GCC_except_table102
+ GCC_except_table110
+ GCC_except_table114
+ GCC_except_table135
+ GCC_except_table140
+ GCC_except_table144
+ GCC_except_table148
+ GCC_except_table149
+ GCC_except_table156
+ GCC_except_table159
+ GCC_except_table160
+ GCC_except_table163
+ GCC_except_table166
+ GCC_except_table170
+ GCC_except_table171
+ GCC_except_table176
+ GCC_except_table177
+ GCC_except_table181
+ GCC_except_table185
+ GCC_except_table189
+ GCC_except_table194
+ GCC_except_table197
+ GCC_except_table198
+ GCC_except_table205
+ GCC_except_table212
+ GCC_except_table213
+ GCC_except_table230
+ GCC_except_table246
+ GCC_except_table247
+ GCC_except_table248
+ GCC_except_table252
+ GCC_except_table254
+ GCC_except_table274
+ GCC_except_table275
+ GCC_except_table297
+ GCC_except_table314
+ GCC_except_table315
+ GCC_except_table316
+ GCC_except_table351
+ GCC_except_table352
+ GCC_except_table48
+ GCC_except_table64
+ GCC_except_table97
+ OBJC_IVAR_$_AKAppleIDAuthenticationCommandLineContext._currentPassword
+ OBJC_IVAR_$_AKFeatureManager._cachedAgeAssuranceEnabled
+ OBJC_IVAR_$_AKSafetyScreenManager._accountManager
+ OBJC_IVAR_$_AKUserInformation._adpBlockMode
+ OBJC_IVAR_$_AKUserInformation._isEligibleForSafetyScreen
+ _AKAdditionalInfoKey
+ _AKAppleIDSetupUIServiceBundleID
+ _AKAppleIDSetupUIServiceClassName
+ _AKBAAExclusionProcessBagConfigKey
+ _AKBAAExclusionVIPsBagConfigKey
+ _AKBAAOnlyAllowedProcessBagConfigKey
+ _AKBAAOnlyAllowedVIPsBagConfigKey
+ _AKFollowUpExtensionTypeThreatNotification
+ _AKFollowUpGroupIdentifierAccount
+ _AKFollowUpGroupIdentifierNoGroup
+ _AKFollowUpPayloadGroupIdKey
+ _AKFollowUpThreatNotificationPushIdentifier
+ _AKHTTPResponseHeaderGenericServerTimeKey
+ _AKLastSettingsRedirectDateKey
+ _AKPropertySafetyScreenEligibility
+ _AKPropertySafetyScreenSeenKey
+ _AKURLBagKeyADPBlockMode
+ _AKURLBagKeyUpdateUserInfo
+ _AKUserInfoADPBlockModeKey
+ _AKUserInfoADPBlockModeUnenrollContextKey
+ _AKUserInfoAccountNameKey
+ _AKUserInfoAgeOfMajorityKey
+ _AKUserInfoAliasesKey
+ _AKUserInfoAuthorizedAppsVersionKey
+ _AKUserInfoBeneficiaryLastModifiedKey
+ _AKUserInfoCanBeBeneficiaryKey
+ _AKUserInfoCanBeCustodianKey
+ _AKUserInfoCanHaveBeneficiaryKey
+ _AKUserInfoCanHaveCustodianKey
+ _AKUserInfoCountryCodeKey
+ _AKUserInfoCustodianEnabledKey
+ _AKUserInfoCustodianLastModifiedKey
+ _AKUserInfoFamilyNameKey
+ _AKUserInfoForwardingEmailKey
+ _AKUserInfoGivenNameKey
+ _AKUserInfoHasUsedSignInWithAppleKey
+ _AKUserInfoIsAppleManagedAccountKey
+ _AKUserInfoIsLegacyStudentKey
+ _AKUserInfoIsSeniorKey
+ _AKUserInfoIsSiwaEnabledKey
+ _AKUserInfoIsUnderageKey
+ _AKUserInfoLoginHandlesKey
+ _AKUserInfoManagedOrgNameKey
+ _AKUserInfoManagedOrgTypeKey
+ _AKUserInfoMasterKeyIDKey
+ _AKUserInfoNotificationEmailAvailableKey
+ _AKUserInfoNotificationEmailKey
+ _AKUserInfoPhoneAsAppleIDKey
+ _AKUserInfoPreviousSelectedEmailKey
+ _AKUserInfoPreviouslyWantedPrivateEmailKey
+ _AKUserInfoPrimaryEmailKey
+ _AKUserInfoPrivateAttestationKey
+ _AKUserInfoReachableEmailsKey
+ _AKUserInfoRepairStateKey
+ _AKUserInfoSafetyScreenEligibilityKey
+ _AKUserInfoSecurityKeysKey
+ _AKUserInfoSecurityLevelKey
+ _AKUserInfoTrustedPhonesKey
+ _AKUserInfoUserAgeRangeKey
+ _AKUserInfoVettedPrimaryEmailKey
+ _OBJC_CLASS_$_AKSafetyScreenManager
+ _OBJC_METACLASS_$_AKSafetyScreenManager
+ _SecItemAdd
+ _SecItemCopyMatching
+ _SecItemDelete
+ __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forAppleID:completion:]_block_invoke.369
+ __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forContext:completion:]_block_invoke.368
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.301
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.302
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.305
+ __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.201
+ __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.322
+ __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.330
+ __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.333
+ __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.348
+ __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.320
+ __72-[AKAppleIDAuthenticationController authenticateWithContext:completion:]_block_invoke.256
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.427
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.428
+ __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.417
+ __72-[AKAppleIDAuthenticationController verifyMasterKey:context:completion:]_block_invoke.385
+ __73-[AKAppleIDAuthenticationController _authenticateWithContext:completion:]_block_invoke.260
+ __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.311
+ __73-[AKAppleIDAuthenticationController setAppleIDWithDSID:inUse:forService:]_block_invoke.278
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.74
+ __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.75
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.88
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.92
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.95
+ __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.98
+ __76-[AKAppleIDAuthenticationController setAppleIDWithAltDSID:inUse:forService:]_block_invoke.272
+ __76-[AKAppleIDAuthenticationController teardownFollowUpWithContext:completion:]_block_invoke.383
+ __77-[AKAppleIDAuthenticationController fetchAuthorizedAppListWithContext:error:]_block_invoke.323
+ __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.290
+ __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.291
+ __77-[AKAppleIDAuthenticationController validateLoginCode:forAppleID:completion:]_block_invoke.351
+ __77-[AKAppleIDAuthenticationController warmUpVerificationSessionWithCompletion:]_block_invoke.337
+ __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.284
+ __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.285
+ __78-[AKAppleIDAuthenticationController renewRecoveryTokenWithContext:completion:]_block_invoke.384
+ __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.281
+ __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.282
+ __79-[AKAppleIDAuthenticationController reportSignOutForAllAppleIDsWithCompletion:]_block_invoke.367
+ __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.356
+ __80-[AKAppleIDAuthenticationController reportSignOutForAppleID:service:completion:]_block_invoke.366
+ __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.388
+ __82-[AKAppleIDAuthenticationController deleteAuthorizationDatabaseWithAltDSID:error:]_block_invoke.327
+ __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.377
+ __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.381
+ __83-[AKAppleIDAuthenticationController synchronizeFollowUpItemsForContext:completion:]_block_invoke.382
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.63
+ __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.64
+ __89-[AKAppleIDAuthenticationController revokeAuthorizationForApplicationWithClientID:error:]_block_invoke.336
+ __90-[AKAppleIDAuthenticationController checkSecurityUpgradeEligibilityForContext:completion:]_block_invoke.343
+ __90-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:completion:]_block_invoke.365
+ __90-[AKAppleIDAuthenticationController persistRecoveryKeyWithContext:authContext:completion:]_block_invoke.387
+ __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.104
+ __92-[AKAppleIDAuthenticationController configurationInfoWithIdentifiers:forAltDSID:completion:]_block_invoke.342
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.58
+ __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.61
+ __94-[AKAppleIDAuthenticationController setConfigurationInfo:forIdentifier:forAltDSID:completion:]_block_invoke.341
+ __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.362
+ __OBJC_$_CLASS_METHODS_AKUserInformation(Updates)
+ __OBJC_$_INSTANCE_METHODS_AKSafetyScreenManager
+ __OBJC_$_INSTANCE_METHODS_AKUserInformation(Updates)
+ __OBJC_$_INSTANCE_VARIABLES_AKSafetyScreenManager
+ __OBJC_$_PROP_LIST_AKSafetyScreenManager
+ __OBJC_CLASS_RO_$_AKSafetyScreenManager
+ __OBJC_METACLASS_RO_$_AKSafetyScreenManager
+ ___116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke
+ ___27-[AKDevice bootSessionUUID]_block_invoke
+ ___40+[AKUserInformation(Updates) _ageFields]_block_invoke
+ ___42+[AKUserInformation(Updates) _emailFields]_block_invoke
+ ___44+[AKUserInformation(Updates) _managedFields]_block_invoke
+ ___44+[NSDate(AuthKit) ak_dateFromRFC2822String:]_block_invoke
+ ___44+[NSDate(AuthKit) ak_dateFromRFC2822String:]_block_invoke_2
+ ___45+[AKUserInformation(Updates) _securityFields]_block_invoke
+ ___47+[AKUserInformation(Updates) _guitarfishFields]_block_invoke
+ ___48+[AKUserInformation(Updates) _featureFlagFields]_block_invoke
+ ___49+[AKUserInformation(Updates) _coreIdentityFields]_block_invoke
+ ___49-[AKConfiguration shouldEnableAttestationLogging]_block_invoke
+ ___53+[AKUserInformation(Updates) _advancedSecurityFields]_block_invoke
+ ___72-[AKUserInformation(Updates) updateableFieldNamesForAccountWithAltDSID:]_block_invoke
+ ___93-[AKAccountRecoveryStepSMSVerificationCode _verifySMSCodeWithData:model:response:completion:]_block_invoke
+ ___block_descriptor_40_e8_32s_e35_B24?0"NSString"8"NSDictionary"16l
+ ___os_log_helper_16_2_3_8_112_8_64_8_64
+ __block_literal_global.100
+ __block_literal_global.201
+ __block_literal_global.208
+ __block_literal_global.228
+ __block_literal_global.230
+ __block_literal_global.240
+ __block_literal_global.265
+ __block_literal_global.275
+ __block_literal_global.277
+ __block_literal_global.279
+ __block_literal_global.280
+ __block_literal_global.421
+ __block_literal_global.5
+ __block_literal_global.645
+ __block_literal_global.647
+ __block_literal_global.649
+ __block_literal_global.651
+ __block_literal_global.653
+ __block_literal_global.656
+ __block_literal_global.658
+ _advancedSecurityFields.fields
+ _advancedSecurityFields.onceToken
+ _ageFields.fields
+ _ageFields.onceToken
+ _coreIdentityFields.fields
+ _coreIdentityFields.onceToken
+ _emailFields.fields
+ _emailFields.onceToken
+ _featureFlagFields.fields
+ _featureFlagFields.onceToken
+ _guitarfishFields.fields
+ _guitarfishFields.onceToken
+ _managedFields.fields
+ _managedFields.onceToken
+ _objc_msgSend$_advancedSecurityFields
+ _objc_msgSend$_ageFields
+ _objc_msgSend$_coreIdentityFields
+ _objc_msgSend$_emailFields
+ _objc_msgSend$_featureFlagFields
+ _objc_msgSend$_findConfirmRowIDForNewPasswordRowID:editableTextRows:
+ _objc_msgSend$_getAdvancedSecurityFields
+ _objc_msgSend$_getAgeAndDemographicsFields
+ _objc_msgSend$_getCoreIdentityFields
+ _objc_msgSend$_getEmailFields
+ _objc_msgSend$_getFeatureFlagFields
+ _objc_msgSend$_getGuitarfishFields
+ _objc_msgSend$_getManagedAccountFields
+ _objc_msgSend$_getPasswordFieldMappingFromResponse:editableTextRows:
+ _objc_msgSend$_getSecurityFields
+ _objc_msgSend$_guitarfishFields
+ _objc_msgSend$_hasSeenSafetyScreenForAccount:
+ _objc_msgSend$_isAuthenticationFailureForData:
+ _objc_msgSend$_isConfirmationField:
+ _objc_msgSend$_isIncorrectCurrentPasswordErrorForData:
+ _objc_msgSend$_isSMSVerificationErrorForData:
+ _objc_msgSend$_isValidSMSCodeFormat:
+ _objc_msgSend$_managedFields
+ _objc_msgSend$_safetyScreenEligibilityForAccount:
+ _objc_msgSend$_securityFields
+ _objc_msgSend$_setSafetyScreenSeen:forAccount:
+ _objc_msgSend$_tryClientInfoMappingFromResponse:editableTextRows:
+ _objc_msgSend$_tryPositionalMappingFromEditableTextRows:
+ _objc_msgSend$_updateUserInformationWithContext:userInformation:isServerOperation:completion:
+ _objc_msgSend$_verifySMSCodeWithData:model:response:completion:
+ _objc_msgSend$accountAliases
+ _objc_msgSend$accountName
+ _objc_msgSend$adpBlockMode
+ _objc_msgSend$ageOfMajority
+ _objc_msgSend$appleIDCountryCode
+ _objc_msgSend$birthDay
+ _objc_msgSend$birthMonth
+ _objc_msgSend$birthYear
+ _objc_msgSend$currentPassword
+ _objc_msgSend$filteredArrayUsingPredicate:
+ _objc_msgSend$forwardingEmail
+ _objc_msgSend$hasUpdateableFieldsForAccountWithAltDSID:
+ _objc_msgSend$hasUsedAuthorization
+ _objc_msgSend$initWithAccountManager:
+ _objc_msgSend$initWithLocaleIdentifier:
+ _objc_msgSend$initWithUTF8String:
+ _objc_msgSend$isEligibleForSafetyScreenForAccount:
+ _objc_msgSend$isFieldUpdateableForAccountWithAltDSID:fieldName:
+ _objc_msgSend$isLegacyStudent
+ _objc_msgSend$isNotificationEmailAvailable
+ _objc_msgSend$isSenior
+ _objc_msgSend$isUnderage
+ _objc_msgSend$loginHandles
+ _objc_msgSend$managedOrganizationName
+ _objc_msgSend$managedOrganizationType
+ _objc_msgSend$notificationEmail
+ _objc_msgSend$phoneAsAppleID
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$previouslySelectedEmail
+ _objc_msgSend$previouslyWantedPrivateEmail
+ _objc_msgSend$primaryEmailAddress
+ _objc_msgSend$privateAttestationEnabled
+ _objc_msgSend$reachableEmails
+ _objc_msgSend$repairState
+ _objc_msgSend$setAdpBlockMode:
+ _objc_msgSend$setIsEligibleForSafetyScreen:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$trustedPhoneNumbers
+ _objc_msgSend$updateUserInformationWithContext:userInformation:completion:
+ _objc_msgSend$updateableFieldNamesForAccountWithAltDSID:
+ _objc_msgSend$userAgeRange
+ _objc_msgSend$vettedPrimaryEmail
+ _objc_msgSend$webAccessEnabled
+ _securityFields.fields
+ _securityFields.onceToken
+ ak_dateFromRFC2822String:.formatter
+ ak_dateFromRFC2822String:.onceToken
+ bootSessionUUID._bootSessionUUID
+ bootSessionUUID.onceToken
+ shouldEnableAttestationLogging.configState
+ shouldEnableAttestationLogging.onceToken
- +[AKAppleIDAuthenticationController sensitiveTokenKeysForFullRedaction]
- -[AKAccountManager edpStateForAccount:]
- -[AKAccountManager edpStateValueForAccount:]
- -[AKAccountManager idmsEDPTokenIdForAccount:]
- -[AKAccountManager passwordVersionForAccount:]
- -[AKAccountManager setEDPState:forAccount:]
- -[AKAccountManager setIdMSEDPTokenId:forAccount:]
- -[AKAccountManager setPasswordVersion:forAccount:]
- -[AKAccountManager setSRPProtocol:forAccount:]
- -[AKAccountManager srpProtocolForAccount:]
- -[AKAccountRecoveryStepSMSVerificationCode _verifySMSCodeWithData:model:completion:]
- -[AKAppleIDAuthenticationController performEdpCompleteKeyDropWithAltDSID:error:]
- -[AKAppleIDAuthenticationController performEdpMigrationWithAltDSID:error:]
- -[AKAppleIDAuthenticationController performRemoveEdpTokenWithAltDSID:error:]
- -[AKConfiguration baaTimeDelta]
- -[AKConfiguration setBaaTimeDelta:]
- -[AKFeatureManager isSecurePakeEnabled]
- -[AKFollowUpFactoryImpl _uniqueIdentifierFromPayload:]
- -[AKUserInformation edpState]
- -[AKUserInformation idmsEDPTokenId]
- -[AKUserInformation passwordVersion]
- -[AKUserInformation setEdpState:]
- -[AKUserInformation setIdmsEDPTokenId:]
- -[AKUserInformation setPasswordVersion:]
- -[AKUserInformation setSrpProtocol:]
- -[AKUserInformation srpProtocol]
- GCC_except_table103
- GCC_except_table104
- GCC_except_table112
- GCC_except_table116
- GCC_except_table136
- GCC_except_table137
- GCC_except_table138
- GCC_except_table142
- GCC_except_table146
- GCC_except_table147
- GCC_except_table150
- GCC_except_table157
- GCC_except_table158
- GCC_except_table162
- GCC_except_table164
- GCC_except_table168
- GCC_except_table172
- GCC_except_table175
- GCC_except_table182
- GCC_except_table183
- GCC_except_table188
- GCC_except_table190
- GCC_except_table192
- GCC_except_table199
- GCC_except_table209
- GCC_except_table221
- GCC_except_table222
- GCC_except_table224
- GCC_except_table228
- GCC_except_table249
- GCC_except_table251
- GCC_except_table271
- GCC_except_table272
- GCC_except_table288
- GCC_except_table302
- GCC_except_table303
- GCC_except_table304
- GCC_except_table341
- GCC_except_table345
- GCC_except_table356
- GCC_except_table357
- GCC_except_table358
- GCC_except_table359
- GCC_except_table360
- OBJC_IVAR_$_AKFeatureManager._cachedSecurePakeEnabled
- OBJC_IVAR_$_AKUserInformation._edpState
- OBJC_IVAR_$_AKUserInformation._idmsEDPTokenId
- OBJC_IVAR_$_AKUserInformation._passwordVersion
- OBJC_IVAR_$_AKUserInformation._srpProtocol
- _AKDeviceAdditionalInfoKey
- _AKEDPIdMSRecoveryTokenKey
- _AKEDPStateHeaderKey
- _AKEDPStateKey
- _AKEDPTokenHeaderKey
- _AKFollowUpThreatNotificationIdMSExtensionType
- _AKFollowUpThreatNotificationIdMSIdentifier
- _AKFollowUpThreatNotificationIdentifier
- _AKIdMSEDPTokenIdKey
- _AKInformationSecurityLevelKey
- _AKPasswordVersionHeaderKey
- _AKPasswordVersionKey
- _AKRequestBodyEDPAttemptsRemaining
- _AKRequestBodyEDPCountOfDBRRecordsMatchedToNewestRecoveryKey
- _AKRequestBodyEDPCountOfRecordIdentities
- _AKRequestBodyEDPIdentityHash
- _AKRequestBodyEDPPasswordVersionMatchesIdms
- _AKRequestBodyEDPPrimary
- _AKRequestBodyEDPRecovery
- _AKRequestBodyEDPStashedRecoveryTokenMatchesEscrow
- _AKRequestBodyEDPState
- _AKSRPIterationCountKey
- _AKSRPIterationHeaderKey
- _AKSRPProtocolHeaderKey
- _AKSRPProtocolKey
- _AKSRPSaltHeaderKey
- _AKSRPSaltKey
- _AKURLBagKeyEDPComplete
- _AKURLBagKeyEDPMigration
- _AKURLBagKeyRemoveEDPToken
- _AKURLBagKeySendRecoveryTokenEmail
- _AKURLBagKeyStoreEDPToken
- __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forAppleID:completion:]_block_invoke.368
- __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forContext:completion:]_block_invoke.367
- __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.195
- __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.320
- __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.329
- __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.332
- __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.346
- __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.318
- __72-[AKAppleIDAuthenticationController authenticateWithContext:completion:]_block_invoke.264
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.430
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.431
- __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.420
- __72-[AKAppleIDAuthenticationController verifyMasterKey:context:completion:]_block_invoke.384
- __73-[AKAppleIDAuthenticationController _authenticateWithContext:completion:]_block_invoke.268
- __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.309
- __73-[AKAppleIDAuthenticationController setAppleIDWithDSID:inUse:forService:]_block_invoke.286
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.71
- __73-[AKAppleIDSession _generateAppleIDHeadersForSessionTask:withCompletion:]_block_invoke.72
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.86
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.90
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.93
- __73-[AKAppleIDSession _handleAnisetteURLResponse:forRequest:withCompletion:]_block_invoke.96
- __74-[AKAppleIDAuthenticationController performEdpMigrationWithAltDSID:error:]_block_invoke.417
- __76-[AKAppleIDAuthenticationController performRemoveEdpTokenWithAltDSID:error:]_block_invoke.419
- __76-[AKAppleIDAuthenticationController setAppleIDWithAltDSID:inUse:forService:]_block_invoke.280
- __76-[AKAppleIDAuthenticationController teardownFollowUpWithContext:completion:]_block_invoke.382
- __77-[AKAppleIDAuthenticationController fetchAuthorizedAppListWithContext:error:]_block_invoke.322
- __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.298
- __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.299
- __77-[AKAppleIDAuthenticationController validateLoginCode:forAppleID:completion:]_block_invoke.350
- __77-[AKAppleIDAuthenticationController warmUpVerificationSessionWithCompletion:]_block_invoke.336
- __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.292
- __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.293
- __78-[AKAppleIDAuthenticationController renewRecoveryTokenWithContext:completion:]_block_invoke.383
- __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.289
- __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.290
- __79-[AKAppleIDAuthenticationController reportSignOutForAllAppleIDsWithCompletion:]_block_invoke.366
- __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.354
- __80-[AKAppleIDAuthenticationController performEdpCompleteKeyDropWithAltDSID:error:]_block_invoke.418
- __80-[AKAppleIDAuthenticationController reportSignOutForAppleID:service:completion:]_block_invoke.365
- __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.387
- __82-[AKAppleIDAuthenticationController deleteAuthorizationDatabaseWithAltDSID:error:]_block_invoke.326
- __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.375
- __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.379
- __83-[AKAppleIDAuthenticationController synchronizeFollowUpItemsForContext:completion:]_block_invoke.381
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.61
- __83-[AKAppleIDSession URLSession:task:getAppleIDHeadersForResponse:completionHandler:]_block_invoke.62
- __89-[AKAppleIDAuthenticationController revokeAuthorizationForApplicationWithClientID:error:]_block_invoke.335
- __90-[AKAppleIDAuthenticationController checkSecurityUpgradeEligibilityForContext:completion:]_block_invoke.342
- __90-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:completion:]_block_invoke.364
- __90-[AKAppleIDAuthenticationController persistRecoveryKeyWithContext:authContext:completion:]_block_invoke.386
- __91-[AKAppleIDSession _handleAnisetteReprovisionWithRequestURL:anisetteController:completion:]_block_invoke.102
- __92-[AKAppleIDAuthenticationController configurationInfoWithIdentifiers:forAltDSID:completion:]_block_invoke.341
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.56
- __92-[AKAppleIDSession URLSession:task:getAppleIDRequestOrHeadersForResponse:completionHandler:]_block_invoke.57
- __94-[AKAppleIDAuthenticationController setConfigurationInfo:forIdentifier:forAltDSID:completion:]_block_invoke.340
- __96-[AKAppleIDAuthenticationController updateUserInformationForAltDSID:userInformation:completion:]_block_invoke.302
- __96-[AKAppleIDAuthenticationController updateUserInformationForAltDSID:userInformation:completion:]_block_invoke.303
- __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.360
- __AKActiveHMECount
- __AKInActiveHMECount
- __AKInformationAccountNameKey
- __AKInformationAdditionalInfoKey
- __AKInformationAgeOfMajority
- __AKInformationAliasesKey
- __AKInformationAppleIDCountryCodeKey
- __AKInformationApplicationsListVersionKey
- __AKInformationAuthorizationEnabledKey
- __AKInformationBeneficiaryLastModified
- __AKInformationCanBeBeneficiary
- __AKInformationCanBeCustodian
- __AKInformationCanHaveBeneficiary
- __AKInformationCanHaveCustodian
- __AKInformationCustodianEnabled
- __AKInformationCustodianLastModified
- __AKInformationFamilyNameKey
- __AKInformationForwardingEmailKey
- __AKInformationGivenNameKey
- __AKInformationGroupKitEligibilityKey
- __AKInformationHasMDMKey
- __AKInformationHmeMappingsKey
- __AKInformationIsLegacyStudentKey
- __AKInformationIsSeniorKey
- __AKInformationIsSiwaEnabledKey
- __AKInformationIsUnderageKey
- __AKInformationMakoAccountKey
- __AKInformationManagedOrganizationNameKey
- __AKInformationManagedOrganizationNotificationEmailAvailableKey
- __AKInformationManagedOrganizationNotificationEmailKey
- __AKInformationManagedOrganizationTypeKey
- __AKInformationMasterKeyIDKey
- __AKInformationPreviousEmailSelectedAsPrivateKey
- __AKInformationPreviousSelectedEmailKey
- __AKInformationPrimaryEmailKey
- __AKInformationPrimaryVettedEmailKey
- __AKInformationPrivateAttestationEnabledKey
- __AKInformationReachableEmailsKey
- __AKInformationRepairStateKey
- __AKInformationUserAgeRangeKey
- __AKIsEligibleToMigrateToChildKey
- __AKLoginHandlesKey
- __AKSecurityKeysKey
- __AKTrustedPhoneNumbersKey
- __OBJC_$_CLASS_METHODS_AKUserInformation
- __OBJC_$_INSTANCE_METHODS_AKUserInformation
- ___71+[AKAppleIDAuthenticationController sensitiveTokenKeysForFullRedaction]_block_invoke
- ___74-[AKAppleIDAuthenticationController performEdpMigrationWithAltDSID:error:]_block_invoke
- ___76-[AKAppleIDAuthenticationController performRemoveEdpTokenWithAltDSID:error:]_block_invoke
- ___80-[AKAppleIDAuthenticationController performEdpCompleteKeyDropWithAltDSID:error:]_block_invoke
- ___84-[AKAccountRecoveryStepSMSVerificationCode _verifySMSCodeWithData:model:completion:]_block_invoke
- ___96-[AKAppleIDAuthenticationController updateUserInformationForAltDSID:userInformation:completion:]_block_invoke
- __block_literal_global.112
- __block_literal_global.205
- __block_literal_global.234
- __block_literal_global.236
- __block_literal_global.238
- __block_literal_global.273
- __block_literal_global.283
- __block_literal_global.285
- __block_literal_global.288
- __block_literal_global.430
- __block_literal_global.98
- _objc_msgSend$_uniqueIdentifierFromPayload:
- _objc_msgSend$_verifySMSCodeWithData:model:completion:
- _objc_msgSend$edpStateForAccount:
- _objc_msgSend$isThreatNotificationCFUEnabled
- _objc_msgSend$performEdpCompleteKeyDropWithAltDSID:completion:
- _objc_msgSend$performEdpMigrationWithAltDSID:completion:
- _objc_msgSend$performRemoveEdpTokenWithAltDSID:completion:
- _objc_msgSend$sensitiveTokenKeysForFullRedaction
- _objc_msgSend$setEdpState:
- _objc_msgSend$setIdmsEDPTokenId:
- _objc_msgSend$setPasswordVersion:
- _objc_msgSend$setSrpProtocol:
- sensitiveTokenKeysForFullRedaction.onceToken
- sensitiveTokenKeysForFullRedaction.sensitiveTokenKeys

```
