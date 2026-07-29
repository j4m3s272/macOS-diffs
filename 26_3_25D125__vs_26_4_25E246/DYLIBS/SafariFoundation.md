## SafariFoundation

> `/System/Library/PrivateFrameworks/SafariFoundation.framework/Versions/A/SafariFoundation`

```diff

-623.2.7.11.6
-  __TEXT.__text: 0x2da40
-  __TEXT.__auth_stubs: 0x8c0
-  __TEXT.__objc_methlist: 0x1e2c
-  __TEXT.__cstring: 0x2a5c
+624.1.16.11.4
+  __TEXT.__text: 0x2de60
+  __TEXT.__auth_stubs: 0x8b0
+  __TEXT.__objc_methlist: 0x1e6c
+  __TEXT.__cstring: 0x26b7
   __TEXT.__const: 0x214
-  __TEXT.__gcc_except_tab: 0x1340
+  __TEXT.__gcc_except_tab: 0x1310
   __TEXT.__oslogstring: 0x1080
   __TEXT.__dlopen_cstrs: 0x146
   __TEXT.__ustring: 0x224

   __TEXT.__swift5_capture: 0x128
   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x2c
-  __TEXT.__unwind_info: 0x1060
+  __TEXT.__unwind_info: 0x1098
   __TEXT.__eh_frame: 0x518
-  __TEXT.__objc_classname: 0x46b
-  __TEXT.__objc_methname: 0x76b5
-  __TEXT.__objc_methtype: 0xb14
-  __TEXT.__objc_stubs: 0x49c0
+  __TEXT.__objc_classname: 0x4d7
+  __TEXT.__objc_methname: 0x7962
+  __TEXT.__objc_methtype: 0xcd1
+  __TEXT.__objc_stubs: 0x4cc0
   __DATA_CONST.__got: 0x478
-  __DATA_CONST.__const: 0x4b8
+  __DATA_CONST.__const: 0x4b0
   __DATA_CONST.__objc_classlist: 0x110
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1780
+  __DATA_CONST.__objc_selrefs: 0x17b8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xa8
   __DATA_CONST.__objc_arraydata: 0x140
-  __AUTH_CONST.__auth_got: 0x478
+  __AUTH_CONST.__auth_got: 0x470
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x1780
-  __AUTH_CONST.__cfstring: 0x1c40
-  __AUTH_CONST.__objc_const: 0x30b8
+  __AUTH_CONST.__const: 0x17b0
+  __AUTH_CONST.__cfstring: 0x1ca0
+  __AUTH_CONST.__objc_const: 0x3108
   __AUTH_CONST.__objc_intobj: 0xa8
   __AUTH_CONST.__objc_arrayobj: 0x60
   __AUTH.__objc_data: 0x1f0
   __AUTH.__data: 0x78
-  __DATA.__objc_ivar: 0x1b0
+  __DATA.__objc_ivar: 0x1b8
   __DATA.__data: 0x3b8
-  __DATA.__bss: 0x98
+  __DATA.__bss: 0x90
   __DATA_DIRTY.__objc_data: 0x910
-  __DATA_DIRTY.__bss: 0x70
+  __DATA_DIRTY.__bss: 0x78
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftCoreMIDI.dylib
   - /usr/lib/swift/libswiftDispatch.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 71DDF609-FB1A-3BBF-A07D-AD8AE7C4A647
-  Functions: 1078
-  Symbols:   2574
+  UUID: C489D148-00FA-3F82-8ABA-4D47D5B70235
+  Functions: 1092
+  Symbols:   2622
   CStrings:  0
 
Symbols:
+ +[SFSafariCredentialStore _fetchPasswordCredentialIdentitiesMatchingDomains:withProxy:completion:]
+ +[SFSafariCredentialStore _isEnabledCredentialProviderAppID:enabledExtensions:]
+ -[SFAppAutoFillOneTimeCodeProvider _oneTimeCodesFromSavedAccounts:context:]
+ -[SFAppAutoFillOneTimeCodeProvider _oneTimeCodesSortedByLastedUsedDateOfSavedAccount:]
+ -[SFAutoFillFeatureManager test_overrideShouldAutoFillPasswords:]
+ -[SFAutoFillPasskey shouldRequireUserVerification]
+ -[SFSuggestedUserProvider _userNameFromSavedAccount:]
+ GCC_except_table141
+ OBJC_IVAR_$_SFAutoFillFeatureManager._overrideShouldAutoFillPasswordsValue
+ OBJC_IVAR_$_SFAutoFillFeatureManager._shouldOverrideShouldAutoFillPasswords
+ _CFPreferencesAppValueIsForced
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ __114-[SFAppAutoFillOneTimeCodeProvider currentOneTimeCodesWithAppIdentifier:website:usernameHint:fieldClassification:]_block_invoke.64
+ __128-[SFSuggestedUserProvider suggestedUsersPrioritizingExistingUsersForURL:matchingText:limitForUsersNotFromURL:completionHandler:]_block_invoke.19
+ __128-[SFSuggestedUserProvider suggestedUsersPrioritizingExistingUsersForURL:matchingText:limitForUsersNotFromURL:completionHandler:]_block_invoke_2.20
+ __145+[SFSafariCredentialStore _getAllowedActionForAppCredentialsWithAppID:websiteURL:user:password:shouldAnalyzePasswordsAppState:completionHandler:]_block_invoke.78
+ __151+[SFSafariCredentialStore _getApprovedSharedWebCredentialsEntriesSortedByHighestValueForAppWithAppID:maximumNumberOfEntriesToReturn:completionHandler:]_block_invoke.109
+ __151+[SFSafariCredentialStore _getApprovedSharedWebCredentialsEntriesSortedByHighestValueForAppWithAppID:maximumNumberOfEntriesToReturn:completionHandler:]_block_invoke.113
+ __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke.221
+ __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke_2.222
+ __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke_3.225
+ ___75-[SFAppAutoFillOneTimeCodeProvider _oneTimeCodesFromSavedAccounts:context:]_block_invoke
+ ___75-[SFAppAutoFillOneTimeCodeProvider _oneTimeCodesFromSavedAccounts:context:]_block_invoke_2
+ ___86-[SFAppAutoFillOneTimeCodeProvider _oneTimeCodesSortedByLastedUsedDateOfSavedAccount:]_block_invoke
+ ___block_descriptor_40_e8_32s_e62_"NSMutableOrderedSet"24?0"WBSPair"8"NSMutableOrderedSet"16l
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSTimer"8l
+ ___block_descriptor_48_e8_32s40s_e47_"SFSuggestedUser"16?0"WBSSavedAccountMatch"8l
+ ___block_descriptor_48_e8_32s40w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48r_e36_v16?0"WBSSavedAccountMatchResult"8l
+ ___copy_helper_block_e8_32s40w
+ ___destroy_helper_block_e8_32s40w
+ __block_literal_global.101
+ __block_literal_global.122
+ __block_literal_global.135
+ __block_literal_global.139
+ __block_literal_global.213
+ __block_literal_global.215
+ __block_literal_global.217
+ __block_literal_global.227
+ __block_literal_global.229
+ __block_literal_global.91
+ _objc_msgSend$_fetchPasswordCredentialIdentitiesMatchingDomains:withProxy:completion:
+ _objc_msgSend$_isEnabledCredentialProviderAppID:enabledExtensions:
+ _objc_msgSend$_oneTimeCodesFromSavedAccounts:context:
+ _objc_msgSend$_oneTimeCodesSortedByLastedUsedDateOfSavedAccount:
+ _objc_msgSend$_userNameFromSavedAccount:
+ _objc_msgSend$deleteRecoveryKeyForVolumeID:serialNumber:completion:
+ _objc_msgSend$deviceModel
+ _objc_msgSend$deviceVariant
+ _objc_msgSend$init
+ _objc_msgSend$initWithVolumeID:serialNumber:recoveryKey:displayName:
+ _objc_msgSend$initWithVolumeID:serialNumber:recoveryKey:displayName:creationDate:
+ _objc_msgSend$isSavedInPasswordsApp
+ _objc_msgSend$isSharedInGroup
+ _objc_msgSend$localizedStringWithFormat:
+ _objc_msgSend$mainBundle
+ _objc_msgSend$recoveryKey
+ _objc_msgSend$recoveryKeyForVolumeID:serialNumber:completion:
+ _objc_msgSend$recoveryKeysForSerialNumber:completion:
+ _objc_msgSend$safari_isSafariFamilyApplicationBundle
+ _objc_msgSend$safari_safariApplicationPlatformBundleIdentifier
+ _objc_msgSend$saveRecoveryKeyWithRequest:completion:
+ _objc_msgSend$serialNumber
+ _objc_msgSend$setDeviceModel:
+ _objc_msgSend$setDeviceVariant:
+ _objc_msgSend$setIsSavedInPasswordsApp:
+ _objc_msgSend$setIsSharedInGroup:
+ _objc_msgSend$shouldRequireUserVerification
+ _objc_msgSend$volumeID
- +[SFSafariCredentialStore isAppEligibleForSavingPasswords:isEnabledAsCredentialProvider:]
- -[SFAppAutoFillOneTimeCodeProvider _sortedOneTimeCodesFromSavedAccounts:context:]
- GCC_except_table140
- __114-[SFAppAutoFillOneTimeCodeProvider currentOneTimeCodesWithAppIdentifier:website:usernameHint:fieldClassification:]_block_invoke.63
- __128-[SFSuggestedUserProvider suggestedUsersPrioritizingExistingUsersForURL:matchingText:limitForUsersNotFromURL:completionHandler:]_block_invoke.21
- __128-[SFSuggestedUserProvider suggestedUsersPrioritizingExistingUsersForURL:matchingText:limitForUsersNotFromURL:completionHandler:]_block_invoke_2.22
- __145+[SFSafariCredentialStore _getAllowedActionForAppCredentialsWithAppID:websiteURL:user:password:shouldAnalyzePasswordsAppState:completionHandler:]_block_invoke.72
- __151+[SFSafariCredentialStore _getApprovedSharedWebCredentialsEntriesSortedByHighestValueForAppWithAppID:maximumNumberOfEntriesToReturn:completionHandler:]_block_invoke.106
- __151+[SFSafariCredentialStore _getApprovedSharedWebCredentialsEntriesSortedByHighestValueForAppWithAppID:maximumNumberOfEntriesToReturn:completionHandler:]_block_invoke.110
- __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke.218
- __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke_2.219
- __153+[SFSafariCredentialStore getOneTimeCodeCredentialsForAppWithAppID:externallyVerifiedAndApprovedSharedWebCredentialDomains:websiteURL:completionHandler:]_block_invoke_3.222
- __81-[SFAppAutoFillOneTimeCodeProvider _sortedOneTimeCodesFromSavedAccounts:context:]_block_invoke.138
- ___61-[SFAppAutoFillOneTimeCodeProvider consumeCurrentOneTimeCode]_block_invoke_2
- ___81-[SFAppAutoFillOneTimeCodeProvider _sortedOneTimeCodesFromSavedAccounts:context:]_block_invoke
- ___81-[SFAppAutoFillOneTimeCodeProvider _sortedOneTimeCodesFromSavedAccounts:context:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e17_v16?0"NSTimer"8l
- ___block_descriptor_40_e8_32s_e47_"SFSuggestedUser"16?0"WBSSavedAccountMatch"8l
- ___block_descriptor_40_e8_32s_e48_"NSMutableSet"24?0"WBSPair"8"NSMutableSet"16l
- ___block_descriptor_40_e8_32s_e48_v32?0"NSNumber"8"SFAutoFillOneTimeCode"16^B24l
- __block_literal_global.119
- __block_literal_global.126
- __block_literal_global.140
- __block_literal_global.210
- __block_literal_global.212
- __block_literal_global.214
- __block_literal_global.221
- __block_literal_global.226
- __block_literal_global.94
- __block_literal_global.98
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_SafariFoundation
- _objc_msgSend$_sortedOneTimeCodesFromSavedAccounts:context:
- _objc_msgSend$enumerateKeysAndObjectsUsingBlock:
- _objc_msgSend$isAppEligibleForSavingPasswords:isEnabledAsCredentialProvider:
- _objc_msgSend$objectIsForcedForKey:
- _objc_retainAutoreleaseReturnValue

```
