## CFOpenDirectory

> `/System/Library/Frameworks/OpenDirectory.framework/Versions/A/Frameworks/CFOpenDirectory.framework/Versions/A/CFOpenDirectory`

```diff

-646.0.0.0.0
-  __TEXT.__text: 0x159c0
-  __TEXT.__auth_stubs: 0xc50
-  __TEXT.__const: 0x88
-  __TEXT.__cstring: 0x5edd
-  __TEXT.__oslogstring: 0xb11
-  __TEXT.__unwind_info: 0x558
-  __DATA_CONST.__got: 0x140
-  __DATA_CONST.__const: 0xa38
-  __AUTH_CONST.__auth_got: 0x628
+666.100.1.0.0
+  __TEXT.__text: 0x1c3b4
+  __TEXT.__auth_stubs: 0xdb0
+  __TEXT.__objc_methlist: 0x3a4
+  __TEXT.__const: 0xe8
+  __TEXT.__cstring: 0x63ba
+  __TEXT.__oslogstring: 0x2ca3
+  __TEXT.__gcc_except_tab: 0xa4
+  __TEXT.__dlopen_cstrs: 0xe5
+  __TEXT.__unwind_info: 0x6e0
+  __TEXT.__objc_classname: 0xd3
+  __TEXT.__objc_methname: 0x784
+  __TEXT.__objc_methtype: 0x199
+  __TEXT.__objc_stubs: 0x8e0
+  __DATA_CONST.__got: 0x188
+  __DATA_CONST.__const: 0xac8
+  __DATA_CONST.__objc_classlist: 0x58
+  __DATA_CONST.__objc_imageinfo: 0x8
+  __DATA_CONST.__objc_selrefs: 0x248
+  __DATA_CONST.__objc_superrefs: 0x58
+  __AUTH_CONST.__auth_got: 0x6e8
   __AUTH_CONST.__auth_ptr: 0x10
-  __AUTH_CONST.__const: 0x1068
-  __AUTH_CONST.__cfstring: 0x56a0
-  __DATA.__data: 0xb38
+  __AUTH_CONST.__const: 0x1108
+  __AUTH_CONST.__cfstring: 0x5800
+  __AUTH_CONST.__objc_const: 0x8b8
+  __AUTH.__objc_data: 0x370
+  __DATA.__objc_ivar: 0x2c
+  __DATA.__data: 0xb58
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x88
-  __DATA_DIRTY.__bss: 0x118
+  __DATA.__bss: 0x110
+  __DATA_DIRTY.__bss: 0x130
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
+  - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
   - /System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS
+  - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 1D13D354-A6E4-3D09-8767-178BBCCE7160
-  Functions: 411
-  Symbols:   1326
+  UUID: 3C2B9FAA-A99C-34B6-AA54-601FF113111D
+  Functions: 640
+  Symbols:   1894
   CStrings:  0
 
Symbols:
+ +[ODLARecoveryCredential iCloudRecoveryCredentialWithPassword:]
+ +[ODLARecoveryCredential installerRecoveryCredentialWithPassword:]
+ +[ODLARecoveryCredential institutionalRecoveryCredentialWithPassword:]
+ +[ODLARecoveryCredential mdmRecoveryCredentialWithPassword:]
+ +[ODLARecoveryCredential personalRecoveryCredentialWithPassword:]
+ +[ODLARecoveryKey iCloudRecoveryKeyWithPassword:externalData:]
+ +[ODLARecoveryKey installerRecoveryKeyWithPassword:]
+ +[ODLARecoveryKey institutionalRecoveryKeyWithPassword:externalData:]
+ +[ODLARecoveryKey mdmRecoveryKeyWithPassword:]
+ +[ODLARecoveryKey personalRecoveryKeyWithPassword:]
+ +[ODLARecoveryKeyIdentifier iCloudRecoveryKeyIdentifier]
+ +[ODLARecoveryKeyIdentifier installerRecoveryKeyIdentifier]
+ +[ODLARecoveryKeyIdentifier institutionalRecoveryKeyIdentifier]
+ +[ODLARecoveryKeyIdentifier mdmRecoveryKeyIdentifier]
+ +[ODLARecoveryKeyIdentifier personalRecoveryKeyIdentifier]
+ +[ODLAUserStore sharedStore]
+ +[ODLAUserStore sharedStore].cold.1
+ -[ODLACSSecurePassword dealloc]
+ -[ODLACSSecurePassword initWithData:error:]
+ -[ODLACSSecurePassword underlyingPassword]
+ -[ODLARecoveryCredential dealloc]
+ -[ODLARecoveryCredential initWithUnderlying:]
+ -[ODLARecoveryCredential underlyingCredential]
+ -[ODLARecoveryKey dealloc]
+ -[ODLARecoveryKey identifier]
+ -[ODLARecoveryKey initWithUnderlying:]
+ -[ODLARecoveryKey underlyingRecoveryKey]
+ -[ODLARecoveryKeyIdentifier dealloc]
+ -[ODLARecoveryKeyIdentifier initWithUnderlying:]
+ -[ODLARecoveryKeyIdentifier underlyingIdentifier]
+ -[ODLARecoveryKeyIdentifier uuid]
+ -[ODLAUser changePassword:to:error:]
+ -[ODLAUser dealloc]
+ -[ODLAUser initWithUnderlying:]
+ -[ODLAUser lockoutStateForDomain:error:]
+ -[ODLAUser remove:]
+ -[ODLAUser resetPassword:authorizer:error:]
+ -[ODLAUser resetPassword:recoveryCredential:error:]
+ -[ODLAUser uuid]
+ -[ODLAUser verifyPassword:contextRef:error:]
+ -[ODLAUser verifyPassword:error:]
+ -[ODLAUserCredential dealloc]
+ -[ODLAUserCredential initWithUUID:password:]
+ -[ODLAUserCredential underlyingUserCredential]
+ -[ODLAUserCredential uuid]
+ -[ODLAUserCredentialHash dealloc]
+ -[ODLAUserCredentialHash initWithUUID:passwordHash:]
+ -[ODLAUserCredentialHash underlyingUserCredentialHash]
+ -[ODLAUserCredentialHash uuid]
+ -[ODLAUserLockoutState backoff]
+ -[ODLAUserLockoutState dealloc]
+ -[ODLAUserLockoutState description]
+ -[ODLAUserLockoutState failedAttempts]
+ -[ODLAUserLockoutState initWithUnderlying:]
+ -[ODLAUserLockoutState maxAttempts]
+ -[ODLAUserLockoutState rawValue]
+ -[ODLAUserPassword dealloc]
+ -[ODLAUserPassword initWithPassword:]
+ -[ODLAUserPassword underlyingUserPassword]
+ -[ODLAUserPasswordHash dealloc]
+ -[ODLAUserPasswordHash initWithPBKDF2HashData:iterations:salt:]
+ -[ODLAUserPasswordHash underlyingUserPasswordHash]
+ -[ODLAUserStore addRecoveryKey:authorizer:error:]
+ -[ODLAUserStore addRecoveryKey:authorizerKey:error:]
+ -[ODLAUserStore addRecoveryKey:error:]
+ -[ODLAUserStore createUser:authorizer:error:]
+ -[ODLAUserStore createUser:error:]
+ -[ODLAUserStore createUser:recoveryCredential:error:]
+ -[ODLAUserStore createUserWithHash:error:]
+ -[ODLAUserStore createUserWithHash:identityCreationPolicy:error:]
+ -[ODLAUserStore dealloc]
+ -[ODLAUserStore fetchRecoveryKeysInVolume:]
+ -[ODLAUserStore fetchRecoveryKeys]
+ -[ODLAUserStore fetchUserByUUID:]
+ -[ODLAUserStore fetchUserByUUID:inVolume:]
+ -[ODLAUserStore initWithUnderlying:]
+ -[ODLAUserStore removeRecoveryKeyWithIdentifier:error:]
+ -[ODLAUserStore resetAllPasswords:error:]
+ -[ODLAUserStore resetAllPasswords:volume:error:]
+ -[ODLAUserStore transferOwnershipFrom:toNewRecoveryKey:volume:error:]
+ GCC_except_table0
+ GCC_except_table13
+ GCC_except_table21
+ GCC_except_table3
+ GCC_except_table30
+ GCC_except_table40
+ GCC_except_table6
+ GCC_except_table64
+ GCC_except_table9
+ LAHelpersChangePasswordForUser.cold.1
+ LAHelpersChangePasswordForUser.cold.10
+ LAHelpersChangePasswordForUser.cold.11
+ LAHelpersChangePasswordForUser.cold.2
+ LAHelpersChangePasswordForUser.cold.3
+ LAHelpersChangePasswordForUser.cold.4
+ LAHelpersChangePasswordForUser.cold.5
+ LAHelpersChangePasswordForUser.cold.6
+ LAHelpersChangePasswordForUser.cold.7
+ LAHelpersChangePasswordForUser.cold.8
+ LAHelpersChangePasswordForUser.cold.9
+ LAHelpersCopyUserLockoutState.cold.1
+ LAHelpersCopyUserLockoutState.cold.2
+ LAHelpersCopyUserLockoutState.cold.3
+ LAHelpersCopyUserLockoutState.cold.4
+ LAHelpersCopyUserLockoutState.cold.5
+ LAHelpersCreateLARecoveryKey.cold.1
+ LAHelpersCreateLARecoveryKey.cold.10
+ LAHelpersCreateLARecoveryKey.cold.2
+ LAHelpersCreateLARecoveryKey.cold.3
+ LAHelpersCreateLARecoveryKey.cold.4
+ LAHelpersCreateLARecoveryKey.cold.5
+ LAHelpersCreateLARecoveryKey.cold.6
+ LAHelpersCreateLARecoveryKey.cold.7
+ LAHelpersCreateLARecoveryKey.cold.8
+ LAHelpersCreateLARecoveryKey.cold.9
+ LAHelpersCreateRecoveryCredential.cold.1
+ LAHelpersCreateRecoveryCredential.cold.2
+ LAHelpersCreateRecoveryCredential.cold.3
+ LAHelpersCreateRecoveryCredential.cold.4
+ LAHelpersCreateRecoveryCredential.cold.5
+ LAHelpersCreateRecoveryCredential.cold.6
+ LAHelpersCreateRecoveryKey.cold.1
+ LAHelpersCreateRecoveryKey.cold.2
+ LAHelpersCreateRecoveryKey.cold.3
+ LAHelpersCreateRecoveryKey.cold.4
+ LAHelpersCreateRecoveryKey.cold.5
+ LAHelpersCreateRecoveryKey.cold.6
+ LAHelpersCreateRecoveryKeyIdentifier.cold.1
+ LAHelpersCreateRecoveryKeyIdentifier.cold.2
+ LAHelpersCreateRecoveryKeyWithExisting.cold.1
+ LAHelpersCreateRecoveryKeyWithExisting.cold.10
+ LAHelpersCreateRecoveryKeyWithExisting.cold.11
+ LAHelpersCreateRecoveryKeyWithExisting.cold.12
+ LAHelpersCreateRecoveryKeyWithExisting.cold.13
+ LAHelpersCreateRecoveryKeyWithExisting.cold.14
+ LAHelpersCreateRecoveryKeyWithExisting.cold.2
+ LAHelpersCreateRecoveryKeyWithExisting.cold.3
+ LAHelpersCreateRecoveryKeyWithExisting.cold.4
+ LAHelpersCreateRecoveryKeyWithExisting.cold.5
+ LAHelpersCreateRecoveryKeyWithExisting.cold.6
+ LAHelpersCreateRecoveryKeyWithExisting.cold.7
+ LAHelpersCreateRecoveryKeyWithExisting.cold.8
+ LAHelpersCreateRecoveryKeyWithExisting.cold.9
+ LAHelpersCreateSecurePassword.cold.1
+ LAHelpersCreateSecurePassword.cold.2
+ LAHelpersCreateSecurePassword.cold.3
+ LAHelpersCreateSecurePassword.cold.4
+ LAHelpersCreateUser.cold.1
+ LAHelpersCreateUser.cold.2
+ LAHelpersCreateUser.cold.3
+ LAHelpersCreateUser.cold.4
+ LAHelpersCreateUser.cold.5
+ LAHelpersCreateUser.cold.6
+ LAHelpersCreateUserCredential.cold.1
+ LAHelpersCreateUserCredential.cold.2
+ LAHelpersCreateUserPassword.cold.1
+ LAHelpersCreateUserPassword.cold.2
+ LAHelpersCreateUserWithExisting.cold.1
+ LAHelpersCreateUserWithExisting.cold.10
+ LAHelpersCreateUserWithExisting.cold.11
+ LAHelpersCreateUserWithExisting.cold.12
+ LAHelpersCreateUserWithExisting.cold.2
+ LAHelpersCreateUserWithExisting.cold.3
+ LAHelpersCreateUserWithExisting.cold.4
+ LAHelpersCreateUserWithExisting.cold.5
+ LAHelpersCreateUserWithExisting.cold.6
+ LAHelpersCreateUserWithExisting.cold.7
+ LAHelpersCreateUserWithExisting.cold.8
+ LAHelpersCreateUserWithExisting.cold.9
+ LAHelpersCreateUserWithHash.cold.1
+ LAHelpersCreateUserWithHash.cold.10
+ LAHelpersCreateUserWithHash.cold.11
+ LAHelpersCreateUserWithHash.cold.12
+ LAHelpersCreateUserWithHash.cold.13
+ LAHelpersCreateUserWithHash.cold.14
+ LAHelpersCreateUserWithHash.cold.15
+ LAHelpersCreateUserWithHash.cold.16
+ LAHelpersCreateUserWithHash.cold.17
+ LAHelpersCreateUserWithHash.cold.18
+ LAHelpersCreateUserWithHash.cold.19
+ LAHelpersCreateUserWithHash.cold.2
+ LAHelpersCreateUserWithHash.cold.20
+ LAHelpersCreateUserWithHash.cold.21
+ LAHelpersCreateUserWithHash.cold.3
+ LAHelpersCreateUserWithHash.cold.4
+ LAHelpersCreateUserWithHash.cold.5
+ LAHelpersCreateUserWithHash.cold.6
+ LAHelpersCreateUserWithHash.cold.7
+ LAHelpersCreateUserWithHash.cold.8
+ LAHelpersCreateUserWithHash.cold.9
+ LAHelpersDeleteRecoveryKey.cold.1
+ LAHelpersDeleteRecoveryKey.cold.2
+ LAHelpersDeleteRecoveryKey.cold.3
+ LAHelpersDeleteRecoveryKey.cold.4
+ LAHelpersDeleteRecoveryKey.cold.5
+ LAHelpersDeleteRecoveryKey.cold.6
+ LAHelpersDeleteRecoveryKey.cold.7
+ LAHelpersDeleteRecoveryKey.cold.8
+ LAHelpersDeleteUser.cold.1
+ LAHelpersDeleteUser.cold.2
+ LAHelpersDeleteUser.cold.3
+ LAHelpersDeleteUser.cold.4
+ LAHelpersDeleteUser.cold.5
+ LAHelpersDeleteUser.cold.6
+ LAHelpersResetPasswordForUser.cold.1
+ LAHelpersResetPasswordForUser.cold.10
+ LAHelpersResetPasswordForUser.cold.11
+ LAHelpersResetPasswordForUser.cold.12
+ LAHelpersResetPasswordForUser.cold.2
+ LAHelpersResetPasswordForUser.cold.3
+ LAHelpersResetPasswordForUser.cold.4
+ LAHelpersResetPasswordForUser.cold.5
+ LAHelpersResetPasswordForUser.cold.6
+ LAHelpersResetPasswordForUser.cold.7
+ LAHelpersResetPasswordForUser.cold.8
+ LAHelpersResetPasswordForUser.cold.9
+ LAHelpersResetPasswordsForAllUsers.cold.1
+ LAHelpersResetPasswordsForAllUsers.cold.2
+ LAHelpersResetPasswordsForAllUsers.cold.3
+ LAHelpersResetPasswordsForAllUsers.cold.4
+ LAHelpersResetPasswordsForAllUsers.cold.5
+ LAHelpersVerifyPasswordForUser.cold.1
+ LAHelpersVerifyPasswordForUser.cold.2
+ LAHelpersVerifyPasswordForUser.cold.3
+ LAHelpersVerifyPasswordForUser.cold.4
+ LAHelpersVerifyPasswordForUser.cold.5
+ LAHelpersVerifyPasswordForUser.cold.6
+ LocalAuthenticationCredentialServicesLibraryCore.frameworkLibrary
+ LocalAuthenticationLibrary.cold.1
+ LocalAuthenticationLibraryCore.frameworkLibrary
+ OBJC_IVAR_$_ODLACSSecurePassword._underlying
+ OBJC_IVAR_$_ODLARecoveryCredential._underlying
+ OBJC_IVAR_$_ODLARecoveryKey._underlying
+ OBJC_IVAR_$_ODLARecoveryKeyIdentifier._underlying
+ OBJC_IVAR_$_ODLAUser._underlying
+ OBJC_IVAR_$_ODLAUserCredential._underlying
+ OBJC_IVAR_$_ODLAUserCredentialHash._underlying
+ OBJC_IVAR_$_ODLAUserLockoutState._underlying
+ OBJC_IVAR_$_ODLAUserPassword._underlying
+ OBJC_IVAR_$_ODLAUserPasswordHash._underlying
+ OBJC_IVAR_$_ODLAUserStore._underlying
+ ODRecordDelete.cold.1
+ ODRecordDelete.cold.2
+ ODRecordDelete.cold.3
+ ODRecordDelete.cold.4
+ ODRecordDelete.cold.5
+ ODRecordDelete.cold.6
+ ODRecordDelete.cold.7
+ ODRecordDelete.cold.8
+ ODRecordDelete.cold.9
+ ODRecordVerifyPassword.cold.1
+ ODRecordVerifyPassword.cold.2
+ ODRecordVerifyPassword.cold.3
+ ODRecordVerifyPassword.cold.4
+ ODRecordVerifyPassword.cold.5
+ ODRecordVerifyPasswordWithOptions.cold.1
+ ODRecordVerifyPasswordWithOptions.cold.2
+ ODRecordVerifyPasswordWithOptions.cold.3
+ ODRecordVerifyPasswordWithOptions.cold.4
+ ODRecordVerifyPasswordWithOptions.cold.5
+ ODRecordVerifyPasswordWithOptions.cold.6
+ ODRecordVerifyPasswordWithOptions.cold.7
+ ODRecordVerifyPasswordWithOptions.cold.8
+ ODRecordVerifyPasswordWithOptions.cold.9
+ _LAHelpersChangePasswordForUser
+ _LAHelpersCopyUserLockoutState
+ _LAHelpersCreateLARecoveryKey
+ _LAHelpersCreateRecoveryCredential
+ _LAHelpersCreateRecoveryKey
+ _LAHelpersCreateRecoveryKeyIdentifier
+ _LAHelpersCreateRecoveryKeyWithExisting
+ _LAHelpersCreateSecurePassword
+ _LAHelpersCreateUser
+ _LAHelpersCreateUserCredential
+ _LAHelpersCreateUserPassword
+ _LAHelpersCreateUserWithExisting
+ _LAHelpersCreateUserWithHash
+ _LAHelpersDeleteRecoveryKey
+ _LAHelpersDeleteUser
+ _LAHelpersFetchUser
+ _LAHelpersRecoveryKeyExists
+ _LAHelpersResetPasswordForUser
+ _LAHelpersResetPasswordsForAllUsers
+ _LAHelpersUseLocalAuthentication
+ _LAHelpersUserBackoff
+ _LAHelpersUserExists
+ _LAHelpersUserFailedAttempts
+ _LAHelpersUserMaxAttempts
+ _LAHelpersUserState
+ _LAHelpersVerifyPasswordForUser
+ _LocalAuthenticationLibrary
+ _OBJC_CLASS_$_NSAssertionHandler
+ _OBJC_CLASS_$_NSData
+ _OBJC_CLASS_$_NSDictionary
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_CLASS_$_NSNumber
+ _OBJC_CLASS_$_NSObject
+ _OBJC_CLASS_$_NSPropertyListSerialization
+ _OBJC_CLASS_$_NSString
+ _OBJC_CLASS_$_NSUUID
+ _OBJC_CLASS_$_ODLACSSecurePassword
+ _OBJC_CLASS_$_ODLARecoveryCredential
+ _OBJC_CLASS_$_ODLARecoveryKey
+ _OBJC_CLASS_$_ODLARecoveryKeyIdentifier
+ _OBJC_CLASS_$_ODLAUser
+ _OBJC_CLASS_$_ODLAUserCredential
+ _OBJC_CLASS_$_ODLAUserCredentialHash
+ _OBJC_CLASS_$_ODLAUserLockoutState
+ _OBJC_CLASS_$_ODLAUserPassword
+ _OBJC_CLASS_$_ODLAUserPasswordHash
+ _OBJC_CLASS_$_ODLAUserStore
+ _OBJC_METACLASS_$_NSObject
+ _OBJC_METACLASS_$_ODLACSSecurePassword
+ _OBJC_METACLASS_$_ODLARecoveryCredential
+ _OBJC_METACLASS_$_ODLARecoveryKey
+ _OBJC_METACLASS_$_ODLARecoveryKeyIdentifier
+ _OBJC_METACLASS_$_ODLAUser
+ _OBJC_METACLASS_$_ODLAUserCredential
+ _OBJC_METACLASS_$_ODLAUserCredentialHash
+ _OBJC_METACLASS_$_ODLAUserLockoutState
+ _OBJC_METACLASS_$_ODLAUserPassword
+ _OBJC_METACLASS_$_ODLAUserPasswordHash
+ _OBJC_METACLASS_$_ODLAUserStore
+ _OUTLINED_FUNCTION_1
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_2
+ _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_4
+ _OUTLINED_FUNCTION_5
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_CLASS_METHODS_ODLARecoveryCredential
+ __OBJC_$_CLASS_METHODS_ODLARecoveryKey
+ __OBJC_$_CLASS_METHODS_ODLARecoveryKeyIdentifier
+ __OBJC_$_CLASS_METHODS_ODLAUserStore
+ __OBJC_$_INSTANCE_METHODS_ODLACSSecurePassword
+ __OBJC_$_INSTANCE_METHODS_ODLARecoveryCredential
+ __OBJC_$_INSTANCE_METHODS_ODLARecoveryKey
+ __OBJC_$_INSTANCE_METHODS_ODLARecoveryKeyIdentifier
+ __OBJC_$_INSTANCE_METHODS_ODLAUser
+ __OBJC_$_INSTANCE_METHODS_ODLAUserCredential
+ __OBJC_$_INSTANCE_METHODS_ODLAUserCredentialHash
+ __OBJC_$_INSTANCE_METHODS_ODLAUserLockoutState
+ __OBJC_$_INSTANCE_METHODS_ODLAUserPassword
+ __OBJC_$_INSTANCE_METHODS_ODLAUserPasswordHash
+ __OBJC_$_INSTANCE_METHODS_ODLAUserStore
+ __OBJC_$_INSTANCE_VARIABLES_ODLACSSecurePassword
+ __OBJC_$_INSTANCE_VARIABLES_ODLARecoveryCredential
+ __OBJC_$_INSTANCE_VARIABLES_ODLARecoveryKey
+ __OBJC_$_INSTANCE_VARIABLES_ODLARecoveryKeyIdentifier
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUser
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserCredential
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserCredentialHash
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserLockoutState
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserPassword
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserPasswordHash
+ __OBJC_$_INSTANCE_VARIABLES_ODLAUserStore
+ __OBJC_$_PROP_LIST_ODLARecoveryKey
+ __OBJC_$_PROP_LIST_ODLARecoveryKeyIdentifier
+ __OBJC_$_PROP_LIST_ODLAUser
+ __OBJC_$_PROP_LIST_ODLAUserCredential
+ __OBJC_$_PROP_LIST_ODLAUserCredentialHash
+ __OBJC_$_PROP_LIST_ODLAUserLockoutState
+ __OBJC_CLASS_RO_$_ODLACSSecurePassword
+ __OBJC_CLASS_RO_$_ODLARecoveryCredential
+ __OBJC_CLASS_RO_$_ODLARecoveryKey
+ __OBJC_CLASS_RO_$_ODLARecoveryKeyIdentifier
+ __OBJC_CLASS_RO_$_ODLAUser
+ __OBJC_CLASS_RO_$_ODLAUserCredential
+ __OBJC_CLASS_RO_$_ODLAUserCredentialHash
+ __OBJC_CLASS_RO_$_ODLAUserLockoutState
+ __OBJC_CLASS_RO_$_ODLAUserPassword
+ __OBJC_CLASS_RO_$_ODLAUserPasswordHash
+ __OBJC_CLASS_RO_$_ODLAUserStore
+ __OBJC_METACLASS_RO_$_ODLACSSecurePassword
+ __OBJC_METACLASS_RO_$_ODLARecoveryCredential
+ __OBJC_METACLASS_RO_$_ODLARecoveryKey
+ __OBJC_METACLASS_RO_$_ODLARecoveryKeyIdentifier
+ __OBJC_METACLASS_RO_$_ODLAUser
+ __OBJC_METACLASS_RO_$_ODLAUserCredential
+ __OBJC_METACLASS_RO_$_ODLAUserCredentialHash
+ __OBJC_METACLASS_RO_$_ODLAUserLockoutState
+ __OBJC_METACLASS_RO_$_ODLAUserPassword
+ __OBJC_METACLASS_RO_$_ODLAUserPasswordHash
+ __OBJC_METACLASS_RO_$_ODLAUserStore
+ __ODNodeShouldUseLocalAuthentication
+ __ODRecordGetGUID
+ __ODRecordShouldUseLocalAuthentication
+ __ODSessionCopyVolumePath
+ __ODSessionIsOnBootVolume
+ __Unwind_Resume
+ ___28+[ODLAUserStore sharedStore]_block_invoke
+ ___Block_byref_object_copy_
+ ___Block_byref_object_dispose_
+ ___LocalAuthenticationCredentialServicesLibraryCore_block_invoke
+ ___LocalAuthenticationLibraryCore_block_invoke
+ ____logger_block_invoke
+ ___block_descriptor_32_e5_v8?0l
+ ___block_descriptor_40_e5_v8?0l
+ ___block_descriptor_40_e8_32r_e5_v8?0l
+ ___copy_helper_block_e8_32r
+ ___destroy_helper_block_e8_32r
+ ___getLACSSecurePasswordClass_block_invoke
+ ___getLARecoveryCredentialClass_block_invoke
+ ___getLARecoveryKeyClass_block_invoke
+ ___getLARecoveryKeyIdentifierClass_block_invoke
+ ___getLAUserCredentialClass_block_invoke
+ ___getLAUserCredentialHashClass_block_invoke
+ ___getLAUserPasswordClass_block_invoke
+ ___getLAUserPasswordHashClass_block_invoke
+ ___getLAUserStoreClass_block_invoke
+ ___logHelper_block_invoke
+ ___objc_personality_v0
+ __block_descriptor_tmp.115
+ __block_descriptor_tmp.131
+ __block_descriptor_tmp.141
+ __block_descriptor_tmp.163
+ __block_descriptor_tmp.170
+ __block_descriptor_tmp.177
+ __block_descriptor_tmp.185
+ __block_descriptor_tmp.192
+ __block_descriptor_tmp.199
+ __block_descriptor_tmp.206
+ __block_descriptor_tmp.212
+ __block_descriptor_tmp.256
+ __block_descriptor_tmp.261
+ __block_descriptor_tmp.263
+ __block_descriptor_tmp.274
+ __block_descriptor_tmp.275
+ __block_descriptor_tmp.287
+ __block_descriptor_tmp.288
+ __block_descriptor_tmp.289
+ __block_descriptor_tmp.294
+ __block_descriptor_tmp.300
+ __block_descriptor_tmp.302
+ __block_descriptor_tmp.306
+ __block_descriptor_tmp.310
+ __block_descriptor_tmp.317
+ __block_descriptor_tmp.329
+ __block_descriptor_tmp.75
+ __block_descriptor_tmp.89
+ __block_descriptor_tmp.96
+ __block_literal_global.133
+ __block_literal_global.143
+ __block_literal_global.258
+ __block_literal_global.308
+ __block_literal_global.312
+ __getLACSSecurePasswordClass_block_invoke.cold.1
+ __getLACSSecurePasswordClass_block_invoke.cold.2
+ __getLARecoveryCredentialClass_block_invoke.cold.1
+ __getLARecoveryKeyClass_block_invoke.cold.1
+ __getLARecoveryKeyIdentifierClass_block_invoke.cold.1
+ __getLAUserCredentialClass_block_invoke.cold.1
+ __getLAUserCredentialHashClass_block_invoke.cold.1
+ __getLAUserPasswordClass_block_invoke.cold.1
+ __getLAUserPasswordHashClass_block_invoke.cold.1
+ __getLAUserStoreClass_block_invoke.cold.1
+ __node_cache_get_and_retain_block_invoke.301
+ __node_cache_get_and_retain_block_invoke.301.cold.1
+ __node_cache_get_and_retain_block_invoke.301.cold.2
+ __objc_empty_cache
+ __os_feature_enabled_impl
+ __os_log_impl
+ __sl_dlopen
+ _audit_stringLocalAuthenticationCredentialServices
+ _getLARecoveryCredentialClass
+ _getLARecoveryKeyClass
+ _getLARecoveryKeyIdentifierClass
+ _logger.log
+ _logger.onceToken
+ _objc_alloc
+ _objc_autorelease
+ _objc_autoreleasePoolPop
+ _objc_autoreleasePoolPush
+ _objc_enumerationMutation
+ _objc_getClass
+ _objc_msgSend$addObject:
+ _objc_msgSend$addRecoveryKey:authorizer:error:
+ _objc_msgSend$addRecoveryKey:authorizerKey:error:
+ _objc_msgSend$addRecoveryKey:error:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$backoff
+ _objc_msgSend$changePassword:to:error:
+ _objc_msgSend$compare:
+ _objc_msgSend$containsObject:
+ _objc_msgSend$copy
+ _objc_msgSend$count
+ _objc_msgSend$countByEnumeratingWithState:objects:count:
+ _objc_msgSend$createUser:authorizer:error:
+ _objc_msgSend$createUser:error:
+ _objc_msgSend$createUser:recoveryCredential:error:
+ _objc_msgSend$createUserWithHash:error:
+ _objc_msgSend$createUserWithHash:identityCreationPolicy:error:
+ _objc_msgSend$currentHandler
+ _objc_msgSend$dataUsingEncoding:
+ _objc_msgSend$description
+ _objc_msgSend$dictionary
+ _objc_msgSend$failedAttempts
+ _objc_msgSend$fetchRecoveryKeys
+ _objc_msgSend$fetchRecoveryKeysInVolume:
+ _objc_msgSend$fetchUserByUUID:
+ _objc_msgSend$fetchUserByUUID:inVolume:
+ _objc_msgSend$handleFailureInFunction:file:lineNumber:description:
+ _objc_msgSend$iCloudRecoveryCredentialWithPassword:
+ _objc_msgSend$iCloudRecoveryKeyIdentifier
+ _objc_msgSend$iCloudRecoveryKeyWithPassword:externalData:
+ _objc_msgSend$identifier
+ _objc_msgSend$initWithData:error:
+ _objc_msgSend$initWithPBKDF2HashData:iterations:salt:
+ _objc_msgSend$initWithPassword:
+ _objc_msgSend$initWithUUID:password:
+ _objc_msgSend$initWithUUID:passwordHash:
+ _objc_msgSend$initWithUUIDString:
+ _objc_msgSend$installerRecoveryCredentialWithPassword:
+ _objc_msgSend$installerRecoveryKeyIdentifier
+ _objc_msgSend$installerRecoveryKeyWithPassword:
+ _objc_msgSend$institutionalRecoveryCredentialWithPassword:
+ _objc_msgSend$institutionalRecoveryKeyIdentifier
+ _objc_msgSend$institutionalRecoveryKeyWithPassword:externalData:
+ _objc_msgSend$intValue
+ _objc_msgSend$lockoutStateForDomain:error:
+ _objc_msgSend$maxAttempts
+ _objc_msgSend$mdmRecoveryCredentialWithPassword:
+ _objc_msgSend$mdmRecoveryKeyIdentifier
+ _objc_msgSend$mdmRecoveryKeyWithPassword:
+ _objc_msgSend$numberWithDouble:
+ _objc_msgSend$numberWithInt:
+ _objc_msgSend$numberWithLong:
+ _objc_msgSend$objectForKeyedSubscript:
+ _objc_msgSend$personalRecoveryCredentialWithPassword:
+ _objc_msgSend$personalRecoveryKeyIdentifier
+ _objc_msgSend$personalRecoveryKeyWithPassword:
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$rawValue
+ _objc_msgSend$remove:
+ _objc_msgSend$removeRecoveryKeyWithIdentifier:error:
+ _objc_msgSend$resetAllPasswords:error:
+ _objc_msgSend$resetAllPasswords:volume:error:
+ _objc_msgSend$resetPassword:authorizer:error:
+ _objc_msgSend$resetPassword:recoveryCredential:error:
+ _objc_msgSend$setObject:forKey:
+ _objc_msgSend$sharedStore
+ _objc_msgSend$stringWithUTF8String:
+ _objc_msgSend$transferOwnershipFrom:toNewRecoveryKey:volume:error:
+ _objc_msgSend$uuid
+ _objc_msgSend$verifyPassword:contextRef:error:
+ _objc_msgSend$verifyPassword:error:
+ _objc_msgSendSuper2
+ _objc_opt_class
+ _objc_opt_isKindOfClass
+ _objc_release
+ _objc_retain
+ _os_log_create
+ _query_request_callback.cold.1
+ _statfs
+ getLACSSecurePasswordClass.softClass
+ getLARecoveryCredentialClass.softClass
+ getLARecoveryKeyClass.softClass
+ getLARecoveryKeyIdentifierClass.softClass
+ getLAUserCredentialClass.softClass
+ getLAUserCredentialHashClass.softClass
+ getLAUserPasswordClass.softClass
+ getLAUserPasswordHashClass.softClass
+ getLAUserStoreClass.softClass
+ logHelper.log
+ logHelper.onceToken
+ sharedStore.onceToken
+ sharedStore.sharedStore
- __block_descriptor_tmp.112
- __block_descriptor_tmp.120
- __block_descriptor_tmp.127
- __block_descriptor_tmp.128
- __block_descriptor_tmp.138
- __block_descriptor_tmp.160
- __block_descriptor_tmp.167
- __block_descriptor_tmp.182
- __block_descriptor_tmp.189
- __block_descriptor_tmp.196
- __block_descriptor_tmp.203
- __block_descriptor_tmp.209
- __block_descriptor_tmp.257
- __block_descriptor_tmp.259
- __block_descriptor_tmp.270
- __block_descriptor_tmp.272
- __block_descriptor_tmp.283
- __block_descriptor_tmp.284
- __block_descriptor_tmp.285
- __block_descriptor_tmp.286
- __block_descriptor_tmp.297
- __block_descriptor_tmp.299
- __block_descriptor_tmp.303
- __block_descriptor_tmp.307
- __block_descriptor_tmp.314
- __block_descriptor_tmp.326
- __block_descriptor_tmp.59
- __block_descriptor_tmp.72
- __block_descriptor_tmp.86
- __block_descriptor_tmp.93
- __block_literal_global.130
- __block_literal_global.140
- __block_literal_global.305
- __block_literal_global.309
- __node_cache_get_and_retain_block_invoke.298
- __node_cache_get_and_retain_block_invoke.298.cold.1
- __node_cache_get_and_retain_block_invoke.298.cold.2
- _rb_tree_find_node_geq
- _rb_tree_find_node_leq
- _rb_tree_removal_rebalance
- _rb_tree_reparent_nodes

```
