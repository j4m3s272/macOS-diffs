## UVCExtension

> `/System/Library/PrivateFrameworks/UVCExtension.framework/Versions/A/UVCExtension`

```diff

-497.81.2.0.0
-  __TEXT.__text: 0x2aa38
-  __TEXT.__auth_stubs: 0x810
-  __TEXT.__objc_methlist: 0x109c
-  __TEXT.__const: 0x110
-  __TEXT.__gcc_except_tab: 0xcc4
-  __TEXT.__cstring: 0x1966
-  __TEXT.__oslogstring: 0x2d04
-  __TEXT.__unwind_info: 0x820
-  __TEXT.__objc_classname: 0x23d
-  __TEXT.__objc_methname: 0x3789
-  __TEXT.__objc_methtype: 0x80b
-  __TEXT.__objc_stubs: 0x3100
-  __DATA_CONST.__got: 0x3a8
+497.100.8.0.0
+  __TEXT.__text: 0x2cb3c
+  __TEXT.__auth_stubs: 0x820
+  __TEXT.__objc_methlist: 0x11dc
+  __TEXT.__const: 0x118
+  __TEXT.__gcc_except_tab: 0xd1c
+  __TEXT.__cstring: 0x1a32
+  __TEXT.__oslogstring: 0x3080
+  __TEXT.__unwind_info: 0x8a8
+  __TEXT.__objc_classname: 0x28f
+  __TEXT.__objc_methname: 0x39e2
+  __TEXT.__objc_methtype: 0x89b
+  __TEXT.__objc_stubs: 0x33e0
+  __DATA_CONST.__got: 0x3e0
   __DATA_CONST.__const: 0x238
-  __DATA_CONST.__objc_classlist: 0x80
+  __DATA_CONST.__objc_classlist: 0x90
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xdb8
-  __DATA_CONST.__objc_superrefs: 0x80
+  __DATA_CONST.__objc_selrefs: 0xe50
+  __DATA_CONST.__objc_superrefs: 0x90
   __DATA_CONST.__objc_arraydata: 0x70
-  __AUTH_CONST.__auth_got: 0x418
-  __AUTH_CONST.__const: 0xeb0
-  __AUTH_CONST.__cfstring: 0x1a00
-  __AUTH_CONST.__objc_const: 0x27e8
-  __AUTH_CONST.__objc_intobj: 0x138
+  __AUTH_CONST.__auth_got: 0x420
+  __AUTH_CONST.__const: 0xf00
+  __AUTH_CONST.__cfstring: 0x1b20
+  __AUTH_CONST.__objc_const: 0x2a70
+  __AUTH_CONST.__objc_intobj: 0x150
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH.__objc_data: 0x4b0
-  __DATA.__objc_ivar: 0x258
+  __AUTH.__objc_data: 0x550
+  __DATA.__objc_ivar: 0x27c
   __DATA.__data: 0x180
-  __DATA.__bss: 0x20
+  __DATA.__bss: 0x30
   __DATA_DIRTY.__objc_data: 0x50
   __DATA_DIRTY.__bss: 0x30
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation

   - /System/Library/Frameworks/IOUSBHost.framework/Versions/A/IOUSBHost
   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
+  - /System/Library/PrivateFrameworks/ModelManagerServices.framework/Versions/A/ModelManagerServices
   - /System/Library/PrivateFrameworks/PowerLog.framework/Versions/A/PowerLog
   - /System/Library/PrivateFrameworks/UVCFamily.framework/Versions/A/UVCFamily
   - /System/Library/PrivateFrameworks/UVCFrameProcessor.framework/Versions/A/UVCFrameProcessor
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: F7B5B36A-2865-398A-B475-00D18875D18A
-  Functions: 676
-  Symbols:   1825
+  UUID: F7E1DB90-99E9-37F8-8EE7-8E098B22ED11
+  Functions: 739
+  Symbols:   1961
   CStrings:  0
 
Symbols:
+ -[UVCExtensionAppleDisplayDeskViewDevice .cxx_destruct]
+ -[UVCExtensionAppleDisplayDeskViewDevice availablePropertiesSync]
+ -[UVCExtensionAppleDisplayDeskViewDevice companionDeskViewVideoDevice]
+ -[UVCExtensionAppleDisplayDeskViewDevice companionMainVideoDevice]
+ -[UVCExtensionAppleDisplayDeskViewDevice devicePropertiesForPropertiesSync:error:]
+ -[UVCExtensionAppleDisplayDeskViewDevice deviceType]
+ -[UVCExtensionAppleDisplayDeskViewDevice initWithInterface:provider:]
+ -[UVCExtensionAppleDisplayDeskViewDevice overheadCameraMode]
+ -[UVCExtensionAppleDisplayDeskViewDevice overheadCameraMode].cold.1
+ -[UVCExtensionAppleDisplayDeskViewDevice overheadCameraZoom]
+ -[UVCExtensionAppleDisplayDeskViewDevice overheadCameraZoom].cold.1
+ -[UVCExtensionAppleDisplayDeskViewDevice setOverheadCameraMode:]
+ -[UVCExtensionAppleDisplayDeskViewDevice setOverheadCameraMode:].cold.1
+ -[UVCExtensionAppleDisplayDeskViewDevice setOverheadCameraZoom:]
+ -[UVCExtensionAppleDisplayDeskViewDevice setOverheadCameraZoom:].cold.1
+ -[UVCExtensionAppleDisplayDeskViewDevice setRollProperty:error:]
+ -[UVCExtensionAppleDisplayDeskViewDevice syncValuesFromDeviceControlsData:]
+ -[UVCExtensionAppleDisplayDeskViewStream addSupportedStreamProperties:]
+ -[UVCExtensionAppleDisplayDeskViewStream configureStreamStateForStartStreamRequest]
+ -[UVCExtensionAppleDisplayDeskViewStream configureStream]
+ -[UVCExtensionAppleDisplayDeskViewStream handleChangedStreamProperties:]
+ -[UVCExtensionAppleDisplayDeskViewStream handleTransportLayerAttachmentsFromSampleBuffer:]
+ -[UVCExtensionAppleDisplayDeskViewStream initWithDevice:uvcFormats:source:attributes:]
+ -[UVCExtensionAppleDisplayDeskViewStream restoreStreamStateOnStopStreamRequest]
+ -[UVCExtensionAppleDisplayDeskViewStream setDefaultStreamPropertyStatesForProperties:validProperties:]
+ -[UVCExtensionAppleDisplayDevice companionDeskViewVideoDevice]
+ -[UVCExtensionAppleDisplayDevice companionDeviceOfType:]
+ -[UVCExtensionAppleDisplayDevice companionMainVideoDevice]
+ -[UVCExtensionAppleDisplayDevice deviceType]
+ -[UVCExtensionStream startStreamAndReturnError:].cold.1
+ GCC_except_table103
+ GCC_except_table15
+ GCC_except_table21
+ GCC_except_table28
+ GCC_except_table29
+ GCC_except_table92
+ GCC_except_table98
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewDevice._companionMainVideoDevice
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewDevice._deviceType
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewDevice._overheadCameraModeControl
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewDevice._overheadCameraZoomControl
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewStream._deskViewMode
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDeskViewStream._deskViewZoom
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDevice._companionDeskViewVideoDevice
+ OBJC_IVAR_$_UVCExtensionAppleDisplayDevice._deviceType
+ OBJC_IVAR_$_UVCExtensionStream._modelManagerAssertion
+ _CMIOExtensionPropertyDeviceSpecialDeviceType
+ _CMIOExtensionPropertyStreamDeskViewCameraZoomFactor
+ _CMIOExtensionPropertyStreamOverheadCameraMode
+ _MobileGestalt_copy_hwModelDescriptionForCamera_obj
+ _MobileGestalt_get_current_device
+ _OBJC_CLASS_$_MMAssertion
+ _OBJC_CLASS_$_NSKeyedArchiver
+ _OBJC_CLASS_$_UVCExtensionAppleDisplayDeskViewDevice
+ _OBJC_CLASS_$_UVCExtensionAppleDisplayDeskViewStream
+ _OBJC_METACLASS_$_UVCExtensionAppleDisplayDeskViewDevice
+ _OBJC_METACLASS_$_UVCExtensionAppleDisplayDeskViewStream
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _OUTLINED_FUNCTION_65
+ _OUTLINED_FUNCTION_66
+ _OUTLINED_FUNCTION_67
+ __35-[UVCExtensionDevice serializeSync]_block_invoke.218
+ __35-[UVCExtensionDevice serializeSync]_block_invoke.228
+ __35-[UVCExtensionDevice setupControls]_block_invoke.137
+ __36-[UVCExtensionDevice setupAnalytics]_block_invoke.100
+ __37-[UVCExtensionDevice setupUVCDevice:]_block_invoke.180
+ __43-[UVCExtensionProvider removeDevice:error:]_block_invoke.50
+ __45-[UVCExtensionProvider setupCGSNotifications]_block_invoke.113
+ __48-[UVCExtensionProvider waitForSessionActivation]_block_invoke.105
+ __48-[UVCExtensionProvider waitForSessionActivation]_block_invoke.110
+ __48-[UVCExtensionStream startStreamAndReturnError:]_block_invoke.cold.1
+ __51-[UVCExtensionDevice getfilteredFormats:interface:]_block_invoke.154
+ __54-[UVCExtensionDevice handleUVCStateNotification:data:]_block_invoke.178
+ __OBJC_$_INSTANCE_METHODS_UVCExtensionAppleDisplayDeskViewDevice
+ __OBJC_$_INSTANCE_METHODS_UVCExtensionAppleDisplayDeskViewStream
+ __OBJC_$_INSTANCE_VARIABLES_UVCExtensionAppleDisplayDeskViewDevice
+ __OBJC_$_INSTANCE_VARIABLES_UVCExtensionAppleDisplayDeskViewStream
+ __OBJC_$_PROP_LIST_UVCExtensionAppleDisplayDeskViewDevice
+ __OBJC_CLASS_RO_$_UVCExtensionAppleDisplayDeskViewDevice
+ __OBJC_CLASS_RO_$_UVCExtensionAppleDisplayDeskViewStream
+ __OBJC_METACLASS_RO_$_UVCExtensionAppleDisplayDeskViewDevice
+ __OBJC_METACLASS_RO_$_UVCExtensionAppleDisplayDeskViewStream
+ ___47-[UVCExtensionStream stopStreamAndReturnError:]_block_invoke
+ ___48-[UVCExtensionStream startStreamAndReturnError:]_block_invoke
+ ___block_descriptor_40_e8_32w_e17_v16?0"NSError"8l
+ ___ues_getModelSpecificName_block_invoke
+ __block_literal_global.103
+ __block_literal_global.343
+ __ues_getModelSpecificName_block_invoke.cold.1
+ _objc_msgSend$acquireWithCompletionHandler:
+ _objc_msgSend$archivedDataWithRootObject:requiringSecureCoding:error:
+ _objc_msgSend$bundleForClass:
+ _objc_msgSend$companionDeskViewVideoDevice
+ _objc_msgSend$companionDeviceOfType:
+ _objc_msgSend$companionMainVideoDevice
+ _objc_msgSend$deviceID
+ _objc_msgSend$deviceType
+ _objc_msgSend$forceCenterStageEnabledClientsSigningIdentifiers
+ _objc_msgSend$hasSuffix:
+ _objc_msgSend$initWithPolicy:description:
+ _objc_msgSend$invalidateWithCompletionHandler:
+ _objc_msgSend$isForceEnableCenterStageActive
+ _objc_msgSend$isForceEnableCenterStageAllowed
+ _objc_msgSend$numberWithInt:
+ _objc_msgSend$provider
+ _objc_msgSend$setForceEnableCenterStageActive:
+ _objc_msgSend$setOverheadCameraMode:
+ _objc_msgSend$setOverheadCameraZoom:
+ _objc_msgSend$streamingClients
+ _objc_msgSend$streams
+ _objc_msgSend$substringToIndex:
+ _objc_msgSend$trackForceCenterStageEnabledClient:
+ _ueads_forceEnableOrDisableCenterStageIfNecessary
+ _ues_isModelManagerAssertionAllowed
+ ues_getModelSpecificName.sModelName
+ ues_getModelSpecificName.sModelNameCheckOnce
+ ues_isModelManagerAssertionAllowed.cold.1
- GCC_except_table100
- GCC_except_table11
- GCC_except_table17
- GCC_except_table25
- GCC_except_table27
- __35-[UVCExtensionDevice serializeSync]_block_invoke.215
- __35-[UVCExtensionDevice serializeSync]_block_invoke.225
- __35-[UVCExtensionDevice setupControls]_block_invoke.134
- __36-[UVCExtensionDevice setupAnalytics]_block_invoke.97
- __37-[UVCExtensionDevice setupUVCDevice:]_block_invoke.177
- __43-[UVCExtensionProvider removeDevice:error:]_block_invoke.49
- __45-[UVCExtensionProvider setupCGSNotifications]_block_invoke.112
- __48-[UVCExtensionProvider waitForSessionActivation]_block_invoke.104
- __48-[UVCExtensionProvider waitForSessionActivation]_block_invoke.109
- __51-[UVCExtensionDevice getfilteredFormats:interface:]_block_invoke.151
- __54-[UVCExtensionDevice handleUVCStateNotification:data:]_block_invoke.175
- __block_literal_global.102
- _objc_retainAutoreleaseReturnValue

```
