## PlatformSSOCore

> `/System/Library/PrivateFrameworks/PlatformSSOCore.framework/Versions/A/PlatformSSOCore`

```diff

-483.40.14.0.0
-  __TEXT.__text: 0xce668
+483.60.4.0.0
+  __TEXT.__text: 0xceeb4
   __TEXT.__auth_stubs: 0x2030
-  __TEXT.__objc_methlist: 0x6a60
+  __TEXT.__objc_methlist: 0x6ab0
   __TEXT.__const: 0x1928
-  __TEXT.__cstring: 0xe2eb
+  __TEXT.__cstring: 0xe33d
   __TEXT.__oslogstring: 0x40fd
-  __TEXT.__gcc_except_tab: 0x1288
+  __TEXT.__gcc_except_tab: 0x12e0
   __TEXT.__dlopen_cstrs: 0x2fc
   __TEXT.__swift5_typeref: 0x160
   __TEXT.__constg_swiftt: 0x348

   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_proto: 0x40
   __TEXT.__swift5_types: 0x34
-  __TEXT.__unwind_info: 0x2988
+  __TEXT.__unwind_info: 0x29b0
   __TEXT.__eh_frame: 0x690
   __TEXT.__objc_classname: 0xe69
-  __TEXT.__objc_methname: 0xe69f
+  __TEXT.__objc_methname: 0xe899
   __TEXT.__objc_methtype: 0x3062
-  __TEXT.__objc_stubs: 0x8da0
+  __TEXT.__objc_stubs: 0x8dc0
   __DATA_CONST.__got: 0xa78
   __DATA_CONST.__const: 0x1fb0
   __DATA_CONST.__objc_classlist: 0x500
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3220
+  __DATA_CONST.__objc_selrefs: 0x3258
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x228
   __DATA_CONST.__objc_arraydata: 0x58
   __AUTH_CONST.__auth_got: 0x1028
   __AUTH_CONST.__auth_ptr: 0x198
   __AUTH_CONST.__const: 0x1970
-  __AUTH_CONST.__cfstring: 0x8340
-  __AUTH_CONST.__objc_const: 0x155a8
+  __AUTH_CONST.__cfstring: 0x8360
+  __AUTH_CONST.__objc_const: 0x15618
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_doubleobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH.__objc_data: 0x3040
   __AUTH.__data: 0x180
-  __DATA.__objc_ivar: 0x6a8
+  __DATA.__objc_ivar: 0x6b0
   __DATA.__data: 0x1128
   __DATA.__bss: 0xf68
   __DATA.__common: 0x89

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: DF959DFD-E684-3382-90A1-9D363AA01CE8
-  Functions: 4661
-  Symbols:   10009
+  UUID: 33CA6BB8-E4A1-35D0-8DE2-351AD932D75D
+  Functions: 4675
+  Symbols:   10034
   CStrings:  0
 
Symbols:
+ -[PODeviceConfiguration _accessTokenReaderIssuerCertificateData]
+ -[PODeviceConfiguration accessKeyReaderIssuerCertificate]
+ -[PODeviceConfiguration accessTokenReaderTerminalCapabilityIdentifier]
+ -[PODeviceConfiguration setAccessKeyReaderIssuerCertificate:]
+ -[PODeviceConfiguration setAccessTokenReaderTerminalCapabilityIdentifier:]
+ -[PODeviceConfiguration set_accessTokenReaderIssuerCertificateData:]
+ -[POKeychainHelper certificateForUUIDString:]
+ -[POKeychainHelper certificateForUUIDString:].cold.1
+ OBJC_IVAR_$_PODeviceConfiguration.__accessTokenReaderIssuerCertificateData
+ OBJC_IVAR_$_PODeviceConfiguration._accessTokenReaderTerminalCapabilityIdentifier
+ _AKSGetKeyBagStats
+ _OUTLINED_FUNCTION_75
+ __38-[PODeviceConfiguration initWithData:]_block_invoke.184
+ __45-[POKeychainHelper certificateForUUIDString:]_block_invoke.71
+ __45-[POKeychainHelper certificateForUUIDString:]_block_invoke.71.cold.1
+ __45-[POKeychainHelper certificateForUUIDString:]_block_invoke.cold.1
+ ___45-[POKeychainHelper certificateForUUIDString:]_block_invoke
+ ___getCP_KeychainItemTypeOtherCertRefSymbolLoc_block_invoke
+ ___soft_CP_GetKeychainItemReferences
+ __block_literal_global.102
+ __block_literal_global.474
+ __soft_CP_GetKeychainItemReferences.cold.1
+ _objc_msgSend$accessTokenReaderTerminalCapabilityIdentifier
+ _seconds_to_day
+ getCP_KeychainItemTypeOtherCertRefSymbolLoc.ptr
- -[POKeychainHelper identityForUUIDString:].cold.2
- GCC_except_table30
- __38-[PODeviceConfiguration initWithData:]_block_invoke.180
- __block_literal_global.458
- __block_literal_global.96

```
