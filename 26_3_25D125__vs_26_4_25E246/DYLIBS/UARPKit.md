## UARPKit

> `/System/Library/PrivateFrameworks/UARPKit.framework/Versions/A/UARPKit`

```diff

-1338.80.37.0.0
-  __TEXT.__text: 0x1cd54
-  __TEXT.__auth_stubs: 0x240
-  __TEXT.__objc_methlist: 0x10d0
+1345.101.1.0.0
+  __TEXT.__text: 0x204a8
+  __TEXT.__auth_stubs: 0x260
+  __TEXT.__objc_methlist: 0x1210
   __TEXT.__const: 0x90
-  __TEXT.__cstring: 0x1b34
-  __TEXT.__gcc_except_tab: 0x12a8
-  __TEXT.__oslogstring: 0x586
-  __TEXT.__unwind_info: 0x618
-  __TEXT.__objc_classname: 0x19b
-  __TEXT.__objc_methname: 0x3c22
-  __TEXT.__objc_methtype: 0x8fd
-  __TEXT.__objc_stubs: 0x1b40
-  __DATA_CONST.__got: 0xc0
+  __TEXT.__cstring: 0x2106
+  __TEXT.__gcc_except_tab: 0x132c
+  __TEXT.__oslogstring: 0x88e
+  __TEXT.__unwind_info: 0x628
+  __TEXT.__objc_classname: 0x1a8
+  __TEXT.__objc_methname: 0x42d0
+  __TEXT.__objc_methtype: 0x9b2
+  __TEXT.__objc_stubs: 0x1e40
+  __DATA_CONST.__got: 0xc8
   __DATA_CONST.__const: 0x70
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbc0
+  __DATA_CONST.__objc_selrefs: 0xcd8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x40
-  __AUTH_CONST.__auth_got: 0x130
-  __AUTH_CONST.__const: 0x330
+  __AUTH_CONST.__auth_got: 0x140
+  __AUTH_CONST.__const: 0x390
   __AUTH_CONST.__cfstring: 0x320
-  __AUTH_CONST.__objc_const: 0x1430
+  __AUTH_CONST.__objc_const: 0x14e8
   __AUTH.__objc_data: 0x2d0
-  __DATA.__objc_ivar: 0x114
+  __DATA.__objc_ivar: 0x120
   __DATA.__data: 0x2a0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F70E856C-F464-3A4F-A48B-FFDBFCA13102
-  Functions: 472
-  Symbols:   987
+  UUID: C8D77501-830A-32B5-B7B0-A978CA6A8E22
+  Functions: 528
+  Symbols:   1081
   CStrings:  0
 
Symbols:
+ -[UARPDevice hostEndpointCopySourceURL:destinationURL:]
+ -[UARPDevice hostEndpointCopySourceURL:destinationURL:].cold.1
+ -[UARPDevice hostEndpointCopySourceURL:destinationURL:].cold.2
+ -[UARPDevice hostEndpointDelegateProvideSandBoxExtension:token:assetURL:appleModelNumber:serialNumber:]
+ -[UARPDevice hostEndpointDelegateProvideSandBoxExtension:token:assetURL:appleModelNumber:serialNumber:].cold.1
+ -[UARPDevice hostEndpointDelegateProvideSandBoxExtension:token:assetURL:appleModelNumber:serialNumber:].cold.2
+ -[UARPDevice hostEndpointDelegateProvideSandBoxExtension:token:assetURL:appleModelNumber:serialNumber:].cold.3
+ -[UARPDevice hostEndpointDelegateProvideSandBoxExtension:token:assetURL:appleModelNumber:serialNumber:].cold.4
+ -[UARPDevice(TapToRadar) tapToRadarAssetsURL]
+ -[UARPDevice(TapToRadar) tapToRadarClearBaseURL:]
+ -[UARPDevice(TapToRadar) tapToRadarClearBaseURL:].cold.1
+ -[UARPDevice(TapToRadar) tapToRadarStart:]
+ -[UARPDevice(TapToRadar) tapToRadarStart:error:]
+ -[UARPDevice(TapToRadar) tapToRadarStart:error:].cold.1
+ -[UARPDevice(TapToRadar) tapToRadarStart:error:].cold.2
+ -[UARPDevice(TapToRadar) tapToRadarStop:]
+ -[UARPDeviceAsset getIsObservedOnly]
+ -[UARPDeviceAsset initWithUUID:]
+ -[UARPDeviceAsset isObservedOnly]
+ -[UARPDeviceManager endpointControllerDelegateRxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:]
+ -[UARPDeviceManager endpointControllerDelegateRxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:].cold.1
+ -[UARPDeviceManager endpointControllerDelegateRxDynamicAssetTransferStatus:assetUUID:assetTag:transferStatus:]
+ -[UARPDeviceManager endpointControllerDelegateTxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:]
+ -[UARPDeviceManager endpointControllerDelegateTxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:].cold.1
+ -[UARPDeviceManager endpointControllerDelegateTxDynamicAssetTransferStatus:assetUUID:assetTag:transferStatus:]
+ -[UARPDeviceManager stageFirmwareAsset:deviceEndpoint:tssServerURL:]
+ -[UARPDeviceManager tapToRadarStart:reply:]
+ -[UARPDeviceManager tapToRadarStart:reply:].cold.1
+ -[UARPDeviceManager tapToRadarStop:]
+ GCC_except_table160
+ GCC_except_table165
+ GCC_except_table168
+ GCC_except_table171
+ GCC_except_table174
+ GCC_except_table177
+ GCC_except_table183
+ GCC_except_table186
+ GCC_except_table189
+ GCC_except_table192
+ GCC_except_table199
+ GCC_except_table201
+ GCC_except_table204
+ GCC_except_table31
+ GCC_except_table58
+ OBJC_IVAR_$_UARPDevice._assetsCollectionURL
+ OBJC_IVAR_$_UARPDevice._debugTransport
+ OBJC_IVAR_$_UARPDeviceAsset._isObservedOnly
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_9
+ __106-[UARPDeviceManager endpointControllerDelegateAssetPayloadDataComplete:assetUUID:payloadTag:payloadIndex:]_block_invoke.cold.1
+ __110-[UARPDeviceManager endpointControllerDelegateAssetPayloadMetaDataComplete:assetUUID:payloadTag:payloadIndex:]_block_invoke.cold.1
+ __123-[UARPDeviceManager endpointControllerDelegateAssetPayloadData:assetUUID:payloadTag:payloadIndex:payloadOffset:dataLength:]_block_invoke.cold.1
+ __39-[UARPDeviceManager numberOfEndpoints:]_block_invoke.132
+ __40-[UARPDevice queryActiveFirmwareVersion]_block_invoke.56
+ __40-[UARPDevice queryStagedFirmwareVersion]_block_invoke.58
+ __48-[UARPDevice(TapToRadar) tapToRadarStart:error:]_block_invoke.145
+ __48-[UARPDevice(TapToRadar) tapToRadarStart:error:]_block_invoke.cold.1
+ __79-[UARPDeviceManager endpointControllerDelegateAssetOffered:assetUUID:assetTag:]_block_invoke.cold.1
+ __86-[UARPDeviceManager endpointControllerDelegatePersonalizationStatus:assetUUID:status:]_block_invoke.cold.1
+ __88-[UARPDeviceManager endpointControllerDelegateAssetMetaDataComplete:assetUUID:assetTag:]_block_invoke.cold.1
+ __99-[UARPDeviceManager endpointControllerDelegateAssetPayloadReady:assetUUID:payloadTag:payloadIndex:]_block_invoke.cold.1
+ __OBJC_$_INSTANCE_METHODS_UARPDevice(Private|FeatureSupport|TapToRadar)
+ ___110-[UARPDeviceManager endpointControllerDelegateRxDynamicAssetTransferStatus:assetUUID:assetTag:transferStatus:]_block_invoke
+ ___110-[UARPDeviceManager endpointControllerDelegateTxDynamicAssetTransferStatus:assetUUID:assetTag:transferStatus:]_block_invoke
+ ___125-[UARPDeviceManager endpointControllerDelegateRxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:]_block_invoke
+ ___125-[UARPDeviceManager endpointControllerDelegateTxDynamicAssetTransferProgress:assetUUID:assetTag:bytesTransferred:totalBytes:]_block_invoke
+ ___36-[UARPDeviceManager tapToRadarStop:]_block_invoke
+ ___43-[UARPDeviceManager tapToRadarStart:reply:]_block_invoke
+ ___43-[UARPDeviceManager tapToRadarStart:reply:]_block_invoke_2
+ ___48-[UARPDevice(TapToRadar) tapToRadarStart:error:]_block_invoke
+ ___68-[UARPDeviceManager stageFirmwareAsset:deviceEndpoint:tssServerURL:]_block_invoke
+ ___block_descriptor_48_e8_32s40s_e18_v16?0"NSString"8l
+ ___block_descriptor_80_e8_32s40s48s56s64s72s_e5_v8?0l
+ ___copy_helper_block_e8_32s40s48s56s64s72s
+ ___destroy_helper_block_e8_32s40s48s56s64s72s
+ _objc_msgSend$URLByAppendingPathComponent:isDirectory:
+ _objc_msgSend$UTF8String
+ _objc_msgSend$copyItemAtURL:toURL:error:
+ _objc_msgSend$createDirectoryAtPath:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$endpointControllerTapToRadarStart:reply:
+ _objc_msgSend$endpointControllerTapToRadarStop:
+ _objc_msgSend$enumeratorAtPath:
+ _objc_msgSend$fileURLWithPathComponents:
+ _objc_msgSend$hostEndpointCopySourceURL:destinationURL:
+ _objc_msgSend$hostEndpointTapToRadarStart:reply:
+ _objc_msgSend$hostEndpointTapToRadarStop:
+ _objc_msgSend$initWithUUID:
+ _objc_msgSend$isObservedOnly
+ _objc_msgSend$lastPathComponent
+ _objc_msgSend$nextObject
+ _objc_msgSend$removeItemAtPath:error:
+ _objc_msgSend$stageFirmwareAsset:deviceEndpoint:tssServerURL:
+ _objc_msgSend$stringByAppendingPathComponent:
+ _objc_msgSend$stringByDeletingLastPathComponent
+ _objc_msgSend$tapToRadarClearBaseURL:
+ _objc_msgSend$uarpDeviceManagerRxDynamicAssetTransferProgress:deviceEndpoint:deviceAsset:deviceAssetTag:bytesTransferred:totalBytes:
+ _objc_msgSend$uarpDeviceManagerRxDynamicAssetTransferStatus:deviceEndpoint:deviceAsset:deviceAssetTag:transferStatus:
+ _objc_msgSend$uarpDeviceManagerTxDynamicAssetTransferProgress:deviceEndpoint:deviceAsset:deviceAssetTag:bytesTransferred:totalBytes:
+ _objc_msgSend$uarpDeviceManagerTxDynamicAssetTransferStatus:deviceEndpoint:deviceAsset:deviceAssetTag:transferStatus:
+ _sandbox_extension_consume
+ _sandbox_extension_release
- -[UARPDeviceManager endpointControllerDelegateAssetTransferProgress:assetUUID:bytesTransferred:totalBytes:].cold.1
- GCC_except_table161
- GCC_except_table164
- GCC_except_table167
- GCC_except_table170
- GCC_except_table173
- GCC_except_table179
- GCC_except_table182
- GCC_except_table185
- GCC_except_table188
- GCC_except_table191
- GCC_except_table193
- GCC_except_table200
- GCC_except_table29
- GCC_except_table38
- __39-[UARPDeviceManager numberOfEndpoints:]_block_invoke.124
- __40-[UARPDevice queryActiveFirmwareVersion]_block_invoke.48
- __40-[UARPDevice queryStagedFirmwareVersion]_block_invoke.50
- __OBJC_$_INSTANCE_METHODS_UARPDevice(Private|FeatureSupport)
- ___55-[UARPDeviceManager stageFirmwareAsset:deviceEndpoint:]_block_invoke

```
