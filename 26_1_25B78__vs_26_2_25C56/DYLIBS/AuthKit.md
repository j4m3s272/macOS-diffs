## AuthKit

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit`

```diff

-525.127.1.0.0
-  __TEXT.__text: 0x2a3020
-  __TEXT.__auth_stubs: 0xc10
-  __TEXT.__objc_methlist: 0xd8d4
-  __TEXT.__const: 0x406c8
-  __TEXT.__cstring: 0xef51
-  __TEXT.__oslogstring: 0x112b9
-  __TEXT.__gcc_except_tab: 0x9a28
+525.250.8.3.1
+  __TEXT.__text: 0x2afdd0
+  __TEXT.__auth_stubs: 0xc70
+  __TEXT.__objc_methlist: 0xe2fc
+  __TEXT.__const: 0x406f8
+  __TEXT.__cstring: 0xf68d
+  __TEXT.__oslogstring: 0x123c0
+  __TEXT.__gcc_except_tab: 0x9fc4
   __TEXT.__dlopen_cstrs: 0x2aa
   __TEXT.__ustring: 0x300
-  __TEXT.__unwind_info: 0x40c0
+  __TEXT.__unwind_info: 0x42b8
   __TEXT.__eh_frame: 0x88
-  __TEXT.__objc_classname: 0x1bd4
-  __TEXT.__objc_methname: 0x21859
-  __TEXT.__objc_methtype: 0x4628
-  __TEXT.__objc_stubs: 0xed00
-  __DATA_CONST.__got: 0x8e8
-  __DATA_CONST.__const: 0x85d0
-  __DATA_CONST.__objc_classlist: 0x608
+  __TEXT.__objc_classname: 0x1d1d
+  __TEXT.__objc_methname: 0x22e5f
+  __TEXT.__objc_methtype: 0x4793
+  __TEXT.__objc_stubs: 0xf500
+  __DATA_CONST.__got: 0x940
+  __DATA_CONST.__const: 0x8810
+  __DATA_CONST.__objc_classlist: 0x660
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6d80
+  __DATA_CONST.__objc_selrefs: 0x71a0
   __DATA_CONST.__objc_protorefs: 0xe0
-  __DATA_CONST.__objc_superrefs: 0x3e0
+  __DATA_CONST.__objc_superrefs: 0x410
   __DATA_CONST.__objc_arraydata: 0x2f8
-  __AUTH_CONST.__auth_got: 0x618
-  __AUTH_CONST.__auth_ptr: 0x28
-  __AUTH_CONST.__const: 0xc5e0
-  __AUTH_CONST.__cfstring: 0xf940
-  __AUTH_CONST.__objc_const: 0x24b30
+  __AUTH_CONST.__auth_got: 0x648
+  __AUTH_CONST.__auth_ptr: 0x30
+  __AUTH_CONST.__const: 0xc7b0
+  __AUTH_CONST.__cfstring: 0x101c0
+  __AUTH_CONST.__objc_const: 0x25fa8
   __AUTH_CONST.__objc_intobj: 0x270
   __AUTH_CONST.__objc_dictobj: 0x438
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH.__objc_data: 0x2760
-  __DATA.__objc_ivar: 0xfb0
+  __AUTH.__objc_data: 0x2ad0
+  __DATA.__objc_ivar: 0x1058
   __DATA.__data: 0x1b40
-  __DATA.__bss: 0x650
+  __DATA.__bss: 0x660
   __DATA.__common: 0xa00
   __DATA_DIRTY.__objc_data: 0x14f0
-  __DATA_DIRTY.__bss: 0x2b0
+  __DATA_DIRTY.__bss: 0x2c0
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: CDA2345D-A2B0-31B7-AB8F-AD76E55DB06B
-  Functions: 5398
-  Symbols:   14848
+  UUID: 2F72F64B-00D1-340D-9011-C1941BE5EECC
+  Functions: 5618
+  Symbols:   15374
   CStrings:  0
 
