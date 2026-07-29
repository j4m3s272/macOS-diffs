## SystemAdministration

> `/System/Library/PrivateFrameworks/SystemAdministration.framework/Versions/A/SystemAdministration`

```diff

-957.201.0.0.0
-  __TEXT.__text: 0x24030
-  __TEXT.__auth_stubs: 0xf50
-  __TEXT.__objc_methlist: 0x2be4
+958.4.3.0.0
+  __TEXT.__text: 0x24a7c
+  __TEXT.__auth_stubs: 0xfa0
+  __TEXT.__objc_methlist: 0x2c7c
   __TEXT.__const: 0xa0
-  __TEXT.__cstring: 0x4d9b
-  __TEXT.__oslogstring: 0x1ba7
+  __TEXT.__cstring: 0x4f8a
+  __TEXT.__oslogstring: 0x1f22
   __TEXT.__gcc_except_tab: 0x270
-  __TEXT.__unwind_info: 0xb28
+  __TEXT.__unwind_info: 0xb70
   __TEXT.__objc_classname: 0x436
-  __TEXT.__objc_methname: 0x6d86
-  __TEXT.__objc_methtype: 0x1438
-  __TEXT.__objc_stubs: 0x5380
-  __DATA_CONST.__got: 0x390
+  __TEXT.__objc_methname: 0x7219
+  __TEXT.__objc_methtype: 0x14fb
+  __TEXT.__objc_stubs: 0x5640
+  __DATA_CONST.__got: 0x3c8
   __DATA_CONST.__const: 0xc0
   __DATA_CONST.__objc_classlist: 0x138
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x20b8
+  __DATA_CONST.__objc_selrefs: 0x2188
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xb8
-  __DATA_CONST.__objc_arraydata: 0x4d8
-  __AUTH_CONST.__auth_got: 0x7b8
-  __AUTH_CONST.__const: 0xa00
-  __AUTH_CONST.__cfstring: 0x4420
-  __AUTH_CONST.__objc_const: 0x26a8
-  __AUTH_CONST.__objc_intobj: 0x5b8
-  __AUTH_CONST.__objc_dictobj: 0x5c8
-  __AUTH_CONST.__objc_arrayobj: 0x18
+  __DATA_CONST.__objc_arraydata: 0x590
+  __AUTH_CONST.__auth_got: 0x7e0
+  __AUTH_CONST.__const: 0xa20
+  __AUTH_CONST.__cfstring: 0x44a0
+  __AUTH_CONST.__objc_const: 0x26c0
+  __AUTH_CONST.__objc_intobj: 0x660
+  __AUTH_CONST.__objc_dictobj: 0x668
+  __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0xa00
   __AUTH.__data: 0x18
   __DATA.__objc_ivar: 0x118
   __DATA.__data: 0x338
-  __DATA.__bss: 0x220
+  __DATA.__bss: 0x230
   __DATA_DIRTY.__objc_data: 0x230
   __DATA_DIRTY.__bss: 0x60
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/ImageIO.framework/Versions/A/ImageIO
+  - /System/Library/Frameworks/LocalAuthentication.framework/Versions/A/LocalAuthentication
   - /System/Library/Frameworks/MediaToolbox.framework/Versions/A/MediaToolbox
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory
   - /System/Library/Frameworks/Security.framework/Versions/A/Security

   - /System/Library/PrivateFrameworks/APFS.framework/Versions/A/APFS
   - /System/Library/PrivateFrameworks/DiskImages.framework/Versions/A/DiskImages
   - /System/Library/PrivateFrameworks/DiskManagement.framework/Versions/A/DiskManagement
+  - /System/Library/PrivateFrameworks/LocalAuthenticationCredentialServices.framework/Versions/A/LocalAuthenticationCredentialServices
   - /System/Library/PrivateFrameworks/LoginUIKit.framework/Versions/A/Frameworks/LoginUICore.framework/Versions/A/LoginUICore
   - /System/Library/PrivateFrameworks/login.framework/Versions/A/login
   - /usr/lib/libCoreStorage.dylib

   - /usr/lib/libcups.2.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libodfde.dylib
-  UUID: 1B405FB9-A8C0-397B-A94E-B77E8EED4DC7
-  Functions: 1075
-  Symbols:   2649
+  UUID: DE768615-2A56-3CB9-89C6-570CBA0CCC7A
+  Functions: 1114
+  Symbols:   2730
   CStrings:  0
 
Symbols:
+ +[UserUtilities asyncRemoveDirectoryWithFileDescriptor:expectedUID:delegate:]
+ +[UserUtilities asyncSecurelyRemoveDirectoryWithFileDescriptor:expectedUID:withOptions:delegate:]
+ -[ADMInternetServices fileSharingAllowFullDiskAccess]
+ -[ADMInternetServices setFileSharingAllowFullDiskAccess:]
+ -[ADMSystem _createLocalAuthenticationRecoveryKey:password:]
+ -[ADMSystem _createLocalAuthenticationRecoveryKey:password:].cold.1
+ -[ADMSystem _isRecoveryKeyUUID:]
+ -[ADMSystem _isRecoveryKeyUUID:].cold.1
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:]
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.1
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.2
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.3
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.4
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.5
+ -[ADMSystem _useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.6
+ -[ADMSystem _useOpenDirectoryToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:]
+ -[ADMSystem _useOpenDirectoryToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.1
+ -[ADMSystem hasOwners].cold.3
+ -[ADMSystem hasOwners].cold.4
+ -[ADMUser validateAndOpenHomeDirFileDescriptor]
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.1
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.10
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.11
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.2
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.3
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.4
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.5
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.6
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.7
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.8
+ -[ADMUser validateAndOpenHomeDirFileDescriptor].cold.9
+ GCC_except_table39
+ _OBJC_CLASS_$_LACSSecurePassword
+ _OBJC_CLASS_$_LARecoveryKey
+ _OBJC_CLASS_$_LARecoveryKeyIdentifier
+ _OBJC_CLASS_$_LAUserCredential
+ _OBJC_CLASS_$_LAUserPassword
+ _OBJC_CLASS_$_LAUserStore
+ _OBJC_CLASS_$_NSFileHandle
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_9
+ __36-[ADMUser deleteUserWithParameters:]_block_invoke.387
+ ___32-[ADMSystem _isRecoveryKeyUUID:]_block_invoke
+ ___77+[UserUtilities asyncRemoveDirectoryWithFileDescriptor:expectedUID:delegate:]_block_invoke
+ ___97+[UserUtilities asyncSecurelyRemoveDirectoryWithFileDescriptor:expectedUID:withOptions:delegate:]_block_invoke
+ __block_literal_global.389
+ __block_literal_global.423
+ __os_feature_enabled_impl
+ _close
+ _fcntl
+ _fileSharingAllowFullDiskAccess
+ _fstat
+ _isRecoveryKeyUUID:.once
+ _isRecoveryKeyUUID:.validRecoveryKeyUUIDs
+ _objc_msgSend$_createLocalAuthenticationRecoveryKey:password:
+ _objc_msgSend$_isRecoveryKeyUUID:
+ _objc_msgSend$_useLocalAuthenticationToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:
+ _objc_msgSend$_useOpenDirectoryToTransferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:
+ _objc_msgSend$asyncRemoveDirectoryWithFileHandle:expectedUID:authorization:result:
+ _objc_msgSend$asyncSecurelyRemoveDirectoryWithFileHandle:expectedUID:withOptions:authorization:result:
+ _objc_msgSend$checkOwnershipInVolume:error:
+ _objc_msgSend$confirmed
+ _objc_msgSend$fetchRecoveryKeysInVolume:
+ _objc_msgSend$fetchUsersInVolume:
+ _objc_msgSend$fileSystemRepresentation
+ _objc_msgSend$initWithData:error:
+ _objc_msgSend$initWithFileDescriptor:closeOnDealloc:
+ _objc_msgSend$initWithPassword:
+ _objc_msgSend$initWithUUID:password:
+ _objc_msgSend$installerRecoveryKeyIdentifier
+ _objc_msgSend$installerRecoveryKeyWithPassword:
+ _objc_msgSend$setFileSharingAllowFullDiskAccess:
+ _objc_msgSend$setWithArray:
+ _objc_msgSend$sharedStore
+ _objc_msgSend$transferOwnershipFrom:toExistingUser:volume:error:
+ _objc_msgSend$transferOwnershipFrom:toNewRecoveryKey:volume:error:
+ _objc_msgSend$validateAndOpenHomeDirFileDescriptor
+ _open
- -[ADMSystem _transferOwnershipWithOwner:uuid:password:currentSystemAdminCredential:existingSecureTokenCredential:error:].cold.1
- GCC_except_table37
- GCC_except_table49
- GCC_except_table51
- GetBSDProcessList.cold.3
- GetBSDProcessList.cold.4
- __36-[ADMUser deleteUserWithParameters:]_block_invoke.405
- __block_literal_global.407
- __block_literal_global.441
- _objc_msgSend$fileOwnerAccountID

```
