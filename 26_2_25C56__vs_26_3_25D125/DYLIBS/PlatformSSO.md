## PlatformSSO

> `/System/Library/PrivateFrameworks/PlatformSSO.framework/Versions/A/PlatformSSO`

```diff

-483.60.4.0.0
-  __TEXT.__text: 0xb3140
-  __TEXT.__auth_stubs: 0x13a0
-  __TEXT.__objc_methlist: 0x435c
+483.80.8.0.0
+  __TEXT.__text: 0xb3ef0
+  __TEXT.__auth_stubs: 0x13c0
+  __TEXT.__objc_methlist: 0x443c
   __TEXT.__const: 0x328
-  __TEXT.__gcc_except_tab: 0x21bc
-  __TEXT.__cstring: 0xd6a8
-  __TEXT.__oslogstring: 0x4f52
+  __TEXT.__gcc_except_tab: 0x22b0
+  __TEXT.__cstring: 0xd6e8
+  __TEXT.__oslogstring: 0x4f72
   __TEXT.__dlopen_cstrs: 0x472
   __TEXT.__swift5_typeref: 0xc2
   __TEXT.__swift5_capture: 0x118

   __TEXT.__swift5_types: 0x8
   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x58
-  __TEXT.__unwind_info: 0x2040
+  __TEXT.__unwind_info: 0x2058
   __TEXT.__eh_frame: 0x630
-  __TEXT.__objc_classname: 0x43c
-  __TEXT.__objc_methname: 0xd82b
+  __TEXT.__objc_classname: 0x445
+  __TEXT.__objc_methname: 0xd8fe
   __TEXT.__objc_methtype: 0x1f2e
-  __TEXT.__objc_stubs: 0xa420
-  __DATA_CONST.__got: 0x640
+  __TEXT.__objc_stubs: 0xa4c0
+  __DATA_CONST.__got: 0x650
   __DATA_CONST.__const: 0x620
-  __DATA_CONST.__objc_classlist: 0x120
+  __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2fc8
+  __DATA_CONST.__objc_selrefs: 0x2ff0
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0xe0
   __DATA_CONST.__objc_arraydata: 0xa0
-  __AUTH_CONST.__auth_got: 0x9e0
+  __AUTH_CONST.__auth_got: 0x9f0
   __AUTH_CONST.__auth_ptr: 0x48
-  __AUTH_CONST.__const: 0x2348
-  __AUTH_CONST.__cfstring: 0x60a0
-  __AUTH_CONST.__objc_const: 0x92f8
+  __AUTH_CONST.__const: 0x2378
+  __AUTH_CONST.__cfstring: 0x60c0
+  __AUTH_CONST.__objc_const: 0x94b8
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_doubleobj: 0x30
-  __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x3d4
+  __AUTH.__objc_data: 0x640
+  __DATA.__objc_ivar: 0x3ec
   __DATA.__data: 0x680
-  __DATA.__bss: 0x388
+  __DATA.__bss: 0x398
   __DATA_DIRTY.__objc_data: 0x550
   __DATA_DIRTY.__bss: 0x128
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 76A2C8FF-932F-3533-8B8C-73C7EF9EA9B3
-  Functions: 3232
-  Symbols:   7309
+  UUID: 7F226918-B668-310D-BD89-4430DBEC8533
+  Functions: 3260
+  Symbols:   7362
   CStrings:  0
 
Symbols:
+ -[PODSUser .cxx_destruct]
+ -[PODSUser generatedUUID]
+ -[PODSUser gid]
+ -[PODSUser homeDirectory]
+ -[PODSUser setGeneratedUUID:]
+ -[PODSUser setGid:]
+ -[PODSUser setHomeDirectory:]
+ -[PODSUser setShell:]
+ -[PODSUser setUid:]
+ -[PODSUser setUserName:]
+ -[PODSUser shell]
+ -[PODSUser uid]
+ -[PODSUser userName]
+ -[PODirectoryServices findLocalUserByName:]
+ -[POExtensionAgentProcess _keyForKeyType:error:].cold.2
+ -[POLoginProcess saveValuesInContextForNewUser:]
+ -[POLoginProcess saveValuesInContextForTemporarySession]
+ -[POUnlockProcess saveValuesInContextForNewUser:]
+ -[POUnlockProcess saveValuesInContextForTemporarySession]
+ GCC_except_table102
+ GCC_except_table124
+ GCC_except_table130
+ GCC_except_table136
+ GCC_except_table140
+ GCC_except_table141
+ GCC_except_table144
+ GCC_except_table145
+ GCC_except_table168
+ GCC_except_table175
+ GCC_except_table185
+ GCC_except_table191
+ GCC_except_table205
+ GCC_except_table215
+ GCC_except_table247
+ GCC_except_table25
+ GCC_except_table255
+ GCC_except_table256
+ GCC_except_table315
+ GCC_except_table324
+ GCC_except_table40
+ GCC_except_table485
+ GCC_except_table58
+ GCC_except_table68
+ GCC_except_table78
+ OBJC_IVAR_$_PODSUser._generatedUUID
+ OBJC_IVAR_$_PODSUser._gid
+ OBJC_IVAR_$_PODSUser._homeDirectory
+ OBJC_IVAR_$_PODSUser._shell
+ OBJC_IVAR_$_PODSUser._uid
+ OBJC_IVAR_$_PODSUser._userName
+ _OBJC_CLASS_$_PODSUser
+ _OBJC_METACLASS_$_PODSUser
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.652
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.652.cold.1
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.658
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.658.cold.1
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.662
+ __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.662.cold.1
+ __108-[POAgentAuthenticationProcess userNotificationCenter:didReceiveNotificationResponse:withCompletionHandler:]_block_invoke.756
+ __111-[POAgentAuthenticationProcess handleScreenUnlockWithCredentialContext:tokenId:atLogin:tokenUnlock:afterBuddy:]_block_invoke.52
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.415
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.415.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.416
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.416.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.417
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.417.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.418
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.418.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.422
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.422.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.426
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.426.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.427
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.427.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.428
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.428.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.429
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.429.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.256
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.256.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.262
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.262.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.268
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.268.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.274
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.274.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.280
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.280.cold.1
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.286
+ __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.286.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.207
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.207.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.211
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.211.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.219
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.219.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.223
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.223.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.234
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.234.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.242
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.242.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.243
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.243.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.247
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.247.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.251
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.251.cold.1
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.252
+ __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.252.cold.1
+ __43-[PODirectoryServices setFullName:forUser:]_block_invoke.145
+ __43-[PODirectoryServices setFullName:forUser:]_block_invoke.145.cold.1
+ __45-[PODirectoryServices profilePictureForUser:]_block_invoke.395
+ __45-[PODirectoryServices profilePictureForUser:]_block_invoke.395.cold.1
+ __47-[PODirectoryServices setPasswordHint:forUser:]_block_invoke.149
+ __47-[PODirectoryServices setPasswordHint:forUser:]_block_invoke.149.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.367
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.367.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.371
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.371.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.375
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.375.cold.1
+ __48-[POLoginProcess saveValuesInContextForNewUser:]_block_invoke.cold.1
+ __49-[POUnlockProcess saveValuesInContextForNewUser:]_block_invoke.cold.1
+ __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.123
+ __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.125
+ __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.88
+ __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.127
+ __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.127.cold.1
+ __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.127.cold.2
+ __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.127.cold.3
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.123
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.123.cold.1
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.128
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.128.cold.1
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.139.cold.1
+ __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.143
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.102
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.102.cold.1
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.108
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.108.cold.1
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.114
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.114.cold.1
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.95
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.95.cold.1
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.96
+ __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.96.cold.1
+ __51-[POLoginProcess authenticateTemporaryPasswordUser]_block_invoke.54
+ __51-[POLoginProcess authenticateTemporaryPasswordUser]_block_invoke.54.cold.1
+ __52-[POAgentAuthenticationProcess _performStartupSteps]_block_invoke.126
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.302
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.302.cold.1
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.306
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.306.cold.1
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.310
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.310.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.376
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.376.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.380
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.380.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.384
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.384.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.388
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.388.cold.1
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.63
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.63.cold.1
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.69
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.69.cold.1
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.72
+ __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.72.cold.1
+ __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.39
+ __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.39.cold.1
+ __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.46
+ __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.46.cold.1
+ __54-[POAgentAuthenticationProcess isCurrentSSOExtension:]_block_invoke.719
+ __54-[POAgentAuthenticationProcess isCurrentSSOExtension:]_block_invoke.719.cold.1
+ __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke.57
+ __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke.57.cold.1
+ __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke_2.cold.1
+ __55-[POExtensionAgentProcess loginUserNameWithCompletion:]_block_invoke.437
+ __55-[POExtensionAgentProcess loginUserNameWithCompletion:]_block_invoke.437.cold.1
+ __55-[POExtensionAgentProcess setLoginUserName:completion:]_block_invoke.449
+ __55-[POExtensionAgentProcess setLoginUserName:completion:]_block_invoke.449.cold.1
+ __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.398
+ __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.398.cold.1
+ __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.399
+ __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.399.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.267
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.267.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.268
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.268.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.269
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.269.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.273
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.273.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.277
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.277.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.288
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.288.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.289
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.289.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.290
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.290.cold.1
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.291
+ __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.291.cold.1
+ __58-[PODirectoryServices verifyLocalAccountPassword:forUser:]_block_invoke.64
+ __58-[PODirectoryServices verifyLocalAccountPassword:forUser:]_block_invoke.64.cold.1
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.477
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.477.cold.1
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.480
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.480.cold.1
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.483
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.483.cold.1
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.489
+ __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.489.cold.1
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.320
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.320.cold.1
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.326
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.326.cold.1
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.332
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.332.cold.1
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.338.cold.2
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.339
+ __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.339.cold.1
+ __59-[POAgentAuthenticationProcess handlePreviousRefreshTokens]_block_invoke.673
+ __59-[POAgentAuthenticationProcess handlePreviousRefreshTokens]_block_invoke.673.cold.1
+ __59-[POExtensionAgentProcess registrationTokenWithCompletion:]_block_invoke.79
+ __59-[POExtensionAgentProcess registrationTokenWithCompletion:]_block_invoke.79.cold.1
+ __60-[POAgentAuthenticationProcess handleUnfinishedTGTExchanges]_block_invoke.699
+ __60-[POAgentAuthenticationProcess handleUnfinishedTGTExchanges]_block_invoke.699.cold.1
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.163
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.163.cold.1
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.167
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.167.cold.1
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.171
+ __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.171.cold.1
+ __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.125
+ __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.125.cold.1
+ __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.133
+ __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.133.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.160
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.160.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.166
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.166.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.172
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.172.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.178
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.178.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.185
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.185.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.191
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.191.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.197
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.197.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.203
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.203.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.209
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.209.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.215
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.215.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.221
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.221.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.227
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.227.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.233
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.233.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.240
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.240.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.246
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.246.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.252
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.252.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.258
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.258.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.264
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.264.cold.1
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.270
+ __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.270.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.314
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.314.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.321
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.321.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.322
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.322.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.323
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.323.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.327
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.327.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.328
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.328.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.338
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.338.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.342
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.342.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.346
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.346.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.350
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.350.cold.1
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.465
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.465.cold.1
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.471
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.471.cold.1
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.477
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.477.cold.1
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.481
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.481.cold.1
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.487
+ __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.487.cold.1
+ __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.137
+ __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.137.cold.1
+ __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.141
+ __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.141.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.425
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.425.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.431
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.431.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.435
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.435.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.439
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.441
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.441.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.445
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.445.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.449
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.449.cold.1
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.453
+ __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.453.cold.1
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.387
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.387.cold.1
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.393
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.393.cold.1
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.399
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.399.cold.1
+ __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.405
+ __64-[POExtensionAgentProcess setUserLoginConfiguration:completion:]_block_invoke.465
+ __64-[POExtensionAgentProcess setUserLoginConfiguration:completion:]_block_invoke.465.cold.1
+ __65-[POAgentAuthenticationProcess configurationRemovedForExtension:]_block_invoke.521
+ __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.363
+ __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.363.cold.1
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.287
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.287.cold.1
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.288
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.288.cold.1
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.294
+ __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.294.cold.1
+ __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.532
+ __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.536
+ __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.536.cold.1
+ __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.540
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.413
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.413.cold.1
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.414
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.414.cold.1
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.420
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.420.cold.1
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.426
+ __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.426.cold.1
+ __67-[POExtensionAgentProcess userNeedsReauthenticationWithCompletion:]_block_invoke.377
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.171
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.171.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.175
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.175.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.179
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.179.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.183
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.204
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.204.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.217
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.228
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.231
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.234
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.234.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.238
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.238.cold.1
+ __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.246
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.548
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.548.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.554
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.554.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.560
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.560.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.566
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.566.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.572
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.572.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.579
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.579.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.585
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.585.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.591
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.591.cold.1
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.597
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.600
+ __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke_2.601
+ __68-[POAgentAuthenticationProcess handleKeyUpdatesWithPasswordContext:]_block_invoke.353
+ __68-[POAgentAuthenticationProcess handleKeyUpdatesWithPasswordContext:]_block_invoke.353.cold.1
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.504
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.504.cold.1
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.507
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.507.cold.1
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.514
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.514.cold.1
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.517
+ __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.517.cold.1
+ __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.685
+ __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.685.cold.1
+ __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.691
+ __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.691.cold.1
+ __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.151
+ __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.151.cold.1
+ __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.157
+ __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.157.cold.1
+ __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.164
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.496
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.496.cold.1
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.500
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.500.cold.1
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.505
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.505.cold.1
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.509
+ __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.509.cold.1
+ __70-[POExtensionAgentProcess userRegistrationsNeedsRepairWithCompletion:]_block_invoke.389
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.318
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.318.cold.1
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.325
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.325.cold.1
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.335
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.335.cold.1
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.341
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.341.cold.1
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.356
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.356.cold.1
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.362
+ __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.362.cold.1
+ __72-[POAgentAuthenticationProcess showAlertMessage:messageText:completion:]_block_invoke.415
+ __72-[POExtensionAgentProcess deviceRegistrationsNeedsRepairWithCompletion:]_block_invoke.383
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.609
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.609.cold.1
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.615
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.615.cold.1
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.619
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.619.cold.1
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.625
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.625.cold.1
+ __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.631
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.399
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.399.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.401
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.401.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.406
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.406.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.410
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.410.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.414
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.414.cold.1
+ __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.178
+ __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.178.cold.1
+ __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.182
+ __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.182.cold.1
+ __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.89
+ __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.89.cold.1
+ __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.90
+ __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.90.cold.1
+ __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.73
+ __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.73.cold.1
+ __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.80
+ __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.80.cold.1
+ __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.725
+ __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.725.cold.1
+ __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.732
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.192
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.192.cold.1
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.196
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.196.cold.1
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.200
+ __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.200.cold.1
+ __81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke.62
+ __81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke.62.cold.1
+ __81-[POAgentAuthenticationProcess requestUserAuthenticationSyncPassword:completion:]_block_invoke.411
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.363
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.363.cold.1
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.369
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.369.cold.1
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.375
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.375.cold.1
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.378
+ __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.378.cold.1
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.68
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.68.cold.1
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.72
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.72.cold.1
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.76
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.76.cold.1
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.79
+ __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.79.cold.1
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.134
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.134.cold.1
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.138
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.138.cold.1
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.142
+ __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.142.cold.1
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.296
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.296.cold.1
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.300
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.300.cold.1
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.304
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.304.cold.1
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.310
+ __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.310.cold.1
+ __OBJC_$_INSTANCE_METHODS_PODSUser
+ __OBJC_$_INSTANCE_VARIABLES_PODSUser
+ __OBJC_$_PROP_LIST_PODSUser
+ __OBJC_CLASS_RO_$_PODSUser
+ __OBJC_METACLASS_RO_$_PODSUser
+ ___48-[POLoginProcess saveValuesInContextForNewUser:]_block_invoke
+ ___49-[POUnlockProcess saveValuesInContextForNewUser:]_block_invoke
+ ___54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke_2
+ ___block_descriptor_57_e8_32s40s48w_e5_v8?0l
+ ___block_descriptor_66_e8_32s40s48s56s_e5_v8?0l
+ ___block_descriptor_73_e8_32s40s48s56bs64r_e29_v24?0"NSArray"8"NSError"16l
+ ___copy_helper_block_e8_32s40s48s56b64r
+ ___copy_helper_block_e8_32s40s48w
+ ___destroy_helper_block_e8_32s40s48w
+ __block_literal_global.1124
+ __block_literal_global.1135
+ __block_literal_global.174
+ __block_literal_global.217
+ __block_literal_global.220
+ __block_literal_global.230
+ __block_literal_global.486
+ __block_literal_global.490
+ __block_literal_global.558
+ __block_literal_global.639
+ __block_literal_global.726
+ _kTCIDataLength
+ _krb5_init_creds_free
+ _krb5_principal_set_type
+ _objc_msgSend$findLocalUserByName:
+ _objc_msgSend$gid
+ _objc_msgSend$setContextInt:withFlags:forKey:
+ _objc_msgSend$setGid:
+ _objc_msgSend$setShell:
+ isCallerCurrentSSOExtension.extensionIdentifier
+ isCallerCurrentSSOExtension.onceToken
- GCC_except_table127
- GCC_except_table137
- GCC_except_table138
- GCC_except_table139
- GCC_except_table146
- GCC_except_table165
- GCC_except_table172
- GCC_except_table182
- GCC_except_table188
- GCC_except_table20
- GCC_except_table202
- GCC_except_table212
- GCC_except_table244
- GCC_except_table252
- GCC_except_table253
- GCC_except_table313
- GCC_except_table322
- GCC_except_table479
- GCC_except_table65
- GCC_except_table88
- GCC_except_table96
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.651
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.651.cold.1
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.657
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.657.cold.1
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.661
- __100-[POAgentAuthenticationProcess handleKerberosMappingForTokens:loginConfiguration:userConfiguration:]_block_invoke.661.cold.1
- __108-[POAgentAuthenticationProcess userNotificationCenter:didReceiveNotificationResponse:withCompletionHandler:]_block_invoke.755
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.376
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.376.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.377
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.377.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.378
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.378.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.379
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.379.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.383
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.383.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.387
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.387.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.388
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.388.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.389
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.389.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.390
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.390.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.255
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.255.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.261
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.261.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.267
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.267.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.273
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.273.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.279
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.279.cold.1
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.285
- __114-[POAgentAuthenticationProcess _handleLoginResult:authenticationContext:tokens:passwordContext:tokenId:tokenHash:]_block_invoke.285.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.168
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.168.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.172
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.172.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.180
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.180.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.184
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.184.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.195
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.195.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.203
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.203.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.204
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.204.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.208
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.208.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.212
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.212.cold.1
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.213
- __118-[PODirectoryServices createUser:password:name:loginUserName:recordUUID:idpIdentifier:returningCreatedUserName:error:]_block_invoke.213.cold.1
- __43-[PODirectoryServices setFullName:forUser:]_block_invoke.107
- __43-[PODirectoryServices setFullName:forUser:]_block_invoke.107.cold.1
- __45-[PODirectoryServices profilePictureForUser:]_block_invoke.356
- __45-[PODirectoryServices profilePictureForUser:]_block_invoke.356.cold.1
- __47-[PODirectoryServices setPasswordHint:forUser:]_block_invoke.111
- __47-[PODirectoryServices setPasswordHint:forUser:]_block_invoke.111.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.328
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.328.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.332
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.332.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.336
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.336.cold.1
- __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.122
- __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.124
- __50-[POAgentAuthenticationProcess handleAgentStartup]_block_invoke.87
- __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.126
- __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.126.cold.1
- __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.126.cold.2
- __51-[POAgentAuthenticationProcess handleNetworkChange]_block_invoke.126.cold.3
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.119
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.119.cold.1
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.120
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.120.cold.1
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.127
- __51-[POExtensionAgentProcess setSsoTokens:completion:]_block_invoke.127.cold.1
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.104
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.104.cold.1
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.110
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.110.cold.1
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.91
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.91.cold.1
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.92
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.92.cold.1
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.98
- __51-[POExtensionAgentProcess ssoTokensWithCompletion:]_block_invoke.98.cold.1
- __51-[POLoginProcess authenticateTemporaryPasswordUser]_block_invoke.55
- __51-[POLoginProcess authenticateTemporaryPasswordUser]_block_invoke.55.cold.1
- __52-[POAgentAuthenticationProcess _performStartupSteps]_block_invoke.125
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.263
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.263.cold.1
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.267
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.267.cold.1
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.271
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.271.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.337
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.337.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.341
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.341.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.345
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.345.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.349
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.349.cold.1
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.64
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.64.cold.1
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.70
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.70.cold.1
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.73
- __52-[POLoginProcess authenticateTemporaryAccessKeyUser]_block_invoke.73.cold.1
- __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.40
- __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.40.cold.1
- __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.47
- __52-[POLoginProcess authenticateTemporarySmartCardUser]_block_invoke.47.cold.1
- __54-[POAgentAuthenticationProcess isCurrentSSOExtension:]_block_invoke.718
- __54-[POAgentAuthenticationProcess isCurrentSSOExtension:]_block_invoke.718.cold.1
- __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke.55
- __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke.55.cold.1
- __54-[POExtensionAgentProcess isCallerCurrentSSOExtension]_block_invoke.cold.1
- __55-[POExtensionAgentProcess loginUserNameWithCompletion:]_block_invoke.433
- __55-[POExtensionAgentProcess loginUserNameWithCompletion:]_block_invoke.433.cold.1
- __55-[POExtensionAgentProcess setLoginUserName:completion:]_block_invoke.441
- __55-[POExtensionAgentProcess setLoginUserName:completion:]_block_invoke.441.cold.1
- __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.391
- __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.391.cold.1
- __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.394
- __57-[POExtensionAgentProcess resetDeviceKeysWithCompletion:]_block_invoke.394.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.228
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.228.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.229
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.229.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.230
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.230.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.234
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.234.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.238
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.238.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.249
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.249.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.250
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.250.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.251
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.251.cold.1
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.252
- __58-[PODirectoryServices createTemporaryUser:password:error:]_block_invoke.252.cold.1
- __58-[PODirectoryServices verifyLocalAccountPassword:forUser:]_block_invoke.27
- __58-[PODirectoryServices verifyLocalAccountPassword:forUser:]_block_invoke.27.cold.1
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.469
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.469.cold.1
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.472
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.472.cold.1
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.479
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.479.cold.1
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.485
- __58-[POExtensionAgentProcess rotateKeyForKeyType:completion:]_block_invoke.485.cold.1
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.319
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.319.cold.1
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.325
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.325.cold.1
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.331
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.331.cold.1
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.337
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.337.cold.1
- __59-[POAgentAuthenticationProcess handleEncryptionKeyRotation]_block_invoke.337.cold.2
- __59-[POAgentAuthenticationProcess handlePreviousRefreshTokens]_block_invoke.672
- __59-[POAgentAuthenticationProcess handlePreviousRefreshTokens]_block_invoke.672.cold.1
- __59-[POExtensionAgentProcess registrationTokenWithCompletion:]_block_invoke.75
- __59-[POExtensionAgentProcess registrationTokenWithCompletion:]_block_invoke.75.cold.1
- __60-[POAgentAuthenticationProcess handleUnfinishedTGTExchanges]_block_invoke.698
- __60-[POAgentAuthenticationProcess handleUnfinishedTGTExchanges]_block_invoke.698.cold.1
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.124
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.124.cold.1
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.128
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.128.cold.1
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.132
- __60-[PODirectoryServices removePlatformSSOUser:returningError:]_block_invoke.132.cold.1
- __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.87
- __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.87.cold.1
- __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.95
- __60-[PODirectoryServices setAltSecurityIdentity:forIdentifier:]_block_invoke.95.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.156
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.156.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.162
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.162.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.168
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.168.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.174
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.174.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.181
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.181.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.187
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.187.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.193
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.193.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.199
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.199.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.205
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.205.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.211
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.211.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.217
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.217.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.223
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.223.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.229
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.229.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.236
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.236.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.242
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.242.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.248
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.248.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.254
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.254.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.260
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.260.cold.1
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.266
- __60-[POExtensionAgentProcess setLoginConfiguration:completion:]_block_invoke.266.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.275
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.275.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.282
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.282.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.283
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.283.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.284
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.284.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.288
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.288.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.289
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.289.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.299
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.299.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.303
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.303.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.307
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.307.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.311
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.311.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.464
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.464.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.470
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.470.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.476
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.476.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.480
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.480.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.486
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.486.cold.1
- __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.103
- __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.103.cold.1
- __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.99
- __62-[PODirectoryServices setPlatformSSOUniqueIdentifier:forUser:]_block_invoke.99.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.424
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.424.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.430
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.430.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.434
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.434.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.438
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.440
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.440.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.444
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.444.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.448
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.448.cold.1
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.452
- __63-[POAgentAuthenticationProcess handleKeyRequestWithCompletion:]_block_invoke.452.cold.1
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.386
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.386.cold.1
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.392
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.392.cold.1
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.398
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.398.cold.1
- __64-[POAgentAuthenticationProcess checkIfProfilePictureNeedsUpdate]_block_invoke.404
- __64-[POExtensionAgentProcess setUserLoginConfiguration:completion:]_block_invoke.461
- __64-[POExtensionAgentProcess setUserLoginConfiguration:completion:]_block_invoke.461.cold.1
- __65-[POAgentAuthenticationProcess configurationRemovedForExtension:]_block_invoke.520
- __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.324
- __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.324.cold.1
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.283
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.283.cold.1
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.284
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.284.cold.1
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.290
- __65-[POExtensionAgentProcess setCertificateData:keyType:completion:]_block_invoke.290.cold.1
- __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.531
- __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.535
- __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.535.cold.1
- __67-[POAgentAuthenticationProcess handleConfigurationChanged:startup:]_block_invoke.539
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.406
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.406.cold.1
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.409
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.409.cold.1
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.416
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.416.cold.1
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.422
- __67-[POExtensionAgentProcess resetUserSecureEnclaveKeyWithCompletion:]_block_invoke.422.cold.1
- __67-[POExtensionAgentProcess userNeedsReauthenticationWithCompletion:]_block_invoke.369
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.170
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.170.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.174
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.174.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.178
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.178.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.182
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.203
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.203.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.216
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.227
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.230
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.233
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.233.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.237
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.237.cold.1
- __68-[POAgentAuthenticationProcess _doLoginWithPasswordContext:tokenId:]_block_invoke.243
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.547
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.547.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.553
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.553.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.559
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.559.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.565
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.565.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.571
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.571.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.578
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.578.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.584
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.584.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.590
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.590.cold.1
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.596
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke.599
- __68-[POAgentAuthenticationProcess _handleConfigurationChanged:startup:]_block_invoke_2.600
- __68-[POAgentAuthenticationProcess handleKeyUpdatesWithPasswordContext:]_block_invoke.352
- __68-[POAgentAuthenticationProcess handleKeyUpdatesWithPasswordContext:]_block_invoke.352.cold.1
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.496
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.496.cold.1
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.499
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.499.cold.1
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.506
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.506.cold.1
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.513
- __68-[POExtensionAgentProcess completeRotationKeyForKeyType:completion:]_block_invoke.513.cold.1
- __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.684
- __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.684.cold.1
- __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.690
- __69-[POAgentAuthenticationProcess handlePendingSSOTokensWithSharedData:]_block_invoke.690.cold.1
- __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.150
- __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.150.cold.1
- __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.156
- __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.156.cold.1
- __70-[POAgentAuthenticationProcess _doRefreshWithPasswordContext:tokenId:]_block_invoke.163
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.495
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.495.cold.1
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.499
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.499.cold.1
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.504
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.504.cold.1
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.508
- __70-[POAgentAuthenticationProcess handleTokenBindingWithPasswordContext:]_block_invoke.508.cold.1
- __70-[POExtensionAgentProcess userRegistrationsNeedsRepairWithCompletion:]_block_invoke.385
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.314
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.314.cold.1
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.321
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.321.cold.1
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.327
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.327.cold.1
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.337
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.337.cold.1
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.348
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.348.cold.1
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.358
- __71-[POExtensionAgentProcess attestKey:pending:clientDataHash:completion:]_block_invoke.358.cold.1
- __72-[POAgentAuthenticationProcess showAlertMessage:messageText:completion:]_block_invoke.414
- __72-[POExtensionAgentProcess deviceRegistrationsNeedsRepairWithCompletion:]_block_invoke.379
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.608
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.608.cold.1
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.614
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.614.cold.1
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.618
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.618.cold.1
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.624
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.624.cold.1
- __74-[POAgentAuthenticationProcess handleUserNeedsReauthenticationAfterDelay:]_block_invoke.630
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.360
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.360.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.362
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.362.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.367
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.367.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.371
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.371.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.375
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.375.cold.1
- __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.139
- __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.139.cold.1
- __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.143
- __74-[PODirectoryServices addRecord:toGroup:nodeType:nodeName:returningError:]_block_invoke.143.cold.1
- __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.51
- __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.51.cold.1
- __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.52
- __78-[PODirectoryServices _setLocalAccountPasswordForUser:newPassword:node:error:]_block_invoke.52.cold.1
- __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.72
- __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.72.cold.1
- __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.79
- __79-[POAgentAuthenticationProcess _doUnlockForTokenWithCredentialContext:atLogin:]_block_invoke.79.cold.1
- __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.724
- __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.724.cold.1
- __79-[POAgentAuthenticationProcess requestUserAuthenticationWithWindow:completion:]_block_invoke.730
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.153
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.153.cold.1
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.157
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.157.cold.1
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.161
- __79-[PODirectoryServices removeRecord:fromGroup:nodeType:nodeName:returningError:]_block_invoke.161.cold.1
- __81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke.61
- __81-[POAgentAuthenticationProcess doUnlockForPasswordWithCredentialContext:atLogin:]_block_invoke.61.cold.1
- __81-[POAgentAuthenticationProcess requestUserAuthenticationSyncPassword:completion:]_block_invoke.410
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.362
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.362.cold.1
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.368
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.368.cold.1
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.374
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.374.cold.1
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.377
- __82-[POAgentAuthenticationProcess checkIfGroupNamesNeedUpdateForRegistrationManager:]_block_invoke.377.cold.1
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.31
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.31.cold.1
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.35
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.35.cold.1
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.39
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.39.cold.1
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.41
- __88-[PODirectoryServices setLocalAccountPasswordForUser:oldPassword:withNewPassword:error:]_block_invoke.41.cold.1
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.133
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.133.cold.1
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.137
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.137.cold.1
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.141
- __97-[POAgentAuthenticationProcess performLoginForCurrentUserWithPasswordContext:tokenId:forceLogin:]_block_invoke.141.cold.1
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.295
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.295.cold.1
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.299
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.299.cold.1
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.303
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.303.cold.1
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.309
- __98-[POAgentAuthenticationProcess handleUserAuthorizationUsing:userName:tokens:configurationManager:]_block_invoke.309.cold.1
- ___block_descriptor_58_e8_32s40s48s_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48s56bs_e29_v24?0"NSArray"8"NSError"16l
- __block_literal_global.1123
- __block_literal_global.1134
- __block_literal_global.164
- __block_literal_global.219
- __block_literal_global.229
- __block_literal_global.485
- __block_literal_global.489
- __block_literal_global.514
- __block_literal_global.638
- __block_literal_global.722

```
