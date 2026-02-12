## AVFCapture

> `/System/Library/PrivateFrameworks/AVFCapture.framework/Versions/A/AVFCapture`

```diff

-664.6.4.0.0
-  __TEXT.__text: 0x191e10
-  __TEXT.__auth_stubs: 0x25f0
-  __TEXT.__objc_methlist: 0x15a4c
-  __TEXT.__cstring: 0x29d50
-  __TEXT.__const: 0x1080
-  __TEXT.__gcc_except_tab: 0x2d6c
+664.40.19.0.0
+  __TEXT.__text: 0x1941a8
+  __TEXT.__auth_stubs: 0x28a0
+  __TEXT.__objc_methlist: 0x15aa4
+  __TEXT.__cstring: 0x2a0a9
+  __TEXT.__const: 0x1272
+  __TEXT.__gcc_except_tab: 0x2d78
   __TEXT.__oslogstring: 0xcbe7
   __TEXT.__dlopen_cstrs: 0x1d1
   __TEXT.__ustring: 0x112
-  __TEXT.__unwind_info: 0x64b0
-  __TEXT.__objc_classname: 0x2877
-  __TEXT.__objc_methname: 0x30ee1
-  __TEXT.__objc_methtype: 0x506a
-  __TEXT.__objc_stubs: 0x1ad40
-  __DATA_CONST.__got: 0x2a20
-  __DATA_CONST.__const: 0x1508
-  __DATA_CONST.__objc_classlist: 0x8f0
+  __TEXT.__swift5_typeref: 0xf7
+  __TEXT.__swift5_proto: 0x4
+  __TEXT.__swift5_capture: 0x60
+  __TEXT.__constg_swiftt: 0x64
+  __TEXT.__swift5_reflstr: 0x24
+  __TEXT.__swift5_fieldmd: 0x50
+  __TEXT.__swift5_types: 0x8
+  __TEXT.__unwind_info: 0x6558
+  __TEXT.__objc_classname: 0x2872
+  __TEXT.__objc_methname: 0x30fbb
+  __TEXT.__objc_methtype: 0x509e
+  __TEXT.__objc_stubs: 0x1ade0
+  __DATA_CONST.__got: 0x2a40
+  __DATA_CONST.__const: 0x1598
+  __DATA_CONST.__objc_classlist: 0x8f8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8838
+  __DATA_CONST.__objc_selrefs: 0x8860
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x750
   __DATA_CONST.__objc_arraydata: 0x2a8
-  __AUTH_CONST.__auth_got: 0x1308
-  __AUTH_CONST.__auth_ptr: 0x8
-  __AUTH_CONST.__const: 0x2d90
-  __AUTH_CONST.__cfstring: 0x14c60
-  __AUTH_CONST.__objc_const: 0x224a0
+  __AUTH_CONST.__auth_got: 0x1460
+  __AUTH_CONST.__auth_ptr: 0x38
+  __AUTH_CONST.__const: 0x2f00
+  __AUTH_CONST.__cfstring: 0x14dc0
+  __AUTH_CONST.__objc_const: 0x22550
   __AUTH_CONST.__objc_intobj: 0xa50
   __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_floatobj: 0x10
-  __AUTH.__objc_data: 0x2530
-  __DATA.__objc_ivar: 0x22ec
-  __DATA.__data: 0xf30
-  __DATA.__bss: 0x888
+  __AUTH.__objc_data: 0x25a0
+  __AUTH.__data: 0x28
+  __DATA.__objc_ivar: 0x22f4
+  __DATA.__data: 0xf70
+  __DATA.__bss: 0x9d0
   __DATA.__common: 0x1a0
   __DATA_DIRTY.__objc_data: 0x3430
   __DATA_DIRTY.__bss: 0x6d8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  UUID: 2661F6CF-2467-380D-A4C5-3AFE0D99DB95
-  Functions: 9545
-  Symbols:   21210
+  - /usr/lib/swift/libswiftCore.dylib
+  - /usr/lib/swift/libswiftCoreAudio.dylib
+  - /usr/lib/swift/libswiftCoreFoundation.dylib
+  - /usr/lib/swift/libswiftCoreImage.dylib
+  - /usr/lib/swift/libswiftCoreMIDI.dylib
+  - /usr/lib/swift/libswiftCoreMedia.dylib
+  - /usr/lib/swift/libswiftDispatch.dylib
+  - /usr/lib/swift/libswiftIOKit.dylib
+  - /usr/lib/swift/libswiftMetal.dylib
+  - /usr/lib/swift/libswiftObjectiveC.dylib
+  - /usr/lib/swift/libswiftObservation.dylib
+  - /usr/lib/swift/libswiftQuartzCore.dylib
+  - /usr/lib/swift/libswiftUniformTypeIdentifiers.dylib
+  - /usr/lib/swift/libswiftXPC.dylib
+  - /usr/lib/swift/libswift_Builtin_float.dylib
+  - /usr/lib/swift/libswiftos.dylib
+  - /usr/lib/swift/libswiftsimd.dylib
+  UUID: 3C4B4E8B-3D79-3C87-832A-45FA66EAC0DC
+  Functions: 9607
+  Symbols:   21325
   CStrings:  0
 
Symbols:
+ +[AVCaptureDevice _setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:]
+ +[AVCaptureDevice setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:].cold.1
+ -[AVCaptureAudioFileOutput recordingInProgress]
+ -[AVCaptureMovieFileOutput recordingInProgress]
+ -[AVCaptureSession _validateProResRawVideoConfiguration:]
+ -[AVCaptureVideoPreviewLayer _updatePreferredDynamicRangeForFirstPreviewFrameDisplayed:].cold.1
+ -[AVControlCenterModuleState effectIntensityDefaultForVideoEffect:]
+ -[AVControlCenterModuleState effectIntensityForVideoEffect:]
+ -[AVControlCenterModuleState effectIntensityRangeForVideoEffect:]
+ GCC_except_table100
+ GCC_except_table104
+ GCC_except_table126
+ GCC_except_table156
+ GCC_except_table158
+ GCC_except_table162
+ GCC_except_table167
+ GCC_except_table169
+ GCC_except_table178
+ GCC_except_table180
+ GCC_except_table182
+ GCC_except_table37
+ GCC_except_table547
+ GCC_except_table553
+ GCC_except_table558
+ GCC_except_table566
+ GCC_except_table573
+ GCC_except_table583
+ GCC_except_table597
+ GCC_except_table611
+ GCC_except_table622
+ GCC_except_table632
+ GCC_except_table646
+ GCC_except_table662
+ GCC_except_table681
+ GCC_except_table702
+ GCC_except_table705
+ GCC_except_table733
+ GCC_except_table737
+ GCC_except_table739
+ GCC_except_table767
+ GCC_except_table779
+ GCC_except_table781
+ GCC_except_table783
+ GCC_except_table789
+ GCC_except_table793
+ GCC_except_table836
+ GCC_except_table845
+ GCC_except_table927
+ GCC_except_table935
+ GCC_except_table943
+ OBJC_IVAR_$_AVCaptureSmartFramingMonitor._observationRegistrar
+ OBJC_IVAR_$_AVCaptureVideoPreviewLayerInternal.requestedPreferredDynamicRangeHigh
+ _AVCaptureClientApplicationIdentifierBiometricKitD
+ _AVCaptureDeviceFollowingExternalSyncDeviceChangedContext
+ _AVCaptureDeviceVFREnabledChangedContext
+ _AVCaptureDeviceVideoFrameDurationLockedChangedContext
+ _AVGQCaptureProResRawVDORotationAndMirroringSupported
+ _OBJC_CLASS_$_AVCaptureSmartFramingMonitorObservationRegistrar
+ _OBJC_METACLASS_$_AVCaptureSmartFramingMonitorObservationRegistrar
+ __110-[AVCaptureFigVideoDevice setPrimaryConstituentDeviceSwitchingBehavior:restrictedSwitchingBehaviorConditions:]_block_invoke.762
+ __40-[AVCaptureFigVideoDevice setFocusMode:]_block_invoke.450
+ __41-[AVCaptureFigVideoDevice _setConnected:]_block_invoke.435
+ __42-[AVCaptureFigVideoDevice _setTorchLevel:]_block_invoke.608
+ __43-[AVCaptureFigVideoDevice setExposureMode:]_block_invoke.510
+ __50-[AVCaptureFigVideoDevice setFocusRectOfInterest:]_block_invoke.475
+ __51-[AVCaptureFigVideoDevice setFocusPointOfInterest:]_block_invoke.458
+ __54-[AVCaptureFigVideoDevice setExposurePointOfInterest:]_block_invoke.537
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.814
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.815
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.827
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.840
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.840.cold.1
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.849
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.850
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.858
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.861
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.887
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.901
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.819
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.828
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.842
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.851
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.862
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.888
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.902
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.820
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.829
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.846
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.869
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.889
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.903
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.833
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.847
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.873
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.890
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.907
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.834
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.848
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.874
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.894
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.835
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.878
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.895
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_7.836
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_7.879
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_8.837
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_8.880
+ __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_9.881
+ __56-[AVCaptureFigVideoDevice _setDepthDataDeliveryEnabled:]_block_invoke.732
+ __64-[AVCaptureDeviceInput setCameraCalibrationDataDeliveryEnabled:]_block_invoke.192
+ __67-[AVCaptureFigVideoDevice _setActiveVideoMinFrameDurationInternal:]_block_invoke.369
+ __67-[AVCaptureFigVideoDevice setDynamicAspectRatio:completionHandler:]_block_invoke.915
+ __67-[AVCaptureFigVideoDevice setExposureTargetBias:completionHandler:]_block_invoke.530
+ __70-[AVCaptureFigVideoDevice setActiveLockedVideoFrameDuration:forOwner:]_block_invoke.349
+ __72-[AVCaptureFigVideoDevice chromaticityValuesForDeviceWhiteBalanceGains:]_block_invoke.594
+ __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke.794
+ __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke.807
+ __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke_2.808
+ __80-[AVCaptureFigVideoDevice setFocusModeLockedWithLensPosition:completionHandler:]_block_invoke.495
+ __81-[AVCaptureFigVideoDevice setCameraLensSmudgeDetectionEnabled:detectionInterval:]_block_invoke.926
+ __83-[AVCaptureFigVideoDevice setExposureModeCustomWithDuration:ISO:completionHandler:]_block_invoke.525
+ __88-[AVCaptureFigVideoDevice _rampToVideoZoomFactor:withRate:duration:rampType:rampTuning:]_block_invoke.662
+ __95-[AVCaptureFigVideoDevice _setActiveVideoMaxFrameDurationInternal:isSettingExposureModeCustom:]_block_invoke.383
+ __98-[AVCaptureFigVideoDevice setWhiteBalanceModeLockedWithDeviceWhiteBalanceGains:completionHandler:]_block_invoke.590
+ __DATA_AVCaptureSmartFramingMonitorObservationRegistrar
+ __INSTANCE_METHODS_AVCaptureSmartFramingMonitorObservationRegistrar
+ __IVARS_AVCaptureSmartFramingMonitorObservationRegistrar
+ __METACLASS_DATA_AVCaptureSmartFramingMonitorObservationRegistrar
+ ___87+[AVCaptureDevice setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:]_block_invoke
+ ___87+[AVCaptureDevice setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:]_block_invoke_2
+ ___88-[AVCaptureFigVideoDevice _rampToVideoZoomFactor:withRate:duration:rampType:rampTuning:]_block_invoke_4
+ ___swift_allocate_boxed_opaque_existential_0
+ ___swift_destroy_boxed_opaque_existential_0
+ ___swift_instantiateConcreteTypeFromMangledNameV2
+ ___swift_instantiateGenericMetadata
+ ___swift_memcpy32_8
+ ___swift_memcpy48_8
+ ___swift_project_boxed_opaque_existential_0
+ ___swift_reflection_version
+ ___unnamed_2
+ __block_literal_global.1407
+ __block_literal_global.152
+ __block_literal_global.1796
+ __block_literal_global.194
+ __block_literal_global.330
+ __block_literal_global.561
+ __block_literal_global.596
+ __block_literal_global.871
+ __block_literal_global.874
+ __swiftEmptyDictionarySingleton
+ __swift_FORCE_LOAD_$_swiftCoreAudio
+ __swift_FORCE_LOAD_$_swiftCoreAudio_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftCoreFoundation
+ __swift_FORCE_LOAD_$_swiftCoreFoundation_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftCoreImage
+ __swift_FORCE_LOAD_$_swiftCoreImage_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftCoreMIDI
+ __swift_FORCE_LOAD_$_swiftCoreMIDI_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftCoreMedia
+ __swift_FORCE_LOAD_$_swiftCoreMedia_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftDispatch
+ __swift_FORCE_LOAD_$_swiftDispatch_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftFoundation
+ __swift_FORCE_LOAD_$_swiftFoundation_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftIOKit
+ __swift_FORCE_LOAD_$_swiftIOKit_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftMetal
+ __swift_FORCE_LOAD_$_swiftMetal_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftObjectiveC
+ __swift_FORCE_LOAD_$_swiftObjectiveC_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftQuartzCore
+ __swift_FORCE_LOAD_$_swiftQuartzCore_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers
+ __swift_FORCE_LOAD_$_swiftUniformTypeIdentifiers_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftXPC
+ __swift_FORCE_LOAD_$_swiftXPC_$_AVFCapture
+ __swift_FORCE_LOAD_$_swift_Builtin_float
+ __swift_FORCE_LOAD_$_swift_Builtin_float_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftos
+ __swift_FORCE_LOAD_$_swiftos_$_AVFCapture
+ __swift_FORCE_LOAD_$_swiftsimd
+ __swift_FORCE_LOAD_$_swiftsimd_$_AVFCapture
+ _keypath_get_selector_enabledFramings
+ _keypath_get_selector_recommendedFraming
+ _keypath_get_selector_supportedFramings
+ _memmove
+ _objc_allocWithZone
+ _objc_msgSend$_setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:
+ _objc_msgSend$_validateProResRawVideoConfiguration:
+ _objc_msgSend$accessWithKey:on:
+ _objc_msgSend$didChangeValueFor:on:
+ _objc_msgSend$effectIntensityDefaultForVideoEffect:
+ _objc_msgSend$effectIntensityForVideoEffect:
+ _objc_msgSend$effectIntensityRangeForVideoEffect:
+ _objc_msgSend$recordingInProgress
+ _objc_msgSend$willChangeValueFor:on:
+ _objc_opt_self
+ _objc_retainAutoreleasedReturnValue
+ _swift_allocBox
+ _swift_allocObject
+ _swift_bridgeObjectRelease
+ _swift_bridgeObjectRetain
+ _swift_cvw_allocateGenericValueMetadataWithLayoutString
+ _swift_cvw_assignWithCopy
+ _swift_cvw_assignWithTake
+ _swift_cvw_destroy
+ _swift_cvw_initWithCopy
+ _swift_cvw_initializeBufferWithCopyOfBuffer
+ _swift_cvw_instantiateLayoutString
+ _swift_deallocObject
+ _swift_dynamicCast
+ _swift_getDynamicType
+ _swift_getGenericMetadata
+ _swift_getKeyPath
+ _swift_getObjCClassFromMetadata
+ _swift_getObjCClassMetadata
+ _swift_getTypeByMangledNameInContext2
+ _swift_getWitnessTable
+ _swift_isUniquelyReferenced_nonNull_native
+ _swift_once
+ _swift_release
+ _swift_retain
+ _swift_retain_n
+ _symbolic G0R2_
+ _symbolic G1R2_
+ _symbolic SaySo16AVCaptureFramingCG
+ _symbolic So16AVCaptureFramingCSg
+ _symbolic So28AVCaptureSmartFramingMonitorC
+ _symbolic _____ 10AVFCapture19RegistrarOperationsV
+ _symbolic _____ 10AVFCapture27ObservationRegistrarWrapperV
+ _symbolic _____Sg 11Observation0A9RegistrarV
+ _symbolic _____ySS_____ySo28AVCaptureSmartFramingMonitorCGG s18_DictionaryStorageC 10AVFCapture19RegistrarOperationsV
+ _symbolic _____ySo28AVCaptureSmartFramingMonitorCG 10AVFCapture19RegistrarOperationsV
+ _symbolic _____yxqd__G s7KeyPathC
+ _symbolic qd__
+ _symbolic x
+ _symbolic y______xtYbc 11Observation0A9RegistrarV
+ _symbolic yp
+ _type_layout_string 10AVFCapture27ObservationRegistrarWrapperV
+ _type_layout_string 11Observation10ObservableRzs8SendableRzl10AVFCapture19RegistrarOperationsVyxG
+ setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:.onceToken
+ setControlCenterVideoEffectUnavailableReasonsForVideoEffect:reasons:.sVideoEffectUnavailableReasonsUpdateQueue
- -[AVCaptureAudioFileOutput _recordingInProgress]
- -[AVCaptureFigVideoDevice .cxx_destruct]
- -[AVCaptureMovieFileOutput _recordingInProgress]
- -[AVControlCenterModuleState getEffectIntensityDefaultForVideoEffect:]
- -[AVControlCenterModuleState getEffectIntensityForVideoEffect:]
- -[AVControlCenterModuleState getEffectIntensityRangeForVideoEffect:]
- GCC_except_table102
- GCC_except_table124
- GCC_except_table139
- GCC_except_table148
- GCC_except_table150
- GCC_except_table157
- GCC_except_table159
- GCC_except_table161
- GCC_except_table168
- GCC_except_table175
- GCC_except_table179
- GCC_except_table181
- GCC_except_table546
- GCC_except_table552
- GCC_except_table557
- GCC_except_table565
- GCC_except_table572
- GCC_except_table58
- GCC_except_table582
- GCC_except_table596
- GCC_except_table610
- GCC_except_table621
- GCC_except_table631
- GCC_except_table645
- GCC_except_table661
- GCC_except_table680
- GCC_except_table701
- GCC_except_table704
- GCC_except_table732
- GCC_except_table736
- GCC_except_table738
- GCC_except_table766
- GCC_except_table778
- GCC_except_table780
- GCC_except_table782
- GCC_except_table788
- GCC_except_table792
- GCC_except_table835
- GCC_except_table844
- GCC_except_table926
- GCC_except_table934
- GCC_except_table942
- _AVCaptureDeviceInputActiveLockedVideoFrameDurationChangedContext
- _AVCaptureDeviceInputactiveExternalSyncVideoFrameDurationChangedContext
- __110-[AVCaptureFigVideoDevice setPrimaryConstituentDeviceSwitchingBehavior:restrictedSwitchingBehaviorConditions:]_block_invoke.756
- __40-[AVCaptureFigVideoDevice setFocusMode:]_block_invoke.444
- __41-[AVCaptureFigVideoDevice _setConnected:]_block_invoke.432
- __42-[AVCaptureFigVideoDevice _setTorchLevel:]_block_invoke.602
- __43-[AVCaptureFigVideoDevice setExposureMode:]_block_invoke.504
- __50-[AVCaptureFigVideoDevice setFocusRectOfInterest:]_block_invoke.469
- __51-[AVCaptureFigVideoDevice setFocusPointOfInterest:]_block_invoke.452
- __54-[AVCaptureFigVideoDevice setExposurePointOfInterest:]_block_invoke.531
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.808
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.809
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.821
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.834
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.834.cold.1
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.843
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.844
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.852
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.855
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.881
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke.895
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.813
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.822
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.836
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.845
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.856
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.882
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_2.896
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.814
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.823
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.840
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.863
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.883
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_3.897
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.827
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.841
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.867
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.884
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_4.901
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.828
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.842
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.868
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_5.888
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.829
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.872
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_6.889
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_7.830
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_7.873
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_8.831
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_8.874
- __55-[AVCaptureFigVideoDevice _handleNotification:payload:]_block_invoke_9.875
- __56-[AVCaptureFigVideoDevice _setDepthDataDeliveryEnabled:]_block_invoke.726
- __64-[AVCaptureDeviceInput setCameraCalibrationDataDeliveryEnabled:]_block_invoke.189
- __67-[AVCaptureFigVideoDevice _setActiveVideoMinFrameDurationInternal:]_block_invoke.366
- __67-[AVCaptureFigVideoDevice setDynamicAspectRatio:completionHandler:]_block_invoke.909
- __67-[AVCaptureFigVideoDevice setExposureTargetBias:completionHandler:]_block_invoke.524
- __70-[AVCaptureFigVideoDevice setActiveLockedVideoFrameDuration:forOwner:]_block_invoke.346
- __72-[AVCaptureFigVideoDevice chromaticityValuesForDeviceWhiteBalanceGains:]_block_invoke.588
- __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke.788
- __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke.801
- __74-[AVCaptureFigVideoDevice _handleCMIOExtensionPropertyChangeNotification:]_block_invoke_2.802
- __80-[AVCaptureFigVideoDevice setFocusModeLockedWithLensPosition:completionHandler:]_block_invoke.489
- __81-[AVCaptureFigVideoDevice setCameraLensSmudgeDetectionEnabled:detectionInterval:]_block_invoke.920
- __83-[AVCaptureFigVideoDevice setExposureModeCustomWithDuration:ISO:completionHandler:]_block_invoke.519
- __88-[AVCaptureFigVideoDevice _rampToVideoZoomFactor:withRate:duration:rampType:rampTuning:]_block_invoke.656
- __95-[AVCaptureFigVideoDevice _setActiveVideoMaxFrameDurationInternal:isSettingExposureModeCustom:]_block_invoke.380
- __98-[AVCaptureFigVideoDevice setWhiteBalanceModeLockedWithDeviceWhiteBalanceGains:completionHandler:]_block_invoke.584
- __block_literal_global.1401
- __block_literal_global.149
- __block_literal_global.1792
- __block_literal_global.191
- __block_literal_global.327
- __block_literal_global.590
- __block_literal_global.864
- __block_literal_global.867
- _objc_msgSend$_recordingInProgress
- _objc_msgSend$getEffectIntensityDefaultForVideoEffect:
- _objc_msgSend$getEffectIntensityForVideoEffect:
- _objc_msgSend$getEffectIntensityRangeForVideoEffect:
- _objc_storeWeak

```
