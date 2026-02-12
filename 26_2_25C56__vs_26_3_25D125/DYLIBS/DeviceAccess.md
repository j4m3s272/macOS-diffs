## DeviceAccess

> `/System/Library/PrivateFrameworks/DeviceAccess.framework/Versions/A/DeviceAccess`

```diff

-322.8.0.0.0
-  __TEXT.__text: 0x39c40
-  __TEXT.__auth_stubs: 0x1070
-  __TEXT.__objc_methlist: 0x2f64
-  __TEXT.__cstring: 0x68d2
-  __TEXT.__gcc_except_tab: 0x900
-  __TEXT.__const: 0x3e8
-  __TEXT.__swift5_typeref: 0x246
-  __TEXT.__constg_swiftt: 0x31c
-  __TEXT.__swift5_builtin: 0x14
-  __TEXT.__swift5_types: 0x18
-  __TEXT.__oslogstring: 0x1dd
-  __TEXT.__swift5_reflstr: 0xd8
-  __TEXT.__swift5_fieldmd: 0xf4
-  __TEXT.__swift5_proto: 0x10
+323.7.0.0.0
+  __TEXT.__text: 0x3ee14
+  __TEXT.__auth_stubs: 0x1320
+  __TEXT.__objc_methlist: 0x30e4
+  __TEXT.__cstring: 0x6492
+  __TEXT.__gcc_except_tab: 0x8c4
+  __TEXT.__const: 0x5c8
+  __TEXT.__swift5_typeref: 0x258
+  __TEXT.__constg_swiftt: 0x3d0
+  __TEXT.__swift5_builtin: 0x28
+  __TEXT.__swift5_types: 0x1c
+  __TEXT.__swift5_mpenum: 0x14
+  __TEXT.__swift5_reflstr: 0x128
+  __TEXT.__swift5_fieldmd: 0x164
+  __TEXT.__oslogstring: 0x30d
+  __TEXT.__swift5_proto: 0x14
   __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_capture: 0x1c
-  __TEXT.__unwind_info: 0xd20
-  __TEXT.__eh_frame: 0x3a0
-  __TEXT.__objc_classname: 0x466
-  __TEXT.__objc_methname: 0x6073
-  __TEXT.__objc_methtype: 0x9ba
-  __TEXT.__objc_stubs: 0x3260
-  __DATA_CONST.__got: 0x388
-  __DATA_CONST.__const: 0x1f8
-  __DATA_CONST.__objc_classlist: 0x160
+  __TEXT.__unwind_info: 0xdc8
+  __TEXT.__eh_frame: 0x5b8
+  __TEXT.__objc_classname: 0x49d
+  __TEXT.__objc_methname: 0x603c
+  __TEXT.__objc_methtype: 0x977
+  __TEXT.__objc_stubs: 0x3040
+  __DATA_CONST.__got: 0x418
+  __DATA_CONST.__const: 0x218
+  __DATA_CONST.__objc_classlist: 0x170
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1630
+  __DATA_CONST.__objc_selrefs: 0x15f8
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__objc_superrefs: 0x108
-  __AUTH_CONST.__auth_got: 0x848
-  __AUTH_CONST.__auth_ptr: 0xb0
-  __AUTH_CONST.__const: 0xe28
-  __AUTH_CONST.__cfstring: 0x2620
-  __AUTH_CONST.__objc_const: 0x5470
+  __DATA_CONST.__objc_superrefs: 0x118
+  __AUTH_CONST.__auth_got: 0x9a0
+  __AUTH_CONST.__auth_ptr: 0xd0
+  __AUTH_CONST.__const: 0xe00
+  __AUTH_CONST.__cfstring: 0x2780
+  __AUTH_CONST.__objc_const: 0x5840
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x630
-  __AUTH.__data: 0x178
-  __DATA.__objc_ivar: 0x494
-  __DATA.__data: 0xab8
-  __DATA.__bss: 0x240
+  __AUTH.__objc_data: 0x6b0
+  __AUTH.__data: 0x288
+  __DATA.__objc_ivar: 0x4b4
+  __DATA.__data: 0xb50
+  __DATA.__bss: 0x2c0
+  __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__data: 0x78
   __DATA_DIRTY.__common: 0x8

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
+  - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 85E32C4F-44C2-3E6B-A53A-C803F4672D9C
-  Functions: 1507
-  Symbols:   2970
+  UUID: E67BFF5C-2DBA-38B1-A44D-B21DEC62DC7F
+  Functions: 1588
+  Symbols:   3021
   CStrings:  0
 
Symbols:
+ +[DAEventExtension allocInitWithXPCObject:error:]
+ +[DAExtensionEventLifecycle supportsSecureCoding]
+ +[DAExtensionSessionConfiguration supportsSecureCoding]
+ -[DACryptoInfo accessoryEncapsulatedKey]
+ -[DACryptoInfo bluetoothIdentifier]
+ -[DACryptoInfo encapsulatedKey]
+ -[DACryptoInfo setAccessoryEncapsulatedKey:]
+ -[DACryptoInfo setBluetoothIdentifier:]
+ -[DACryptoInfo setEncapsulatedKey:]
+ -[DACryptoInfo setVersion:]
+ -[DACryptoInfo updateWithDACryptoInfo:]
+ -[DACryptoInfo version]
+ -[DAEventExtension extensionType]
+ -[DAEventExtension setExtensionType:]
+ -[DAExtension _invalidated].cold.3
+ -[DAExtension dispatchQueue]
+ -[DAExtension extensionIdentity]
+ -[DAExtension initWithDevice:identity:type:]
+ -[DAExtension initWithDevice:identity:type:].cold.1
+ -[DAExtension invalidationHandler]
+ -[DAExtension setDispatchQueue:]
+ -[DAExtension setInvalidationHandler:]
+ -[DAExtension setType:]
+ -[DAExtensionEventData accessoryService]
+ -[DAExtensionEventData capabilityFlags]
+ -[DAExtensionEventData destination]
+ -[DAExtensionEventData initWithDevice:data:capabilityFlag:]
+ -[DAExtensionEventData initWithDevice:data:service:]
+ -[DAExtensionEventData setDestination:]
+ -[DAExtensionEventKeyExchange cryptoInfo]
+ -[DAExtensionEventKeyExchange initWithEventType:device:cryptoInfo:]
+ -[DAExtensionEventKeyExchange setCryptoInfo:]
+ -[DAExtensionEventLifecycle descriptionWithLevel:]
+ -[DAExtensionEventLifecycle description]
+ -[DAExtensionEventLifecycle encodeWithCoder:]
+ -[DAExtensionEventLifecycle encodeWithXPCObject:]
+ -[DAExtensionEventLifecycle initWithCoder:]
+ -[DAExtensionEventLifecycle initWithCoder:].cold.1
+ -[DAExtensionEventLifecycle initWithDevice:eventType:extensionType:]
+ -[DAExtensionEventLifecycle initWithXPCObject:error:]
+ -[DAExtensionSession .cxx_destruct]
+ -[DAExtensionSession _activateDirect]
+ -[DAExtensionSession _activateDirect].cold.1
+ -[DAExtensionSession _activateXPCCompleted:]
+ -[DAExtensionSession _activateXPCStart:]
+ -[DAExtensionSession _activateXPCStart:].cold.1
+ -[DAExtensionSession _ensureXPCStarted]
+ -[DAExtensionSession _interrupted]
+ -[DAExtensionSession _interrupted].cold.1
+ -[DAExtensionSession _invalidated]
+ -[DAExtensionSession _invalidated].cold.1
+ -[DAExtensionSession _reportEvent:]
+ -[DAExtensionSession _reportEvent:].cold.1
+ -[DAExtensionSession _reportEventType:]
+ -[DAExtensionSession _xpcConnectionAccept:]
+ -[DAExtensionSession _xpcListenerEvent:]
+ -[DAExtensionSession _xpcListenerEvent:].cold.1
+ -[DAExtensionSession _xpcListenerEvent:].cold.2
+ -[DAExtensionSession _xpcReceivedDAExtensionEvent:]
+ -[DAExtensionSession _xpcReceivedDAExtensionEvent:].cold.1
+ -[DAExtensionSession _xpcReceivedDAExtensionEvent:].cold.2
+ -[DAExtensionSession _xpcReceivedMessage:]
+ -[DAExtensionSession _xpcReceivedMessage:].cold.1
+ -[DAExtensionSession activate]
+ -[DAExtensionSession clientID]
+ -[DAExtensionSession configuration]
+ -[DAExtensionSession descriptionWithLevel:]
+ -[DAExtensionSession description]
+ -[DAExtensionSession direct]
+ -[DAExtensionSession dispatchQueue]
+ -[DAExtensionSession encodeWithXPCObject:]
+ -[DAExtensionSession eventHandler]
+ -[DAExtensionSession initWithConfiguration:]
+ -[DAExtensionSession initWithConfiguration:].cold.1
+ -[DAExtensionSession initWithXPCObject:error:]
+ -[DAExtensionSession invalidate]
+ -[DAExtensionSession sendExtensionDataEvent:completionHandler:]
+ -[DAExtensionSession setClientID:]
+ -[DAExtensionSession setDirect:]
+ -[DAExtensionSession setDispatchQueue:]
+ -[DAExtensionSession setEventHandler:]
+ -[DAExtensionSession setXpcCnx:]
+ -[DAExtensionSession setXpcListenerEndpoint:]
+ -[DAExtensionSession xpcCnx]
+ -[DAExtensionSession xpcListenerEndpoint]
+ -[DAExtensionSession xpcReceivedMessage:]
+ -[DAExtensionSession xpcReceivedMessage:].cold.1
+ -[DAExtensionSession xpcReceivedMessage:].cold.2
+ -[DAExtensionSession xpcReceivedMessage:].cold.3
+ -[DAExtensionSessionConfiguration .cxx_destruct]
+ -[DAExtensionSessionConfiguration bundleID]
+ -[DAExtensionSessionConfiguration descriptionWithLevel:]
+ -[DAExtensionSessionConfiguration description]
+ -[DAExtensionSessionConfiguration device]
+ -[DAExtensionSessionConfiguration dispatchQueue]
+ -[DAExtensionSessionConfiguration encodeWithCoder:]
+ -[DAExtensionSessionConfiguration encodeWithXPCObject:]
+ -[DAExtensionSessionConfiguration initWithCoder:]
+ -[DAExtensionSessionConfiguration initWithCoder:].cold.1
+ -[DAExtensionSessionConfiguration initWithDevice:]
+ -[DAExtensionSessionConfiguration initWithDevice:].cold.1
+ -[DAExtensionSessionConfiguration initWithXPCObject:error:]
+ -[DAExtensionSessionConfiguration setBundleID:]
+ -[DAExtensionSessionConfiguration setDispatchQueue:]
+ GCC_except_table26
+ GCC_except_table5
+ OBJC_IVAR_$_DACryptoInfo._accessoryEncapsulatedKey
+ OBJC_IVAR_$_DACryptoInfo._bluetoothIdentifier
+ OBJC_IVAR_$_DACryptoInfo._encapsulatedKey
+ OBJC_IVAR_$_DACryptoInfo._version
+ OBJC_IVAR_$_DAEventExtension._extensionType
+ OBJC_IVAR_$_DAExtension._extensionConfiguration
+ OBJC_IVAR_$_DAExtension._extensionIdentity
+ OBJC_IVAR_$_DAExtension._extensionProcess
+ OBJC_IVAR_$_DAExtension._invalidationHandler
+ OBJC_IVAR_$_DAExtensionEventData._accessoryService
+ OBJC_IVAR_$_DAExtensionEventData._capabilityFlags
+ OBJC_IVAR_$_DAExtensionEventData._destination
+ OBJC_IVAR_$_DAExtensionEventKeyExchange._cryptoInfo
+ OBJC_IVAR_$_DAExtensionSession._activateCalled
+ OBJC_IVAR_$_DAExtensionSession._appContext
+ OBJC_IVAR_$_DAExtensionSession._clientID
+ OBJC_IVAR_$_DAExtensionSession._configuration
+ OBJC_IVAR_$_DAExtensionSession._direct
+ OBJC_IVAR_$_DAExtensionSession._dispatchQueue
+ OBJC_IVAR_$_DAExtensionSession._eventHandler
+ OBJC_IVAR_$_DAExtensionSession._invalidateCalled
+ OBJC_IVAR_$_DAExtensionSession._invalidateDone
+ OBJC_IVAR_$_DAExtensionSession._xpcCnx
+ OBJC_IVAR_$_DAExtensionSession._xpcEndpoint
+ OBJC_IVAR_$_DAExtensionSession._xpcListener
+ OBJC_IVAR_$_DAExtensionSession._xpcListenerEndpoint
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._bundleID
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._device
+ OBJC_IVAR_$_DAExtensionSessionConfiguration._dispatchQueue
+ _DACryptoSuiteVersionToString
+ _DAExtensionCapabilityFlagFromTCCString
+ _NSClassFromString
+ _OBJC_CLASS_$_DAExtensionEventLifecycle
+ _OBJC_CLASS_$_DAExtensionSession
+ _OBJC_CLASS_$_DAExtensionSessionConfiguration
+ _OBJC_METACLASS_$_DAExtensionEventLifecycle
+ _OBJC_METACLASS_$_DAExtensionSession
+ _OBJC_METACLASS_$_DAExtensionSessionConfiguration
+ __30-[DAExtension _activateDirect]_block_invoke.57
+ __30-[DAExtension _activateDirect]_block_invoke.80
+ __30-[DAExtension _activateDirect]_block_invoke.80.cold.1
+ __30-[DAExtensionSession activate]_block_invoke.cold.1
+ __32-[DAExtensionSession invalidate]_block_invoke.cold.1
+ __33-[DADevice descriptionWithLevel:]_block_invoke.380
+ __63-[DAExtensionSession sendExtensionDataEvent:completionHandler:]_block_invoke.cold.1
+ __DATA__TtC12DeviceAccessP33_5AB05284E0EF12DCB3E81D39A96118B815DACryptoSession
+ __IVARS__TtC12DeviceAccess18DACryptoKitManager
+ __IVARS__TtC12DeviceAccessP33_5AB05284E0EF12DCB3E81D39A96118B815DACryptoSession
+ __METACLASS_DATA__TtC12DeviceAccessP33_5AB05284E0EF12DCB3E81D39A96118B815DACryptoSession
+ __OBJC_$_CLASS_METHODS_DAExtensionEventLifecycle
+ __OBJC_$_CLASS_METHODS_DAExtensionSessionConfiguration
+ __OBJC_$_CLASS_PROP_LIST_DAExtensionSessionConfiguration
+ __OBJC_$_INSTANCE_METHODS_DAExtensionEventLifecycle
+ __OBJC_$_INSTANCE_METHODS_DAExtensionSession
+ __OBJC_$_INSTANCE_METHODS_DAExtensionSessionConfiguration
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionSession
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionSessionConfiguration
+ __OBJC_$_PROP_LIST_DAExtensionSession
+ __OBJC_$_PROP_LIST_DAExtensionSessionConfiguration
+ __OBJC_CLASS_PROTOCOLS_$_DAExtensionSession
+ __OBJC_CLASS_PROTOCOLS_$_DAExtensionSessionConfiguration
+ __OBJC_CLASS_RO_$_DAExtensionEventLifecycle
+ __OBJC_CLASS_RO_$_DAExtensionSession
+ __OBJC_CLASS_RO_$_DAExtensionSessionConfiguration
+ __OBJC_METACLASS_RO_$_DAExtensionEventLifecycle
+ __OBJC_METACLASS_RO_$_DAExtensionSession
+ __OBJC_METACLASS_RO_$_DAExtensionSessionConfiguration
+ ___27-[DAExtension reportEvent:]_block_invoke
+ ___30-[DAExtensionSession activate]_block_invoke
+ ___32-[DAExtensionSession invalidate]_block_invoke
+ ___39-[DAExtensionSession _ensureXPCStarted]_block_invoke
+ ___40-[DAExtensionSession _activateXPCStart:]_block_invoke
+ ___44-[DAExtension initWithDevice:identity:type:]_block_invoke
+ ___44-[DAExtensionSession _activateXPCCompleted:]_block_invoke
+ ___63-[DAExtensionSession sendExtensionDataEvent:completionHandler:]_block_invoke
+ ___63-[DAExtensionSession sendExtensionDataEvent:completionHandler:]_block_invoke_2
+ ___block_descriptor_40_e8_32r_e48_v32?0"NSString"8"DADeviceAppAccessInfo"16^B24l
+ ___swift_destroy_boxed_opaque_existential_0Tm
+ ___swift_memcpy24_8
+ __swiftEmptyArrayStorage
+ __swiftEmptyDictionarySingleton
+ __swiftImmortalRefCount
+ __swift_stdlib_malloc_size
+ _bzero
+ _gLogCategory_DAExtensionSession
+ _get_enum_tag_for_layout_string So8DACryptoC12DeviceAccessE5ErrorO
+ _malloc_size
+ _memmove
+ _objc_msgSend$_xpcReceivedDAExtensionEvent:
+ _objc_msgSend$accessoryEncapsulatedKey
+ _objc_msgSend$appAccessInfoMap
+ _objc_msgSend$ciphersuite
+ _objc_msgSend$encapsulatedKey
+ _objc_msgSend$initWithConfiguration:
+ _objc_msgSend$privateKey
+ _objc_msgSend$setAccessoryEncapsulatedKey:
+ _objc_msgSend$setCiphersuite:
+ _objc_msgSend$setEncapsulatedKey:
+ _objc_msgSend$setExtensionType:
+ _objc_msgSend$setVersion:
+ _objc_msgSend$version
+ _swift_arrayDestroy
+ _swift_beginAccess
+ _swift_cvw_enumFn_getEnumTag
+ _swift_endAccess
+ _swift_getObjectType
+ _swift_unknownObjectRetain
+ _swift_updateClassMetadata2
+ _symbolic SDySS_____G 12DeviceAccess15DACryptoSession33_5AB05284E0EF12DCB3E81D39A96118B8LLC
+ _symbolic SS_______pt s5ErrorP
+ _symbolic So8DACryptoC
+ _symbolic _____ 12DeviceAccess15DACryptoSession33_5AB05284E0EF12DCB3E81D39A96118B8LLC
+ _symbolic _____ 9CryptoKit4HPKEO6SenderV
+ _symbolic _____ So20DACryptoSuiteVersionV
+ _symbolic _____ So8DACryptoC12DeviceAccessE5ErrorO
+ _symbolic _____Sg 9CryptoKit12SymmetricKeyV
+ _symbolic _____Sg 9CryptoKit3AESO3GCMO5NonceV
+ _symbolic _____Sg 9CryptoKit4HPKEO9RecipientV
+ _symbolic _____So12DACryptoInfoCKc 9CryptoKit4HPKEO9RecipientV
+ _symbolic _____ySS_____G s18_DictionaryStorageC 12DeviceAccess15DACryptoSession33_5AB05284E0EF12DCB3E81D39A96118B8LLC
+ _symbolic _____y_____G s23_ContiguousArrayStorageC s5UInt8V
+ _type_layout_string So8DACryptoC12DeviceAccessE5ErrorO
- -[DACryptoInfo info]
- -[DACryptoInfo setInfo:]
- -[DAExtension ekExtension]
- -[DAExtension initWithCoordinator:ekExtension:type:transportType:]
- -[DAExtension setEkExtension:]
- -[DAExtension transportType]
- -[DAExtensionCoordinator .cxx_destruct]
- -[DAExtensionCoordinator _activateDirect]
- -[DAExtensionCoordinator _activateExtension:]
- -[DAExtensionCoordinator _activateExtension:].cold.1
- -[DAExtensionCoordinator _activateExtension:].cold.2
- -[DAExtensionCoordinator _extensionActivatedWithType:transportType:]
- -[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:]
- -[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:].cold.1
- -[DAExtensionCoordinator _extensionEnsureStoppedWithType:transportType:]
- -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:]
- -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:].cold.1
- -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:].cold.2
- -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:]
- -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:].cold.1
- -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:].cold.2
- -[DAExtensionCoordinator _extensionWithType:transportType:]
- -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:]
- -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.1
- -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.2
- -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.3
- -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.4
- -[DAExtensionCoordinator _handleAccessoryTransportEvent:transportType:]
- -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:]
- -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:].cold.1
- -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:].cold.2
- -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:]
- -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:].cold.1
- -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:].cold.2
- -[DAExtensionCoordinator _handleEvent:type:transportType:]
- -[DAExtensionCoordinator _interrupted]
- -[DAExtensionCoordinator _interrupted].cold.1
- -[DAExtensionCoordinator _invalidateExtensions]
- -[DAExtensionCoordinator _invalidate]
- -[DAExtensionCoordinator _invalidate].cold.1
- -[DAExtensionCoordinator _invalidated]
- -[DAExtensionCoordinator _invalidated].cold.1
- -[DAExtensionCoordinator _performKeyExchange]
- -[DAExtensionCoordinator _reportEvent:]
- -[DAExtensionCoordinator _reportEvent:].cold.1
- -[DAExtensionCoordinator _reportEventToSessions:]
- -[DAExtensionCoordinator _reportEventType:]
- -[DAExtensionCoordinator _update]
- -[DAExtensionCoordinator _update].cold.1
- -[DAExtensionCoordinator _update].cold.2
- -[DAExtensionCoordinator activate]
- -[DAExtensionCoordinator addSession:]
- -[DAExtensionCoordinator addSession:].cold.1
- -[DAExtensionCoordinator bundleID]
- -[DAExtensionCoordinator descriptionWithLevel:]
- -[DAExtensionCoordinator description]
- -[DAExtensionCoordinator device]
- -[DAExtensionCoordinator dispatchQueue]
- -[DAExtensionCoordinator eventHandler]
- -[DAExtensionCoordinator getExtensionPidByType:transport:]
- -[DAExtensionCoordinator initWithDevice:bundleID:]
- -[DAExtensionCoordinator initWithDevice:bundleID:].cold.1
- -[DAExtensionCoordinator initWithDevice:bundleID:].cold.2
- -[DAExtensionCoordinator invalidateWithReason:]
- -[DAExtensionCoordinator invalidate]
- -[DAExtensionCoordinator removeSession:]
- -[DAExtensionCoordinator sessionSet]
- -[DAExtensionCoordinator setDispatchQueue:]
- -[DAExtensionCoordinator setEventHandler:]
- -[DAExtensionCoordinator update]
- -[DAExtensionEventData initWithDevice:data:key:]
- -[DAExtensionEventData key]
- -[DAExtensionEventData setKey:]
- -[DAExtensionEventKeyExchange bundleID]
- -[DAExtensionEventKeyExchange context]
- -[DAExtensionEventKeyExchange initWithDevice:publicKey:]
- -[DAExtensionEventKeyExchange initWithDevice:publicKey:context:]
- -[DAExtensionEventKeyExchange publicKey]
- -[DAExtensionEventKeyExchange setBundleID:]
- -[DAExtensionEventKeyExchange setContext:]
- -[DAExtensionEventKeyExchange setPublicKey:]
- GCC_except_table13
- GCC_except_table15
- GCC_except_table22
- GCC_except_table36
- GCC_except_table4
- OBJC_IVAR_$_DACryptoInfo._info
- OBJC_IVAR_$_DAExtension._ekExtension
- OBJC_IVAR_$_DAExtension._ekExtensionProcess
- OBJC_IVAR_$_DAExtension._ekHostConfiguration
- OBJC_IVAR_$_DAExtension._transportType
- OBJC_IVAR_$_DAExtensionCoordinator._activateCalled
- OBJC_IVAR_$_DAExtensionCoordinator._bundleID
- OBJC_IVAR_$_DAExtensionCoordinator._device
- OBJC_IVAR_$_DAExtensionCoordinator._dispatchQueue
- OBJC_IVAR_$_DAExtensionCoordinator._eventHandler
- OBJC_IVAR_$_DAExtensionCoordinator._extensionMap
- OBJC_IVAR_$_DAExtensionCoordinator._invalidateCalled
- OBJC_IVAR_$_DAExtensionCoordinator._invalidateDone
- OBJC_IVAR_$_DAExtensionCoordinator._invalidateReason
- OBJC_IVAR_$_DAExtensionCoordinator._relaunchExtensions
- OBJC_IVAR_$_DAExtensionCoordinator._sessionAdded
- OBJC_IVAR_$_DAExtensionCoordinator._sessionSet
- OBJC_IVAR_$_DAExtensionEventData._key
- OBJC_IVAR_$_DAExtensionEventKeyExchange._bundleID
- OBJC_IVAR_$_DAExtensionEventKeyExchange._context
- OBJC_IVAR_$_DAExtensionEventKeyExchange._publicKey
- _DAAccessoryTransportTypeToString
- _NSDataWithHex
- _OBJC_CLASS_$_DACryptoPrivate
- _OBJC_CLASS_$_DAExtensionCoordinator
- _OBJC_METACLASS_$_DACryptoPrivate
- _OBJC_METACLASS_$_DAExtensionCoordinator
- __30-[DAExtension _activateDirect]_block_invoke.58
- __30-[DAExtension _activateDirect]_block_invoke.81
- __30-[DAExtension _activateDirect]_block_invoke.81.cold.1
- __33-[DADevice descriptionWithLevel:]_block_invoke.390
- __45-[DAExtensionCoordinator _performKeyExchange]_block_invoke.cold.1
- __45-[DAExtensionCoordinator _performKeyExchange]_block_invoke.cold.2
- __58-[DAExtensionCoordinator _handleEvent:type:transportType:]_block_invoke.cold.1
- __CLASS_METHODS_DACryptoPrivate
- __DATA_DACryptoPrivate
- __INSTANCE_METHODS_DACryptoPrivate
- __METACLASS_DATA_DACryptoPrivate
- __OBJC_$_INSTANCE_METHODS_DAExtensionCoordinator
- __OBJC_$_INSTANCE_VARIABLES_DAExtensionCoordinator
- __OBJC_$_PROP_LIST_DAExtensionCoordinator
- __OBJC_CLASS_RO_$_DAExtensionCoordinator
- __OBJC_METACLASS_RO_$_DAExtensionCoordinator
- ___32-[DAExtensionCoordinator update]_block_invoke
- ___34-[DAExtensionCoordinator activate]_block_invoke
- ___36-[DAExtensionCoordinator invalidate]_block_invoke
- ___45-[DAExtensionCoordinator _activateExtension:]_block_invoke
- ___45-[DAExtensionCoordinator _performKeyExchange]_block_invoke
- ___47-[DAExtensionCoordinator invalidateWithReason:]_block_invoke
- ___49-[DAExtensionCoordinator _reportEventToSessions:]_block_invoke
- ___58-[DAExtensionCoordinator _handleEvent:type:transportType:]_block_invoke
- ___72-[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:]_block_invoke
- ___block_descriptor_40_e8_32r_e30_v16?0"_EXExtensionIdentity"8l
- ___block_descriptor_56_e8_32s40s_e17_v16?0"DAEvent"8l
- ___block_descriptor_64_e8_32s40s_e5_v8?0l
- ___swift_destroy_boxed_opaque_existential_1
- ___swift_memcpy16_8
- _gLogCategory_DAExtensionCoordinator
- _objc_msgSend$_extensionActivatedWithType:transportType:
- _objc_msgSend$_extensionEnsureStartedWithType:transportType:
- _objc_msgSend$_extensionEnsureStoppedWithType:transportType:
- _objc_msgSend$_extensionInvalidatedWithType:transportType:
- _objc_msgSend$_extensionShouldRunWithType:transportType:
- _objc_msgSend$_extensionWithType:transportType:
- _objc_msgSend$_findExtensionWithType:transportType:completion:
- _objc_msgSend$_handleAccessoryTransportEvent:transportType:
- _objc_msgSend$_handleAccessoryTransportInternetEvent:
- _objc_msgSend$_handleAccessoryTransportLocalEvent:
- _objc_msgSend$_handleEvent:type:transportType:
- _objc_msgSend$_invalidateExtensions
- _objc_msgSend$_performKeyExchange
- _objc_msgSend$_reportEventToSessions:
- _objc_msgSend$_update
- _objc_msgSend$componentsJoinedByString:
- _objc_msgSend$connectionStatus
- _objc_msgSend$containsObject:
- _objc_msgSend$cryptoInfo
- _objc_msgSend$eventHandler
- _objc_msgSend$executeQuery:
- _objc_msgSend$initWithCoordinator:ekExtension:type:transportType:
- _objc_msgSend$initWithDevice:publicKey:
- _objc_msgSend$setConnectionStatus:
- _objc_msgSend$setContext:
- _objc_msgSend$setData:
- _objc_msgSend$setEventHandler:
- _objc_msgSend$setKey:
- _objc_msgSend$transportType
- _objc_msgSend$update
- _swift_getErrorValue
- _symbolic 10PrivateKey_____Qz 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP
- _symbolic 10PrivateKey______06PublicB0_____QZ 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP 9CryptoKit13KEMPrivateKeyP
- _symbolic 9PublicKey_____Qz 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP
- _symbolic SSSg
- _symbolic _____ 12DeviceAccess13DACryptoErrorV
- _symbolic _____ So13DACryptoSuiteV
- _symbolic _____So12DACryptoInfoC______tKc 9CryptoKit4HPKEO9RecipientV 10Foundation4DataV
- _type_layout_string 12DeviceAccess13DACryptoErrorV

```
