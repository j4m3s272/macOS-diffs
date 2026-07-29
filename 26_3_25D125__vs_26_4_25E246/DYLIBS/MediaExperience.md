## MediaExperience

> `/System/Library/PrivateFrameworks/MediaExperience.framework/Versions/A/MediaExperience`

```diff

-315.6.1.0.0
-  __TEXT.__text: 0x93e44
+320.22.1.0.0
+  __TEXT.__text: 0x926a4
   __TEXT.__auth_stubs: 0x14d0
   __TEXT.__delay_helper: 0xdc
-  __TEXT.__objc_methlist: 0x1be4
+  __TEXT.__objc_methlist: 0x1c4c
   __TEXT.__const: 0x1a8
-  __TEXT.__cstring: 0x10ad3
-  __TEXT.__oslogstring: 0xd4d8
-  __TEXT.__gcc_except_tab: 0xd68
+  __TEXT.__cstring: 0x10c14
+  __TEXT.__oslogstring: 0xd5cb
+  __TEXT.__gcc_except_tab: 0xd90
   __TEXT.__dlopen_cstrs: 0x16e
-  __TEXT.__unwind_info: 0x1920
+  __TEXT.__unwind_info: 0x1968
   __TEXT.__objc_classname: 0x378
-  __TEXT.__objc_methname: 0x54f1
-  __TEXT.__objc_methtype: 0xc9a
-  __TEXT.__objc_stubs: 0x3640
-  __DATA_CONST.__got: 0x768
-  __DATA_CONST.__const: 0x2620
+  __TEXT.__objc_methname: 0x56bc
+  __TEXT.__objc_methtype: 0xc9d
+  __TEXT.__objc_stubs: 0x3760
+  __DATA_CONST.__got: 0x780
+  __DATA_CONST.__const: 0x25d8
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1170
+  __DATA_CONST.__objc_selrefs: 0x11b8
   __DATA_CONST.__objc_superrefs: 0xd0
   __DATA_CONST.__objc_arraydata: 0x70
   __AUTH_CONST.__auth_got: 0xa78
-  __AUTH_CONST.__const: 0x2278
-  __AUTH_CONST.__cfstring: 0xa340
-  __AUTH_CONST.__objc_const: 0x2db0
+  __AUTH_CONST.__const: 0x22f8
+  __AUTH_CONST.__cfstring: 0xa4a0
+  __AUTH_CONST.__objc_const: 0x2e80
   __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH_CONST.__objc_intobj: 0x30
-  __DATA.__objc_ivar: 0x254
+  __AUTH_CONST.__objc_intobj: 0xc0
+  __DATA.__objc_ivar: 0x268
   __DATA.__data: 0x3b0
-  __DATA.__bss: 0x7f8
+  __DATA.__bss: 0x808
   __DATA.__common: 0x1b0
   __DATA_DIRTY.__objc_data: 0x910
   __DATA_DIRTY.__bss: 0x29c

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 7744AA89-CC4E-306E-A676-B5D56B2216F2
-  Functions: 2254
-  Symbols:   5383
+  UUID: A9DA4BC3-09C2-3E8B-8345-5A53F0D33056
+  Functions: 2369
+  Symbols:   5536
   CStrings:  0
 
Symbols:
+ -[MXCoreSession .cxx_destruct]
+ -[MXCoreSession interruptingSession]
+ -[MXCoreSession setInterruptingSession:]
+ -[MXRoutingContextCallbackHelper _handleAuthDelegate:]
+ -[MXRoutingContextCallbackHelper initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:numberOfEndpoints:]
+ -[MXRoutingContextModificationMetrics didRequireAuthorization]
+ -[MXRoutingContextModificationMetrics getClusterTypeNumber:]
+ -[MXRoutingContextModificationMetrics numberOfEndpoints]
+ -[MXRoutingContextModificationMetrics setDidRequireAuthorization:]
+ -[MXRoutingContextModificationMetrics setNumberOfEndpoints:]
+ CMSMDeviceState_DeviceHasExclaveMicInputCapability.cold.1
+ CMSMDeviceState_DeviceHasExclaveMicInputCapability.deviceHasExclaveMicInputCapability
+ CMSMDeviceState_DeviceHasExclaveMicInputCapability.once
+ OBJC_IVAR_$_MXCoreSession._interruptingSession
+ OBJC_IVAR_$_MXRoutingContextCallbackHelper.mDidRequireAuthorization
+ OBJC_IVAR_$_MXRoutingContextCallbackHelper.mHandleAuthDelegateToken
+ OBJC_IVAR_$_MXRoutingContextModificationMetrics._didRequireAuthorization
+ OBJC_IVAR_$_MXRoutingContextModificationMetrics._numberOfEndpoints
+ _CMSMDeviceState_DeviceHasExclaveMicInputCapability
+ _OUTLINED_FUNCTION_41
+ _OUTLINED_FUNCTION_42
+ _OUTLINED_FUNCTION_43
+ _OUTLINED_FUNCTION_44
+ _OUTLINED_FUNCTION_45
+ _OUTLINED_FUNCTION_46
+ _OUTLINED_FUNCTION_47
+ _OUTLINED_FUNCTION_48
+ _OUTLINED_FUNCTION_49
+ __126-[MXRoutingContextCallbackHelper initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:numberOfEndpoints:]_block_invoke.5
+ ___126-[MXRoutingContextCallbackHelper initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:numberOfEndpoints:]_block_invoke
+ ___CMSMDeviceState_DeviceHasExclaveMicInputCapability_block_invoke
+ ___block_descriptor_64_e8_32o40o48r56w_e5_v8?0l
+ ___block_descriptor_64_e8_32o40r48w_e5_v8?0l
+ ___copy_helper_block_e8_32o40o48r56w
+ ___copy_helper_block_e8_32o40r48w
+ ___destroy_helper_block_e8_32o40o48r56w
+ ___destroy_helper_block_e8_32o40r48w
+ ___kCFBooleanFalse
+ ___kCFBooleanTrue
+ __block_literal_global.100
+ __block_literal_global.116
+ __block_literal_global.13
+ __block_literal_global.135
+ __block_literal_global.138
+ _kFigEndpointActivateOptionKey_NumberOfEndpoints
+ _kFigEndpointDescriptorKey_TransportTypeForMetrics
+ _kFigEndpointDescriptor_ClusterType_GenericAudio
+ _kFigEndpointProperty_TransportTypeForMetrics
+ _kFigRoutingContextNotificationPayloadKey_CorrelationID
+ _kMXSessionProperty_IsAirPlayVideoAllowedByClient
+ _objc_msgSend$_handleAuthDelegate:
+ _objc_msgSend$didRequireAuthorization
+ _objc_msgSend$getClusterTypeNumber:
+ _objc_msgSend$initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:numberOfEndpoints:
+ _objc_msgSend$interruptingSession
+ _objc_msgSend$numberOfEndpoints
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$setDidRequireAuthorization:
+ _objc_msgSend$setInterruptingSession:
+ _objc_msgSend$setNumberOfEndpoints:
- -[MXRoutingContextCallbackHelper initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:]
- FigRoutingContextRemoteCopyAllAudioContexts.cold.1
- ___108-[MXRoutingContextCallbackHelper initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:]_block_invoke
- __block_literal_global.110
- __block_literal_global.129
- __block_literal_global.132
- __block_literal_global.97
- _kFigEndpointProperty_IsCarPlayVideoAllowed
- _objc_msgSend$initWithRoutingContext:routeConfigUpdateID:correlationID:callback:context:
- singletonVolumeController_copyCachedRemoteVolumeController.cold.1
- volumeControllerRemote_getObjectID.cold.2

```
