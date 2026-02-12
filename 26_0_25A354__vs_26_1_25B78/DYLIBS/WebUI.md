## WebUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/WebUI.framework/Versions/A/WebUI`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0x10938
-  __TEXT.__auth_stubs: 0x590
-  __TEXT.__objc_methlist: 0x1018
+622.2.11.11.9
+  __TEXT.__text: 0x114b8
+  __TEXT.__auth_stubs: 0x5b0
+  __TEXT.__objc_methlist: 0x1070
   __TEXT.__const: 0x40
-  __TEXT.__gcc_except_tab: 0x598
+  __TEXT.__gcc_except_tab: 0x624
   __TEXT.__cstring: 0x1237
-  __TEXT.__oslogstring: 0x2cd
+  __TEXT.__oslogstring: 0x2a6
   __TEXT.__ustring: 0x6a0
-  __TEXT.__unwind_info: 0x4b8
-  __TEXT.__objc_classname: 0x1b9
-  __TEXT.__objc_methname: 0x5a51
-  __TEXT.__objc_methtype: 0xede
-  __TEXT.__objc_stubs: 0x33e0
-  __DATA_CONST.__got: 0x320
-  __DATA_CONST.__const: 0xbc8
-  __DATA_CONST.__objc_classlist: 0x68
+  __TEXT.__unwind_info: 0x510
+  __TEXT.__objc_classname: 0x1d1
+  __TEXT.__objc_methname: 0x5c29
+  __TEXT.__objc_methtype: 0xf46
+  __TEXT.__objc_stubs: 0x3380
+  __DATA_CONST.__got: 0x328
+  __DATA_CONST.__const: 0xc40
+  __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1268
-  __DATA_CONST.__objc_superrefs: 0x50
+  __DATA_CONST.__objc_selrefs: 0x1258
+  __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x20
-  __AUTH_CONST.__auth_got: 0x2d8
-  __AUTH_CONST.__const: 0x140
+  __AUTH_CONST.__auth_got: 0x2e8
+  __AUTH_CONST.__const: 0x1a0
   __AUTH_CONST.__cfstring: 0xc60
-  __AUTH_CONST.__objc_const: 0x1718
+  __AUTH_CONST.__objc_const: 0x1848
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_arrayobj: 0x60
-  __DATA.__objc_ivar: 0xdc
+  __AUTH.__objc_data: 0x50
+  __DATA.__objc_ivar: 0xe8
   __DATA.__data: 0x250
-  __DATA.__bss: 0x78
+  __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0x410
-  __DATA_DIRTY.__bss: 0x30
+  __DATA_DIRTY.__bss: 0x40
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 5E2734F2-A2D2-3B09-A129-B3521D9A26A7
-  Functions: 345
-  Symbols:   1276
+  UUID: 19BDC717-7922-39F0-9BF4-B4638B209434
+  Functions: 360
+  Symbols:   1312
   CStrings:  0
 
