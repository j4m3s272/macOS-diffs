## PlatformSSO

> `/System/Library/PrivateFrameworks/PlatformSSO.framework/Versions/A/PlatformSSO`

```diff

-483.80.8.0.0
-  __TEXT.__text: 0xb3ef0
-  __TEXT.__auth_stubs: 0x13c0
-  __TEXT.__objc_methlist: 0x443c
-  __TEXT.__const: 0x328
-  __TEXT.__gcc_except_tab: 0x22b0
-  __TEXT.__cstring: 0xd6e8
-  __TEXT.__oslogstring: 0x4f72
+483.100.73.0.0
+  __TEXT.__text: 0xb3cbc
+  __TEXT.__auth_stubs: 0x13a0
+  __TEXT.__objc_methlist: 0x43d4
+  __TEXT.__const: 0x358
+  __TEXT.__gcc_except_tab: 0x2290
+  __TEXT.__cstring: 0xd518
+  __TEXT.__oslogstring: 0x4f32
   __TEXT.__dlopen_cstrs: 0x472
   __TEXT.__swift5_typeref: 0xc2
   __TEXT.__swift5_capture: 0x118

   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_assocty: 0x18
-  __TEXT.__swift5_proto: 0x4
+  __TEXT.__swift5_proto: 0x8
   __TEXT.__swift5_types: 0x8
   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x58
-  __TEXT.__unwind_info: 0x2058
-  __TEXT.__eh_frame: 0x630
-  __TEXT.__objc_classname: 0x445
-  __TEXT.__objc_methname: 0xd8fe
-  __TEXT.__objc_methtype: 0x1f2e
-  __TEXT.__objc_stubs: 0xa4c0
-  __DATA_CONST.__got: 0x650
-  __DATA_CONST.__const: 0x620
+  __TEXT.__unwind_info: 0x1f68
+  __TEXT.__eh_frame: 0x6d8
+  __TEXT.__objc_classname: 0x44b
+  __TEXT.__objc_methname: 0xd8b1
+  __TEXT.__objc_methtype: 0x1fe8
+  __TEXT.__objc_stubs: 0xa880
+  __DATA_CONST.__got: 0x640
+  __DATA_CONST.__const: 0x628
   __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2ff0
+  __DATA_CONST.__objc_selrefs: 0x2fd0
   __DATA_CONST.__objc_protorefs: 0x30
-  __DATA_CONST.__objc_superrefs: 0xe0
+  __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0xa0
-  __AUTH_CONST.__auth_got: 0x9f0
-  __AUTH_CONST.__auth_ptr: 0x48
-  __AUTH_CONST.__const: 0x2378
+  __AUTH_CONST.__auth_got: 0x9e0
+  __AUTH_CONST.__auth_ptr: 0x58
+  __AUTH_CONST.__const: 0x2328
   __AUTH_CONST.__cfstring: 0x60c0
-  __AUTH_CONST.__objc_const: 0x94b8
-  __AUTH_CONST.__objc_intobj: 0x198
+  __AUTH_CONST.__objc_const: 0x9490
+  __AUTH_CONST.__objc_intobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0xd8
   __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH.__objc_data: 0x640
   __DATA.__objc_ivar: 0x3ec
   __DATA.__data: 0x680
-  __DATA.__bss: 0x398
+  __DATA.__bss: 0x3f8
   __DATA_DIRTY.__objc_data: 0x550
-  __DATA_DIRTY.__bss: 0x128
+  __DATA_DIRTY.__bss: 0x120
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/CryptoTokenKit.framework/Versions/A/CryptoTokenKit
   - /System/Library/Frameworks/DeviceCheck.framework/Versions/A/DeviceCheck

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftDarwin.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftOSLog.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 7F226918-B668-310D-BD89-4430DBEC8533
-  Functions: 3260
-  Symbols:   7362
+  UUID: 79BCB700-14AB-33E9-8539-16F7B6FBCC0D
+  Functions: 3265
+  Symbols:   7444
   CStrings:  0
 
Symbols:
+ -[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]
+ -[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:returningTempAccountName:]
+ -[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]
+ -[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:].cold.1
+ -[POConfigurationManager changeTempSessionAccount]
+ -[POConfigurationManager changeTempSessionAccount].cold.1
+ -[POConfigurationManager createTemporaryUserLocalAccountsIfNeeded:]
+ -[POConfigurationManager currentTempSessionAccount]
+ -[POConfigurationManager currentTempSessionAccount].cold.1
+ -[POConfigurationManager isUserLoggedIn:]
+ -[POConfigurationManager resetTemporaryAccountWithName:]
+ -[POConfigurationManager resetTemporaryAccountWithName:].cold.1
+ -[POConfigurationManager saveCurrentUserConfiguration]
+ -[POConfigurationManager saveUserConfiguration:forUserName:]
+ -[POConfigurationManager saveUserConfiguration:forUserName:].cold.1
+ -[POConfigurationManager updateTemporaryAccountWithName:fullName:altSecurityIdentity:]
+ -[POConfigurationManager updateTemporaryAccountWithName:fullName:altSecurityIdentity:].cold.1
+ -[PODaemonConnection changeTempSessionAccountWithCompletion:]
+ -[PODaemonConnection currentTempSessionAccountWithCompletion:]
+ -[PODaemonConnection resetTemporaryAccountWithName:completion:]
+ -[PODaemonConnection saveUserConfiguration:forIdentifier:completion:]
+ -[PODaemonConnection saveUserConfigurationData:forIdentifier:completion:]
+ -[PODaemonConnection updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]
+ -[PODaemonProcess _removeDeviceConfigurationForIdentifier:error:]
+ -[PODaemonProcess _removeLoginConfigurationForIdentifier:error:]
+ -[PODaemonProcess _removeUserConfigurationForIdentifier:error:]
+ -[PODaemonProcess _saveDeviceConfiguration:identifier:error:]
+ -[PODaemonProcess _saveDeviceConfiguration:identifier:error:].cold.1
+ -[PODaemonProcess _saveLoginConfiguration:identifier:error:]
+ -[PODaemonProcess _saveLoginConfiguration:identifier:error:].cold.1
+ -[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:]
+ -[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:].cold.1
+ -[PODaemonProcess changeTempSessionAccountWithCompletion:]
+ -[PODaemonProcess changeTempSessionAccountWithCompletion:].cold.1
+ -[PODaemonProcess currentTempSessionAccountWithCompletion:]
+ -[PODaemonProcess currentTempSessionAccountWithCompletion:].cold.1
+ -[PODaemonProcess handleMigration:].cold.4
+ -[PODaemonProcess handleMigration:].cold.5
+ -[PODaemonProcess handleMigration:].cold.6
+ -[PODaemonProcess resetTemporaryAccount:].cold.1
+ -[PODaemonProcess resetTemporaryAccount:].cold.2
+ -[PODaemonProcess resetTemporaryAccountWithName:completion:]
+ -[PODaemonProcess saveDeviceConfiguration:identifier:completion:].cold.1
+ -[PODaemonProcess saveUserConfiguration:forIdentifier:completion:]
+ -[PODaemonProcess saveUserConfigurationData:forIdentifier:completion:]
+ -[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]
+ -[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:].cold.1
+ GCC_except_table107
+ GCC_except_table112
+ GCC_except_table127
+ GCC_except_table129
+ GCC_except_table131
+ GCC_except_table133
+ GCC_except_table156
+ GCC_except_table157
+ GCC_except_table158
+ GCC_except_table186
+ GCC_except_table192
+ GCC_except_table65
+ GCC_except_table7
+ GCC_except_table81
+ GCC_except_table89
+ GCC_except_table92
+ _CGSSessionCopyAllSessionProperties
+ _OBJC_CLASS_$_POBaseSystemSupport
+ _OBJC_METACLASS_$_POCoreConfigurationUtil
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_17
+ _OUTLINED_FUNCTION_18
+ _OUTLINED_FUNCTION_19
+ _OUTLINED_FUNCTION_20
+ _OUTLINED_FUNCTION_21
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.413
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.413.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.414
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.414.cold.1
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.420
+ __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.420.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.424
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.424.cold.1
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.425
+ __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.425.cold.1
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.287
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.287.cold.1
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.290
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.290.cold.1
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.293
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.293.cold.1
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.296
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.296.cold.1
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.297
+ __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.297.cold.1
+ __128-[POAgentProcess screenDidUnlockWithCredentialContext:smartCardContext:biometricContext:tokenId:atLogin:tokenUnlock:completion:]_block_invoke.340
+ __135-[POConfigurationManager createUser:passwordContext:name:loginUserName:idpIdentifier:isAdmin:groupMembership:returningCreatedUserName:]_block_invoke.180
+ __32-[PODaemonProcess handleStartup]_block_invoke.35
+ __35-[PODaemonProcess handleMigration:]_block_invoke.48
+ __35-[PODaemonProcess handleMigration:]_block_invoke.48.cold.1
+ __35-[PODaemonProcess handleMigration:]_block_invoke.52
+ __35-[PODaemonProcess handleMigration:]_block_invoke.52.cold.1
+ __35-[PODaemonProcess handleMigration:]_block_invoke.61
+ __35-[PODaemonProcess handleMigration:]_block_invoke.61.cold.1
+ __35-[PODaemonProcess handleMigration:]_block_invoke.69
+ __35-[PODaemonProcess handleMigration:]_block_invoke.69.cold.1
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.82
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.82.cold.1
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.86
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.86.cold.1
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.90
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.90.cold.1
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.94
+ __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.94.cold.1
+ __39-[PODaemonConnection _connectToService]_block_invoke.149
+ __39-[PODaemonConnection _connectToService]_block_invoke.149.cold.1
+ __41-[PODaemonProcess removePrebootDirectory]_block_invoke.101
+ __41-[PODaemonProcess removePrebootDirectory]_block_invoke.101.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.496
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.496.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.500
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.500.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.504
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.504.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.508
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.508.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.512
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.512.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.517
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.517.cold.1
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.525
+ __41-[PODaemonProcess resetTemporaryAccount:]_block_invoke.cold.1
+ __45-[PODirectoryServices profilePictureForUser:]_block_invoke.393
+ __45-[PODirectoryServices profilePictureForUser:]_block_invoke.393.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.365
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.365.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.369
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.369.cold.1
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.373
+ __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.373.cold.1
+ __51-[POConfigurationManager currentTempSessionAccount]_block_invoke_2.cold.1
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.300
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.300.cold.1
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.304
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.304.cold.1
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.308
+ __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.308.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.374
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.374.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.378
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.378.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.382
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.382.cold.1
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.386
+ __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.386.cold.1
+ __54-[POConfigurationManager saveCurrentUserConfiguration]_block_invoke.cold.1
+ __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.132
+ __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.136
+ __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.136.cold.1
+ __58-[PODaemonProcess resetStoredConfigurationWithCompletion:]_block_invoke.136
+ __58-[PODaemonProcess resetStoredConfigurationWithCompletion:]_block_invoke.136.cold.1
+ __60-[POConfigurationManager saveUserConfiguration:forUserName:]_block_invoke.143
+ __60-[POConfigurationManager saveUserConfiguration:forUserName:]_block_invoke.cold.1
+ __60-[PODaemonProcess _saveLoginConfiguration:identifier:error:]_block_invoke.158
+ __60-[PODaemonProcess _saveLoginConfiguration:identifier:error:]_block_invoke.158.cold.1
+ __60-[PODaemonProcess _saveLoginConfiguration:identifier:error:]_block_invoke.cold.1
+ __61-[POConfigurationManager removeUserConfigurationForUserName:]_block_invoke.150
+ __61-[PODaemonConnection changeTempSessionAccountWithCompletion:]_block_invoke.cold.1
+ __61-[PODaemonProcess _saveDeviceConfiguration:identifier:error:]_block_invoke.154
+ __61-[PODaemonProcess _saveDeviceConfiguration:identifier:error:]_block_invoke.154.cold.1
+ __61-[PODaemonProcess _saveDeviceConfiguration:identifier:error:]_block_invoke.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.312
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.312.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.319
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.319.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.320
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.320.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.325
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.325.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.326
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.326.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.336
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.336.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.340
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.340.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.344
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.344.cold.1
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.348
+ __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.348.cold.1
+ __62-[PODaemonConnection currentTempSessionAccountWithCompletion:]_block_invoke.cold.1
+ __63-[PODaemonConnection resetTemporaryAccountWithName:completion:]_block_invoke.cold.1
+ __63-[PODaemonProcess _removeUserConfigurationForIdentifier:error:]_block_invoke.150
+ __63-[PODaemonProcess _removeUserConfigurationForIdentifier:error:]_block_invoke.150.cold.1
+ __63-[PODaemonProcess _removeUserConfigurationForIdentifier:error:]_block_invoke.cold.1
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.108
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.108.cold.1
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.113
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.113.cold.1
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.117
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.117.cold.1
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.121
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.121.cold.1
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.125
+ __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.125.cold.1
+ __64-[PODaemonProcess _removeLoginConfigurationForIdentifier:error:]_block_invoke.143
+ __64-[PODaemonProcess _removeLoginConfigurationForIdentifier:error:]_block_invoke.143.cold.1
+ __64-[PODaemonProcess _removeLoginConfigurationForIdentifier:error:]_block_invoke.cold.1
+ __65-[PODaemonProcess _removeDeviceConfigurationForIdentifier:error:]_block_invoke.129
+ __65-[PODaemonProcess _removeDeviceConfigurationForIdentifier:error:]_block_invoke.129.cold.1
+ __65-[PODaemonProcess _removeDeviceConfigurationForIdentifier:error:]_block_invoke.cold.1
+ __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.361
+ __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.361.cold.1
+ __66-[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:]_block_invoke.162
+ __66-[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:]_block_invoke.162.cold.1
+ __66-[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:]_block_invoke.cold.1
+ __67-[POConfigurationManager _tokensForExtensionIdentifier:identifier:]_block_invoke.237
+ __67-[POConfigurationManager _tokensForExtensionIdentifier:identifier:]_block_invoke.237.cold.1
+ __67-[POConfigurationManager createTemporaryUserLocalAccountsIfNeeded:]_block_invoke.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.552
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.552.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.556
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.556.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.562
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.562.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.568
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.568.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.573
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.573.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.579
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.579.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.585
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.585.cold.1
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.591
+ __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.591.cold.1
+ __69-[PODaemonConnection saveUserConfiguration:forIdentifier:completion:]_block_invoke.cold.1
+ __72-[POAgentProcess _saveCredentialForUserName:passwordContext:completion:]_block_invoke.331
+ __72-[POAgentProcess _saveCredentialForUserName:passwordContext:completion:]_block_invoke.331.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.465
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.465.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.471
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.471.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.477
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.477.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.481
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.481.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.487
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.487.cold.1
+ __73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke.cold.1
+ __73-[PODaemonConnection saveUserConfigurationData:forIdentifier:completion:]_block_invoke.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.397
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.397.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.404
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.404.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.408
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.408.cold.1
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.412
+ __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.412.cold.1
+ __75-[POConfigurationManager forceChangePasswordForUser:passwordContext:error:]_block_invoke.167
+ __75-[POConfigurationManager forceChangePasswordForUser:passwordContext:error:]_block_invoke.167.cold.1
+ __79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke.192
+ __79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke.192.cold.1
+ __79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke.199
+ __79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke.199.cold.1
+ __79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke.cold.1
+ __83-[POConfigurationManager _setTokens:identifier:extensionIdentifier:returningError:]_block_invoke.246
+ __83-[POConfigurationManager _setTokens:identifier:extensionIdentifier:returningError:]_block_invoke.246.cold.1
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.303
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.303.cold.1
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.312
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.312.cold.1
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.318
+ __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.318.cold.1
+ __90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.533
+ __90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.533.cold.1
+ __90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.539
+ __90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.539.cold.1
+ __90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.cold.1
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.264
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.264.cold.1
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.276
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.276.cold.1
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.280
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.280.cold.1
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.284
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.284.cold.1
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.288
+ __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.288.cold.1
+ __93-[PODaemonConnection updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke.cold.1
+ __94-[POConfigurationManager forceChangePasswordUsingBootstrapTokenForUser:passwordContext:error:]_block_invoke.176
+ ___144-[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:returningTempAccountName:]_block_invoke
+ ___144-[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:returningTempAccountName:]_block_invoke_2
+ ___41-[PODaemonProcess resetTemporaryAccount:]_block_invoke
+ ___50-[POConfigurationManager changeTempSessionAccount]_block_invoke
+ ___51-[POConfigurationManager currentTempSessionAccount]_block_invoke
+ ___51-[POConfigurationManager currentTempSessionAccount]_block_invoke_2
+ ___54-[POConfigurationManager saveCurrentUserConfiguration]_block_invoke
+ ___56-[POConfigurationManager resetTemporaryAccountWithName:]_block_invoke
+ ___60-[POConfigurationManager saveUserConfiguration:forUserName:]_block_invoke
+ ___60-[PODaemonProcess _saveLoginConfiguration:identifier:error:]_block_invoke
+ ___61-[PODaemonConnection changeTempSessionAccountWithCompletion:]_block_invoke
+ ___61-[PODaemonProcess _saveDeviceConfiguration:identifier:error:]_block_invoke
+ ___62-[PODaemonConnection currentTempSessionAccountWithCompletion:]_block_invoke
+ ___63-[PODaemonConnection resetTemporaryAccountWithName:completion:]_block_invoke
+ ___63-[PODaemonProcess _removeUserConfigurationForIdentifier:error:]_block_invoke
+ ___64-[PODaemonProcess _removeLoginConfigurationForIdentifier:error:]_block_invoke
+ ___65-[PODaemonProcess _removeDeviceConfigurationForIdentifier:error:]_block_invoke
+ ___66-[PODaemonProcess _saveUserConfigurationData:forIdentifier:error:]_block_invoke
+ ___66-[PODaemonProcess saveUserConfiguration:forIdentifier:completion:]_block_invoke
+ ___67-[POConfigurationManager createTemporaryUserLocalAccountsIfNeeded:]_block_invoke
+ ___69-[PODaemonConnection saveUserConfiguration:forIdentifier:completion:]_block_invoke
+ ___73-[POAgentAuthenticationProcess rotateTemporaryAccountPasswordForAccount:]_block_invoke
+ ___73-[PODaemonConnection saveUserConfigurationData:forIdentifier:completion:]_block_invoke
+ ___79-[POConfigurationManager _createTemporaryUserLocalAccount:deviceConfiguration:]_block_invoke
+ ___86-[POConfigurationManager updateTemporaryAccountWithName:fullName:altSecurityIdentity:]_block_invoke
+ ___90-[PODaemonProcess updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke
+ ___93-[PODaemonConnection updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:]_block_invoke
+ ___block_descriptor_56_e8_32s40r48r_e30_v24?0"NSNumber"8"NSError"16l
+ ___block_descriptor_97_e8_32s40s48s56s64s72s80r88r_e5_v8?0l
+ ___block_descriptor_99_e8_32s40s48s56s64s72s80s88bs_e69_v56?0Q8"NSData"16"NSString"24"NSArray"32"NSString"40"NSError"48l
+ ___copy_helper_block_e8_32s40s48s56s64s72s80r88r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80r88r
+ __block_literal_global.159
+ __block_literal_global.167
+ __block_literal_global.498
+ __block_literal_global.502
+ __block_literal_global.555
+ __block_literal_global.817
+ _kCGSSessionUserNameKey
+ _kOldPlatformSSOPrebootConfigurationPath
+ _kPOCurrentTempSessionKey
+ _objc_msgSend$_createTemporaryUserLocalAccount:deviceConfiguration:
+ _objc_msgSend$_removeDeviceConfigurationForIdentifier:error:
+ _objc_msgSend$_removeLoginConfigurationForIdentifier:error:
+ _objc_msgSend$_removeUserConfigurationForIdentifier:error:
+ _objc_msgSend$_saveDeviceConfiguration:identifier:error:
+ _objc_msgSend$_saveLoginConfiguration:identifier:error:
+ _objc_msgSend$_saveUserConfigurationData:forIdentifier:error:
+ _objc_msgSend$_setupPINContext
+ _objc_msgSend$_setupWrapHash
+ _objc_msgSend$_startDeviceRegistration
+ _objc_msgSend$_startUserRegistrationWithCompletionHandler:
+ _objc_msgSend$analyticsForRegistrationType:options:result:
+ _objc_msgSend$authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:returningTempAccountName:
+ _objc_msgSend$buddyTestMode
+ _objc_msgSend$changeTempSessionAccount
+ _objc_msgSend$changeTempSessionAccountWithCompletion:
+ _objc_msgSend$cleanupUserConfigAfterMigrationToShared
+ _objc_msgSend$completeLegacyUserRegistration
+ _objc_msgSend$createContextForUserCredential
+ _objc_msgSend$createOrRepairDeviceConfigurationWithError:
+ _objc_msgSend$createOrRepairUserConfigurationWithError:
+ _objc_msgSend$createTemporaryUserLocalAccountsIfNeeded:
+ _objc_msgSend$createUserConfigurationForBuddyUser
+ _objc_msgSend$currentTempSessionAccount
+ _objc_msgSend$currentTempSessionAccountWithCompletion:
+ _objc_msgSend$decimalValue
+ _objc_msgSend$decryptTemporaryAccountCredentialForAccount:
+ _objc_msgSend$enablePlatformSSORulesAndDefaultsIfNeeded:
+ _objc_msgSend$enableRegistrationDuringSetup
+ _objc_msgSend$encryptAndSaveTemporaryAccountCredential:account:
+ _objc_msgSend$failDeviceRegistrationPostRegistrationWithUserInteractionAllowed:
+ _objc_msgSend$findExistingSmartCardBinding
+ _objc_msgSend$handleAuthorizationForNewUsers
+ _objc_msgSend$handleBindingForNewPasswordAccounts
+ _objc_msgSend$handleUserAuthorizationForRegistration
+ _objc_msgSend$hasTemporaryAccountCredentialForAccount:
+ _objc_msgSend$isNewSecureEnclaveUser
+ _objc_msgSend$isUserLoggedIn:
+ _objc_msgSend$newUserBindingComplete
+ _objc_msgSend$objectAtIndex:
+ _objc_msgSend$prebootConfigurationPath
+ _objc_msgSend$prebootResetPath
+ _objc_msgSend$prebootVolumePathForUUID:shouldUnmount:
+ _objc_msgSend$registerDefaults:
+ _objc_msgSend$removeBindingForNonPasswordAuth
+ _objc_msgSend$removeUserConfigurationForUserName:
+ _objc_msgSend$requestAndBindSmartCardForUser
+ _objc_msgSend$resetTemporaryAccountWithName:
+ _objc_msgSend$resetTemporaryAccountWithName:completion:
+ _objc_msgSend$rotateTemporaryAccountPasswordForAccount:
+ _objc_msgSend$saveCurrentUserConfiguration
+ _objc_msgSend$saveUserConfiguration:forIdentifier:completion:
+ _objc_msgSend$saveUserConfiguration:forUserName:
+ _objc_msgSend$saveUserConfigurationData:forIdentifier:completion:
+ _objc_msgSend$saveValuesInContextForTemporarySession:
+ _objc_msgSend$setCredentialTransferCompleted:
+ _objc_msgSend$setJwksCache:forExtensionIdentifier:
+ _objc_msgSend$setNewSecureEnclaveUser:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$setRunningInBuddy:
+ _objc_msgSend$set_setupPINContext:
+ _objc_msgSend$set_setupWrapHash:
+ _objc_msgSend$setupDeviceRegistrationOptions
+ _objc_msgSend$setupUserRegistrationOptions
+ _objc_msgSend$showRegistrationStatus:
+ _objc_msgSend$storeCredentialAndUpdatePasswordHint
+ _objc_msgSend$systemVolumeDiskIdentifierForVolumeGroupIdentifier:
+ _objc_msgSend$temporarySessionAccounts
+ _objc_msgSend$updateTemporaryAccountWithName:fullName:altSecurityIdentity:
+ _objc_msgSend$updateTemporaryAccountWithName:fullName:altSecurityIdentity:completion:
+ _objc_msgSend$volumeUUID
- +[POConfigurationUtil platformSSOEnabled].cold.2
- +[POConfigurationUtil platformSSOTriggerFile]
- +[POConfigurationUtil updateTriggerFile]
- +[POConfigurationUtil updateTriggerFile].cold.1
- +[POConfigurationUtil updateTriggerFile].cold.2
- +[POConfigurationUtil updateTriggerFile].cold.3
- +[PODaemonProcess _prebootSyncQueue]
- +[PODaemonProcess _prebootSyncQueue].cold.1
- +[PODaemonProcess setSyncPending:]
- +[PODaemonProcess setSyncTimer:]
- +[PODaemonProcess syncPending]
- +[PODaemonProcess syncTimer]
- -[POAgentAuthenticationProcess rotateTemporaryAccountPassword]
- -[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:]
- -[POConfigurationManager createTempUserHomeDirectory]
- -[POConfigurationManager createTempUserHomeDirectory].cold.1
- -[POConfigurationManager createTemporaryUserLocalAccount:]
- -[POConfigurationManager createTemporaryUserLocalAccount:].cold.1
- -[POConfigurationManager resetTemporaryAccount]
- -[POConfigurationManager resetTemporaryAccount].cold.1
- -[POConfigurationManager saveCurrentUserConfigurationAndSyncToPreboot:]
- -[POConfigurationManager saveDeviceConfigurationSyncAllConfigToPreboot:]
- -[POConfigurationManager saveDeviceConfigurationSyncAllConfigToPreboot:].cold.1
- -[POConfigurationManager saveUserConfiguration:forUserName:syncToPreboot:]
- -[POConfigurationManager saveUserConfiguration:forUserName:syncToPreboot:].cold.1
- -[POConfigurationManager updateTemporaryAccountName:altSecurityIdentity:]
- -[POConfigurationManager updateTemporaryAccountName:altSecurityIdentity:].cold.1
- -[PODaemonConnection createTempUserHomeDirectory:]
- -[PODaemonConnection resetTemporaryAccount:]
- -[PODaemonConnection saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:]
- -[PODaemonConnection saveUserConfiguration:forIdentifier:syncToPreboot:completion:]
- -[PODaemonConnection saveUserConfigurationData:forIdentifier:syncToPreboot:completion:]
- -[PODaemonConnection updateTemporaryAccountName:altSecurityIdentity:completion:]
- -[PODaemonProcess _removeDeviceConfigurationForIdentifier:syncToPreboot:error:]
- -[PODaemonProcess _removeLoginConfigurationForIdentifier:syncToPreboot:error:]
- -[PODaemonProcess _removeUserConfigurationForIdentifier:syncToPreboot:error:]
- -[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:]
- -[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:].cold.1
- -[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:]
- -[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:].cold.1
- -[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:]
- -[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:].cold.1
- -[PODaemonProcess _syncStorageKit]
- -[PODaemonProcess createTempUserHomeDirectory:]
- -[PODaemonProcess createTempUserHomeDirectory:].cold.1
- -[PODaemonProcess notifyStorageKit]
- -[PODaemonProcess notifyStorageKit].cold.1
- -[PODaemonProcess notifyStorageKit].cold.2
- -[PODaemonProcess resetTemporaryAccount]
- -[PODaemonProcess resetTemporaryAccount].cold.1
- -[PODaemonProcess resetTemporaryAccount].cold.2
- -[PODaemonProcess saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:]
- -[PODaemonProcess saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:].cold.1
- -[PODaemonProcess saveUserConfiguration:forIdentifier:syncToPreboot:completion:]
- -[PODaemonProcess saveUserConfigurationData:forIdentifier:syncToPreboot:completion:]
- -[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]
- -[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:].cold.1
- -[PODirectoryServices createTempUserHomeDirectory]
- -[PODirectoryServices createTempUserHomeDirectory].cold.1
- GCC_except_table103
- GCC_except_table109
- GCC_except_table111
- GCC_except_table113
- GCC_except_table150
- GCC_except_table173
- GCC_except_table201
- GCC_except_table214
- GCC_except_table43
- GCC_except_table51
- GCC_except_table61
- GCC_except_table64
- GCC_except_table79
- GCC_except_table83
- GCC_except_table87
- GCC_except_table91
- GCC_except_table94
- _OBJC_CLASS_$_SKAPFSDisk
- _OBJC_CLASS_$_SKManager
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.417
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.417.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.418
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.418.cold.1
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.422
- __111-[PODirectoryServices _setGroups:groupNodeType:groupNodeName:forUser:userNodeType:userNodeName:returningError:]_block_invoke.422.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.428
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.428.cold.1
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.429
- __113-[PODirectoryServices isUser:userNodeType:userNodeName:memberofGroup:groupNodeType:groupNodeName:returningError:]_block_invoke.429.cold.1
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.275
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.275.cold.1
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.281
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.281.cold.1
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.285
- __125-[POAgentProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:completion:]_block_invoke.285.cold.1
- __128-[POAgentProcess screenDidUnlockWithCredentialContext:smartCardContext:biometricContext:tokenId:atLogin:tokenUnlock:completion:]_block_invoke.328
- __135-[POConfigurationManager createUser:passwordContext:name:loginUserName:idpIdentifier:isAdmin:groupMembership:returningCreatedUserName:]_block_invoke.186
- __32-[PODaemonProcess handleStartup]_block_invoke.33
- __34-[PODaemonProcess _syncStorageKit]_block_invoke.125
- __34-[PODaemonProcess _syncStorageKit]_block_invoke.125.cold.1
- __34-[PODaemonProcess _syncStorageKit]_block_invoke.cold.1
- __34-[PODaemonProcess _syncStorageKit]_block_invoke.cold.2
- __34-[PODaemonProcess _syncStorageKit]_block_invoke.cold.3
- __34-[PODaemonProcess _syncStorageKit]_block_invoke_2.cold.1
- __35-[PODaemonProcess handleMigration:]_block_invoke.47
- __35-[PODaemonProcess handleMigration:]_block_invoke.47.cold.1
- __35-[PODaemonProcess handleMigration:]_block_invoke.51
- __35-[PODaemonProcess handleMigration:]_block_invoke.51.cold.1
- __35-[PODaemonProcess notifyStorageKit]_block_invoke.cold.1
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.68
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.68.cold.1
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.72
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.72.cold.1
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.76
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.76.cold.1
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.80
- __36-[PODaemonProcess _setupPrebootKeys]_block_invoke.80.cold.1
- __39-[PODaemonConnection _connectToService]_block_invoke.148
- __39-[PODaemonConnection _connectToService]_block_invoke.148.cold.1
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.12
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.12.cold.1
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.18
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.18.cold.1
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.25
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.25.cold.1
- __40+[POConfigurationUtil updateTriggerFile]_block_invoke.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.496
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.496.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.500
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.500.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.504
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.504.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.508
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.508.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.512
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.512.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.517
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.517.cold.1
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.525
- __40-[PODaemonProcess resetTemporaryAccount]_block_invoke.cold.1
- __41-[PODaemonProcess removePrebootDirectory]_block_invoke.90
- __41-[PODaemonProcess removePrebootDirectory]_block_invoke.90.cold.1
- __44-[PODaemonConnection resetTemporaryAccount:]_block_invoke.cold.1
- __45-[PODirectoryServices profilePictureForUser:]_block_invoke.395
- __45-[PODirectoryServices profilePictureForUser:]_block_invoke.395.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.367
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.367.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.371
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.371.cold.1
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.375
- __47-[PODirectoryServices updateFullName:forGroup:]_block_invoke.375.cold.1
- __50-[PODaemonConnection createTempUserHomeDirectory:]_block_invoke.cold.1
- __50-[PODirectoryServices createTempUserHomeDirectory]_block_invoke.cold.1
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.302
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.302.cold.1
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.306
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.306.cold.1
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.310
- __52-[PODirectoryServices _removeAllPlatformSSORecords:]_block_invoke.310.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.376
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.376.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.380
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.380.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.384
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.384.cold.1
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.388
- __52-[PODirectoryServices updateProfilePicture:forUser:]_block_invoke.388.cold.1
- __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.138
- __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.142
- __55-[POConfigurationManager userConfigurationForUserName:]_block_invoke.142.cold.1
- __58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke.195
- __58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke.195.cold.1
- __58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke.202
- __58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke.202.cold.1
- __58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke.cold.1
- __61-[POConfigurationManager removeUserConfigurationForUserName:]_block_invoke.156
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.314
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.314.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.322
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.322.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.323
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.323.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.327
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.327.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.328
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.328.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.338
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.338.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.342
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.342.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.346
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.346.cold.1
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.350
- __61-[PODirectoryServices createOrUpdateAdminGroups:otherGroups:]_block_invoke.350.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.465
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.465.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.471
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.471.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.477
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.477.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.481
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.481.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.487
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.487.cold.1
- __62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke.cold.1
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.102
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.102.cold.1
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.106
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.106.cold.1
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.110
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.110.cold.1
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.114
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.114.cold.1
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.97
- __64-[PODaemonProcess _handlePrebootDataWithDeviceContiguratonData:]_block_invoke.97.cold.1
- __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.363
- __65-[PODirectoryServices removePlatformSSOAdminGroupReturningError:]_block_invoke.363.cold.1
- __67-[POConfigurationManager _tokensForExtensionIdentifier:identifier:]_block_invoke.227
- __67-[POConfigurationManager _tokensForExtensionIdentifier:identifier:]_block_invoke.227.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.554
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.554.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.558
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.558.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.564
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.564.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.570
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.570.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.575
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.575.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.581
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.581.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.587
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.587.cold.1
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.593
- __68-[PODaemonProcess _configurationChanged:removedExtensionIdentifier:]_block_invoke.593.cold.1
- __71-[POConfigurationManager saveCurrentUserConfigurationAndSyncToPreboot:]_block_invoke.cold.1
- __72-[POAgentProcess _saveCredentialForUserName:passwordContext:completion:]_block_invoke.319
- __72-[POAgentProcess _saveCredentialForUserName:passwordContext:completion:]_block_invoke.319.cold.1
- __74-[POConfigurationManager saveUserConfiguration:forUserName:syncToPreboot:]_block_invoke.149
- __74-[POConfigurationManager saveUserConfiguration:forUserName:syncToPreboot:]_block_invoke.cold.1
- __74-[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:]_block_invoke.158
- __74-[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:]_block_invoke.158.cold.1
- __74-[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:]_block_invoke.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.401
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.401.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.406
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.406.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.410
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.410.cold.1
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.414
- __74-[PODirectoryServices _updateSearchPolicyToAddPlatformSSO:returningError:]_block_invoke.414.cold.1
- __75-[POConfigurationManager forceChangePasswordForUser:passwordContext:error:]_block_invoke.173.cold.1
- __75-[POConfigurationManager forceChangePasswordForUser:passwordContext:error:]_block_invoke.179
- __75-[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:]_block_invoke.154
- __75-[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:]_block_invoke.154.cold.1
- __75-[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:]_block_invoke.cold.1
- __77-[PODaemonProcess _removeUserConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.150
- __77-[PODaemonProcess _removeUserConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.150.cold.1
- __77-[PODaemonProcess _removeUserConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.cold.1
- __77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.533
- __77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.533.cold.1
- __77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.539
- __77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.539.cold.1
- __77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.cold.1
- __78-[PODaemonProcess _removeLoginConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.143
- __78-[PODaemonProcess _removeLoginConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.143.cold.1
- __78-[PODaemonProcess _removeLoginConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.cold.1
- __79-[PODaemonProcess _removeDeviceConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.133
- __79-[PODaemonProcess _removeDeviceConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.133.cold.1
- __79-[PODaemonProcess _removeDeviceConfigurationForIdentifier:syncToPreboot:error:]_block_invoke.cold.1
- __80-[PODaemonConnection updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke.cold.1
- __80-[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:]_block_invoke.162
- __80-[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:]_block_invoke.162.cold.1
- __80-[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:]_block_invoke.cold.1
- __83-[POConfigurationManager _setTokens:identifier:extensionIdentifier:returningError:]_block_invoke.236
- __83-[POConfigurationManager _setTokens:identifier:extensionIdentifier:returningError:]_block_invoke.236.cold.1
- __83-[PODaemonConnection saveUserConfiguration:forIdentifier:syncToPreboot:completion:]_block_invoke.cold.1
- __87-[PODaemonConnection saveUserConfigurationData:forIdentifier:syncToPreboot:completion:]_block_invoke.cold.1
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.288
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.288.cold.1
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.291
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.291.cold.1
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.294
- __88-[POAgentProcess verifyUserAccount:passwordContext:smartCardContext:tokenId:completion:]_block_invoke.306.cold.1
- __90-[PODaemonConnection saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:]_block_invoke.cold.1
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.254
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.254.cold.1
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.260
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.260.cold.1
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.266
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.266.cold.1
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.274
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.274.cold.1
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.278
- __93-[POConfigurationManager handleUpdatingGroupsAndAuthorizationForProfile:deviceConfiguration:]_block_invoke.278.cold.1
- __94-[POConfigurationManager forceChangePasswordUsingBootstrapTokenForUser:passwordContext:error:]_block_invoke.182
- __OBJC_$_CLASS_METHODS_PODaemonProcess
- __OBJC_$_CLASS_PROP_LIST_PODaemonProcess
- ___119-[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:]_block_invoke
- ___119-[POAuthPluginProcess authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:]_block_invoke_2
- ___34-[PODaemonProcess _syncStorageKit]_block_invoke
- ___34-[PODaemonProcess _syncStorageKit]_block_invoke_2
- ___35-[PODaemonProcess notifyStorageKit]_block_invoke
- ___36+[PODaemonProcess _prebootSyncQueue]_block_invoke
- ___40+[POConfigurationUtil updateTriggerFile]_block_invoke
- ___40-[PODaemonProcess resetTemporaryAccount]_block_invoke
- ___44-[PODaemonConnection resetTemporaryAccount:]_block_invoke
- ___47-[POConfigurationManager resetTemporaryAccount]_block_invoke
- ___50-[PODaemonConnection createTempUserHomeDirectory:]_block_invoke
- ___50-[PODirectoryServices createTempUserHomeDirectory]_block_invoke
- ___53-[POConfigurationManager createTempUserHomeDirectory]_block_invoke
- ___58-[POConfigurationManager createTemporaryUserLocalAccount:]_block_invoke
- ___62-[POAgentAuthenticationProcess rotateTemporaryAccountPassword]_block_invoke
- ___71-[POConfigurationManager saveCurrentUserConfigurationAndSyncToPreboot:]_block_invoke
- ___72-[POConfigurationManager saveDeviceConfigurationSyncAllConfigToPreboot:]_block_invoke
- ___73-[POConfigurationManager updateTemporaryAccountName:altSecurityIdentity:]_block_invoke
- ___74-[POConfigurationManager saveUserConfiguration:forUserName:syncToPreboot:]_block_invoke
- ___74-[PODaemonProcess _saveLoginConfiguration:identifier:syncToPreboot:error:]_block_invoke
- ___75-[PODaemonProcess _saveDeviceConfiguration:identifier:syncToPreboot:error:]_block_invoke
- ___77-[PODaemonProcess _removeUserConfigurationForIdentifier:syncToPreboot:error:]_block_invoke
- ___77-[PODaemonProcess updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke
- ___78-[PODaemonProcess _removeLoginConfigurationForIdentifier:syncToPreboot:error:]_block_invoke
- ___79-[PODaemonProcess _removeDeviceConfigurationForIdentifier:syncToPreboot:error:]_block_invoke
- ___80-[PODaemonConnection updateTemporaryAccountName:altSecurityIdentity:completion:]_block_invoke
- ___80-[PODaemonProcess _saveUserConfigurationData:forIdentifier:syncToPreboot:error:]_block_invoke
- ___80-[PODaemonProcess saveUserConfiguration:forIdentifier:syncToPreboot:completion:]_block_invoke
- ___83-[PODaemonConnection saveUserConfiguration:forIdentifier:syncToPreboot:completion:]_block_invoke
- ___87-[PODaemonConnection saveUserConfigurationData:forIdentifier:syncToPreboot:completion:]_block_invoke
- ___90-[PODaemonConnection saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:]_block_invoke
- ___block_descriptor_48_e8_32r40r_e17_v16?0"NSError"8l
- ___block_descriptor_48_e8_32s40r_e17_v16?0"NSTimer"8l
- ___block_descriptor_89_e8_32s40s48s56s64s72s80r_e5_v8?0l
- ___block_descriptor_98_e8_32s40s48s56s64s72s80s88bs_e69_v56?0Q8"NSData"16"NSString"24"NSArray"32"NSString"40"NSError"48l
- ___copy_helper_block_e8_32s40s48s56s64s72s80r
- ___destroy_helper_block_e8_32s40s48s56s64s72s80r
- __block_literal_global.165
- __block_literal_global.166
- __block_literal_global.29
- __block_literal_global.401
- __block_literal_global.486
- __block_literal_global.490
- __block_literal_global.558
- __block_literal_global.830
- __syncLock
- __syncPending
- __syncTimer
- _kPlatformSSOConfigurationPath
- _kPlatformSSOPrebootConfigurationPath
- _kPlatformSSOTriggerFileName
- _objc_msgSend$_prebootSyncQueue
- _objc_msgSend$_removeDeviceConfigurationForIdentifier:syncToPreboot:error:
- _objc_msgSend$_removeLoginConfigurationForIdentifier:syncToPreboot:error:
- _objc_msgSend$_removeUserConfigurationForIdentifier:syncToPreboot:error:
- _objc_msgSend$_saveDeviceConfiguration:identifier:syncToPreboot:error:
- _objc_msgSend$_saveLoginConfiguration:identifier:syncToPreboot:error:
- _objc_msgSend$_saveUserConfigurationData:forIdentifier:syncToPreboot:error:
- _objc_msgSend$_syncStorageKit
- _objc_msgSend$authenticateTemporaryUserAccount:forLogin:passwordContext:smartCardContext:tokenId:loginContext:
- _objc_msgSend$contentsOfDirectoryAtPath:error:
- _objc_msgSend$createTempUserHomeDirectory
- _objc_msgSend$createTempUserHomeDirectory:
- _objc_msgSend$createTemporaryUserLocalAccount:
- _objc_msgSend$decryptTemporaryAccountCredential
- _objc_msgSend$diskForPath:
- _objc_msgSend$encryptAndSaveTemporaryAccountCredential:
- _objc_msgSend$fileExistsAtPath:
- _objc_msgSend$hasTemporaryAccountCredential
- _objc_msgSend$mainRunLoop
- _objc_msgSend$notifyStorageKit
- _objc_msgSend$platformSSOTriggerFile
- _objc_msgSend$removeItemAtPath:error:
- _objc_msgSend$resetTemporaryAccount
- _objc_msgSend$rotateTemporaryAccountPassword
- _objc_msgSend$saveCurrentUserConfigurationAndSyncToPreboot:
- _objc_msgSend$saveDeviceConfigurationSyncAllConfigToPreboot:
- _objc_msgSend$saveDeviceConfigurationSyncAllConfigToPreboot:identifier:completion:
- _objc_msgSend$saveUserConfiguration:forIdentifier:syncToPreboot:completion:
- _objc_msgSend$saveUserConfiguration:forUserName:syncToPreboot:
- _objc_msgSend$saveUserConfigurationData:forIdentifier:syncToPreboot:completion:
- _objc_msgSend$saveValuesInContextForTemporarySession
- _objc_msgSend$setSyncPending:
- _objc_msgSend$setSyncTimer:
- _objc_msgSend$syncPending
- _objc_msgSend$syncSharedManager
- _objc_msgSend$syncTimer
- _objc_msgSend$timerWithTimeInterval:repeats:block:
- _objc_msgSend$updatePrebootWithProgress:withCompletionBlock:
- _objc_msgSend$updateTemporaryAccountName:altSecurityIdentity:
- _objc_msgSend$updateTemporaryAccountName:altSecurityIdentity:completion:
- _objc_msgSend$writeToFile:options:error:
- _objc_retainAutoreleaseReturnValue
- _prebootSyncQueue.onceToken
- _prebootSyncQueue.queue

```
