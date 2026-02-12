## CoreBrightness

> `/System/Library/PrivateFrameworks/CoreBrightness.framework/Versions/A/CoreBrightness`

```diff

-2079.0.40.0.0
-  __TEXT.__text: 0x1054b0
+2079.40.25.0.0
+  __TEXT.__text: 0x105fb8
   __TEXT.__auth_stubs: 0x1da0
-  __TEXT.__objc_methlist: 0x97c0
-  __TEXT.__const: 0x10f24
-  __TEXT.__gcc_except_tab: 0x1a3c
-  __TEXT.__cstring: 0xa404
-  __TEXT.__oslogstring: 0x13289
+  __TEXT.__objc_methlist: 0x9918
+  __TEXT.__const: 0x11654
+  __TEXT.__gcc_except_tab: 0x1a2c
+  __TEXT.__cstring: 0xa4a4
+  __TEXT.__oslogstring: 0x131e9
   __TEXT.__dlopen_cstrs: 0x10d
   __TEXT.__swift5_typeref: 0x3fa
   __TEXT.__constg_swiftt: 0x138

   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_proto: 0x64
   __TEXT.__swift5_types: 0x20
-  __TEXT.__unwind_info: 0x3750
+  __TEXT.__unwind_info: 0x3790
   __TEXT.__eh_frame: 0x318
-  __TEXT.__objc_classname: 0xdb0
-  __TEXT.__objc_methname: 0x11746
-  __TEXT.__objc_methtype: 0x42ed
-  __TEXT.__objc_stubs: 0xe180
-  __DATA_CONST.__got: 0x4d0
+  __TEXT.__objc_classname: 0xdd9
+  __TEXT.__objc_methname: 0x11b60
+  __TEXT.__objc_methtype: 0x4398
+  __TEXT.__objc_stubs: 0xe3e0
+  __DATA_CONST.__got: 0x4f0
   __DATA_CONST.__const: 0xe50
-  __DATA_CONST.__objc_classlist: 0x4b0
+  __DATA_CONST.__objc_classlist: 0x4c0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x128
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x42f0
+  __DATA_CONST.__objc_selrefs: 0x4398
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__objc_superrefs: 0x440
-  __DATA_CONST.__objc_arraydata: 0x6b0
+  __DATA_CONST.__objc_superrefs: 0x450
+  __DATA_CONST.__objc_arraydata: 0x740
   __AUTH_CONST.__auth_got: 0xee8
   __AUTH_CONST.__auth_ptr: 0x160
-  __AUTH_CONST.__const: 0x23d0
-  __AUTH_CONST.__cfstring: 0xbe00
-  __AUTH_CONST.__objc_const: 0x1f1e0
-  __AUTH_CONST.__objc_intobj: 0x708
+  __AUTH_CONST.__const: 0x2430
+  __AUTH_CONST.__cfstring: 0xbfa0
+  __AUTH_CONST.__objc_const: 0x1f938
+  __AUTH_CONST.__objc_intobj: 0x750
   __AUTH_CONST.__objc_floatobj: 0x130
-  __AUTH_CONST.__objc_arrayobj: 0x228
+  __AUTH_CONST.__objc_arrayobj: 0x240
   __AUTH_CONST.__objc_dictobj: 0x398
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH.__objc_data: 0x1018
+  __AUTH.__objc_data: 0x1090
   __AUTH.__data: 0xf8
-  __DATA.__objc_ivar: 0x1324
-  __DATA.__data: 0x58e58
+  __DATA.__objc_ivar: 0x1368
+  __DATA.__data: 0x58e78
   __DATA.__bss: 0xe60
   __DATA.__common: 0x18
-  __DATA_DIRTY.__objc_data: 0x1fb8
+  __DATA_DIRTY.__objc_data: 0x1fe0
   __DATA_DIRTY.__data: 0x60
   __DATA_DIRTY.__bss: 0xd0
   __DATA_DIRTY.__common: 0x8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 7E21E927-D048-3F5B-B04D-FC2039537179
-  Functions: 5445
-  Symbols:   11693
+  UUID: 70D668E2-3220-3DD9-81B7-CA02A9BA4464
+  Functions: 5469
+  Symbols:   11780
   CStrings:  0
 
Symbols:
+ +[CBAnalytics alsSelectionLuxTimeHistogram:forALSIndex:]
+ -[ALSSelectionStats calculateIndexForOrientation:placement:]
+ -[ALSSelectionStats dealloc]
+ -[ALSSelectionStats init]
+ -[ALSSelectionStats recordALSSwapWithOrientation:andPlacement:andLux:]
+ -[ALSSelectionStats recordTimeForCurrentALS]
+ -[ALSSelectionStats recordTime]
+ -[ALSSelectionStats resetStats]
+ -[ALSSelectionStats submit]
+ -[ALSSelectionStats updateStatsDisplayOff]
+ -[ALSSelectionStats updateStatsWithOrientation:andLux:andPlacement:]
+ -[ALSSelectionStats updateTimeWithOrientation:andPlacement:andLux:]
+ -[ALSSelectionStats validateOrientation:]
+ -[ALSSelectionStats validatePlacement:]
+ -[CBAppliedCompensations blrComp]
+ -[CBAppliedCompensations blrEnabled]
+ -[CBAppliedCompensations compensationFor:andMax:]
+ -[CBAppliedCompensations copyStatusInfo]
+ -[CBAppliedCompensations dealloc]
+ -[CBAppliedCompensations harmonyComp]
+ -[CBAppliedCompensations harmonyEnabled]
+ -[CBAppliedCompensations initWithRampManager:maxHarmony:maxBLR:]
+ -[CBAppliedCompensations setBlrEnabled:]
+ -[CBAppliedCompensations setHarmonyEnabled:]
+ -[CBBrightnessProxySKL brightnessNotificationSecureIndicatorOff]
+ -[CBBrightnessProxySKL brightnessNotificationSecureIndicatorOn]
+ -[CBBrightnessProxySKL brightnessSecureIndicatorActiveCount]
+ -[CBBrightnessProxySKL brightnessSecureIndicatorType]
+ GCC_except_table129
+ GCC_except_table135
+ GCC_except_table136
+ GCC_except_table143
+ GCC_except_table209
+ GCC_except_table224
+ GCC_except_table52
+ OBJC_IVAR_$_ALSSelectionStats.currentALSOrientation
+ OBJC_IVAR_$_ALSSelectionStats.currentALSPlacement
+ OBJC_IVAR_$_ALSSelectionStats.currentLux
+ OBJC_IVAR_$_ALSSelectionStats.deltas
+ OBJC_IVAR_$_ALSSelectionStats.lastEvalTime
+ OBJC_IVAR_$_ALSSelectionStats.luxTimeHistograms
+ OBJC_IVAR_$_ALSSelectionStats.nSwaps
+ OBJC_IVAR_$_ALSSelectionStats.samples
+ OBJC_IVAR_$_ALSSelectionStats.startTime
+ OBJC_IVAR_$_ALSSelectionStats.time
+ OBJC_IVAR_$_CBAppliedCompensations._blrComp
+ OBJC_IVAR_$_CBAppliedCompensations._blrEnabled
+ OBJC_IVAR_$_CBAppliedCompensations._harmonyComp
+ OBJC_IVAR_$_CBAppliedCompensations._harmonyEnabled
+ OBJC_IVAR_$_CBAppliedCompensations._maxBLR
+ OBJC_IVAR_$_CBAppliedCompensations._maxHarmony
+ OBJC_IVAR_$_CBAppliedCompensations._rampManager
+ OBJC_IVAR_$_CBBrightnessProxySKL._brightnessNotificationSecureIndicatorOff
+ OBJC_IVAR_$_CBBrightnessProxySKL._brightnessNotificationSecureIndicatorOn
+ OBJC_IVAR_$_CBBrightnessProxySKL._brightnessSecureIndicatorActiveCount
+ OBJC_IVAR_$_CBBrightnessProxySKL._brightnessSecureIndicatorType
+ OBJC_IVAR_$_CBDisplayModuleSKL._appliedCompensations
+ OBJC_IVAR_$_CBDisplayModuleiOS._appliedCompensations
+ _BLR_COMPENSATION_RAMP
+ _HARMONY_COMPENSATION_RAMP
+ _OBJC_CLASS_$_ALSSelectionStats
+ _OBJC_CLASS_$_CBAppliedCompensations
+ _OBJC_METACLASS_$_ALSSelectionStats
+ _OBJC_METACLASS_$_CBAppliedCompensations
+ __25-[CBSBIM startMonitoring]_block_invoke.59
+ __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke.21
+ __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke.27
+ __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke_2.28
+ __52-[CBDisplayModuleiOS handleDisplayBrightnessUpdate:]_block_invoke.343
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.526
+ __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.526.cold.1
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.534
+ __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.534.cold.1
+ __OBJC_$_INSTANCE_METHODS_ALSSelectionStats
+ __OBJC_$_INSTANCE_METHODS_CBAppliedCompensations
+ __OBJC_$_INSTANCE_VARIABLES_ALSSelectionStats
+ __OBJC_$_INSTANCE_VARIABLES_CBAppliedCompensations
+ __OBJC_$_PROP_LIST_CBAppliedCompensations
+ __OBJC_$_PROTOCOL_REFS_CBRampManagerI
+ __OBJC_CLASS_RO_$_ALSSelectionStats
+ __OBJC_CLASS_RO_$_CBAppliedCompensations
+ __OBJC_METACLASS_RO_$_ALSSelectionStats
+ __OBJC_METACLASS_RO_$_CBAppliedCompensations
+ __ZN14CoreBrightnessL11sbimLimits6E
+ ___40-[CBAppliedCompensations setBlrEnabled:]_block_invoke
+ ___44-[CBAppliedCompensations setHarmonyEnabled:]_block_invoke
+ ___56+[CBAnalytics alsSelectionLuxTimeHistogram:forALSIndex:]_block_invoke
+ ___56+[CBAnalytics alsSelectionLuxTimeHistogram:forALSIndex:]_block_invoke_2
+ ___68-[ALSSelectionStats updateStatsWithOrientation:andLux:andPlacement:]_block_invoke
+ ___block_descriptor_48_e8_32o_e34_v32?0Q8"NSString"16"NSNumber"24l
+ ___block_descriptor_64_e8_32o40o_e19_"NSDictionary"8?0l
+ ___swift_instantiateConcreteTypeFromMangledNameAbstractV2
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ __block_literal_global.440
+ __block_literal_global.529
+ __block_literal_global.536
+ _kCBBrightnessCapToCA
+ _kSLSBrightnessNotificationSecureIndicatorActiveCount
+ _kSLSBrightnessNotificationSecureIndicatorOff
+ _kSLSBrightnessNotificationSecureIndicatorOn
+ _kSLSBrightnessNotificationSecureIndicatorType
+ _objc_msgSend$alsSelectionLuxTimeHistogram:forALSIndex:
+ _objc_msgSend$blrComp
+ _objc_msgSend$blrEnabled
+ _objc_msgSend$brightnessNotificationSecureIndicatorOff
+ _objc_msgSend$brightnessNotificationSecureIndicatorOn
+ _objc_msgSend$brightnessSecureIndicatorActiveCount
+ _objc_msgSend$calculateIndexForOrientation:placement:
+ _objc_msgSend$compensationFor:andMax:
+ _objc_msgSend$harmonyComp
+ _objc_msgSend$harmonyEnabled
+ _objc_msgSend$initWithRampManager:maxHarmony:maxBLR:
+ _objc_msgSend$recordALSSwapWithOrientation:andPlacement:andLux:
+ _objc_msgSend$recordTime
+ _objc_msgSend$recordTimeForCurrentALS
+ _objc_msgSend$resetStats
+ _objc_msgSend$setBlrEnabled:
+ _objc_msgSend$setHarmonyEnabled:
+ _objc_msgSend$updateStatsDisplayOff
+ _objc_msgSend$updateStatsWithOrientation:andLux:andPlacement:
+ _objc_msgSend$updateTimeWithOrientation:andPlacement:andLux:
+ _objc_msgSend$validateOrientation:
+ _objc_msgSend$validatePlacement:
- -[CBALSService setEvent:].cold.1
- -[CBDisplayModuleSKL computeBrightnessCompensation]
- -[CBDisplayModuleiOS computeBrightnessCompensation]
- -[CBDisplayModuleiOS setAppliedCompensation:]
- -[CBEDR appliedCompensation]
- -[CBEDR setAppliedCompensation:]
- GCC_except_table107
- GCC_except_table132
- GCC_except_table138
- GCC_except_table139
- GCC_except_table210
- GCC_except_table225
- OBJC_IVAR_$_CBDisplayModuleSKL._blrEnabled
- OBJC_IVAR_$_CBDisplayModuleSKL._harmonyEnabled
- OBJC_IVAR_$_CBDisplayModuleiOS._appliedBLRComp
- OBJC_IVAR_$_CBDisplayModuleiOS._appliedComp
- OBJC_IVAR_$_CBDisplayModuleiOS._appliedHarmonyComp
- OBJC_IVAR_$_CBEDR._appliedCompensation
- _DEFAULT_COMPENSATION
- __25-[CBSBIM startMonitoring]_block_invoke.51
- __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke.17
- __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke.23
- __51-[CBDisplayModuleiOS initWithBacklight:andContext:]_block_invoke_2.24
- __52-[CBDisplayModuleiOS handleDisplayBrightnessUpdate:]_block_invoke.338
- __60-[CBDisplayModuleiOS handleNotificationForKey:withProperty:]_block_invoke.162
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.525
- __62-[CBDisplayModuleSKL rampSDRBrightness:withLength:properties:]_block_invoke.525.cold.1
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.533
- __65-[CBDisplayModuleSKL rampBrightnessScaler:withLength:properties:]_block_invoke.533.cold.1
- ___60-[CBDisplayModuleiOS handleNotificationForKey:withProperty:]_block_invoke
- ____ZN4AABC24_UpdateAggregateFunctionEP20__IOHIDServiceClientPNS_3ALSE_block_invoke
- ___swift_instantiateConcreteTypeFromMangledName
- ___swift_instantiateConcreteTypeFromMangledNameAbstract
- __block_literal_global.422
- __block_literal_global.518
- __block_literal_global.528
- __block_literal_global.85
- _objc_msgSend$brightnessNotificationPowerOn
- _objc_msgSend$computeBrightnessCompensation
- _objc_msgSend$setAppliedCompensation:

```