Symbols:
+ +[WBUFormAutoFillPrompt showAutoFillPromptForAppleCashLowBalanceInWebView:title:message:chooseDifferentCardButtonTitle:addMoneyButtonTitle:completionHandler:]
+ +[WBUGeneratedPasswordCredentialUpdateRequest requestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:]
+ -[WBUAlertController dealloc]
+ -[WBUAlertController deallocationHandler]
+ -[WBUAlertController setDeallocationHandler:]
+ -[WBUGeneratedPasswordCredentialUpdateRequest _initRequestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:]
+ -[WBUGeneratedPasswordCredentialUpdateRequest associatedDomainsManager]
+ -[WBUGeneratedPasswordCredentialUpdateRequest savedAccountContext]
+ -[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]
+ -[WBUSheetAlertController .cxx_destruct]
+ -[WBUSheetAlertController _setUpAlert]
+ -[WBUSheetAlertController initWithAlert:automaticallyDismiss:completionHandler:]
+ -[WBUSheetAlertController tableView:cellForRowAtIndexPath:]
+ -[WBUSheetAlertController tableView:didSelectRowAtIndexPath:]
+ -[WBUSheetAlertController tableView:numberOfRowsInSection:]
+ GCC_except_table101
+ GCC_except_table106
+ GCC_except_table129
+ GCC_except_table132
+ GCC_except_table138
+ GCC_except_table139
+ GCC_except_table140
+ GCC_except_table149
+ GCC_except_table17
+ GCC_except_table18
+ GCC_except_table4
+ GCC_except_table5
+ GCC_except_table6
+ GCC_except_table80
+ GCC_except_table93
+ GCC_except_table97
+ OBJC_IVAR_$_WBUAlertController._deallocationHandler
+ OBJC_IVAR_$_WBUGeneratedPasswordCredentialUpdateRequest._associatedDomainsManager
+ OBJC_IVAR_$_WBUGeneratedPasswordCredentialUpdateRequest._savedAccountContext
+ OBJC_IVAR_$_WBUSheetAlertController._alert
+ OBJC_IVAR_$_WBUSheetAlertController._automaticallyDismiss
+ OBJC_IVAR_$_WBUSheetAlertController._handler
+ OBJC_IVAR_$_WBUSheetAlertController._tableView
+ _OBJC_CLASS_$_WBUSheetAlertController
+ _OBJC_METACLASS_$_WBUSheetAlertController
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.281
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.283
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.282
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.284
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_3.285
+ __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_4.286
+ __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.342
+ __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.354
+ __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke_2.357
+ __OBJC_$_INSTANCE_METHODS_WBUSheetAlertController
+ __OBJC_$_INSTANCE_VARIABLES_WBUSheetAlertController
+ __OBJC_$_PROP_LIST_WBUSheetAlertController
+ __OBJC_CLASS_PROTOCOLS_$_WBUSheetAlertController
+ __OBJC_CLASS_RO_$_WBUSheetAlertController
+ __OBJC_METACLASS_RO_$_WBUSheetAlertController
+ __WBSRunOnceImpl
+ ___144-[WBUFormDataController _webView:saveCredentialsForURL:formSubmission:formWithMetadata:fromFrame:username:password:inContext:submissionHandler:]_block_invoke_5
+ ___147-[WBUFormAutoFillPrompt showAutoFillPromptForUsernameInWebView:url:title:message:suggestedUsername:password:isGeneratedPassword:completionHandler:]_block_invoke_5
+ ___147-[WBUFormAutoFillPrompt showAutoFillPromptForUsernameInWebView:url:title:message:suggestedUsername:password:isGeneratedPassword:completionHandler:]_block_invoke_6
+ ___158+[WBUFormAutoFillPrompt showAutoFillPromptForAppleCashLowBalanceInWebView:title:message:chooseDifferentCardButtonTitle:addMoneyButtonTitle:completionHandler:]_block_invoke
+ ___158+[WBUFormAutoFillPrompt showAutoFillPromptForAppleCashLowBalanceInWebView:title:message:chooseDifferentCardButtonTitle:addMoneyButtonTitle:completionHandler:]_block_invoke_2
+ ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_6
+ ___203+[WBUFormAutoFillPrompt showAutoFillPromptInWebView:title:message:cancelButtonTitle:otherButtonTitles:cancelWhenAppEntersBackground:makeFirstButtonSuggestedAction:headerViewController:completionHandler:]_block_invoke_7
+ ___262-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]_block_invoke
+ ___262-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]_block_invoke_2
+ ___262-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]_block_invoke_3
+ ___262-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]_block_invoke_4
+ ___262-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:]_block_invoke_5
+ ___38-[WBUSheetAlertController _setUpAlert]_block_invoke
+ ___38-[WBUSheetAlertController _setUpAlert]_block_invoke_2
+ ___38-[WBUSheetAlertController _setUpAlert]_block_invoke_3
+ ___61-[WBUSheetAlertController tableView:didSelectRowAtIndexPath:]_block_invoke
+ ___86-[WBUGeneratedPasswordCredentialUpdater _saveNewAccountWithRequest:completionHandler:]_block_invoke_3
+ ___93-[WBUFormDataController saveUnsubmittedGeneratedPasswordInFrame:form:context:closingWebView:]_block_invoke_2
+ ___block_descriptor_106_e8_32s40s48s56s64s72s80s88s96bs_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8s96l8
+ ___block_descriptor_113_e8_32s40s48s56s64s72s80s88s96bs104bs_e8_v16?0q8ls96l8s32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8s104l8
+ ___block_descriptor_113_e8_32s40s48s56s64s72s80s88s96s104bs_e8_v16?0q8ls32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8s96l8s104l8
+ ___block_descriptor_40_e8_32bs_e23_v16?0"UIAlertAction"8ls32l8
+ ___block_descriptor_48_e8_32bs40bs_e18_v16?0"NSString"8ls32l8s40l8
+ ___block_descriptor_48_e8_32bs40bs_e8_v16?0q8ls32l8s40l8
+ ___block_descriptor_48_e8_32bs_e23_v16?0"UIAlertAction"8ls32l8
+ ___block_descriptor_56_e8_32s40s48bs_e23_v16?0"UIAlertAction"8ls32l8s40l8s48l8
+ ___block_descriptor_65_e8_32s40s48s56bs_e25_v32?0"NSString"8Q16^B24ls56l8s32l8s40l8s48l8
+ ___block_descriptor_80_e8_32s40s48s56s64bs72r_e36_v16?0"WBSSavedAccountMatchResult"8ls32l8s64l8r72l8s40l8s48l8s56l8
+ ___block_descriptor_80_e8_32s40s48s56s64bs72r_e5_v8?0ls64l8r72l8s32l8s40l8s48l8s56l8
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e25_v16?0"WBSSavedAccount"8ls32l8s40l8s48l8s56l8s64l8s72l8
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8
+ ___block_descriptor_88_e8_32s40s48s56s64bs72bs80r_e8_v12?0B8ls64l8r80l8s32l8s40l8s48l8s56l8s72l8
+ ___block_descriptor_88_e8_32s40s48s56s64bs72r80r_e8_v12?0B8lr72l8s32l8s40l8s48l8s56l8r80l8s64l8
+ ___block_descriptor_88_e8_32s40s48s56s64s72s80s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8s80l8
+ __block_literal_global.265
+ __block_literal_global.272
+ __block_literal_global.338
+ __block_literal_global.549
+ __block_literal_global.570
+ _objc_msgSend$_initRequestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:
+ _objc_msgSend$requestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:
+ _objc_msgSend$savedAccountContext
+ _objc_msgSend$setDeallocationHandler:
+ _objc_msgSend$setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:
+ _objc_msgSend$setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:completionHandler:
+ _objc_msgSend$updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:savedAccountContext:shouldSaveNewCredential:shouldSaveExistingCredential:associatedDomainsManager:completionHandler:
+ _objc_sync_enter
+ _objc_sync_exit
- +[WBUGeneratedPasswordCredentialUpdateRequest requestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:]
- -[WBUAlertController _setUpAlert]
- -[WBUAlertController initWithAlert:automaticallyDismiss:completionHandler:]
- -[WBUAlertController tableView:cellForRowAtIndexPath:]
- -[WBUAlertController tableView:didSelectRowAtIndexPath:]
- -[WBUAlertController tableView:numberOfRowsInSection:]
- -[WBUFormAutoFillPrompt showAutoFillPromptForUsernameInWebView:url:title:message:suggestedUsername:password:isGeneratedPassword:completionHandler:].cold.1
- -[WBUGeneratedPasswordCredentialUpdateRequest _initRequestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:]
- -[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]
- -[WBUHistory historyStoreDidFailDatabaseIntegrityCheck:]
- GCC_except_table100
- GCC_except_table104
- GCC_except_table127
- GCC_except_table130
- GCC_except_table135
- GCC_except_table136
- GCC_except_table137
- GCC_except_table146
- GCC_except_table79
- GCC_except_table92
- GCC_except_table96
- OBJC_IVAR_$_WBUAlertController._alert
- OBJC_IVAR_$_WBUAlertController._automaticallyDismiss
- OBJC_IVAR_$_WBUAlertController._handler
- OBJC_IVAR_$_WBUAlertController._tableView
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.277
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke.279
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.278
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_2.280
- __132-[WBUFormDataController _saveUser:password:isGeneratedPassword:forURL:inContext:formType:promptingPolicy:webView:completionHandler:]_block_invoke_3.281
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.335
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke.347
- __99-[WBUFormDataController _warnAboutWeakPasswordIfNecessaryWithWebView:savedAccount:protectionSpace:]_block_invoke_2.350
- __OBJC_CLASS_PROTOCOLS_$_WBUAlertController
- ___217-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]_block_invoke
- ___217-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]_block_invoke_2
- ___217-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]_block_invoke_3
- ___217-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]_block_invoke_4
- ___217-[WBUGeneratedPasswordCredentialUpdater updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:]_block_invoke_5
- ___33-[WBUAlertController _setUpAlert]_block_invoke
- ___33-[WBUAlertController _setUpAlert]_block_invoke_2
- ___33-[WBUAlertController _setUpAlert]_block_invoke_3
- ___56-[WBUAlertController tableView:didSelectRowAtIndexPath:]_block_invoke
- ___block_descriptor_105_e8_32s40s48s56s64s72s80s88bs96bs_e8_v16?0q8ls88l8s32l8s40l8s48l8s56l8s64l8s72l8s80l8s96l8
- ___block_descriptor_105_e8_32s40s48s56s64s72s80s88s96bs_e8_v16?0q8ls32l8s40l8s48l8s56l8s64l8s72l8s80l8s88l8s96l8
- ___block_descriptor_56_e8_32bs40bs_e23_v16?0"UIAlertAction"8ls32l8s40l8
- ___block_descriptor_64_e8_32s40s48bs56bs_e23_v16?0"UIAlertAction"8ls32l8s40l8s48l8s56l8
- ___block_descriptor_64_e8_32s40s48s56bs_e25_v16?0"WBSSavedAccount"8ls32l8s40l8s48l8s56l8
- ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0ls32l8s40l8s48l8s56l8
- ___block_descriptor_72_e8_32s40s48s56bs64r_e36_v16?0"WBSSavedAccountMatchResult"8ls32l8s56l8r64l8s40l8s48l8
- ___block_descriptor_72_e8_32s40s48s56bs64r_e5_v8?0ls56l8r64l8s32l8s40l8s48l8
- ___block_descriptor_72_e8_32s40s48s56s64s_e5_v8?0ls32l8s40l8s48l8s56l8s64l8
- ___block_descriptor_73_e8_32s40s48s56bs64bs_e25_v32?0"NSString"8Q16^B24ls56l8s64l8s32l8s40l8s48l8
- ___block_descriptor_80_e8_32s40s48s56bs64bs72r_e8_v12?0B8ls56l8r72l8s32l8s40l8s48l8s64l8
- ___block_descriptor_80_e8_32s40s48s56bs64r72r_e8_v12?0B8lr64l8s32l8s40l8s48l8r72l8s56l8
- ___block_descriptor_90_e8_32s40s48s56s64s72s80bs_e5_v8?0ls32l8s40l8s48l8s56l8s64l8s72l8s80l8
- __block_literal_global.532
- __block_literal_global.553
- _objc_msgSend$_initRequestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:
- _objc_msgSend$historyDatabaseURL
- _objc_msgSend$historyDatabaseWriteAheadLogURL
- _objc_msgSend$isBeingPresented
- _objc_msgSend$presentingViewController
- _objc_msgSend$removeItemAtURL:error:
- _objc_msgSend$requestWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:
- _objc_msgSend$setSavedAccountAsDefault:forProtectionSpace:
- _objc_msgSend$setSavedAccountAsDefault:forProtectionSpace:context:
- _objc_msgSend$updateCredentialWithNewUsername:newGeneratedPassword:lastGeneratedPassword:credentialURL:protectionSpace:shouldSaveNewCredential:shouldSaveExistingCredential:completionHandler:
- _objc_retain_x6

```
