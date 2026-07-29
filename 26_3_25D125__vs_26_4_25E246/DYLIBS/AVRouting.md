## AVRouting

> `/System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting`

```diff

-315.6.1.0.0
-  __TEXT.__text: 0x4f248
-  __TEXT.__auth_stubs: 0x970
-  __TEXT.__objc_methlist: 0x6408
+320.22.1.0.0
+  __TEXT.__text: 0x4eb20
+  __TEXT.__auth_stubs: 0x990
+  __TEXT.__objc_methlist: 0x6570
   __TEXT.__const: 0x128
-  __TEXT.__cstring: 0x91ed
+  __TEXT.__cstring: 0x925e
   __TEXT.__oslogstring: 0x590b
-  __TEXT.__gcc_except_tab: 0x534
-  __TEXT.__unwind_info: 0x16e8
-  __TEXT.__objc_classname: 0x1652
-  __TEXT.__objc_methname: 0x92a7
-  __TEXT.__objc_methtype: 0x2a83
-  __TEXT.__objc_stubs: 0x6200
-  __DATA_CONST.__got: 0xfd8
+  __TEXT.__gcc_except_tab: 0x52c
+  __TEXT.__unwind_info: 0x1710
+  __TEXT.__objc_classname: 0x1679
+  __TEXT.__objc_methname: 0x94b4
+  __TEXT.__objc_methtype: 0x2b95
+  __TEXT.__objc_stubs: 0x6280
+  __DATA_CONST.__got: 0xff0
   __DATA_CONST.__const: 0x700
-  __DATA_CONST.__objc_classlist: 0x3c0
+  __DATA_CONST.__objc_classlist: 0x3c8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0xf8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1ee8
-  __DATA_CONST.__objc_superrefs: 0x2c8
-  __AUTH_CONST.__auth_got: 0x4c8
+  __DATA_CONST.__objc_selrefs: 0x1f48
+  __DATA_CONST.__objc_superrefs: 0x2d0
+  __AUTH_CONST.__auth_got: 0x4d8
   __AUTH_CONST.__const: 0xe40
-  __AUTH_CONST.__cfstring: 0x3f20
-  __AUTH_CONST.__objc_const: 0xb7a8
+  __AUTH_CONST.__cfstring: 0x3f60
+  __AUTH_CONST.__objc_const: 0xb9f8
   __AUTH_CONST.__objc_intobj: 0x48
-  __AUTH.__objc_data: 0x14a0
-  __DATA.__objc_ivar: 0x524
+  __AUTH.__objc_data: 0x14f0
+  __DATA.__objc_ivar: 0x534
   __DATA.__data: 0xbd0
   __DATA.__bss: 0x98
   __DATA.__common: 0x80

   - /System/Library/PrivateFrameworks/MediaExperience.framework/Versions/A/MediaExperience
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 3A865557-F540-3726-8241-8A9EEC0BE09D
-  Functions: 2169
-  Symbols:   5362
+  UUID: 2DE37858-E589-37D2-BC44-DB6C706E2106
+  Functions: 2215
+  Symbols:   5441
   CStrings:  0
 
Symbols:
+ -[AVFigEndpointFigRoutingContextOutputDeviceTranslator predictedOutputDevicesFromRoutingContext:options:]
+ -[AVFigEndpointOutputDeviceImpl isLocalAirPlayDevice]
+ -[AVFigEndpointOutputDeviceImpl transportTypeForMetrics]
+ -[AVFigRouteDescriptorFigRoutingContextOutputDeviceTranslator predictedOutputDevicesFromRoutingContext:options:]
+ -[AVFigRouteDescriptorOutputDeviceImpl isLocalAirPlayDevice]
+ -[AVFigRouteDescriptorOutputDeviceImpl transportTypeForMetrics]
+ -[AVFigRoutingContextOutputContextImpl _predictedSelectedRouteDescriptorsChanged]
+ -[AVFigRoutingContextOutputContextImpl addPredictedOutputDeviceIDs:options:error:]
+ -[AVFigRoutingContextOutputContextImpl predictedOutputDeviceIDs:]
+ -[AVFigRoutingContextOutputContextImpl removePredictedOutputDeviceIDs:options:error:]
+ -[AVLocalOutputDeviceImpl isLocalAirPlayDevice]
+ -[AVLocalOutputDeviceImpl transportTypeForMetrics]
+ -[AVOutputContextDestinationChange didRequireAuthorization]
+ -[AVOutputContextModificationResult didRequireAuthorization]
+ -[AVOutputContextPredictedDevicesOptions appBundleID]
+ -[AVOutputContextPredictedDevicesOptions dealloc]
+ -[AVOutputContextPredictedDevicesOptions origin]
+ -[AVOutputContextPredictedDevicesOptions setAppBundleID:]
+ -[AVOutputContextPredictedDevicesOptions setOrigin:]
+ -[AVOutputDevice isLocalAirPlayDevice]
+ -[AVOutputDevice transportTypeForMetrics]
+ GCC_except_table102
+ GCC_except_table106
+ GCC_except_table145
+ GCC_except_table147
+ GCC_except_table152
+ GCC_except_table179
+ GCC_except_table189
+ GCC_except_table195
+ GCC_except_table202
+ GCC_except_table45
+ GCC_except_table49
+ OBJC_IVAR_$_AVOutputContextDestinationChange._didRequireAuthorization
+ OBJC_IVAR_$_AVOutputContextModificationResult.mDidRequireAuthorization
+ OBJC_IVAR_$_AVOutputContextPredictedDevicesOptions._appBundleID
+ OBJC_IVAR_$_AVOutputContextPredictedDevicesOptions._origin
+ _OBJC_CLASS_$_AVOutputContextPredictedDevicesOptions
+ _OBJC_METACLASS_$_AVOutputContextPredictedDevicesOptions
+ _OUTLINED_FUNCTION_10
+ _OUTLINED_FUNCTION_11
+ _OUTLINED_FUNCTION_12
+ _OUTLINED_FUNCTION_13
+ _OUTLINED_FUNCTION_14
+ _OUTLINED_FUNCTION_15
+ _OUTLINED_FUNCTION_16
+ _OUTLINED_FUNCTION_6
+ _OUTLINED_FUNCTION_7
+ _OUTLINED_FUNCTION_8
+ _OUTLINED_FUNCTION_9
+ __OBJC_$_INSTANCE_METHODS_AVOutputContextPredictedDevicesOptions
+ __OBJC_$_INSTANCE_VARIABLES_AVOutputContextPredictedDevicesOptions
+ __OBJC_$_PROP_LIST_AVOutputContextPredictedDevicesOptions
+ __OBJC_CLASS_RO_$_AVOutputContextPredictedDevicesOptions
+ __OBJC_METACLASS_RO_$_AVOutputContextPredictedDevicesOptions
+ ___block_descriptor_48_e8_32r40r_e28_i16?0^{OpaqueFigEndpoint=}8l
+ ___copy_helper_block_e8_32r40r
+ ___destroy_helper_block_e8_32r40r
+ __block_literal_global.389
+ __block_literal_global.392
+ __block_literal_global.431
+ __block_literal_global.438
+ __block_literal_global.443
+ __block_literal_global.510
+ __block_literal_global.592
+ _kFigEndpointDescriptorKey_IsLocalDevice
+ _kFigEndpointProperty_IsLocalDevice
+ _kFigEndpointProperty_TransportTypeForMetrics
+ _objc_getProperty
+ _objc_msgSend$didRequireAuthorization
+ _objc_msgSend$isLocalAirPlayDevice
+ _objc_msgSend$predictedOutputDevicesFromRoutingContext:options:
+ _objc_msgSend$transportTypeForMetrics
+ _objc_setProperty_atomic_copy
- GCC_except_table100
- GCC_except_table104
- GCC_except_table136
- GCC_except_table143
- GCC_except_table150
- GCC_except_table175
- GCC_except_table187
- GCC_except_table193
- GCC_except_table198
- GCC_except_table43
- GCC_except_table47
- GCC_except_table51
- ___block_descriptor_56_e8_32r40r48r_e28_i16?0^{OpaqueFigEndpoint=}8l
- ___copy_helper_block_e8_32r40r48r
- ___destroy_helper_block_e8_32r40r48r
- __block_literal_global.378
- __block_literal_global.381
- __block_literal_global.420
- __block_literal_global.434
- __block_literal_global.439
- __block_literal_global.508
- __block_literal_global.581

```
