## CoreBluetooth

> `/System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth`

```diff

-193.9.0.2.0
-  __TEXT.__text: 0xb8124
-  __TEXT.__auth_stubs: 0x11c0
-  __TEXT.__objc_methlist: 0x987c
-  __TEXT.__const: 0x2763
+194.26.1.0.1
+  __TEXT.__text: 0xbb9d0
+  __TEXT.__auth_stubs: 0x11f0
+  __TEXT.__objc_methlist: 0x9a5c
+  __TEXT.__const: 0x27eb
   __TEXT.__oslogstring: 0x265e
-  __TEXT.__cstring: 0x1475b
-  __TEXT.__gcc_except_tab: 0x2d3c
+  __TEXT.__cstring: 0x14ad1
+  __TEXT.__gcc_except_tab: 0x2cd8
   __TEXT.__ustring: 0x82
-  __TEXT.__unwind_info: 0x21e8
-  __TEXT.__eh_frame: 0x98
-  __TEXT.__objc_classname: 0x710
-  __TEXT.__objc_methname: 0x15799
-  __TEXT.__objc_methtype: 0x23df
-  __TEXT.__objc_stubs: 0xb140
-  __DATA_CONST.__got: 0x378
-  __DATA_CONST.__const: 0x45c0
-  __DATA_CONST.__objc_classlist: 0x1e8
+  __TEXT.__unwind_info: 0x23a8
+  __TEXT.__objc_classname: 0x73c
+  __TEXT.__objc_methname: 0x15cc7
+  __TEXT.__objc_methtype: 0x241b
+  __TEXT.__objc_stubs: 0xb4e0
+  __DATA_CONST.__got: 0x388
+  __DATA_CONST.__const: 0x43b8
+  __DATA_CONST.__objc_classlist: 0x1f8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xe8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4be8
+  __DATA_CONST.__objc_selrefs: 0x4cf0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x128
   __DATA_CONST.__objc_arraydata: 0x130
-  __AUTH_CONST.__auth_got: 0x8f0
+  __AUTH_CONST.__auth_got: 0x908
   __AUTH_CONST.__auth_ptr: 0x18
-  __AUTH_CONST.__const: 0x1340
-  __AUTH_CONST.__cfstring: 0xcae0
-  __AUTH_CONST.__objc_const: 0x10f08
-  __AUTH_CONST.__objc_intobj: 0x918
+  __AUTH_CONST.__const: 0x1380
+  __AUTH_CONST.__cfstring: 0xcca0
+  __AUTH_CONST.__objc_const: 0x111e8
+  __AUTH_CONST.__objc_intobj: 0x930
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __DATA.__objc_ivar: 0xeac
+  __AUTH.__objc_data: 0xa0
+  __DATA.__objc_ivar: 0xec8
   __DATA.__data: 0xe68
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_data: 0x1310
   __DATA_DIRTY.__data: 0x190
   __DATA_DIRTY.__common: 0x10
-  __DATA_DIRTY.__bss: 0x138
+  __DATA_DIRTY.__bss: 0x160
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit

   - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 6849218A-4E40-3AF7-A01D-69845F91410F
-  Functions: 4118
-  Symbols:   8801
+  UUID: B3EE681B-1684-3117-93EF-EE56600BA17A
+  Functions: 4225
+  Symbols:   8978
   CStrings:  0
 
Symbols:
+ +[CBConnection selfConnectedPairAndReturnError:]
+ +[CBConnection selfConnectedPairAndReturnError:].cold.1
+ +[CBController bluetoothKeyboardDeviceCount]
+ +[CBController getAllowedToPowerOffBluetoothState].cold.10
+ +[CBController getAllowedToPowerOffBluetoothState].cold.11
+ +[CBController getAllowedToPowerOffBluetoothState].cold.12
+ +[CBController getAllowedToPowerOffBluetoothState].cold.13
+ +[CBController getAllowedToPowerOffBluetoothState].cold.7
+ +[CBController getAllowedToPowerOffBluetoothState].cold.8
+ +[CBController getAllowedToPowerOffBluetoothState].cold.9
+ +[CBController nonBluetoothKeyboardDeviceCount]
+ +[CBController numberOfKeyboardDevices]
+ +[CBController systemHasOnlyBluetoothKeyboardDevices]
+ -[CBAccessorySetupMetadata .cxx_destruct]
+ -[CBAccessorySetupMetadata manufacturerID]
+ -[CBAccessorySetupMetadata modelID]
+ -[CBAccessorySetupMetadata rssiOffsetProxPairing]
+ -[CBAccessorySetupMetadata setManufacturerID:]
+ -[CBAccessorySetupMetadata setModelID:]
+ -[CBAccessorySetupMetadata setRssiOffsetProxPairing:]
+ -[CBAdvertiser heySiriDeviceGroup]
+ -[CBAdvertiser heySiriQuantizedScore]
+ -[CBAdvertiser setHeySiriDeviceGroup:]
+ -[CBAdvertiser setHeySiriQuantizedScore:]
+ -[CBConnectionPair .cxx_destruct]
+ -[CBConnectionPair clientConnection]
+ -[CBConnectionPair serverConnection]
+ -[CBConnectionPair setClientConnection:]
+ -[CBConnectionPair setServerConnection:]
+ -[CBController LPMCompletionTimeoutSeconds]
+ -[CBDevice _clearProximityServiceManufacturerID]
+ -[CBDevice _clearProximityServiceModelID]
+ -[CBDevice _parseProximityPairingAppleTVRemotePtr:end:]
+ -[CBDevice _parseProximityPairingPtr:end:badType:badLen:]
+ -[CBDevice _parseProximityServiceAccessorySetupPtr:end:]
+ -[CBDevice _parseProximityServiceData:dataChanged:]
+ -[CBDevice _parseProximityServiceSubType:src:end:dataChanged:]
+ -[CBDevice heySiriDeviceGroup]
+ -[CBDevice heySiriQuantizedScore]
+ -[CBDevice proximityPairingClassicAddress]
+ -[CBDevice proximityPairingConnectionMethod]
+ -[CBDevice proximityServiceManufacturerID]
+ -[CBDevice proximityServiceModelID]
+ -[CBDevice setHeySiriDeviceGroup:]
+ -[CBDevice setHeySiriQuantizedScore:]
+ -[CBDevice setProximityPairingClassicAddress:]
+ -[CBDevice setProximityPairingConnectionMethod:]
+ -[CBDevice setProximityServiceManufacturerID:]
+ -[CBDevice setProximityServiceModelID:]
+ -[CBL2CAPChannel setSocketFD:]
+ CBDiscoveryTypesNeedsAccessorySetupMetadata.cold.1
+ CBDiscoveryTypesProximityPairing.cold.1
+ GCC_except_table10
+ GCC_except_table112
+ GCC_except_table141
+ GCC_except_table156
+ GCC_except_table24
+ GCC_except_table407
+ GCC_except_table421
+ GCC_except_table45
+ GCC_except_table478
+ GCC_except_table71
+ GCC_except_table76
+ OBJC_IVAR_$_CBAccessorySetupMetadata._manufacturerID
+ OBJC_IVAR_$_CBAccessorySetupMetadata._modelID
+ OBJC_IVAR_$_CBAccessorySetupMetadata._rssiOffsetProxPairing
+ OBJC_IVAR_$_CBAdvertiser._heySiriDeviceGroup
+ OBJC_IVAR_$_CBAdvertiser._heySiriQuantizedScore
+ OBJC_IVAR_$_CBConnectionPair._clientConnection
+ OBJC_IVAR_$_CBConnectionPair._serverConnection
+ OBJC_IVAR_$_CBController._LPMCompletionTimeoutSeconds
+ _CBCentralManagerScanOptionHeySiriElectionEndTimeNsec
+ _CBDiscoveryTypeFromString
+ _CBDiscoveryTypesAllCases
+ _CBDiscoveryTypesNeedsAccessorySetupMetadata
+ _CBDiscoveryTypesProximityPairing
+ _CBNearbyActionFlagsToString
+ _CBNearbyActionTypeAllCases
+ _CBNearbyActionTypeFromString
+ _CBProductInfoB515D
+ _CBProximityServiceSubTypeToString
+ _CBUUIDSecureSensorIndicatorCharacteristicString
+ _CBUUIDSecureSensorInertialOdometryCharacteristicString
+ _CUPrintFlags
+ _NSPOSIXErrorDomain
+ _OBJC_CLASS_$_CBAccessorySetupMetadata
+ _OBJC_CLASS_$_CBConnectionPair
+ _OBJC_METACLASS_$_CBAccessorySetupMetadata
+ _OBJC_METACLASS_$_CBConnectionPair
+ _OUTLINED_FUNCTION_24
+ _OUTLINED_FUNCTION_25
+ _OUTLINED_FUNCTION_26
+ _OUTLINED_FUNCTION_27
+ _OUTLINED_FUNCTION_28
+ _OUTLINED_FUNCTION_29
+ __35-[CBDiscovery _activateDirectStart]_block_invoke.182
+ __35-[CBDiscovery _activateDirectStart]_block_invoke.187
+ __37-[CBDiscovery _activateXPCCompleted:]_block_invoke.206
+ __37-[CBDiscovery _activateXPCCompleted:]_block_invoke.209
+ __43-[CBDiscovery updateWithXPCSubscriberInfo:]_block_invoke.146
+ __OBJC_$_CLASS_METHODS_CBConnection
+ __OBJC_$_INSTANCE_METHODS_CBAccessorySetupMetadata
+ __OBJC_$_INSTANCE_METHODS_CBConnectionPair
+ __OBJC_$_INSTANCE_VARIABLES_CBAccessorySetupMetadata
+ __OBJC_$_INSTANCE_VARIABLES_CBConnectionPair
+ __OBJC_$_PROP_LIST_CBAccessorySetupMetadata
+ __OBJC_$_PROP_LIST_CBConnectionPair
+ __OBJC_CLASS_RO_$_CBAccessorySetupMetadata
+ __OBJC_CLASS_RO_$_CBConnectionPair
+ __OBJC_METACLASS_RO_$_CBAccessorySetupMetadata
+ __OBJC_METACLASS_RO_$_CBConnectionPair
+ ___38-[CBAdvertiser setHeySiriDeviceGroup:]_block_invoke
+ ___41-[CBAdvertiser setHeySiriQuantizedScore:]_block_invoke
+ ___47+[CBController nonBluetoothKeyboardDeviceCount]_block_invoke
+ ___CBDiscoveryTypesNeedsAccessorySetupMetadata_block_invoke
+ ___CBDiscoveryTypesProximityPairing_block_invoke
+ __block_literal_global.166
+ __block_literal_global.187
+ __block_literal_global.229
+ __block_literal_global.239
+ __block_literal_global.273
+ __block_literal_global.275
+ __block_literal_global.277
+ __block_literal_global.279
+ __block_literal_global.281
+ __block_literal_global.283
+ __block_literal_global.285
+ __block_literal_global.287
+ __block_literal_global.289
+ __block_literal_global.291
+ __block_literal_global.293
+ __block_literal_global.295
+ __block_literal_global.480
+ __block_literal_global.520
+ __block_literal_global.807
+ __block_literal_global.853
+ _free
+ _objc_msgSend$_clearProximityServiceManufacturerID
+ _objc_msgSend$_clearProximityServiceModelID
+ _objc_msgSend$_parseProximityPairingAppleTVRemotePtr:end:
+ _objc_msgSend$_parseProximityPairingPtr:end:badType:badLen:
+ _objc_msgSend$_parseProximityServiceAccessorySetupPtr:end:
+ _objc_msgSend$_parseProximityServiceData:dataChanged:
+ _objc_msgSend$_parseProximityServiceSubType:src:end:dataChanged:
+ _objc_msgSend$bluetoothKeyboardDeviceCount
+ _objc_msgSend$heySiriDeviceGroup
+ _objc_msgSend$heySiriQuantizedScore
+ _objc_msgSend$nonBluetoothKeyboardDeviceCount
+ _objc_msgSend$numberOfKeyboardDevices
+ _objc_msgSend$proximityPairingClassicAddress
+ _objc_msgSend$proximityPairingConnectionMethod
+ _objc_msgSend$proximityServiceManufacturerID
+ _objc_msgSend$proximityServiceModelID
+ _objc_msgSend$setClientConnection:
+ _objc_msgSend$setHeySiriDeviceGroup:
+ _objc_msgSend$setHeySiriQuantizedScore:
+ _objc_msgSend$setProximityPairingClassicAddress:
+ _objc_msgSend$setProximityPairingConnectionMethod:
+ _objc_msgSend$setProximityServiceManufacturerID:
+ _objc_msgSend$setProximityServiceModelID:
+ _objc_msgSend$setServerConnection:
+ _objc_msgSend$setSocketFD:
+ _objc_msgSend$setTransmitPowerOne:
+ _objc_msgSend$setTransmitPowerThree:
+ _objc_msgSend$setTransmitPowerTwo:
+ _objc_msgSend$systemHasOnlyBluetoothKeyboardDevices
+ _objc_msgSend$transmitPowerOne
+ _objc_msgSend$transmitPowerThree
+ _objc_msgSend$transmitPowerTwo
+ _socketpair
+ _vproc_swap_string
- -[CBAdvertiser heySiriProductType]
- -[CBAdvertiser setHeySiriProductType:]
- -[CBDevice _parseProximityServiceData:]
- -[CBDevice heySiriProductType]
- -[CBDevice isEqualToDevice:exactMatch:].cold.105
- -[CBDevice isEqualToDevice:exactMatch:].cold.106
- -[CBDevice isEqualToDevice:exactMatch:].cold.107
- -[CBDevice setHeySiriProductType:]
- GCC_except_table106
- GCC_except_table139
- GCC_except_table154
- GCC_except_table33
- GCC_except_table395
- GCC_except_table409
- GCC_except_table462
- GCC_except_table50
- GCC_except_table56
- GCC_except_table70
- GCC_except_table78
- OBJC_IVAR_$_CBAdvertiser._heySiriProductType
- _CBProximityPairingSubTypeToString
- __35-[CBDiscovery _activateDirectStart]_block_invoke.181
- __35-[CBDiscovery _activateDirectStart]_block_invoke.186
- __37-[CBDiscovery _activateXPCCompleted:]_block_invoke.205
- __37-[CBDiscovery _activateXPCCompleted:]_block_invoke.208
- __43-[CBDiscovery updateWithXPCSubscriberInfo:]_block_invoke.145
- ___38-[CBAdvertiser setHeySiriProductType:]_block_invoke
- __block_literal_global.160
- __block_literal_global.181
- __block_literal_global.223
- __block_literal_global.233
- __block_literal_global.266
- __block_literal_global.268
- __block_literal_global.270
- __block_literal_global.272
- __block_literal_global.274
- __block_literal_global.276
- __block_literal_global.278
- __block_literal_global.280
- __block_literal_global.282
- __block_literal_global.284
- __block_literal_global.439
- __block_literal_global.457
- __block_literal_global.786
- __block_literal_global.792
- _objc_msgSend$_parseProximityServiceData:
- _objc_msgSend$heySiriProductType
- _objc_msgSend$setHeySiriProductType:
- _objc_retainAutoreleaseReturnValue

```
