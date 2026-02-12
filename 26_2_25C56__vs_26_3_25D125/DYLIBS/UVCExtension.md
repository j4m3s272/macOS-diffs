## UVCExtension

> `/System/Library/PrivateFrameworks/UVCExtension.framework/Versions/A/UVCExtension`

```diff

-497.61.4.0.0
-  __TEXT.__text: 0x2a1e4
+497.81.2.0.0
+  __TEXT.__text: 0x2aa38
   __TEXT.__auth_stubs: 0x810
-  __TEXT.__objc_methlist: 0xfdc
-  __TEXT.__const: 0x100
+  __TEXT.__objc_methlist: 0x109c
+  __TEXT.__const: 0x110
   __TEXT.__gcc_except_tab: 0xcc4
-  __TEXT.__cstring: 0x18f9
-  __TEXT.__oslogstring: 0x2cb7
-  __TEXT.__unwind_info: 0x7d8
-  __TEXT.__objc_classname: 0x23c
-  __TEXT.__objc_methname: 0x3458
-  __TEXT.__objc_methtype: 0x7e9
-  __TEXT.__objc_stubs: 0x2f40
-  __DATA_CONST.__got: 0x3a0
-  __DATA_CONST.__const: 0x218
+  __TEXT.__cstring: 0x1966
+  __TEXT.__oslogstring: 0x2d04
+  __TEXT.__unwind_info: 0x820
+  __TEXT.__objc_classname: 0x23d
+  __TEXT.__objc_methname: 0x3789
+  __TEXT.__objc_methtype: 0x80b
+  __TEXT.__objc_stubs: 0x3100
+  __DATA_CONST.__got: 0x3a8
+  __DATA_CONST.__const: 0x238
   __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xd20
+  __DATA_CONST.__objc_selrefs: 0xdb8
   __DATA_CONST.__objc_superrefs: 0x80
   __DATA_CONST.__objc_arraydata: 0x70
   __AUTH_CONST.__auth_got: 0x418
   __AUTH_CONST.__const: 0xeb0
-  __AUTH_CONST.__cfstring: 0x1940
-  __AUTH_CONST.__objc_const: 0x2730
+  __AUTH_CONST.__cfstring: 0x1a00
+  __AUTH_CONST.__objc_const: 0x27e8
   __AUTH_CONST.__objc_intobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH.__objc_data: 0x4b0
-  __DATA.__objc_ivar: 0x248
+  __DATA.__objc_ivar: 0x258
   __DATA.__data: 0x180
   __DATA.__bss: 0x20
   __DATA_DIRTY.__objc_data: 0x50

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 09A8B517-BC8A-32C6-87F9-5B74BA3A2367
-  Functions: 657
-  Symbols:   1782
+  UUID: F7B5B36A-2865-398A-B475-00D18875D18A
+  Functions: 676
+  Symbols:   1825
   CStrings:  0
 
Symbols:
+ -[UVCExtensionAppleDisplayDevice syncValuesFromDeviceControlsData:]
+ -[UVCExtensionAppleDisplayStream addSupportedStreamProperties:]
+ -[UVCExtensionAppleDisplayStream configureStreamStateForStartStreamRequest]
+ -[UVCExtensionAppleDisplayStream configureStream]
+ -[UVCExtensionAppleDisplayStream forceCenterStageEnabledClientsSigningIdentifiers]
+ -[UVCExtensionAppleDisplayStream handleChangedStreamProperties:]
+ -[UVCExtensionAppleDisplayStream handleTransportLayerAttachmentsFromSampleBuffer:]
+ -[UVCExtensionAppleDisplayStream isForceEnableCenterStageActive]
+ -[UVCExtensionAppleDisplayStream isForceEnableCenterStageAllowed]
+ -[UVCExtensionAppleDisplayStream observeValueForKeyPathSync:ofObject:change:context:].cold.1
+ -[UVCExtensionAppleDisplayStream restoreStreamStateOnStopStreamRequest]
+ -[UVCExtensionAppleDisplayStream setDefaultStreamPropertyStatesForProperties:validProperties:]
+ -[UVCExtensionAppleDisplayStream setForceEnableCenterStageActive:]
+ -[UVCExtensionAppleDisplayStream startStreamAndReturnError:].cold.1
+ -[UVCExtensionAppleDisplayStream stopStreamAndReturnError:]
+ -[UVCExtensionAppleDisplayStream trackForceCenterStageEnabledClient:]
+ -[UVCExtensionDevice isSuspended]
+ -[UVCExtensionDevice setSuspended:]
+ GCC_except_table112
+ GCC_except_table117
+ GCC_except_table19
+ GCC_except_table27
+ GCC_except_table32
+ GCC_except_table44
+ GCC_except_table56
+ GCC_except_table76
+ GCC_except_table91
+ OBJC_IVAR_$_UVCExtensionAppleDisplayStream._forceCenterStageEnabledClientsSigningIdentifiersSet
+ OBJC_IVAR_$_UVCExtensionAppleDisplayStream._forceEnableCenterStageActive
+ OBJC_IVAR_$_UVCExtensionAppleDisplayStream._forceEnableCenterStageAllowed
+ OBJC_IVAR_$_UVCExtensionAppleDisplayStream._observingStreamingClients
+ OBJC_IVAR_$_UVCExtensionDevice._suspended
+ _CMIOExtensionPropertyStreamCenterStageActive
+ _CMIOExtensionPropertyStreamCenterStageEnabled
+ _CMIOExtensionPropertyStreamForceEnableCenterStageAllowed
+ _CMIOExtensionPropertyStreamForceEnableCenterStageClientsData
+ _CMIOExtensionPropertyStreamRestoreForceEnableCenterStageClientsStatesCompleted
+ _NSKeyValueChangeNewKey
+ __35-[UVCExtensionDevice setupControls]_block_invoke.134
+ __36-[UVCExtensionDevice setupAnalytics]_block_invoke.97
+ __67-[UVCExtensionAppleDisplayDevice syncValuesFromDeviceControlsData:]_block_invoke.cold.1
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.120
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.125
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.129
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.133
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.121
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.126
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.130
+ __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.134
+ __OBJC_$_PROP_LIST_UVCExtensionAppleDisplayStream
+ ___64-[UVCExtensionAppleDisplayStream handleChangedStreamProperties:]_block_invoke
+ ___67-[UVCExtensionAppleDisplayDevice syncValuesFromDeviceControlsData:]_block_invoke
+ _objc_msgSend$addSupportedStreamProperties:
+ _objc_msgSend$configureStream
+ _objc_msgSend$configureStreamStateForStartStreamRequest
+ _objc_msgSend$copy
+ _objc_msgSend$handleChangedStreamProperties:
+ _objc_msgSend$handleTransportLayerAttachmentsFromSampleBuffer:
+ _objc_msgSend$isSuspended
+ _objc_msgSend$pid
+ _objc_msgSend$removeObserver:forKeyPath:context:
+ _objc_msgSend$restoreStreamStateOnStopStreamRequest
+ _objc_msgSend$set
+ _objc_msgSend$setDefaultStreamPropertyStatesForProperties:validProperties:
+ _objc_msgSend$signingID
+ _objc_msgSend$stringWithString:
+ _objc_msgSend$syncValuesFromDeviceControlsData:
- GCC_except_table115
- GCC_except_table14
- GCC_except_table23
- GCC_except_table30
- GCC_except_table42
- GCC_except_table52
- GCC_except_table6
- GCC_except_table67
- GCC_except_table74
- OBJC_IVAR_$_UVCExtensionDevice._deviceIsSuspended
- _CMIOExtensionPropertyCenterStageEnabled
- __35-[UVCExtensionDevice setupControls]_block_invoke.132
- __36-[UVCExtensionDevice setupAnalytics]_block_invoke.95
- __48-[UVCExtensionAppleDisplayDevice getUVCControls]_block_invoke.cold.1
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.104
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.108
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.112
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke.99
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.100
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.105
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.109
- __87-[UVCExtensionAppleDisplayStream _registerForManualFramingControlsChangedNotifications]_block_invoke_2.113
- ___48-[UVCExtensionAppleDisplayDevice getUVCControls]_block_invoke
- ___64-[UVCExtensionAppleDisplayStream setStreamPropertiesSync:error:]_block_invoke
- _objc_msgSend$setObject:forKey:

```
