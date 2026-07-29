## PlatformSSOCore

> `/System/Library/PrivateFrameworks/PlatformSSOCore.framework/Versions/A/PlatformSSOCore`

```diff

-483.80.8.0.0
-  __TEXT.__text: 0xd15bc
+483.100.73.0.0
+  __TEXT.__text: 0xd122c
   __TEXT.__auth_stubs: 0x2130
-  __TEXT.__objc_methlist: 0x6b38
-  __TEXT.__const: 0x1990
-  __TEXT.__cstring: 0xe3c1
-  __TEXT.__oslogstring: 0x415d
-  __TEXT.__gcc_except_tab: 0x12b4
+  __TEXT.__objc_methlist: 0x6bd8
+  __TEXT.__const: 0x1a00
+  __TEXT.__cstring: 0xe367
+  __TEXT.__oslogstring: 0x417d
+  __TEXT.__gcc_except_tab: 0x12c8
   __TEXT.__dlopen_cstrs: 0x2fc
-  __TEXT.__swift5_typeref: 0x1cc
+  __TEXT.__swift5_typeref: 0x1d8
   __TEXT.__constg_swiftt: 0x384
   __TEXT.__swift5_reflstr: 0x146
   __TEXT.__swift5_fieldmd: 0x128

   __TEXT.__swift5_capture: 0x30
   __TEXT.__swift_as_entry: 0x8
   __TEXT.__swift_as_ret: 0x8
-  __TEXT.__unwind_info: 0x2a50
-  __TEXT.__eh_frame: 0x7b0
-  __TEXT.__objc_classname: 0xe69
-  __TEXT.__objc_methname: 0xe956
-  __TEXT.__objc_methtype: 0x3082
-  __TEXT.__objc_stubs: 0x8da0
-  __DATA_CONST.__got: 0xa88
-  __DATA_CONST.__const: 0x1fb0
+  __TEXT.__unwind_info: 0x2be8
+  __TEXT.__eh_frame: 0x748
+  __TEXT.__objc_classname: 0x10c4
+  __TEXT.__objc_methname: 0xed87
+  __TEXT.__objc_methtype: 0x31c4
+  __TEXT.__objc_stubs: 0x9120
+  __DATA_CONST.__got: 0xa98
+  __DATA_CONST.__const: 0x1fd0
   __DATA_CONST.__objc_classlist: 0x508
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3270
+  __DATA_CONST.__objc_selrefs: 0x3308
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x58
   __AUTH_CONST.__auth_got: 0x10a8
   __AUTH_CONST.__auth_ptr: 0x1b0
-  __AUTH_CONST.__const: 0x1b58
-  __AUTH_CONST.__cfstring: 0x8380
-  __AUTH_CONST.__objc_const: 0x15720
+  __AUTH_CONST.__const: 0x1bb8
+  __AUTH_CONST.__cfstring: 0x8440
+  __AUTH_CONST.__objc_const: 0x15780
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x30f8
   __AUTH.__data: 0x1a0
-  __DATA.__objc_ivar: 0x6c0
-  __DATA.__data: 0x1148
+  __DATA.__objc_ivar: 0x6c8
+  __DATA.__data: 0x1160
   __DATA.__bss: 0xf88
   __DATA.__common: 0x89
   __DATA_DIRTY.__objc_data: 0x6e0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: E74C8543-16F0-35C2-B1BA-ADAE8980546B
-  Functions: 4723
-  Symbols:   10081
+  UUID: F35B009D-8C25-395B-A39D-204FAC5048F0
+  Functions: 4848
+  Symbols:   10331
   CStrings:  0
 
Symbols:
+ +[POCoreConfigurationUtil _platformSSOOldTriggerFile]
+ +[POCoreConfigurationUtil platformSSOBaseSystemDevModeTriggerFilePath]
+ +[POCoreConfigurationUtil platformSSOBaseSystemTriggerFilePath]
+ +[POCoreConfigurationUtil platformSSODevModeTriggerFilePath]
+ +[POCoreConfigurationUtil platformSSOTriggerFilePath]
+ -[POConfigurationCoreManager temporarySessionAccounts]
+ -[PODaemonCoreProcess _pssoSystemConfigurationPathFromPreboot]
+ -[PODaemonCoreProcess _pssoSystemConfigurationPathFromPreboot].cold.1
+ -[PODaemonCoreProcess prebootConfigurationPath]
+ -[PODaemonCoreProcess prebootResetPath]
+ -[PODaemonCoreProcess setUseOldPrebootPath:]
+ -[PODaemonCoreProcess useOldPrebootPath]
+ -[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]
+ -[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:].cold.1
+ -[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:]
+ -[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:].cold.1
+ -[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:account:]
+ -[PODeviceConfiguration hasTemporaryAccountCredentialForAccount:]
+ -[PODeviceConfiguration setTemporaryAccountCredentials:]
+ -[PODeviceConfiguration temporaryAccountCredentials]
+ -[POLoginProcessBase saveValuesInContextForNewUser:]
+ -[POLoginProcessBase saveValuesInContextForTemporarySession:]
+ GCC_except_table115
+ GCC_except_table179
+ OBJC_IVAR_$_POConfigurationCoreManager._temporarySessionAccounts
+ OBJC_IVAR_$_PODaemonCoreProcess._useOldPrebootPath
+ OBJC_IVAR_$_PODeviceConfiguration._temporaryAccountCredentials
+ _ACMContextCredentialGetPropertyEx
+ _LibCall_ACMSecContextCopyCredentialsArrayEx
+ _LibCall_ACMSecCredentialsArrayDelete
+ _LibSer_ContextCredentialGetPropertyEx_Deserialize
+ _LibSer_ContextCredentialGetPropertyEx_GetSize
+ _LibSer_ContextCredentialGetPropertyEx_Serialize
+ _OBJC_CLASS_$_ADMUser
+ _OUTLINED_FUNCTION_76
+ _OUTLINED_FUNCTION_77
+ _OUTLINED_FUNCTION_78
+ _OUTLINED_FUNCTION_79
+ _OUTLINED_FUNCTION_80
+ _OUTLINED_FUNCTION_81
+ _OUTLINED_FUNCTION_82
+ _OUTLINED_FUNCTION_83
+ _OUTLINED_FUNCTION_84
+ _OUTLINED_FUNCTION_85
+ _OUTLINED_FUNCTION_86
+ _OUTLINED_FUNCTION_87
+ _OUTLINED_FUNCTION_88
+ _OUTLINED_FUNCTION_89
+ __38-[PODeviceConfiguration initWithData:]_block_invoke.191
+ __38-[PODeviceConfiguration initWithData:]_block_invoke.196
+ __44+[POCoreConfigurationUtil updateTriggerFile]_block_invoke.32
+ __44+[POCoreConfigurationUtil updateTriggerFile]_block_invoke.32.cold.1
+ __48-[PODeviceConfiguration setDeviceEncryptionKey:]_block_invoke_2.cold.1
+ __49-[POConfigurationCoreManager deviceConfiguration]_block_invoke.84
+ __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.44
+ __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.44.cold.1
+ __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.50
+ __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.50.cold.1
+ __52-[PODaemonCoreProcess copyPrebootKeysForVolumeUUID:]_block_invoke.23
+ __52-[PODaemonCoreProcess copyPrebootKeysForVolumeUUID:]_block_invoke.23.cold.1
+ __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.100
+ __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.100.cold.1
+ __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.104
+ __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.104.cold.1
+ __54-[POConfigurationCoreManager currentUserConfiguration]_block_invoke.69
+ __54-[POConfigurationCoreManager currentUserConfiguration]_block_invoke.69.cold.1
+ __54-[PODeviceConfiguration dataRepresentationForDisplay:]_block_invoke.178
+ __54-[PODeviceConfiguration dataRepresentationForDisplay:]_block_invoke.178.cold.1
+ __55-[POConfigurationCoreManager currentLoginConfiguration]_block_invoke.77
+ __55-[POConfigurationCoreManager currentLoginConfiguration]_block_invoke.77.cold.1
+ __56-[POConfigurationCoreManager currentDeviceConfiguration]_block_invoke.73
+ __56-[POConfigurationCoreManager currentDeviceConfiguration]_block_invoke.73.cold.1
+ __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.100
+ __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.104
+ __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.104.cold.1
+ __56-[PODaemonCoreProcess initWithXPCConnection:baseSystem:]_block_invoke.12
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33.cold.1
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.37
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.37.cold.1
+ __59+[PODaemonCoreProcess createPrebootKey:encryptedKey:error:]_block_invoke.35
+ __59+[PODaemonCoreProcess createPrebootKey:encryptedKey:error:]_block_invoke.35.cold.1
+ __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.89
+ __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.93
+ __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.93.cold.1
+ __63-[POConfigurationCoreManager savePendingSSOTokens:forUserName:]_block_invoke.118
+ __63-[POConfigurationCoreManager saveStashedSSOTokens:forUserName:]_block_invoke.126
+ __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.140
+ __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.140.cold.1
+ __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.144
+ __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.144.cold.1
+ __66-[POConfigurationCoreManager retrievePendingSSOTokensForUserName:]_block_invoke.122
+ __66-[POConfigurationCoreManager retrieveStashedSSOTokensForUserName:]_block_invoke.130
+ __67-[POConfigurationCoreManager updateLoginTypeForUserName:loginType:]_block_invoke.117
+ __69-[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:]_block_invoke.64
+ __69-[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:]_block_invoke.64.cold.1
+ __69-[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:]_block_invoke.cold.1
+ __71-[POConfigurationCoreManager saveStashedDecryptionContext:forUserName:]_block_invoke.134
+ __73-[PODaemonCoreProcess verifyTokenForUserName:passwordContext:completion:]_block_invoke.154
+ __73-[PODaemonCoreProcess verifyTokenForUserName:passwordContext:completion:]_block_invoke.154.cold.1
+ __74-[POConfigurationCoreManager retrieveStashedDecryptionContextForUserName:]_block_invoke.135
+ __79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke.48
+ __79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke.48.cold.1
+ __79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke.54
+ __79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke.54.cold.1
+ __79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke.cold.1
+ __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.109
+ __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.109.cold.1
+ __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.115
+ ___48-[PODeviceConfiguration setDeviceEncryptionKey:]_block_invoke_2
+ ___69-[PODeviceConfiguration decryptTemporaryAccountCredentialForAccount:]_block_invoke
+ ___79-[PODeviceConfiguration _encryptAndSaveTemporaryAccountCredential:account:key:]_block_invoke
+ ___block_descriptor_41_e8_32s_e33_v32?0"NSString"8"NSData"16^B24l
+ ___block_descriptor_48_e8_32s_e25_v32?0"NSString"8Q16^B24l
+ ___der_key_keybag_type
+ __block_descriptor_tmp.170
+ __block_literal_global.172
+ __block_literal_global.237
+ __block_literal_global.338
+ __block_literal_global.492
+ __block_literal_global.63
+ __swift_dead_method_stub
+ _der_key_keybag_type
+ _kOldPlatformSSOPrebootConfigurationPath
+ _kPlatformSSOPrebootResetPath
+ _kTemporaryUserAccountName1
+ _kTemporaryUserAccountName2
+ _objc_msgSend$_encryptAndSaveTemporaryAccountCredential:account:key:
+ _objc_msgSend$_platformSSOOldTriggerFile
+ _objc_msgSend$_pssoSystemConfigurationPathFromPreboot
+ _objc_msgSend$cipherText
+ _objc_msgSend$createEncryptionKeyForAlgorithm:
+ _objc_msgSend$createPlatformSSOSystemKey:
+ _objc_msgSend$decryptTemporaryAccountCredentialForAccount:
+ _objc_msgSend$encapsulatedKey
+ _objc_msgSend$escape:reply:
+ _objc_msgSend$findUserByName:searchParent:
+ _objc_msgSend$generatedUID
+ _objc_msgSend$groupID
+ _objc_msgSend$homeDirectory
+ _objc_msgSend$platformSSOBaseSystemDevModeTriggerFilePath
+ _objc_msgSend$platformSSOBaseSystemTriggerFilePath
+ _objc_msgSend$platformSSODevModeTriggerFilePath
+ _objc_msgSend$platformSSOSystemKey
+ _objc_msgSend$platformSSOTriggerFilePath
+ _objc_msgSend$prebootConfigurationPath
+ _objc_msgSend$saveCurrentUserConfiguration
+ _objc_msgSend$saveValuesInContextForNewUser:
+ _objc_msgSend$setCipherText:
+ _objc_msgSend$setContextInt:withFlags:forKey:
+ _objc_msgSend$setContextStringWithNULL:withFlags:forKey:
+ _objc_msgSend$setEncapsulatedKey:
+ _objc_msgSend$setValue:forKey:
+ _objc_msgSend$shell
+ _objc_msgSend$slotNamed:
+ _objc_msgSend$slotNames
+ _objc_msgSend$temporarySessionAccounts
+ _objc_msgSend$useOldPrebootPath
+ _objc_msgSend$userID
+ _symbolic _____Sg_ABt 9CryptoKit12SymmetricKeyV
+ akstest_new_ekwk.cold.1
+ akstest_new_key.cold.1
+ akstest_unwrap_ek.cold.1
+ akstest_unwrap_key.cold.1
- -[PODaemonCoreProcess _prebootVolumeConfigurationPath]
- -[PODaemonCoreProcess _prebootVolumeConfigurationPath].cold.1
- -[PODeviceConfiguration decryptTemporaryAccountCredential]
- -[PODeviceConfiguration decryptTemporaryAccountCredential].cold.1
- -[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]
- -[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:].cold.1
- -[PODeviceConfiguration hasTemporaryAccountCredential]
- -[PODeviceConfiguration setTemporaryAccountCredential:]
- -[PODeviceConfiguration temporaryAccountCredential]
- GCC_except_table114
- GCC_except_table175
- OBJC_IVAR_$_PODeviceConfiguration._temporaryAccountCredential
- __38-[PODeviceConfiguration initWithData:]_block_invoke.186
- __48-[PODeviceConfiguration setDeviceEncryptionKey:]_block_invoke.cold.1
- __49-[POConfigurationCoreManager deviceConfiguration]_block_invoke.83
- __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.43
- __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.43.cold.1
- __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.49
- __50-[PODaemonCoreProcess writeData:toPath:saveError:]_block_invoke.49.cold.1
- __52-[PODaemonCoreProcess copyPrebootKeysForVolumeUUID:]_block_invoke.21
- __52-[PODaemonCoreProcess copyPrebootKeysForVolumeUUID:]_block_invoke.21.cold.1
- __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.101
- __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.101.cold.1
- __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.105
- __53-[PODaemonCoreProcess _saveUserLoginStateList:error:]_block_invoke.105.cold.1
- __54-[POConfigurationCoreManager currentUserConfiguration]_block_invoke.68
- __54-[POConfigurationCoreManager currentUserConfiguration]_block_invoke.68.cold.1
- __54-[PODeviceConfiguration dataRepresentationForDisplay:]_block_invoke.cold.1
- __55-[POConfigurationCoreManager currentLoginConfiguration]_block_invoke.76
- __55-[POConfigurationCoreManager currentLoginConfiguration]_block_invoke.76.cold.1
- __56-[POConfigurationCoreManager currentDeviceConfiguration]_block_invoke.72
- __56-[POConfigurationCoreManager currentDeviceConfiguration]_block_invoke.72.cold.1
- __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.103
- __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.103.cold.1
- __56-[POConfigurationCoreManager userLoginStateForUserName:]_block_invoke.99
- __56-[PODaemonCoreProcess initWithXPCConnection:baseSystem:]_block_invoke.10
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.31
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.31.cold.1
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.35
- __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.35.cold.1
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.62
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.62.cold.1
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.cold.1
- __59+[PODaemonCoreProcess createPrebootKey:encryptedKey:error:]_block_invoke.33
- __59+[PODaemonCoreProcess createPrebootKey:encryptedKey:error:]_block_invoke.33.cold.1
- __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.88
- __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.92
- __59-[POConfigurationCoreManager userConfigurationForUserName:]_block_invoke.92.cold.1
- __63-[POConfigurationCoreManager savePendingSSOTokens:forUserName:]_block_invoke.117
- __63-[POConfigurationCoreManager saveStashedSSOTokens:forUserName:]_block_invoke.125
- __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.141
- __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.141.cold.1
- __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.147
- __63-[PODaemonCoreProcess _saveCachedContextsToDiskWithCompletion:]_block_invoke.147.cold.1
- __66-[POConfigurationCoreManager retrievePendingSSOTokensForUserName:]_block_invoke.121
- __66-[POConfigurationCoreManager retrieveStashedSSOTokensForUserName:]_block_invoke.129
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.46
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.46.cold.1
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.52
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.52.cold.1
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.cold.1
- __67-[POConfigurationCoreManager updateLoginTypeForUserName:loginType:]_block_invoke.116
- __71-[POConfigurationCoreManager saveStashedDecryptionContext:forUserName:]_block_invoke.133
- __73-[PODaemonCoreProcess verifyTokenForUserName:passwordContext:completion:]_block_invoke.155
- __73-[PODaemonCoreProcess verifyTokenForUserName:passwordContext:completion:]_block_invoke.155.cold.1
- __74-[POConfigurationCoreManager retrieveStashedDecryptionContextForUserName:]_block_invoke.134
- __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.108
- __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.108.cold.1
- __84-[POConfigurationCoreManager updateLoginStateForUserName:state:loginDate:loginType:]_block_invoke.114
- ___58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke
- ___66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke
- __block_descriptor_tmp.159
- __block_literal_global.231
- __block_literal_global.336
- __block_literal_global.476
- __block_literal_global.54
- __connect
- __initialized
- _copy_raw_secret
- _fv_init_cred_from_secret
- _objc_msgSend$_prebootVolumeConfigurationPath
- _objc_msgSend$decryptTemporaryAccountCredential
- _objc_msgSend$encryptAndSaveTemporaryAccountCredential:
- _objc_msgSend$saveCurrentUserConfigurationAndSyncToPreboot:

```
