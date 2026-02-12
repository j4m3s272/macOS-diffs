## DeviceAccess

> `/System/Library/PrivateFrameworks/DeviceAccess.framework/Versions/A/DeviceAccess`

```diff

-321.9.0.0.0
-  __TEXT.__text: 0x2d2a0
-  __TEXT.__auth_stubs: 0xc20
-  __TEXT.__objc_methlist: 0x26ac
-  __TEXT.__cstring: 0x54c7
-  __TEXT.__gcc_except_tab: 0x758
-  __TEXT.__const: 0x268
-  __TEXT.__swift5_typeref: 0x119
-  __TEXT.__oslogstring: 0x17d
+322.8.0.0.0
+  __TEXT.__text: 0x39c40
+  __TEXT.__auth_stubs: 0x1070
+  __TEXT.__objc_methlist: 0x2f64
+  __TEXT.__cstring: 0x68d2
+  __TEXT.__gcc_except_tab: 0x900
+  __TEXT.__const: 0x3e8
+  __TEXT.__swift5_typeref: 0x246
+  __TEXT.__constg_swiftt: 0x31c
+  __TEXT.__swift5_builtin: 0x14
+  __TEXT.__swift5_types: 0x18
+  __TEXT.__oslogstring: 0x1dd
+  __TEXT.__swift5_reflstr: 0xd8
+  __TEXT.__swift5_fieldmd: 0xf4
+  __TEXT.__swift5_proto: 0x10
+  __TEXT.__swift5_protos: 0x8
   __TEXT.__swift5_capture: 0x1c
-  __TEXT.__swift5_fieldmd: 0x6c
-  __TEXT.__constg_swiftt: 0x1b0
-  __TEXT.__swift5_reflstr: 0x88
-  __TEXT.__swift5_protos: 0x4
-  __TEXT.__swift5_proto: 0x8
-  __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x9f8
-  __TEXT.__objc_classname: 0x382
-  __TEXT.__objc_methname: 0x565d
-  __TEXT.__objc_methtype: 0x7b9
-  __TEXT.__objc_stubs: 0x2ba0
-  __DATA_CONST.__got: 0x2d0
-  __DATA_CONST.__const: 0x1b0
-  __DATA_CONST.__objc_classlist: 0x110
-  __DATA_CONST.__objc_protolist: 0x50
+  __TEXT.__unwind_info: 0xd20
+  __TEXT.__eh_frame: 0x3a0
+  __TEXT.__objc_classname: 0x466
+  __TEXT.__objc_methname: 0x6073
+  __TEXT.__objc_methtype: 0x9ba
+  __TEXT.__objc_stubs: 0x3260
+  __DATA_CONST.__got: 0x388
+  __DATA_CONST.__const: 0x1f8
+  __DATA_CONST.__objc_classlist: 0x160
+  __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1378
-  __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0xd8
-  __AUTH_CONST.__auth_got: 0x620
-  __AUTH_CONST.__auth_ptr: 0x30
-  __AUTH_CONST.__const: 0xcf8
-  __AUTH_CONST.__cfstring: 0x21c0
-  __AUTH_CONST.__objc_const: 0x45e0
+  __DATA_CONST.__objc_selrefs: 0x1630
+  __DATA_CONST.__objc_protorefs: 0x38
+  __DATA_CONST.__objc_superrefs: 0x108
+  __AUTH_CONST.__auth_got: 0x848
+  __AUTH_CONST.__auth_ptr: 0xb0
+  __AUTH_CONST.__const: 0xe28
+  __AUTH_CONST.__cfstring: 0x2620
+  __AUTH_CONST.__objc_const: 0x5470
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x320
-  __DATA.__objc_ivar: 0x3e4
-  __DATA.__data: 0x7a8
-  __DATA.__bss: 0x140
+  __AUTH.__objc_data: 0x630
+  __AUTH.__data: 0x178
+  __DATA.__objc_ivar: 0x494
+  __DATA.__data: 0xab8
+  __DATA.__bss: 0x240
   __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__data: 0x78
   __DATA_DIRTY.__common: 0x8

   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
+  - /System/Library/Frameworks/CryptoKit.framework/Versions/A/CryptoKit
   - /System/Library/Frameworks/ExtensionFoundation.framework/Versions/A/ExtensionFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Network.framework/Versions/A/Network

   - /System/Library/Frameworks/UniformTypeIdentifiers.framework/Versions/A/UniformTypeIdentifiers
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
+  - /System/Library/PrivateFrameworks/RunningBoardServices.framework/Versions/A/RunningBoardServices
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: A4D00B68-F142-3B05-9210-C898FE53E5BA
-  Functions: 1218
-  Symbols:   2496
+  UUID: 85E32C4F-44C2-3E6B-A53A-C803F4672D9C
+  Functions: 1507
+  Symbols:   2970
   CStrings:  0
 
Symbols:
+ +[DACryptoInfo keychainType]
+ +[DACryptoInfo supportsSecureCoding]
+ +[DAEventExtension supportsSecureCoding]
+ +[DAExtensionEventData supportsSecureCoding]
+ +[DAExtensionEventKeyExchange supportsSecureCoding]
+ -[DABluetoothPairingInfo initWithBluetoothIdentifier:pairedCTKD:appConfirmsAuth:pairingRequired:btSCPairing:]
+ -[DABluetoothPairingInfo secureConnectionPairing]
+ -[DACryptoInfo .cxx_destruct]
+ -[DACryptoInfo accessoryKey]
+ -[DACryptoInfo ciphersuite]
+ -[DACryptoInfo copyWithZone:]
+ -[DACryptoInfo descriptionWithLevel:]
+ -[DACryptoInfo description]
+ -[DACryptoInfo dictionaryRepresentation]
+ -[DACryptoInfo encodeWithCoder:]
+ -[DACryptoInfo encodeWithXPCObject:]
+ -[DACryptoInfo identifier]
+ -[DACryptoInfo info]
+ -[DACryptoInfo initWithCoder:]
+ -[DACryptoInfo initWithCoder:].cold.1
+ -[DACryptoInfo initWithDictionary:error:]
+ -[DACryptoInfo initWithXPCObject:error:]
+ -[DACryptoInfo initWithXPCObject:error:].cold.1
+ -[DACryptoInfo privateKey]
+ -[DACryptoInfo publicKey]
+ -[DACryptoInfo setAccessoryKey:]
+ -[DACryptoInfo setCiphersuite:]
+ -[DACryptoInfo setIdentifier:]
+ -[DACryptoInfo setInfo:]
+ -[DACryptoInfo setPrivateKey:]
+ -[DACryptoInfo setPublicKey:]
+ -[DADevice cryptoInfo]
+ -[DADevice setCryptoInfo:]
+ -[DAEventExtension .cxx_destruct]
+ -[DAEventExtension descriptionWithLevel:]
+ -[DAEventExtension device]
+ -[DAEventExtension encodeWithCoder:]
+ -[DAEventExtension encodeWithXPCObject:]
+ -[DAEventExtension initWithCoder:]
+ -[DAEventExtension initWithCoder:].cold.1
+ -[DAEventExtension initWithEventType:device:]
+ -[DAEventExtension initWithEventType:device:error:]
+ -[DAEventExtension initWithXPCObject:error:]
+ -[DAExtension .cxx_destruct]
+ -[DAExtension _activateDirect]
+ -[DAExtension _activated]
+ -[DAExtension _activated].cold.1
+ -[DAExtension _interrupted]
+ -[DAExtension _interrupted].cold.1
+ -[DAExtension _invalidate]
+ -[DAExtension _invalidate].cold.1
+ -[DAExtension _invalidated]
+ -[DAExtension _invalidated].cold.1
+ -[DAExtension _invalidated].cold.2
+ -[DAExtension _reportEventType:]
+ -[DAExtension activate]
+ -[DAExtension activate].cold.1
+ -[DAExtension descriptionWithLevel:]
+ -[DAExtension description]
+ -[DAExtension ekExtension]
+ -[DAExtension eventHandler]
+ -[DAExtension initWithCoordinator:ekExtension:type:transportType:]
+ -[DAExtension invalidateWithReason:]
+ -[DAExtension invalidate]
+ -[DAExtension name]
+ -[DAExtension pid]
+ -[DAExtension reportEvent:]
+ -[DAExtension reportEvent:].cold.1
+ -[DAExtension reportEventToExtension:]
+ -[DAExtension setEkExtension:]
+ -[DAExtension setEventHandler:]
+ -[DAExtension setName:]
+ -[DAExtension setPid:]
+ -[DAExtension transportType]
+ -[DAExtension type]
+ -[DAExtensionCoordinator .cxx_destruct]
+ -[DAExtensionCoordinator _activateDirect]
+ -[DAExtensionCoordinator _activateExtension:]
+ -[DAExtensionCoordinator _activateExtension:].cold.1
+ -[DAExtensionCoordinator _activateExtension:].cold.2
+ -[DAExtensionCoordinator _extensionActivatedWithType:transportType:]
+ -[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:]
+ -[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:].cold.1
+ -[DAExtensionCoordinator _extensionEnsureStoppedWithType:transportType:]
+ -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:]
+ -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:].cold.1
+ -[DAExtensionCoordinator _extensionInvalidatedWithType:transportType:].cold.2
+ -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:]
+ -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:].cold.1
+ -[DAExtensionCoordinator _extensionShouldRunWithType:transportType:].cold.2
+ -[DAExtensionCoordinator _extensionWithType:transportType:]
+ -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:]
+ -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.1
+ -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.2
+ -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.3
+ -[DAExtensionCoordinator _findExtensionWithType:transportType:completion:].cold.4
+ -[DAExtensionCoordinator _handleAccessoryTransportEvent:transportType:]
+ -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:]
+ -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:].cold.1
+ -[DAExtensionCoordinator _handleAccessoryTransportInternetEvent:].cold.2
+ -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:]
+ -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:].cold.1
+ -[DAExtensionCoordinator _handleAccessoryTransportLocalEvent:].cold.2
+ -[DAExtensionCoordinator _handleEvent:type:transportType:]
+ -[DAExtensionCoordinator _interrupted]
+ -[DAExtensionCoordinator _interrupted].cold.1
+ -[DAExtensionCoordinator _invalidateExtensions]
+ -[DAExtensionCoordinator _invalidate]
+ -[DAExtensionCoordinator _invalidate].cold.1
+ -[DAExtensionCoordinator _invalidated]
+ -[DAExtensionCoordinator _invalidated].cold.1
+ -[DAExtensionCoordinator _performKeyExchange]
+ -[DAExtensionCoordinator _reportEvent:]
+ -[DAExtensionCoordinator _reportEvent:].cold.1
+ -[DAExtensionCoordinator _reportEventToSessions:]
+ -[DAExtensionCoordinator _reportEventType:]
+ -[DAExtensionCoordinator _update]
+ -[DAExtensionCoordinator _update].cold.1
+ -[DAExtensionCoordinator _update].cold.2
+ -[DAExtensionCoordinator activate]
+ -[DAExtensionCoordinator addSession:]
+ -[DAExtensionCoordinator addSession:].cold.1
+ -[DAExtensionCoordinator bundleID]
+ -[DAExtensionCoordinator descriptionWithLevel:]
+ -[DAExtensionCoordinator description]
+ -[DAExtensionCoordinator device]
+ -[DAExtensionCoordinator dispatchQueue]
+ -[DAExtensionCoordinator eventHandler]
+ -[DAExtensionCoordinator getExtensionPidByType:transport:]
+ -[DAExtensionCoordinator initWithDevice:bundleID:]
+ -[DAExtensionCoordinator initWithDevice:bundleID:].cold.1
+ -[DAExtensionCoordinator initWithDevice:bundleID:].cold.2
+ -[DAExtensionCoordinator invalidateWithReason:]
+ -[DAExtensionCoordinator invalidate]
+ -[DAExtensionCoordinator removeSession:]
+ -[DAExtensionCoordinator sessionSet]
+ -[DAExtensionCoordinator setDispatchQueue:]
+ -[DAExtensionCoordinator setEventHandler:]
+ -[DAExtensionCoordinator update]
+ -[DAExtensionEventData .cxx_destruct]
+ -[DAExtensionEventData data]
+ -[DAExtensionEventData descriptionWithLevel:]
+ -[DAExtensionEventData description]
+ -[DAExtensionEventData encodeWithCoder:]
+ -[DAExtensionEventData encodeWithXPCObject:]
+ -[DAExtensionEventData initWithCoder:]
+ -[DAExtensionEventData initWithCoder:].cold.1
+ -[DAExtensionEventData initWithDevice:data:key:]
+ -[DAExtensionEventData initWithXPCObject:error:]
+ -[DAExtensionEventData key]
+ -[DAExtensionEventData setData:]
+ -[DAExtensionEventData setKey:]
+ -[DAExtensionEventKeyExchange .cxx_destruct]
+ -[DAExtensionEventKeyExchange bundleID]
+ -[DAExtensionEventKeyExchange context]
+ -[DAExtensionEventKeyExchange descriptionWithLevel:]
+ -[DAExtensionEventKeyExchange description]
+ -[DAExtensionEventKeyExchange encodeWithCoder:]
+ -[DAExtensionEventKeyExchange encodeWithXPCObject:]
+ -[DAExtensionEventKeyExchange initWithCoder:]
+ -[DAExtensionEventKeyExchange initWithCoder:].cold.1
+ -[DAExtensionEventKeyExchange initWithDevice:publicKey:]
+ -[DAExtensionEventKeyExchange initWithDevice:publicKey:context:]
+ -[DAExtensionEventKeyExchange initWithXPCObject:error:]
+ -[DAExtensionEventKeyExchange publicKey]
+ -[DAExtensionEventKeyExchange setBundleID:]
+ -[DAExtensionEventKeyExchange setContext:]
+ -[DAExtensionEventKeyExchange setPublicKey:]
+ -[DASession launchInteractionWithDevice:flags:reason:completionHandler:].cold.1
+ -[DASession pid]
+ -[DASession setPid:]
+ GCC_except_table13
+ GCC_except_table15
+ GCC_except_table18
+ GCC_except_table22
+ GCC_except_table36
+ GCC_except_table4
+ GCC_except_table85
+ OBJC_IVAR_$_DABluetoothPairingInfo._secureConnectionPairing
+ OBJC_IVAR_$_DACryptoInfo._accessoryKey
+ OBJC_IVAR_$_DACryptoInfo._ciphersuite
+ OBJC_IVAR_$_DACryptoInfo._identifier
+ OBJC_IVAR_$_DACryptoInfo._info
+ OBJC_IVAR_$_DACryptoInfo._privateKey
+ OBJC_IVAR_$_DACryptoInfo._publicKey
+ OBJC_IVAR_$_DADevice._cryptoInfo
+ OBJC_IVAR_$_DAEventExtension._device
+ OBJC_IVAR_$_DAExtension._activateCalled
+ OBJC_IVAR_$_DAExtension._bundleID
+ OBJC_IVAR_$_DAExtension._clientInvalidated
+ OBJC_IVAR_$_DAExtension._device
+ OBJC_IVAR_$_DAExtension._dispatchQueue
+ OBJC_IVAR_$_DAExtension._ekExtension
+ OBJC_IVAR_$_DAExtension._ekExtensionProcess
+ OBJC_IVAR_$_DAExtension._ekHostConfiguration
+ OBJC_IVAR_$_DAExtension._eventHandler
+ OBJC_IVAR_$_DAExtension._invalidateCalled
+ OBJC_IVAR_$_DAExtension._invalidateDone
+ OBJC_IVAR_$_DAExtension._invalidateReason
+ OBJC_IVAR_$_DAExtension._name
+ OBJC_IVAR_$_DAExtension._pid
+ OBJC_IVAR_$_DAExtension._transportType
+ OBJC_IVAR_$_DAExtension._type
+ OBJC_IVAR_$_DAExtension._xpcConnection
+ OBJC_IVAR_$_DAExtensionCoordinator._activateCalled
+ OBJC_IVAR_$_DAExtensionCoordinator._bundleID
+ OBJC_IVAR_$_DAExtensionCoordinator._device
+ OBJC_IVAR_$_DAExtensionCoordinator._dispatchQueue
+ OBJC_IVAR_$_DAExtensionCoordinator._eventHandler
+ OBJC_IVAR_$_DAExtensionCoordinator._extensionMap
+ OBJC_IVAR_$_DAExtensionCoordinator._invalidateCalled
+ OBJC_IVAR_$_DAExtensionCoordinator._invalidateDone
+ OBJC_IVAR_$_DAExtensionCoordinator._invalidateReason
+ OBJC_IVAR_$_DAExtensionCoordinator._relaunchExtensions
+ OBJC_IVAR_$_DAExtensionCoordinator._sessionAdded
+ OBJC_IVAR_$_DAExtensionCoordinator._sessionSet
+ OBJC_IVAR_$_DAExtensionEventData._data
+ OBJC_IVAR_$_DAExtensionEventData._key
+ OBJC_IVAR_$_DAExtensionEventKeyExchange._bundleID
+ OBJC_IVAR_$_DAExtensionEventKeyExchange._context
+ OBJC_IVAR_$_DAExtensionEventKeyExchange._publicKey
+ OBJC_IVAR_$_DASession._pid
+ _CUPrintNSObjectMasked
+ _DAAccessoryTransportTypeToString
+ _DACryptoSuiteToString
+ _DAExtensionInvalidateReasonToEventType
+ _DAExtensionInvalidateReasonToString
+ _DAExtensionPointEntitlementAccessoryTransport
+ _DAExtensionPointIdentifierAccessoryTransport
+ _DAExtensionTypeToEntitlement
+ _DAExtensionTypeToPointIdentifier
+ _DAExtensionTypeToString
+ _NSAppendPrintF_safe
+ _NSDataWithHex
+ _OBJC_CLASS_$_DACrypto
+ _OBJC_CLASS_$_DACryptoInfo
+ _OBJC_CLASS_$_DACryptoPrivate
+ _OBJC_CLASS_$_DAEventExtension
+ _OBJC_CLASS_$_DAExtension
+ _OBJC_CLASS_$_DAExtensionCoordinator
+ _OBJC_CLASS_$_DAExtensionEvent
+ _OBJC_CLASS_$_DAExtensionEventData
+ _OBJC_CLASS_$_DAExtensionEventKeyExchange
+ _OBJC_CLASS_$_RBSProcessPredicate
+ _OBJC_CLASS_$_RBSTerminateContext
+ _OBJC_CLASS_$_RBSTerminateRequest
+ _OBJC_CLASS_$__EXExtensionInstanceIdentifier
+ _OBJC_CLASS_$__EXExtensionProcess
+ _OBJC_CLASS_$__EXHostConfiguration
+ _OBJC_CLASS_$__TtCs12_SwiftObject
+ _OBJC_METACLASS_$_DACrypto
+ _OBJC_METACLASS_$_DACryptoInfo
+ _OBJC_METACLASS_$_DACryptoPrivate
+ _OBJC_METACLASS_$_DAEventExtension
+ _OBJC_METACLASS_$_DAExtension
+ _OBJC_METACLASS_$_DAExtensionCoordinator
+ _OBJC_METACLASS_$_DAExtensionEvent
+ _OBJC_METACLASS_$_DAExtensionEventData
+ _OBJC_METACLASS_$_DAExtensionEventKeyExchange
+ __30-[DAExtension _activateDirect]_block_invoke.58
+ __30-[DAExtension _activateDirect]_block_invoke.81
+ __30-[DAExtension _activateDirect]_block_invoke.81.cold.1
+ __30-[DAExtension _activateDirect]_block_invoke_2.82
+ __30-[DAExtension _activateDirect]_block_invoke_2.82.cold.1
+ __30-[DAExtension _activateDirect]_block_invoke_4.cold.1
+ __33-[DADevice descriptionWithLevel:]_block_invoke.385
+ __33-[DADevice descriptionWithLevel:]_block_invoke.390
+ __35-[DASession _activateXPCCompleted:]_block_invoke.26
+ __38-[DAExtension reportEventToExtension:]_block_invoke.cold.1
+ __38-[DAExtension reportEventToExtension:]_block_invoke.cold.2
+ __38-[DAExtension reportEventToExtension:]_block_invoke_2.cold.1
+ __45-[DAExtensionCoordinator _performKeyExchange]_block_invoke.cold.1
+ __45-[DAExtensionCoordinator _performKeyExchange]_block_invoke.cold.2
+ __58-[DAExtensionCoordinator _handleEvent:type:transportType:]_block_invoke.cold.1
+ __CLASS_METHODS_DACrypto
+ __CLASS_METHODS_DACryptoPrivate
+ __DATA_DACrypto
+ __DATA_DACryptoPrivate
+ __DATA__TtC12DeviceAccess18DACryptoKitManager
+ __INSTANCE_METHODS_DACrypto
+ __INSTANCE_METHODS_DACryptoPrivate
+ __METACLASS_DATA_DACrypto
+ __METACLASS_DATA_DACryptoPrivate
+ __METACLASS_DATA__TtC12DeviceAccess18DACryptoKitManager
+ __OBJC_$_CLASS_METHODS_DACryptoInfo
+ __OBJC_$_CLASS_METHODS_DAEventExtension
+ __OBJC_$_CLASS_METHODS_DAExtensionEventData
+ __OBJC_$_CLASS_METHODS_DAExtensionEventKeyExchange
+ __OBJC_$_CLASS_PROP_LIST_DACryptoInfo
+ __OBJC_$_INSTANCE_METHODS_DACryptoInfo
+ __OBJC_$_INSTANCE_METHODS_DAEventExtension
+ __OBJC_$_INSTANCE_METHODS_DAExtension
+ __OBJC_$_INSTANCE_METHODS_DAExtensionCoordinator
+ __OBJC_$_INSTANCE_METHODS_DAExtensionEventData
+ __OBJC_$_INSTANCE_METHODS_DAExtensionEventKeyExchange
+ __OBJC_$_INSTANCE_VARIABLES_DACryptoInfo
+ __OBJC_$_INSTANCE_VARIABLES_DAEventExtension
+ __OBJC_$_INSTANCE_VARIABLES_DAExtension
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionCoordinator
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionEventData
+ __OBJC_$_INSTANCE_VARIABLES_DAExtensionEventKeyExchange
+ __OBJC_$_PROP_LIST_DACryptoInfo
+ __OBJC_$_PROP_LIST_DAEventExtension
+ __OBJC_$_PROP_LIST_DAExtension
+ __OBJC_$_PROP_LIST_DAExtensionCoordinator
+ __OBJC_$_PROP_LIST_DAExtensionEventData
+ __OBJC_$_PROP_LIST_DAExtensionEventKeyExchange
+ __OBJC_$_PROP_LIST_DAKeychainCodable
+ __OBJC_$_PROP_LIST_NSObject
+ __OBJC_$_PROTOCOL_CLASS_METHODS_DAKeychainCodable
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DAExtensionXPCProtocolExtension
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DAExtensionXPCProtocolHost
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_DAKeychainCodable
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSObject
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_OPT_NSObject
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DAExtensionXPCProtocolExtension
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DAExtensionXPCProtocolHost
+ __OBJC_$_PROTOCOL_METHOD_TYPES_DAKeychainCodable
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSObject
+ __OBJC_$_PROTOCOL_REFS_DAKeychainCodable
+ __OBJC_CLASS_PROTOCOLS_$_DACryptoInfo
+ __OBJC_CLASS_PROTOCOLS_$_DAExtension
+ __OBJC_CLASS_RO_$_DACryptoInfo
+ __OBJC_CLASS_RO_$_DAEventExtension
+ __OBJC_CLASS_RO_$_DAExtension
+ __OBJC_CLASS_RO_$_DAExtensionCoordinator
+ __OBJC_CLASS_RO_$_DAExtensionEvent
+ __OBJC_CLASS_RO_$_DAExtensionEventData
+ __OBJC_CLASS_RO_$_DAExtensionEventKeyExchange
+ __OBJC_LABEL_PROTOCOL_$_DAExtensionXPCProtocolExtension
+ __OBJC_LABEL_PROTOCOL_$_DAExtensionXPCProtocolHost
+ __OBJC_LABEL_PROTOCOL_$_DAKeychainCodable
+ __OBJC_LABEL_PROTOCOL_$_NSObject
+ __OBJC_METACLASS_RO_$_DACryptoInfo
+ __OBJC_METACLASS_RO_$_DAEventExtension
+ __OBJC_METACLASS_RO_$_DAExtension
+ __OBJC_METACLASS_RO_$_DAExtensionCoordinator
+ __OBJC_METACLASS_RO_$_DAExtensionEvent
+ __OBJC_METACLASS_RO_$_DAExtensionEventData
+ __OBJC_METACLASS_RO_$_DAExtensionEventKeyExchange
+ __OBJC_PROTOCOL_$_DAExtensionXPCProtocolExtension
+ __OBJC_PROTOCOL_$_DAExtensionXPCProtocolHost
+ __OBJC_PROTOCOL_$_DAKeychainCodable
+ __OBJC_PROTOCOL_$_NSObject
+ __OBJC_PROTOCOL_REFERENCE_$_DAExtensionXPCProtocolExtension
+ __OBJC_PROTOCOL_REFERENCE_$_DAExtensionXPCProtocolHost
+ ___23-[DAExtension activate]_block_invoke
+ ___25-[DAExtension invalidate]_block_invoke
+ ___30-[DAExtension _activateDirect]_block_invoke
+ ___30-[DAExtension _activateDirect]_block_invoke_2
+ ___30-[DAExtension _activateDirect]_block_invoke_3
+ ___30-[DAExtension _activateDirect]_block_invoke_4
+ ___32-[DAExtensionCoordinator update]_block_invoke
+ ___34-[DAExtensionCoordinator activate]_block_invoke
+ ___36-[DAExtension invalidateWithReason:]_block_invoke
+ ___36-[DAExtensionCoordinator invalidate]_block_invoke
+ ___38-[DAExtension reportEventToExtension:]_block_invoke
+ ___38-[DAExtension reportEventToExtension:]_block_invoke_2
+ ___45-[DAExtensionCoordinator _activateExtension:]_block_invoke
+ ___45-[DAExtensionCoordinator _performKeyExchange]_block_invoke
+ ___47-[DAExtensionCoordinator invalidateWithReason:]_block_invoke
+ ___49-[DAExtensionCoordinator _reportEventToSessions:]_block_invoke
+ ___58-[DAExtensionCoordinator _handleEvent:type:transportType:]_block_invoke
+ ___72-[DAExtensionCoordinator _extensionEnsureStartedWithType:transportType:]_block_invoke
+ ___72-[DASession launchInteractionWithDevice:flags:reason:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32r_e30_v16?0"_EXExtensionIdentity"8l
+ ___block_descriptor_56_e8_32s40s_e17_v16?0"DAEvent"8l
+ ___block_descriptor_64_e8_32s40s_e5_v8?0l
+ ___swift_destroy_boxed_opaque_existential_1
+ ___swift_memcpy16_8
+ ___swift_project_boxed_opaque_existential_1
+ __block_literal_global.109
+ __block_literal_global.118
+ __block_literal_global.143
+ __block_literal_global.93
+ __block_literal_global.96
+ __swift_stdlib_bridgeErrorToNSError
+ _gLogCategory_DAExtension
+ _gLogCategory_DAExtensionCoordinator
+ _memcpy
+ _objc_msgSend$_activated
+ _objc_msgSend$_extensionActivatedWithType:transportType:
+ _objc_msgSend$_extensionEnsureStartedWithType:transportType:
+ _objc_msgSend$_extensionEnsureStoppedWithType:transportType:
+ _objc_msgSend$_extensionInvalidatedWithType:transportType:
+ _objc_msgSend$_extensionShouldRunWithType:transportType:
+ _objc_msgSend$_extensionWithType:transportType:
+ _objc_msgSend$_findExtensionWithType:transportType:completion:
+ _objc_msgSend$_handleAccessoryTransportEvent:transportType:
+ _objc_msgSend$_handleAccessoryTransportInternetEvent:
+ _objc_msgSend$_handleAccessoryTransportLocalEvent:
+ _objc_msgSend$_handleEvent:type:transportType:
+ _objc_msgSend$_invalidateExtensions
+ _objc_msgSend$_performKeyExchange
+ _objc_msgSend$_reportEventToSessions:
+ _objc_msgSend$_update
+ _objc_msgSend$accessoryKey
+ _objc_msgSend$code
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$connectionStatus
+ _objc_msgSend$containsObject:
+ _objc_msgSend$cryptoInfo
+ _objc_msgSend$didReceiveEvent:
+ _objc_msgSend$dispatchQueue
+ _objc_msgSend$eventHandler
+ _objc_msgSend$execute:
+ _objc_msgSend$executeQuery:
+ _objc_msgSend$extensionProcessWithConfiguration:error:
+ _objc_msgSend$initWithCoordinator:ekExtension:type:transportType:
+ _objc_msgSend$initWithDevice:publicKey:
+ _objc_msgSend$initWithExplanation:
+ _objc_msgSend$initWithExtensionIdentity:instanceIdentifier:
+ _objc_msgSend$initWithIdentifier:
+ _objc_msgSend$initWithPredicate:context:
+ _objc_msgSend$instanceIdentifier
+ _objc_msgSend$invalidateWithReason:
+ _objc_msgSend$pid
+ _objc_msgSend$predicateMatchingIdentifier:
+ _objc_msgSend$processIdentifier
+ _objc_msgSend$publicKey
+ _objc_msgSend$reportEvent:
+ _objc_msgSend$runProximitySetupWithDiscovery:
+ _objc_msgSend$setAccessoryKey:
+ _objc_msgSend$setConnectionStatus:
+ _objc_msgSend$setContext:
+ _objc_msgSend$setData:
+ _objc_msgSend$setEventHandler:
+ _objc_msgSend$setExtensionIdentity:
+ _objc_msgSend$setKey:
+ _objc_msgSend$setPublicKey:
+ _objc_msgSend$startExtension:bundleID:
+ _objc_msgSend$transportType
+ _objc_msgSend$uniqueIdentifier
+ _objc_msgSend$update
+ _swift_allocError
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_initStructMetadataWithLayoutString
+ _swift_cvw_initWithCopy
+ _swift_cvw_initWithTake
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_deletedMethodError
+ _swift_errorRelease
+ _swift_errorRetain
+ _swift_getEnumTagSinglePayloadGeneric
+ _swift_getErrorValue
+ _swift_getForeignTypeMetadata
+ _swift_getFunctionTypeMetadata0
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getSingletonMetadata
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_release_n
+ _swift_storeEnumTagSinglePayloadGeneric
+ _swift_willThrow
+ _symbolic $s12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP
+ _symbolic 10PrivateKey_____Qz 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP
+ _symbolic 10PrivateKey______06PublicB0_____QZ 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP 9CryptoKit13KEMPrivateKeyP
+ _symbolic 9PublicKey_____Qz 12DeviceAccess23DACryptoHandlerProtocol33_5AB05284E0EF12DCB3E81D39A96118B8LLP
+ _symbolic SS
+ _symbolic SSSg
+ _symbolic _____ 12DeviceAccess13DACryptoErrorV
+ _symbolic _____ 12DeviceAccess15DACryptoHandler33_5AB05284E0EF12DCB3E81D39A96118B8LLV
+ _symbolic _____ 12DeviceAccess18DACryptoKitManagerC
+ _symbolic _____ 9CryptoKit4HPKEO11CiphersuiteV
+ _symbolic _____ So13DACryptoSuiteV
+ _symbolic _____Sg 9CryptoKit19XWingMLKEM768X25519O9PublicKeyV
+ _symbolic _____So12DACryptoInfoCKc 9CryptoKit4HPKEO6SenderV
+ _symbolic _____So12DACryptoInfoC______tKc 9CryptoKit4HPKEO9RecipientV 10Foundation4DataV
+ _symbolic ______AAtyKc 10Foundation4DataV
+ _symbolic ______p 10Foundation15ContiguousBytesP
+ _symbolic ______p s5ErrorP
+ _symbolic ______pSg 10Foundation15ContiguousBytesP
+ _type_layout_string 12DeviceAccess13DACryptoErrorV
- -[DABluetoothPairingInfo initWithBluetoothIdentifier:pairedCTKD:appConfirmsAuth:pairingRequired:]
- GCC_except_table3
- GCC_except_table84
- _OUTLINED_FUNCTION_12
- __33-[DADevice descriptionWithLevel:]_block_invoke.374
- __33-[DADevice descriptionWithLevel:]_block_invoke.379
- __35-[DASession _activateXPCCompleted:]_block_invoke.23
- __block_literal_global.102
- __block_literal_global.111
- __block_literal_global.126
- __block_literal_global.136
- __block_literal_global.82
- __block_literal_global.86

```
