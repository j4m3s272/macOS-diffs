## SafariCore

> `/System/Library/PrivateFrameworks/SafariCore.framework/Versions/A/SafariCore`

```diff

-622.1.22.11.14
-  __TEXT.__text: 0x131154
-  __TEXT.__auth_stubs: 0x2ce0
-  __TEXT.__objc_methlist: 0xb7c4
-  __TEXT.__const: 0x29b4
-  __TEXT.__gcc_except_tab: 0x6a60
-  __TEXT.__cstring: 0x12205
+622.2.11.11.9
+  __TEXT.__text: 0x1336c8
+  __TEXT.__auth_stubs: 0x2d80
+  __TEXT.__objc_methlist: 0xb88c
+  __TEXT.__const: 0x2d1c
+  __TEXT.__gcc_except_tab: 0x6b90
+  __TEXT.__cstring: 0x12285
   __TEXT.__ustring: 0x2758
-  __TEXT.__oslogstring: 0xa5dd
+  __TEXT.__oslogstring: 0xa5ed
   __TEXT.__dlopen_cstrs: 0x19b
-  __TEXT.__swift5_typeref: 0xd38
+  __TEXT.__swift5_typeref: 0xd42
   __TEXT.__swift5_fieldmd: 0x804
   __TEXT.__constg_swiftt: 0x85c
   __TEXT.__swift5_builtin: 0x8c
   __TEXT.__swift5_reflstr: 0x619
   __TEXT.__swift5_assocty: 0x1e0
   __TEXT.__swift5_capture: 0x578
-  __TEXT.__swift5_proto: 0x1e0
+  __TEXT.__swift5_proto: 0x1e8
   __TEXT.__swift5_types: 0xb8
   __TEXT.__swift_as_entry: 0xd0
   __TEXT.__swift_as_ret: 0xbc
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x6090
-  __TEXT.__eh_frame: 0x2d28
-  __TEXT.__objc_classname: 0x19bc
-  __TEXT.__objc_methname: 0x240d4
-  __TEXT.__objc_methtype: 0x3d88
-  __TEXT.__objc_stubs: 0x11600
-  __DATA_CONST.__got: 0xdf0
+  __TEXT.__unwind_info: 0x6108
+  __TEXT.__eh_frame: 0x2d30
+  __TEXT.__objc_classname: 0x19e1
+  __TEXT.__objc_methname: 0x2445f
+  __TEXT.__objc_methtype: 0x3dc3
+  __TEXT.__objc_stubs: 0x117a0
+  __DATA_CONST.__got: 0xdf8
   __DATA_CONST.__const: 0x2218
-  __DATA_CONST.__objc_classlist: 0x5d0
+  __DATA_CONST.__objc_classlist: 0x5d8
   __DATA_CONST.__objc_catlist: 0x168
   __DATA_CONST.__objc_protolist: 0x170
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6a08
+  __DATA_CONST.__objc_selrefs: 0x6a90
   __DATA_CONST.__objc_protorefs: 0x90
-  __DATA_CONST.__objc_superrefs: 0x480
+  __DATA_CONST.__objc_superrefs: 0x488
   __DATA_CONST.__objc_arraydata: 0x2788
-  __AUTH_CONST.__auth_got: 0x1688
-  __AUTH_CONST.__auth_ptr: 0x3c0
-  __AUTH_CONST.__const: 0x7e58
-  __AUTH_CONST.__cfstring: 0x18b40
-  __AUTH_CONST.__objc_const: 0x12c28
+  __AUTH_CONST.__auth_got: 0x16d8
+  __AUTH_CONST.__auth_ptr: 0x3c8
+  __AUTH_CONST.__const: 0x7f78
+  __AUTH_CONST.__cfstring: 0x18bc0
+  __AUTH_CONST.__objc_const: 0x12d80
   __AUTH_CONST.__objc_intobj: 0x390
   __AUTH_CONST.__objc_dictobj: 0x190
   __AUTH_CONST.__objc_arrayobj: 0x588
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x2000
+  __AUTH.__objc_data: 0x2050
   __AUTH.__data: 0x408
-  __DATA.__objc_ivar: 0xbc8
-  __DATA.__data: 0x1590
-  __DATA.__bss: 0x3d60
+  __DATA.__objc_ivar: 0xbd0
+  __DATA.__data: 0x15f8
+  __DATA.__bss: 0x3e80
   __DATA.__common: 0x10
   __DATA_DIRTY.__objc_data: 0x1b68
-  __DATA_DIRTY.__data: 0x338
+  __DATA_DIRTY.__data: 0x2b8
   __DATA_DIRTY.__bss: 0x620
   __DATA_DIRTY.__common: 0x18
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 9640DF7C-8659-30AE-8E79-6A125EDBAD71
-  Functions: 6905
-  Symbols:   13345
+  UUID: 131312FA-ADF3-3702-BAAD-1F54575A7511
+  Functions: 6928
+  Symbols:   13398
   CStrings:  0
 
Symbols:
+ +[WBSFeatureAvailability _yahooSearchProviderIsAvailable]
+ +[WBSFeatureAvailability _yahooSearchProviderIsAvailable].cold.1
+ -[NSFileManager(SafariNSFileManagerExtras) safari_getFileExists:atSubpath:relativeToFileHandle:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_getFileSystemSupportsExclusiveRename:atFileHandle:error:]
+ -[NSString(SafariCoreExtras) safari_displayableTabBarTitleString]
+ -[NSString(SafariCoreExtras) safari_stringByReplacingCharacterSetsInContainer:]
+ -[NSURL(SafariCoreExtras) safari_URLByNormalizingBlobURL]
+ -[NSURL(SafariCoreExtras) safari_isBlobURL]
+ -[NSURLProtectionSpace(SafariCoreExtras) safari_protectionSpaceBySimplifyingHost]
+ -[NSUserDefaults(SafariCoreExtras) safari_integerForKey:defaultValue:]
+ -[WBSCharacterSetReplacementsContainer .cxx_destruct]
+ -[WBSCharacterSetReplacementsContainer allCharacters]
+ -[WBSCharacterSetReplacementsContainer copyWithZone:]
+ -[WBSCharacterSetReplacementsContainer enumerateCharacterSetReplacementStringPairsUsingBlock:]
+ -[WBSCharacterSetReplacementsContainer hash]
+ -[WBSCharacterSetReplacementsContainer initWithReplacementStringsToCharacterSets:]
+ -[WBSCharacterSetReplacementsContainer isEqual:]
+ -[WBSCharacterSetReplacementsContainer replacementStringsToCharacterSets]
+ -[WBSSavedAccountStore _setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:]
+ -[WBSSavedAccountStore _setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:].cold.1
+ -[WBSSavedAccountStore _setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:].cold.2
+ -[WBSSavedAccountStore _setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:].cold.3
+ -[WBSSavedAccountStore _setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:].cold.4
+ -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:]
+ -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:completionHandler:]
+ GCC_except_table108
+ GCC_except_table110
+ GCC_except_table111
+ GCC_except_table112
+ GCC_except_table113
+ GCC_except_table114
+ GCC_except_table170
+ GCC_except_table172
+ GCC_except_table324
+ GCC_except_table390
+ GCC_except_table396
+ GCC_except_table67
+ GCC_except_table88
+ GCC_except_table91
+ GCC_except_table94
+ OBJC_IVAR_$_WBSCharacterSetReplacementsContainer._allCharacters
+ OBJC_IVAR_$_WBSCharacterSetReplacementsContainer._replacementStringsToCharacterSets
+ OBJC_IVAR_$_WBSPasswordManagerWebsiteMetadataStore._metadataEntryLock
+ _OBJC_CLASS_$_WBSCharacterSetReplacementsContainer
+ _OBJC_METACLASS_$_WBSCharacterSetReplacementsContainer
+ __100-[WBSOngoingSharingGroupProvider _performTaskEnsuringGroupsAreLoadedOnQueue:shouldForceUpdate:task:]_block_invoke.21
+ __100-[WBSOngoingSharingGroupProvider _performTaskEnsuringGroupsAreLoadedOnQueue:shouldForceUpdate:task:]_block_invoke_2.22
+ __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.89
+ __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.95
+ __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.95.cold.1
+ __107-[NSString(SafariCoreExtras) _safari_looksLikeWillRedirectToURLStringAfterAuthentication:orHostAfterLogin:]_block_invoke.154
+ __38-[WBSOngoingSharingGroupProvider init]_block_invoke.16
+ __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke.38
+ __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke.46
+ __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke_2.43
+ __79-[WBSOngoingSharingGroupProvider _fetchCurrentUserParticipantIDWithCompletion:]_block_invoke.29
+ __79-[WBSOngoingSharingGroupProvider _fetchCurrentUserParticipantIDWithCompletion:]_block_invoke.29.cold.1
+ __Block_byref_object_copy_.69
+ __Block_byref_object_dispose_.70
+ __OBJC_$_INSTANCE_METHODS_WBSCharacterSetReplacementsContainer
+ __OBJC_$_INSTANCE_VARIABLES_WBSCharacterSetReplacementsContainer
+ __OBJC_$_PROP_LIST_WBSCharacterSetReplacementsContainer
+ __OBJC_CLASS_PROTOCOLS_$_WBSCharacterSetReplacementsContainer
+ __OBJC_CLASS_RO_$_WBSCharacterSetReplacementsContainer
+ __OBJC_METACLASS_RO_$_WBSCharacterSetReplacementsContainer
+ __ZGVZ65-[NSString(SafariCoreExtras) safari_displayableTabBarTitleString]E12replacements
+ __ZZ65-[NSString(SafariCoreExtras) safari_displayableTabBarTitleString]E12replacements
+ ___101-[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:]_block_invoke
+ ___119-[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:associatedDomainsManager:completionHandler:]_block_invoke
+ ___57+[WBSFeatureAvailability _yahooSearchProviderIsAvailable]_block_invoke
+ ___76-[WBSSavedAccountStore setShouldShowServiceNamesForPasswordAndPasskeyItems:]_block_invoke_3
+ ___76-[WBSSavedAccountStore setShouldShowServiceNamesForPasswordAndPasskeyItems:]_block_invoke_4
+ ___79-[NSString(SafariCoreExtras) safari_stringByReplacingCharacterSetsInContainer:]_block_invoke
+ ___82-[WBSCharacterSetReplacementsContainer initWithReplacementStringsToCharacterSets:]_block_invoke
+ ___94-[WBSCharacterSetReplacementsContainer enumerateCharacterSetReplacementStringPairsUsingBlock:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e41_v32?0"NSString"8"NSCharacterSet"16^B24l
+ ___block_descriptor_40_e8_32s_e41_v32?0"NSString"8"NSCharacterSet"16^B24l
+ ___block_descriptor_56_e8_32s40s48r_e58_v16?0"<WBSPasswordManagerWebsiteMetadataEntryProtocol>"8l
+ ___block_descriptor_72_e8_32s40s48s56s64s_e5_v8?0l
+ ___block_descriptor_72_ea8_32s40r48r_e41_v32?0"NSCharacterSet"8"NSString"16^B24l
+ ___copy_helper_block_ea8_32s40r48r
+ ___destroy_helper_block_ea8_32s40r48r
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.113
+ __block_literal_global.121
+ __block_literal_global.129
+ __block_literal_global.132
+ __block_literal_global.139
+ __block_literal_global.145
+ __block_literal_global.156
+ __block_literal_global.161
+ __block_literal_global.166
+ __block_literal_global.3162
+ __block_literal_global.3318
+ __block_literal_global.42
+ __block_literal_global.48
+ __block_literal_global.6
+ __block_literal_global.63
+ __block_literal_global.900
+ __block_literal_global.977
+ __block_literal_global.983
+ _fgetattrlist
+ _fstatat
+ _objc_msgSend$URLWithDataRepresentation:relativeToURL:
+ _objc_msgSend$_setSavedAccountAsDefaultOnInternalQueue:forProtectionSpace:context:associatedDomainsManager:
+ _objc_msgSend$_yahooSearchProviderIsAvailable
+ _objc_msgSend$allCharacters
+ _objc_msgSend$dataRepresentation
+ _objc_msgSend$enumerateCharacterSetReplacementStringPairsUsingBlock:
+ _objc_msgSend$formUnionWithCharacterSet:
+ _objc_msgSend$initWithReplacementStringsToCharacterSets:
+ _objc_msgSend$internetServicesRegion
+ _objc_msgSend$safari_getFileExists:atSubpath:relativeToFileHandle:error:
+ _objc_msgSend$safari_getFileSystemSupportsExclusiveRename:atFileHandle:error:
+ _objc_msgSend$safari_isBlobURL
+ _objc_msgSend$safari_lockRelatedEmojiCharacterSet
+ _objc_msgSend$safari_protectionSpaceBySimplifyingHost
+ _objc_msgSend$safari_stringByReplacingCharacterSetsInContainer:
+ _objc_msgSend$setWebsiteNameConsumer:completion:
+ _objc_msgSend$sourceIdentifier
+ _objc_msgSend$stringByReplacingOccurrencesOfString:withString:options:range:
+ _symbolic _____ySJG s11_SetStorageC
+ _yahooSearchProviderIsAvailable.onceToken
+ _yahooSearchProviderIsAvailable.yahooSearchProviderIsAvailable
+ block_copy_helper.153
+ block_copy_helper.162
+ block_copy_helper.165
+ block_copy_helper.168
+ block_copy_helper.172
+ block_copy_helper.77
+ block_copy_helper.99
+ block_descriptor.101
+ block_descriptor.155
+ block_descriptor.164
+ block_descriptor.167
+ block_descriptor.170
+ block_descriptor.174
+ block_descriptor.79
+ block_destroy_helper.100
+ block_destroy_helper.154
+ block_destroy_helper.163
+ block_destroy_helper.166
+ block_destroy_helper.169
+ block_destroy_helper.173
+ block_destroy_helper.78
+ objectdestroy.119Tm
+ objectdestroy.23Tm
+ objectdestroy.32Tm
+ objectdestroy.65Tm
- -[NSURLCredentialStorage(SafariCoreExtras) _safari_setSidecarDictionary:type:credential:htmlFormProtectionSpace:groupID:fromRecentlyDeleted:].cold.5
- -[NSURLCredentialStorage(SafariCoreExtras) safari_deleteCredentialWithEmptyServerHostForUser:forHTMLFormProtectionSpace:forGroupID:fromRecentlyDeleted:].cold.3
- -[NSURLCredentialStorage(SafariCoreExtras) safari_deletePasskeyFromSavedAccount:groupID:].cold.4
- -[NSURLCredentialStorage(SafariCoreExtras) safari_deletePasswordCredentialForUser:forHTMLFormProtectionSpace:forGroupID:fromRecentlyDeleted:].cold.4
- -[NSURLCredentialStorage(SafariCoreExtras) safari_deleteSidecarOfType:forUser:htmlFormProtectionSpace:forGroupID:fromRecentlyDeleted:].cold.4
- -[NSURLCredentialStorage(SafariCoreExtras) safari_setCredential:forHTMLFormProtectionSpace:forGroupID:].cold.3
- -[NSURLCredentialStorage(SafariCoreExtras) safari_setSidecar:credential:htmlFormProtectionSpace:forGroupID:fromRecentlyDeleted:].cold.1
- -[WBSOngoingSharingGroupProvider _updateCachedPermissionLevelsForCurrentUser]
- -[WBSOngoingSharingGroupProvider canCurrentUserEditSavedAccountsInGroupWithID:]
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:]
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:]
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:].cold.1
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:].cold.2
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:].cold.3
- -[WBSSavedAccountStore setSavedAccountAsDefault:forProtectionSpace:context:].cold.4
- GCC_except_table100
- GCC_except_table103
- GCC_except_table176
- GCC_except_table178
- GCC_except_table181
- GCC_except_table295
- GCC_except_table301
- GCC_except_table323
- GCC_except_table382
- GCC_except_table384
- GCC_except_table68
- GCC_except_table81
- GCC_except_table99
- OBJC_IVAR_$_WBSOngoingSharingGroupProvider._groupIDToPermissionLevelForCurrentUser
- _OUTLINED_FUNCTION_22
- __100-[WBSOngoingSharingGroupProvider _performTaskEnsuringGroupsAreLoadedOnQueue:shouldForceUpdate:task:]_block_invoke.22
- __100-[WBSOngoingSharingGroupProvider _performTaskEnsuringGroupsAreLoadedOnQueue:shouldForceUpdate:task:]_block_invoke_2.23
- __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.87
- __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.93
- __102-[NSURLCredentialStorage(SafariCoreExtras) _safari_migrateKeychainItemsWithInvalidAuthenticationTypes]_block_invoke.93.cold.1
- __107-[NSString(SafariCoreExtras) _safari_looksLikeWillRedirectToURLStringAfterAuthentication:orHostAfterLogin:]_block_invoke.150
- __38-[WBSOngoingSharingGroupProvider init]_block_invoke.17
- __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke.40
- __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke.47
- __61-[WBSOngoingSharingGroupProvider _fetchGroupsWithCompletion:]_block_invoke_2.44
- __79-[WBSOngoingSharingGroupProvider _fetchCurrentUserParticipantIDWithCompletion:]_block_invoke.30.cold.1
- __79-[WBSOngoingSharingGroupProvider _fetchCurrentUserParticipantIDWithCompletion:]_block_invoke.31
- __79-[WBSOngoingSharingGroupProvider canCurrentUserEditSavedAccountsInGroupWithID:]_block_invoke.cold.1
- ___77-[WBSOngoingSharingGroupProvider _updateCachedPermissionLevelsForCurrentUser]_block_invoke
- ___79-[WBSOngoingSharingGroupProvider canCurrentUserEditSavedAccountsInGroupWithID:]_block_invoke
- ___90-[WBSSavedAccountStore _hasSavedAccountWithSameUserNameOfSavedAccount:forProtectionSpace:]_block_invoke_2
- ___94-[WBSSavedAccountStore _shouldUpdateLastUsedDateForSavedAccount:forProtectionSpace:inContext:]_block_invoke
- ___block_descriptor_48_e8_32s40r_e36_v16?0"WBSSavedAccountMatchResult"8l
- ___block_descriptor_48_e8_32s40r_e58_v16?0"<WBSPasswordManagerWebsiteMetadataEntryProtocol>"8l
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.104
- __block_literal_global.107
- __block_literal_global.112
- __block_literal_global.118
- __block_literal_global.120
- __block_literal_global.123
- __block_literal_global.131
- __block_literal_global.135
- __block_literal_global.147
- __block_literal_global.152
- __block_literal_global.159
- __block_literal_global.3158
- __block_literal_global.3310
- __block_literal_global.49
- __block_literal_global.57
- __block_literal_global.62
- __block_literal_global.897
- __block_literal_global.974
- __block_literal_global.980
- __block_literal_global.99
- _objc_msgSend$_updateCachedPermissionLevelsForCurrentUser
- _objc_msgSend$canCurrentUserEditSavedAccountsInGroupWithID:
- _objc_msgSend$hasProtectionSpaceForAdditionalSite:
- _objc_msgSend$setSavedAccountAsDefault:forProtectionSpace:context:
- _objc_msgSend$setWebsiteNameConsumer:
- block_copy_helper.152
- block_copy_helper.161
- block_copy_helper.164
- block_copy_helper.167
- block_copy_helper.171
- block_copy_helper.76
- block_copy_helper.98
- block_descriptor.100
- block_descriptor.154
- block_descriptor.163
- block_descriptor.166
- block_descriptor.169
- block_descriptor.173
- block_descriptor.78
- block_destroy_helper.153
- block_destroy_helper.162
- block_destroy_helper.165
- block_destroy_helper.168
- block_destroy_helper.172
- block_destroy_helper.77
- block_destroy_helper.99
- objectdestroy.118Tm
- objectdestroy.22Tm
- objectdestroy.31Tm
- objectdestroy.64Tm

```
