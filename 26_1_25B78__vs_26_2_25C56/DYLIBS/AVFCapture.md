## AVFCapture

> `/System/Library/PrivateFrameworks/AVFCapture.framework/Versions/A/AVFCapture`

```diff

-664.40.19.0.0
-  __TEXT.__text: 0x1941a8
+665.61.14.0.0
+  __TEXT.__text: 0x197de0
   __TEXT.__auth_stubs: 0x28a0
-  __TEXT.__objc_methlist: 0x15aa4
-  __TEXT.__cstring: 0x2a0a9
+  __TEXT.__objc_methlist: 0x15c34
+  __TEXT.__cstring: 0x2a4a9
   __TEXT.__const: 0x1272
-  __TEXT.__gcc_except_tab: 0x2d78
-  __TEXT.__oslogstring: 0xcbe7
-  __TEXT.__dlopen_cstrs: 0x1d1
+  __TEXT.__gcc_except_tab: 0x2d88
+  __TEXT.__oslogstring: 0xce2c
+  __TEXT.__dlopen_cstrs: 0x21f
   __TEXT.__ustring: 0x112
   __TEXT.__swift5_typeref: 0xf7
   __TEXT.__swift5_proto: 0x4

   __TEXT.__swift5_reflstr: 0x24
   __TEXT.__swift5_fieldmd: 0x50
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x6558
+  __TEXT.__unwind_info: 0x6630
   __TEXT.__objc_classname: 0x2872
-  __TEXT.__objc_methname: 0x30fbb
-  __TEXT.__objc_methtype: 0x509e
-  __TEXT.__objc_stubs: 0x1ade0
-  __DATA_CONST.__got: 0x2a40
-  __DATA_CONST.__const: 0x1598
+  __TEXT.__objc_methname: 0x3157c
+  __TEXT.__objc_methtype: 0x50ab
+  __TEXT.__objc_stubs: 0x1b100
+  __DATA_CONST.__got: 0x2b38
+  __DATA_CONST.__const: 0x15e8
   __DATA_CONST.__objc_classlist: 0x8f8
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x8860
+  __DATA_CONST.__objc_selrefs: 0x8948
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x750
   __DATA_CONST.__objc_arraydata: 0x2a8
   __AUTH_CONST.__auth_got: 0x1460
   __AUTH_CONST.__auth_ptr: 0x38
-  __AUTH_CONST.__const: 0x2f00
-  __AUTH_CONST.__cfstring: 0x14dc0
-  __AUTH_CONST.__objc_const: 0x22550
+  __AUTH_CONST.__const: 0x2f20
+  __AUTH_CONST.__cfstring: 0x14fa0
+  __AUTH_CONST.__objc_const: 0x22970
   __AUTH_CONST.__objc_intobj: 0xa50
   __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_dictobj: 0x50

   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH.__objc_data: 0x25a0
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x22f4
-  __DATA.__data: 0xf70
-  __DATA.__bss: 0x9d0
+  __DATA.__objc_ivar: 0x2378
+  __DATA.__data: 0xfe0
+  __DATA.__bss: 0xa30
   __DATA.__common: 0x1a0
   __DATA_DIRTY.__objc_data: 0x3430
   __DATA_DIRTY.__bss: 0x6d8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  UUID: 3C4B4E8B-3D79-3C87-832A-45FA66EAC0DC
-  Functions: 9607
-  Symbols:   21325
+  UUID: B136C50F-B6FC-3380-90C6-A104148027A0
+  Functions: 9709
+  Symbols:   21556
   CStrings:  0
 
Symbols:
+ +[AVCaptureDevice _ringLightActiveChanged:]
+ +[AVCaptureDevice _ringLightEnabledChanged:]
+ +[AVCaptureDevice isEdgeLightActive]
+ +[AVCaptureDevice isEdgeLightEnabled]
+ +[AVCaptureDevice setUpRingLightStateOnce]
+ +[AVCaptureDeviceFormat_Tundra _stringForFormatDescription:centerStageSupported:backgroundBlurSupported:backgroundBlurApertureSupported:studioLightingSupported:studioLightingIntensitySupported:reactionEffectsSupported:backgroundReplacementSupported:ringLightSupported:frameRateRanges:]
+ +[AVCaptureDevice_Tundra _ringLightActiveChanged:]
+ +[AVCaptureDevice_Tundra _ringLightEnabledChanged:]
+ +[AVCaptureDevice_Tundra isEdgeLightActive]
+ +[AVCaptureDevice_Tundra isEdgeLightEnabled]
+ +[AVCaptureDevice_Tundra setUpRingLightStateOnce]
+ -[AVCaptureDevice setActiveExternalSyncSignalCompensationDelay:withExternalSyncDevice:]
+ -[AVCaptureDeviceFormat isEdgeLightSupported]
+ -[AVCaptureDeviceFormat_Tundra isEdgeLightSupported]
+ -[AVCaptureDeviceInput setGenlockSignalCompensationDelay:]
+ -[AVCaptureFigVideoDevice setActiveExternalSyncSignalCompensationDelay:withExternalSyncDevice:]
+ -[AVCaptureVideoDataOutput isPanoRecordingInProgress]
+ -[AVCaptureVideoDataOutput setPanoRecordingInProgress:]
+ -[AVControlCenterModuleState canShowRingLightOnboardingTip]
+ -[AVControlCenterModuleState getRingLightMode]
+ -[AVControlCenterModuleState isRingLightAutoSupported]
+ -[AVControlCenterModuleState ringLightActive]
+ -[AVControlCenterModuleState ringLightAutoColorEnabled]
+ -[AVControlCenterModuleState ringLightColor]
+ -[AVControlCenterModuleState ringLightRecommendedColor]
+ -[AVControlCenterModuleState ringLightScreenNitsFloor]
+ -[AVControlCenterModuleState ringLightSupported]
+ -[AVControlCenterModuleState ringLightWidth]
+ -[AVControlCenterModuleState setRingLightActive:]
+ -[AVControlCenterModuleState setRingLightAutoColorEnabled:]
+ -[AVControlCenterModuleState setRingLightColor:]
+ -[AVControlCenterModuleState setRingLightMode:]
+ -[AVControlCenterModuleState setRingLightOnboardingState:]
+ -[AVControlCenterModuleState setRingLightOnboardingTipResponse:]
+ -[AVControlCenterModuleState setRingLightSupported:]
+ -[AVControlCenterModuleState setRingLightWidth:]
+ AVCaptureRingLightUnavailableReasonsForFormat.cold.1
+ AVCaptureRingLightUnavailableReasonsForFormat.gHasAppleNeuralEngine
+ AVCaptureRingLightUnavailableReasonsForFormat.once
+ GCC_except_table187
+ GCC_except_table193
+ GCC_except_table198
+ GCC_except_table205
+ GCC_except_table208
+ GCC_except_table224
+ GCC_except_table247
+ GCC_except_table256
+ GCC_except_table265
+ GCC_except_table274
+ GCC_except_table280
+ GCC_except_table303
+ GCC_except_table306
+ GCC_except_table327
+ GCC_except_table333
+ GCC_except_table336
+ GCC_except_table341
+ GCC_except_table351
+ GCC_except_table356
+ GCC_except_table362
+ GCC_except_table371
+ GCC_except_table392
+ GCC_except_table395
+ GCC_except_table407
+ GCC_except_table414
+ GCC_except_table428
+ GCC_except_table451
+ GCC_except_table461
+ GCC_except_table473
+ GCC_except_table488
+ GCC_except_table491
+ GCC_except_table518
+ GCC_except_table522
+ GCC_except_table533
+ GCC_except_table541
+ GCC_except_table549
+ GCC_except_table555
+ GCC_except_table560
+ GCC_except_table568
+ GCC_except_table575
+ GCC_except_table585
+ GCC_except_table599
+ GCC_except_table613
+ GCC_except_table624
+ GCC_except_table634
+ GCC_except_table648
+ GCC_except_table664
+ GCC_except_table683
+ GCC_except_table704
+ GCC_except_table707
+ GCC_except_table735
+ GCC_except_table741
+ GCC_except_table769
+ GCC_except_table785
+ GCC_except_table791
+ GCC_except_table795
+ GCC_except_table838
+ GCC_except_table847
+ GCC_except_table929
+ GCC_except_table937
+ GCC_except_table945
+ OBJC_IVAR_$_AVCaptureDeviceFormatInternal.ringLightSupported
+ OBJC_IVAR_$_AVCaptureDeviceFormatInternal_Tundra.ringLightSupported
+ OBJC_IVAR_$_AVCaptureVideoDataOutputInternal.panoRecordingInProgress
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightActive
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightActiveKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightAutoColorEnabled
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightAutoColorEnabledKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightAutoSupported
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightAutoSupportedKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightBias
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightBiasKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightColor
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightColorKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightEnabled
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightEnabledKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightMaxStrikeCounts
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightMode
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightModeKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingPreviousTipTimestamp
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingPreviousTipTimestampKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingState
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingStateKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingStrikeCount
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightOnboardingStrikeCountKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightRecommendedColor
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightRecommendedColorKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightScreenNitsFloor
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightScreenNitsFloorKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightSupported
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightSupportedKey
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightWaitTimeBetweenOnboardingTips
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightWidth
+ OBJC_IVAR_$_AVControlCenterModuleState._ringLightWidthKey
+ _AVCCM_RingLightActiveChangedContext
+ _AVCCM_RingLightAutoColorEnabledChangedContext
+ _AVCCM_RingLightAutoSupportedChangedContext
+ _AVCCM_RingLightBiasChangedContext
+ _AVCCM_RingLightColorChangedContext
+ _AVCCM_RingLightEnabledChangedContext
+ _AVCCM_RingLightModeChangedContext
+ _AVCCM_RingLightOnboardingPreviousTipTimestampChangedContext
+ _AVCCM_RingLightOnboardingStateChangedContext
+ _AVCCM_RingLightOnboardingStrikeCountChangedContext
+ _AVCCM_RingLightRecommendedColorChangedContext
+ _AVCCM_RingLightScreenNitsFloorChangedContext
+ _AVCCM_RingLightSupportedChangedContext
+ _AVCCM_RingLightWidthChangedContext
+ _AVCaptureRingLightUnavailableReasonsForFormat
+ _AVControlCenterVideoEffectRingLight
+ _AVControlCenterVideoEffectsModuleAutoRingLightSupportedDidChangeNotification
+ _AVControlCenterVideoEffectsModuleConvertNormalizedRingLightColorToRGBColor
+ _AVControlCenterVideoEffectsModuleGetDisplayRingLightColorForBundleID
+ _AVControlCenterVideoEffectsModuleGetDisplayRingLightRecommendedNitsFloorForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightActiveForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightAutoColorEnabledForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightColorForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightColorRecommendationEnabledForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightModeForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightRecommendedColorForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightRecommendedNitsFloorForBundleID
+ _AVControlCenterVideoEffectsModuleGetRingLightWidthForBundleID
+ _AVControlCenterVideoEffectsModuleIsAutoRingLightSupportedForBundleID
+ _AVControlCenterVideoEffectsModuleRingLightInitiateOnboardingTipNotification
+ _AVControlCenterVideoEffectsModuleRingLightModeDidChangeNotification
+ _AVControlCenterVideoEffectsModuleRingLightRecommendedColorDidChangeNotification
+ _AVControlCenterVideoEffectsModuleRingLightRecommendedNitsFloorDidChangeNotification
+ _AVControlCenterVideoEffectsModuleRingLightUserStudySetMetadataFile
+ _AVControlCenterVideoEffectsModuleRingLightWidthDidChangeNotification
+ _AVControlCenterVideoEffectsModuleSetDisplayRingLightColorForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightActiveForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightAutoColorEnabledForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightColorForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightColorRecommendationEnabledForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightModeForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightOnboardingTipResponseForBundleID
+ _AVControlCenterVideoEffectsModuleSetRingLightWidthForBundleID
+ _AVControlCenterVideoEffectsRingLightActivePreferenceKey
+ _AVControlCenterVideoEffectsRingLightAutoColorEnabledPreferenceKey
+ _AVControlCenterVideoEffectsRingLightAutoSupportedPreferenceKey
+ _AVControlCenterVideoEffectsRingLightBiasPreferenceKey
+ _AVControlCenterVideoEffectsRingLightColorPreferenceKey
+ _AVControlCenterVideoEffectsRingLightEnabledPreferenceKey
+ _AVControlCenterVideoEffectsRingLightMetadataFilePreferenceKey
+ _AVControlCenterVideoEffectsRingLightModePreferenceKey
+ _AVControlCenterVideoEffectsRingLightOnboardingPreviousTipTimestampPreferenceKey
+ _AVControlCenterVideoEffectsRingLightOnboardingStatePreferenceKey
+ _AVControlCenterVideoEffectsRingLightOnboardingStrikeCountPreferenceKey
+ _AVControlCenterVideoEffectsRingLightRecommendedColorPreferenceKey
+ _AVControlCenterVideoEffectsRingLightScreenNitsFloorPreferenceKey
+ _AVControlCenterVideoEffectsRingLightSupportedPreferenceKey
+ _AVControlCenterVideoEffectsRingLightWidthPreferenceKey
+ _FigCaptureProprietaryDefaultsRingLightActiveKey
+ _FigCaptureProprietaryDefaultsRingLightAutoColorEnabledKey
+ _FigCaptureProprietaryDefaultsRingLightAutoSupportedKey
+ _FigCaptureProprietaryDefaultsRingLightBiasKey
+ _FigCaptureProprietaryDefaultsRingLightColorKey
+ _FigCaptureProprietaryDefaultsRingLightEnabledKey
+ _FigCaptureProprietaryDefaultsRingLightMetadataFileKey
+ _FigCaptureProprietaryDefaultsRingLightModeKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingPreviousTipTimestampKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingStateKey
+ _FigCaptureProprietaryDefaultsRingLightOnboardingStrikeCountKey
+ _FigCaptureProprietaryDefaultsRingLightRecommendedColorKey
+ _FigCaptureProprietaryDefaultsRingLightScreenNitsFloorKey
+ _FigCaptureProprietaryDefaultsRingLightSupportedKey
+ _FigCaptureProprietaryDefaultsRingLightWidthKey
+ _FigCaptureRingLightActiveDefault
+ _FigCaptureRingLightAutoColorEnabledDefault
+ _FigCaptureRingLightAutoSupportedDefault
+ _FigCaptureRingLightBiasDefault
+ _FigCaptureRingLightColorDefault
+ _FigCaptureRingLightEnabledDefault
+ _FigCaptureRingLightModeDefault
+ _FigCaptureRingLightOnboardingStateDefault
+ _FigCaptureRingLightOnboardingStrikeCountDefault
+ _FigCaptureRingLightRecommendedColorDefault
+ _FigCaptureRingLightScreenNitsFloorDefault
+ _FigCaptureRingLightSupportedDefault
+ _FigCaptureRingLightWidthDefault
+ __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.225
+ __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.228
+ __40-[AVCaptureFigVideoDevice setFocusMode:]_block_invoke.452
+ __41-[AVCaptureFigVideoDevice _setConnected:]_block_invoke.437
+ __43-[AVCaptureFigVideoDevice setExposureMode:]_block_invoke.512
+ __50-[AVCaptureFigVideoDevice setFocusRectOfInterest:]_block_invoke.477
+ __51-[AVCaptureFigVideoDevice setFocusPointOfInterest:]_block_invoke.460
+ __54-[AVCaptureFigVideoDevice setExposurePointOfInterest:]_block_invoke.539
+ __57-[AVControlCenterModuleState cmioPropertyListener:count:]_block_invoke.209
+ __64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke.220
+ __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.273
+ __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.280
+ __67-[AVCaptureFigVideoDevice _setActiveVideoMinFrameDurationInternal:]_block_invoke.371
+ __67-[AVCaptureFigVideoDevice setExposureTargetBias:completionHandler:]_block_invoke.532
+ __80-[AVCaptureFigVideoDevice setFocusModeLockedWithLensPosition:completionHandler:]_block_invoke.497
+ __83-[AVCaptureFigVideoDevice setExposureModeCustomWithDuration:ISO:completionHandler:]_block_invoke.527
+ __95-[AVCaptureFigVideoDevice _setActiveVideoMaxFrameDurationInternal:isSettingExposureModeCustom:]_block_invoke.385
+ __AVControlCenterModulesPrewarm_block_invoke.562
+ ___42+[AVCaptureDevice setUpRingLightStateOnce]_block_invoke
+ ___42+[AVCaptureDevice setUpRingLightStateOnce]_block_invoke_2
+ ___42+[AVCaptureDevice setUpRingLightStateOnce]_block_invoke_3
+ ___49+[AVCaptureDevice_Tundra setUpRingLightStateOnce]_block_invoke
+ ___49+[AVCaptureDevice_Tundra setUpRingLightStateOnce]_block_invoke_2
+ ___49+[AVCaptureDevice_Tundra setUpRingLightStateOnce]_block_invoke_3
+ ___55-[AVCaptureVideoDataOutput setPanoRecordingInProgress:]_block_invoke
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_25
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_26
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_27
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_28
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_29
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_30
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_31
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_32
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_33
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_34
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_35
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_36
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_37
+ ___64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke_38
+ ___73-[AVControlCenterModuleState _proprietaryDefaultChanged:keyPath:context:]_block_invoke
+ ___95-[AVCaptureFigVideoDevice setActiveExternalSyncSignalCompensationDelay:withExternalSyncDevice:]_block_invoke
+ ___AVCaptureRingLightUnavailableReasonsForFormat_block_invoke
+ ___getPTEffectColorTemperatureEstimationClass_block_invoke
+ __block_literal_global.1030
+ __block_literal_global.1419
+ __block_literal_global.1797
+ __block_literal_global.448
+ __block_literal_global.555
+ __block_literal_global.562
+ __block_literal_global.565
+ __block_literal_global.567
+ __block_literal_global.589
+ __getPTEffectColorTemperatureEstimationClass_block_invoke.cold.1
+ __getPTEffectColorTemperatureEstimationClass_block_invoke.cold.2
+ _kFigCaptureSessionVideoDataSinkProperty_PanoRecordingInProgress
+ _kFigCaptureSourceAttributeKey_PhotoModeFrameRatesForSystemPressureLevel
+ _kFigCaptureSourceAttributeKey_PortraitFrameRatesForSystemPressureLevel
+ _kFigCaptureSourceProperty_ExternalSyncDeviceSignalCompensationDelay
+ _objc_msgSend$RGBFromNormalizedColorTemperature:
+ _objc_msgSend$_ringLightActiveChanged:
+ _objc_msgSend$_ringLightEnabledChanged:
+ _objc_msgSend$_stringForFormatDescription:centerStageSupported:backgroundBlurSupported:backgroundBlurApertureSupported:studioLightingSupported:studioLightingIntensitySupported:reactionEffectsSupported:backgroundReplacementSupported:ringLightSupported:frameRateRanges:
+ _objc_msgSend$canShowRingLightOnboardingTip
+ _objc_msgSend$dateWithTimeIntervalSince1970:
+ _objc_msgSend$getRingLightMode
+ _objc_msgSend$isEdgeLightSupported
+ _objc_msgSend$isPanoRecordingInProgress
+ _objc_msgSend$isRingLightAutoSupported
+ _objc_msgSend$ringLightActive
+ _objc_msgSend$ringLightAutoColorEnabled
+ _objc_msgSend$ringLightColor
+ _objc_msgSend$ringLightRecommendedColor
+ _objc_msgSend$ringLightScreenNitsFloor
+ _objc_msgSend$ringLightWidth
+ _objc_msgSend$setGenlockSignalCompensationDelay:
+ _objc_msgSend$setPanoRecordingInProgress:
+ _objc_msgSend$setRingLightActive:
+ _objc_msgSend$setRingLightAutoColorEnabled:
+ _objc_msgSend$setRingLightColor:
+ _objc_msgSend$setRingLightMode:
+ _objc_msgSend$setRingLightOnboardingState:
+ _objc_msgSend$setRingLightOnboardingTipResponse:
+ _objc_msgSend$setRingLightWidth:
+ _objc_msgSend$setUpRingLightStateOnce
+ _objc_msgSend$timeIntervalSinceDate:
+ _sRingLightActive
+ _sRingLightActiveKey
+ _sRingLightEnabled
+ _sRingLightEnabledKey
+ _sRingLightLock
+ getPTEffectColorTemperatureEstimationClass.softClass
+ setUpRingLightStateOnce.onceToken
- +[AVCaptureDeviceFormat_Tundra _stringForFormatDescription:centerStageSupported:backgroundBlurSupported:backgroundBlurApertureSupported:studioLightingSupported:studioLightingIntensitySupported:reactionEffectsSupported:backgroundReplacementSupported:frameRateRanges:]
- -[AVCaptureDeviceInput _setGenlockSignalCompensationDelay:]
- GCC_except_table152
- GCC_except_table185
- GCC_except_table191
- GCC_except_table196
- GCC_except_table203
- GCC_except_table206
- GCC_except_table245
- GCC_except_table254
- GCC_except_table263
- GCC_except_table272
- GCC_except_table278
- GCC_except_table287
- GCC_except_table301
- GCC_except_table304
- GCC_except_table334
- GCC_except_table337
- GCC_except_table349
- GCC_except_table354
- GCC_except_table360
- GCC_except_table369
- GCC_except_table390
- GCC_except_table394
- GCC_except_table401
- GCC_except_table412
- GCC_except_table426
- GCC_except_table449
- GCC_except_table459
- GCC_except_table471
- GCC_except_table486
- GCC_except_table489
- GCC_except_table516
- GCC_except_table520
- GCC_except_table531
- GCC_except_table539
- GCC_except_table547
- GCC_except_table553
- GCC_except_table558
- GCC_except_table566
- GCC_except_table573
- GCC_except_table583
- GCC_except_table597
- GCC_except_table611
- GCC_except_table622
- GCC_except_table632
- GCC_except_table646
- GCC_except_table662
- GCC_except_table681
- GCC_except_table702
- GCC_except_table705
- GCC_except_table733
- GCC_except_table737
- GCC_except_table767
- GCC_except_table779
- GCC_except_table789
- GCC_except_table793
- GCC_except_table836
- GCC_except_table845
- GCC_except_table927
- GCC_except_table935
- GCC_except_table943
- __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.204
- __110-[AVControlCenterModuleState updateActiveReactions:currentRenderPTS:requestedTriggers:forCaptureDeviceWithID:]_block_invoke.207
- __40-[AVCaptureFigVideoDevice setFocusMode:]_block_invoke.450
- __41-[AVCaptureFigVideoDevice _setConnected:]_block_invoke.435
- __43-[AVCaptureFigVideoDevice setExposureMode:]_block_invoke.510
- __50-[AVCaptureFigVideoDevice setFocusRectOfInterest:]_block_invoke.475
- __51-[AVCaptureFigVideoDevice setFocusPointOfInterest:]_block_invoke.458
- __54-[AVCaptureFigVideoDevice setExposurePointOfInterest:]_block_invoke.537
- __57-[AVControlCenterModuleState cmioPropertyListener:count:]_block_invoke.188
- __64-[AVControlCenterModuleState installProprietaryDefaultsHandlers]_block_invoke.199
- __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.242
- __66-[AVControlCenterModuleState setupDeviceBasedModuleStatesIfNeeded]_block_invoke.249
- __67-[AVCaptureFigVideoDevice _setActiveVideoMinFrameDurationInternal:]_block_invoke.369
- __67-[AVCaptureFigVideoDevice setExposureTargetBias:completionHandler:]_block_invoke.530
- __80-[AVCaptureFigVideoDevice setFocusModeLockedWithLensPosition:completionHandler:]_block_invoke.495
- __83-[AVCaptureFigVideoDevice setExposureModeCustomWithDuration:ISO:completionHandler:]_block_invoke.525
- __95-[AVCaptureFigVideoDevice _setActiveVideoMaxFrameDurationInternal:isSettingExposureModeCustom:]_block_invoke.383
- __AVControlCenterModulesPrewarm_block_invoke.478
- __block_literal_global.1019
- __block_literal_global.1407
- __block_literal_global.1796
- __block_literal_global.471
- __block_literal_global.481
- __block_literal_global.505
- __block_literal_global.556
- __block_literal_global.561
- _kFigCaptureSourceAttributeKey_FrameRatesForSystemPressureLevel
- _objc_msgSend$_setGenlockSignalCompensationDelay:
- _objc_msgSend$_stringForFormatDescription:centerStageSupported:backgroundBlurSupported:backgroundBlurApertureSupported:studioLightingSupported:studioLightingIntensitySupported:reactionEffectsSupported:backgroundReplacementSupported:frameRateRanges:

```
