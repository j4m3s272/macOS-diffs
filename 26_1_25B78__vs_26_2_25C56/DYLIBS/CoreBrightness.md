## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

```diff

-2079.40.25.0.0
-  __TEXT.__text: 0x105fb8
-  __TEXT.__auth_stubs: 0x1da0
-  __TEXT.__objc_methlist: 0x9918
-  __TEXT.__const: 0x11654
-  __TEXT.__gcc_except_tab: 0x1a2c
-  __TEXT.__cstring: 0xa4a4
-  __TEXT.__oslogstring: 0x131e9
+2079.61.2.0.0
+  __TEXT.__text: 0x109f68
+  __TEXT.__auth_stubs: 0x1e50
+  __TEXT.__objc_methlist: 0x9a68
+  __TEXT.__const: 0x11874
+  __TEXT.__gcc_except_tab: 0x1a44
+  __TEXT.__cstring: 0xa714
+  __TEXT.__oslogstring: 0x13789
   __TEXT.__dlopen_cstrs: 0x10d
-  __TEXT.__swift5_typeref: 0x3fa
-  __TEXT.__constg_swiftt: 0x138
-  __TEXT.__swift5_reflstr: 0xd6
+  __TEXT.__swift5_typeref: 0x44e
+  __TEXT.__constg_swiftt: 0x190
+  __TEXT.__swift5_reflstr: 0x197
   __TEXT.__swift5_assocty: 0x60
-  __TEXT.__swift5_fieldmd: 0xec
-  __TEXT.__swift5_builtin: 0x3c
+  __TEXT.__swift5_fieldmd: 0x16c
+  __TEXT.__swift5_builtin: 0x50
   __TEXT.__swift5_capture: 0xc0
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__swift5_proto: 0x64
-  __TEXT.__swift5_types: 0x20
-  __TEXT.__unwind_info: 0x3790
-  __TEXT.__eh_frame: 0x318
-  __TEXT.__objc_classname: 0xdd9
-  __TEXT.__objc_methname: 0x11b60
-  __TEXT.__objc_methtype: 0x4398
-  __TEXT.__objc_stubs: 0xe3e0
-  __DATA_CONST.__got: 0x4f0
+  __TEXT.__swift5_proto: 0x6c
+  __TEXT.__swift5_types: 0x28
+  __TEXT.__swift5_mpenum: 0x8
+  __TEXT.__unwind_info: 0x3868
+  __TEXT.__eh_frame: 0x428
+  __TEXT.__objc_classname: 0xdef
+  __TEXT.__objc_methname: 0x11eab
+  __TEXT.__objc_methtype: 0x43d7
+  __TEXT.__objc_stubs: 0xe6a0
+  __DATA_CONST.__got: 0x510
   __DATA_CONST.__const: 0xe50
-  __DATA_CONST.__objc_classlist: 0x4c0
+  __DATA_CONST.__objc_classlist: 0x4d0
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0x128
+  __DATA_CONST.__objc_protolist: 0x130
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4398
+  __DATA_CONST.__objc_selrefs: 0x4440
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x450
+  __DATA_CONST.__objc_superrefs: 0x458
   __DATA_CONST.__objc_arraydata: 0x740
-  __AUTH_CONST.__auth_got: 0xee8
-  __AUTH_CONST.__auth_ptr: 0x160
-  __AUTH_CONST.__const: 0x2430
-  __AUTH_CONST.__cfstring: 0xbfa0
-  __AUTH_CONST.__objc_const: 0x1f938
+  __AUTH_CONST.__auth_got: 0xf40
+  __AUTH_CONST.__auth_ptr: 0x1c8
+  __AUTH_CONST.__const: 0x2540
+  __AUTH_CONST.__cfstring: 0xc1c0
+  __AUTH_CONST.__objc_const: 0x1fc20
   __AUTH_CONST.__objc_intobj: 0x750
   __AUTH_CONST.__objc_floatobj: 0x130
   __AUTH_CONST.__objc_arrayobj: 0x240
   __AUTH_CONST.__objc_dictobj: 0x398
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x1090
-  __AUTH.__data: 0xf8
-  __DATA.__objc_ivar: 0x1368
-  __DATA.__data: 0x58e78
-  __DATA.__bss: 0xe60
+  __AUTH.__objc_data: 0x10e0
+  __AUTH.__data: 0x1a8
+  __DATA.__objc_ivar: 0x1394
+  __DATA.__data: 0x58ea8
+  __DATA.__bss: 0xfa0
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x1fe0
-  __DATA_DIRTY.__data: 0x60
+  __DATA_DIRTY.__data: 0x68
   __DATA_DIRTY.__bss: 0xd0
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/CoreDisplay.framework/Versions/A/CoreDisplay

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 70D668E2-3220-3DD9-81B7-CA02A9BA4464
-  Functions: 5469
-  Symbols:   11780
+  UUID: D566E8B4-1322-3B49-9808-C85936BE2946
+  Functions: 5538
+  Symbols:   11892
   CStrings:  0
 
Symbols:
+ -[BLControl newPowerManagement:]
+ -[BrightnessSystemInternal getDefaultPropertyValueForOwnedKey:]
+ -[CBABCurve copyUsingCurveConfiguration]
+ -[CBABCurveConfiguration copyWithZone:]
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:]
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.1
+ -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:andRingLight:].cold.2
+ -[CBAutoBrightnessModuleSKL observeValueForKeyPath:ofObject:change:context:]
+ -[CBAutoBrightnessModuleSKL storeCurveToPreferences:]
+ -[CBAutoBrightnessModuleSKL storeCurveToPreferences:].cold.1
+ -[CBAutoBrightnessModuleSKL userBrightnessCommitHandler:].cold.2
+ -[CBBrightnessProxySKL brightnessNotificationPowerOff]
+ -[CBDisplayContainerSKL _setContainerProperty:forKey:].cold.1
+ -[CBDisplayModuleSKL batteryReductionFactor]
+ -[CBDisplayModuleSKL getPreDynamicSliderNits:]
+ -[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:andRingLight:]
+ -[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:andRingLight:].cold.1
+ -[CBDisplayModuleSKL nitsSDR]
+ -[CBDisplayModuleSKL rampNitsCap:length:]
+ -[CBDisplayModuleSKL setBatteryReductionFactor:]
+ -[CBDisplayModuleSKL setNitsSDR:]
+ -[CBDisplayModuleSKL setSnappingEnabled:]
+ -[CBDisplayModuleSKL snappingEnabled]
+ -[CBRingLight currentMinNits]
+ -[CBRingLight dealloc]
+ -[CBRingLight getStatusInfo]
+ -[CBRingLight getTargetMinNits]
+ -[CBRingLight handleDisablementWithPeriod:]
+ -[CBRingLight handleEnablementWithMinNits:andPeriod:]
+ -[CBRingLight handleMinNitsChange:andPeriod:]
+ -[CBRingLight handleMinNitsChange:andPeriod:].cold.1
+ -[CBRingLight handleMinNitsChange:andPeriod:].cold.2
+ -[CBRingLight handleMinNitsChangeInternalFor:andPeriod:]
+ -[CBRingLight handleUserAdjustmentInNits:]
+ -[CBRingLight initWithDisplayID:]
+ -[CBRingLight isActive]
+ -[CBRingLight isEnabled]
+ -[CBRingLight setCurrentMinNits:]
+ -[CBRingLight setRampManager:]
+ -[CBRingLight setState:]
+ -[CBRingLight state]
+ GCC_except_table182
+ GCC_except_table213
+ GCC_except_table228
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._preRingLightCurve
+ OBJC_IVAR_$_CBAutoBrightnessModuleSKL._ringLight
+ OBJC_IVAR_$_CBBrightnessProxySKL._brightnessNotificationPowerOff
+ OBJC_IVAR_$_CBDisplayContainerSKL._ringLight
+ OBJC_IVAR_$_CBDisplayModuleSKL._batteryReductionFactor
+ OBJC_IVAR_$_CBDisplayModuleSKL._ringLight
+ OBJC_IVAR_$_CBRingLight._currentMinNits
+ OBJC_IVAR_$_CBRingLight._logHandle
+ OBJC_IVAR_$_CBRingLight._overridenByUser
+ OBJC_IVAR_$_CBRingLight._rampManager
+ OBJC_IVAR_$_CBRingLight._state
+ _AAP_LuxThreshold
+ _GCP_LuxThreshold
+ _NSKeyValueChangeOldKey
+ _OBJC_CLASS_$_CBRingLight
+ _OBJC_METACLASS_$_CBRingLight
+ _PROTOCOLS_CBPMPlatformMac.5
+ _RING_LIGHT_DEFAULT_RAMP_PERIOD
+ _RING_LIGHT_DISABLEMENT_RAMP_PERIOD
+ __40-[BLControl addClientsToHIDEventManager]_block_invoke.67
+ __40-[BLControl copyPropertyWithKey:client:]_block_invoke.107
+ __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.160
+ __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.163
+ __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke.116
+ __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke_2.117
+ __44-[CBDisplayContainerSKL setProperty:forKey:]_block_invoke.102
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.177
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.179
+ __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke_2.180
+ __49-[BLControl _setPropertyWithKey:property:client:]_block_invoke.113
+ __56-[CBRingLight handleMinNitsChangeInternalFor:andPeriod:]_block_invoke.10
+ __56-[CBRingLight handleMinNitsChangeInternalFor:andPeriod:]_block_invoke.cold.1
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.532
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.532.cold.1
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.540
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.540.cold.1
+ __DATA__TtC14CoreBrightness13TableVersion1
+ __IVARS__TtC14CoreBrightness13TableVersion1
+ __METACLASS_DATA__TtC14CoreBrightness13TableVersion1
+ __OBJC_$_INSTANCE_METHODS_CBRingLight
+ __OBJC_$_INSTANCE_VARIABLES_CBRingLight
+ __OBJC_$_PROP_LIST_CBRingLight
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_CLASS_PROTOCOLS_$_CBABCurveConfiguration
+ __OBJC_CLASS_RO_$_CBRingLight
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_METACLASS_RO_$_CBRingLight
+ __OBJC_PROTOCOL_$_NSCopying
+ ___56-[CBRingLight handleMinNitsChangeInternalFor:andPeriod:]_block_invoke
+ ___78-[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:andRingLight:]_block_invoke
+ ___78-[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:andRingLight:]_block_invoke_2
+ ___block_descriptor_40_e8_32o_e16_v16?0"CBRamp"8l
+ ___swift_allocate_value_buffer
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_memcpy33_8
+ ___swift_project_value_buffer
+ __block_literal_global.535
+ _associated conformance 14CoreBrightness20TableProcessingErrorO10Foundation09LocalizedE0AAs0E0
+ _get_enum_tag_for_layout_string 14CoreBrightness20TableProcessingErrorO
+ _kAutoBrightnessRingLightObservableContext
+ _kSLSBrightnessNotificationSystemWillSleep
+ _load_string_from_edt
+ _load_uint32_array_from_edt
+ _objc_msgSend$copyUsingCurveConfiguration
+ _objc_msgSend$currentMinNits
+ _objc_msgSend$getDefaultPropertyValueForOwnedKey:
+ _objc_msgSend$getPreDynamicSliderNits:
+ _objc_msgSend$getStatusInfo
+ _objc_msgSend$getTargetMinNits
+ _objc_msgSend$handleDisablementWithPeriod:
+ _objc_msgSend$handleEnablementWithMinNits:andPeriod:
+ _objc_msgSend$handleMinNitsChange:andPeriod:
+ _objc_msgSend$handleMinNitsChangeInternalFor:andPeriod:
+ _objc_msgSend$handleUserAdjustmentInNits:
+ _objc_msgSend$initWithBrightnessControl:andQueue:andCBPM:andRingLight:
+ _objc_msgSend$initWithDisplayID:
+ _objc_msgSend$initWithDisplayModule:andQueue:andRingLight:
+ _objc_msgSend$isEnabled
+ _objc_msgSend$newPowerManagement:
+ _objc_msgSend$nitsSDR
+ _objc_msgSend$rampNitsCap:length:
+ _objc_msgSend$removeObserver:forKeyPath:context:
+ _objc_msgSend$setCurrentMinNits:
+ _objc_msgSend$setState:
+ _objc_msgSend$snappingEnabled
+ _objc_msgSend$state
+ _objc_msgSend$storeCurveToPreferences:
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_enumFn_getEnumTag
+ _swift_cvw_initWithCopy
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_getErrorValue
+ _symbolic SS4name_Si8expectedSi5foundt
+ _symbolic SaySaySfGG
+ _symbolic SaySfG
+ _symbolic _____ 14CoreBrightness13TableVersion1C
+ _symbolic _____ 14CoreBrightness20TableProcessingErrorO
+ _symbolic _____ySaySfGG s23_ContiguousArrayStorageC
+ _type_layout_string 14CoreBrightness20TableProcessingErrorO
- -[BLControl newPowerManagement]
- -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:]
- -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:].cold.1
- -[CBAutoBrightnessModuleSKL initWithDisplayModule:andQueue:].cold.2
- -[CBAutoBrightnessModuleSKL storeCurveToPreferences]
- -[CBAutoBrightnessModuleSKL storeCurveToPreferences].cold.1
- -[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:]
- -[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:].cold.1
- -[CBGammaContrastPreservationPolicy rampDownLuxDeltaThresholdFor:].cold.1
- -[CBGammaContrastPreservationPolicy rampUpLuxDeltaThresholdFor:].cold.1
- GCC_except_table178
- GCC_except_table209
- GCC_except_table224
- _PROTOCOLS_CBPMPlatformMac.8
- __40-[BLControl addClientsToHIDEventManager]_block_invoke.70
- __40-[BLControl copyPropertyWithKey:client:]_block_invoke.110
- __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.142
- __41-[CBDisplayContainerSKL setupColorModule]_block_invoke.145
- __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke.98
- __44-[CBDisplayContainerSKL copyPropertyForKey:]_block_invoke_2.99
- __44-[CBDisplayContainerSKL setProperty:forKey:]_block_invoke.84
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.158
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke.160
- __47-[CBDisplayContainerSKL setupBrightnessModules]_block_invoke_2.161
- __49-[BLControl _setPropertyWithKey:property:client:]_block_invoke.116
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.526
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.526.cold.1
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.534
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.534.cold.1
- ___65-[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:]_block_invoke
- ___65-[CBDisplayModuleSKL initWithBrightnessControl:andQueue:andCBPM:]_block_invoke_2
- __block_literal_global.529
- _objc_msgSend$initWithBrightnessControl:andQueue:andCBPM:
- _objc_msgSend$newPowerManagement

```
