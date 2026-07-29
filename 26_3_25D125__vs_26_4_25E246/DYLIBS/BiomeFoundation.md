## BiomeFoundation

> `/System/Library/PrivateFrameworks/BiomeFoundation.framework/Versions/A/BiomeFoundation`

```diff

-200.6.0.0.0
-  __TEXT.__text: 0x3bb20
-  __TEXT.__auth_stubs: 0xc40
-  __TEXT.__objc_methlist: 0x2a4c
+209.15.0.2.0
+  __TEXT.__text: 0x3bbf8
+  __TEXT.__auth_stubs: 0xc70
+  __TEXT.__objc_methlist: 0x2abc
   __TEXT.__const: 0x23a
-  __TEXT.__cstring: 0x4f76
-  __TEXT.__oslogstring: 0x337b
-  __TEXT.__gcc_except_tab: 0xe3c
+  __TEXT.__cstring: 0x4fcd
+  __TEXT.__oslogstring: 0x34b9
+  __TEXT.__gcc_except_tab: 0xe58
   __TEXT.__dlopen_cstrs: 0x2d4
   __TEXT.__constg_swiftt: 0x64
   __TEXT.__swift5_typeref: 0x21
   __TEXT.__swift5_reflstr: 0x2f
   __TEXT.__swift5_fieldmd: 0x44
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0xe60
-  __TEXT.__objc_classname: 0x669
-  __TEXT.__objc_methname: 0x5b17
-  __TEXT.__objc_methtype: 0x1161
-  __TEXT.__objc_stubs: 0x4ae0
+  __TEXT.__unwind_info: 0xe88
+  __TEXT.__objc_classname: 0x6b8
+  __TEXT.__objc_methname: 0x5d0b
+  __TEXT.__objc_methtype: 0x1162
+  __TEXT.__objc_stubs: 0x4be0
   __DATA_CONST.__got: 0x380
-  __DATA_CONST.__const: 0x838
+  __DATA_CONST.__const: 0x860
   __DATA_CONST.__objc_classlist: 0x1c8
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0x78
+  __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1858
-  __DATA_CONST.__objc_protorefs: 0x20
+  __DATA_CONST.__objc_selrefs: 0x18a8
+  __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x160
   __DATA_CONST.__objc_arraydata: 0x13d0
-  __AUTH_CONST.__auth_got: 0x630
+  __AUTH_CONST.__auth_got: 0x648
   __AUTH_CONST.__auth_ptr: 0x8
   __AUTH_CONST.__const: 0xa80
-  __AUTH_CONST.__cfstring: 0x5840
-  __AUTH_CONST.__objc_const: 0x6968
+  __AUTH_CONST.__cfstring: 0x5940
+  __AUTH_CONST.__objc_const: 0x6d00
   __AUTH_CONST.__objc_intobj: 0x1e0
   __AUTH_CONST.__objc_arrayobj: 0x618
   __AUTH_CONST.__objc_dictobj: 0x1b8
-  __AUTH.__objc_data: 0x430
+  __AUTH.__objc_data: 0x4d0
   __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x290
-  __DATA.__data: 0x5b8
-  __DATA.__bss: 0x138
+  __DATA.__data: 0x618
+  __DATA.__bss: 0x128
   __DATA.__common: 0x8
-  __DATA_DIRTY.__objc_data: 0xe10
+  __DATA_DIRTY.__objc_data: 0xd70
   __DATA_DIRTY.__data: 0x198
-  __DATA_DIRTY.__bss: 0x190
+  __DATA_DIRTY.__bss: 0x1a0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 713156C1-0B57-3241-95EB-F78A7A7F6C5E
-  Functions: 1252
-  Symbols:   3316
+  UUID: 87FC78C7-6A65-3209-9537-DEE615D84725
+  Functions: 1282
+  Symbols:   3405
   CStrings:  0
 
Symbols:
+ +[BMCoreAnalyticsEvents rollDice]
+ +[BMResourceDescriptor descriptorWithKey:fromDescriptors:]
+ -[BMAccessControlPolicy allowsConnectionToEntitledAccessServiceWithDomain:]
+ -[BMAccessControlPolicy allowsConnectionToEntitledAccessServiceWithDomain:].cold.1
+ -[BMAccessControlPolicy allowsConnectionToEntitledAccessServiceWithDomain:].cold.2
+ -[BMAccessControlPolicy identityMatchWithSourceIdentifier:appIdentifier:]
+ -[BMAccessControlPolicy isSpotlightInlineDonationSetIdentifier:]
+ -[BMAccessControlPolicy onBehalfOfPolicy]
+ -[BMAccessControlPolicy processIdentityMatchesSourceIdentifierForResource:]
+ -[BMAccessControlPolicy processIdentityMatchesSourceIdentifierForResource:].cold.1
+ -[BMAccessControlPolicy(BMUnentitledAccessService) allowsConnectionToUnentitledAccessServiceWithDomain:]
+ -[BMAccessServiceListener _acceptConnection:withInterface:]
+ -[BMAccessServiceListener _acceptUnentitledConnection:]
+ -[BMAccessServiceListener _acceptUnentitledConnection:].cold.1
+ -[BMAccessServiceListener connection:handleInvocation:isReply:].cold.2
+ -[BMAccessServiceListener listener:shouldAcceptNewConnection:].cold.7
+ -[BMProcess _canTrustUnrestrictedEntitlementsAndSigningIdentifier]
+ -[BMProcess _canTrustUnrestrictedEntitlementsAndSigningIdentifier].cold.1
+ -[BMProcess _canTrustUnrestrictedEntitlementsAndSigningIdentifier].cold.2
+ -[BMProcess codeSigningIdentity]
+ -[BMProcess retrieveExecutablePath]
+ -[_BMDirectFileManager _fileHandleForFileAtPath:flags:protection:error:].cold.3
+ GCC_except_table18
+ GCC_except_table44
+ GCC_except_table53
+ GCC_except_table54
+ GCC_except_table69
+ _BMResourceDescriptorKeySourceIdentifier
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __54-[BMXPCConnectionFactory _requestConnectionFromCaller]_block_invoke.102
+ __54-[BMXPCConnectionFactory _requestConnectionFromCaller]_block_invoke.102.cold.1
+ __57-[BMXPCConnectionFactory _proxyConnectionThroughCoreDuet]_block_invoke.98
+ __57-[BMXPCConnectionFactory _proxyConnectionThroughCoreDuet]_block_invoke.98.cold.1
+ __60-[BMXPCConnectionFactory _proxyConnectionThroughBiomeDaemon]_block_invoke.115
+ __60-[BMXPCConnectionFactory _proxyConnectionThroughBiomeDaemon]_block_invoke.115.cold.1
+ __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.363
+ __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.367
+ __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.372
+ __OBJC_$_CLASS_METHODS_BMAccessControlPolicy(LegacyViewEntitlement|SyncableSets|SetStoreUpdateService|WriteService|DaemonToAgent|UseCase|BMUnentitledAccessService)
+ __OBJC_$_INSTANCE_METHODS_BMAccessControlPolicy(LegacyViewEntitlement|SyncableSets|SetStoreUpdateService|WriteService|DaemonToAgent|UseCase|BMUnentitledAccessService)
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_BMAccessUnentitledService
+ __OBJC_$_PROTOCOL_METHOD_TYPES_BMAccessUnentitledService
+ __OBJC_$_PROTOCOL_REFS_BMAccessUnentitledService
+ __OBJC_LABEL_PROTOCOL_$_BMAccessUnentitledService
+ __OBJC_PROTOCOL_$_BMAccessUnentitledService
+ __OBJC_PROTOCOL_REFERENCE_$_BMAccessUnentitledService
+ ___55-[BMAccessServiceListener _acceptUnentitledConnection:]_block_invoke
+ __block_literal_global.101
+ __block_literal_global.114
+ __block_literal_global.117
+ __block_literal_global.213
+ __block_literal_global.215
+ __block_literal_global.235
+ __block_literal_global.297
+ __block_literal_global.310
+ __block_literal_global.97
+ __os_feature_enabled_impl
+ _acceptUnentitledConnection:.UnentitledInterface
+ _acceptUnentitledConnection:.onceToken
+ _fsetxattr
+ _objc_msgSend$_acceptConnection:withInterface:
+ _objc_msgSend$_canTrustUnrestrictedEntitlementsAndSigningIdentifier
+ _objc_msgSend$allowsConnectionToEntitledAccessServiceWithDomain:
+ _objc_msgSend$allowsConnectionToUnentitledAccessServiceWithDomain:
+ _objc_msgSend$codeSigningIdentity
+ _objc_msgSend$descriptorWithKey:fromDescriptors:
+ _objc_msgSend$identityMatchWithSourceIdentifier:appIdentifier:
+ _objc_msgSend$init
+ _objc_msgSend$isSpotlightInlineDonationSetIdentifier:
+ _objc_msgSend$processIdentityMatchesSourceIdentifierForResource:
+ _objc_msgSend$protocol
+ _objc_msgSend$retrieveExecutablePath
+ _objc_msgSend$rollDice
+ _objc_sync_enter
+ _objc_sync_exit
+ _xpc_copy_code_signing_identity_for_token
- -[BMAccessControlPolicy allowsConnectionToAccessServiceWithDomain:]
- -[BMAccessControlPolicy allowsConnectionToAccessServiceWithDomain:].cold.1
- -[BMAccessControlPolicy allowsConnectionToAccessServiceWithDomain:].cold.2
- -[BMAccessControlPolicy(SetStoreUpdateService) allowsAccessToSetStoreUpdateServiceForSet:]
- -[BMAccessServiceListener _acceptConnection:]
- -[BMAccessServiceListener _acceptConnection:].cold.1
- -[BMProcess _canTrustApplicationIdentifierEntitlement]
- -[BMProcess _canTrustApplicationIdentifierEntitlement].cold.1
- -[BMProcess _canTrustApplicationIdentifierEntitlement].cold.2
- GCC_except_table14
- GCC_except_table25
- GCC_except_table42
- GCC_except_table50
- GCC_except_table51
- GCC_except_table52
- GCC_except_table65
- __54-[BMXPCConnectionFactory _requestConnectionFromCaller]_block_invoke.101
- __54-[BMXPCConnectionFactory _requestConnectionFromCaller]_block_invoke.101.cold.1
- __57-[BMXPCConnectionFactory _proxyConnectionThroughCoreDuet]_block_invoke.97
- __57-[BMXPCConnectionFactory _proxyConnectionThroughCoreDuet]_block_invoke.97.cold.1
- __60-[BMXPCConnectionFactory _proxyConnectionThroughBiomeDaemon]_block_invoke.114
- __60-[BMXPCConnectionFactory _proxyConnectionThroughBiomeDaemon]_block_invoke.114.cold.1
- __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.332
- __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.336
- __BMResourcesAndAccessModesListedUnderEntitlement_block_invoke.341
- __OBJC_$_CLASS_METHODS_BMAccessControlPolicy(LegacyViewEntitlement|SyncableSets|SetStoreUpdateService|WriteService|DaemonToAgent|UseCase)
- __OBJC_$_INSTANCE_METHODS_BMAccessControlPolicy(LegacyViewEntitlement|SyncableSets|SetStoreUpdateService|WriteService|DaemonToAgent|UseCase)
- ___45-[BMAccessServiceListener _acceptConnection:]_block_invoke
- __block_literal_global.100
- __block_literal_global.113
- __block_literal_global.116
- __block_literal_global.208
- __block_literal_global.210
- __block_literal_global.230
- __block_literal_global.266
- __block_literal_global.279
- __block_literal_global.96
- _acceptConnection:.interface
- _acceptConnection:.onceToken
- _objc_msgSend$_acceptConnection:
- _objc_msgSend$_canTrustApplicationIdentifierEntitlement
- _objc_msgSend$allowsConnectionToAccessServiceWithDomain:
- _objc_msgSend$allowsConnectionToSetStoreUpdateService
- _objc_msgSend$allowsConnectionToWriteService
- _objc_retainAutoreleaseReturnValue

```
