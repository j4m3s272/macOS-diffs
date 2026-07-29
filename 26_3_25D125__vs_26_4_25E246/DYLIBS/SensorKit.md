## SensorKit

> `/System/Library/Frameworks/SensorKit.framework/Versions/A/SensorKit`

```diff

-958.0.13.0.0
-  __TEXT.__text: 0x31d68
-  __TEXT.__auth_stubs: 0x690
-  __TEXT.__objc_methlist: 0x4ab4
+972.0.21.0.0
+  __TEXT.__text: 0x32e84
+  __TEXT.__auth_stubs: 0x680
+  __TEXT.__objc_methlist: 0x4bdc
   __TEXT.__const: 0x168
   __TEXT.__constg_swiftt: 0x68
   __TEXT.__swift5_typeref: 0x91
   __TEXT.__swift5_reflstr: 0x46
   __TEXT.__swift5_fieldmd: 0x40
   __TEXT.__swift5_types: 0x4
-  __TEXT.__oslogstring: 0x3d9b
-  __TEXT.__cstring: 0x532b
-  __TEXT.__gcc_except_tab: 0x8c0
-  __TEXT.__unwind_info: 0xfc0
-  __TEXT.__objc_classname: 0xb01
-  __TEXT.__objc_methname: 0x9246
-  __TEXT.__objc_methtype: 0x15d4
-  __TEXT.__objc_stubs: 0x6180
-  __DATA_CONST.__got: 0x390
-  __DATA_CONST.__const: 0x9e0
-  __DATA_CONST.__objc_classlist: 0x268
+  __TEXT.__oslogstring: 0x3f88
+  __TEXT.__cstring: 0x543e
+  __TEXT.__gcc_except_tab: 0x8fc
+  __TEXT.__unwind_info: 0x1038
+  __TEXT.__objc_classname: 0xb10
+  __TEXT.__objc_methname: 0x9575
+  __TEXT.__objc_methtype: 0x1601
+  __TEXT.__objc_stubs: 0x6360
+  __DATA_CONST.__got: 0x3a0
+  __DATA_CONST.__const: 0x9f8
+  __DATA_CONST.__objc_classlist: 0x270
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1e60
+  __DATA_CONST.__objc_selrefs: 0x1ef0
   __DATA_CONST.__objc_protorefs: 0xa8
-  __DATA_CONST.__objc_superrefs: 0x200
+  __DATA_CONST.__objc_superrefs: 0x208
   __DATA_CONST.__objc_arraydata: 0x10
-  __AUTH_CONST.__auth_got: 0x358
+  __AUTH_CONST.__auth_got: 0x350
   __AUTH_CONST.__auth_ptr: 0x10
   __AUTH_CONST.__const: 0xab8
-  __AUTH_CONST.__cfstring: 0x5420
-  __AUTH_CONST.__objc_const: 0x8f38
+  __AUTH_CONST.__cfstring: 0x5580
+  __AUTH_CONST.__objc_const: 0x9170
   __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH.__objc_data: 0x14a0
-  __DATA.__objc_ivar: 0x5a8
+  __AUTH.__objc_data: 0x14f0
+  __DATA.__objc_ivar: 0x5c8
   __DATA.__data: 0xec0
-  __DATA.__bss: 0x140
+  __DATA.__bss: 0x148
   __DATA.__common: 0x8
   __DATA_DIRTY.__objc_ivar: 0xc
   __DATA_DIRTY.__objc_data: 0x370

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: DE6AC77E-7BC0-30A2-BF88-E2754D3DF52A
-  Functions: 1572
-  Symbols:   4214
+  UUID: F41E69E4-C7B3-38BD-BB20-3B7D200CE5E2
+  Functions: 1601
+  Symbols:   4282
   CStrings:  0
 
Symbols:
+ +[SRSourceDevice initialize]
+ +[SRSourceDevice supportsSecureCoding]
+ -[SRAuthorizationClient initialAuthorizationNeededForBundleId:]
+ -[SRAuthorizationClient resetInitialAuthorizationCompleted]
+ -[SRAuthorizationClient setInitialAuthorizationCompleteForBundleId:]
+ -[SRAuthorizationClient updateInitialAuthorizationStateIfNeededForBundleId:]
+ -[SRAuthorizationClient updatePrerequisites]
+ -[SRFetchResult sourceDevice]
+ -[SRSensorWriter setSourceDevice:error:]
+ -[SRSourceDevice copyWithZone:]
+ -[SRSourceDevice dealloc]
+ -[SRSourceDevice description]
+ -[SRSourceDevice dictionaryRepresentation]
+ -[SRSourceDevice encodeWithCoder:]
+ -[SRSourceDevice encryptedIdentifier]
+ -[SRSourceDevice ephemeralIdentifier]
+ -[SRSourceDevice firmwareVersion]
+ -[SRSourceDevice hardwareVersion]
+ -[SRSourceDevice hash]
+ -[SRSourceDevice initWithCoder:]
+ -[SRSourceDevice initWithEncryptedIdentifier:ephemeralIdentifier:manufacturer:model:hardwareVersion:firmwareVersion:]
+ -[SRSourceDevice initWithIdentifier:manufacturer:model:hardwareVersion:firmwareVersion:]
+ -[SRSourceDevice initWithSourceDeviceFromDictionary:]
+ -[SRSourceDevice isEqual:]
+ -[SRSourceDevice localIdentifier]
+ -[SRSourceDevice manufacturer]
+ -[SRSourceDevice model]
+ -[SRSourceDevice secureWithKey:error:]
+ -[SRSourceDevice setEncryptedIdentifier:]
+ -[SRSourceDevice setEphemeralIdentifier:]
+ -[SRSourceDevice sr_dictionaryRepresentation]
+ -[SRWritingStats setSegmentCreationTime:]
+ GCC_except_table10
+ GCC_except_table16
+ GCC_except_table18
+ GCC_except_table28
+ GCC_except_table36
+ GCC_except_table40
+ GCC_except_table49
+ GCC_except_table60
+ GCC_except_table67
+ GCC_except_table70
+ GCC_except_table79
+ OBJC_IVAR_$_SRAuthorizationClient._initialAuthCompleteByBundleId
+ OBJC_IVAR_$_SRAuthorizationClient._initialAuthLock
+ OBJC_IVAR_$_SRDefaults._sourceHMACKey
+ OBJC_IVAR_$_SRSourceDevice._encryptedIdentifier
+ OBJC_IVAR_$_SRSourceDevice._ephemeralIdentifier
+ OBJC_IVAR_$_SRSourceDevice._firmwareVersion
+ OBJC_IVAR_$_SRSourceDevice._hardwareVersion
+ OBJC_IVAR_$_SRSourceDevice._manufacturer
+ OBJC_IVAR_$_SRSourceDevice._model
+ _CCHmac
+ _OBJC_CLASS_$_NSMutableData
+ _OBJC_CLASS_$_SRSourceDevice
+ _OBJC_METACLASS_$_SRSourceDevice
+ _SRLogSourceDevice
+ _SRSensorHeadphoneMotion
+ _SensorInfoKeySourceHMACKey
+ __32-[SRSensorWriter setMonitoring:]_block_invoke.143
+ __33-[SRSensorWriter setupConnection]_block_invoke.70
+ __34-[SRAuthorizationClient syncProxy]_block_invoke.35
+ __35-[SRSensorWriter requestNewSegment]_block_invoke.80
+ __35-[SRSensorWriter requestNewSegment]_block_invoke.83
+ __43-[SRReaderSensorKitBackend setupConnection]_block_invoke.53
+ __45-[SRSensorWriter startUpdatingAuthorizations]_block_invoke.159
+ __47-[SRReaderSensorKitBackend fetch:withCallback:]_block_invoke.59
+ __47-[SRReaderSensorKitBackend fetch:withCallback:]_block_invoke.61
+ __47-[SRSensorWriter bundleEligibility:completion:]_block_invoke.160
+ __47-[SRSensorWriter bundleEligibility:completion:]_block_invoke.161
+ __OBJC_$_CLASS_METHODS_SRSourceDevice
+ __OBJC_$_CLASS_PROP_LIST_SRSourceDevice
+ __OBJC_$_INSTANCE_METHODS_SRSourceDevice
+ __OBJC_$_INSTANCE_VARIABLES_SRSourceDevice
+ __OBJC_$_PROP_LIST_SRSourceDevice
+ __OBJC_CLASS_PROTOCOLS_$_SRSourceDevice
+ __OBJC_CLASS_RO_$_SRSourceDevice
+ __OBJC_METACLASS_RO_$_SRSourceDevice
+ ___76-[SRAuthorizationClient updateInitialAuthorizationStateIfNeededForBundleId:]_block_invoke
+ ___block_descriptor_48_e8_32o40o_e59_v40?0"NSDictionary"8"NSDictionary"16"NSDictionary"24q32l
+ __block_literal_global.37
+ __block_literal_global.72
+ _kSRSourceDevice
+ _objc_msgSend$authorizedServicesForBundleId:
+ _objc_msgSend$base64EncodedStringWithOptions:
+ _objc_msgSend$dataUsingEncoding:
+ _objc_msgSend$dataWithData:
+ _objc_msgSend$dataWithLength:
+ _objc_msgSend$encryptedIdentifier
+ _objc_msgSend$ephemeralIdentifier
+ _objc_msgSend$firmwareVersion
+ _objc_msgSend$hardwareVersion
+ _objc_msgSend$initialAuthorizationNeededForBundleId:
+ _objc_msgSend$localIdentifier
+ _objc_msgSend$manufacturer
+ _objc_msgSend$metadata
+ _objc_msgSend$mutableBytes
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$setEncryptedIdentifier:
+ _objc_msgSend$setEphemeralIdentifier:
+ _objc_msgSend$setInitialAuthorizationCompleteForBundleId:
- -[SRAuthorizationClient authorizedServices]
- -[SRAuthorizationClient initialAuthNeeded]
- -[SRAuthorizationClient setInitialAuthNeeded:]
- -[SRAuthorizationClient updateInitialAuthorizationStateIfNeeded]
- .str.6
- GCC_except_table32
- GCC_except_table47
- GCC_except_table58
- GCC_except_table66
- GCC_except_table69
- GCC_except_table77
- OBJC_IVAR_$_SRAuthorizationClient._initialAuthNeeded
- __32-[SRSensorWriter setMonitoring:]_block_invoke.141
- __33-[SRSensorWriter setupConnection]_block_invoke.69
- __34-[SRAuthorizationClient syncProxy]_block_invoke.36
- __35-[SRSensorWriter requestNewSegment]_block_invoke.78
- __35-[SRSensorWriter requestNewSegment]_block_invoke.81
- __43-[SRReaderSensorKitBackend setupConnection]_block_invoke.52
- __45-[SRSensorWriter startUpdatingAuthorizations]_block_invoke.157
- __47-[SRReaderSensorKitBackend fetch:withCallback:]_block_invoke.58
- __47-[SRReaderSensorKitBackend fetch:withCallback:]_block_invoke.60
- __47-[SRSensorWriter bundleEligibility:completion:]_block_invoke.158
- __47-[SRSensorWriter bundleEligibility:completion:]_block_invoke.159
- ___64-[SRAuthorizationClient updateInitialAuthorizationStateIfNeeded]_block_invoke
- ___block_descriptor_40_e8_32o_e59_v40?0"NSDictionary"8"NSDictionary"16"NSDictionary"24q32l
- __block_literal_global.38
- __block_literal_global.71
- _nan
- _objc_msgSend$authorizedServices
- _objc_msgSend$initialAuthNeeded
- _objc_msgSend$setInitialAuthNeeded:

```
