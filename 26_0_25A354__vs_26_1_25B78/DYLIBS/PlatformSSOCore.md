## PlatformSSOCore

> `/System/Library/PrivateFrameworks/PlatformSSOCore.framework/Versions/A/PlatformSSOCore`

```diff

-483.1.1.0.0
-  __TEXT.__text: 0xce76c
-  __TEXT.__auth_stubs: 0x2050
+483.40.14.0.0
+  __TEXT.__text: 0xce668
+  __TEXT.__auth_stubs: 0x2030
   __TEXT.__objc_methlist: 0x6a60
-  __TEXT.__const: 0x1868
-  __TEXT.__cstring: 0xe32b
-  __TEXT.__oslogstring: 0x416d
-  __TEXT.__gcc_except_tab: 0x12e4
+  __TEXT.__const: 0x1928
+  __TEXT.__cstring: 0xe2eb
+  __TEXT.__oslogstring: 0x40fd
+  __TEXT.__gcc_except_tab: 0x1288
   __TEXT.__dlopen_cstrs: 0x2fc
   __TEXT.__swift5_typeref: 0x160
   __TEXT.__constg_swiftt: 0x348

   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x40
   __TEXT.__swift5_types: 0x34
-  __TEXT.__unwind_info: 0x2980
+  __TEXT.__unwind_info: 0x2988
   __TEXT.__eh_frame: 0x690
   __TEXT.__objc_classname: 0xe69
   __TEXT.__objc_methname: 0xe69f
   __TEXT.__objc_methtype: 0x3062
   __TEXT.__objc_stubs: 0x8da0
-  __DATA_CONST.__got: 0xa80
+  __DATA_CONST.__got: 0xa78
   __DATA_CONST.__const: 0x1fb0
   __DATA_CONST.__objc_classlist: 0x500
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x58
-  __AUTH_CONST.__auth_got: 0x1038
+  __AUTH_CONST.__auth_got: 0x1028
   __AUTH_CONST.__auth_ptr: 0x198
   __AUTH_CONST.__const: 0x1970
-  __AUTH_CONST.__cfstring: 0x8300
+  __AUTH_CONST.__cfstring: 0x8340
   __AUTH_CONST.__objc_const: 0x155a8
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
-  __AUTH.__objc_data: 0x3090
+  __AUTH.__objc_data: 0x3040
   __AUTH.__data: 0x180
   __DATA.__objc_ivar: 0x6a8
-  __DATA.__data: 0x1120
-  __DATA.__bss: 0xf88
+  __DATA.__data: 0x1128
+  __DATA.__bss: 0xf68
   __DATA.__common: 0x89
-  __DATA_DIRTY.__objc_data: 0x690
+  __DATA_DIRTY.__objc_data: 0x6e0
   __DATA_DIRTY.__bss: 0x128
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: DE134E8C-9D4C-3E18-9E43-251804939354
-  Functions: 4665
-  Symbols:   10020
+  UUID: DF959DFD-E684-3382-90A1-9D363AA01CE8
+  Functions: 4661
+  Symbols:   10009
   CStrings:  0
 
Symbols:
+ __38-[PODeviceConfiguration initWithData:]_block_invoke.180
+ __42-[POKeychainHelper identityForUUIDString:]_block_invoke.64
+ __42-[POKeychainHelper identityForUUIDString:]_block_invoke.64.cold.1
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33
+ __56-[PODeviceConfiguration setAccessTokenTerminalIdentity:]_block_invoke.33.cold.1
+ __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.60
+ __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.60.cold.1
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.50
+ __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.50.cold.1
+ ___der_key_ephdm
+ ___getCP_KeychainItemInfoKeychainItemRefSymbolLoc_block_invoke
+ ___getCP_KeychainItemTypeIdentityRefSymbolLoc_block_invoke
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.458
+ __block_literal_global.96
+ _der_key_ephdm
+ _getCP_KeychainItemInfoKeychainItemRef
+ getCP_KeychainItemInfoKeychainItemRef.cold.1
+ getCP_KeychainItemInfoKeychainItemRefSymbolLoc.ptr
+ getCP_KeychainItemTypeIdentityRefSymbolLoc.ptr
- -[POKeychainHelper identityForUUIDString:].cold.3
- -[POKeychainHelper identityForUUIDString:].cold.4
- -[POKeychainHelper identityForUUIDString:].cold.5
- -[POKeychainHelper identityForUUIDString:].cold.6
- -[POKeychainHelper identityForUUIDString:].cold.7
- -[POKeychainHelper identityForUUIDString:].cold.8
- -[POKeychainHelper identityForUUIDString:].cold.9
- _SecIdentityCreateWithCertificate
- _SecKeychainItemCopyFromPersistentReference
- __38-[PODeviceConfiguration initWithData:]_block_invoke.174
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.54
- __58-[PODeviceConfiguration decryptTemporaryAccountCredential]_block_invoke.54.cold.1
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.38
- __66-[PODeviceConfiguration encryptAndSaveTemporaryAccountCredential:]_block_invoke.38.cold.1
- ___getCP_KeychainItemInfoIdentityPrivKeyPersistentRefSymbolLoc_block_invoke
- ___getCP_KeychainItemInfoKeychainSpecSymbolLoc_block_invoke
- ___getCP_KeychainItemInfoPersistentRefSymbolLoc_block_invoke
- ___getCP_KeychainItemTypeIdentitySymbolLoc_block_invoke
- ___getCP_KeychainSpecLegacySystemSymbolLoc_block_invoke
- ___getCP_KeychainSpecModernSystemSymbolLoc_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.452
- __block_literal_global.93
- _getCP_KeychainSpecModernSystem
- _kSecAttrSynchronizable
- getCP_KeychainItemInfoIdentityPrivKeyPersistentRefSymbolLoc.ptr
- getCP_KeychainItemInfoKeychainSpecSymbolLoc.ptr
- getCP_KeychainItemInfoPersistentRefSymbolLoc.ptr
- getCP_KeychainItemTypeIdentitySymbolLoc.ptr
- getCP_KeychainSpecLegacySystemSymbolLoc.ptr
- getCP_KeychainSpecModernSystem.cold.1
- getCP_KeychainSpecModernSystemSymbolLoc.ptr

```
