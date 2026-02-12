## DeviceAccess

> `/System/Library/PrivateFrameworks/DeviceAccess.framework/Versions/A/DeviceAccess`

```diff

-320.40.0.0.0
-  __TEXT.__text: 0x2a4e4
+321.9.0.0.0
+  __TEXT.__text: 0x2d2a0
   __TEXT.__auth_stubs: 0xc20
-  __TEXT.__objc_methlist: 0x24a4
-  __TEXT.__cstring: 0x51f7
+  __TEXT.__objc_methlist: 0x26ac
+  __TEXT.__cstring: 0x54c7
   __TEXT.__gcc_except_tab: 0x758
-  __TEXT.__const: 0x24a
+  __TEXT.__const: 0x268
   __TEXT.__swift5_typeref: 0x119
   __TEXT.__oslogstring: 0x17d
   __TEXT.__swift5_capture: 0x1c

   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_proto: 0x8
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x980
-  __TEXT.__objc_classname: 0x362
-  __TEXT.__objc_methname: 0x5156
-  __TEXT.__objc_methtype: 0x790
-  __TEXT.__objc_stubs: 0x2a20
-  __DATA_CONST.__got: 0x288
-  __DATA_CONST.__const: 0x1b8
-  __DATA_CONST.__objc_classlist: 0x108
+  __TEXT.__unwind_info: 0x9f8
+  __TEXT.__objc_classname: 0x382
+  __TEXT.__objc_methname: 0x565d
+  __TEXT.__objc_methtype: 0x7b9
+  __TEXT.__objc_stubs: 0x2ba0
+  __DATA_CONST.__got: 0x2d0
+  __DATA_CONST.__const: 0x1b0
+  __DATA_CONST.__objc_classlist: 0x110
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1298
+  __DATA_CONST.__objc_selrefs: 0x1378
   __DATA_CONST.__objc_protorefs: 0x28
-  __DATA_CONST.__objc_superrefs: 0xd0
+  __DATA_CONST.__objc_superrefs: 0xd8
   __AUTH_CONST.__auth_got: 0x620
   __AUTH_CONST.__auth_ptr: 0x30
-  __AUTH_CONST.__const: 0xc18
-  __AUTH_CONST.__cfstring: 0x2100
-  __AUTH_CONST.__objc_const: 0x4340
+  __AUTH_CONST.__const: 0xcf8
+  __AUTH_CONST.__cfstring: 0x21c0
+  __AUTH_CONST.__objc_const: 0x45e0
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0x3c0
-  __DATA.__data: 0x738
+  __AUTH.__objc_data: 0x320
+  __DATA.__objc_ivar: 0x3e4
+  __DATA.__data: 0x7a8
   __DATA.__bss: 0x140
   __DATA_DIRTY.__objc_data: 0x780
   __DATA_DIRTY.__data: 0x78

   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib
-  - /usr/lib/swift/libswiftCoreImage.dylib
   - /usr/lib/swift/libswiftDispatch.dylib
   - /usr/lib/swift/libswiftIOKit.dylib
   - /usr/lib/swift/libswiftMetal.dylib

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: C41527ED-8D45-3D01-9F20-96BE5403F0B5
-  Functions: 1165
-  Symbols:   2394
+  UUID: A4D00B68-F142-3B05-9210-C898FE53E5BA
+  Functions: 1218
+  Symbols:   2496
   CStrings:  0
 
Symbols:
+ +[DADeviceAccessoryServiceInfo supportsSecureCoding]
+ +[DASession setDeviceAccessoryServiceInfo:device:session:error:]
+ -[DADevice accessoryServicesInternalMap]
+ -[DADevice accessoryServicesMap]
+ -[DADevice bluetoothAdvertisementData]
+ -[DADevice bluetoothRSSI]
+ -[DADevice connectionStatus]
+ -[DADevice decodeAdvDataWithCoder:]
+ -[DADevice decodeAdvDataWithCoder:xpcObject:]
+ -[DADevice decodeAdvDataWithXPC:]
+ -[DADevice encodeAdvDataWithCoder:]
+ -[DADevice encodeAdvDataWithCoder:xpcObject:]
+ -[DADevice encodeAdvDataWithXPC:]
+ -[DADevice setAccessoryServicesInternalMap:]
+ -[DADevice setBluetoothAdvertisementData:]
+ -[DADevice setBluetoothRSSI:]
+ -[DADevice setConnectionStatus:]
+ -[DADeviceAccessoryServiceInfo .cxx_destruct]
+ -[DADeviceAccessoryServiceInfo associatedBundleID]
+ -[DADeviceAccessoryServiceInfo associatedDeviceID]
+ -[DADeviceAccessoryServiceInfo authorizationLevel]
+ -[DADeviceAccessoryServiceInfo copyWithZone:]
+ -[DADeviceAccessoryServiceInfo descriptionWithLevel:]
+ -[DADeviceAccessoryServiceInfo description]
+ -[DADeviceAccessoryServiceInfo encodeWithCoder:]
+ -[DADeviceAccessoryServiceInfo encodeWithXPCObject:]
+ -[DADeviceAccessoryServiceInfo hash]
+ -[DADeviceAccessoryServiceInfo initWithCoder:]
+ -[DADeviceAccessoryServiceInfo initWithCoder:].cold.1
+ -[DADeviceAccessoryServiceInfo initWithName:authorizationLevel:bundleID:deviceID:]
+ -[DADeviceAccessoryServiceInfo initWithPersistentDictionaryRepresentation:deviceID:error:]
+ -[DADeviceAccessoryServiceInfo initWithPersistentDictionaryRepresentation:deviceID:error:].cold.1
+ -[DADeviceAccessoryServiceInfo initWithXPCObject:error:]
+ -[DADeviceAccessoryServiceInfo isEqual:]
+ -[DADeviceAccessoryServiceInfo name]
+ -[DADeviceAccessoryServiceInfo persistentDictionaryRepresentation]
+ -[DADeviceAccessoryServiceInfo setAuthorizationLevel:]
+ -[DASession _activateDirect]
+ -[DASession _activateDirect].cold.1
+ -[DASession _activateXPCStart:]
+ -[DASession _activateXPCStart:].cold.1
+ -[DASession direct]
+ -[DASession launchInteractionWithDevice:flags:reason:completionHandler:]
+ -[DASession requestPermissionForDevice:services:completionHandler:]
+ -[DASession setDeviceAccessoryServiceInfo:device:completionHandler:]
+ -[DASession setDirect:]
+ GCC_except_table17
+ GCC_except_table29
+ GCC_except_table3
+ GCC_except_table60
+ GCC_except_table64
+ GCC_except_table84
+ OBJC_IVAR_$_DADevice._accessoryServicesInternalMap
+ OBJC_IVAR_$_DADevice._bluetoothAdvertisementData
+ OBJC_IVAR_$_DADevice._bluetoothRSSI
+ OBJC_IVAR_$_DADevice._connectionStatus
+ OBJC_IVAR_$_DADeviceAccessoryServiceInfo._associatedBundleID
+ OBJC_IVAR_$_DADeviceAccessoryServiceInfo._associatedDeviceID
+ OBJC_IVAR_$_DADeviceAccessoryServiceInfo._authorizationLevel
+ OBJC_IVAR_$_DADeviceAccessoryServiceInfo._name
+ OBJC_IVAR_$_DASession._direct
+ _CBAdvertisementDataIsConnectable
+ _CBAdvertisementDataLocalNameKey
+ _CBAdvertisementDataManufacturerDataKey
+ _CBAdvertisementDataOverflowServiceUUIDsKey
+ _CBAdvertisementDataServiceDataKey
+ _CBAdvertisementDataServiceUUIDsKey
+ _CBAdvertisementDataSolicitedServiceUUIDsKey
+ _CBAdvertisementDataTxPowerLevelKey
+ _DADeviceConnectedStatusToString
+ _DADeviceInteractionTypeToString
+ _OBJC_CLASS_$_DADeviceAccessoryServiceInfo
+ _OBJC_METACLASS_$_DADeviceAccessoryServiceInfo
+ __21-[DASession activate]_block_invoke.cold.1
+ __33-[DADevice descriptionWithLevel:]_block_invoke.374
+ __33-[DADevice descriptionWithLevel:]_block_invoke.379
+ __35-[DASession _activateXPCCompleted:]_block_invoke.23
+ __68-[DASession setDeviceAccessoryServiceInfo:device:completionHandler:]_block_invoke.cold.1
+ __68-[DASession setDeviceAccessoryServiceInfo:device:completionHandler:]_block_invoke_2.cold.1
+ __OBJC_$_CLASS_METHODS_DADeviceAccessoryServiceInfo
+ __OBJC_$_CLASS_PROP_LIST_DADeviceAccessoryServiceInfo
+ __OBJC_$_INSTANCE_METHODS_DADeviceAccessoryServiceInfo
+ __OBJC_$_INSTANCE_VARIABLES_DADeviceAccessoryServiceInfo
+ __OBJC_$_PROP_LIST_DADeviceAccessoryServiceInfo
+ __OBJC_CLASS_PROTOCOLS_$_DADeviceAccessoryServiceInfo
+ __OBJC_CLASS_RO_$_DADeviceAccessoryServiceInfo
+ __OBJC_METACLASS_RO_$_DADeviceAccessoryServiceInfo
+ ___31-[DASession _activateXPCStart:]_block_invoke
+ ___45-[DADevice decodeAdvDataWithCoder:xpcObject:]_block_invoke
+ ___45-[DADevice encodeAdvDataWithCoder:xpcObject:]_block_invoke
+ ___64+[DASession setDeviceAccessoryServiceInfo:device:session:error:]_block_invoke
+ ___67-[DASession requestPermissionForDevice:services:completionHandler:]_block_invoke
+ ___68-[DASession setDeviceAccessoryServiceInfo:device:completionHandler:]_block_invoke
+ ___68-[DASession setDeviceAccessoryServiceInfo:device:completionHandler:]_block_invoke_2
+ ___block_descriptor_40_e8_32bs_e5_v8?0l
+ ___block_descriptor_40_e8_32s_e31_v32?0"CBUUID"8"NSData"16^B24l
+ ___block_descriptor_40_e8_32s_e33_v32?0"NSString"8"NSData"16^B24l
+ ___block_descriptor_52_e8_32r40r_e55_v32?0"NSString"8"DADeviceAccessoryServiceInfo"16^B24l
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.102
+ __block_literal_global.111
+ __block_literal_global.126
+ __block_literal_global.136
+ __block_literal_global.82
+ __block_literal_global.86
+ __block_literal_global.89
+ _approvedCoreBluetoothADVKeysNested
+ _gLogCategory_DADevice
+ _objc_msgSend$UUIDWithString:
+ _objc_msgSend$allKeys
+ _objc_msgSend$associatedBundleID
+ _objc_msgSend$associatedDeviceID
+ _objc_msgSend$authorizationLevel
+ _objc_msgSend$cStringUsingEncoding:
+ _objc_msgSend$decodeAdvDataWithCoder:
+ _objc_msgSend$decodeAdvDataWithCoder:xpcObject:
+ _objc_msgSend$decodeAdvDataWithXPC:
+ _objc_msgSend$dictionaryWithDictionary:
+ _objc_msgSend$encodeAdvDataWithCoder:
+ _objc_msgSend$encodeAdvDataWithCoder:xpcObject:
+ _objc_msgSend$encodeAdvDataWithXPC:
+ _objc_msgSend$runMigrationWithDiscovery:fromPostOnboarding:
- +[DASession getDevicesWithFlags:session:error:].cold.1
- -[DADevice initWithXPCObject:error:].cold.2
- -[DASession _activateStart:]
- -[DASession _activateStart:].cold.1
- GCC_except_table11
- GCC_except_table16
- GCC_except_table48
- GCC_except_table58
- GCC_except_table75
- __33-[DADevice descriptionWithLevel:]_block_invoke.364
- __35-[DASession _activateXPCCompleted:]_block_invoke.21
- ___28-[DASession _activateStart:]_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- __block_literal_global.100
- __block_literal_global.115
- __block_literal_global.125
- __block_literal_global.75
- __block_literal_global.78
- __block_literal_global.91
- __swift_FORCE_LOAD_$_swiftCoreImage
- __swift_FORCE_LOAD_$_swiftCoreImage_$_DeviceAccess
- _objc_msgSend$_activateStart:
- _objc_msgSend$runMigrationWithDiscovery:

```