Symbols:
+ +[AKOSEligibilityManager sharedManager]
+ +[AKSimpleProfileContext decodingClasses]
+ +[AKSimpleProfileContext supportsSecureCoding]
+ +[AKSimpleProfileContextCreate supportsSecureCoding]
+ +[AKSimpleProfileContextEdit supportsSecureCoding]
+ +[AKSimpleProfileContextUpgrade supportsSecureCoding]
+ +[NSError(AuthKit) ak_accountPrivacyConsentErrorWithCode:]
+ -[AKAccountManager _handleSaveResult:version:error:]
+ -[AKAccountManager _minimumConsentVersionForIdentifiableTelemetry]
+ -[AKAccountManager _setConsentVersionProperty:forAccount:error:]
+ -[AKAccountManager _shouldEnableIdentifiableTelemetryForConsentVersion:]
+ -[AKAccountManager _validateConsentVersion:error:]
+ -[AKAccountManager canCreateSimpleProfilesForAccount:]
+ -[AKAccountManager geoChangeRegisteredForAccount:]
+ -[AKAccountManager identifiableTelemetryAllowedForAccount:]
+ -[AKAccountManager matchingServiceAccountForAuthKitAccount:service:]
+ -[AKAccountManager safetyScreenSeenForAccount:]
+ -[AKAccountManager setAppleAccountConsentVersion:forAccount:error:]
+ -[AKAccountManager setCanCreateSimpleProfiles:forAccount:]
+ -[AKAccountManager setGeoChangeRegistered:forAccount:]
+ -[AKAccountManager setSafetyScreenSeen:forAccount:]
+ -[AKAccountManager simpleProfileAuthTokenForAccount:]
+ -[AKAppleIDAuthenticationContext _shouldSendSigningHeadersForServerUI]
+ -[AKAppleIDAuthenticationContext appleAccountPrivacyBundleVersion]
+ -[AKAppleIDAuthenticationContext isConfiguredForProfileAuthentication]
+ -[AKAppleIDAuthenticationContext needsNewSimpleProfile]
+ -[AKAppleIDAuthenticationContext privacyBundleVersion]
+ -[AKAppleIDAuthenticationContext pvkToken]
+ -[AKAppleIDAuthenticationContext setAppleAccountPrivacyBundleVersion:]
+ -[AKAppleIDAuthenticationContext setPrivacyBundleVersion:]
+ -[AKAppleIDAuthenticationContext setPvkToken:]
+ -[AKAppleIDAuthenticationContext setSimpleProfileContext:]
+ -[AKAppleIDAuthenticationContext setTeenRequiredToConnectToFamily:]
+ -[AKAppleIDAuthenticationContext set_shouldSendSigningHeadersForServerUI:]
+ -[AKAppleIDAuthenticationContext simpleProfileContext]
+ -[AKAppleIDAuthenticationContext teenRequiredToConnectToFamily]
+ -[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]
+ -[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]
+ -[AKAppleIDServerResourceLoadDelegate pvkToken]
+ -[AKAppleIDServerResourceLoadDelegate setPvkToken:]
+ -[AKAuthenticatableResource customShieldAssetID]
+ -[AKAuthenticatableResource customShieldDetailText]
+ -[AKAuthenticatableResource customShieldTitle]
+ -[AKAuthenticatableResource setCustomShieldAssetID:]
+ -[AKAuthenticatableResource setCustomShieldDetailText:]
+ -[AKAuthenticatableResource setCustomShieldTitle:]
+ -[AKConfiguration(OSEligibility) isAdultAgeVerificationRequirementStateMiniBuddy]
+ -[AKConfiguration(OSEligibility) isAdultAgeVerificationRequirementState]
+ -[AKConfiguration(OSEligibility) isGuardianAgeVerificationRequirementStateMiniBuddy]
+ -[AKConfiguration(OSEligibility) isGuardianAgeVerificationRequirementState]
+ -[AKConfiguration(OSEligibility) isTeenAttachedToFamilyRequirementState]
+ -[AKConfiguration(OSEligibility) isU18RestrictionRequirementState]
+ -[AKConfiguration(OSEligibility) isUnverifiedAdultRestrictionRequirementState]
+ -[AKConfiguration(OSEligibility) osEligibilityConfigValueForKey:]
+ -[AKConfiguration(OSEligibility) setIsAdultAgeVerificationRequirementState:]
+ -[AKConfiguration(OSEligibility) setIsAdultAgeVerificationRequirementStateMiniBuddy:]
+ -[AKConfiguration(OSEligibility) setIsGuardianAgeVerificationRequirementState:]
+ -[AKConfiguration(OSEligibility) setIsGuardianAgeVerificationRequirementStateMiniBuddy:]
+ -[AKConfiguration(OSEligibility) setIsTeenAttachedToFamilyRequirementState:]
+ -[AKConfiguration(OSEligibility) setIsU18RestrictionRequirementState:]
+ -[AKConfiguration(OSEligibility) setIsUnverifiedAdultRestrictionRequirementState:]
+ -[AKConfiguration(OSEligibility) setShouldFakeOSEligibility:]
+ -[AKConfiguration(OSEligibility) shouldFakeOSEligibility]
+ -[AKFeatureManager isPrivacyVersionSavingEnabled]
+ -[AKFeatureManager isSimpleProfilesEnabled]
+ -[AKFeatureManager refreshServerConfiguration]
+ -[AKFeatureManager shouldForceEnableSimpleProfilesUpgradeQR]
+ -[AKOSEligibilityManager _domainForString:]
+ -[AKOSEligibilityManager _isEligibleForDomain:]
+ -[AKOSEligibilityManager _isEnabledForDomain:]
+ -[AKOSEligibilityManager _stringForDomain:]
+ -[AKOSEligibilityManager _stringFromXPCArray:logPrefix:]
+ -[AKOSEligibilityManager eligibilityAnswerForDomain:]
+ -[AKOSEligibilityManager eligibilityAnswerForDomain:context:status:]
+ -[AKOSEligibilityManager featuresMaskValue]
+ -[AKOSEligibilityManager isAdultAgeVerificationRequiredMiniBuddy]
+ -[AKOSEligibilityManager isAdultAgeVerificationRequired]
+ -[AKOSEligibilityManager isEligibleForDomain:]
+ -[AKOSEligibilityManager isGuardianAgeVerificationRequiredMiniBuddy]
+ -[AKOSEligibilityManager isGuardianAgeVerificationRequired]
+ -[AKOSEligibilityManager isTeenAttachedToFamilyRequired]
+ -[AKOSEligibilityManager isU18RestrictionRequired]
+ -[AKOSEligibilityManager isUnverifiedAdultRestrictionRequired]
+ -[AKOSEligibilityManager refreshPolicies:]
+ -[AKOSEligibilityManager regulatoryCountryRegions]
+ -[AKSimpleProfileContext .cxx_destruct]
+ -[AKSimpleProfileContext _identifier]
+ -[AKSimpleProfileContext altDSID]
+ -[AKSimpleProfileContext encodeWithCoder:]
+ -[AKSimpleProfileContext initWithAltDSID:]
+ -[AKSimpleProfileContext initWithCoder:]
+ -[AKSimpleProfileContext setAltDSID:]
+ -[AKSimpleProfileContext set_identifier:]
+ -[AKSimpleProfileContextCreate .cxx_destruct]
+ -[AKSimpleProfileContextCreate ageCategory]
+ -[AKSimpleProfileContextCreate encodeWithCoder:]
+ -[AKSimpleProfileContextCreate imageID]
+ -[AKSimpleProfileContextCreate initWithCoder:]
+ -[AKSimpleProfileContextCreate initWithProfileName:sponsorAltDSID:imageID:ageCategory:]
+ -[AKSimpleProfileContextCreate profileName]
+ -[AKSimpleProfileContextCreate setAgeCategory:]
+ -[AKSimpleProfileContextCreate setImageID:]
+ -[AKSimpleProfileContextCreate setProfileName:]
+ -[AKSimpleProfileContextCreate sponsorAltDSID]
+ -[AKSimpleProfileContextDelete initWithAltDSID:]
+ -[AKSimpleProfileContextEdit .cxx_destruct]
+ -[AKSimpleProfileContextEdit ageCategory]
+ -[AKSimpleProfileContextEdit encodeWithCoder:]
+ -[AKSimpleProfileContextEdit imageID]
+ -[AKSimpleProfileContextEdit initWithAltDSID:]
+ -[AKSimpleProfileContextEdit initWithCoder:]
+ -[AKSimpleProfileContextEdit profileName]
+ -[AKSimpleProfileContextEdit setAgeCategory:]
+ -[AKSimpleProfileContextEdit setImageID:]
+ -[AKSimpleProfileContextEdit setProfileName:]
+ -[AKSimpleProfileContextUpgrade .cxx_destruct]
+ -[AKSimpleProfileContextUpgrade encodeWithCoder:]
+ -[AKSimpleProfileContextUpgrade followUpItemIdentifier]
+ -[AKSimpleProfileContextUpgrade initWithAltDSID:followUpIdentifier:]
+ -[AKSimpleProfileContextUpgrade initWithCoder:]
+ -[AKSimpleProfileContextUpgrade setFollowUpItemIdentifier:]
+ -[AKSimpleProfileContextUpgrade sponsorAltDSID]
+ -[AKSimpleProfileImageResponseGroup .cxx_destruct]
+ -[AKSimpleProfileImageResponseGroup groupTitle]
+ -[AKSimpleProfileImageResponseGroup images]
+ -[AKSimpleProfileImageResponseGroup parseValue:atKey:]
+ -[AKSimpleProfileImageResponseGroup setGroupTitle:]
+ -[AKSimpleProfileImageResponseGroup setImages:]
+ -[AKSimpleProfileImageResponseGroup validationRequirements]
+ -[AKSimpleProfileImageResponseImageMetadata .cxx_destruct]
+ -[AKSimpleProfileImageResponseImageMetadata imageDescription]
+ -[AKSimpleProfileImageResponseImageMetadata imageID]
+ -[AKSimpleProfileImageResponseImageMetadata imageURL]
+ -[AKSimpleProfileImageResponseImageMetadata setImageDescription:]
+ -[AKSimpleProfileImageResponseImageMetadata setImageID:]
+ -[AKSimpleProfileImageResponseImageMetadata setImageURL:]
+ -[AKSimpleProfileImageResponseImageMetadata validationRequirements]
+ -[AKSimpleProfileImagesResponse .cxx_destruct]
+ -[AKSimpleProfileImagesResponse description]
+ -[AKSimpleProfileImagesResponse imageGroups]
+ -[AKSimpleProfileImagesResponse parseValue:atKey:]
+ -[AKSimpleProfileImagesResponse setImageGroups:]
+ -[AKSimpleProfileImagesResponse validationRequirements]
+ -[AKSimpleProfileManager .cxx_destruct]
+ -[AKSimpleProfileManager _sendNotificationForProfilesDidChange]
+ -[AKSimpleProfileManager _setProfiles:forAccount:]
+ -[AKSimpleProfileManager account:isSponsorForProfile:]
+ -[AKSimpleProfileManager accountManager]
+ -[AKSimpleProfileManager authContextWithSponsor:simpleProfileContext:]
+ -[AKSimpleProfileManager canCreateSimpleProfilesForAccount:]
+ -[AKSimpleProfileManager featureManager]
+ -[AKSimpleProfileManager fetchUpgradeURLForSponsor:forSimpleProfile:completion:]
+ -[AKSimpleProfileManager initWithAccountManager:urlBag:urlSession:featureManager:]
+ -[AKSimpleProfileManager init]
+ -[AKSimpleProfileManager isQRCodeEnabledWithCompletion:]
+ -[AKSimpleProfileManager primaryAccountIsSponsorForProfile:]
+ -[AKSimpleProfileManager profileImageURLsWithCompletion:]
+ -[AKSimpleProfileManager profileImagesDataWithCompletion:]
+ -[AKSimpleProfileManager profileImagesWithCompletion:]
+ -[AKSimpleProfileManager setAccountManager:]
+ -[AKSimpleProfileManager setFeatureManager:]
+ -[AKSimpleProfileManager setUrlBag:]
+ -[AKSimpleProfileManager setUrlSession:]
+ -[AKSimpleProfileManager simpleProfilesForAccount:]
+ -[AKSimpleProfileManager simpleProfilesForPrimaryAccount]
+ -[AKSimpleProfileManager sortedProfilesFromArray:]
+ -[AKSimpleProfileManager urlBag]
+ -[AKSimpleProfileManager urlSession]
+ -[AKSimpleProfileModel .cxx_destruct]
+ -[AKSimpleProfileModel DSID]
+ -[AKSimpleProfileModel ageCategory]
+ -[AKSimpleProfileModel altDSID]
+ -[AKSimpleProfileModel imageID]
+ -[AKSimpleProfileModel imageId]
+ -[AKSimpleProfileModel imageURL]
+ -[AKSimpleProfileModel profileName]
+ -[AKSimpleProfileModel setAgeCategory:]
+ -[AKSimpleProfileModel setAltDSID:]
+ -[AKSimpleProfileModel setDSID:]
+ -[AKSimpleProfileModel setImageID:]
+ -[AKSimpleProfileModel setImageId:]
+ -[AKSimpleProfileModel setImageURL:]
+ -[AKSimpleProfileModel setProfileName:]
+ -[AKSimpleProfileModel setSponsorAltDSID:]
+ -[AKSimpleProfileModel sponsorAltDSID]
+ -[AKSimpleProfileModel validationRequirements]
+ -[AKURLSession beginAuthenticationDataTaskWithRequest:serviceErrorHandler:completionHandler:]
+ -[AKURLSession handleAuthenticationResponse:forRequest:forDataTask:withData:error:serviceErrorHandler:completionHandler:]
+ -[AKUserInformation canCreateSimpleProfiles]
+ -[AKUserInformation safetyScreenSeen]
+ -[AKUserInformation setCanCreateSimpleProfiles:]
+ -[AKUserInformation setSafetyScreenSeen:]
+ -[AKUserInformation setSimpleProfiles:]
+ -[AKUserInformation simpleProfiles]
+ -[NSMutableURLRequest(AuthKit) ak_addOSEligibilityHeader]
+ -[NSMutableURLRequest(AuthKit) ak_addOSEligibilityRegionHeader]
+ -[NSMutableURLRequest(AuthKit) ak_addPVKToken:]
+ GCC_except_table101
+ GCC_except_table103
+ GCC_except_table104
+ GCC_except_table116
+ GCC_except_table136
+ GCC_except_table137
+ GCC_except_table138
+ GCC_except_table139
+ GCC_except_table141
+ GCC_except_table142
+ GCC_except_table143
+ GCC_except_table168
+ GCC_except_table180
+ GCC_except_table188
+ GCC_except_table209
+ GCC_except_table221
+ GCC_except_table222
+ GCC_except_table224
+ GCC_except_table225
+ GCC_except_table227
+ GCC_except_table228
+ GCC_except_table229
+ GCC_except_table232
+ GCC_except_table271
+ GCC_except_table272
+ GCC_except_table288
+ GCC_except_table291
+ GCC_except_table294
+ GCC_except_table303
+ GCC_except_table304
+ GCC_except_table306
+ GCC_except_table307
+ GCC_except_table308
+ GCC_except_table309
+ GCC_except_table310
+ GCC_except_table311
+ GCC_except_table312
+ GCC_except_table341
+ GCC_except_table344
+ GCC_except_table345
+ GCC_except_table357
+ GCC_except_table358
+ GCC_except_table359
+ GCC_except_table360
+ GCC_except_table361
+ GCC_except_table362
+ GCC_except_table363
+ GCC_except_table364
+ GCC_except_table365
+ GCC_except_table366
+ GCC_except_table367
+ GCC_except_table368
+ GCC_except_table99
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._appleAccountPrivacyBundleVersion
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._privacyBundleVersion
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._pvkToken
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._shouldSendSigningHeadersForServerUI
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._simpleProfileContext
+ OBJC_IVAR_$_AKAppleIDAuthenticationContext._teenRequiredToConnectToFamily
+ OBJC_IVAR_$_AKAppleIDServerResourceLoadDelegate._pvkToken
+ OBJC_IVAR_$_AKAuthenticatableResource._customShieldAssetID
+ OBJC_IVAR_$_AKAuthenticatableResource._customShieldDetailText
+ OBJC_IVAR_$_AKAuthenticatableResource._customShieldTitle
+ OBJC_IVAR_$_AKFeatureManager._cachedPrivacyVersionSavingEnabled
+ OBJC_IVAR_$_AKFeatureManager._cachedServerControlConsentRepromptDisabled
+ OBJC_IVAR_$_AKSimpleProfileContext._altDSID
+ OBJC_IVAR_$_AKSimpleProfileContext._identifier
+ OBJC_IVAR_$_AKSimpleProfileContextCreate._ageCategory
+ OBJC_IVAR_$_AKSimpleProfileContextCreate._imageID
+ OBJC_IVAR_$_AKSimpleProfileContextCreate._profileName
+ OBJC_IVAR_$_AKSimpleProfileContextEdit._ageCategory
+ OBJC_IVAR_$_AKSimpleProfileContextEdit._imageID
+ OBJC_IVAR_$_AKSimpleProfileContextEdit._profileName
+ OBJC_IVAR_$_AKSimpleProfileContextUpgrade._followUpItemIdentifier
+ OBJC_IVAR_$_AKSimpleProfileImageResponseGroup._groupTitle
+ OBJC_IVAR_$_AKSimpleProfileImageResponseGroup._images
+ OBJC_IVAR_$_AKSimpleProfileImageResponseImageMetadata._imageDescription
+ OBJC_IVAR_$_AKSimpleProfileImageResponseImageMetadata._imageID
+ OBJC_IVAR_$_AKSimpleProfileImageResponseImageMetadata._imageURL
+ OBJC_IVAR_$_AKSimpleProfileImagesResponse._imageGroups
+ OBJC_IVAR_$_AKSimpleProfileManager._accountManager
+ OBJC_IVAR_$_AKSimpleProfileManager._featureManager
+ OBJC_IVAR_$_AKSimpleProfileManager._urlBag
+ OBJC_IVAR_$_AKSimpleProfileManager._urlSession
+ OBJC_IVAR_$_AKSimpleProfileModel._DSID
+ OBJC_IVAR_$_AKSimpleProfileModel._ageCategory
+ OBJC_IVAR_$_AKSimpleProfileModel._altDSID
+ OBJC_IVAR_$_AKSimpleProfileModel._imageID
+ OBJC_IVAR_$_AKSimpleProfileModel._imageId
+ OBJC_IVAR_$_AKSimpleProfileModel._imageURL
+ OBJC_IVAR_$_AKSimpleProfileModel._profileName
+ OBJC_IVAR_$_AKSimpleProfileModel._sponsorAltDSID
+ OBJC_IVAR_$_AKUserInformation._canCreateSimpleProfiles
+ OBJC_IVAR_$_AKUserInformation._safetyScreenSeen
+ OBJC_IVAR_$_AKUserInformation._simpleProfiles
+ _AKAccountPrivacyConsentErrorDomain
+ _AKAppleAccountConsentShownKey
+ _AKAppleIDAuthenticationAppProvidedContextSimpleProfile
+ _AKGeoChangeRegisteredKey
+ _AKIdmsSimpleProfileAuthTokenKey
+ _AKOSEDomainAdultAgeVerificationRequired
+ _AKOSEDomainAdultAgeVerificationRequiredMiniBuddy
+ _AKOSEDomainGuardianAgeVerificationRequired
+ _AKOSEDomainGuardianAgeVerificationRequiredMiniBuddy
+ _AKOSEDomainTeenAttachedToFamilyRequired
+ _AKOSEDomainU18RestrictionRequired
+ _AKOSEDomainUnverifiedAdultRestrictionRequired
+ _AKPVKTokenKey
+ _AKPropertyCanCreateSimpleProfilesKey
+ _AKPropertyProfileAccountAltDSIDs
+ _AKPropertyProfileAccountName
+ _AKPropertyProfileAccountOwnerAltDSID
+ _AKPropertySimpleProfileAccounts
+ _AKSimpleProfileListChangedNotification
+ _AKSimpleProfileUpgradeQRCodeEnabled
+ _AKSimpleProfilesResultKey
+ _AKURLBagKeyConsentRepromptDisabled
+ _AKURLBagKeySimpleProfileCreate
+ _AKURLBagKeySimpleProfileDelete
+ _AKURLBagKeySimpleProfileEdit
+ _AKURLBagKeySimpleProfileImages
+ _AKURLBagKeySimpleProfileUpgradeCode
+ _AKUserInfoCanCreateSimpleProfilesKey
+ _AKUserInfoSafetyScreenSeenKey
+ _OBJC_CLASS_$_AKOSEligibilityManager
+ _OBJC_CLASS_$_AKSimpleProfileContext
+ _OBJC_CLASS_$_AKSimpleProfileContextCreate
+ _OBJC_CLASS_$_AKSimpleProfileContextDelete
+ _OBJC_CLASS_$_AKSimpleProfileContextEdit
+ _OBJC_CLASS_$_AKSimpleProfileContextUpgrade
+ _OBJC_CLASS_$_AKSimpleProfileImageResponseGroup
+ _OBJC_CLASS_$_AKSimpleProfileImageResponseImageMetadata
+ _OBJC_CLASS_$_AKSimpleProfileImagesResponse
+ _OBJC_CLASS_$_AKSimpleProfileManager
+ _OBJC_CLASS_$_AKSimpleProfileModel
+ _OBJC_METACLASS_$_AKOSEligibilityManager
+ _OBJC_METACLASS_$_AKSimpleProfileContext
+ _OBJC_METACLASS_$_AKSimpleProfileContextCreate
+ _OBJC_METACLASS_$_AKSimpleProfileContextDelete
+ _OBJC_METACLASS_$_AKSimpleProfileContextEdit
+ _OBJC_METACLASS_$_AKSimpleProfileContextUpgrade
+ _OBJC_METACLASS_$_AKSimpleProfileImageResponseGroup
+ _OBJC_METACLASS_$_AKSimpleProfileImageResponseImageMetadata
+ _OBJC_METACLASS_$_AKSimpleProfileImagesResponse
+ _OBJC_METACLASS_$_AKSimpleProfileManager
+ _OBJC_METACLASS_$_AKSimpleProfileModel
+ __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forAppleID:completion:]_block_invoke.375
+ __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forContext:completion:]_block_invoke.374
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.431
+ __106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke.432
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.307
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.308
+ __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.311
+ __57-[AKSimpleProfileManager profileImageURLsWithCompletion:]_block_invoke.42
+ __58-[AKSimpleProfileManager profileImagesDataWithCompletion:]_block_invoke.37
+ __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.401
+ __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.221
+ __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.327
+ __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.328
+ __66-[AKAppleIDServerResourceLoadDelegate _signRequestWithBAAHeaders:]_block_invoke.179
+ __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.336
+ __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.339
+ __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.353
+ __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.354
+ __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.405
+ __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.325
+ __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.326
+ __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.420
+ __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.406
+ __72-[AKAppleIDAuthenticationController authenticateWithContext:completion:]_block_invoke.262
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.439
+ __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.440
+ __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.423
+ __72-[AKAppleIDAuthenticationController verifyMasterKey:context:completion:]_block_invoke.391
+ __73-[AKAppleIDAuthenticationController _authenticateWithContext:completion:]_block_invoke.266
+ __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.416
+ __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.316
+ __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.317
+ __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.419
+ __73-[AKAppleIDAuthenticationController setAppleIDWithDSID:inUse:forService:]_block_invoke.284
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.146
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.153
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.154
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.158
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.159
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.163
+ __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke_2.164
+ __74-[AKAppleIDAuthenticationController isCreateAppleIDAllowedWithCompletion:]_block_invoke.397
+ __74-[AKAppleIDAuthenticationController isCreateAppleIDAllowedWithCompletion:]_block_invoke.398
+ __76-[AKAppleIDAuthenticationController setAppleIDWithAltDSID:inUse:forService:]_block_invoke.278
+ __76-[AKAppleIDAuthenticationController teardownFollowUpWithContext:completion:]_block_invoke.389
+ __77-[AKAppleIDAuthenticationController fetchAuthorizedAppListWithContext:error:]_block_invoke.329
+ __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.296
+ __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.297
+ __77-[AKAppleIDAuthenticationController validateLoginCode:forAppleID:completion:]_block_invoke.357
+ __77-[AKAppleIDAuthenticationController warmUpVerificationSessionWithCompletion:]_block_invoke.343
+ __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.290
+ __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.291
+ __78-[AKAppleIDAuthenticationController renewRecoveryTokenWithContext:completion:]_block_invoke.390
+ __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.287
+ __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.288
+ __79-[AKAppleIDAuthenticationController reportSignOutForAllAppleIDsWithCompletion:]_block_invoke.373
+ __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.361
+ __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.362
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.413
+ __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.414
+ __80-[AKAppleIDAuthenticationController reportSignOutForAppleID:service:completion:]_block_invoke.372
+ __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.394
+ __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.395
+ __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.396
+ __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.415
+ __82-[AKAppleIDAuthenticationController deleteAuthorizationDatabaseWithAltDSID:error:]_block_invoke.333
+ __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.382
+ __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.383
+ __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.386
+ __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.387
+ __83-[AKAppleIDAuthenticationController synchronizeFollowUpItemsForContext:completion:]_block_invoke.388
+ __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.412
+ __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.664
+ __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.417
+ __89-[AKAppleIDAuthenticationController revokeAuthorizationForApplicationWithClientID:error:]_block_invoke.342
+ __90-[AKAppleIDAuthenticationController checkSecurityUpgradeEligibilityForContext:completion:]_block_invoke.349
+ __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.409
+ __90-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:completion:]_block_invoke.371
+ __90-[AKAppleIDAuthenticationController persistRecoveryKeyWithContext:authContext:completion:]_block_invoke.393
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.429
+ __91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke.430
+ __92-[AKAppleIDAuthenticationController configurationInfoWithIdentifiers:forAltDSID:completion:]_block_invoke.348
+ __94-[AKAppleIDAuthenticationController setConfigurationInfo:forIdentifier:forAltDSID:completion:]_block_invoke.347
+ __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.367
+ __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.368
+ __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.418
+ __AKHTTPHeaderOSEligibility
+ __AKHTTPHeaderOSEligibilityRegion
+ __AKSimpleProfileAgeCategoryKey
+ __AKSimpleProfileAltDSIDKey
+ __AKSimpleProfileContextAgeCategoryKey
+ __AKSimpleProfileContextAltDSIDKey
+ __AKSimpleProfileContextFollowUpIdentifierKey
+ __AKSimpleProfileContextIdentifierKey
+ __AKSimpleProfileContextImageIDKey
+ __AKSimpleProfileContextProfileNameKey
+ __AKSimpleProfileDSIDKey
+ __AKSimpleProfileImageIDKey
+ __AKSimpleProfileImageResponseKeyDescription
+ __AKSimpleProfileImageResponseKeyGroupTitle
+ __AKSimpleProfileImageResponseKeyImageID
+ __AKSimpleProfileImageResponseKeyImageURL
+ __AKSimpleProfileImageResponseKeyImages
+ __AKSimpleProfileImageResponseKeyProfileImages
+ __AKSimpleProfileImageURLKey
+ __AKSimpleProfileNameKey
+ __AKSimpleProfileSponsorAltDSIDKey
+ __AKSimpleProfileSponsorDSIDKey
+ __OBJC_$_CLASS_METHODS_AKOSEligibilityManager
+ __OBJC_$_CLASS_METHODS_AKSimpleProfileContext
+ __OBJC_$_CLASS_METHODS_AKSimpleProfileContextCreate
+ __OBJC_$_CLASS_METHODS_AKSimpleProfileContextEdit
+ __OBJC_$_CLASS_METHODS_AKSimpleProfileContextUpgrade
+ __OBJC_$_CLASS_PROP_LIST_AKSimpleProfileContext
+ __OBJC_$_INSTANCE_METHODS_AKConfiguration(OSEligibility)
+ __OBJC_$_INSTANCE_METHODS_AKOSEligibilityManager
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileContext
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileContextCreate
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileContextDelete
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileContextEdit
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileContextUpgrade
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileImageResponseGroup
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileImageResponseImageMetadata
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileImagesResponse
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileManager
+ __OBJC_$_INSTANCE_METHODS_AKSimpleProfileModel
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileContext
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileContextCreate
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileContextEdit
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileContextUpgrade
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileImageResponseGroup
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileImageResponseImageMetadata
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileImagesResponse
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileManager
+ __OBJC_$_INSTANCE_VARIABLES_AKSimpleProfileModel
+ __OBJC_$_PROP_LIST_AKSimpleProfileContext
+ __OBJC_$_PROP_LIST_AKSimpleProfileContextCreate
+ __OBJC_$_PROP_LIST_AKSimpleProfileContextEdit
+ __OBJC_$_PROP_LIST_AKSimpleProfileContextUpgrade
+ __OBJC_$_PROP_LIST_AKSimpleProfileImageResponseGroup
+ __OBJC_$_PROP_LIST_AKSimpleProfileImageResponseImageMetadata
+ __OBJC_$_PROP_LIST_AKSimpleProfileImagesResponse
+ __OBJC_$_PROP_LIST_AKSimpleProfileManager
+ __OBJC_$_PROP_LIST_AKSimpleProfileModel
+ __OBJC_CLASS_PROTOCOLS_$_AKSimpleProfileContext
+ __OBJC_CLASS_RO_$_AKOSEligibilityManager
+ __OBJC_CLASS_RO_$_AKSimpleProfileContext
+ __OBJC_CLASS_RO_$_AKSimpleProfileContextCreate
+ __OBJC_CLASS_RO_$_AKSimpleProfileContextDelete
+ __OBJC_CLASS_RO_$_AKSimpleProfileContextEdit
+ __OBJC_CLASS_RO_$_AKSimpleProfileContextUpgrade
+ __OBJC_CLASS_RO_$_AKSimpleProfileImageResponseGroup
+ __OBJC_CLASS_RO_$_AKSimpleProfileImageResponseImageMetadata
+ __OBJC_CLASS_RO_$_AKSimpleProfileImagesResponse
+ __OBJC_CLASS_RO_$_AKSimpleProfileManager
+ __OBJC_CLASS_RO_$_AKSimpleProfileModel
+ __OBJC_METACLASS_RO_$_AKOSEligibilityManager
+ __OBJC_METACLASS_RO_$_AKSimpleProfileContext
+ __OBJC_METACLASS_RO_$_AKSimpleProfileContextCreate
+ __OBJC_METACLASS_RO_$_AKSimpleProfileContextDelete
+ __OBJC_METACLASS_RO_$_AKSimpleProfileContextEdit
+ __OBJC_METACLASS_RO_$_AKSimpleProfileContextUpgrade
+ __OBJC_METACLASS_RO_$_AKSimpleProfileImageResponseGroup
+ __OBJC_METACLASS_RO_$_AKSimpleProfileImageResponseImageMetadata
+ __OBJC_METACLASS_RO_$_AKSimpleProfileImagesResponse
+ __OBJC_METACLASS_RO_$_AKSimpleProfileManager
+ __OBJC_METACLASS_RO_$_AKSimpleProfileModel
+ ___106-[AKAppleIDAuthenticationController upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:]_block_invoke
+ ___39+[AKOSEligibilityManager sharedManager]_block_invoke
+ ___46-[AKFeatureManager refreshServerConfiguration]_block_invoke
+ ___50-[AKSimpleProfileImagesResponse parseValue:atKey:]_block_invoke
+ ___50-[AKSimpleProfileManager _setProfiles:forAccount:]_block_invoke
+ ___50-[AKSimpleProfileManager sortedProfilesFromArray:]_block_invoke
+ ___51-[AKSimpleProfileManager simpleProfilesForAccount:]_block_invoke
+ ___54-[AKSimpleProfileImageResponseGroup parseValue:atKey:]_block_invoke
+ ___54-[AKSimpleProfileManager profileImagesWithCompletion:]_block_invoke
+ ___56-[AKSimpleProfileManager isQRCodeEnabledWithCompletion:]_block_invoke
+ ___57-[AKSimpleProfileManager profileImageURLsWithCompletion:]_block_invoke
+ ___58-[AKSimpleProfileManager profileImagesDataWithCompletion:]_block_invoke
+ ___68-[AKAccountManager matchingServiceAccountForAuthKitAccount:service:]_block_invoke
+ ___72-[AKAccountManager _shouldEnableIdentifiableTelemetryForConsentVersion:]_block_invoke
+ ___91-[AKAppleIDAuthenticationController fetchUpgradeURLForSponsor:forSimpleProfile:completion:]_block_invoke
+ ___93-[AKURLSession beginAuthenticationDataTaskWithRequest:serviceErrorHandler:completionHandler:]_block_invoke
+ ___block_descriptor_32_e11_q24?0816l
+ ___block_descriptor_32_e30_16?0"AKSimpleProfileModel"8l
+ ___block_descriptor_40_e8_32bs_e20_v24?08"NSError"16l
+ ___block_descriptor_40_e8_32bs_e28_v24?0"NSData"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e20_v24?08"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e27_v24?0"NSURL"8"NSError"16l
+ ___block_descriptor_56_e8_32bs_e30_v24?0"NSString"8"NSError"16l
+ ___block_descriptor_72_e8_32s40s48bs56bs64r_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
+ ___copy_helper_block_e8_32s40s48b56b64r
+ ___destroy_helper_block_e8_32s40s48s56s64r
+ ___os_log_helper_16_2_2_4_0_8_66
+ ___os_log_helper_16_2_3_8_64_8_0_8_0
+ ___os_log_helper_16_2_3_8_66_8_112_8_64
+ ___os_log_helper_16_3_3_8_64_8_0_4_1
+ __block_literal_global.216
+ __block_literal_global.234
+ __block_literal_global.236
+ __block_literal_global.259
+ __block_literal_global.271
+ __block_literal_global.281
+ __block_literal_global.283
+ __block_literal_global.286
+ __block_literal_global.297
+ __block_literal_global.400
+ __block_literal_global.439
+ __block_literal_global.52
+ __block_literal_global.666
+ __block_literal_global.668
+ __block_literal_global.670
+ __block_literal_global.672
+ __block_literal_global.674
+ __block_literal_global.677
+ __block_literal_global.679
+ __block_literal_global.76
+ __xpc_type_array
+ _kAKAdultAgeVerificationRequiredDomain
+ _kAKAdultAgeVerificationRequiredMiniBuddyDomain
+ _kAKGuardianAgeVerificationRequiredDomain
+ _kAKGuardianAgeVerificationRequiredMiniBuddyDomain
+ _kAKShouldFakeOSEligibility
+ _kAKTeenAttachedToFamilyRequiredDomain
+ _kAKU18RestrictionRequiredDomain
+ _kAKUnverifiedAdultRestrictionRequiredDomain
+ _objc_moveWeak
+ _objc_msgSend$_domainForString:
+ _objc_msgSend$_handleSaveResult:version:error:
+ _objc_msgSend$_isEligibleForDomain:
+ _objc_msgSend$_isEnabledForDomain:
+ _objc_msgSend$_minimumConsentVersionForIdentifiableTelemetry
+ _objc_msgSend$_setConsentVersionProperty:forAccount:error:
+ _objc_msgSend$_shouldEnableIdentifiableTelemetryForConsentVersion:
+ _objc_msgSend$_shouldSendSigningHeadersForServerUI
+ _objc_msgSend$_stringForDomain:
+ _objc_msgSend$_stringFromXPCArray:logPrefix:
+ _objc_msgSend$_validateConsentVersion:error:
+ _objc_msgSend$account:isSponsorForProfile:
+ _objc_msgSend$ak_addJSONRequestHeader
+ _objc_msgSend$ak_addJSONResponseAcceptHeader
+ _objc_msgSend$ak_addOSEligibilityHeader
+ _objc_msgSend$ak_addOSEligibilityRegionHeader
+ _objc_msgSend$ak_addPVKToken:
+ _objc_msgSend$ak_arrayWithJSONResponseData:
+ _objc_msgSend$canCreateSimpleProfilesForAccount:
+ _objc_msgSend$configurationValueForKey:completion:
+ _objc_msgSend$decodingClasses
+ _objc_msgSend$eligibilityAnswerForDomain:
+ _objc_msgSend$eligibilityAnswerForDomain:context:status:
+ _objc_msgSend$featuresMaskValue
+ _objc_msgSend$fetchUpgradeURLForSponsor:forSimpleProfile:completion:
+ _objc_msgSend$groupTitle
+ _objc_msgSend$handleAuthenticationResponse:forRequest:forDataTask:withData:error:serviceErrorHandler:completionHandler:
+ _objc_msgSend$identifiableTelemetryAllowedForAccount:
+ _objc_msgSend$imageDescription
+ _objc_msgSend$imageGroups
+ _objc_msgSend$imageID
+ _objc_msgSend$imageURL
+ _objc_msgSend$images
+ _objc_msgSend$initWithAccountManager:urlBag:urlSession:featureManager:
+ _objc_msgSend$initWithValues:
+ _objc_msgSend$isAdultAgeVerificationRequired
+ _objc_msgSend$isConfiguredForProfileAuthentication
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$isSimpleProfilesEnabled
+ _objc_msgSend$isTeenAttachedToFamilyRequired
+ _objc_msgSend$matchingServiceAccountForAuthKitAccount:service:
+ _objc_msgSend$needsNewSimpleProfile
+ _objc_msgSend$osEligibilityConfigValueForKey:
+ _objc_msgSend$profileImagesDataWithCompletion:
+ _objc_msgSend$pvkToken
+ _objc_msgSend$refreshServerConfiguration
+ _objc_msgSend$regulatoryCountryRegions
+ _objc_msgSend$setAgeCategory:
+ _objc_msgSend$setCanCreateSimpleProfiles:
+ _objc_msgSend$setFollowUpItemIdentifier:
+ _objc_msgSend$setImageID:
+ _objc_msgSend$setProfileName:
+ _objc_msgSend$setPvkToken:
+ _objc_msgSend$setSafetyScreenSeen:
+ _objc_msgSend$setSimpleProfileContext:
+ _objc_msgSend$setTeenRequiredToConnectToFamily:
+ _objc_msgSend$set_identifier:
+ _objc_msgSend$shouldFakeOSEligibility
+ _objc_msgSend$shouldForceEnableSimpleProfilesUpgradeQR
+ _objc_msgSend$simpleProfileContext
+ _objc_msgSend$simpleProfilesForAccount:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$sortedProfilesFromArray:
+ _objc_msgSend$teenRequiredToConnectToFamily
+ _objc_msgSend$upgradeSimpleProfileWithFollowUpIdentifier:sponsorAltDSID:completion:
+ _objc_msgSend$urlForKey:completion:
+ _objc_msgSend$validObjectForKey:
+ _os_eligibility_fetch_newest_policies
+ _os_eligibility_get_domain_answer
+ _shouldEnableIdentifiableTelemetryForConsentVersion:.formatter
+ _shouldEnableIdentifiableTelemetryForConsentVersion:.onceToken
+ _xpc_array_get_count
+ _xpc_array_get_string
+ _xpc_dictionary_get_array
- -[AKAccountManager _matchingServiceAccountForAuthKitAccount:service:]
- -[AKAccountManager accountIdentifiableTelemetryForAccount:]
- -[AKAccountManager setConsentVersion:forAccount:]
- -[AKURLSession beginAuthenticationDataTaskWithRequest:completionHandler:]
- GCC_except_table107
- GCC_except_table110
- GCC_except_table111
- GCC_except_table120
- GCC_except_table121
- GCC_except_table124
- GCC_except_table161
- GCC_except_table171
- GCC_except_table176
- GCC_except_table179
- GCC_except_table187
- GCC_except_table197
- GCC_except_table200
- GCC_except_table203
- GCC_except_table204
- GCC_except_table207
- GCC_except_table208
- GCC_except_table211
- GCC_except_table218
- GCC_except_table219
- GCC_except_table246
- GCC_except_table247
- GCC_except_table248
- GCC_except_table250
- GCC_except_table252
- GCC_except_table253
- GCC_except_table254
- GCC_except_table258
- GCC_except_table280
- GCC_except_table281
- GCC_except_table299
- GCC_except_table314
- GCC_except_table315
- GCC_except_table316
- GCC_except_table317
- GCC_except_table318
- GCC_except_table319
- GCC_except_table320
- GCC_except_table321
- GCC_except_table322
- GCC_except_table323
- GCC_except_table324
- GCC_except_table352
- GCC_except_table355
- GCC_except_table56
- GCC_except_table59
- __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forAppleID:completion:]_block_invoke.369
- __105-[AKAppleIDAuthenticationController updateStateWithExternalAuthenticationResponse:forContext:completion:]_block_invoke.368
- __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.301
- __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.302
- __116-[AKAppleIDAuthenticationController _updateUserInformationWithContext:userInformation:isServerOperation:completion:]_block_invoke.305
- __60-[AKAppleIDAuthenticationController accountNamesForAltDSID:]_block_invoke.395
- __64-[AKAccountManager combinedAliasesAndReachableEmailsForAccount:]_block_invoke.201
- __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.321
- __65-[AKAppleIDAuthenticationController deviceListWithContext:error:]_block_invoke.322
- __66-[AKAppleIDServerResourceLoadDelegate _signRequestWithBAAHeaders:]_block_invoke.176
- __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.330
- __68-[AKAppleIDAuthenticationController performSilentTTRFor:completion:]_block_invoke.333
- __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.347
- __69-[AKAppleIDAuthenticationController generateLoginCodeWithCompletion:]_block_invoke.348
- __70-[AKAppleIDAuthenticationController fetchURLBagForAltDSID:completion:]_block_invoke.399
- __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.319
- __71-[AKAppleIDAuthenticationController _deviceListWithContext:completion:]_block_invoke.320
- __71-[AKAppleIDAuthenticationController fetchBAADeviceTokenWithCompletion:]_block_invoke.414
- __72-[AKAppleIDAuthenticationController _urlBagFromCache:altDSID:withError:]_block_invoke.400
- __72-[AKAppleIDAuthenticationController authenticateWithContext:completion:]_block_invoke.256
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.427
- __72-[AKAppleIDAuthenticationController fetchBirthdayForAltDSID:completion:]_block_invoke.428
- __72-[AKAppleIDAuthenticationController shieldSignInOrCreateFlowsWithError:]_block_invoke.417
- __72-[AKAppleIDAuthenticationController verifyMasterKey:context:completion:]_block_invoke.385
- __73-[AKAppleIDAuthenticationController _authenticateWithContext:completion:]_block_invoke.260
- __73-[AKAppleIDAuthenticationController deleteDeviceListCacheWithCompletion:]_block_invoke.410
- __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.310
- __73-[AKAppleIDAuthenticationController fetchAuthModeWithContext:completion:]_block_invoke.311
- __73-[AKAppleIDAuthenticationController refreshBAADeviceTokenWithCompletion:]_block_invoke.413
- __73-[AKAppleIDAuthenticationController setAppleIDWithDSID:inUse:forService:]_block_invoke.278
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.143
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.150
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.151
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.155
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.156
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke.160
- __73-[AKAppleIDServerResourceLoadDelegate signRequest:withCompletionHandler:]_block_invoke_2.161
- __74-[AKAppleIDAuthenticationController isCreateAppleIDAllowedWithCompletion:]_block_invoke.391
- __74-[AKAppleIDAuthenticationController isCreateAppleIDAllowedWithCompletion:]_block_invoke.392
- __76-[AKAppleIDAuthenticationController setAppleIDWithAltDSID:inUse:forService:]_block_invoke.272
- __76-[AKAppleIDAuthenticationController teardownFollowUpWithContext:completion:]_block_invoke.383
- __77-[AKAppleIDAuthenticationController fetchAuthorizedAppListWithContext:error:]_block_invoke.323
- __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.290
- __77-[AKAppleIDAuthenticationController getUserInformationForAltDSID:completion:]_block_invoke.291
- __77-[AKAppleIDAuthenticationController validateLoginCode:forAppleID:completion:]_block_invoke.351
- __77-[AKAppleIDAuthenticationController warmUpVerificationSessionWithCompletion:]_block_invoke.337
- __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.284
- __78-[AKAppleIDAuthenticationController getUserInformationWithContext:completion:]_block_invoke.285
- __78-[AKAppleIDAuthenticationController renewRecoveryTokenWithContext:completion:]_block_invoke.384
- __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.281
- __79-[AKAppleIDAuthenticationController fetchUserInformationForAltDSID:completion:]_block_invoke.282
- __79-[AKAppleIDAuthenticationController reportSignOutForAllAppleIDsWithCompletion:]_block_invoke.367
- __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.355
- __80-[AKAppleIDAuthenticationController performCircleRequestWithContext:completion:]_block_invoke.356
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.407
- __80-[AKAppleIDAuthenticationController performPasswordResetWithContext:completion:]_block_invoke.408
- __80-[AKAppleIDAuthenticationController reportSignOutForAppleID:service:completion:]_block_invoke.366
- __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.388
- __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.389
- __80-[AKAppleIDAuthenticationController validateVettingToken:forAltDSID:completion:]_block_invoke.390
- __81-[AKAppleIDAuthenticationController deleteDeviceListCacheWithContext:completion:]_block_invoke.409
- __82-[AKAppleIDAuthenticationController deleteAuthorizationDatabaseWithAltDSID:error:]_block_invoke.327
- __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.376
- __82-[AKAppleIDAuthenticationController getServerUILoadDelegateForAltDSID:completion:]_block_invoke.377
- __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.380
- __83-[AKAppleIDAuthenticationController getServerUILoadDelegateWithContext:completion:]_block_invoke.381
- __83-[AKAppleIDAuthenticationController synchronizeFollowUpItemsForContext:completion:]_block_invoke.382
- __84-[AKAppleIDAuthenticationController fetchGlobalConfigurationUsingPolicy:completion:]_block_invoke.406
- __86-[AKAppleIDAuthenticationContext presentLoginAlertWithError:title:message:completion:]_block_invoke.641
- __88-[AKAppleIDAuthenticationController fetchTokensWithAltDSID:tokenIdentifiers:completion:]_block_invoke.411
- __89-[AKAppleIDAuthenticationController revokeAuthorizationForApplicationWithClientID:error:]_block_invoke.336
- __90-[AKAppleIDAuthenticationController checkSecurityUpgradeEligibilityForContext:completion:]_block_invoke.343
- __90-[AKAppleIDAuthenticationController forceURLBagUpdateForAltDSID:urlSwitchData:completion:]_block_invoke.403
- __90-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:completion:]_block_invoke.365
- __90-[AKAppleIDAuthenticationController persistRecoveryKeyWithContext:authContext:completion:]_block_invoke.387
- __92-[AKAppleIDAuthenticationController configurationInfoWithIdentifiers:forAltDSID:completion:]_block_invoke.342
- __94-[AKAppleIDAuthenticationController setConfigurationInfo:forIdentifier:forAltDSID:completion:]_block_invoke.341
- __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.361
- __97-[AKAppleIDAuthenticationController performCheckInForAccountWithAltDSID:event:reason:completion:]_block_invoke.362
- __98-[AKAppleIDAuthenticationController deleteTokensFromCacheWithAltDSID:tokenIdentifiers:completion:]_block_invoke.412
- __OBJC_$_INSTANCE_METHODS_AKConfiguration
- __OBJC_$_PROP_LIST_AKConfiguration
- ___69-[AKAccountManager _matchingServiceAccountForAuthKitAccount:service:]_block_invoke
- ___73-[AKURLSession beginAuthenticationDataTaskWithRequest:completionHandler:]_block_invoke
- ___block_descriptor_64_e8_32s40s48bs56r_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
- __block_literal_global.228
- __block_literal_global.230
- __block_literal_global.240
- __block_literal_global.265
- __block_literal_global.275
- __block_literal_global.277
- __block_literal_global.279
- __block_literal_global.280
- __block_literal_global.394
- __block_literal_global.421
- __block_literal_global.645
- __block_literal_global.647
- __block_literal_global.649
- __block_literal_global.651
- __block_literal_global.653
- __block_literal_global.656
- __block_literal_global.658
- _objc_msgSend$_matchingServiceAccountForAuthKitAccount:service:
- _objc_msgSend$accountIdentifiableTelemetryForAccount:
- _objc_msgSend$accountImprovementOptInForAccount:

```
