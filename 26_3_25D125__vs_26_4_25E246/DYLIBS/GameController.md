## GameController

> `/System/iOSSupport/System/Library/Frameworks/GameController.framework/Versions/A/GameController`

```diff

-13.3.1.0.0
-  __TEXT.__text: 0x105148
-  __TEXT.__auth_stubs: 0x1c20
+13.4.9.0.0
+  __TEXT.__text: 0x10824c
+  __TEXT.__auth_stubs: 0x1bf0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__objc_methlist: 0xfecc
-  __TEXT.__const: 0x3d54
-  __TEXT.__cstring: 0xa309
-  __TEXT.__gcc_except_tab: 0x5808
-  __TEXT.__oslogstring: 0x9608
-  __TEXT.__swift5_typeref: 0x574
+  __TEXT.__objc_methlist: 0xfa1c
+  __TEXT.__const: 0x1c44
+  __TEXT.__gcc_except_tab: 0x5724
+  __TEXT.__cstring: 0x9ed4
+  __TEXT.__oslogstring: 0x95d8
+  __TEXT.__swift5_typeref: 0x57c
   __TEXT.__swift5_reflstr: 0x22f
   __TEXT.__swift5_assocty: 0x2c8
   __TEXT.__constg_swiftt: 0x55c

   __TEXT.__swift5_types: 0x60
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_capture: 0xc4
-  __TEXT.__unwind_info: 0x5340
-  __TEXT.__eh_frame: 0xf8
-  __TEXT.__objc_classname: 0x4171
-  __TEXT.__objc_methname: 0x190b5
-  __TEXT.__objc_methtype: 0x7b64
-  __TEXT.__objc_stubs: 0xf400
-  __DATA_CONST.__got: 0xb90
-  __DATA_CONST.__const: 0x2d48
-  __DATA_CONST.__objc_classlist: 0x990
-  __DATA_CONST.__objc_catlist: 0xb8
-  __DATA_CONST.__objc_protolist: 0x7d8
+  __TEXT.__unwind_info: 0x5488
+  __TEXT.__eh_frame: 0x40
+  __TEXT.__objc_classname: 0x3ff3
+  __TEXT.__objc_methname: 0x18dbc
+  __TEXT.__objc_methtype: 0x75bd
+  __TEXT.__objc_stubs: 0xf340
+  __DATA_CONST.__got: 0xb70
+  __DATA_CONST.__const: 0x2d50
+  __DATA_CONST.__objc_classlist: 0x970
+  __DATA_CONST.__objc_catlist: 0xc0
+  __DATA_CONST.__objc_protolist: 0x770
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x52e0
-  __DATA_CONST.__objc_protorefs: 0x4e8
-  __DATA_CONST.__objc_superrefs: 0x8c8
+  __DATA_CONST.__objc_selrefs: 0x51f0
+  __DATA_CONST.__objc_protorefs: 0x460
+  __DATA_CONST.__objc_superrefs: 0x8b0
   __DATA_CONST.__objc_arraydata: 0x570
-  __AUTH_CONST.__auth_got: 0xe28
+  __AUTH_CONST.__auth_got: 0xe10
   __AUTH_CONST.__auth_ptr: 0x298
-  __AUTH_CONST.__const: 0x1f98
-  __AUTH_CONST.__cfstring: 0xb8a0
-  __AUTH_CONST.__objc_const: 0x492c0
+  __AUTH_CONST.__const: 0x1f38
+  __AUTH_CONST.__cfstring: 0xb680
+  __AUTH_CONST.__objc_const: 0x48400
   __AUTH_CONST.__objc_intobj: 0x14a0
   __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH.__objc_data: 0x4b60
+  __AUTH.__objc_data: 0x4a20
   __AUTH.__data: 0xe0
-  __DATA.__objc_ivar: 0x17b8
-  __DATA.__data: 0x5da0
+  __DATA.__objc_ivar: 0x1754
+  __DATA.__data: 0x5880
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x1f00
+  __DATA.__bss: 0x1f10
   __DATA.__common: 0x78
   __DATA_DIRTY.__objc_data: 0x15e0
   __DATA_DIRTY.__data: 0x10
-  __DATA_DIRTY.__bss: 0x218
+  __DATA_DIRTY.__bss: 0x210
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices
   - /System/Library/PrivateFrameworks/GameControllerFoundation.framework/Versions/A/GameControllerFoundation
+  - /System/Library/PrivateFrameworks/GameControllerIO.framework/Versions/A/GameControllerIO
   - /System/Library/PrivateFrameworks/GameControllerSettings.framework/Versions/A/GameControllerSettings
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  UUID: 19C3A2A4-F569-30DA-BB45-9ECB0DCDAAF2
-  Functions: 7367
-  Symbols:   19934
+  UUID: 8850DC1D-37F1-329B-B6E3-545E80E15967
+  Functions: 7351
+  Symbols:   19842
   CStrings:  0
 
Symbols:
+ -[GCVirtualController initWithConfiguration:].cold.3
+ -[GCVirtualController initWithConfiguration:].cold.4
+ -[_GCDefaultLogicalDevice updateForNewActiveClient]
+ -[_GCGamepadEventImpl leftSideButton]
+ -[_GCGamepadEventImpl rightSideButton]
+ -[_GCGamepadEventImpl setLeftSideButton:]
+ -[_GCGamepadEventImpl setRightSideButton:]
+ -[_GCHapticEvent(Private) evaluateDeviceNoteParams:]
+ -[_GCHapticEvent(Private) initWithSyntheticCommand:]
+ -[_GCHapticEvent(Private) valueForNoteParam:inParameters:]
+ GCC_except_table43
+ OBJC_IVAR_$__GCDevicePhysicalInputComponent._cached_collectionEventBufferCount
+ _$s10Foundation4UUIDVSgMR
+ _$s10Foundation4UUIDVSgMd
+ _$s10Foundation4UUIDVSgWOb
+ _$s10Foundation4UUIDVSgWOhTm
+ _$s14GameController19GCButtonElementNameV14leftSideButtonACvau
+ _$s14GameController19GCButtonElementNameV14leftSideButtonACvgZ
+ _$s14GameController19GCButtonElementNameV14leftSideButtonACvpZ
+ _$s14GameController19GCButtonElementNameV14leftSideButtonACvpZMV
+ _$s14GameController19GCButtonElementNameV14leftSideButton_WZ
+ _$s14GameController19GCButtonElementNameV14leftSideButton_Wz
+ _$s14GameController19GCButtonElementNameV15rightSideButtonACvau
+ _$s14GameController19GCButtonElementNameV15rightSideButtonACvgZ
+ _$s14GameController19GCButtonElementNameV15rightSideButtonACvpZ
+ _$s14GameController19GCButtonElementNameV15rightSideButtonACvpZMV
+ _$s14GameController19GCButtonElementNameV15rightSideButton_WZ
+ _$s14GameController19GCButtonElementNameV15rightSideButton_Wz
+ _$sSD8_VariantV11removeValue6forKeyq_Sgx_tFSS_10Foundation4UUIDVTg5
+ _$sSa20_reserveCapacityImpl07minimumB013growForAppendySi_SbtFSo13GCSControllerC_Tg5
+ _$ss10_HashTableV12previousHole6beforeAB6BucketVAF_tF
+ _$ss11_StringGutsV16_foreignCopyUTF84intoSiSgSrys5UInt8VG_tF
+ _$ss17_NativeDictionaryV7_delete2atys10_HashTableV6BucketV_tFSS_10Foundation4UUIDVTg5
+ _GCInputLeftSideButton
+ _GCInputProgrammableButton1
+ _GCInputProgrammableButton2
+ _GCInputProgrammableButton3
+ _GCInputProgrammableButton4
+ _GCInputProgrammableButton5
+ _GCInputRightSideButton
+ _OUTLINED_FUNCTION_57
+ _OUTLINED_FUNCTION_58
+ _OUTLINED_FUNCTION_59
+ _OUTLINED_FUNCTION_60
+ _OUTLINED_FUNCTION_61
+ _OUTLINED_FUNCTION_62
+ _OUTLINED_FUNCTION_63
+ _OUTLINED_FUNCTION_64
+ _ZN18SharableMemoryBase14AllocNonSharedEm.cold.1
+ __OBJC_$_CATEGORY_INSTANCE_METHODS__GCHapticEvent_$_Private
+ __OBJC_$_CATEGORY__GCHapticEvent_$_Private
+ ___block_descriptor_48_e8_32w_e23_v16?0^{__IOHIDEvent=}8lw32l8
+ ___block_descriptor_56_e8_32s40w_e23_v16?0^{__IOHIDEvent=}8lw40l8s32l8
+ __block_literal_global.252
+ __block_literal_global.50
+ __swift_dead_method_stub
+ _objc_msgSend$addObserverForName:object:queue:usingBlock:
+ _objc_msgSend$changedElements
+ _objc_msgSend$controllerToProfileMappings
+ _objc_msgSend$current
+ _objc_msgSend$defaultIdentifier
+ _objc_msgSend$defaultProfile
+ _objc_msgSend$defaultProfileUUID
+ _objc_msgSend$gcsController_initWithController:
+ _objc_msgSend$initWithBundleIdentifier:allowPlaceholder:error:
+ _objc_msgSend$initWithBundleIdentifier:title:controllerToProfileMappings:controllerToCompatibilityModeMappings:
+ _objc_msgSend$initWithJSONObject:
+ _objc_msgSend$jsonObject
+ _objc_msgSend$localizedNameWithPreferredLocalizations:
+ _objc_msgSend$setStartTime:
+ _objc_msgSend$stringForKey:
+ _swift_arrayInitWithTakeBackToFront
+ _swift_arrayInitWithTakeFrontToBack
+ _symbolic _____Sg 10Foundation4UUIDV
+ block_copy_helper.16
+ block_copy_helper.22
+ block_copy_helper.31
+ block_copy_helper.37
+ block_copy_helper.43
+ block_copy_helper.49
+ block_copy_helper.55
+ block_copy_helper.61
+ block_copy_helper.67
+ block_descriptor.18
+ block_descriptor.24
+ block_descriptor.33
+ block_descriptor.39
+ block_descriptor.45
+ block_descriptor.51
+ block_descriptor.57
+ block_descriptor.63
+ block_descriptor.69
+ block_destroy_helper.17
+ block_destroy_helper.23
+ block_destroy_helper.32
+ block_destroy_helper.38
+ block_destroy_helper.44
+ block_destroy_helper.50
+ block_destroy_helper.56
+ block_destroy_helper.62
+ block_destroy_helper.68
+ objectdestroy.14Tm
- +[GCHapticMotor supportsSecureCoding]
- +[_GCHapticEvent(NSSecureCoding) supportsSecureCoding]
- +[_GCXRComponent componentWithPhysicalInputProfile:]
- -[GCControllerTouchpad setValueForXAxis:yAxis:touchDown:buttonValue:].cold.1
- -[GCHapticMotor .cxx_destruct]
- -[GCHapticMotor amplitude]
- -[GCHapticMotor applyValuesFrom:]
- -[GCHapticMotor copyWithZone:]
- -[GCHapticMotor description]
- -[GCHapticMotor drainQueuedTransients]
- -[GCHapticMotor encodeWithCoder:]
- -[GCHapticMotor enqueueHapticTransientEvent:]
- -[GCHapticMotor features]
- -[GCHapticMotor frequency]
- -[GCHapticMotor index]
- -[GCHapticMotor initWithCoder:]
- -[GCHapticMotor initWithIndex:]
- -[GCHapticMotor initWithIndex:name:]
- -[GCHapticMotor initWithIndex:name:features:]
- -[GCHapticMotor initWithIndex:name:features:frequency:amplitude:]
- -[GCHapticMotor init]
- -[GCHapticMotor name]
- -[GCHapticMotor queuedTransients]
- -[GCHapticMotor setAmplitude:]
- -[GCHapticMotor setFrequency:]
- -[GCHapticMotor setQueuedTransients:]
- -[GCPhysicalInputProfile capture].cold.1
- -[GCPhysicalInputProfile capture].cold.2
- -[GCPhysicalInputProfile setStateFromPhysicalInput:].cold.1
- -[_GCHandSkeleton .cxx_destruct]
- -[_GCHandSkeleton _boneDataWithMotionRange:curlAmts:]
- -[_GCHandSkeleton _boneDataWithMotionRangeDq:curlAmts:]
- -[_GCHandSkeleton _convertToModelSpaceUsingDQs:]
- -[_GCHandSkeleton _convertToModelSpaceUsingMatrices:]
- -[_GCHandSkeleton _setInterpolationMethod:]
- -[_GCHandSkeleton boneDataWithTransformSpace:motionRange:]
- -[_GCHandSkeleton boneDataWithTransformSpace:referencePose:]
- -[_GCHandSkeleton boneDataWithTransformSpace:referencePose:].cold.1
- -[_GCHandSkeleton fingerPositionsChangedForCurlAmts:]
- -[_GCHandSkeleton getFingerCurlAmt:boneType:]
- -[_GCHandSkeleton initWithBoneData:profile:handedness:]
- -[_GCHandSkeleton rightHand]
- -[_GCHapticEvent description]
- -[_GCHapticEvent evaluateDeviceNoteParams:]
- -[_GCHapticEvent identifier]
- -[_GCHapticEvent initWithSyntheticCommand:]
- -[_GCHapticEvent intensity]
- -[_GCHapticEvent setIdentifier:]
- -[_GCHapticEvent setIntensity:]
- -[_GCHapticEvent setSharpness:]
- -[_GCHapticEvent setStartTime:]
- -[_GCHapticEvent setStopped:]
- -[_GCHapticEvent setTransientBeganAsContinuousEvent:]
- -[_GCHapticEvent setType:]
- -[_GCHapticEvent sharpness]
- -[_GCHapticEvent startTime]
- -[_GCHapticEvent stopped]
- -[_GCHapticEvent transientBeganAsContinuousEvent]
- -[_GCHapticEvent type]
- -[_GCHapticEvent valueForNoteParam:inParameters:]
- -[_GCHapticEvent(NSSecureCoding) encodeWithCoder:]
- -[_GCHapticEvent(NSSecureCoding) initWithCoder:]
- -[_GCPhysicalInputFilteredElementCollection _filteredElements].cold.1
- -[_GCXRComponent .cxx_destruct]
- -[_GCXRComponent handSkeletons]
- -[_GCXRComponent identifier]
- -[_GCXRComponent initWithIdentifier:]
- -[_GCXRComponent setController:]
- -[_GCXRComponent setHandSkeletons:]
- -[_GCXRComponent setIdentifier:]
- -[_GCXRComponent updateSkeletons]
- OBJC_IVAR_$_GCHapticMotor._amplitude
- OBJC_IVAR_$_GCHapticMotor._features
- OBJC_IVAR_$_GCHapticMotor._frequency
- OBJC_IVAR_$_GCHapticMotor._index
- OBJC_IVAR_$_GCHapticMotor._name
- OBJC_IVAR_$_GCHapticMotor._queuedTransients
- OBJC_IVAR_$__GCHandSkeleton._boneData
- OBJC_IVAR_$__GCHandSkeleton._handedness
- OBJC_IVAR_$__GCHandSkeleton._interpolationMethod
- OBJC_IVAR_$__GCHandSkeleton._lastFingerPositions
- OBJC_IVAR_$__GCHandSkeleton._physicalInput
- OBJC_IVAR_$__GCHandSkeleton.referenceDQs
- OBJC_IVAR_$__GCHandSkeleton.referenceSkeletons
- OBJC_IVAR_$__GCHapticEvent._identifier
- OBJC_IVAR_$__GCHapticEvent._intensity
- OBJC_IVAR_$__GCHapticEvent._sharpness
- OBJC_IVAR_$__GCHapticEvent._startTime
- OBJC_IVAR_$__GCHapticEvent._stopped
- OBJC_IVAR_$__GCHapticEvent._transientBeganAsContinuousEvent
- OBJC_IVAR_$__GCHapticEvent._type
- OBJC_IVAR_$__GCXRComponent._controller
- OBJC_IVAR_$__GCXRComponent._handSkeletons
- OBJC_IVAR_$__GCXRComponent._identifier
- OBJC_IVAR_$__GCXRComponent._leftHandSkeleton
- OBJC_IVAR_$__GCXRComponent._physicalInput
- OBJC_IVAR_$__GCXRComponent._rightHandSkeleton
- SetupVirtualGameControllerIfForced.cold.1
- SetupVirtualGameControllerIfForced.onceToken
- VirtualControllerBundle.cold.1
- VirtualControllerBundle.cold.2
- VirtualControllerBundle.cold.3
- _$s14GameController22GCOverlaySettingsStoreC8profilesSaySo10GCSProfileCGvpfiTm
- _$sSTsE8contains5whereS2b7ElementQzKXE_tKFSaySSG_Tg5
- _$sSTsSQ7ElementRpzrlE8containsySbABFSbABXEfU_SaySSG_TG5TA
- _$sSo26GCDevicePhysicalInputStateP14GameControllerE8elementsAC010GCPhysicalC17ElementCollectionVySo0hcI0_pGvgTm
- _$sSo7GCSGameC14GameControllerE13profileExists3for4withSbSo13GCSControllerC_AC22GCOverlaySettingsStoreCtFSbSo10GCSProfileCXEfU_TA
- _$sSo7GCSGameC14GameControllerE7profile3for4withSo10GCSProfileCSo13GCSControllerC_AC22GCOverlaySettingsStoreCtFSbAHXEfU_TA
- _$sSo7GCSGameC14GameControllerE7profile3for4withSo10GCSProfileCSo13GCSControllerC_AC22GCOverlaySettingsStoreCtFSbAHXEfU_Tm
- _$ss11_StringGutsV8copyUTF84intoSiSgSrys5UInt8VG_tF
- _$ss14_ArrayProtocolPsE6filterySay7ElementQzGSbAEKXEKFSaySo10GCSProfileCG_Tg5
- _$sypSgWOhTm
- _GCAdaptiveTriggersServiceClientInterface
- _GCAdaptiveTriggersServiceServerInterface
- _GCBatteryServiceClientInterface
- _GCBatteryServiceServerInterface
- _GCGameIntentServiceClientInterface
- _GCGameIntentServiceServerInterface
- _GCGenericDeviceDriverConfigurationServiceClientInterface
- _GCGenericDeviceDriverConfigurationServiceServerInterface
- _GCHandSkeletonAny
- _GCHandSkeletonLeft
- _GCHandSkeletonRight
- _GCIdleServiceClientInterface
- _GCIdleServiceServerInterface
- _GCLightServiceClientInterface
- _GCLightServiceServerInterface
- _GCMotionServiceClientInterface
- _GCMotionServiceServerInterface
- _GCNintendoJoyConFusionGestureServiceClientInterface
- _GCNintendoJoyConFusionGestureServiceServerInterface
- _GCPropertyValueHandedness
- _GCXRPropertyButtonFingerIndex
- _GCXRPropertyButtonFingerMiddle
- _GCXRPropertyButtonFingerPinky
- _GCXRPropertyButtonFingerRing
- _GCXRPropertyButtonFingerThumb
- _OBJC_CLASS_$_GCHapticMotor
- _OBJC_CLASS_$__GCHandSkeleton
- _OBJC_CLASS_$__GCXRComponent
- _OBJC_METACLASS_$_GCHapticMotor
- _OBJC_METACLASS_$__GCHandSkeleton
- _OBJC_METACLASS_$__GCHapticEvent
- _OBJC_METACLASS_$__GCXRComponent
- _SetupVirtualGameControllerIfForced
- _VirtualControllerBundle
- __OBJC_$_CLASS_METHODS_GCHapticMotor
- __OBJC_$_CLASS_METHODS__GCHapticEvent(NSSecureCoding)
- __OBJC_$_CLASS_METHODS__GCXRComponent
- __OBJC_$_CLASS_PROP_LIST_GCHapticMotor
- __OBJC_$_INSTANCE_METHODS_GCHapticMotor
- __OBJC_$_INSTANCE_METHODS__GCHandSkeleton
- __OBJC_$_INSTANCE_METHODS__GCHapticEvent(NSSecureCoding)
- __OBJC_$_INSTANCE_METHODS__GCXRComponent
- __OBJC_$_INSTANCE_VARIABLES_GCHapticMotor
- __OBJC_$_INSTANCE_VARIABLES__GCHandSkeleton
- __OBJC_$_INSTANCE_VARIABLES__GCHapticEvent
- __OBJC_$_INSTANCE_VARIABLES__GCXRComponent
- __OBJC_$_PROP_LIST_GCHapticMotor
- __OBJC_$_PROP_LIST_GCXRComponent
- __OBJC_$_PROP_LIST_GCXRComponentProvider
- __OBJC_$_PROP_LIST__GCHandSkeleton
- __OBJC_$_PROP_LIST__GCHapticEvent
- __OBJC_$_PROP_LIST__GCXRComponent
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCAdaptiveTriggersServiceServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCBatteryServiceServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCGameIntentServiceServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCLightServiceServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCMotionServiceServerInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCXRComponent
- __OBJC_$_PROTOCOL_INSTANCE_METHODS_GCXRComponentProvider
- __OBJC_$_PROTOCOL_INSTANCE_METHODS__GCDriverClientInterface
- __OBJC_$_PROTOCOL_INSTANCE_METHODS__GCDriverServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCAdaptiveTriggersServiceServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCBatteryServiceServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCGameIntentServiceServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCLightServiceServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCMotionServiceServerInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCXRComponent
- __OBJC_$_PROTOCOL_METHOD_TYPES_GCXRComponentProvider
- __OBJC_$_PROTOCOL_METHOD_TYPES__GCDriverClientInterface
- __OBJC_$_PROTOCOL_METHOD_TYPES__GCDriverServerInterface
- __OBJC_$_PROTOCOL_REFS_GCXRComponent
- __OBJC_$_PROTOCOL_REFS_GCXRComponentProvider
- __OBJC_$_PROTOCOL_REFS__GCDriverClientInterface
- __OBJC_CLASS_PROTOCOLS_$_GCHapticMotor
- __OBJC_CLASS_PROTOCOLS_$__GCHapticEvent(NSSecureCoding)
- __OBJC_CLASS_PROTOCOLS_$__GCXRComponent
- __OBJC_CLASS_RO_$_GCHapticMotor
- __OBJC_CLASS_RO_$__GCHandSkeleton
- __OBJC_CLASS_RO_$__GCHapticEvent
- __OBJC_CLASS_RO_$__GCXRComponent
- __OBJC_LABEL_PROTOCOL_$_GCAdaptiveTriggersServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCBatteryServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCGameIntentServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCIdleServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCLightServiceClientInterface
- __OBJC_LABEL_PROTOCOL_$_GCLightServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCMotionServiceClientInterface
- __OBJC_LABEL_PROTOCOL_$_GCMotionServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCNintendoJoyConFusionGestureServiceServerInterface
- __OBJC_LABEL_PROTOCOL_$_GCXRComponent
- __OBJC_LABEL_PROTOCOL_$_GCXRComponentProvider
- __OBJC_LABEL_PROTOCOL_$__GCDriverClientInterface
- __OBJC_LABEL_PROTOCOL_$__GCDriverServerInterface
- __OBJC_METACLASS_RO_$_GCHapticMotor
- __OBJC_METACLASS_RO_$__GCHandSkeleton
- __OBJC_METACLASS_RO_$__GCHapticEvent
- __OBJC_METACLASS_RO_$__GCXRComponent
- __OBJC_PROTOCOL_$_GCAdaptiveTriggersServiceServerInterface
- __OBJC_PROTOCOL_$_GCBatteryServiceServerInterface
- __OBJC_PROTOCOL_$_GCGameIntentServiceServerInterface
- __OBJC_PROTOCOL_$_GCIdleServiceServerInterface
- __OBJC_PROTOCOL_$_GCLightServiceClientInterface
- __OBJC_PROTOCOL_$_GCLightServiceServerInterface
- __OBJC_PROTOCOL_$_GCMotionServiceClientInterface
- __OBJC_PROTOCOL_$_GCMotionServiceServerInterface
- __OBJC_PROTOCOL_$_GCNintendoJoyConFusionGestureServiceServerInterface
- __OBJC_PROTOCOL_$_GCXRComponent
- __OBJC_PROTOCOL_$_GCXRComponentProvider
- __OBJC_PROTOCOL_$__GCDriverClientInterface
- __OBJC_PROTOCOL_$__GCDriverServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCAdaptiveTriggersServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCAdaptiveTriggersServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCBatteryServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCBatteryServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCGameIntentServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCGameIntentServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCIdleServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCIdleServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCLightServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCLightServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCMotionServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCMotionServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCNintendoJoyConFusionGestureServiceClientInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCNintendoJoyConFusionGestureServiceServerInterface
- __OBJC_PROTOCOL_REFERENCE_$_GCXRComponentProvider
- __OBJC_PROTOCOL_REFERENCE_$__GCDriverClientInterface
- __OBJC_PROTOCOL_REFERENCE_$__GCDriverServerInterface
- __PromotedConst
- ___SetupVirtualGameControllerIfForced_block_invoke
- ___block_descriptor_56_e8_32s_e23_v16?0^{__IOHIDEvent=}8ls32l8u48l8
- ___getGCHIDLogger_block_invoke
- ___isPartnerSupportEnabled_block_invoke
- ___sincosf_stret
- __block_literal_global.253
- __block_literal_global.51
- __block_literal_global.59
- __swift_FORCE_LOAD_$_swiftMetal_$_GameController
- __swift_FORCE_LOAD_$_swiftQuartzCore_$_GameController
- _acosf
- _dqAdd
- _dqConjugate
- _dqDLB
- _dqGetMatrix
- _dqGetRotation
- _dqGetTranslation
- _dqIdentity
- _dqMakeDualQuaternion
- _dqMul
- _dqMulConst
- _dqNormalize
- _dqScLERP
- _gcHIDLogger
- _getGCHIDLogger
- _hexStringFromByteArray
- _isPartnerSupportEnabled
- _kBoneTypes
- _kGCBoneDataClosedFistBindingLeft
- _kGCBoneDataClosedFistBindingRight
- _kGCBoneDataClosedFistLeft
- _kGCBoneDataClosedFistRight
- _kGCBoneDataRestingBindLeft
- _kGCBoneDataRestingBindRight
- _kGCBoneDataRestingLeft
- _kGCBoneDataRestingRight
- _kLeftSkeletons
- _kRightSkeletons
- _malloc
- _matrix_identity_float4x4
- _objc_msgSend$_boneDataWithMotionRange:curlAmts:
- _objc_msgSend$_boneDataWithMotionRangeDq:curlAmts:
- _objc_msgSend$_convertToModelSpaceUsingDQs:
- _objc_msgSend$_stateTableForSlot:
- _objc_msgSend$amplitude
- _objc_msgSend$componentWithPhysicalInputProfile:
- _objc_msgSend$features
- _objc_msgSend$fingerPositionsChangedForCurlAmts:
- _objc_msgSend$forceVirtualController
- _objc_msgSend$getFingerCurlAmt:boneType:
- _objc_msgSend$handedness
- _objc_msgSend$initWithBoneData:profile:handedness:
- _objc_msgSend$initWithIndex:
- _objc_msgSend$initWithIndex:name:features:
- _objc_msgSend$initWithIndex:name:features:frequency:amplitude:
- _objc_msgSend$setAmplitude:
- _objc_msgSend$setFrequency:
- _objc_msgSend$stringWithCapacity:
- _objc_msgSend$stringWithString:
- _objc_msgSend$updateSkeletons
- _objc_msgSend$uppercaseString
- _objc_retain_x5
- _parentIndices
- _publishCustomController.cold.1
- _setGCHIDLoggerCategory
- _sinf
- block_copy_helper.21
- block_copy_helper.27
- block_copy_helper.33
- block_copy_helper.39
- block_copy_helper.45
- block_copy_helper.51
- block_copy_helper.57
- block_copy_helper.63
- block_copy_helper.69
- block_descriptor.23
- block_descriptor.29
- block_descriptor.35
- block_descriptor.41
- block_descriptor.47
- block_descriptor.53
- block_descriptor.59
- block_descriptor.65
- block_descriptor.71
- block_destroy_helper.22
- block_destroy_helper.28
- block_destroy_helper.34
- block_destroy_helper.40
- block_destroy_helper.46
- block_destroy_helper.52
- block_destroy_helper.58
- block_destroy_helper.64
- block_destroy_helper.70
- dqDLB.cold.1
- dqGetMatrix.cold.1
- dqNormalize.cold.1
- getGCHIDLogger.cold.1
- getGCHIDLogger.onceToken
- isPartnerSupportEnabled._partnerSupportEnabled
- isPartnerSupportEnabled.cold.1
- isPartnerSupportEnabled.onceToken
- objectdestroy.19Tm

```
