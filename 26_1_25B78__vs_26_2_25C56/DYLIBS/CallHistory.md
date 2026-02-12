## CallHistory

> `/System/Library/PrivateFrameworks/CallHistory.framework/Versions/A/CallHistory`

```diff

-106.200.81.1.14
-  __TEXT.__text: 0x1a0d94
-  __TEXT.__auth_stubs: 0x21c0
-  __TEXT.__objc_methlist: 0x3744
-  __TEXT.__const: 0x1dd44
-  __TEXT.__cstring: 0x4d86
-  __TEXT.__oslogstring: 0x5a89
-  __TEXT.__gcc_except_tab: 0x82c
+106.300.31.1.3
+  __TEXT.__text: 0x1a30c8
+  __TEXT.__auth_stubs: 0x21e0
+  __TEXT.__objc_methlist: 0x3834
+  __TEXT.__const: 0x1def4
+  __TEXT.__cstring: 0x4df6
+  __TEXT.__oslogstring: 0x5d99
+  __TEXT.__gcc_except_tab: 0x880
   __TEXT.__dlopen_cstrs: 0xe3
   __TEXT.__swift5_typeref: 0x513b
-  __TEXT.__swift5_reflstr: 0x6870
+  __TEXT.__swift5_reflstr: 0x6910
   __TEXT.__swift5_assocty: 0x1b98
-  __TEXT.__swift5_fieldmd: 0x5578
-  __TEXT.__constg_swiftt: 0x111c0
+  __TEXT.__swift5_fieldmd: 0x55d8
+  __TEXT.__constg_swiftt: 0x112e0
   __TEXT.__swift5_builtin: 0xdc
   __TEXT.__swift5_protos: 0x28
   __TEXT.__swift5_proto: 0xde4

   __TEXT.__swift_as_ret: 0xbc
   __TEXT.__swift5_capture: 0x2fc
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x63a8
-  __TEXT.__eh_frame: 0x76e0
-  __TEXT.__objc_classname: 0x616
-  __TEXT.__objc_methname: 0x95d1
-  __TEXT.__objc_methtype: 0x1166
-  __TEXT.__objc_stubs: 0x74e0
+  __TEXT.__unwind_info: 0x6410
+  __TEXT.__eh_frame: 0x7740
+  __TEXT.__objc_classname: 0x66d
+  __TEXT.__objc_methname: 0x97d5
+  __TEXT.__objc_methtype: 0x11d4
+  __TEXT.__objc_stubs: 0x7640
   __DATA_CONST.__got: 0x978
-  __DATA_CONST.__const: 0x728
-  __DATA_CONST.__objc_classlist: 0x448
+  __DATA_CONST.__const: 0x758
+  __DATA_CONST.__objc_classlist: 0x450
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0xb8
+  __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2418
+  __DATA_CONST.__objc_selrefs: 0x2458
   __DATA_CONST.__objc_protorefs: 0x18
-  __DATA_CONST.__objc_superrefs: 0x130
-  __AUTH_CONST.__auth_got: 0x10f0
-  __AUTH_CONST.__auth_ptr: 0xee8
-  __AUTH_CONST.__const: 0x5740
+  __DATA_CONST.__objc_superrefs: 0x138
+  __AUTH_CONST.__auth_got: 0x1100
+  __AUTH_CONST.__auth_ptr: 0xf08
+  __AUTH_CONST.__const: 0x57a0
   __AUTH_CONST.__cfstring: 0x2e00
-  __AUTH_CONST.__objc_const: 0x13a88
+  __AUTH_CONST.__objc_const: 0x14360
   __AUTH_CONST.__objc_intobj: 0x78
-  __AUTH.__objc_data: 0x1b40
-  __AUTH.__data: 0x14c40
-  __DATA.__objc_ivar: 0x29c
-  __DATA.__data: 0x46c0
-  __DATA.__bss: 0x1e2f0
+  __AUTH.__objc_data: 0x1b90
+  __AUTH.__data: 0x14d98
+  __DATA.__objc_ivar: 0x2ac
+  __DATA.__data: 0x4788
+  __DATA.__bss: 0x1e340
   __DATA.__common: 0x118
   __DATA_DIRTY.__objc_data: 0xe60
   __DATA_DIRTY.__bss: 0xe0

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
   - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreLocation.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftIntents.dylib
   - /usr/lib/swift/libswiftMetal.dylib
   - /usr/lib/swift/libswiftOSLog.dylib
   - /usr/lib/swift/libswiftObjectiveC.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A9063DEB-1A1F-37AE-9A6F-63B892DB1B18
-  Functions: 12103
-  Symbols:   6106
+  UUID: 47859B79-B3AA-385B-8E37-354FCFB7ADD2
+  Functions: 12176
+  Symbols:   6181
   CStrings:  0
 
Symbols:
+ -[CHDatabaseLocationProvider init]
+ -[CHDatabaseLocationProvider permanentDatabaseLocationWithError:]
+ -[CHDatabaseLocationProvider temporaryDatabaseLocationWithError:]
+ -[CallDBManagerClient createPermanent].cold.4
+ -[CallDBManagerClient createPermanent].cold.5
+ -[CallDBManagerClient createTemporary].cold.3
+ -[CallDBManagerClient createTemporary].cold.4
+ -[CallDBManagerClient createTemporary].cold.5
+ -[CallDBManagerClient databaseLocationProvider]
+ -[CallDBManagerClient handleTemporaryCreated]
+ -[CallDBManagerClient initWithProcessHandle:metaInfoProvider:]
+ -[CallDBManagerClient initWithProcessHandle:metaInfoProvider:databaseLocationProvider:]
+ -[CallDBManagerClient init]
+ -[CallDBManagerClient interruptionRetryCount]
+ -[CallDBManagerClient metaInfoProvider]
+ -[CallDBManagerClient setInterruptionRetryCount:]
+ -[CallDBManagerClient validatePermDatabase].cold.1
+ -[CallDBManagerClient validateTempDatabase].cold.1
+ -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:isTemporary:]
+ -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:isTemporary:].cold.1
+ -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:isTemporary:].cold.2
+ -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:isTemporary:].cold.3
+ -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:isTemporary:].cold.4
+ -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:isTemporary:]
+ -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:isTemporary:].cold.1
+ -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:isTemporary:].cold.2
+ -[CallDBManagerServer createPermanent].cold.1
+ -[CallDBManagerServer createPermanent].cold.2
+ -[CallDBManagerServer createTemporary].cold.1
+ -[CallDBManagerServer createTemporary].cold.2
+ -[CallDBManagerServer handleBootUpFailure:isTemporary:]
+ -[CallDBManagerServer handleBootUpFailure:isTemporary:].cold.1
+ -[CallDBManagerServer initWithDeviceObserver:metaInfoProvider:]
+ -[CallDBManagerServer metaInfoProvider]
+ OBJC_IVAR_$_CallDBManagerClient._databaseLocationProvider
+ OBJC_IVAR_$_CallDBManagerClient._interruptionRetryCount
+ OBJC_IVAR_$_CallDBManagerClient._metaInfoProvider
+ OBJC_IVAR_$_CallDBManagerServer._metaInfoProvider
+ _OBJC_CLASS_$_CHDatabaseLocationProvider
+ _OBJC_METACLASS_$_CHDatabaseLocationProvider
+ __45-[CallDBManagerClient createHelperConnection]_block_invoke.70
+ __45-[CallDBManagerClient createHelperConnection]_block_invoke.70.cold.1
+ __45-[CallDBManagerClient createHelperConnection]_block_invoke.cold.3
+ __OBJC_$_INSTANCE_METHODS_CHDatabaseLocationProvider
+ __OBJC_$_PROP_LIST_CHDatabaseLocationProvider
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CHDatabaseLocationProviderProtocol
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_CallDBMetaInfoProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CHDatabaseLocationProviderProtocol
+ __OBJC_$_PROTOCOL_METHOD_TYPES_CallDBMetaInfoProtocol
+ __OBJC_$_PROTOCOL_REFS_CHDatabaseLocationProviderProtocol
+ __OBJC_$_PROTOCOL_REFS_CallDBMetaInfoProtocol
+ __OBJC_CLASS_PROTOCOLS_$_CHDatabaseLocationProvider
+ __OBJC_CLASS_PROTOCOLS_$_CallDBMetaInfo
+ __OBJC_CLASS_RO_$_CHDatabaseLocationProvider
+ __OBJC_LABEL_PROTOCOL_$_CHDatabaseLocationProviderProtocol
+ __OBJC_LABEL_PROTOCOL_$_CallDBMetaInfoProtocol
+ __OBJC_METACLASS_RO_$_CHDatabaseLocationProvider
+ __OBJC_PROTOCOL_$_CHDatabaseLocationProviderProtocol
+ __OBJC_PROTOCOL_$_CallDBMetaInfoProtocol
+ ___45-[CallDBManagerClient initWithProcessHandle:]_block_invoke
+ ___46-[CallDBManagerServer initWithDeviceObserver:]_block_invoke
+ ___87-[CallDBManagerClient initWithProcessHandle:metaInfoProvider:databaseLocationProvider:]_block_invoke
+ ___block_descriptor_32_e41_"<CallDBMetaInfoProtocol>"16?0"NSURL"8l
+ __block_literal_global.4
+ __block_literal_global.42
+ __block_literal_global.47
+ __swift_FORCE_LOAD_$_swiftCoreLocation
+ __swift_FORCE_LOAD_$_swiftCoreLocation_$_CallHistory
+ __swift_FORCE_LOAD_$_swiftIntents
+ __swift_FORCE_LOAD_$_swiftIntents_$_CallHistory
+ _objc_msgSend$bootUpDBAtLocation:isEncrypted:isTemporary:
+ _objc_msgSend$bootUpDBAtLocationWithRecovery:isEncrypted:isTemporary:
+ _objc_msgSend$databaseLocationProvider
+ _objc_msgSend$handleBootUpFailure:isTemporary:
+ _objc_msgSend$initWithDeviceObserver:metaInfoProvider:
+ _objc_msgSend$initWithProcessHandle:
+ _objc_msgSend$initWithProcessHandle:metaInfoProvider:
+ _objc_msgSend$initWithProcessHandle:metaInfoProvider:databaseLocationProvider:
+ _objc_msgSend$interruptionRetryCount
+ _objc_msgSend$metaInfoProvider
+ _objc_msgSend$permanentDatabaseLocationWithError:
+ _objc_msgSend$setInterruptionRetryCount:
+ _objc_msgSend$temporaryDatabaseLocationWithError:
+ _objc_msgSend$validateTempDatabase
- -[CallDBManagerClient setCurrentProcessHandle:]
- -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:]
- -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:].cold.1
- -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:].cold.2
- -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:].cold.3
- -[CallDBManagerServer bootUpDBAtLocation:isEncrypted:].cold.4
- -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:]
- -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:].cold.1
- -[CallDBManagerServer bootUpDBAtLocationWithRecovery:isEncrypted:].cold.2
- -[CallDBManagerServer handleBootUpFailure:]
- __45-[CallDBManagerClient createHelperConnection]_block_invoke.64
- __45-[CallDBManagerClient createHelperConnection]_block_invoke.64.cold.1
- __45-[CallDBManagerClient pokeSyncHelperToInitDB]_block_invoke.cold.1
- __45-[CallDBManagerClient pokeSyncHelperToInitDB]_block_invoke.cold.2
- __block_literal_global.44
- _objc_msgSend$bootUpDBAtLocation:isEncrypted:
- _objc_msgSend$bootUpDBAtLocationWithRecovery:isEncrypted:
- _objc_msgSend$handleBootUpFailure:

```
