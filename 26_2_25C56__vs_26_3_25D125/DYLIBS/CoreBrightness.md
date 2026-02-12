## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

```diff

-2079.61.2.0.0
-  __TEXT.__text: 0x109f68
-  __TEXT.__auth_stubs: 0x1e50
-  __TEXT.__objc_methlist: 0x9a68
-  __TEXT.__const: 0x11874
-  __TEXT.__gcc_except_tab: 0x1a44
-  __TEXT.__cstring: 0xa714
-  __TEXT.__oslogstring: 0x13789
+2079.80.77.0.4
+  __TEXT.__text: 0x10b3d0
+  __TEXT.__auth_stubs: 0x1e30
+  __TEXT.__objc_methlist: 0x9b0c
+  __TEXT.__const: 0x11274
+  __TEXT.__gcc_except_tab: 0x1a78
+  __TEXT.__cstring: 0xa874
+  __TEXT.__oslogstring: 0x13a49
   __TEXT.__dlopen_cstrs: 0x10d
   __TEXT.__swift5_typeref: 0x44e
   __TEXT.__constg_swiftt: 0x190

   __TEXT.__swift5_proto: 0x6c
   __TEXT.__swift5_types: 0x28
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x3868
+  __TEXT.__unwind_info: 0x38c0
   __TEXT.__eh_frame: 0x428
-  __TEXT.__objc_classname: 0xdef
-  __TEXT.__objc_methname: 0x11eab
-  __TEXT.__objc_methtype: 0x43d7
-  __TEXT.__objc_stubs: 0xe6a0
-  __DATA_CONST.__got: 0x510
-  __DATA_CONST.__const: 0xe50
-  __DATA_CONST.__objc_classlist: 0x4d0
+  __TEXT.__objc_classname: 0xe07
+  __TEXT.__objc_methname: 0x12031
+  __TEXT.__objc_methtype: 0x441b
+  __TEXT.__objc_stubs: 0xe7c0
+  __DATA_CONST.__got: 0x4e8
+  __DATA_CONST.__const: 0xe58
+  __DATA_CONST.__objc_classlist: 0x4d8
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x130
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4440
+  __DATA_CONST.__objc_selrefs: 0x4488
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x458
-  __DATA_CONST.__objc_arraydata: 0x740
-  __AUTH_CONST.__auth_got: 0xf40
+  __DATA_CONST.__objc_superrefs: 0x460
+  __DATA_CONST.__objc_arraydata: 0x778
+  __AUTH_CONST.__auth_got: 0xf30
   __AUTH_CONST.__auth_ptr: 0x1c8
   __AUTH_CONST.__const: 0x2540
-  __AUTH_CONST.__cfstring: 0xc1c0
-  __AUTH_CONST.__objc_const: 0x1fc20
-  __AUTH_CONST.__objc_intobj: 0x750
+  __AUTH_CONST.__cfstring: 0xc2e0
+  __AUTH_CONST.__objc_const: 0x201a8
+  __AUTH_CONST.__objc_intobj: 0x768
   __AUTH_CONST.__objc_floatobj: 0x130
-  __AUTH_CONST.__objc_arrayobj: 0x240
-  __AUTH_CONST.__objc_dictobj: 0x398
+  __AUTH_CONST.__objc_arrayobj: 0x258
+  __AUTH_CONST.__objc_dictobj: 0x3e8
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x10e0
+  __AUTH.__objc_data: 0x1130
   __AUTH.__data: 0x1a8
-  __DATA.__objc_ivar: 0x1394
+  __DATA.__objc_ivar: 0x13b8
   __DATA.__data: 0x58ea8
   __DATA.__bss: 0xfa0
   __DATA.__common: 0x18

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: D566E8B4-1322-3B49-9808-C85936BE2946
-  Functions: 5538
-  Symbols:   11892
+  UUID: E345B534-B2E6-306B-A3DD-294655DCEA09
+  Functions: 5564
+  Symbols:   11951
   CStrings:  0
 
Symbols:
+ -[CBAurora initWithQueue:andDisplayModule:andBrtCapabilities:andFrameStats:andDisplayID:]
+ -[CBDisplayModuleSKL rampPCC:withLength:error:]
+ -[CBDisplayModuleSKL updateNitsCapLuminanceNotification]
+ -[CBGammaContrastPreservationPolicy rampDownLuxDeltaThresholdFor:].cold.1
+ -[CBGammaContrastPreservationPolicy rampUpLuxDeltaThresholdFor:].cold.1
+ -[CBLuminanceNotification _queryInitialLuminance]
+ -[CBLuminanceNotification _queryInitialLuminance].cold.1
+ -[CBLuminanceNotification addHIDServiceClient:]
+ -[CBLuminanceNotification addHIDServiceClient:].cold.1
+ -[CBLuminanceNotification addHIDServiceClient:].cold.2
+ -[CBLuminanceNotification addHIDServiceClient:].cold.3
+ -[CBLuminanceNotification addHIDServiceClient:].cold.4
+ -[CBLuminanceNotification copyLimit]
+ -[CBLuminanceNotification dealloc]
+ -[CBLuminanceNotification handleHIDEvent:from:]
+ -[CBLuminanceNotification handleHIDEvent:from:].cold.1
+ -[CBLuminanceNotification initWithContainerUUID:andDisplayId:]
+ -[CBLuminanceNotification removeHIDServiceClient:]
+ -[CBPreset maxAutobrightnessSDRLuminance]
+ -[CBPresetsParser maxAutobrightnessSDRLuminanceForDisplay:]
+ -[CBPresetsParser maxAutobrightnessSDRLuminanceForDisplay:].cold.1
+ GCC_except_table184
+ GCC_except_table216
+ GCC_except_table231
+ GCC_except_table85
+ GCC_except_table98
+ OBJC_IVAR_$_CBAurora._displayID
+ OBJC_IVAR_$_CBDisplayModuleSKL._currentPCCStrength
+ OBJC_IVAR_$_CBDisplayModuleSKL._luminanceListener
+ OBJC_IVAR_$_CBDisplayModuleSKL._pccThroughSKLBT
+ OBJC_IVAR_$_CBLuminanceNotification._logHandle
+ OBJC_IVAR_$_CBLuminanceNotification._maxBrightness
+ OBJC_IVAR_$_CBLuminanceNotification._receivedAny
+ OBJC_IVAR_$_CBLuminanceNotification._service
+ OBJC_IVAR_$_CBLuminanceNotification._usbID
+ _CBU_ExtDisplay_Is600nCurveConfigSupported
+ _CBU_ExtDisplay_IsBTPCCSupported
+ _CBU_ExtDisplay_IsCBEDRSupported
+ _CBU_ExtDisplay_IsLuminanceNotifSupported
+ _CBU_ExtDisplay_IsXDRPCCSupported
+ _OBJC_CLASS_$_CBLuminanceNotification
+ _OBJC_CLASS_$_HIDEvent
+ _OBJC_METACLASS_$_CBLuminanceNotification
+ _PCC_RAMP
+ __25-[CBSBIM startMonitoring]_block_invoke.51
+ __27-[CBAurora startMonitoring]_block_invoke.13
+ __27-[CBAurora startMonitoring]_block_invoke_2.14
+ __35-[CBHIDEventManager addHIDService:]_block_invoke.220
+ __46-[CBDisplayContainerMacOS copyPropertyForKey:]_block_invoke.94
+ __46-[CBDisplayContainerMacOS copyPropertyForKey:]_block_invoke_2.95
+ __46-[CBDisplayContainerMacOS setProperty:forKey:]_block_invoke.91
+ __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke.121
+ __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke.132
+ __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke_2.133
+ __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke_3.134
+ __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke.150
+ __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke.153
+ __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.151
+ __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.151.cold.1
+ __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.154
+ __47-[CBDisplayModuleSKL rampPCC:withLength:error:]_block_invoke.cold.1
+ __51-[CBHIDEventManager initialiseHidEventSystemClient]_block_invoke.213
+ __51-[CBHIDEventManager initialiseHidEventSystemClient]_block_invoke.217
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.536
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.536.cold.1
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.544
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.544.cold.1
+ __OBJC_$_INSTANCE_METHODS_CBLuminanceNotification
+ __OBJC_$_INSTANCE_VARIABLES_CBLuminanceNotification
+ __OBJC_$_PROP_LIST_CBLuminanceNotification
+ __OBJC_CLASS_PROTOCOLS_$_CBLuminanceNotification
+ __OBJC_CLASS_RO_$_CBLuminanceNotification
+ __OBJC_METACLASS_RO_$_CBLuminanceNotification
+ __ZN14CBAuroraParamsC2Em
+ ___47-[CBDisplayModuleSKL rampPCC:withLength:error:]_block_invoke
+ ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.327
+ ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.392
+ ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.413
+ __block_literal_global.539
+ _objc_msgSend$_queryInitialLuminance
+ _objc_msgSend$conformsToEventType:
+ _objc_msgSend$copyLimit
+ _objc_msgSend$initWithContainerUUID:andDisplayId:
+ _objc_msgSend$initWithQueue:andDisplayModule:andBrtCapabilities:andFrameStats:andDisplayID:
+ _objc_msgSend$maxAutobrightnessSDRLuminance
+ _objc_msgSend$maxAutobrightnessSDRLuminanceForDisplay:
+ _objc_msgSend$rampPCC:withLength:error:
+ _objc_msgSend$updateNitsCapLuminanceNotification
+ _objc_msgSend$vendorDefinedEvent:usagePage:usage:version:data:length:options:
- -[CBAurora initWithQueue:andDisplayModule:andBrtCapabilities:andFrameStats:]
- GCC_except_table182
- GCC_except_table213
- GCC_except_table228
- _AAP_LuxThreshold
- _CoreDisplay_Display_CopyPreset
- _CoreDisplay_Display_GetActivePresetIndex
- _GCP_LuxThreshold
- __25-[CBSBIM startMonitoring]_block_invoke.59
- __27-[CBAurora startMonitoring]_block_invoke.12
- __27-[CBAurora startMonitoring]_block_invoke_2.13
- __35-[CBHIDEventManager addHIDService:]_block_invoke.207
- __46-[CBDisplayContainerMacOS copyPropertyForKey:]_block_invoke.85
- __46-[CBDisplayContainerMacOS copyPropertyForKey:]_block_invoke_2.86
- __46-[CBDisplayContainerMacOS setProperty:forKey:]_block_invoke.82
- __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke.112
- __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke.123
- __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke_2.124
- __47-[CBDisplayContainerMacOS addHIDServiceClient:]_block_invoke_3.125
- __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke.141
- __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke.144
- __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.142
- __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.142.cold.1
- __47-[CBDisplayContainerMacOS setupInternalModules]_block_invoke_2.145
- __51-[CBHIDEventManager initialiseHidEventSystemClient]_block_invoke.200
- __51-[CBHIDEventManager initialiseHidEventSystemClient]_block_invoke.204
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.532
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.532.cold.1
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.540
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.540.cold.1
- __ZN14CoreBrightnessL11sbimLimits1E
- ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.319
- ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.384
- ___ZN14CBAuroraParams20loadFromCapabilitiesEP12NSDictionary_block_invoke.393
- __block_literal_global.535
- _kCDDisplayPresetHostDisableAutoBrightnessKey
- _kCDDisplayPresetHostDisableHarmonyKey
- _kCDDisplayPresetHostDisableNightShiftKey
- _kCDDisplayPresetHostMaxSliderBrightnessKey
- _kCDDisplayPresetHostMinSliderBrightnessKey
- _kCDDisplayPresetMaxSDRLuminanceKey
- _objc_msgSend$initWithQueue:andDisplayModule:andBrtCapabilities:andFrameStats:

```
