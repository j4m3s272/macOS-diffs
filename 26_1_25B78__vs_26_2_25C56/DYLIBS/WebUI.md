## WebUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/WebUI.framework/Versions/A/WebUI`

```diff

-622.2.11.11.9
-  __TEXT.__text: 0x114b8
-  __TEXT.__auth_stubs: 0x5b0
-  __TEXT.__objc_methlist: 0x1070
-  __TEXT.__const: 0x40
-  __TEXT.__gcc_except_tab: 0x624
-  __TEXT.__cstring: 0x1237
-  __TEXT.__oslogstring: 0x2a6
-  __TEXT.__ustring: 0x6a0
-  __TEXT.__unwind_info: 0x510
+623.1.14.11.9
+  __TEXT.__text: 0x11edc
+  __TEXT.__auth_stubs: 0x650
+  __TEXT.__objc_methlist: 0x10e0
+  __TEXT.__const: 0x9a
+  __TEXT.__gcc_except_tab: 0x5b4
+  __TEXT.__cstring: 0x13ea
+  __TEXT.__oslogstring: 0x2ed
+  __TEXT.__ustring: 0x8d2
+  __TEXT.__constg_swiftt: 0x60
+  __TEXT.__swift5_typeref: 0x2b
+  __TEXT.__swift5_reflstr: 0x14
+  __TEXT.__swift5_fieldmd: 0x1c
+  __TEXT.__swift5_types: 0x4
+  __TEXT.__unwind_info: 0x550
   __TEXT.__objc_classname: 0x1d1
-  __TEXT.__objc_methname: 0x5c29
-  __TEXT.__objc_methtype: 0xf46
-  __TEXT.__objc_stubs: 0x3380
-  __DATA_CONST.__got: 0x328
-  __DATA_CONST.__const: 0xc40
-  __DATA_CONST.__objc_classlist: 0x70
+  __TEXT.__objc_methname: 0x5e81
+  __TEXT.__objc_methtype: 0xfea
+  __TEXT.__objc_stubs: 0x3520
+  __DATA_CONST.__got: 0x340
+  __DATA_CONST.__const: 0xd08
+  __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1258
+  __DATA_CONST.__objc_selrefs: 0x12b8
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x2e8
-  __AUTH_CONST.__const: 0x1a0
-  __AUTH_CONST.__cfstring: 0xc60
-  __AUTH_CONST.__objc_const: 0x1848
+  __AUTH_CONST.__auth_got: 0x338
+  __AUTH_CONST.__const: 0x180
+  __AUTH_CONST.__cfstring: 0xd40
+  __AUTH_CONST.__objc_const: 0x1930
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH.__objc_data: 0x50
-  __DATA.__objc_ivar: 0xe8
-  __DATA.__data: 0x250
-  __DATA.__bss: 0x68
+  __AUTH.__objc_data: 0x128
+  __AUTH.__data: 0x28
+  __DATA.__objc_ivar: 0xf0
+  __DATA.__data: 0x258
+  __DATA.__bss: 0x58
   __DATA_DIRTY.__objc_data: 0x410
-  __DATA_DIRTY.__bss: 0x40
+  __DATA_DIRTY.__bss: 0x30
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 19BDC717-7922-39F0-9BF4-B4638B209434
-  Functions: 360
-  Symbols:   1312
+  - /usr/lib/swift/libswiftAccelerate.dylib
+  - /usr/lib/swift/libswiftCompression.dylib
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreLocation.dylib
+  - /usr/lib/swift/libswiftCoreMIDI.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftIntents.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftOSLog.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: 97AE7F40-80EF-3E8D-86B6-1D6EE9971C94
+  Functions: 383
+  Symbols:   1384
   CStrings:  0
 
Symbols:
+ +[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]
+ -[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]
+ -[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]
+ -[WBUFormDataController _webView:saveUsernameAndPasswordForURL:formType:formUniqueID:inFrame:username:password:isGeneratedPassword:confirmOverwritingCurrentPassword:inContext:submissionHandler:]
+ -[WBUFormDataController performAutoSaveOfGeneratedPasswordInPasswordsAppForForm:user:password:atURL:fromWebView:inContext:lastFormMetadata:lastGeneratedPassword:completionHandler:]
+ -[WBUFormDataController promptToEnterManualUsernameToSaveAutoFillForNewPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]
+ -[WBUFormDataController showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:allowNeverForThisWebsiteButton:completionHandler:]
+ -[WBUFormDataController showPasswordWarningIfNecessaryForAccount:inProtectionSpace:warning:fromWebView:]
+ -[WBUFormDataController showPasswordWarningIfNecessaryForAccount:inProtectionSpace:warning:fromWebView:].cold.1
+ -[WBUFormDataController silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:]
+ -[WBUHistory initWithDatabaseID:]
+ GCC_except_table102
+ GCC_except_table114
+ GCC_except_table135
+ GCC_except_table141
+ GCC_except_table142
+ GCC_except_table143
+ GCC_except_table15
+ GCC_except_table155
+ GCC_except_table3
+ GCC_except_table50
+ GCC_except_table69
+ GCC_except_table81
+ GCC_except_table94
+ GCC_except_table98
+ OBJC_IVAR_$_WBUFormDataController._informationForGeneratedPasswordAutoSave
+ OBJC_IVAR_$_WBUFormDataController._keychainCoordinator
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_WBSSavedAccountKeychainCoordinator
+ _OBJC_CLASS_$_WBUFormDataGeneratedPasswordAutoSaveInformation
+ _OBJC_METACLASS_$_WBUFormDataGeneratedPasswordAutoSaveInformation
+ _OUTLINED_FUNCTION_1
+ _WBSOSLogAutoFill
+ _WBSOSLogKeychain
+ __161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke.288
+ __161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke_2.289
+ __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.361
+ __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.366
+ __DATA_WBUFormDataGeneratedPasswordAutoSaveInformation
+ __INSTANCE_METHODS_WBUFormDataGeneratedPasswordAutoSaveInformation
+ __IVARS_WBUFormDataGeneratedPasswordAutoSaveInformation
+ __METACLASS_DATA_WBUFormDataGeneratedPasswordAutoSaveInformation
+ __PROPERTIES_WBUFormDataGeneratedPasswordAutoSaveInformation
+ ___102-[WBUFormDataController silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:]_block_invoke
+ ___104-[WBUFormDataController showPasswordWarningIfNecessaryForAccount:inProtectionSpace:warning:fromWebView:]_block_invoke
+ ___143-[WBUFormDataController promptToEnterManualUsernameToSaveAutoFillForNewPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke
+ ___143-[WBUFormDataController promptToEnterManualUsernameToSaveAutoFillForNewPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke_2
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_2
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_3
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_4
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_5
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_6
+ ___145-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:]_block_invoke_7
+ ___161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke
+ ___161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke_2
+ ___161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke_3
+ ___161-[WBUFormDataController _handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:]_block_invoke_4
+ ___180-[WBUFormDataController performAutoSaveOfGeneratedPasswordInPasswordsAppForForm:user:password:atURL:fromWebView:inContext:lastFormMetadata:lastGeneratedPassword:completionHandler:]_block_invoke
+ ___180-[WBUFormDataController performAutoSaveOfGeneratedPasswordInPasswordsAppForForm:user:password:atURL:fromWebView:inContext:lastFormMetadata:lastGeneratedPassword:completionHandler:]_block_invoke_2
+ ___180-[WBUFormDataController performAutoSaveOfGeneratedPasswordInPasswordsAppForForm:user:password:atURL:fromWebView:inContext:lastFormMetadata:lastGeneratedPassword:completionHandler:]_block_invoke_3
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_2
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_3
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_4
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_5
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_6
+ ___214+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:]_block_invoke_7
+ ___285-[WBUFormDataController showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:allowNeverForThisWebsiteButton:completionHandler:]_block_invoke
+ ___73-[WBUFormDataController addressBookMatchesForProperty:key:label:contact:]_block_invoke_2
+ ___block_descriptor_32_e51_v32?0"NSURLProtectionSpace"8"NSDictionary"16^B24l
+ ___block_descriptor_40_e8_32s_e25_v16?0"WBSSavedAccount"8ls32l8
+ ___block_descriptor_40_e8_32s_e42_v32?0"NSString"8"NSURLCredential"16^B24ls32l8
+ ___block_descriptor_48_e8_32s40s_e53_q24?0"WBSAddressBookMatch"8"WBSAddressBookMatch"16ls32l8s40l8
+ ___block_descriptor_64_e8_32s40s48s56bs_e25_v16?0"WBSSavedAccount"8ls32l8s40l8s48l8s56l8
+ ___block_descriptor_72_e8_32s40s48s56w64w_e28_v16?0"WBSPasswordWarning"8lw56l8w64l8s32l8s40l8s48l8
+ ___block_descriptor_80_e8_32s40s48s56s64w72w_e25_v16?0"WBSSavedAccount"8ls32l8s40l8w64l8w72l8s48l8s56l8
+ ___block_descriptor_80_e8_32s40s48s56s64w72w_e5_v8?0lw64l8w72l8s32l8s40l8s48l8s56l8
+ ___block_descriptor_81_e8_32s40s48s56s64s72bs_e18_v16?0"NSString"8ls32l8s40l8s48l8s56l8s64l8s72l8
+ ___block_descriptor_88_e8_32s40s48s56s64s72w80w_e8_v12?0B8ls32l8s40l8s48l8w72l8w80l8s56l8s64l8
+ ___block_descriptor_96_e8_32s40s48s56s64s72s80s88bs_e8_v12?0B8ls32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8
+ ___block_descriptor_97_e8_32s40s48s56s64s72s80s88bs_e18_v16?0"NSString"8ls32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8
+ ___swift_reflection_version
+ __block_literal_global.142
+ __block_literal_global.270
+ __block_literal_global.277
+ __block_literal_global.357
+ __block_literal_global.579
+ __block_literal_global.600
+ __swift_FORCE_LOAD_$_swiftAccelerate
+ __swift_FORCE_LOAD_$_swiftAccelerate_$_WebUI
+ __swift_FORCE_LOAD_$_swiftCompression
+ __swift_FORCE_LOAD_$_swiftCompression_$_WebUI
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_WebUI
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_WebUI
+ __swift_FORCE_LOAD_$_swiftCoreLocation
+ __swift_FORCE_LOAD_$_swiftCoreLocation_$_WebUI
+ __swift_FORCE_LOAD_$_swiftCoreMIDI
+ __swift_FORCE_LOAD_$_swiftCoreMIDI_$_WebUI
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_WebUI
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_WebUI
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_WebUI
+ __swift_FORCE_LOAD_$_swiftIntents
+ __swift_FORCE_LOAD_$_swiftIntents_$_WebUI
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_WebUI
+ __swift_FORCE_LOAD_$_swiftOSLog
+ __swift_FORCE_LOAD_$_swiftOSLog_$_WebUI
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_WebUI
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_WebUI
+ __swift_FORCE_LOAD_$_swiftUIKit
+ __swift_FORCE_LOAD_$_swiftUIKit_$_WebUI
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_WebUI
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_WebUI
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_WebUI
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_WebUI
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_WebUI
+ __swift_stdlib_reportUnimplementedInitializer
+ _objc_allocWithZone
+ _objc_msgSend$_handleSavingAutoFillCredentialsAfterManuallyEnteringUsername:newPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:
+ _objc_msgSend$_saveUser:password:isGeneratedPassword:forURL:inContext:formType:formUniqueID:promptingPolicy:webView:completionHandler:
+ _objc_msgSend$_updatePasswordOfPreviouslySavedAccount:withPasswordEditedByUser:
+ _objc_msgSend$_webView:saveUsernameAndPasswordForURL:formType:formUniqueID:inFrame:username:password:isGeneratedPassword:confirmOverwritingCurrentPassword:inContext:submissionHandler:
+ _objc_msgSend$allPasswordCredentials
+ _objc_msgSend$compare:
+ _objc_msgSend$databaseID
+ _objc_msgSend$distantPast
+ _objc_msgSend$hasProtectionSpace:
+ _objc_msgSend$identiferToLastUsedDateMapForContact:
+ _objc_msgSend$initWithPasswordsAppAccount:
+ _objc_msgSend$isCredentialProviderPasswordSavingEnabled
+ _objc_msgSend$isPasswordsAppInstalled
+ _objc_msgSend$isPasswordsAppSave
+ _objc_msgSend$passwordsAppAccount
+ _objc_msgSend$performAutoSaveOfGeneratedPasswordInPasswordsAppForForm:user:password:atURL:fromWebView:inContext:lastFormMetadata:lastGeneratedPassword:completionHandler:
+ _objc_msgSend$promptToEnterManualUsernameToSaveAutoFillForNewPassword:atURL:inContext:isGeneratedPassword:webView:completionHandler:
+ _objc_msgSend$showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:promptType:completionHandler:
+ _objc_msgSend$showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:allowNeverForThisWebsiteButton:completionHandler:
+ _objc_msgSend$showPasswordWarningIfNecessaryForAccount:inProtectionSpace:warning:fromWebView:
+ _objc_msgSend$silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_opt_self
+ _objc_retainAutoreleasedReturnValue
+ _swift_bridgeObjectRelease
+ _swift_isaMask
+ _swift_lookUpClassMethod
+ _symbolic So15WBSSavedAccountCSg
+ _symbolic So8NSObjectC
+ _symbolic _____ 5WebUI47WBUFormDataGeneratedPasswordAutoSaveInformationC
+ _titleTextForChangingAPassword
- +[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]
- +[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:makeFirstButtonSuggestedAction:completionHandler:]
- -[WBUFeatureManager isCloudKitBookmarksAvailable]
- -[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]
- -[WBUFormDataController _showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:completionHandler:]
- -[WBUFormDataController _silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:]
- -[WBUFormDataController _webView:saveUsernameAndPasswordForURL:formType:inFrame:username:password:isGeneratedPassword:confirmOverwritingCurrentPassword:inContext:submissionHandler:]
- -[WBUHistory init]
- GCC_except_table101
- GCC_except_table106
- GCC_except_table129
- GCC_except_table138
- GCC_except_table139
- GCC_except_table140
- GCC_except_table149
- GCC_except_table18
- GCC_except_table49
- GCC_except_table6
- GCC_except_table68
- GCC_except_table80
- GCC_except_table93
- GCC_except_table97
- WBS_LOG_CHANNEL_PREFIXAutoFill.cold.1
- WBS_LOG_CHANNEL_PREFIXAutoFill.log
- WBS_LOG_CHANNEL_PREFIXAutoFill.onceToken
- WBS_LOG_CHANNEL_PREFIXKeychain.cold.1
- WBS_LOG_CHANNEL_PREFIXKeychain.log
- WBS_LOG_CHANNEL_PREFIXKeychain.onceToken
- _WBS_LOG_CHANNEL_PREFIXAutoFill
- _WBS_LOG_CHANNEL_PREFIXKeychain
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.281
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.283
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.282
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.284
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_3.285
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_4.286
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.342
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.354
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke_2.357
- ___103-[WBUFormDataController _silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:]_block_invoke
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_10
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_3
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_4
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_5
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_6
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_7
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_8
- ___132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_9
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_2
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_3
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_4
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_5
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_6
- ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_7
- ___255-[WBUFormDataController _showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:completionHandler:]_block_invoke
- ___96-[WBUFormDataController _updateCredentialsWithGeneratedPasswordForForm:inWebView:frame:context:]_block_invoke_2
- ___96-[WBUFormDataController _updateCredentialsWithGeneratedPasswordForForm:inWebView:frame:context:]_block_invoke_3
- ___WBS_LOG_CHANNEL_PREFIXAutoFill_block_invoke
- ___WBS_LOG_CHANNEL_PREFIXKeychain_block_invoke
- ___block_descriptor_113_e8_32s40s48s56s64s72s80s88s96s104bs_e18_v16?0"NSString"8ls32l8s40l8s48l8s56l8s64l8s72l8s104l8s80l8s88l8s96l8
- ___block_descriptor_40_e8_32s_e51_v32?0"NSURLProtectionSpace"8"NSDictionary"16^B24ls32l8
- ___block_descriptor_48_e8_32s40s_e42_v32?0"NSString"8"NSURLCredential"16^B24ls32l8s40l8
- ___block_descriptor_56_e8_32s40s48s_e25_v16?0"WBSSavedAccount"8ls32l8s40l8s48l8
- ___block_descriptor_56_e8_32s40s48w_e25_v16?0"WBSSavedAccount"8ls32l8s40l8w48l8
- ___block_descriptor_56_e8_32s40s48w_e28_v16?0"WBSPasswordWarning"8lw48l8s32l8s40l8
- ___block_descriptor_64_e8_32s40s48s56w_e5_v8?0lw56l8s32l8s40l8s48l8
- ___block_descriptor_80_e8_32s40s48s56s64s72w_e8_v12?0B8ls32l8s40l8s48l8w72l8s56l8s64l8
- ___block_descriptor_88_e8_32s40s48s56s64bs72bs80r_e8_v12?0B8ls64l8r80l8s32l8s40l8s48l8s56l8s72l8
- ___block_descriptor_88_e8_32s40s48s56s64s72s80r_e8_v12?0B8lr80l8s32l8s40l8s48l8s56l8s64l8s72l8
- ___block_descriptor_97_e8_32s40s48s56s64s72s80s88bs_e18_v16?0"NSString"8ls32l8s40l8s48l8s88l8s56l8s64l8s72l8s80l8
- __block_literal_global.265
- __block_literal_global.272
- __block_literal_global.338
- __block_literal_global.549
- __block_literal_global.570
- __block_literal_global.7
- _objc_msgSend$_saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:
- _objc_msgSend$_showPasswordPromptForWebView:formType:username:host:hasCredentialForCurrentHost:existingCredentialMatchesForCurrentHost:otherSubdomainCredentialMatches:haveExistingCredentialWithSameUsernameAndDifferentPassword:completionHandler:
- _objc_msgSend$_silentlyUpdateSavedAccountsEquivalentToUserName:atURL:inContext:withPassword:
- _objc_msgSend$_webView:saveUsernameAndPasswordForURL:formType:inFrame:username:password:isGeneratedPassword:confirmOverwritingCurrentPassword:inContext:submissionHandler:
- _objc_msgSend$insertObject:atIndex:
- _objc_msgSend$preferredIdentifierForProperty:withContact:
- _objc_msgSend$safari_allSafariCredentials
- _objc_msgSend$showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:
- _objc_msgSend$showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:makeFirstButtonSuggestedAction:completionHandler:
- _os_log_create

```
